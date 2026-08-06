# Banco de dados e SQL

## Comandos SQL sempre em caixa alta

Use os comandos SQL em maiúsculas em toda query nativa, inclusive dentro do Java (`StringBuilder`). Separar visualmente comando (`SELECT`, `FROM`, `WHERE`, `JOIN`) de nomes de tabela/coluna/alias melhora leitura, manutenção e debugging, e segue o padrão de mercado das ferramentas de modelagem e IDEs SQL.

```sql
SELECT
    id,
    nome
FROM
    tb_pessoa pessoa
INNER JOIN tb_fulano fulano ON
    fulano.cd_pessoa = pessoa.id_pessoa
WHERE
    status = 'ATIVO'
```

**Formatação no DBeaver:** cole o script, selecione o conteúdo e aperte `Ctrl+Shift+F`. Para o DBeaver formatar automaticamente em caixa alta, configure palavras reservadas para maiúsculas em `Janela > Preferências > Editores > Editor SQL > Formatação SQL`.

**Passar SQL formatado para `StringBuilder` via IA:** peça para, mantendo a indentação de cada linha, adicionar o prefixo `sql.append(" ` e o sufixo ` ");` (com o espaço logo depois de `append("` e logo antes de `");`).

## Nomenclatura de estruturas de banco

| Estrutura | Regra | Exemplo |
|---|---|---|
| Tabela | prefixo `tb_` | `tb_comanda` |
| Coluna chave primária | prefixo `id_` | `id_pessoa` |
| Coluna chave estrangeira | prefixo `cd_` | `cd_empresa` |
| Sequencial (sequence) | prefixo `seq_` | `seq_comanda` |
| Índice | sufixo `_idx` | `comanda_idx` |
| Índice único | sufixo `_idx_unq` | `comanda_idx_unq` |
| Constraint de chave estrangeira | `<tabela_origem>_<tabela_destino>_fk` | `promocaoempresa_promocao_fk` |

## SQL no código Java

- Monte a query com `StringBuilder`, nunca concatenação `+` de strings soltas.
- Quebre cada coluna/cláusula em uma linha de `.append(...)` — não junte tudo numa única linha gigante.
- Preserve a indentação do SQL original ao transcrever para `StringBuilder` (facilita comparar o Java com o script rodado no DBeaver).
- Toda coluna de `SELECT` usa `AS nomeCamelCase` batendo com o campo do DTO/Projection de destino — o mapeamento coluna → campo é feito por reflection comparando nomes.

## Nomenclatura de arquivo de migration

- Sem o prefixo "Script".
- Numeração sequencial.
- `PascalCase`.
- Nome deve descrever o que o script faz.

Exemplo: no Eclipse o arquivo aparece como `12 - ColunaCadastroProduto`; o nome do arquivo de migration em si é `ColunaCadastroProduto`.

A numeração sequencial já resolve dependência entre migrations — se a tabela ainda não existe, a criação dela é uma migration anterior na sequência (ex. `10 - CriacaoTabelaPais`), e a alteração (ex. `12 - ColunaSituacaoPais`) vem depois. Nunca assuma dentro de uma migration de alteração que a tabela já existe sem conferir a ordem — cada migration deve poder rodar sozinha, na sequência, sem depender de passos fora do fluxo de migration.
