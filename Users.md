### [ユーザー登録]
```
POST http://localhost:3000/sign_up
Content-Type: application/json
```

```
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
```

```


* email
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
```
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

```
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

```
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