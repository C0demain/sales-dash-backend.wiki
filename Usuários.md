# Definição
Recurso utilizado para operações básicas relacionadas a usuários, incluindo operações de CRUD e autenticação

### URL base do recurso:
- `/auth`
---

# Índice
- []()
- []()

# Exemplos de uso

### Criar novo usuário
#### Request
```
POST http://localhost:8000/api/v1/auth/register
```

#### Request body
```
{
  name: "User",
  email: "user@gmail.com",
  password: 123,
  cpf: "123456789",
  role: "user"
}
```

#### Response
```
{
  "status": "Success",
  "message": "Successfully registered user"
}
```
#### Dica: para criar um novo usuário administrador mude o atributo `role` de `user` para `admin`
---

### Obter todos os usuários cadastrados
#### Request
```
GET http://localhost:8000/api/v1/auth/users
```

#### Response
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
---

### Obter apenas vendedores cadastrados
#### Request
```
GET http://localhost:8000/api/v1/auth/users/sellers
```

#### Response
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
---

### Obter vendedor por id
#### Request
```
GET http://localhost:8000/api/v1/auth/user/{user_id}
```

#### Response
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
---

### Atualizar informações de usuário
#### Request
```
POST http://localhost:8000/api/v1/auth/user/{user_id}
```

#### Request body
```
{
  name: "newUsername",
  email: "user@gmail.com",
  cpf: "123456789",
  role: "user"
}
```

#### Response
```
{
  "status": "Success",
  "message": "Successfully updated user"
}
```