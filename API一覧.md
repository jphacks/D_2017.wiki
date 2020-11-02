全部認証されているのが前提 => 認証情報からユーザを取得
## カードIDm登録
### URI
/card
### Method
POST
### body
* IDm : カードの識別番号

## 検温取得
### URI
/temperature/body
### Method
GET
### クエリパラメータ
* offset : 開始件数
* count : 取得件数
### 備考
* 自身の体温を取得できるAPI
* 日時が新しい順に取得できる

## 検温登録
### URI
/temperature/body
### Method
POST
### body
* body_temperature : ユーザの体温
### 備考
* 成功時 201

## 部屋一覧
### URI
/rooms
### Method
GET
### 備考
自身が管理者権限を持っている部屋一覧を取得

## 部屋作成
### URI
/rooms
### Method
POST
### body
* name : ルーム名
* limit_number : 最大収容人数
* limit_body_temperature : 許可する最大体温
### 備考
* 成功時 201

## 部屋情報更新
### URI
/rooms/${id}
### Method
PUT
### パスパラメータ
* id : roomId
### body
* name : ルーム名
* limit_number : 最大収容人数
* limit_body_temperature : 許可する最大体温
* allow_shortage : 過去2週間の検温データ欠損を許容するか
### 備考
* 今回は更新しないデータはもとのデータが飛んでくる設計
* 成功時 204

## 申請許可済みメンバー一覧
### URI
/rooms/${id}/members
### Method
GET
### パスパラメータ
* id : roomId
### 備考
部屋に対して管理権限を持つ人しかアクセスできない

## 入室権限申請
### URI
/rooms/${id}/members
### Method
POST
### パスパラメータ
* id : roomId
### 備考
* マジックリンクもアプリ側で別途実装(Deep Linkっていうらしい)
* 成功時 201

## 入室権限申請許可
### URI
/rooms/${roomId}/members/${memberId}
### Method
POST
### パスパラメータ
* roomId : roomId
* memberId : memberId
### body
* is_permited : 許可ならtrue, 拒否はfalse
### 備考
* 成功時 201

## 入室しているメンバー一覧
### URI
/rooms/${id}/members/entered
### Method
GET
### パスパラメータ
* id : roomId

## 入室リクエスト
### URI
/rooms/${id}/members/enter
### Method
POST
### パスパラメータ
* id : roomId
### 備考
* この時に体温、入室権限を確認
* 時間を記録
* 成功時 201

## 退室リクエスト
### URI
/rooms/${id}/members/leave
### Method
POST
### パスパラメータ
* id : roomId
### 備考
* 時間を記録
* 成功時 201