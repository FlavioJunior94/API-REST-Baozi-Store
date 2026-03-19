# EXEMPLO FICTÍCIO PARA O PDF

## Descrição da Situação

A Baozi Store é uma pequena loja que vende pão chinês.
Para melhorar a organização do negócio, foi criado um sistema simples para controlar clientes, produtos e pedidos.

Um cliente chamado **Flavio dos Santos Junior3574402** realizou seu cadastro no sistema em 15 de janeiro de 2024.

O produto vendido pela loja chama-se **Baozi de Carne** e é vendido por unidade ao preço de R$ 5,50.

Em um determinado momento, o cliente realizou um pedido de **10 unidades** do produto.

O sistema registra o cliente, o produto comprado e a quantidade solicitada, facilitando o controle da loja.

---

## Dados para os Testes no Postman

### 1. Criar Cliente
**Endpoint:** POST http://localhost:8080/clientes
**Body (JSON):**
```json
{
  "nome": "Flavio dos Santos Junior3574402",
  "clienteDesde": "2024-01-15"
}
```

### 2. Criar Produto
**Endpoint:** POST http://localhost:8080/produtos
**Body (JSON):**
```json
{
  "nome": "Baozi de Carne",
  "preco": 5.50,
  "estoque": true
}
```

### 3. Criar Pedido
**Endpoint:** POST http://localhost:8080/pedidos
**Body (JSON):**
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 10
}
```

---

## Ordem dos Testes para os Prints

1. **POST Cliente** - Criar o cliente Flavio dos Santos Junior3574402
2. **POST Produto** - Criar o produto Baozi de Carne
3. **POST Pedido** - Criar o pedido com 10 unidades
4. **GET Clientes** - Listar todos os clientes
5. **GET Produtos** - Listar todos os produtos
6. **GET Pedidos** - Listar todos os pedidos
7. **GET Cliente por ID** - Buscar cliente ID 1
8. **GET Produto por ID** - Buscar produto ID 1
9. **GET Pedido por ID** - Buscar pedido ID 1
10. **DELETE** - Pode testar deletar qualquer entidade (opcional)

---

## Diagrama de Caso de Uso

```
                    Sistema Baozi Store API
    ┌─────────────────────────────────────────────────────┐
    │                                                     │
    │   ┌──────────────────────────────────────────┐    │
    │   │  Gerenciar Clientes                      │    │
    │   │  - Criar Cliente                         │◄───┼───┐
    │   │  - Listar Clientes                       │    │   │
    │   │  - Buscar Cliente por ID                 │    │   │
    │   │  - Deletar Cliente                       │    │   │
    │   └──────────────────────────────────────────┘    │   │
    │                                                     │   │
    │   ┌──────────────────────────────────────────┐    │   │
    │   │  Gerenciar Produtos                      │    │   │
    │   │  - Criar Produto                         │◄───┼───┤ Usuário
    │   │  - Listar Produtos                       │    │   │ da API
    │   │  - Buscar Produto por ID                 │    │   │
    │   │  - Deletar Produto                       │    │   │
    │   └──────────────────────────────────────────┘    │   │
    │                                                     │   │
    │   ┌──────────────────────────────────────────┐    │   │
    │   │  Gerenciar Pedidos                       │    │   │
    │   │  - Criar Pedido                          │◄───┼───┘
    │   │  - Listar Pedidos                        │    │
    │   │  - Buscar Pedido por ID                  │    │
    │   │  - Deletar Pedido                        │    │
    │   └──────────────────────────────────────────┘    │
    │                                                     │
    └─────────────────────────────────────────────────────┘
```

### Descrição dos Casos de Uso

**Ator:** Usuário da API (Sistema externo ou desenvolvedor)

**Casos de Uso:**

1. **Gerenciar Clientes**
   - Criar Cliente: Cadastra um novo cliente no sistema
   - Listar Clientes: Retorna todos os clientes cadastrados
   - Buscar Cliente por ID: Retorna um cliente específico
   - Deletar Cliente: Remove um cliente do sistema

2. **Gerenciar Produtos**
   - Criar Produto: Cadastra um novo produto no sistema
   - Listar Produtos: Retorna todos os produtos cadastrados
   - Buscar Produto por ID: Retorna um produto específico
   - Deletar Produto: Remove um produto do sistema

3. **Gerenciar Pedidos**
   - Criar Pedido: Registra um novo pedido no sistema
   - Listar Pedidos: Retorna todos os pedidos cadastrados
   - Buscar Pedido por ID: Retorna um pedido específico
   - Deletar Pedido: Remove um pedido do sistema

---

## Especificação da API

### Entidades Criadas

1. **Cliente**
   - id (Long) - Gerado automaticamente
   - nome (String)
   - clienteDesde (LocalDate)

2. **Produto**
   - id (Long) - Gerado automaticamente
   - nome (String)
   - preco (BigDecimal)
   - estoque (Boolean)

3. **Pedido**
   - id (Long) - Gerado automaticamente
   - clienteId (Long)
   - produtoId (Long)
   - quantidade (Integer)

### Endpoints Implementados

**Clientes:**
- POST /clientes - Criar cliente
- GET /clientes - Listar todos
- GET /clientes/{id} - Buscar por ID
- DELETE /clientes/{id} - Deletar

**Produtos:**
- POST /produtos - Criar produto
- GET /produtos - Listar todos
- GET /produtos/{id} - Buscar por ID
- DELETE /produtos/{id} - Deletar

**Pedidos:**
- POST /pedidos - Criar pedido
- GET /pedidos - Listar todos
- GET /pedidos/{id} - Buscar por ID
- DELETE /pedidos/{id} - Deletar
