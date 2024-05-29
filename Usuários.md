Recurso utilizado para operações básicas relacionadas a usuários, incluindo operações de CRUD e autenticação

### URL base do recurso:
- `/auth`
---

# Índice
- [Obter token de autenticação](#Obter-token-de-autenticação)
- [Adicionar novo usuário](#Adicionar-novo-usuário)
- [Obter usuários](#Obter-usuários)
- [Obter vendedores](#Obter-vendedores)
- [Obter usuário por id](#Obter-usuário-por-id)
- [Atualizar usuário](#Atualizar-usuário)
- [Excluir usuário](#Excluir-usuário)

# Exemplos de uso

## Obter token de autenticação
Request
```
POST http://localhost:8000/api/v1/auth/login
```

Request body
```
{
  email: "user@gmail.com",
  password: 123
}
```

Response
```
{
  "status": "Success",
  "message": "Successfully logged in",
  "type": "Bearer",
    "token": "...sfRl1zbHRR1j3SMIWbA1PtKx9cRjraoTupFZG2rBpdY",
    "userId": 1,
    "role": "admin",
    "name": "User"
}
```

## Adicionar novo usuário
### Adicionar um novo vendedor
Request
```
POST http://localhost:8000/api/v1/auth/registerUser
```

Request body
```
{
  name: "User",
  email: "user@gmail.com",
  password: 123,
  cpf: "123456789"
}
```

Response
```
{
  "status": "Success",
  "message": "Successfully registered user"
}
```

### Adicionar um novo gestor
Request
```
POST http://localhost:8000/api/v1/auth/registerAdmin
```

Request body
```
{
  name: "User",
  email: "user@gmail.com",
  password: 123,
  cpf: "123456789"
}
```

Response
```
{
  "status": "Success",
  "message": "Successfully registered user"
}
```

## Obter usuários
Retorna uma lista contendo informações de todos os usuários
Request
```
GET http://localhost:8000/api/v1/auth/users
```

Response
```
{
  "status": "Success",
  "message": "Successfully fetched users",
  "users": [
      {
        "id": 1,
        "name": "User",
        "password": "b0$wkV784ckkJ.jV4FYa0AaTesO81ef4cVa8eXuC8c3m8NE8NcGW/edq",
        "email": "user@gmail.com",
        "cpf": "987.654.321-00",
        "role": "user",
        "createdAt": "2024-05-20T23:42:25.155Z",
        "updatedAt": "2024-05-20T23:42:25.155Z"
      }
  ]
}
```

## Obter vendedores
Retorna uma lista contendo informações apenas de vendedores
Request
```
GET http://localhost:8000/api/v1/auth/users/sellers
```

Response
```
{
  "status": "Success",
  "message": "Successfully fetched users",
  "users": [
     {
       "id": 1,
       "name": "User",
       "password": "b0$wkV784ckkJ.jV4FYa0AaTesO81ef4cVa8eXuC8c3m8NE8NcGW/edq",
       "email": "user@gmail.com",
       "cpf": "987.654.321-00",
       "role": "user",
       "createdAt": "2024-05-20T23:42:25.155Z",
       "updatedAt": "2024-05-20T23:42:25.155Z"
     }
  ]
}
```

## Obter usuário por id
Retorna informações de um usuário baseado no id
Request
```
GET http://localhost:8000/api/v1/auth/user/{user_id}
```

Response
```
{
  "status": "Success",
  "message": "Successfully fetched users",
  "users": [
     {
       "id": 1,
       "name": "User",
       "password": "b0$wkV784ckkJ.jV4FYa0AaTesO81ef4cVa8eXuC8c3m8NE8NcGW/edq",
       "email": "user@gmail.com",
       "cpf": "987.654.321-00",
       "role": "user",
       "createdAt": "2024-05-20T23:42:25.155Z",
       "updatedAt": "2024-05-20T23:42:25.155Z"
     }
  ]
}
```

## Atualizar usuário
Atualiza informações de um usuário já presente na base de dados baseado no id
Request
```
PUT http://localhost:8000/api/v1/auth/user/{user_id}
```

Request body
```
{
  name: "newUsername",
  email: "user@gmail.com",
  cpf: "123456789",
  role: "user"
}
```

Response
```
{
  "status": "Success",
  "message": "Successfully updated user"
}
```

## Excluir usuário
Excluir um usuário presente na base de dados
Request
```
DELETE http://localhost:8000/api/v1/auth/user/{user_id}
```

Response
```
{
  "status": "Success",
  "message": "Successfully deleted user"
}
```