# DB・Modelsについて

## ER図
![ER図](https://raw.githubusercontent.com/necocoa/img-stock/master/er-date-suggester.jpg)

## Models

### User
```ruby
== Schema Information

Table name: users

 id              :bigint           not null, primary key
 birth_year      :integer          not null
 email           :string
 gender          :integer
 name            :string
 password_digest :string
 token           :string           not null
 created_at      :datetime         not null
 updated_at      :datetime         not null
 area_id         :bigint           not null

Indexes

 index_users_on_area_id  (area_id)
 index_users_on_email    (email) UNIQUE
 index_users_on_token    (token) UNIQUE

Foreign Keys

 fk_rails_...  (area_id => areas.id)
```

一時登録と本登録があるため、`email` `password_digest` のNNを外している

`current_user`の`birth_year` `area_id`をデート提案のパラメータに利用

### Area
```ruby
== Schema Information

Table name: areas

 id         :bigint           not null, primary key
 name       :string           not null
 order      :integer          default("0"), not null
 region     :integer          default("0"), not null
 created_at :datetime         not null
 updated_at :datetime         not null

Indexes

 index_areas_on_order   (order)
 index_areas_on_region  (region)
```

`order`
地域一覧を出す時の順序を調整するため

`region`
地域のソートを「新宿周辺」「渋谷周辺」の粒度にするため


### MyPlan
```ruby
== Schema Information

Table name: my_plans

 id         :bigint           not null, primary key
 created_at :datetime         not null
 updated_at :datetime         not null
 plan_id    :bigint           not null
 user_id    :bigint           not null

Indexes

 index_my_plans_on_plan_id  (plan_id)
 index_my_plans_on_user_id  (user_id)

Foreign Keys

 fk_rails_...  (plan_id => plans.id)
 fk_rails_...  (user_id => users.id)
```

提案されたプランとcurrent_userを紐付ける

登録したプラン一覧取得等に利用

### Spot
```ruby
== Schema Information

Table name: spots

 id          :bigint           not null, primary key
 budget      :integer          not null
 description :text             not null
 name        :string           not null
 tel         :integer
 thumb       :string           default("https://date-suggester.s3-ap-northeast-1.amazonaws.com/spot_default.jpg"), not null
 url         :string
 created_at  :datetime         not null
 updated_at  :datetime         not null
```

デートスポットを貯めるDB

イメージ
* Spot: TOHOシネマ新宿
  * name: TOHOシネマ新宿
  * desctiption: 新宿の大きな映画館
  * budget: 2000
  * url: url...
  * thumb: url...

`tel` `url`は必須ではない（無い場合もあるため）

### Plan
```ruby
== Schema Information

Table name: plans

 id           :bigint           not null, primary key
 description  :string           not null
 thumb        :string           default("https://date-suggester.s3-ap-northeast-1.amazonaws.com/plan_default.jpg"), not null
 title        :string           not null
 total_budget :integer          default("0"), not null
 created_at   :datetime         not null
 updated_at   :datetime         not null
 area_id      :bigint           not null

Indexes

 index_plans_on_area_id       (area_id)
 index_plans_on_total_budget  (total_budget)

Foreign Keys

 fk_rails_...  (area_id => areas.id)
```

デートプランを格納する

イメージ
* Plan: 新宿映画デート
  * title: 新宿映画デート
  * desctiption: 新宿でゆっくり映画デート
  * total_budget: 4000
  * thumb: url...
  * area_id: 7

`total_budget` 紐付いたspotsの合計予算を格納

### PlanSpot
```ruby
== Schema Information

Table name: plan_spots

 id         :bigint           not null, primary key
 order      :integer          not null
 created_at :datetime         not null
 updated_at :datetime         not null
 plan_id    :bigint           not null
 spot_id    :bigint           not null

Indexes

 index_plan_spots_on_plan_id              (plan_id)
 index_plan_spots_on_plan_id_and_order    (plan_id,order) UNIQUE
 index_plan_spots_on_plan_id_and_spot_id  (plan_id,spot_id) UNIQUE
 index_plan_spots_on_spot_id              (spot_id)

Foreign Keys

 fk_rails_...  (plan_id => plans.id)
 fk_rails_...  (spot_id => spots.id)
```

PlanとSpotを紐付ける中間テーブル

`order` スポットに行く順番

イメージ
* Plan: 新宿映画デート
    * Spot: サラダランチ order: 1
    * Spot: TOHOシネマ order: 2
    * Spot: スターバックス order: 3

### UserType
```ruby
== Schema Information

Table name: user_types

 id              :bigint           not null, primary key
 early_or_late   :integer          not null
 standard_budget :integer          not null
 tens_place_age  :integer          not null
 created_at      :datetime         not null
 updated_at      :datetime         not null

Indexes

 index_user_types_on_early_or_late                     (early_or_late)
 index_user_types_on_tens_place_age                    (tens_place_age)
 index_user_types_on_tens_place_age_and_early_or_late  (tens_place_age,early_or_late) UNIQUE
```

5歳ごとの年齢別に予算の基準をマスタとして用意する

ユーザーのbirth_yearから計算して予算を返す


### DateType
```ruby
== Schema Information

Table name: date_types

 id         :bigint           not null, primary key
 name       :string           not null
 created_at :datetime         not null
 updated_at :datetime         not null
```

デートのタイプを入れる 例:まったり、アクティブ等