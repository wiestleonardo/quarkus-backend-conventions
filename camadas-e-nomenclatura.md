# Camadas, nomenclatura e responsabilidade única

## Controller — entrada da API, só orquestra a chamada, zero regra de negócio

Interface com as anotações (JAX-RS + MicroProfile OpenAPI), implementação separada em `controller/impl` (o pacote também pode se chamar `api`/`apiimpl` — o nome do pacote é livre, mas o **sufixo da classe é sempre `Controller`/`ControllerImpl`, nunca `Resource`**, mesmo sendo o termo mais comum em outros projetos Quarkus):

```java
@Tag(name = "Comanda Eletrônica")
@Path("/")
@SecurityRequirement(name = "apiKey")
@RegisterForReflection
@SecurityScheme(in = SecuritySchemeIn.HEADER, apiKeyName = "Authorization",
        securitySchemeName = "apiKey", type = SecuritySchemeType.HTTP, scheme = "basic")
public interface ComandaEletronicaController {

    @POST
    @Path("integrar")
    @Produces(MediaType.APPLICATION_JSON)
    @Operation(summary = "Integrar comanda eletrônica")
    @Parameter(in = ParameterIn.HEADER, name = "codigoEmpresa", required = true, schema = @Schema(type = SchemaType.NUMBER))
    void integrar(@HeaderParam("codigoEmpresa") Long codigoEmpresa, IntegrarComandaEletronicaDTO dto);
}
```

```java
@Authenticated
public class ComandaEletronicaControllerImpl implements ComandaEletronicaController {

    ComandaEletronicaService comandaEletronicaService;

    @Inject
    public ComandaEletronicaControllerImpl(ComandaEletronicaService comandaEletronicaService) {
        this.comandaEletronicaService = comandaEletronicaService;
    }

    @Override
    @Retry(maxRetries = 3)
    public void integrar(Long codigoEmpresa, IntegrarComandaEletronicaDTO dto) {
        comandaEletronicaService.integrar(codigoEmpresa, dto);
    }
}
```

Regras:
- Anotações Swagger/OpenAPI (`@Tag`, `@Operation`, `@Parameter`, `@SecurityScheme`) ficam **sempre na interface**, nunca na Impl.
- `@Authenticated` fica na Impl.
- A Impl aplica a política de resiliência padrão: `@Retry(maxRetries = 3)` (SmallRye Fault Tolerance) — **desde que a operação seja idempotente** (repetir não causa efeito colateral duplicado: consultas, ou escritas que o próprio backend trata como idempotentes). Para uma operação não idempotente por natureza — ex. uma chamada de autorização a um gateway de pagamento ou serviço de antifraude externo, onde repetir pode gerar duplo débito ou dupla tentativa contabilizada — não aplique retry automático sem antes confirmar que o parceiro externo suporta reenvio seguro (idempotency key, ou consulta de status antes de reenviar).
- Nunca colocar validação de regra de negócio no Controller — isso é responsabilidade do Service.
- **Verbo HTTP**: prefira `@POST`, `@GET` e `@DELETE`. Evite `@PUT`/`@PATCH` — a maior parte dos endpoints aqui representa uma ação de negócio (`integrar`, `efetuarBaixa`), não uma atualização genérica de recurso REST, e `@POST` é o verbo natural para isso; por isso `@POST` acaba sendo o mais usado, mesmo em operações que outra convenção REST chamaria de update.

## Job — entrada para rotina agendada/batch, sem Controller HTTP

Nem todo fluxo entra pela API. Uma rotina agendada (fechamento mensal, sincronização noturna, limpeza periódica) não tem requisição HTTP disparando — o "ponto de entrada" é o próprio agendador. Ainda assim, ela segue o mesmo papel do Controller na cadeia (orquestra a chamada, não implementa regra de negócio):

```java
@ApplicationScoped
public class FechamentoMensalJob {

    private final FechamentoMensalService fechamentoMensalService;

    @Inject
    public FechamentoMensalJob(FechamentoMensalService fechamentoMensalService) {
        this.fechamentoMensalService = fechamentoMensalService;
    }

    @Scheduled(cron = "0 0 1 * * ?")
    void executar() {
        fechamentoMensalService.processarFechamento();
    }
}
```

Regras:
- Pacote: `job` (paralelo a `controller`); sufixo da classe: **`Job`**.
- Injeção via construtor, igual às outras camadas de entrada — o `Job` injeta o **Service**, nunca o Repository diretamente (mesma regra de fluxo único de injeção do Controller).
- Zero regra de negócio no `Job` — a rotina inteira mora no Service (`FechamentoMensalService`).
- `@Scheduled` (Quarkus) é a anotação padrão para agendamento; retry automático **não** é o padrão aqui como é no Controller — se a rotina falhar no meio (ex. metade dos tenants processados), trate o reprocessamento explicitamente no Service (idempotência por tenant, checkpoint, ou reprocessar do zero de forma segura), não confie em reexecução automática silenciosa.

## Service — onde mora a regra de negócio, responsabilidade única

Interface + `XxxServiceImpl` anotada `@ApplicationScoped`, retorno do tipo puro (`void`, o DTO, `List<DTO>`) — chamada sempre bloqueante, sem Mutiny/`Uni`.

Um Service mapeia uma agregação de domínio (não necessariamente 1:1 com uma tabela). Cada Service tem **uma responsabilidade única e bem isolada** — se você perceber que um Service começou a decidir regra de outro domínio (ex. `PedidoService` calculando frete, que é regra de `FreteService`), é sinal de que a lógica precisa ser extraída/delegada para o Service dono daquele domínio, não absorvida ali.

Mantenha-o **enxuto e focado**: um Service com 2-3 métodos e ~150 linhas de implementação é o tamanho saudável (`ComandaEletronicaServiceImpl`). Quando um fluxo precisa orquestrar várias sub-regras (ex. "efetuar baixa de documento" chamando cálculo de juros, separação por forma de pagamento, detalhamento e persistência), é aceitável um **service orquestrador** que injeta várias dependências e delega — desde que ele não reimplemente lógica de sub-domínio, apenas componha chamadas. Responsabilidade única aqui significa "uma responsabilidade de orquestração", não "zero dependências".

**Cuidado quando o service orquestrador mistura Repository e Facade**: se o fluxo salva no banco e também chama uma integração externa (ex. cadastrar cliente → salvar → notificar via Facade), a escrita transacional e a chamada externa **não podem estar sob o mesmo escopo `@Transactional`** — ver "Transações com banco de dados" em `estilo-de-codigo.md` para o padrão de separar os dois passos.

**Um Service pode (e deve) injetar outro Service quando a sub-regra pertence a uma responsabilidade genuinamente diferente** — não é violação de SRP, é composição. Exemplo: um fluxo de login tem `LoginController` → `LoginService`, e `LoginService` injeta `AntifraudeService` para validar a tentativa de acesso. Antifraude é uma responsabilidade própria (tem sua regra, pode evoluir sozinha, pode ser reusada por outro fluxo além de login) — não faz sentido `LoginService` reimplementar a lógica de antifraude inline. A diferença para o "God Service" é essa: cada Service injetado resolve uma responsabilidade coesa e nomeável (`AntifraudeService`, não `LoginHelperService`); se o nome do Service extra só existe para "livrar" o service principal de ter muitas linhas, sem representar uma responsabilidade própria, o problema é outro (ver "Tamanho de métodos" em `estilo-de-codigo.md` — extraia método privado nesse caso, não um Service artificial).

Validação de "registro não encontrado" fica no **Repository** (retorna falha explícita), nunca deixe `null` vazar para o Service:

```java
try (ResultSet resultSet = statement.executeQuery()) {

    if (!resultSet.next()) {
        throw MessageBuilder.build(CloudMessage.COMANDA_ELETRONICA_NAO_ENCONTRADA);
    }

    return RowConverter.rowToDTO(resultSet, CabecalhoProjection.class);
}
```

## Repository — SQL nativo bloqueante (JDBC), sem JpaRepository

Quando o projeto usa SQL nativo (não Panache), a interface não estende nada de Spring/JPA. A implementação injeta o `DataSource` e monta a query com `StringBuilder`:

```java
public interface ComandaEletronicaRepository {
    CabecalhoProjection adquirirCabecalho(Long codigoEmpresa, Long numeroComanda, String situacao);
    List<ItemProjection> adquirirItens(Long codigoSequencial);
}
```

```java
@ApplicationScoped
public class ComandaEletronicaRepositoryImpl implements ComandaEletronicaRepository {

    @Inject
    DataSource dataSource;

    @Override
    public CabecalhoProjection adquirirCabecalho(Long codigoEmpresa, Long numeroComanda, String situacao) {

        StringBuilder sqlNative = new StringBuilder();
        sqlNative.append(" SELECT");
        sqlNative.append(" cd_sequencial AS codigoSequencial,");
        sqlNative.append(" nr_comanda AS numeroComanda");
        sqlNative.append(" FROM tb_comanda comanda");
        sqlNative.append(" WHERE comanda.cd_empresa = ? AND comanda.nr_comanda = ? AND comanda.fl_situacao = ?");

        try (Connection connection = dataSource.getConnection();
                PreparedStatement statement = connection.prepareStatement(sqlNative.toString())) {

            statement.setLong(1, codigoEmpresa);
            statement.setLong(2, numeroComanda);
            statement.setString(3, situacao);

            try (ResultSet resultSet = statement.executeQuery()) {

                if (!resultSet.next()) {
                    throw MessageBuilder.build(CloudMessage.COMANDA_ELETRONICA_NAO_ENCONTRADA);
                }

                return RowConverter.rowToDTO(resultSet, CabecalhoProjection.class);
            }
        } catch (SQLException e) {
            throw MessageBuilder.build(CloudMessage.ERRO_NAO_TRATADO, e);
        }
    }
}
```

Regras:
- Todo repository leva o sufixo `Repository`/`RepositoryImpl`, mesmo em SQL nativo — não nomeie a partir do nome cru da procedure legada.
- O `SELECT` sempre usa `AS nomeCamelCase` batendo com o nome do campo Java correspondente — o `RowConverter` mapeia coluna → campo por reflection, casando `field.getName().toLowerCase()` com o alias da coluna no `ResultSet`.
- Enum usado em coluna de banco precisa expor `asLong()` ou `asString()` (convenção implícita exigida pelo conversor).
- **Um Repository é único por model/domínio** — não crie um Repository genérico atendendo mais de uma tabela/entidade de negócio. A única exceção aceitável é infraestrutura pura sem regra de negócio (ex.: um repository de geração de sequencial via procedure, compartilhado porque é a mesma operação técnica para qualquer domínio).
- **Repository nunca injeta nada de camada de negócio** — não injeta outro Repository, não injeta Service, não injeta Facade. A única injeção permitida dentro de um Repository é o cliente técnico de acesso a dado (`DataSource`/`Connection` acima, ou `EntityManager`/Panache) — isso é infraestrutura, não uma dependência de camada, e não quebra a regra de "Repository não injeta nada" abaixo.
- **Multi-tenant (mais de uma base, uma por empresa/tenant)**: o exemplo acima pressupõe uma única fonte de dados (`DataSource` fixo). Quando o Repository precisa atender várias bases (uma por tenant), a resolução de **qual** conexão/datasource usar é infraestrutura (roteamento por tenant — schema, datasource nomeado, ou datasource resolvido por contexto), igual o `DataSource` acima — não é regra de negócio e não passa a ser uma injeção de "camada de negócio" só porque ficou mais complexa. O método do Repository continua recebendo o identificador do tenant como parâmetro normal (ex. `codigoEmpresa`), igual qualquer outro parâmetro de filtro.

Detalhes de formatação/nomenclatura de SQL: ver `banco-de-dados.md`.

## Fluxo de camadas — direção única de injeção

O fluxo de dependência entre camadas de negócio é sempre numa única direção, sem atalho e sem volta:

```
Controller (api) → injeta → Service → injeta → Repository
```

- **Controller** injeta **Service** — nunca injeta Repository diretamente, nunca injeta outro Controller.
- **Service** injeta **Repository** e/ou **Facade** (e, quando for um service orquestrador, outros Services) — nunca injeta Controller.
- **Repository** e **Facade** são sempre **ponta final da cadeia**: nenhum dos dois injeta Service, Controller, outro Repository ou outro Facade. A única injeção aceitável dentro deles é o cliente técnico (`DataSource`/`EntityManager` no Repository; `@RestClient` no Facade) — infraestrutura, não dependência de camada.
- Um Facade pode ser injetado por **mais de um Service**, se a integração externa for genuinamente compartilhada — isso não quebra a regra, só não crie um Facade novo por Service quando o mesmo Facade já resolve.

Se você perceber uma dependência subindo na direção contrária (ex. Repository/Facade chamando Service, ou Controller pulando o Service e indo direto no Repository/Facade), é sinal de que a responsabilidade está na camada errada — mova a lógica para onde ela deveria estar, não crie o atalho.

## Facade — isola chamada para fora (API externa, outro microsserviço)

Quando o Service precisa falar com algo **fora** do próprio serviço — API de terceiro, gateway de pagamento, outro microsserviço via rest-client — essa chamada não fica solta dentro do Service nem do Repository. Crie uma interface `XxxFacade` + `XxxFacadeImpl` (`@ApplicationScoped`, injeção via construtor), no pacote `facade`/`facade.impl` (nested, mesmo padrão de `controller`/`controller.impl`):

```java
public interface PagamentoGatewayFacade {
    PagamentoGatewayRespostaDTO autorizarPagamento(PagamentoGatewaySolicitacaoDTO solicitacao);
}
```

```java
@ApplicationScoped
public class PagamentoGatewayFacadeImpl implements PagamentoGatewayFacade {

    private final PagamentoGatewayRestClient pagamentoGatewayRestClient;

    @Inject
    public PagamentoGatewayFacadeImpl(@RestClient PagamentoGatewayRestClient pagamentoGatewayRestClient) {
        this.pagamentoGatewayRestClient = pagamentoGatewayRestClient;
    }

    @Override
    public PagamentoGatewayRespostaDTO autorizarPagamento(PagamentoGatewaySolicitacaoDTO solicitacao) {
        return pagamentoGatewayRestClient.autorizar(solicitacao);
    }
}
```

Por que separar do Service: o Service não deveria conhecer detalhe de transporte (rest-client, autenticação do parceiro, formato específico de payload externo) — só chama `facade.autorizarPagamento(...)` e trata o resultado como qualquer outra dependência. Se a integração externa mudar (trocar de gateway, mudar contrato), o impacto fica isolado no Facade, sem tocar a regra de negócio do Service.

## DTO — contrato de API, sempre singular

```java
@RegisterForReflection
@NoArgsConstructor
@AllArgsConstructor
@Getter
@Setter
public class IntegrarComandaEletronicaDTO {
    private Long codigoOrdemOperacao;
    private Long numeroComanda;
    private Long codigoSequencial;
    private String situacao;
}
```

- Sempre classe, Lombok completo, nunca `record`, **em projetos que seguem esse padrão herdado de Java 11** (onde `record` não existia). Em projeto novo já em Java 21+, `record` é opção válida para um DTO imutável simples — mantendo `@RegisterForReflection` — mas não misture os dois estilos dentro do mesmo projeto: escolha um padrão de DTO e siga-o em todos os DTOs daquele serviço.
- Sempre singular, mesmo quando representa um item de lista (`ComandaEletronicaItemDTO`, não `ComandaEletronicaItensDTO`).
- `@RegisterForReflection` é obrigatório em qualquer classe usada em (de)serialização JSON ou mapeada a partir de uma query — sem essa anotação, o build nativo GraalVM falha em runtime.
- Sem sufixos genéricos `Request`/`Response`/`Form`. Um sufixo de domínio específico (ex. `VENDTO` para dados vindos do PDV/venda) é aceitável quando já existe convenção clara no domínio — não crie sufixos novos livremente.
- DTO aninhado (inner static class) é o padrão para representar item de lista dentro de um DTO pai (`RetornoComandaEletronicaDTO.ComandaEletronicaItemDTO`).

## Projection — shape cru de retorno de query

Mesma estrutura Lombok de um DTO, mas de uso **interno** (repository → service), nunca exposta diretamente pela API. Quando o service precisa devolver algo para o Controller, converte `Projection` → `DTO` explicitamente (manualmente com `forEach`/setters, ou via `mapping` quando o volume justificar MapStruct).

## VO — objeto de domínio interno com regra de negócio

Diferente de DTO e Projection, o VO carrega lógica de negócio, não é um bag de dados puro:

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
@SuperBuilder
@RegisterForReflection
public class DocumentoFinanceiroVO {

    @Builder.Default
    private BigDecimal valorBaixado = BigDecimal.ZERO;

    private LocalDate dataVencimento;

    public boolean documentoTotalmenteBaixado() {
        return BigDecimalUtil.igual(valorBaixado, valorTotal);
    }
}
```

Use VO quando o objeto precisa de métodos de regra (`documentoTotalmenteBaixado()`, `getValorBaixaAcrescimos()`) — se é só transporte de dados sem comportamento, é DTO ou Projection, não VO.

## Mapper (MapStruct) — sufixo `Mapper`, pacote `mapper`

Dê preferência ao MapStruct sempre que o mapeamento envolver **mais de 3 atributos** — abaixo disso, conversão manual (`forEach`/setters) dentro do Service ainda é aceitável. Acima disso, MapStruct evita boilerplate repetitivo e erro de campo esquecido.

```java
package br.com.empresa.integracao.mapper;

import static org.mapstruct.NullValuePropertyMappingStrategy.IGNORE;

import org.mapstruct.Mapper;

import br.com.empresa.integracao.dto.PagamentoCartaoPOSVENDTO;
import br.com.empresa.integracao.vo.PagamentoCartaoPOSPDVVO;

@Mapper(componentModel = "cdi", nullValuePropertyMappingStrategy = IGNORE)
public interface PagamentoCartaoPOSMapper {

    PagamentoCartaoPOSPDVVO map(PagamentoCartaoPOSVENDTO pagamentoCartaoPOSVENDTO);

}
```

Regras:
- Sufixo da interface: **`Mapper`** (não `Mapping` — esse sufixo aparece em código legado e não deve ser repetido em projeto novo).
- Pacote: `mapper` (paralelo a `dto`, `vo`, `projection`).
- `componentModel = "cdi"` para o Mapper ser injetável via `@Inject` como qualquer outro bean CDI.
- `nullValuePropertyMappingStrategy = IGNORE` (import estático de `org.mapstruct.NullValuePropertyMappingStrategy.IGNORE`) evita que um campo de origem nulo sobrescreva um valor já setado no destino.
- Nome do método de mapeamento: `map(...)` para conversão 1:1; para listas, retorne a lista mapeada (MapStruct gera a implementação iterando automaticamente).
- Use para converter entre qualquer combinação de camadas que precisar (DTO↔VO, Projection↔DTO), não só Projection→DTO.

## Enum — atributo `value` + `fromValue`

```java
@AllArgsConstructor
@Getter
public enum SituacaoComandaEletronicaEnum {

    CONSUMIDA("C"),
    PAGA("P"),
    CANCELADA("X");

    private final String value;

    public static SituacaoComandaEletronicaEnum fromValue(String value) {
        return Arrays.stream(values())
                .filter(situacao -> situacao.getValue().equals(value))
                .findFirst()
                .orElseThrow(() -> MessageBuilder.build(CloudMessage.SITUACAO_INVALIDA));
    }
}
```

Se o enum é persistido/lido de coluna de banco, exponha também `asLong()`/`asString()` conforme o tipo da coluna, para o `RowConverter` conseguir mapear automaticamente.

## Exceptions e tratamento de erro

Tudo em `util.exception`:

- **`CloudException`** — RuntimeException com campo `identificador` (código do erro):
  ```java
  public class CloudException extends RuntimeException {
      private static final long serialVersionUID = 1L;
      @Getter final String identificador;

      public CloudException(String identificador, String message) {
          super(message);
          this.identificador = identificador;
      }
  }
  ```
- **`CloudMessage`** — enum com os identificadores/códigos de erro (`ERRO_NAO_TRATADO("0")`, `COMANDA_ELETRONICA_NAO_ENCONTRADA("1")`).
- **`MessageBuilder`** — monta a exception lendo o texto de `messages_pt_BR.properties` via `ResourceBundle` + `String.format`. Nunca escreva a mensagem de erro como string literal no meio do código de negócio.
- **`ErrorMapper`** — `@Provider implements ExceptionMapper<Exception>`, é o handler global de erros (equivalente ao `@ControllerAdvice` do Spring, mas em JAX-RS). Formato padrão de resposta: `ExceptionDTO` com `codigo`, `tipo`, `identificador`, `mensagem`, `complemento`.

Bean Validation (`@NotNull`, `@Valid`, `@NotBlank`) deve ser usada nos DTOs de entrada em projetos novos — não repita o padrão legado de checagem manual de `null` espalhada pelo Service, mesmo que ele apareça em código antigo.

**`@Valid` automático no Controller precisa cair no mesmo `ErrorMapper`, não num formato de erro diferente.** Quando `@Valid` no parâmetro do método do Controller falha, o JAX-RS lança `ConstraintViolationException` — e por padrão o RESTEasy/Quarkus tem seu **próprio** `ExceptionMapper` interno pra esse tipo, com prioridade sobre um `ExceptionMapper<Exception>` genérico, o que produziria um corpo de resposta diferente do `ExceptionDTO` do resto do sistema. Para manter o formato único, adicione ao `ErrorMapper` um `@Provider implements ExceptionMapper<ConstraintViolationException>` dedicado (ou um branch explícito tratando esse tipo antes do genérico), remontando o mesmo `ExceptionDTO` (`codigo`, `tipo`, `identificador`, `mensagem`, `complemento`) a partir das `ConstraintViolation`s. Sem esse mapper específico, a validação automática do Controller responde em formato diferente da validação manual/`CloudException` do resto da skill — isso é uma peça que precisa existir, não é opcional.

**Bean Validation em coleções opcionais**: um campo de lista que representa um filtro opcional (ex. lista de códigos vazia = "sem filtro, retorna tudo") não leva `@NotNull`/`@NotEmpty` — lista vazia é um valor válido, não ausência de dado. Só valide o conteúdo da lista (`@Valid` nos elementos, se forem objetos) quando o requisito for realmente "cada item deve ser válido", não "a lista não pode ser vazia".

**Fora do Controller, a validação não dispara sozinha.** `@Valid` no parâmetro do método do Controller aciona a validação automaticamente via JAX-RS — mas um DTO que chega por outro caminho (resposta de um Facade dentro de um Job, por exemplo) não passa por esse gatilho. Nesses casos, injete `jakarta.validation.Validator` no Service e valide manualmente:

```java
Set<ConstraintViolation<PaisDTO>> violacoes = validator.validate(paisDTO);

if (!violacoes.isEmpty()) {
    throw MessageBuilder.build(CloudMessage.PAIS_INVALIDO);
}
```

Mesmo padrão de erro do resto da skill (`CloudException`/`CloudMessage`/`MessageBuilder`) — a validação manual não abre uma exceção nova, só aciona o mecanismo já existente a partir de um ponto de entrada sem Controller.

## Injeção de dependência — sempre via construtor

Prefira injeção via construtor em toda classe nova (`Controller Impl`, `Service Impl`, `Repository Impl`, `Facade Impl`):

```java
@ApplicationScoped
public class DocumentoFinanceiroServiceImpl implements DocumentoFinanceiroService {

    private final DocumentoFinanceiroRepository documentoFinanceiroRepository;

    @Inject
    public DocumentoFinanceiroServiceImpl(DocumentoFinanceiroRepository documentoFinanceiroRepository) {
        this.documentoFinanceiroRepository = documentoFinanceiroRepository;
    }
}
```

Motivo: permite instanciar a classe em teste unitário puro com Mockito (`new DocumentoFinanceiroServiceImpl(mockRepository)`), sem subir container CDI. Injeção por campo (`@Inject` direto no atributo) ainda aparece em código legado, mas não deve ser o padrão para código novo.

## Qualifier CDI — desambiguar múltiplas implementações

Quando existir mais de uma implementação da mesma interface e o ponto de injeção precisar escolher qual delas usar, crie um `@Qualifier` próprio em vez de recorrer a `@Named` com string solta ou a `if/else` decidindo a implementação em runtime:

```java
@Qualifier
@Retention(RUNTIME)
@Target({ FIELD, METHOD, TYPE, PARAMETER })
public @interface PagamentoCartaoPOS {

}
```

Uso: anote a implementação concreta com o qualifier e o ponto de injeção com o mesmo qualifier — o CDI resolve em tempo de build, com erro de compilação/deploy se a implementação certa não existir (mais seguro que checagem manual):

```java
@PagamentoCartaoPOS
@ApplicationScoped
public class PagamentoCartaoPOSServiceImpl implements PagamentoCartaoService { ... }
```

```java
@Inject
@PagamentoCartaoPOS
PagamentoCartaoService pagamentoCartaoService;
```

Use sempre que possível nesse cenário de múltiplas implementações — é preferível a nomear classes de forma a "adivinhar" qual é usada onde.

**Isso é diferente de "qual implementação fica ativa por ambiente/configuração"** (ex.: dois provedores de bureau de crédito possíveis, só um ativo por vez, decidido por `application.properties`/Dockerfile do ambiente — ver "Configuração por ambiente" em `estilo-de-codigo.md`). Qualifier resolve "o código já sabe, ao escrever, qual implementação um ponto de injeção específico usa"; para "a implementação ativa muda conforme o ambiente", use `@IfBuildProperty`/`@LookupIfProperty` (Quarkus) na anotação da implementação, condicionando a própria existência do bean à propriedade de configuração — os dois mecanismos são complementares, não excludentes: pode-se ter um Qualifier fixo por Facade e, adicionalmente, cada Impl condicionada por `@IfBuildProperty` para nunca haver duas ativas ao mesmo tempo no mesmo ambiente.

## Singleton (`@Singleton`) — use com muita cautela, deve ser raro

O padrão da stack é `@ApplicationScoped` (bean sem estado mutável compartilhado, uma instância por aplicação mas tratada como stateless). `@Singleton` guarda estado mutável em memória entre requisições — isso é exceção, não regra, e só se justifica quando o objetivo é explicitamente cachear algo em memória para evitar releitura repetida do banco.

Mesmo sendo exceção, o Singleton **também precisa de interface** — segue o mesmo padrão `Xxx`/`XxxImpl` das outras camadas:

```java
@Singleton
public class DestinatarioSingletonImpl implements DestinatarioSingleton {

    @Inject
    DestinatarioService destinatarioService;

    @Inject
    TRSMUN01Service trsmun01Service;

    private List<Destinatario> listaDestinatario = new ArrayList<>();

    @Override
    public Destinatario adquirir(Long codigoIBGE) {

        if (ListUtil.isNullOrEmpty(listaDestinatario)) {

            listaDestinatario = destinatarioService.adquirirTodos();
        }

        return listaDestinatario.stream()
                .filter(destinatario -> ObjectUtil.isNotNull(destinatario.getCodigoIBGE()) && LongUtil.igual(destinatario.getCodigoIBGE(), codigoIBGE))
                .findFirst()
                .orElseGet(() -> this.adicionarNaLista(codigoIBGE));
    }

    private Destinatario adicionarNaLista(Long codigoIBGE) {

        Destinatario destinatario = this.gravar(codigoIBGE);

        listaDestinatario.add(destinatario);

        return destinatario;
    }

    private Destinatario gravar(Long codigoIBGE) {

        String codigoUF = trsmun01Service.adquirirUF(codigoIBGE);

        Destinatario destinatario = new Destinatario();

        destinatario.setCodigoIBGE(codigoIBGE);
        destinatario.setCodigoUF(codigoUF);

        Log.infof("integrarDestinatario: %s", destinatario);

        return destinatarioService.salvar(destinatario);
    }

}
```

Antes de usar `@Singleton`, pergunte:
- Isso realmente precisa viver além do escopo de uma requisição, compartilhado por toda a aplicação? Se não, é `@ApplicationScoped` comum.
- O estado mutável (`listaDestinatario` no exemplo) é acessado por múltiplas requisições concorrentes — o cache está exposto a condição de corrida em escrita simultânea (duas requisições podem cair no `isNullOrEmpty` ao mesmo tempo e ambas carregarem a lista, ou duas podem chamar `adicionarNaLista` para o mesmo código ao mesmo tempo). Avalie se essa janela de corrida é aceitável para o caso de uso ou se precisa de uma estrutura thread-safe (`ConcurrentHashMap`, `CopyOnWriteArrayList`) ou sincronização explícita.
- Existe uma alternativa sem estado mutável compartilhado (cache com TTL de uma lib dedicada, por exemplo) que resolveria o mesmo problema com menos risco?

Se a resposta às perguntas acima não deixar claro que o Singleton é necessário, prefira `@ApplicationScoped` sem estado.

**Padrão diferente: um escritor periódico, muitos leitores** (ex. um `Job` atualiza o cache 1x por dia, e vários fluxos só leem o resto do tempo) — não é o mesmo risco do lazy-load acima (onde qualquer requisição pode disparar a carga). Aqui, prefira trocar a referência inteira de uma vez (`AtomicReference<List<Xxx>>`, ou um campo `volatile` reatribuído com uma lista nova/imutável) em vez de mutar a lista existente (`.add()`/`.clear()`) — quem está lendo nunca vê um estado parcialmente atualizado, e não precisa de lock para leitura.
