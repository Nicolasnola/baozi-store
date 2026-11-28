# Baozi Store - API REST

Trabalho de Desenvolvimento Web Back-End (UNINTER).
API REST simples para controle de clientes, produtos e pedidos de uma loja de pãozinho chinês.

**Tecnologias:** Java 17, Spring Boot 3.3, Spring Data JPA, banco H2 (MySQL opcional), Postman.

## Como executar

Pré-requisito: JDK 17 ou superior.

```bash
mvn spring-boot:run
```

Também é possível abrir a pasta na IDE (IntelliJ, Eclipse, VS Code ou STS) e executar a classe
`BaoziStoreApplication`.

A API sobe em `http://localhost:8080`.
Console do banco H2: `http://localhost:8080/h2-console`
(JDBC URL: `jdbc:h2:file:./data/baozidb` / usuário: `sa` / senha: vazia).

## Estrutura (padrão MVC do Spring)

```
src/main/java/com/baozi/store
├── BaoziStoreApplication.java
├── model         -> Cliente, Produto, Pedido (entidades JPA)
├── repository    -> ClienteRepository, ProdutoRepository, PedidoRepository
└── controller    -> ClienteController, ProdutoController, PedidoController
```

## Endpoints

| Recurso  | POST (criar) | GET (listar) | GET por ID       | DELETE           |
|----------|--------------|--------------|------------------|------------------|
| Cliente  | /clientes    | /clientes    | /clientes/{id}   | /clientes/{id}   |
| Produto  | /produtos    | /produtos    | /produtos/{id}   | /produtos/{id}   |
| Pedido   | /pedidos     | /pedidos     | /pedidos/{id}    | /pedidos/{id}    |

### Exemplos de JSON

Cliente (`clienteDesde` é opcional; se omitido, usa a data de hoje):
```json
{ "nome": "Nicolas5261471", "clienteDesde": "2026-11-28" }
```

Produto:
```json
{ "nome": "Baozi de Carne", "preco": 8.50, "estoque": true }
```

Pedido (o cliente e o produto precisam existir):
```json
{ "clienteId": 1, "produtoId": 1, "quantidade": 3 }
```

## Testes no Postman

Importe o arquivo `postman/BaoziStore.postman_collection.json` no Postman.
As requisições já estão na ordem correta de execução.
