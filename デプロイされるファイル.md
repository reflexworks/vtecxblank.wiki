デプロイされるファイルはdist以下のファイルとsetup以下の設定情報です。

* 以下のコンテンツはサーバの``/``配下に置かれます。
* dist
  * css
  * js
  * img
  * pdf
  * server   <= サーバサイドで動作するJavaScriptです
  * xls

* 以下の設定情報がサーバに反映されます。
 * setup
   * _html  <= コンテンツのACL情報をセットするための情報です。※1
    * css
     ・・・
   * settings
     * template  <= スキーマ情報です。※2
   * registration <= 事前に登録するフォルダです。ここにフォルダを置くことで自動的にサーバに/registrationフォルダが作成されます。
     * food      <= フォルダの中に入れるデータです。この内容をregistrationフォルダに登録します。
