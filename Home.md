# Hyperledgerハンズオン 20161229

https://goo.gl/wNL2Me

*  メンバーサーバへログインする

`
sudo docker ps
sudo docker exec -it [docker psで確認したID] /bin/bash
`

* サンプルユーザのjimさんのパスワード確認

`
cat $GOPATH/src/github.com/hyperledger/fabric/membersrvc/membersrvc.yaml|grep jim
`


`
curl http://172.17.0.3:7050/chaincode/ --data @inputparameterfile
`



`
sudo curl --request GET https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/chaincode_example02.go > chaincode_example02.go
`


