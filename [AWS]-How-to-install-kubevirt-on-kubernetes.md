

### Install go language
***

* Install go packages

```
wget https://storage.googleapis.com/golang/go1.8.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.8.linux-amd64.tar.gz
```

* Set environment for go language

```
cat << 'EOF' >> ~/.bashrc
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin:$GOROOT/bin
EOF

source ~/.bashrc
```


### Set up for kubevirt
***

* Download kubevirt source

```
mkdir -p $GOPATH
cd $GOPATH
go get -u github.com/kardianos/govendor
git clone https://github.com/kubevirt/kubevirt.git $GOPATH/src/kubevirt.io/kubevirt
```

* Install packages for build step

```
sudo apt-get install libvirt-dev python-pip docker.io
sudo pip install j2cli

sudo gpasswd -a ${USER} docker
sudo service docker restart
```

* Build

```
cd $GOPATH/src/kubevirt.io/kubevirt
make docker
```

### Deploy kubevirt
***

* Setup Node

  * In every your nodes..
```
sudo apt-get update
sudo apt-get install qemu-system-x86 libvirt-bin cgroup-tools

sudo gpasswd -a ${USER} docker
sudo service docker restart

# You need 'qemu-kube' built from kubevirt build steps.
sudo ln -s $HOME/qemu-kube /usr/local/bin/qemu-x86_64

sudo su - root

echo "cgroup_controllers = [ ]" >> /etc/libvirt/qemu.conf

cat << EOT >>/etc/libvirt/libvirtd.conf
listen_tcp = 1
tcp_port = "16509"
auth_tcp = "none"
listen_addr = "0.0.0.0"
listen_tls = 0
EOT

sed -i '/^auth_unix_rw/c\auth_unix_rw="none"' /etc/libvirt/libvirtd.conf
systemctl restart libvirtd
systemctl enable libvirtd

cat >> /etc/sudoers.d/55-kubevirt <<EOF
Defaults !requiretty
Defaults closefrom_override
EOF

```

* Edit hack/config.sh

```
docker_prefix="<<CONTAINER IMAGE PATH>>"
master_ip="<<KUBERNETES MASTER IP>>"
```

* Build Manifests

```
make manifests
```

* Deploy kubevirt

```
kubectl create -f manifests/haproxy.yaml
kubectl create -f manifests/migration-resource.yaml
kubectl create -f manifests/vm-resource.yaml
kubectl create -f manifests/iscsi-demo-target.yaml
kubectl create -f manifests/squid.yaml
kubectl create -f manifests/virt-api.yaml
kubectl create -f manifests/virt-controller.yaml
kubectl create -f manifests/virt-handler.yaml
```