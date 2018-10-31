設定値はすべて最新のリリース [![GitHub release](https://img.shields.io/github/release/SlashNephy/Tweetstorm.svg)](https://github.com/SlashNephy/Tweetstorm/releases) に基づいています。旧版のサポートはしません。

config.json
```yml
{
    "host": "127.0.0.1",
    "port": 8080,
    "skip_auth": false,
    "accounts": [
        {
            "ck": "CONSUMER_KEY",
            "cs": "CONSUMER_SECRET",
            "at": "ACCESS_TOKEN",
            "ats": "ACCESS_TOKEN_SECRET",
            "token": "YOUR_SECRET",
            "list_id": 200000000000
        }
    ]
}
```

## Root

| 型 | キー | 説明 | 必須? | デフォルト値 |
|:--:|:--|:--|:--:|:--:|
|String?|host|サーバを起動するホスト|No|127.0.0.1|
|Int?|port|サーバを起動するポート番号|No|8080|
|String?|log_level|ログレベル(※1)|No|info|
|Int?|max_connections|受け付ける最大の同時接続数|No|`accounts.size * 2`|
|Int|parallelism |Tweetstormの並列処理数|No|`maxOf(1, Runtime.getRuntime().availableProcessors() / 2)`|
|Boolean?|skip_auth|UserStreamに接続する際, ユーザIDが一致していれば認証完了とみなします(※2)|No|`false`|
|List\<Account\>|accounts|アカウント定義の配列|Yes|-|

(※1) = 利用可能なログレベルは, `all`, `trace`, `debug`, `info`, `warn`, `error` で デフォルト値はinfoです。  
(※2) = これを`true`にする場合, 例えばアカウント定義にKrileの`ck`, `cs`, `at`, `ats`を設定していても, 同じアカウントであればTweenなど別クライアントからでも接続できるようになります。ただし, これはセキュリティ上の問題となりうるので接続したいクライアントの資格情報を直接確認できない場合以外は`false`のままにしておくことをおすすめします。

## Account

| 型 | キー | 説明 | 必須? | デフォルト値 |
|:--:|:--|:--|:--:|:--:|
|String|ck|Consumer Key (※3)|Yes|-|
|String|cs|Consumer Secret (※3)|Yes|-|
|String|at|Access Token (※3)|Yes|-|
|String|ats|Access Token Secret (※3)|Yes|-|
|String?|token|Account-Token (※4)|No|null|
|Long?|list_id|タイムラインとみなすリストの数値ID (※5)|No|null|
|Boolean?|enable_direct_message|ストリーミングでDMを流すかどうか|No|`true`|
|Boolean?|enable_friends|ストリーミング開始時にフレンドIDを流すかどうか|No|`true`|
|Boolean?|enable_activity|ストリーミングでアクティビティを流すかどうか (※6)|No|`false`|
|Boolean?|enable_sample_stream|ストリーミングでSampleStreamを流すかどうか|No|`false`|
|Boolean?|sync_list_following|リストにフォローユーザを同期するかどうか (※7)|No|`false`|
|Boolean?|sync_list_include_self|リストに自分も追加するかどうか (※7)|No|`true`|
|String?|t4i_at|Twitter for iPhoneのAccess Token (※6)|No|null|
|String?|t4i_ats|Twitter for iPhoneのAccess Token Secret (※6)|No|null|
|List\<String\>|filter_stream_tracks|FilterStreamで取得したい検索ワード配列|No|[]|
|List\<Long\>|filter_stream_follows|FilterStreamで取得したいユーザID配列|No|[]|
|Int?|list_timeline_refresh|Listタイムラインの取得間隔(ミリ秒)|No|1500|
|Int?|home_timeline_refresh|Homeタイムラインの取得間隔(ミリ秒)|No|7500|
|Int?|user_timeline_refresh|Userタイムラインの取得間隔(ミリ秒)|No|1500|
|Int?|mention_timeline_refresh|Mentionタイムラインの取得間隔(ミリ秒)|No|3000|
|Int?|direct_message_refresh|DMの取得間隔(ミリ秒)|No|7500|
|Int?|activity_refresh|アクティビティの取得間隔(ミリ秒)|No|8000|

(※3) = DNSオーバライド等をする際 `ck`, `cs`, `at`, `ats`の資格情報は UserStreamを流したいクライアント内で使用する資格情報が必要です。つまりKrileで使うならKrileで使っている`ck`, `cs`, `at`, `ats`が必要です。ただし, 上述の通り`skip_auth`オプションを追加することで同一アカウントの資格情報であれば接続可能になります。  
(※4) = Account-Token認証で使用するトークンを指定します。skip_authが無効で 認証情報が一致しなかった場合トークンの入力を求められます。トークンはアカウントごとに指定します。`token`がnullの場合そのような状況でストリーミングすることはできません。    
(※5) = 指定されない場合はHomeタイムライン(15回/15分)を取得します。ただし更新頻度はかなり低いためおすすめできません。フォローしているユーザをリストに入れておき, そのリストを利用することをおすすめします。   
(※6) = アクティビティを有効化するには `Twitter for iPhone`のアクセストークンが必要です。https://nephy.jp/pin 等で取得して`t4i_at`, `t4i_ats`に値を設定します。   
(※7) = リストIDが指定されている場合, 有効にするとフォローユーザをリストに同期します。また `sync_list_include_self` オプションを有効にすることでリストに自分も追加するようになります。(非公開アカウントでは追加できません)