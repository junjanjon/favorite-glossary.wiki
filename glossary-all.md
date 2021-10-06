
## 楽天市場

Shopping is Entertainment!
たのしい。

5と0のつく日にキャンペーンにエントリーして買うとポイントが上がる。
楽天イーグルスが勝った翌日はポイントが上がる。
買い物するならどちらかの日に買う。

スーパーSALEや買い回りは大きくてお得なキャンペーンらしいが、あまり活用できてない。
セールって難しい。セールに流されない ore kakke-。

ROOM経由で買う。きっと誰かがよろこんでくれる。
楽天市場アプリ経由で買う。ポイントが上がる。

## 楽天ペイ

コンビニで期間限定ポイントを使える手段。
楽天ペイアプリからは Suica にチャージができる。チャージ時にポイントが貯まる。期間限定ポイントはチャージには使えない。

## 楽天ポイント

主に各サービスの初利用など、1000ポイント単位が得られるキャンペーンに挑戦する際はキャンペーン内容を熟読しよう。
ToDoリストにして、エントリーからポイント獲得まで見守ろう。

てきとうにやってしまったときの不安感はすごい。うまくいけば楽しい。なら、ゲーム感覚で楽しむぐらいの気持ち。

## 楽天Rebates

Rebates（リーベイツ）｜あの有名通販サイトやブランド公式ストアでのお買い物でも、楽天ポイントが貯まる！: https://www.rebates.jp

超最高。
Apple・ユニクロをはじめとした、各オンライン公式ストアでの購入時に楽天ポイントバックになる。
公式ストアにお得感を感じたことはこれまでなく敬遠していたが、Rebates の発見でだいぶ利用してもいいかなと思うようになった。

楽天とやりとりしているような公式ストア、と考えるとけっこう公式ストア自体への信頼感も強くなる。

## Kubernetes

Kubernetes または k8s (k + 8 文字 + s)、もしくは短縮形の「kube」。コンテナオーケストレーションツール。
オーケストレーションとはオーケストラから来ている。複数のものを指揮者がまとめるイメージより。
コンテナ同士が連携してサービスを提供する。

### いい記事

[Kubernetes とは | k8s | Red Hat](https://www.redhat.com/ja/topics/containers/what-is-kubernetes)

## Hugo

静的サイトジェネレータ。
go 製。

マークダウンが使える個人 wiki 的な利用を検討している。

### いい記事

[静的サイトジェネレータ「Hugo」と技術文書公開向けテーマ「Docsy」でOSSサイトを作る | さくらのナレッジ](https://knowledge.sakura.ad.jp/22908/)

全部載せで解説してくれている感がすごくいい。

## iptables

ファイアウォール

80 ポートを Jenkins デフォルトの 8080 ポートにリダイレクトするようにする。

```
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```
確認削除方法

```
# -n: ポート番号で表示
# -L: リスト表示
# --line-numbers: ルール番号表示
$ sudo iptables -t nat -nL --line-numbers
Chain PREROUTING (policy ACCEPT)
num  target     prot opt source               destination
1    DOCKER     all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL
2    REDIRECT   tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80 redir ports 8080

# -D {Chain名} {ルール番号}: Chain 内のルール番号のルールを削除
$ sudo iptables -t nat -D PREROUTING 2
```

- 公式
  - `man iptables`
- お役立ち
  - [iptablesの設定方法 — さくらの VPS マニュアル](https://manual.sakura.ad.jp/vps/support/security/iptables.html)


## GraphQL

APIを便利にするやつ。
元は facebook 内部で開発された。

できること

- 取得したいフィールドのみ取得できる。
- 紐付いたデータを一気に取得できる。

### 記事

公式: [GraphQL | A query language for your API](https://graphql.org/)

実際の例 facebook:[概要 - グラフAPI](https://developers.facebook.com/docs/graph-api/overview)

入門: [Apollo ServerとPrismaではじめるGraphQL API開発入門](https://zenn.dev/eringiv3/books/a85174531fd56a)


