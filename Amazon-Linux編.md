## 1. Docker環境作成

作成したマシンに接続する。
```
ssh -i "blockchain.pem" ec2-user@[作成したインスタンスのIPアドレス]
``` 

更新

```
sudo yum update
```

Dockerインストール

```
sudo yum install docker start
```

Dockerサービス開始。

`sudo service docker start `

ログインユーザをdocker権限グループに追加する

```
sudo usermod -aG docker ec2-user
```

再起動時に自動で立ち上がるよう設定する。

```
sudo chkconfig docker on
```

docker composeダウンロード

```
curl -L "https://github.com/docker/compose/releases/download/1.9.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

実行権限の追加

```
sudo chmod +x /usr/local/bin/docker-compose
```

一旦ログアウト

```
exit
```

## 2. golang

golangインストール

```
sudo yum install golang
```

```
export GOPATH=/opt/gopath
```

```
cd /opt/gopath/src
```

```
mkdir -m 777 -p github.com/hyperledger
cd .. fabric
docker pull hyperledger/fabric-peer:latest
docker pull hyperledger/fabric-membersrvc:latest

cd
git clone https://github.com/kouichiUme/hyper-hands-on.git
docker-compose up -d
docker ps

curl http://172.17.0.3:7050/network/peers/

sudo mkdir -p -m 777 $GOPATH/src/github.com/chaincode_example02/
cd $GOPATH/src/github.com/chaincode_example02/

curl --request GET https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/chaincode_example02.go > chaincode_example02.go
```