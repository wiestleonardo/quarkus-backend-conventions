---
name: quarkus-backend-conventions
description: Use when starting a new Java/Quarkus backend service, or reviewing/refactoring an existing one, to decide package structure, class naming (Controller/Service/ServiceImpl/Repository/RepositoryImpl/DTO/VO), data types, SQL style, database object naming, logging, messages, tests, and other backend coding conventions.
---

# Convenções de Backend Java/Quarkus

## Overview

Guia de convenções de arquitetura e estilo para backends Java/Quarkus, extraído da análise real de dois microsserviços em produção, complementado com padrões de equipe já validados (SQL, banco de dados, logs, testes).

Stack de referência: **imperativa/bloqueante** — sem Mutiny, sem `Uni`/`Multi`, sem programação reativa. Persistência por um destes dois caminhos, dependendo do projeto:
- **SQL nativo bloqueante** — `DataSource`/`Connection`/`PreparedStatement` (JDBC) + `StringBuilder` + conversão de linha por reflection (`RowConverter`). Não usa JPA/Hibernate ORM nem `@Entity`.
- **Hibernate ORM com Panache** (bloqueante) — `persist` sob `@Transactional`, quando o projeto optar por Panache em vez de SQL nativo.

**Fluxo de camadas — direção única de injeção**: `Controller (api) → injeta → Service → injeta → Repository e/ou Facade`. Repository e Facade são sempre a ponta final da cadeia — nenhum dos dois injeta Service/Controller/outro Repository/outro Facade, só o cliente técnico (`DataSource`/`@RestClient`). Para rotina agendada/batch sem HTTP, o `Job` ocupa o papel do Controller na cadeia (`Job → Service → Repository/Facade`). Detalhes em `camadas-e-nomenclatura.md`.

## Quando usar

- Iniciando um novo microsserviço Quarkus do zero.
- Decidindo em qual camada colocar uma classe nova.
- Revendo PR quanto a nomenclatura, tipos de dados ou estilo.
- Dúvida sobre Long vs Integer, BigDecimal, nomenclatura de banco, formatação de SQL, testes, logs, mensagens fixas.

## Estrutura de pacotes padrão

```
br.com.empresa.<dominio>
├── config
├── constants
├── controller     (entrada da API; pacote também pode se chamar "api"/"apiimpl" — a classe, porém, é sempre sufixo Controller, nunca Resource)
│   └── impl
├── dto
├── enumerator
├── facade         (chamada para fora — API/serviço externo; ver seção Facade)
│   └── impl
├── job            (entrada para rotina agendada/batch, sem Controller HTTP — sufixo Job, ver seção Job)
├── mapper         (MapStruct — dar preferência quando o mapeamento tiver mais de 3 atributos)
├── projection     (shape de retorno cru de query SQL)
├── repository
│   └── impl
├── service        (regra de negócio — cada Service com responsabilidade única, bem isolada)
│   └── impl
├── singleton      (opcional — cache em memória raro e cauteloso, ver seção Singleton; sempre com interface + Impl)
│   └── impl
├── util
│   ├── constant
│   └── exception    (CloudException, CloudMessage, MessageBuilder, ErrorMapper — ver camadas-e-nomenclatura.md)
├── vo             (objetos de domínio internos, com regra de negócio)
└── thread         (opcional — só quando controle manual de thread/virtual thread é recurso crítico de desempenho)
```

## Tabela rápida de nomenclatura por camada

| Camada | Padrão | Exemplo real |
|---|---|---|
| Controller | interface `XxxController` (anotações JAX-RS/OpenAPI) + `XxxControllerImpl` (`@Authenticated`; só delega para o Service e aplica retry **se a operação for idempotente** — nenhuma regra de negócio aqui). Pacote pode ser `controller`/`controller.impl` ou `api`/`apiimpl` — a classe **nunca** leva sufixo `Resource`. Verbo HTTP: preferir `@POST`/`@GET`/`@DELETE`, evitar `@PUT`/`@PATCH` — `@POST` acaba sendo o mais usado | `ComandaEletronicaController` / `ComandaEletronicaControllerImpl` |
| Service | interface `XxxService` + `XxxServiceImpl` (`@ApplicationScoped`); é aqui que mora a regra de negócio — cada Service com responsabilidade única, bem isolada, sem absorver lógica de outro domínio | `DocumentoFinanceiroService` / `DocumentoFinanceiroServiceImpl` |
| Repository | interface `XxxRepository` + `XxxRepositoryImpl` — **sempre** com sufixo `Repository`, mesmo quando o acesso é SQL nativo. Único por model; nunca injeta Service/Facade/outro Repository (só o cliente técnico de banco) | `ComandaEletronicaRepository` / `ComandaEletronicaRepositoryImpl` |
| Facade | interface `XxxFacade` + `XxxFacadeImpl` — chamada para **fora** do serviço (API externa, outro microsserviço via rest-client); isola o Service de detalhe de integração externa; pode ser compartilhado por mais de um Service | `PagamentoGatewayFacade` / `PagamentoGatewayFacadeImpl` |
| Job | classe `XxxJob` (`@ApplicationScoped`, `@Scheduled`) — entrada para rotina agendada/batch sem Controller HTTP; injeta Service, zero regra de negócio, sem retry automático | `FechamentoMensalJob` |
| DTO | classe Lombok completo (padrão herdado de Java 11); em projeto novo Java 21+, `record` é opção válida — não misture os dois no mesmo projeto. Sempre no **singular**, sempre `@RegisterForReflection` | `IntegrarComandaEletronicaDTO` |
| Projection | shape de retorno cru de query SQL; mesma estrutura de DTO, uso interno repository → service | `CabecalhoProjection` |
| VO | objeto de domínio interno com métodos de regra de negócio; não trafega na API | `DocumentoFinanceiroVO` |
| Mapper | interface `XxxMapper` (MapStruct, `componentModel = "cdi"`) — preferir sempre que o mapeamento tiver **mais de 3 atributos** | `PagamentoCartaoPOSMapper` |
| Enum | atributo `value`, `@AllArgsConstructor @Getter`, método estático `fromValue(tipo valor)` | `SituacaoComandaEletronicaEnum` |
| Exception | tudo em `util.exception`: `CloudException` (RuntimeException + `identificador`), `CloudMessage` (enum de código de erro), `MessageBuilder` (monta a mensagem via `ResourceBundle`), `ErrorMapper` (`@Provider implements ExceptionMapper<Exception>` — handler global) | — |
| Qualifier CDI | anotação `@interface` própria (`@Qualifier`, `@Retention(RUNTIME)`, `@Target({FIELD, METHOD, TYPE, PARAMETER})`) para desambiguar múltiplas implementações da mesma interface — usar sempre que possível nesse cenário | `@PagamentoCartaoPOS` |
| Singleton | `@Singleton` — raro, só para estado compartilhado em memória (cache); segue o mesmo par interface + Impl das outras camadas; exige atenção a concorrência | `DestinatarioSingleton` / `DestinatarioSingletonImpl` |

Exemplos completos de código e decisões de divergência: ver `camadas-e-nomenclatura.md`.

## Idioma: regra de ouro

**Domínio de negócio em português, esqueleto técnico em inglês.**

- Português: métodos de negócio (`integrar`, `adquirir`, `efetuarBaixa`, `localizarDadosDosDocumentosEmLotes`, `calcularJuros`), campos (`codigoEmpresa`, `valorPrestacao`, `dataVencimento`), nomes de tabela/coluna, mensagens de log, comentários, mensagens de erro ao usuário.
- Inglês: sufixos de camada e padrões de projeto (`Controller`, `Service`, `Repository`, `Impl`, `DTO`, `VO`), idioms de Java/Lombok (`getX`/`setX`, `builder()`, `equals()`), nomes de anotações e frameworks.
- Nunca misture os dois num mesmo conceito: não traduza verbos de negócio para inglês (evite `find`/`save`/`list` em métodos de domínio — use `localizar`/`salvar`/`adquirir`/`listar`).

## Tipos de dados (obrigatório)

| Caso | Tipo |
|---|---|
| Qualquer ID, código, sequencial, número de documento | `Long` (nunca `int`/`Integer`) |
| Valor monetário ou quantidade fracionária | `BigDecimal` (nunca `double`/`float`) |
| Booleano | `Boolean` (wrapper), nunca `boolean` primitivo — priorize sempre wrapper sobre primitivo |
| Data em VO / domínio interno | `LocalDate`/`LocalDateTime` |
| Data em DTO de entrada de API | `String`, convertida explicitamente no Service (`DateTimeFormatter`) |
| Situação/tipo de baixa cardinalidade vindo do banco | Enum — nunca `String` comparada com `.equals` solto no código de negócio |
| Coleções | declare pela interface, infira o tipo genérico no `new`: `List<X> lista = new ArrayList<>();` (nunca `new ArrayList<X>()`) |

## Números mágicos e constantes

Nenhum número solto no código de negócio.

```java
private final Integer TENTATIVAS_LOGIN_LIMITE = 3;

if (tentativas > TENTATIVAS_LOGIN_LIMITE) { ... }
```

(Note: `Integer` aqui porque é uma contagem, não valor monetário — se fosse limite de saldo/valor, o tipo seria `BigDecimal`, conforme a tabela de tipos de dados acima.)

Use classes utilitárias com constantes nomeadas por extenso (`LongUtil.ZERO`, `.UM`, `.DOIS`, ..., `.CEM`, `.MIL`; `BigDecimalUtil.ZERO`, `.UM`, `.CEM`) e comparação null-safe (`LongUtil.isNullOrZero(x)`, `BigDecimalUtil.igual(a, b)`) em vez de `==`/`.equals()` direto sobre valores que podem ser `null`. Todo literal `Long` leva o sufixo `L` (`0L`, `1L` — nunca `0`, `1` soltos onde o tipo é `Long`).

## Referências detalhadas

- **camadas-e-nomenclatura.md** — Controller/Service/Repository/Facade/Job, fluxo de injeção entre camadas (incl. multi-tenant), DTO/VO/Projection/Enum/Exception, Mapper (MapStruct), Qualifier CDI, Singleton, injeção de dependência, tratamento de erro/validação, com exemplos reais de código.
- **banco-de-dados.md** — formatação de SQL nativo, nomenclatura de tabelas/colunas/índices/sequenciais/FKs, nome de arquivo de migration.
- **estilo-de-codigo.md** — linhas em branco, nomenclatura geral, comentários, Javadoc, logs, textos fixos/mensagens, testes, tamanho de métodos, anotações Jackson/Quarkus, configuração por ambiente, reuso via Util (LongUtil/BigDecimalUtil/ListUtil/MapUtil/DateUtil/StringUtil), recursos de Java 21+, threads/virtual threads, cuidados com transação de banco, performance e build nativo GraalVM.

## Divergências conhecidas — não copiar

- Repository sem sufixo `Repository` (achado real: `PcdRecDocPdvDoCabe`, herdado de nome de procedure legada) — sempre usar o sufixo.
- Injeção por campo (`@Inject` direto no atributo) — preferir injeção via construtor; é o que já aparece nas classes com teste unitário puro (Mockito sem container CDI) e é mais testável.
- Ausência de Bean Validation (`@NotNull`/`@Valid`) apesar da dependência `quarkus-hibernate-validator` estar declarada — em projetos novos, validar os DTOs de entrada com Bean Validation em vez de checagens manuais de `null` espalhadas pelo Service.
- Projeto sem nenhum teste — todo projeto novo deve ter cobertura (`@QuarkusTest` + Mockito), ver `estilo-de-codigo.md`.
- Pacote `javax.*` (Quarkus 2) — todo projeto novo deve começar em `jakarta.*` (Quarkus 3+).
- Mapper com sufixo `Mapping` (achado em projeto legado) — usar sempre o sufixo `Mapper`, convencional do MapStruct.
