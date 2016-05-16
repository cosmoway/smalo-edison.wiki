# edisonの設定方法
## edisonをwifi接続させる
* edisonとパソコンを接続し、wifi接続できるようにする。<br>
* ターミナルで

        sudo cu -s 115200 -l /dev/cu.usbserial

* と入力し、キーボードのtabキーを押す。ファイル名の後半が補完されたらエンター。<br>
* 空白の画面が出てくるのでエンターを押していくとログインの画面になる。<br>
* rootと入力してエンター、パスワードは設定した人に聞いてください。<br>
wifiの設定
--------------

* wifiの検索をする。

        configure_edison --wifi

* と実行するとwifiを自動検索する。
* 表示されたネットワークからログインしたいネットワークの左に書いてある数字を入力して実行する。
* パスワードが必要なネットワークの場合は入力する。
* pingコマンドで接続を確認する。

        logout

* を実行して一度ログアウトする。

        ssh root@dev-smalo.local

* と入力してエンター、質問されるので「yes」でエンター。
* パスワードを求められたらこちらも設定した方に聞いて入力。
smalo-edisonをクローンする。
----------

* rootディレクトリで

        git clone https://github.com/cosmoway/smalo-edison.git

* と実行してクローンする。
smalo-edisonを実行する
----------

* smalo-edisonのディレクトリに移動

        npm install

* と入力してエンター。

        ll config

* を実行してlocal.jsonがあるか確認する。
* ない場合は

        touch config/local.json

* を実行して空のファイルを生成。
* ターミナルの新しいウィンドウを開き

        uuidgen

* と入力してuuidを生成する。
* 元のターミナルに戻り「vi config/local.json」で生成したファイルを開き<br>

        {
            "door": {
                "uuid":
            }
        }

* と入力し、"uuid":　の後ろに生成したuuidを追加して保存。

        export DEBUG=smalo*,bleno*

* と実行し、

        node app.js

* と実行すると起動できる。