# EC2準備

### EC2作成~接続まで

1. AWSコンソールにログインし、EC2を選択する。
1. 左のメニューから「インスタンス」を選択する。
1. [インスタンスの作成] ボタンをクリックし、独自のサーバーを作成します。
1. ステップ 1: Amazon マシンイメージ（AMI）にて「Ubuntu Server 16.04 LTS (HVM), SSD Volume Type」を選択する。
1. ステップ 2: インスタンスタイプの選択にて「t2.micro」を選択する。
1. ステップ 7: インスタンス作成の確認にて「SSH TCP 22」となっていることを確認する。
1. キーペア作成画面にて「キーペア名」を「hyper-handson」と入力し、キーペアのダウンロードを選択する。
1. インスタンスの作成を選択する。
1. インスタンスの表示を選択する。
1. インスタンスの一覧が表示されるので、初期化中のインスタンスのNameを「hyper-handson」に変更する。
1. 「接続」と選択する。
1. コンソールを開き、ダウンロードしたファイルを移動する。

`mkdir ~/.ssh/`

`mv Downloads/hyper-handson.pem.txt ~/.ssh/hyper-handson.pem`

### アクセス用ファイルの権限を修正する。

`chmod 400 ~/.ssh/hyper-handson.pem`

### ssh接続コマンドを入力する。

`ssh -i "~/.ssh/hyper-handson.pem" ubuntu@[表示されているインスタンスのURL]`

### サーバ接続確認
「Are you sure you want to continue connecting (yes/no)? 」と接続確認が表示されたら、「yes」を入力する。


以上、アカウント取ったら、やっておくこととかは、下記を参照お願いいたします。

http://qiita.com/tmknom/items/303db2d1d928db720888


# Docker install

### パッケージ最新化

`sudo apt-get update`

### カーネル更新

`sudo apt-get install linux-image-extra-$(uname -r) linux-image-extra-virtual`

### 証明書インストール

`sudo apt-get install apt-transport-https ca-certificates`

### キー作成

sudo apt-key adv \  
--keyserver hkp://ha.pool.sks-keyservers.net:80 \  
--recv-keys 58118E89F3A912897C070ADBF76221572C52609D

### dockerリポジトリ設定

`echo deb https://apt.dockerproject.org/repo ubuntu-xenial main | sudo tee /etc/apt/sources.list.d/docker.list`

### パッケージ更新
sudo apt-get update

### Docker install

sudo apt-get install docker-engine

### docker-compose install
sudo apt-get install docker-compose 

### サービス開始
sudo service docker start

### サンプルコンテナ実行
sudo docker run hello-world

# 以下、梅澤さん資料40頁から実行してください。

### go install
sudo apt-get install golang

sudo mkdir -m 777 -p /opt/gopath/src 

vi .profile  
(GOPATH=/opt/gopath)

cd /opt/gopath/src

mkdir -m 777 -p github.com/hyperledger cd github.com/hyperledger/

git clone https://github.com/hyperledger/fabric.git 

cd ..fabric