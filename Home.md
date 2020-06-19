# 開発者(コントリビューター)向けFAQ
## Q. 開発環境の起動方法は？
README の「 [開発環境セットアップ方法](https://github.com/portal-dots/PortalDots#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E6%96%B9%E6%B3%95) 」に記載しております。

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