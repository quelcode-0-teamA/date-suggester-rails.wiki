# Users関連のAPI Guide
[ユーザー登録](#ユーザー登録)

[ユーザーログイン](#ユーザーログイン)

[ユーザー情報](#ユーザー情報)

[ユーザー編集](#ユーザー編集)

[ユーザー削除](#ユーザー削除)

## [ユーザー登録]

### Facts
```
POST http://localhost:3000/v1/sign_up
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
* gender

    0: unknown

    1: male

    2: female

### Validates
* name

    presence: true

    length: { maximum: 20 }

* email

    presence: true

    uniqueness: { case_sensitive: false }

    length: { maximum: 255 }

* password

    presence: true

* password_confirmation

    presence: true

## [ユーザーログイン]
### Facts
```
POST http://localhost:3000/v1/login
Content-Type: application/json
```
### Response
```json
{
    "email": "email@example.com",
    "password": "password"
}
```

## [ユーザー情報]
### Facts
```
GET http://localhost:3000/v1/users/{user_id}
Authorization: Bearer TOKEN_XXXX
```
### Response
```json
{
    "name": "nickname",
    "age": 18,
    "gender": 0,
}
```

## [ユーザー編集]
### Facts
```
PUT http://localhost:3000/v1/users/{user_id}
Content-Type: application/json
Authorization: Bearer TOKEN_XXXX
```
### Arguments
```json
{
    "name": "nickname",
    "age": 24,
    "gender": 1,
    "email": "email@example.com",
}
```
### Response
```json
{
    "message": "ユーザーを編集しました"
}
```

## [ユーザー削除]
### Facts
```
DELETE http://localhost:3000/v1/users/{user_id}
Authorization: Bearer TOKEN_XXXX
```
### Response
```json
{
    "message": "ユーザーを削除しました"
}
```