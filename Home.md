# Date-suggester(仮)

3月末リリース予定

「デートプランを5秒で決める。」

デートプランをなかなか決められないあなたに、5秒でデートプランを提案します。

[デモ動画](https://youtu.be/-oIRXczdLGA)
※実際に触れる環境は用意できてません。

[画面遷移図](https://app.flowmapp.com/share/5893c68d5bcd766b769ebc7def8f3229/sitemap/#info)
※重いです。 初期段階の構想で最新のものが用意できておりません。

[使用技術について](https://github.com/quelcode-0-teamA/date-suggester-rails/wiki/%E4%BD%BF%E7%94%A8%E6%8A%80%E8%A1%93%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

[DB・Modelsについて](https://github.com/quelcode-0-teamA/date-suggester-rails/wiki/DB%E3%83%BBModels%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

[メイン処理: デートプラン提案の処理について](https://github.com/quelcode-0-teamA/date-suggester-rails/wiki/%E3%83%87%E3%83%BC%E3%83%88%E3%83%97%E3%83%A9%E3%83%B3%E6%8F%90%E6%A1%88%E3%81%AE%E5%87%A6%E7%90%86%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

## APIドキュメント

[Users API Guide](https://github.com/quelcode-0-teamA/date-suggester-rails/wiki/01.-Users)

[MyPlans API Guide](https://github.com/quelcode-0-teamA/date-suggester-rails/wiki/02.-MyPlans)

[Plans API Guide](https://github.com/quelcode-0-teamA/date-suggester-rails/wiki/03.-Plans)

[Plan追加・編集(Admin)](https://github.com/quelcode-0-teamA/date-suggester-rails/wiki/04.-Plan%E8%BF%BD%E5%8A%A0%E3%83%BB%E7%B7%A8%E9%9B%86%E3%81%AEAPI-Guide(Admin))

[Areas API Guide](https://github.com/quelcode-0-teamA/date-suggester-rails/wiki/05.-Areas)


## こだわった部分

### 友達に聞くような感覚で、サクッと提案してくれる
詳細情報を入れてソートするような検索プラットフォームではなく、友達に聞くような言葉でプランを提案してくれるアプリを意識した。

### 提案に必要な情報
#### ユーザー情報
* ユーザーの年齢
* ユーザーがよく行く地域
#### デート情報
* 予算（安い・普通・高い）
* 距離（近い・遠い）
* 時間（昼・夜・1日）
* タイプ（まったり、アクティブ等）

これらの情報を使って、マッチしたデートプランを提案する。

現状は、時間・タイプ以外のパラメータを使った簡素なアルゴリズムになっている。

今後、全部のパラメータを使ってアルゴリズムの精度を上げていきたい。


### 余分な情報、登録などしなくても使える
なるべく余計な情報をいれずにサクッとつかってほしい、そのためにノンログイン状態でもデートを保存できるように一時登録と本登録を分けた。

まず一時登録（ユーザーからは登録の意識をさせない）をして、デバイス間の同期などしたい人は本登録に進む形式にした。

現状は本登録するメリットが伝えられてない、WEBではCookieが消えたら登録したデータが見えないので、ポップアップなので何回か使ったら本登録を促す導線を作る。

