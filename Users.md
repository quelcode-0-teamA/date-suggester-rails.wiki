### [ユーザー登録]

### Facts
```
POST http://localhost:3000/sign_up
Content-Type: application/json
```
### Arguments
```json
{
  "name": "nickname",
  "age": 18,
  "gender": 0,
  "email": "email@example.com",
  "password": "password",
  "password_confirmation": "password"
}
```

### Response
```json
{
  "id": 1,
  "name": "user",
  "email": "email@example.com",
  "token": "aB6LzQKjEzSzgS82zzcjrnPG",
  "created_at": "2020-02-06T04:01:54.000Z",
  "updated_at": "2020-02-06T04:01:54.000Z"
}
```
### Options
gender

0: unknown

1: male

2: female

### Validates
name: presence: true, length: { maximum: 20 }

email: presence: true, uniqueness: { case_sensitive: false }, length: { maximum: 255 }

password: presence: true

password_confirmation: presence: true

### [ユーザーログイン]
```
POST http://localhost:3000/login
Content-Type: application/json
```

```json
{
  "user": {
    "email": "email@example.com",
    "password": "password"
  }
}
```

### [ユーザー情報]
```
GET http://localhost:3000/users/{user_id}
Authorization: Bearer TOKEN_XXXX
```

### [ユーザー編集]
```
PUT http://localhost:3000/users/{user_id}
Content-Type: application/json
Authorization: Bearer TOKEN_XXXX
```

```json
{
  "user": {
    "name": "nickname",
    "age": 18,
    "gender": 1,
    "email": 1,
  }
}
```
### Response
```json
{
  "message": "ユーザーを削除しました"
}
```

### [ユーザー削除]
```
DELETE http://localhost:3000/users/{user_id}
Authorization: Bearer TOKEN_XXXX
```

Data endpoint response payload
```json
{
  "message": "ユーザーを削除しました"
}
```