# API REST – Baozi Store

Java 17 + Spring Boot 3 + Spring Data JPA + H2 (ou MySQL) + JSON.

## Como executar
1. Instale o JDK 17+ e o Maven (ou abra no IntelliJ/Eclipse/VS Code).
2. Na pasta do projeto: `mvn spring-boot:run`
3. API em `http://localhost:8080` | Console H2: `http://localhost:8080/h2-console`
   (JDBC URL: `jdbc:h2:file:./data/baozidb`, usuário `sa`, senha vazia)

Para usar MySQL, edite `src/main/resources/application.properties` (instruções no arquivo).

## Endpoints
| Recurso | POST | GET (todos) | GET /{id} | PUT /{id} | DELETE /{id} |
|---|---|---|---|---|---|
| /clientes | ✔ | ✔ | ✔ | ✔ (opc.) | ✔ |
| /produtos | ✔ | ✔ | ✔ | ✔ (opc.) | ✔ |
| /pedidos  | ✔ | ✔ | ✔ | ✔ (opc.) | ✔ |

## Exemplos de JSON
Cliente: `{"nome": "Lucassilva5342487", "clienteDesde": "2026-11-29"}`
Produto: `{"nome": "Baozi de Carne", "preco": 8.50, "estoque": true}`
Pedido:  `{"cliente": {"id": 1}, "produto": {"id": 1}, "quantidade": 3}`

Ordem de teste: criar Cliente → criar Produto → criar Pedido (usa os ids anteriores).
A collection do Postman está em `postman/BaoziStore.postman_collection.json` (File > Import).
