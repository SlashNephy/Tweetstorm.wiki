config.json
```yml
{
    "host": "127.0.0.1",
    "port": 8080,
    "log_level": "info",
    "skip_auth": false,
    "accounts": [
        {
            "sn": "",
            "id": 1000000000000000,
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
|Int?|threads_per_account|アカウントごとに使用するスレッド数|No|null|
|Boolean?|skip_auth|UserStreamに接続する際, ユーザIDが一致していれば認証完了とみなします(※2)|No|`false`|
|List\<Account\>|accounts|アカウント定義の配列|Yes|-|

(※1) = 利用可能なログレベルは, `all`, `trace`, `debug`, `info`, `warn`, `error` で デフォルト値はinfoです。  
(※2) = これを`true`にする場合, 例えばアカウント定義にKrileの`ck`, `cs`, `at`, `ats`を設定していても, 同じアカウントであればTweenなど別クライアントからでも接続できるようになります。ただし, これはセキュリティ上の問題となりうるので接続したいクライアントの資格情報を直接確認できない場合以外は`false`のままにしておくことをおすすめします。

## Account

| 型 | キー | 説明 | 必須? | デフォルト値 |
|:--:|:--|:--|:--:|:--:|
|String|sn|アカウントのScreen Name (※3)|Yes|-|
|Long|id|アカウントの数値ID|Yes|-|
|String|ck|Consumer Key (※4)|Yes|-|
|String|cs|Consumer Secret (※4)|Yes|-|
|String|at|Access Token (※4)|Yes|-|
|String|ats|Access Token Secret (※4)|Yes|-|
|String?|token|Account-Token (※5)|No|null|
|Long?|list_id|タイムラインとみなすリストの数値ID (※6)|No|null|
|Boolean?|enable_direct_message|ストリーミングでDMを流すかどうか|No|`true`|
|Boolean?|enable_friends|ストリーミング開始時にフレンドIDを流すかどうか|No|`true`|
|Boolean?|enable_activity|ストリーミングでアクティビティを流すかどうか (※7)|No|`false`|
|Boolean?|enable_sample_stream|ストリーミングでSampleStreamを流すかどうか|No|`false`|
|Boolean?|sync_list_following|リストにフォローユーザを同期するかどうか (※8)|No|`false`|
|Boolean?|sync_list_include_self|リストに自分も追加するかどうか (※8)|No|`true`|
|String?|t4i_at|Twitter for iPhoneのAccess Token (※7)|No|null|
|String?|t4i_ats|Twitter for iPhoneのAccess Token Secret (※7)|No|null|
|List\<String\>|filter_stream_tracks|FilterStreamで取得したい検索ワード配列|No|[]|
|List\<Long\>|filter_stream_follows|FilterStreamで取得したいユーザID配列|No|[]|
|Boolean?|mark_via|UserStreamで配信するツイートのviaに`[Tweetstorm]`と付け加えるかどうか|No|`false`|
|Boolean?|mark_vote|UserStreamで配信するツイートが投票であれば投票の情報を付け加えるかどうか (公式キーでのみ動作)|No|`false`|
|Int?|list_timeline_refresh_sec|Listタイムラインの取得間隔(秒)|No|3|
|Int?|home_timeline_refresh_sec|Homeタイムラインの取得間隔(秒)|No|90|
|Int?|user_timeline_refresh_sec|Userタイムラインの取得間隔(秒)|No|3|
|Int?|mention_timeline_refresh_sec|Mentionタイムラインの取得間隔(秒)|No|45|
|Int?|direct_message_refresh_sec|DMの取得間隔(秒)|No|90|
|Int?|activity_refresh_sec|アクティビティの取得間隔(秒)|No|10|

(※3) = ログで表示される名前なので何でも構わないです。Screen Nameと必ずしも一致する必要はありません。  
(※4) = DNSオーバライド等をする際 `ck`, `cs`, `at`, `ats`の資格情報は UserStreamを流したいクライアント内で使用する資格情報が必要です。つまりKrileで使うならKrileで使っている`ck`, `cs`, `at`, `ats`が必要です。ただし, 上述の通り`skip_auth`オプションを追加することで同一アカウントの資格情報であれば接続可能になります。  
(※5) = Account-Token認証で使用するトークンを指定します。skip_authが無効で 認証情報が一致しなかった場合トークンの入力を求められます。トークンはアカウントごとに指定します。`token`がnullの場合そのような状況でストリーミングすることはできません。    
(※6) = 指定されない場合はHomeタイムライン(15回/15分)を取得します。ただし更新頻度はかなり低いためおすすめできません。フォローしているユーザをリストに入れておき, そのリストを利用することをおすすめします。   
(※7) = アクティビティを有効化するには `Twitter for iPhone`のアクセストークンが必要です。https://nephy.jp/pin 等で取得して`t4i_at`, `t4i_ats`に値を設定します。   
(※8) = リストIDが指定されている場合, 有効にするとフォローユーザをリストに同期します。また `sync_list_include_self` オプションを有効にすることでリストに自分も追加するようになります。(非公開アカウントでは追加できません)