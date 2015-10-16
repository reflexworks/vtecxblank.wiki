以下のコマンドによりローカルで開発ができます。
 * パラメータなしのgulpコマンドでビルドします。
  * node_modulesのシンボリックリンクがappの下に作られます。
  * これは最初に１回だけ実行すればOKです
```
gulp
```
 * 以下のコマンドで自動的にブラウザが立ち上がりローカル開発環境を利用できます。
```
gulp serve -h http://demo.vte.cx
```

http://localhost:8000/login.html からログインします

 * reflexworks.test@gmail.com / pass2015