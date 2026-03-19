# Baozi Store API

API REST para controle de clientes, produtos e pedidos da Baozi Store, uma loja de pão chinês.

## Tecnologias
- Java 17
- Spring Boot 3.2.0
- Spring Data JPA
- H2 Database (em memória)

## Diagrama de Caso de Uso

![Diagrama de Caso de Uso](diagrama_caso_uso.png)

## Como Rodar

1. Tenha o Java 17 instalado na máquina
2. Abra o terminal na pasta do projeto
3. Execute:
```
.\mvnw.cmd spring-boot:run
```

A aplicação sobe na porta 8080.

## Endpoints

### Clientes
- POST http://localhost:8080/clientes - Criar cliente
- GET http://localhost:8080/clientes - Listar todos
- GET http://localhost:8080/clientes/{id} - Buscar por ID
- DELETE http://localhost:8080/clientes/{id} - Deletar

### Produtos
- POST http://localhost:8080/produtos - Criar produto
- GET http://localhost:8080/produtos - Listar todos
- GET http://localhost:8080/produtos/{id} - Buscar por ID
- DELETE http://localhost:8080/produtos/{id} - Deletar

### Pedidos
- POST http://localhost:8080/pedidos - Criar pedido
- GET http://localhost:8080/pedidos - Listar todos
- GET http://localhost:8080/pedidos/{id} - Buscar por ID
- DELETE http://localhost:8080/pedidos/{id} - Deletar

## Exemplos de JSON

### Criar Cliente
```json
{
  "nome": "Flavio dos Santos Junior3574402",
  "clienteDesde": "2024-01-15"
}
```

### Criar Produto
```json
{
  "nome": "Baozi de Carne",
  "preco": 5.50,
  "estoque": true
}
```

### Criar Pedido
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 10
}
```

## Console do Banco H2
Acesse: http://localhost:8080/h2-console
- JDBC URL: jdbc:h2:mem:baozistore
- Username: sa
- Password: (deixe em branco)
