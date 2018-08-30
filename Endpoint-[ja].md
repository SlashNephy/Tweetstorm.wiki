Tweetstormが現在実装しているエンドポイントは次のとおりです。

* GET `/`
  - Tweetstormが稼働している場合メッセージが表示されます。
* GET `/1.1/user.json` (要認証)
  - 従来のUserStreamと同じインターフェイスを提供します。