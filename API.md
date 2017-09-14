# ユーザー情報（User）

## GETの場合

### URL

/api/users (全件取得）

/api/users/\<id\>（\<id\>のみの情報を取得）

### レスポンスのjsonの例（1件のみ取得の場合）

```js
{"data": {
    "userid": "shumpei417",
    "username": "しいな",
    "bio": "初心者です。よろしくお願いします。",
    "icon": "BA42...", //base64でエンコードした画像ファイル
    "level": 0, //レベルを数値で指定
    "password": "aaa", //現段階では使わない
    "registerd_at": "2017-09-14T15:16:24.967780", //登録日時
    "post_ids": [19,14,...], //投稿のidのリスト、新しい順
    "comment_ids": [63,22,...] //コメントのidのリスト、使わない？
}}
```

## POSTの場合

### URL

/api/users

### 送信するjsonの例

```js
{"user": {
    "userid": "shumpei417",
    "username": "しいな",
    "bio": "初心者です。よろしくお願いします。",
    "icon": "BA42...", //base64でエンコードした画像ファイル
    "level": 0, //レベルを数値で指定
    "password": "aaa" //現段階では使わないので適当に指定
}}
```

最初が"user"であることに注意

# 投稿情報（Post）

## GETの場合

### URL

/api/posts (全件取得）

/api/posts/\<id\>（\<id\>のみの情報を取得）

### レスポンスのjsonの例（１件のみ取得の場合）

```js
{"data": {
    "title": "からあげ",
    "description": "見事に失敗した",
    "image": "BA42...", //base64でエンコードした画像ファイル
    "cheer": 17, //応援数
    "tags": ["からあげ","ひどい"], //タグのリスト
    "user_id": 7, //投稿したユーザのid
    "registerd_at": "2017-09-14T15:16:24.967780", //登録日時
    "comment_ids": [63,22,...] //コメントのidのリスト、新しい順
}}
```

## POSTの場合

### URL

/api/posts

### 送信するjsonの例

```js
{"post": {
    "title": "からあげ",
    "description": "見事に失敗した",
    "image": "BA42...", //base64でエンコードした画像ファイル
    "tags": ["からあげ","ひどい"], //タグのリスト
    "user_id": 7 //投稿するユーザのid
}}
```

最初が"post"であることに注意

# コメント情報（Comment）

## GETの場合

### URL

/api/comments (全件取得）

/api/comments/\<id\>（\<id\>のみの情報を取得）

### レスポンスのjsonの例（１件のみ取得の場合）

```js
{"data": {
    "text": "唐揚げは油で揚げるといいよ",
    "user_id": 7, //投稿したユーザのid
    "post_id": 13, //コメントがついた投稿のid
    "registerd_at": "2017-09-14T15:16:24.967780", //登録日時
}}
```

## POSTの場合

### URL

/api/comments

### 送信するjsonの例

```js
{"comment": {
    "text": "唐揚げは油で揚げるといいよ",
    "user_id": 7, //投稿するユーザのid
    "post_id": 13, //コメントをつける投稿のid
}}
```

最初が"comment"であることに注意