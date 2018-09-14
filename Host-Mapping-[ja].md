ここの方法以外にも, DNSサーバを自前で建てるなどの手段もあります。

# hostsファイルを編集する場合
## macOS / Linux  
`/etc/hosts` を編集して `userstream.twitter.com` をTweetstormに向けます。
## Windows  
上同様に `C:\Windows\System32\drivers\etc\hosts` を編集します。
## iOS / Android
JailbreakやRoot化などが必要になります。  
作業自体はmacOS / Linuxのときと同様です。

# AdGuard Pro for iOS (240円)を使用する場合
## iOS
App Storeから`AdGuard Pro for iOS`を購入・インストールします。
プライバシー設定からサブスクリプションを追加します。このときURLに上のようなhostsファイルを指定します。Gistなどを利用すると便利です。