# MyPlan関連のAPI Guide
[マイプラン-提案](#マイプラン-提案)

[マイプラン-決定](#マイプラン-決定)

[マイプラン-変更](#マイプラン-変更)

[マイプラン-削除](#マイプラン-削除)

[マイプラン-一覧](#マイプラン-一覧)

[マイプラン-情報](#マイプラン-情報)

[マイプラン-地図情報](#マイプラン-地図情報)

[マイプラン-カレンダー登録](#マイプラン-カレンダー登録)


## [マイプラン-提案]
さっくりプランやじっくりで選んだ要素をパラメータで送り
もらったパラメータにマッチしたプランを返す
### Facts
```
GET http://localhost:3000/v1/plans
Authorization: Bearer TOKEN_XXXX
```

### Arguments
```json
パラメータで入力文字を送る
→ パラメータを取得してマッチしたプラン返す
移動手段=train
area=tokyo
date_day=2020/02/02
```
### Response
```json
{
    "id": 1,
    "title": "猫カフェ",
    "area": "東京",
    "schedule": "日程",
    "移動手段": "train",
    "thumb": "",
    "spots": [
        {
            "name": "てまりのおうち",
            "時間": "1時間",
            "area": "吉祥寺"
        }
    ]
}
```

## [マイプラン-決定]
提案されたプランを登録する
### Facts
```
POST http://localhost:3000/v1/mypage/plans
Authorization: Bearer TOKEN_XXXX
```
### Arguments
```json
{
    "id": 1,
    "date_day": "日付"
}
```

## [マイプラン-決定(ノンログイン)]
ノンログインでの表示考える

## [マイプラン-変更]
### Facts
```
PUT http://localhost:3000/v1/mypage/plans/:myplan_id
Authorization: Bearer TOKEN_XXXX
```
### Arguments
```json
{
}
```

## [マイプラン-削除]
### Facts
```
DELETE http://localhost:3000/v1/mypage/plans/:myplan_id
Authorization: Bearer TOKEN_XXXX
```
### Response
```json
{
    "message": "デート予定を取り消しました"
}
```

## [マイプラン-一覧]
### Facts
```
GET http://localhost:3000/v1/mypage/plans
Authorization: Bearer TOKEN_XXXX
```
### Response
配列で一覧を返す
```json
[
    {
        "id": 1,
        "title": "猫カフェデート",
        "area": "東京",
        "date_day": "日付"
    },
    {
        "id": 2,
        "title": "カフェめぐり",
        "area": "東京",
        "date_day": "日付"
    }
]
```
## [マイプラン-情報]
### Facts
```
GET http://localhost:3000/v1/mypage/plans/:myplan_id
Authorization: Bearer TOKEN_XXXX
```
### Response
```json
{
    "id": 1,
    "title": "猫カフェデート",
    "area": "東京",
    "date_day": "日付",
    "schedule": "スケジュール",
}
```

## [マイプラン-地図情報]
### Facts
```
GET http://localhost:3000/v1/mypage/plans/:myplan_id/maps
Authorization: Bearer TOKEN_XXXX
```
### Response
```json
{
}
```

## [マイプラン-カレンダー登録]
### Facts
```
POST http://localhost:3000/v1/mypage/plans/:myplan_id/calendar
Authorization: Bearer TOKEN_XXXX
```
### Arguments
```json
{
}
```
