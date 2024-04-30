# Development Environment setup
Install the latest versions of the following tools:
* Golang
* Docker
* Helm
* kubectl
* minikube

Install Golang at /usr/local/go

## Setup Paths
If you are on Ubuntu/Mac OS use $HOME in the below commands; if you are on Windows use %HOME%:
```
mkdir -p $HOME/go/src/github.com/cloud-ark
cd $HOME/go/src/github.com/cloud-ark
git clone --depth 1 https://github.com/cloud-ark/kubeplus.git
export KUBEPLUS_HOME=$HOME/go/src/github.com/cloud-ark/kubeplus
export GOROOT=/usr/local/go
export PATH=$PATH:/usr/local/go/bin
```

## Start test cluster
Start the minikube cluster and connect your Docker cli to the Docker daemon on minikube
```
minikube start
eval $(minikube docker-env)
```

## Build components
Here are the steps to build various components:

### mutating-webhook
```
cd $KUBEPLUS_HOME/mutating-webhook
export GO111MODULE=on; go get github.com/googleapis/gnostic@v0.4.0
export GO111MODULE=on; CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o crd-hook
./build-artifact.sh latest
docker images
```

### helm-pod
```
cd $KUBEPLUS_HOME/platform-operator/helm-pod/
go mod vendor
./build-artifact.sh latest
docker images
```

### platform-operator
```
cd $KUBEPLUS_HOME/platform-operator
./build-artifact.sh latest
docker images
```

### crd-registration-helper
```
cd $KUBEPLUS_HOME/deploy
./build-artifact-kubeconfiggenerator.sh latest
docker images
```

### webhook-init-container
```
cd $KUBEPLUS_HOME/deploy
./build-artifact.sh latest
docker images
```






