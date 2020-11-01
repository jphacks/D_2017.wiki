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
自身の体温を取得できるAPI
日時が新しい順に取得できる

## 検温登録
### URI
/temperature/body
### Method
POST
### body
* body_temperature : ユーザの体温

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

## 入室権限申請
### URI
/rooms/${id}/members
### Method
POST
### パスパラメータ
* id : roomId
### 備考
マジックリンクもアプリ側で別途実装(Deep Linkっていうらしい)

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
マジックリンクもアプリ側で別途実装(Deep Linkっていうらしい)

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

## 退室リクエスト
### URI
/rooms/${id}/members/leave
### Method
POST
### パスパラメータ
* id : roomId
### 備考
* 時間を記録