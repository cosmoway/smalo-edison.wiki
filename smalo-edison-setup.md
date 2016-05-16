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
* 接続確認で

        ping www.yahoo.co.jp

* と入力してエンター、応答があれば接続できている。

        logout

* を実行して一度ログアウトする。

        ssh root@dev-smalo.local

* 　と入力してエンター、質問されるので「yes」でエンター。
* パスワードを求められたらこちらも設定した方に聞いて入力。
smalo-edisonをクローンする。
----------

* rootディレクトリで

        git clone https://github.com/cosmoway/smalo-edison.git

* と実行してクローンする。

        cd smalo-edison

* を実行してディレクトリを移動。

        npm install

* と入力してエンター。

        ll config

* を実行してlocal.jsonがあるか確認する。

        touch config/local.json

* で空のファイルを生成。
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