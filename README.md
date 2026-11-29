# Baozi Store – API REST

Projeto desenvolvido para a atividade prática da disciplina de Desenvolvimento Web Back End.

## Tecnologias utilizadas

- Java 17
- Spring Boot
- Spring Data JPA
- MySQL 8
- Maven
- Postman

## Banco de dados

O projeto utiliza o banco de dados MySQL chamado `baozi_store`.

Para criar a estrutura do banco:

1. Abra o MySQL Workbench.
2. Execute o arquivo `baozi_store.sql`, disponível neste repositório.
3. Configure o acesso ao banco por meio das variáveis de ambiente `DB_USERNAME` e `DB_PASSWORD`.

## Configuração

Configure as seguintes variáveis de ambiente no sistema:

- `DB_USERNAME`: usuário do MySQL.
- `DB_PASSWORD`: senha do MySQL.

## Como executar

1. Abra o projeto em uma IDE, como IntelliJ IDEA.
2. Certifique-se de que o MySQL esteja em execução.
3. Execute a classe `BaoziStoreApplication`.
4. A API será iniciada na porta `8080`.

## Endpoints

### Clientes
- `POST /clientes` – Cadastrar cliente.
- `GET /clientes` – Listar clientes.
- `GET /clientes/{id}` – Consultar cliente por ID.
- `DELETE /clientes/{id}` – Excluir cliente.

### Produtos
- `POST /produtos` – Cadastrar produto.
- `GET /produtos` – Listar produtos.
- `GET /produtos/{id}` – Consultar produto por ID.
- `DELETE /produtos/{id}` – Excluir produto.

### Pedidos
- `POST /pedidos` – Cadastrar pedido.
- `GET /pedidos` – Listar pedidos.
- `GET /pedidos/{id}` – Consultar pedido por ID.
- `DELETE /pedidos/{id}` – Excluir pedido.

## Autor

Gabriel Santos Figueiredo – RU 5282113
