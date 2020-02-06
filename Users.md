### [ユーザー登録]
```
POST http://localhost:3000/sign_up
Content-Type: application/json
```

```json
{
  "sign_up_user_params": {
    "name": "nickname",
    "age": 18,
    "gender": 0,
    "email": "email@example.com",
    "password": "password",
    "password_confirmation": "password"
  }
}
```

Data endpoint response payload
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


* email

**validates**

UNIQUE

* gender

0: unknown

1: male

2: female

### [チュートリアルチェック]
```
GET http://localhost:3000/tutorial
Authorization: Bearer TOKEN_XXXX
```
Data endpoint response payload
```json
{
  "tutorial_done": true
}
```
* tutorial_done
true: done
false: not done


### [ユーザーログイン]
```
POST http://localhost:3000/login
Content-Type: application/json
```

```json
{
  "sign_in_user_params": {
    "email": "email@example.com",
    "password": "password"
  }
}
```

### [ユーザー一覧]
```
GET http://localhost:3000/users
Authorization: Bearer TOKEN_XXXX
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
  "user_params": {
    "name": "nickname",
    "profile": "profile"
  }
}
```

### [ユーザー削除]
```
DELETE http://localhost:3000/users/{user_id}
Authorization: Bearer TOKEN_XXXX
```