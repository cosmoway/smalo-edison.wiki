# 新ファームウェア（Intel® Edison Board Firmware Software Release 3.0）の適用

新しいファームが公開されたので、そちらをEdisonに適用した際の手順を残しておきます。

概要
-------------

* [リリースノート](https://software.intel.com/en-us/blogs/2016/03/30/intel-iot-developer-kit-30-release-notes)
* [ダウンロードページ](https://software.intel.com/en-us/iot/hardware/edison/downloads)
* ファームウェアの更新を行うと全てリセットされるので、初期設定からやり直す必要があります。

アップデート
---------------

* FlashTool を利用して、新しいファームを書き込む。
    * El Capitan ではうまく書き込めず、Yosemiteを利用。
    * もしくは、Ubuntuなどを利用する。

初期設定
------------

* ホスト名やパスワード、Wi-Fiの設定など

```
# configure_edison --setup
```

.bashrcの編集
----------------

```
# .bashrc

# User specific aliases and functions

## Alias
alias g='git'
alias ll='ls -lhF --color=auto'
alias la='ls -lhFa --color=auto'
alias vg='vagrant'

# Source global definitions
if [ -f /etc/bashrc ]; then
    . /etc/bashrc
fi
```

.bash_profileの編集
-----------

``` 
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
    . ~/.bashrc
fi

# User specific environment and startup programs

export LANG='ja_JP.utf8'

## git completions
export BASH_COM_DIR=/etc/bash_completion.d
if [ -f $BASH_COM_DIR/git-prompt.sh -a -f $BASH_COM_DIR/git-completion.bash ]; then
    . $BASH_COM_DIR/git-prompt.sh
    . $BASH_COM_DIR/git-completion.bash

    GIT_PS1_SHOWUPSTREAM=auto
    GIT_PS1_SHOWDIRTYSTATE=true
    GIT_PS1_SHOWUNTRACKEDFILES=true
    export PS1='\h:\W\[\033[31m\]$(__git_ps1)\[\033[00m\]\$ '
    # alias g='git' への対応
    __git_complete g __git_main
fi
```

時刻設定（タイムゾーン）
------------

```
timedatectl set-timezone Asia/Tokyo
```


シェルの変更
------------

```
chsh -s /bin/bash
```

opkg にリポジトリを追加
-------

```
tee /etc/opkg/base-feeds.conf << _EOF_ >/dev/null
src/gz all        http://repo.opkg.net/edison/repo/all
src/gz edison     http://repo.opkg.net/edison/repo/edison
src/gz core2-32   http://repo.opkg.net/edison/repo/core2-32
_EOF_


tee /etc/opkg/intel-iotdk.conf << _EOF_ >/dev/null
src intel-all     http://iotdk.intel.com/repos/3.0/iotdk/all
src intel-iotdk   http://iotdk.intel.com/repos/3.0/intelgalactic/opkg/i586
src intel-quark   http://iotdk.intel.com/repos/3.0/iotdk/quark
src intel-i586    http://iotdk.intel.com/repos/3.0/iotdk/i586
src intel-x86     http://iotdk.intel.com/repos/3.0/iotdk/x86
_EOF_


tee /etc/opkg/mraa-upm.conf << _EOF_ >/dev/null
src mraa-upm      http://iotdk.intel.com/repos/3.0/intelgalactic/opkg/i586
_EOF_

```


パッケージリストのアップデート
----------

```
opkg update
```


パッケージのアップデート
-----------

```
opkg install redis
opkg install less
opkg install tmux
opkg install mraa
opkg install upm
opkg install nodejs
opkg install nodejs-npm
opkg install nodejs-dev
```


ロケールの設定
-------------

### パッケージの導入

```
opkg install glibc-locale-ja
opkg install glibc-localedata-ja-jp
opkg install glibc-charmap-utf-8
```

### 次のコマンドで以下の出力を確認

```
コマンド# localectl list-locales
出力内容> ja_JP.EUC-JP
```

### ロケール定義を導入し、新しいロケールを設定

```
opkg install localedef
localedef -i ja_JP -f UTF-8 ja_JP.utf8
```

### 次のコマンドで以下の出力を確認

```
コマンド# localectl list-locales
出力内容> ja_JP.EUC-JP
出力内容> ja_JP.utf8
```

### 環境変数LANGを設定

```
export LANG="ja_JP.utf8"
```

xdk-daemonのアップデート
-----------

```
cd /opt/xdk-daemon/current/node_modules
npm install mdns
systemctl restart xdk-daemon
```

nodejs モジュールのインストール（アップデート）
-------------

```
npm install -g mraa
npm install -g async
npm install -g bleno
npm install -g noble
npm install -g util
npm install -g node-dev
```


Gitの諸設定
-------------

```
git config --global user.email "factory4@csomoway.net"
git config --global user.name "factory 4"

cd /etc/bash_completion.d/
wget https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash
wget https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh

tee /etc/gitconfig << _EOF_ >/dev/null
[alias]
    st = status
    co = checkout
    ci = commit
    di = diff
    br = branch
    fe = fetch
_EOF_
```


Bluetooth 周りの設定変更
--------------

* 参考リポジトリ https://github.com/gomobile/iotapp-template-ble-peripheral

* `rfkill list` で block状態を確認
    * block状態なら解除する。 `rfkill unblock bluetooth`
* bluetoohのプロセスを停止する。
    * `killall bluetoothd`
    * 必要なら起動しないようにする。 `systemctl disable bluetooth`
    * 補足: `systemctl status bluetooth`
* hciデバイスを起動させる。 `hciconfig hci0 up`
* _opkg update_ は実施済み
* パッケージ _bluez5-dev_ もインストール済み
* 動作確認
    * 次のリポジトリをClone https://github.com/gomobile/iotapp-template-ble-peripheral
    * `node main` でアドバタイズや接続が確認（LightBlueアプリなどで）できれば、OK