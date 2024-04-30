# Development Environment setup
Install the latest versions of the following tools:
* Golang
* Docker
* Helm
* kubectl
* minikube

## Setup Paths:
If you are on Ubuntu/Mac OS use $HOME; if you are Windows use %HOME% in below commands:
```
mkdir -p $HOME/go/src/github.com/cloud-ark
cd $HOME/go/src/github.com/cloud-ark
git clone --depth 1 https://github.com/cloud-ark/kubeplus.git
export KUBEPLUS_HOME=$HOME/go/src/github.com/cloud-ark/kubeplus
export GOROOT=/usr/local/go
export PATH=$PATH:/usr/local/go/bin
```

## Build components:
Here are the steps to build various components:
### mutating-webhook
```
cd $KUBEPLUS_HOME/mutating-webhook
export GO111MODULE=on; go get github.com/googleapis/gnostic@v0.4.0
export GO111MODULE=on; CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o crd-hook
./build-artifact.sh latest
```




