# 起動スクリプト

## /etc/rc.local

* 簡単
* ただし、停止や再スタートができない（？）
* 以下のように記述していた

* /etc/rc.local

        #!/bin/sh

        smalo_home=/home/root/smalo-edison/

        rfkill unblock bluetooth
        hciconfig hci0 up
        export SLACK_WEBHOOK_URL=[webhook_url]
        /usr/bin/node /usr/bin/forever -o ${smalo_home}log/stdout.log -e ${smalo_home}log/error.log start --workingDir ${smalo_home} ${smalo_home}app.js


## systemd

* こちらを採用
* 以下のファイルを作成し、有効化すると、スタート/ストップ/再スタートなど簡単に行える。
* また、標準出力、標準エラー出力の結果をsyslogへ渡せるようにできる。
* /etc/systemd/system/smalo.service

        [Service]
        Environment="SLACK_WEBHOOK_URL=[webhook_url]
        Environment="NODE_CONFIG_DIR=/home/root/smalo-edison/config"
        #Environment="HOME=/home/root"
        User=root
        Group=root
        ExecStart=/home/root/smalo-edison/scripts/start.sh
        Restart=always
        RestartSec=10s
        StandardOutput=syslog
        StandardError=syslog
        SyslogIdentifier=smalo

        [Install]
        WantedBy=multi-user.target

* systemd 関連コマンド

        # systemctl enable smalo.service    // smalo.service を有効にする
        # systemctl start smalo.service     // smalo.service を起動
        # systemctl stop smalo.service      // smalo.service を停止させる
        # systemctl status smalo.service    // smalo.service の状態を確認する
        # systemctl disable smalo.service   // smalo.service の自動起動を無効にする

* ログの確認

        # journalctl -u smalo // smaloのログのみ確認
        # journalctl -f -u smalo // リアルタイムで確認



## Pi Zero へのセットアップメモ

### node.js のインストール

    sudo apt-get remove nodejs npm node
    cd
    wget https://nodejs.org/dist/v6.10.3/node-v6.10.3-linux-armv6l.tar.xz
    cd /usr/local
    sudo tar Jxf ~/node-v6.10.3-linux-armv6l.tar.xz --strip=1
    sudo rm CHANGELOG.md LICENSE README.md

### pigpio のインストール

    cd
    wget abyz.co.uk/rpi/pigpio/pigpio.zip
    unzip pigpio.zip
    cd PIGPIO/
    make
    sudo make install

* `sudo vi /lib/systemd/system/pigpiod.service`

        [Unit]
        Description=Daemon required to control GPIO pins via pigpio
        [Service]
        ExecStart=/usr/bin/pigpiod -l
        ExecStop=/bin/systemctl kill pigpiod
        Type=forking
        [Install]
        WantedBy=multi-user.target

### smalo-edison 設定

    cd
    sudo apt-get install git
    git clone https://github.com/cosmoway/smalo-edison.git
    cd smalo-edison/
    git checkout -b pi-zero-w origin/pi-zero-w


* sudo vi /etc/systemd/system/smalo.service

        [Service]
        Environment="NODE_CONFIG_DIR=/home/pi/smalo-edison/config"
        Environment="DEBUG=smalo*,bleno*"
        User=root
        Group=root
        ExecStart=/home/pi/smalo-edison/scripts/start.sh
        Restart=always
        RestartSec=10s
        StandardOutput=syslog
        StandardError=syslog
        SyslogIdentifier=smalo
        
        [Install]
        WantedBy=multi-user.target

* sudo vi config/local.json

        {
            "door": {
                "uuid": "4D47F789-C173-4FF8-9CDC-31CE31EA9227",
                "name": "Edison"
            },
            "websocket": {
                "address": "wss://smalo.cosmoway.net"
            }
        }
