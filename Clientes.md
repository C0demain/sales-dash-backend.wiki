Recurso utilizado para operações CRUD relacionadas a clientes

### URL base do recurso:
- `/clients`
---

# Índice
- [Adicionar novo cliente](#Adicionar-novo-cliente)
- [Obter clientes](#Obter-clientes)
- [Atualizar cliente](#Atualizar-cliente)
- [Excluir cliente](#Excluir-cliente)

# Exemplos de uso

## Adicionar novo cliente
Adiciona um novo cliente na base de dados

Request
```
POST http://localhost:8000/api/v1/clients/register
```

Request body
```
{
  name: "Client",
  segment: "Marketing",
  cpf: "123456789"
}
```

Response
```
{
  "status": "Success",
  "message": "Successfully registered client"
}
```

## Obter clientes
Retorna uma lista contendo informações de todos os clientes

Request
```
GET http://localhost:8000/api/v1/clients/getclients
```

Response
```
{
  "status": "Success",
  "message": "Successfully fetched clients",
  "client": [
      {
        "id": 1,
        "name": "Client",
        "segment": "Marketing",
        "cpf": "987.654.321-00",
        "createdAt": "2024-05-20T23:42:25.155Z",
        "updatedAt": "2024-05-20T23:42:25.155Z"
      }
  ]
}
```

## Atualizar cliente
Atualiza informações de um cliente já presente na base de dados baseado no id

Request
```
PUT http://localhost:8000/api/v1/auth/clients/{client_id}
```

Request body
```
{
  name: "Client",
  segment: "Marketing",
  cpf: "123456789"
}
```

Response
```
{
  "status": "Success",
  "message": "Successfully updated client"
}
```

## Excluir cliente
Exclui um cliente presente na base de dados

Request
```
DELETE http://localhost:8000/api/v1/auth/clients/delete/{client_id}
```

Response
```
{
  "status": "Success",
  "message": "Successfully deleted client"
}
```