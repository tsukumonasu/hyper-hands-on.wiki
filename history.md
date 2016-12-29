```
    1  sudo mkdir -p -m 777 $GOPATH/src/github.com/chaincode_example02/
    2  cd $GOPATH/src/github.com/chaincode_example02/
    3  sudo curl --request GET https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/
    4  curl --request GET https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/
    5  curl https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/
    6  sudo curl https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/
    7  sudo curl https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/scp -i "~/.ssh/blockchain.pem"  ubuntu@ec2-52-199-15-35.ap-northeast-1.compute.amazonaws.com ~/ 
    8  scp -i "~/.ssh/blockchain.pem"  ubuntu@ec2-52-199-15-35.ap-northeast-1.compute.amazonaws.com ~/ 
    9  pwd
   10  ls
   11  rm chaincode_example02 
   12  sudo curl --request GET https://raw.githubusercontent.com/hyperledger/fabric/master/examples/chaincode/go/chaincode_example02/chaincode_example02.go > chaincode_example02.go
   13  ls
   14  go build
   15  /usr/share/go/src/github.com/chaincode_example
   16  CORE_CHAINCODE_ID_NAME=mycc CORE_PEER_ADDRESS=172.17.0.3:7051 ./chaincode_example02
   17  sudo apt-get update
   18  sudo apt-get install linux-image-extra-$(uname -r)
   19  sudo apt-get install linux-image-extra-$(uname -r) linux-image-extra-virtual
   20  sudo apt-get install apt-transport-https ca-certificates
   21  sudo apt-key adv \                --keyserver hkp://ha.pool.sks-keyservers.net:80 \                --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
   22  sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
   23  echo deb https://apt.dockerproject.org/repo ubuntu-xenial main |  sudo tee /etc/apt/
   24  echo deb https://apt.dockerproject.org/repo ubuntu-xenial main |  sudo tee /etc/apt/sources.list.d/docker.list
   25  echo deb https://apt.dockerproject.org/repo ubuntu-xenial main|sudo tee /etc/apt/sources.list.d/docker.list
   26  sudo apt-get update
   27  sudo apt-get install docker-engine
   28  sudo apt-get install docker-compose
   29  sudo service docker start
   30  sudo docker run hello-world
   31  sudo apt-get install golang
   32  sudo mkdir -m 777 -p /opt/gopath/src
   33  vi .profile
   34  cd /opt/gopath/src
   35  mkdir -m 777 -p github.com/hyperledger
   36  cd github.com/hyperledger/
   37  git clone https://github.com/hyperledger/fabric.git
   38  cd .. fabric
   39  sudo docker pull hyperledger/fabric-peer:latest
   40  sudo docker pull hyperledger/fabric-membersrvc:latest
   41  cd ~/hyper-hands-on
   42  ls
   43  cd
   44  ls
   45  cd /opt/gopath/src/github.com
   46  ls
   47  cd hyperledger/
   48  ls
   49  cd
   50  git clone https://github.com/kouichiUme/hyper-hands-on.git
   51  cd ~/hyper-hands-on
   52  docker-compose up 
   53  sudo docker-compose up 
   54  curl http://172.17.0.3:7050/network/peers/
   55  curl http://172.17.0.3:7050/chaincode/ --data @inputparameterfile
   56  curl http://172.17.0.3:7050/registrar/
   57  history 

```