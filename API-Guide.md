# How to use this API

## ユーザー関連
### [ユーザー登録]
```
POST http://localhost:3000/sign_up
Content-Type: application/json
```

```
{
  "sign_up_user_params": {
    "name": "nickname",
    "email": "email@example.com",
    "password": "password",
    "password_confirmation": "password"
  }
}
```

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

## 出品関連
### [商品一覧]
```
GET http://localhost:3000/items
Authorization: Bearer TOKEN_XXXX
```

### [商品の情報]
```
GET http://localhost:3000/items/{item_id}
Authorization: Bearer TOKEN_XXXX
```

### [出品作成]
```
POST http://localhost:3000/sell
Content-Type: application/json
Authorization: Bearer TOKEN_XXXX
```

```
{
  "item_params": {
    "name": "item name",
    "description": "item description",
    "price": 1000
  }
}
```
priceの幅: 300..9,999,999

### [出品 - コメント一覧]
```
GET http://localhost:3000/{item_id}/messages
Authorization: Bearer TOKEN_XXXX
```

### [出品 - コメント送信]
```
POST http://localhost:3000/{item_id}/messages
Content-Type: application/json
Authorization: Bearer TOKEN_XXXX
```

```
{
  "item_message_params": {
    "text": "message text"
  }
}
```

### [出品編集]
```
PUT http://localhost:3000/sell/edit/{item_id}
Content-Type: application/json
Authorization: Bearer TOKEN_XXXX
```

```
{
  "item_params": {
    "name": "item name",
    "description": "item description",
    "price": 1000
  }
}
```
priceの幅: 300..9,999,999

### [出品再開]
```
PUT http://localhost:3000/mypage/items/activate/{item_id}
Authorization: Bearer TOKEN_XXXX
```

### [出品停止]
```
PUT http://localhost:3000/mypage/items/deactivate/{item_id}
Authorization: Bearer TOKEN_XXXX
```

### [出品削除]
```
DELETE http://localhost:3000/mypage/items/cancel/{item_id}
Authorization: Bearer TOKEN_XXXX
```

### [購入済商品を非表示]
```
PUT http://localhost:3000/mypage/items/dismiss/{item_id}
Authorization: Bearer TOKEN_XXXX
```
取引が完了したもののみ

### [出品した商品 - 出品中]
```
GET http://localhost:3000/mypage/listings/listing
Authorization: Bearer TOKEN_XXXX
```

### [出品した商品 - 取引中]
```
GET http://localhost:3000/mypage/listings/in_progress
Authorization: Bearer TOKEN_XXXX
```

### [出品した商品 - 売却済み]
```
GET http://localhost:3000/mypage/listings/completed
Authorization: Bearer TOKEN_XXXX
```

### [購入した商品 - 取引中]
```
GET http://localhost:3000/mypage/purchase
Authorization: Bearer TOKEN_XXXX
```

### [購入した商品 - 過去の取引]
```
GET http://localhost:3000/mypage/purchased
Authorization: Bearer TOKEN_XXXX
```

## 取引関連
### [商品購入画面]
```
GET http://localhost:3000/transaction/buy/{item_id}
Authorization: Bearer TOKEN_XXXX
```

### [商品購入]
```
POST http://localhost:3000/transaction/buy/done/{item_id}
Content-Type: application/json
Authorization: Bearer TOKEN_XXXX
```

```
{
  "buy_item_params": {
    "price": 1000
  }
}
```
priceがアイテムのpriceと一致すること

### [取引画面]
```
GET http://localhost:3000/transaction/order_status/{item_id}
Authorization: Bearer TOKEN_XXXX
```
TOKEN: purchaser or sellerであること


### [取引 - コメント一覧]
```
GET http://localhost:3000/transaction/order_status/{item_id}/messages
Authorization: Bearer TOKEN_XXXX
```
TOKEN: purchaser or sellerであること

### [取引 - コメント送信]
```
POST http://localhost:3000/transaction/order_status/{item_id}/messages
Content-Type: application/json
Authorization: Bearer TOKEN_XXXX
```

```
{
  "transaction_message_params": {
    "text": "message text"
  }
}
```
TOKEN: purchaser or sellerであること

### [取引 - 決済]
```
PUT http://localhost:3000/transaction/order_status/{item_id}/pay
Authorization: Bearer TOKEN_XXXX
```
TOKEN: purchaserであること

### [取引 - 発送]
```
PUT http://localhost:3000/transaction/order_status/{item_id}/delivery
Authorization: Bearer TOKEN_XXXX
```
TOKEN: sellerであること

### [取引 - 受取]
```
PUT http://localhost:3000/transaction/order_status/{item_id}/receive
Authorization: Bearer TOKEN_XXXX
```
TOKEN: purchaserであること

### [取引 - 評価]
```
POST http://localhost:3000/transaction/order_status/7/review
Content-Type: application/json
Authorization: Bearer TOKEN_XXXX
```

```
{
  "review_params": {
    "text": "review text",
    "evaluation": 1
  }
}
```
TOKEN: purchaser or sellerであること
evaluation: 1=>GOOD, 2=>NOMAL, 3=>BAD
