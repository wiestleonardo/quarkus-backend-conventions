# Estilo de código

## Linhas em branco

Use linhas em branco para separar blocos lógicos — cada etapa de um fluxo fica visualmente isolada, facilitando entender o que acontece em cada fase.

```java
public void processarPedido(Pedido pedido) {

    validarPedido(pedido);

    calcularTotal(pedido);
    aplicarDescontos(pedido);

    salvarPedido(pedido);
    enviarConfirmacao(pedido);
}
```

Convenção da equipe:
- A **primeira linha** de qualquer bloco (método, `for`, `if`, `else`, `switch case`) fica em branco.
- O **final** do método não deve ter linha em branco antes do fechamento — exceto em interfaces, DTOs e models.

## Nomenclatura geral

- Nomes claros e consistentes: `clienteAtivo`, `buscarPorId`.
- `camelCase` para variáveis e métodos, `PascalCase` para classes.
- Um bom nome é longo o suficiente para comunicar o que o item faz, sem virar um parágrafo.
- Não abrevie variáveis (evite `info`, `prod`, `cli`, `num`, `cod`, `emp`, `str`, `pro`).
- DTOs sempre no singular.
- Quando um método recebe tanto a versão singular quanto a plural de um atributo, use o prefixo `lista` na plural para diferenciar: `codigoProduto` e `listaCodigoProduto`.

## Comentários

Comente o **porquê**, nunca o **como** — o código já mostra o como.

```java
// RUIM
int idade = 30; // define idade como 30

// BOM
// Idade mínima para cadastro
int idadeMinima = 30;
```

Nunca deixe código comentado morto no repositório — remova, o histórico do git já preserva isso.

## Javadoc

- Documente na **interface**, não na implementação — assim a documentação fica visível para quem depende da interface.
- Não repita o que já está óbvio pelo nome da classe/método.
- Frases completas, linguagem técnica adequada.
- Revise o texto com apoio de IA antes de commitar.

## Logs

Use **sempre** `io.quarkus.logging.Log` (do próprio Quarkus) — nunca outro framework de log (SLF4J, Log4j, `java.util.logging.Logger`) e nunca `System.out.print`/`System.err.print`, em nenhuma camada, incluindo classes `Util`. Se você achar `Logger` de outra lib em código legado, é divergência a corrigir quando tocar naquele arquivo, não padrão a seguir.

Mensagens claras, com identificadores úteis (IDs, status) — **nunca dados sensíveis** (senha, token).

**Toda rotina crítica ou importante do negócio precisa ter log** — não é opcional "se sobrar tempo". Se um fluxo decide algo que impacta dinheiro, autenticação, segurança ou integração externa, ele tem que deixar rastro (`Log.info`/`Log.warn`/`Log.error` conforme o caso) para dar para investigar depois sem precisar reproduzir o problema.

```java
public void autenticarUsuario(String email) {

    Log.infof("Iniciando autenticação para o usuário com email: %s", email);

    try {

        Usuario usuario = usuarioService.buscarPorEmail(email);

        if (usuario == null) {

            Log.warnf("Usuário não encontrado: %s", email);
            return;
        }

        Log.debugf("Usuário encontrado com ID: %s", usuario.getId());

        autenticar(usuario);

        Log.infof("Usuário %s autenticado com sucesso", usuario.getId());
    } catch (Exception e) {

        Log.error("Erro ao autenticar usuário", e);
    }
}
```

```java
// RUIM
Log.info("Autenticando: " + email);
Log.info("Senha digitada: " + senha); // dado sensível vazando no log
```

Regras:
- `Log.debug()` — detalhes técnicos, só em dev/ambiente controlado.
- `Log.info()` — eventos normais (início/fim de processo).
- `Log.warn()` — situação inesperada, mas não fatal.
- `Log.error()` — exceções/falhas, sempre passando o `Throwable` para preservar o stack trace.
- Prefira `Log.infof()`/`Log.debugf()` (interpolação seguindo `%s`) em vez de concatenação `+`.
- Nunca logar senha, token ou dado sensível.
- Nunca `System.out.print`/`System.err.print` — nem para debug temporário (some antes do commit, ou vira ruído em produção).
- Nunca outro framework de log além de `io.quarkus.logging.Log` — nem em classe `Util`, nem em código "técnico" que pareça fora da camada de negócio.

## Texto fixo e valores fixos

**Texto fixo (mensagens):** nunca hardcode a string no meio do código. Defina em `messages_pt_BR.properties`/`messages.properties`, crie a chave correspondente no enum `CloudMessage`, e recupere com `MessageBuilder`:

```java
// BOM
eveInutilizarDTO.setJustificativa(MessageBuilder.getMessage(CloudMessage.MSG_PADRAO_INUTILIZACAO));

// EVITE
eveInutilizarDTO.setJustificativa("Inutilizado por pulo de numeração ou rejeição do documento.");
```

**Valor fixo (número mágico):** sempre uma constante nomeada, nunca um literal solto no meio de uma condição:

```java
// RUIM
if (tentativas > 3) { ... }

// BOM
private final Integer TENTATIVAS_LOGIN_LIMITE = 3;

if (tentativas > TENTATIVAS_LOGIN_LIMITE) { ... }
```

Isso vale para número mágico de qualquer tipo — se o valor fixo fosse monetário (ex. limite de saldo), o campo seria `BigDecimal`, não `Integer`, conforme a tabela de tipos de dados no `SKILL.md`.

Ver também a seção "Números mágicos e constantes" no `SKILL.md` para `LongUtil`/`BigDecimalUtil`.

## Testes

- Cubra sempre os casos principais e relevantes de cada fluxo.
- Ao corrigir um bug, avalie criar um teste unitário/integração que valide o fluxo corrigido, para travar regressão.
- Nome do método de teste descreve o que ele faz e no que resulta:
  - Termina em `Falha` quando o teste espera um erro: `salvarProdutoSemDescricaoFalha()`.
  - Termina em `Sucesso` quando o teste espera sucesso: `salvarProdutoSucesso()`.
- Assertions corretas:
  - Comparar objetos: `assertEquals`, nunca `assertTrue(a.equals(b))`.
  - Validar valor falso: `assertFalse`, nunca `assertTrue` com negação.
  - Comparar `BigDecimal`: `assertTrue` chamando `BigDecimalUtil.igual(a, b)` (nunca `equals` direto — `BigDecimal` compara escala além do valor).

## Enumeradores

- O atributo do valor bruto se chama sempre `value`.
- Anote o enum com `@AllArgsConstructor` e `@Getter`.
- Quando for necessário obter o enum a partir de um valor bruto, o método se chama `fromValue(tipoDado valor)`.

## Tipos de dados

Priorize sempre tipos wrapper (`Long`, `Boolean`, `Integer`) no lugar do tipo primitivo correspondente (`long`, `boolean`, `int`) — permite representar ausência de valor (`null`) e mantém consistência com o resto da base.

## Reuso — nada de função isolada, sempre um Util

Se você escreveu (ou está prestes a escrever) uma lógica que não é específica de uma única classe — parse/formatação de data, manipulação de string, comparação null-safe, arredondamento — **não a deixe como método privado isolado, duplicado depois em outra classe**. Extraia para um utilitário estático e reutilizável.

Antes de criar um Util novo, verifique se já existe um utilitário estabelecido que se encaixa e adicione o método lá — os utilitários já existentes na base cobrem a maior parte dos casos comuns:
- `LongUtil` — comparação null-safe e constantes numéricas nomeadas (`ZERO`, `UM`, ...).
- `BigDecimalUtil` — comparação null-safe e constantes de valor monetário.
- `ListUtil` — checagens de lista (`isNullOrEmpty`, etc.).
- `MapUtil` — checagens e operações comuns de `Map`.
- `DateUtil` — parse/formatação de data.
- `StringUtil` — manipulação de string.

Regras:
1. Sempre prefira o Util já existente que se encaixa no assunto — não reimplemente `isNullOrEmpty` de novo dentro de um Service porque "é só uma linha".
2. Só crie uma classe `XxxUtil` nova quando o assunto for **realmente específico** e nenhum Util existente cobrir (ex.: nada de `DateUtil2` ou `DateUtilNovo` — se `DateUtil` já existe, o método de data entra nele; só crie um Util novo para um tipo/domínio que ainda não tem um).
3. Nomeie a classe pelo tipo/assunto que ela centraliza, sufixo `Util`, métodos estáticos, sem estado.

```java
// RUIM — lógica de formatação de data duplicada dentro do Service
private String formatarData(LocalDate data) {
    return data.format(DateTimeFormatter.ofPattern("dd/MM/yyyy"));
}

// BOM — centralizado, reutilizável por qualquer classe
DateUtil.formatar(data, "dd/MM/yyyy");
```

## Performance e build nativo (GraalVM) — sempre verificar

Toda classe/método novo merece duas perguntas antes de ser dado como pronto:

1. **Isso tem custo de performance que eu não considerei?** Loop dentro de loop processando lista grande, query dentro de loop (N+1), conversão redundante entre DTO/VO/Projection, chamada bloqueante segurando uma conexão/thread por mais tempo que o necessário (ex.: chamada de rede dentro de um escopo transacional) — vale revisar antes de aceitar como pronto, não só depois que o problema aparecer em produção.
2. **Isso builda em modo nativo Quarkus (GraalVM)?** Reflection sem `@RegisterForReflection` na classe envolvida quebra em runtime nativo mesmo passando na build JVM normal (ver seção de anotações Jackson/Quarkus). Isso vale para qualquer classe nova que entre em serialização JSON, resultado de query nativa, ou qualquer mecanismo que dependa de reflection — não é só "responsabilidade do DTO", é responsabilidade de quem introduziu a classe. Ao adicionar algo que usa reflection, proxy dinâmico, ou carregamento de classe por nome, teste (ou pelo menos avalie) o impacto na build nativa antes de considerar a mudança concluída.

## Versão da linguagem — use recursos de Java 21+

Projetos novos devem partir de Java 21 (ou superior) e aproveitar os recursos da linguagem quando fizerem o código mais claro — não force o uso, mas prefira o recurso moderno quando ele for a forma natural de resolver o problema:
- **Virtual threads** (`Thread.ofVirtual()`, `Executors.newVirtualThreadPerTaskExecutor()`) no lugar de pool de threads de plataforma para trabalho bloqueante de alta concorrência — ver seção "Threads e virtual threads".
- **Pattern matching for switch** e **records** para hierarquias de dados fechadas e objetos de valor imutáveis.
- **Text blocks** (`"""`) para SQL nativo ou JSON literal multi-linha, quando não estiver usando o padrão `StringBuilder` (ver `banco-de-dados.md`).
- **`var`** para tipo local óbvio pelo lado direito da atribuição, sem abrir mão de clareza.

Importante: o padrão de DTO como classe Lombok (`@Getter @Setter @NoArgsConstructor @AllArgsConstructor` + `@RegisterForReflection`, nunca `record`) documentado em `camadas-e-nomenclatura.md` nasceu de projetos em Java 11, onde `record` não existia. Em projeto novo com Java 21+, `record` é uma opção válida para DTO imutável simples — mantenha `@RegisterForReflection` se a classe passar por serialização JSON/query nativa.

## Tamanho de métodos

Um método bom costuma ter no máximo 20-30 linhas e faz uma única coisa (SRP). **50 linhas é o limite — passou disso, quebre.**

Quando o método ultrapassa o limite, existem dois caminhos, dependendo da natureza do que está sendo extraído:
- **Método privado**, quando o trecho extra é só um passo do mesmo fluxo/responsabilidade (ex. montar um objeto de retorno, validar um campo específico) — continua fazendo parte da mesma responsabilidade do Service atual.
- **Service isolado**, quando o trecho representa uma responsabilidade própria e nomeável, que poderia ser reusada por outro fluxo ou evoluir sozinha (ex. `AntifraudeService` chamado por `LoginService` — ver `camadas-e-nomenclatura.md`). Se a única razão de extrair fosse "o método ficou grande", sem existir uma responsabilidade coesa por trás, o caminho certo é método privado, não um Service novo criado só para reduzir linha.

```java
// Ruim
void processarPedido(Pedido pedido) {
    // calcula frete
    // aplica descontos
    // valida estoque
    // salva no banco
    // envia notificação
}

// Bom
void processarPedido(Pedido pedido) {

    calcularFrete(pedido);
    aplicarDescontos(pedido);
    validarEstoque(pedido);
    salvarPedido(pedido);
    notificarCliente(pedido);
}
```

Extraia blocos de lógica em métodos privados com nomes claros em vez de deixar tudo em um único método grande.

## Lambdas e coleções

Dentro de lambda, prefira method reference a lambda explícita:

```java
// Evite
produtos.stream().map(produto -> produto.getDescricao());

// Prefira
produtos.stream().map(ProdutoDTO::getDescricao);
```

Ao instanciar coleção, declare o tipo genérico só do lado esquerdo:

```java
// Evite
List<NivelHubDTO> lista = new ArrayList<NivelHubDTO>();

// Prefira
List<NivelHubDTO> lista = new ArrayList<>();
```

## Anotações Jackson/Quarkus

| Anotação | Quando usar |
|---|---|
| `@RegisterForReflection` | Em qualquer classe que passe por conversão JSON↔objeto ou query nativa→DTO, **só onde realmente é usada** (build nativo GraalVM falha em runtime sem ela nas classes envolvidas). |
| `@JsonIgnore` | Para ignorar um atributo na serialização do JSON. |
| `@JsonInclude(JsonInclude.Include.NON_NULL)` | Para omitir campos nulos na serialização do JSON. |
| `@JsonProperty("totalAnterior")` | Para mapear um atributo quando o nome no JSON difere do nome do campo no DTO. |

## Configuração por ambiente

- Configuração que muda de um ambiente para outro deve ser extraída para o `Dockerfile` específico do ambiente, em vez de alterar o `application.properties` diretamente em cada branch (evita divergência acidental na sincronização entre branches).
- Organize o `application.properties` em blocos por assunto (bloco de config de banco de dados, bloco de config de sessão, etc.) em vez de intercalar entradas de assuntos diferentes.

## Threads e virtual threads

A stack é **imperativa/bloqueante** por padrão (sem Mutiny/`Uni`) — o container já gerencia o pool de worker threads para cada requisição, então não crie `Thread`/`Executor` solto no meio de service/repository sem necessidade.

Quando um trecho específico é um **recurso crítico de desempenho** (processamento paralelo pesado, batch de alta concorrência, multi-tenant consultando várias bases em paralelo) e realmente precisa de controle manual de thread, isole esse código num pacote próprio em vez de espalhar `Executor`/`Thread` pelo meio de service/repository:

```
br.com.<projeto>.thread
```

Nesse pacote:
- Prefira **virtual threads** (Java 21+: `Executors.newVirtualThreadPerTaskExecutor()`, `Thread.ofVirtual().start(...)`) a pool de threads de plataforma para trabalho bloqueante de alta concorrência — menor custo de contexto, sem precisar dimensionar pool manualmente.
- Documente claramente (Javadoc/comentário) por que aquele trecho precisa de controle manual de thread — não é o caminho default, é uma exceção justificada por desempenho.
- Mantenha esse código isolado do restante da regra de negócio — o service/repository que consome esse pacote não deve conhecer detalhe de thread, só o contrato exposto (retorno síncrono, `Future`, ou callback).

## Transações com banco de dados — cuidado redobrado

Transação é um dos pontos onde erro sutil vira inconsistência de dados em produção — revise com atenção redobrada sempre que uma mudança tocar o escopo transacional:

- Demarque a transação com `@Transactional` (Jakarta/CDI) cobrindo **exatamente** a operação atômica — nem menos (deixando uma escrita fora da transação) nem mais (transação larga demais segurando lock/conexão por tempo desnecessário).
- Não aninhe transações manualmente — se um fluxo precisa compor múltiplas operações atômicas, resolva na camada de orquestração (o service orquestrador) chamando um único método transacional, não abrindo uma transação dentro de outra.
- Ao usar SQL nativo (JDBC/`Connection`): quando mais de um `PreparedStatement` precisa ser atômico, mantenha-os na mesma `Connection` sob a mesma transação (`@Transactional` do container, ou `setAutoCommit(false)` + `commit()`/`rollback()` explícitos) — nunca abra uma `Connection` nova por statement esperando que "rodar em sequência" seja o mesmo que ser atômico.
- Ao usar Panache: `persist` dentro do escopo `@Transactional` é suficiente na maioria dos casos — force um `flush()` manual só quando precisar do dado commitado imediatamente dentro do mesmo fluxo (ex.: leitura subsequente que depende do id gerado).
- Nunca ignore ou generalize (`catch (Exception e) {}`) uma falha dentro de bloco transacional — deixe propagar para o rollback acontecer; um `catch` silencioso ali mascara dado parcialmente salvo.
- **Chamada a Facade (I/O externo) nunca dentro do escopo `@Transactional`** — **independente da ordem** em que Facade e Repository aparecem no fluxo. Vale tanto para "salva → notifica" (Facade depois do commit) quanto para "consulta externa → decide → salva" (Facade antes da escrita, ex. consultar um bureau de crédito para decidir e só então persistir a decisão): em nenhum dos dois casos o round-trip de rede do Facade pode ficar dentro do mesmo escopo transacional que a escrita no Repository — é a mesma "transação larga demais" do primeiro bullet acima, só que ocupando o tempo de espera pela resposta externa em vez do tempo de outra query. Separe sempre em passos distintos: a chamada ao Facade (antes ou depois, conforme o fluxo exigir) fica fora de qualquer `@Transactional`; só a escrita no Repository entra no escopo transacional. Se uma chamada de Facade **pós**-commit falhar, trate como falha pós-commit (log, fila de retry, compensação) — não tente "desfazer" a transação que já commitou.
- **Cuidado com auto-invocação de proxy CDI**: se você dividir o método transacional e o método orquestrador na mesma classe, chamar o método transacional via `this.metodoTransacional(...)` **não passa pelo proxy do CDI** e a anotação `@Transactional` é ignorada silenciosamente. Prefira colocar o método transacional numa classe diferente que já existe naturalmente na cadeia — o Repository é o lugar certo na maioria dos casos, já que o Service orquestrador chama o Repository de qualquer forma. Só recorra a injetar a própria classe via `@Inject` (auto-injeção) quando não houver essa fronteira natural de classe para hospedar o método transacional.
