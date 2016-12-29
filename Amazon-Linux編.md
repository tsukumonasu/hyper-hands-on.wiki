## Docker環境作成

1. 作成したマシンに接続する。
```
ssh -i "blockchain.pem" ec2-user@[作成したインスタンスのIPアドレス]
``` 

2. 更新。

```
sudo yum update
```

3. Dockerインストール

```
sudo yum install docker start
```

4. Dockerサービス開始。

`sudo service docker start `

5. ログインユーザをdocker権限グループに追加する

```
sudo usermod -aG docker ec2-user
```

6. 再起動時に自動で立ち上がるよう設定する。

```
sudo chkconfig docker on
```

7. docker composeダウンロード

```
curl -L "https://github.com/docker/compose/releases/download/1.9.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

8. 実行権限の追加

```
sudo chmod +x /usr/local/bin/docker-compose
```

9. 一旦ログアウト

```
exit
```