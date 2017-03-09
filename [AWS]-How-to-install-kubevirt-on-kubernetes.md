### Install go language
***

install go packages

```
wget https://storage.googleapis.com/golang/go1.8.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.8.linux-amd64.tar.gz
```

set environment for go language

```
cat << 'EOF' >> ~/.bashrc
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin:$GOROOT/bin
EOF

source ~/.bashrc
```

download kubevirt source

```
mkdir -p $GOPATH
cd $GOPATH
go get -u github.com/kardianos/govendor
git clone https://github.com/kubevirt/kubevirt.git $GOPATH/src/kubevirt.io/kubevirt
```

install packages for build step

```
sudo apt-get install libvirt-dev python-pip docker.io
sudo pip install j2cli

sudo gpasswd -a ${USER} docker
sudo service docker restart
```

build

```
cd $GOPATH/src/kubevirt.io/kubevirt
make docker
```