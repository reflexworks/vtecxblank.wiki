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

* 補足
  * ※１: setupの_htmlにはatom xmlの形式でデータが入っています。(ちなみにJSONでも構いません)
    * ACL設定はcontributorタグで行います。以下は、/cssのフォルダのACL設定であり、管理者グループ(/_group/$admin)にCRUD権限(登録C、読込R、更新U、削除D)と、すべてのユーザ(*)に読込R権限を与えています。
    * link rel=selfのhrefに/_html/cssとありますが、これが/cssフォルダであることを意味しています。つまり、これは http://demo.vte.cx/css にマッピングされます。(_htmlは省略されます）
```
<feed>
<entry>
<contributor>
<uri>urn:vte.cx:acl:/_group/$admin,CRUD</uri>
</contributor>
<contributor>
<uri>urn:vte.cx:acl:*,R./</uri>
</contributor>
<link rel="self" href="/_html/css" />
</entry>
</feed>
```

  * ※2:スキーマには項目の定義とバリデーションの定義を記述します。templateファイルのcontentタグ内に記述します。
    * このスキーマはサンプルプログラムの項目に対応しています。
    * 詳しくは、[ドキュメント](http://reflexworks.jp/documentation.html)のテンプレートによるスキーマ定義を参照してください。
  * 文法
    * 改行してスペースを空けると子要素になります。idやemailは、userinfoの子要素です。()には型を指定します。
    * !で必須、=でバリデーションのための正規表現を指定できます。(foodとmusic)
    * hobbyの{}は配列を意味します。これに対応するデータを見てください。（データはこの文章の最後の方にあります）
  * 注意
    * スキーマの項目名の変更や新しい項目の追加は可能ですが削除はできません。追加したい場合は格段の最後に追記してください。削除したい場合は一旦データをリセットしたうえで再定義する必要がありますが、現バージョンではリセット機能がまだ実装されていないので、必要なときに連絡ください。（手動でリセットします）
```
userinfo
 id(int)
 email
favorite
 food!=^.{3}$
 music=^.{5}$
hobby{}
 type
 name
 updated(date)
```
* データとAPI
  * 上記スキーマに対応するデータは以下のようになります。
    * feedのentry要素としてデータが表現されます。常に一番外枠にfeedがつき、entry要素で括られたデータになります。
    * link hrefにキー(/registration/0-4-2-4-1-4-2)が入っています。0-4-2-4-1-4-2は自動的に振られたユニークな番号です。
    * idには{キー},{リビジョン}が入っています。（/registration/0-4-2-4-1-4-2,1） 
    * GET http://localhost:8000/d/{キー}?e でJSONを取得することができます。/dがデータ入出力用APIと思ってください。
      * ?eはentryの意味です。ちなみに、?fとするとfeed、つまり配下のentry全てを取得することができます。
      * (GET http://localhost:8000/d/registration/0-4-2-4-1-4-2?e の結果が以下になります)
    * ちなみに、&xをつけるとxmlが表示されるのでブラウザでログインした状態で実行してみてください。
      * (GET http://localhost:8000/d/registration/0-4-2-4-1-4-2?e&x とするとxmlが表示されます）
    * JSONはセキュリティのためブラウザで表示できないようになっています。xmlのみ表示できます。
   * 詳しくは、[ドキュメント](http://reflexworks.jp/documentation.html)のリソース管理、WebAPIによるCRUD操作を参照してください。

```
{
    "feed": {
        "entry": [
            {
                "userinfo": {
                    "id": 1,
                    "email": "abc@def"
                },
                "favorite": {
                    "food": "たまご",
                    "music": "ロックだよ"
                },
                "hobby": [
                    {
                        "type": "屋外",
                        "name": "テニス"
                    },
                    {
                        "type": "屋内",
                        "name": "卓球"
                    }
                ],
                "author": [
                    {
                        "uri": "urn:vte.cx:created:11"
                    }
                ],
                "id": "/registration/0-4-2-4-1-4-2,1",
                "link": [
                    {
                        "___href": "/registration/0-4-2-4-1-4-2",
                        "___rel": "self"
                    }
                ],
                "published": "2015-10-16T17:29:20.938+09:00",
                "updated": "2015-10-16T17:29:20.938+09:00"
            }
        ]
    }
}
```