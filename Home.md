# 開発者(コントリビューター)向けFAQ
## Q. Docker 開発環境において `The stream or file "/var/www/html/storage/logs/laravel.log" could not be opened: failed to open stream: Permission denied` と表示される
**A. Docker 開発環境が起動した状態で、以下のコマンドを実行してください。**

($ 記号の入力は不要です)

```bash
$ yarn docker-bash
$ chown www-data storage/ -R
$ exit
```

## Q. Docker 開発環境において `Unable to write to the file at /var/www/html/.env.` と表示される
**A. Docker 開発環境が起動した状態で、以下のコマンドを実行してください。**

($ 記号の入力は不要です)

```bash
$ yarn docker-bash
$ chown www-data .env -R
$ exit
```

## Q. `app/` と `application/` ディレクトリの違いは？
**A. `app/` は Laravel のコード、`application/` は CodeIgniter のコードです。**

PortalDots は以前 CodeIgniter で書かれていましたが、現在は Laravel への移行を行っています。多くのコードは Laravel へ移行できましたが、スタッフモードなど、一部の画面はまだ CodeIgniter で動いています。

新規機能の開発は原則として Laravel 側で行います。

## Q. ローカル環境で PHP テストを実行するには？
**A. Docker 開発環境を起動した状態で `yarn phpunit` を実行します。**