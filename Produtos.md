Recurso utilizado para operações CRUD relacionadas a produtos

### URL base do recurso:
- `/products`
---

# Índice
- [Adicionar novo produto](#Adicionar-novo-produto)
- [Obter produtos](#Obter-produtos)
- [Obter produto por id](#Obter-produto-por-id)
- [Atualizar produto](#Atualizar-produto)
- [Excluir produto](#Excluir-produto)

# Exemplos de uso

## Adicionar novo produto
Adiciona um novo produto na base de dados

Request
```
POST http://localhost:8000/api/v1/products/register
```

Request body
```
{
  "name": "Esponja",
  "description": "Pacote com 6 esponjas"
}
```

Response
```
{
  "status": "Success",
  "message": "Successfully registered product"
}
```

## Obter produtos
Retorna uma lista contendo informações de todos os produtos

Request
```
GET http://localhost:8000/api/v1/products/getAll
```

Response
```
{
  "status": "Success",
  "message": "Successfully fetched products",
  "products": [
      {
        "id": 1,
        "name": "Esponja",
        "description": "Pacote com 6 esponjas",
        "createdAt": "2024-05-20T23:42:25.155Z",
        "updatedAt": "2024-05-20T23:42:25.155Z"
      }
  ]
}
```

## Obter produto por id
Retorna informações de um produto baseado no id

Request
```
GET http://localhost:8000/api/v1/products/{product_id}
```

Response
```
{
  "status": "Success",
  "message": "Successfully fetched product",
  "product": [
      {
        "id": 1,
        "name": "Esponja",
        "description": "Pacote com 6 esponjas",
        "createdAt": "2024-05-20T23:42:25.155Z",
        "updatedAt": "2024-05-20T23:42:25.155Z"
      }
  ]
}
```

## Atualizar produto
Atualiza informações de um produto já presente na base de dados baseado no id

Request
```
PUT http://localhost:8000/api/v1/auth/products/{product_id}
```

Request body
```
{
  name: "Esponja",
  description: "Pacote com 6 esponjas"
}
```

Response
```
{
  "status": "Success",
  "message": "Successfully updated product"
}
```

## Excluir produto
Exclui um produto presente na base de dados

Request
```
DELETE http://localhost:8000/api/v1/auth/products/delete/{product_id}
```

Response
```
{
  "status": "Success",
  "message": "Successfully deleted product"
}
```