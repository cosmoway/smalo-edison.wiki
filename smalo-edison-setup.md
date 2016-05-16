edisonとパソコンを接続し、wifi接続できるようにする。<br>
ターミナルで「sudo cu -s 115200 -l /dev/cu.usbserial」と入力し、キーボードのtabキーを押す。<br>
ファイル名の後半が補完されたらエンター。<br>
空白の画面が出てくるのでエンターを押していくとログインの画面になる。<br>
rootと入力してエンター、パスワードは設定した人に聞いてください。<br>
今回はすでにwifi接続できていたので、確認で「ping www.yahoo.co.jp 」と入力してエンター、応答があれば接続できている。<br>
「logout」を実行して一度ログアウトする。<br>
「ssh root@dev-smalo.local」と入力してエンター、質問されるので「yes」でエンター。<br>
パスワードを求められたらこちらも設定した方に聞いて入力。<br>
rootディレクトリにsmalo-edisonをクローンする。<br>
「git clone https://github.com/cosmoway/smalo-edison.git 」<br>
「cd smalo-edison」でディレクトリを移動。<br>
「npm install」と入力してエンター。<br>
「ll config」を実行してlocal.jsonがあるか確認する。<br>
「touch config/local.json」で空のファイルを生成。<br>
ターミナルの新しいウィンドウを開き「uuidgen」と入力してuuidを生成する。<br>
元のターミナルに戻り「vi config/local.json」で生成したファイルを開き<br>
{<br>
    "door": {<br>
        "uuid": <br>
    }<br>
}<br>
と入力し、"uuid":　の後ろに生成したuuidを追加して保存。<br>
「export DEBUG=smalo*,bleno*」と実行し、「node app.js」と実行すると起動できる。<br>