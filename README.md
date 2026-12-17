# SuperMercado SupriBem — Banco de Dados com Python e SQLite

Projeto em Python utilizando **SQLite** (`sqlite3` da biblioteca padrão) para simular e operar o banco de dados de um supermercado (**SuperMercado SupriBem**), cobrindo criação de tabelas, população inicial, cadastro interativo, atualização/exclusão de registros, consultas com `JOIN` e filtros, além de testes de tratamento de exceções.

## Estrutura do Projeto

- `criar_banco.py` — Cria o arquivo `SuperMercado_SupriBem.db` e define as tabelas `Clientes`, `Produtos`, `Pedidos` e `ItensPedido` com chaves primárias, estrangeiras e restrições (`NOT NULL`, `UNIQUE`).
- `inserir_dados.py` — Popula o banco inicialmente (quando as tabelas estão vazias) com 30 clientes, 30 produtos e 10 pedidos com itens aleatórios, e oferece um menu interativo para cadastrar novos clientes, produtos ou pedidos via terminal.
- `consultas.py` — Executa consultas relacionais (`JOIN`), ordenação, `LIMIT` e filtros por nome de cliente, intervalo de datas (`YYYY-MM-DD`) e nome de produto.
- `modificar_dados.py` — Permite alterar o e-mail de um cliente, excluir um pedido (removendo seus itens de `ItensPedido` antes de apagar o pedido) e excluir itens específicos de um pedido.
- `tratamento_excecao.py` — Demonstra o tratamento de erros do SQLite (`sqlite3.IntegrityError` para campo `NOT NULL` e chave estrangeira com `PRAGMA foreign_keys = ON`, e `sqlite3.OperationalError` para comando SQL inválido).
- `remove_tabelas.py` — Executa `DROP TABLE IF EXISTS` nas tabelas do banco de dados (atenção: apaga estruturas e dados das tabelas removidas).

## Modelo de Dados

- **Clientes:** `id`, `nome` (`NOT NULL`), `email` (`UNIQUE`, `NOT NULL`), `cidade`, `telefone`
- **Produtos:** `id`, `nome` (`NOT NULL`), `preco` (`NOT NULL`), `categoria`
- **Pedidos:** `id`, `data` (`NOT NULL`), `vendedor` (`NOT NULL`), `cliente_id` (FK -> `Clientes.id`)
- **ItensPedido:** `id`, `pedido_id` (FK -> `Pedidos.id`), `produto_id` (FK -> `Produtos.id`), `quantidade` (`NOT NULL`), `valor_unitario` (`NOT NULL`)

## Pré-requisitos

- **Python 3.x** (o módulo `sqlite3` já vem embutido na biblioteca padrão do Python).

## Como Obter e Executar o Projeto

### Opção 1: Baixando o `.zip` pelo navegador
1. Na página do repositório no GitHub, clique em **<> Code** e depois em **Download ZIP**.
2. Extraia o arquivo `.zip` em uma pasta no seu computador.
3. Abra o terminal dentro da pasta extraída e execute os scripts abaixo.

### Opção 2: Clonando via Git
```bash
git clone [https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git](https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git)
cd SEU-REPOSITORIO
