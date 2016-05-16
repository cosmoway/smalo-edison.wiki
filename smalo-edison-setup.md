# edisonの設定方法
## edisonをwifi接続させる
* edisonとパソコンを接続し、wifi接続できるようにする。<br>
* ターミナルで下記のコマンドを入力し、キーボードのtabキーを押す。ファイル名の後半が補完されたらエンター。

        sudo cu -s 115200 -l /dev/cu.usbserial

* 空白の画面が出てくるのでエンターを押していくとログインの画面になる。<br>
* rootと入力してエンター、パスワードは設定した人に聞いてください。<br>
wifiの設定
--------------

* wifiの検索をする。

        configure_edison --wifi

* 表示されたネットワークからログインしたいネットワークの左に書いてある数字を入力して実行する。
* パスワードが必要なネットワークの場合は入力する。
* pingコマンドでURLを実行するとネットワーク接続ができているか確認できます。
smalo-edisonをクローンする。
----------

* logout を実行して一度ログアウトする。

        logout

* 今度はsshでログインする。質問されるので「yes」でエンター。

        ssh root@dev-smalo.local

* パスワードを求められたらこちらも設定した方に聞いて入力。

* rootディレクトリで下記のコマンドを実行してクローンを作成する。

        git clone https://github.com/cosmoway/smalo-edison.git

smalo-edisonを実行する
----------

* smalo-edisonのディレクトリに移動

        cd smalo-edison

* 移動したら下のコマンドを実行する。

        npm install

* local.jsonがあるか検索する。

        ll config

* ない場合は空のファイルを作成。

        touch config/local.json

* ターミナルの新しいウィンドウを開きuuidを生成する。

        uuidgen

* このコマンドでランダムにuuidが生成される。
* 元のターミナルに戻り「vi config/local.json」で生成したファイルを開き下記を入力。

        {
            "door": {
                "uuid":
            }
        }

* "uuid":　の後ろに生成したuuidを追加して保存。
* 実行内容を確認したい場合は下記のコマンドを実行。

        export DEBUG=smalo*,bleno*

* 最後に起動。

        node app.js