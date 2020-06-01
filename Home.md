# 開発者(コントリビューター)向けFAQ
## Q. `app/` と `application/` ディレクトリの違いは？
**A. `app/` は Laravel のコード、`application/` は CodeIgniter のコードです。**

PortalDots は以前 CodeIgniter で書かれていましたが、現在は Laravel への移行を行っています。多くのコードは Laravel へ移行できましたが、スタッフモードなど、一部の画面はまだ CodeIgniter で動いています。

新規機能の開発は原則として Laravel 側で行います。

## Q. ローカル環境で PHP テストを実行するには？
**A. Docker 開発環境を起動した状態で `yarn phpunit` を実行します。**