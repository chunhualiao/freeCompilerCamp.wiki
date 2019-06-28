## Introduction

FreeCompilerCamp (FCC) is composed of two parts, the main website that contains the tutorials and the Play-With-Compiler (PWC) server that contains the sandbox for users. 

The main website is hosted by ```Jekyll``` on the port 4000. Optionally, You could use ```Apache/Nginx``` to forward the corresponding request on the port 80 to 4000 if the main website and PWC are not deploy on the same server. For example, forward ```classroom.mydomain.com``` to ```classroom.mydomain.com:4000``` for user's convenience. 

The PWC is hosted by ```haproxy```, which is functionally similar with ```Nginx``` and also listens to the port 80. It cannot run simultaneously with ```Apache/Nginx``` because one port can be only listened by one program.

## Play-With-Compiler Deployment

OS: Ubuntu 18.04

1. Clone FCC repository

```bash
# download the source code to proper folder.
# here we use user home folder as example
cd ~
git clone https://github.com/chunhualiao/freeCompilerCamp.git
```

2. Install required packages

Follow the official guide to install docker.
https://docs.docker.com/install/linux/docker-ce/ubuntu/

```bash
sudo apt install go-dep golang-go docker-compose
```

3. Customization

The PWC address must be updated in the configuration.

https://github.com/chunhualiao/freeCompilerCamp/blob/ded9f97012bf88d434963cf32166f38b2960e5f0/play-with-compilers/config/config.go#L58

```bash
cd ~/freeCompilerCamp/play-with-compilers
# edit your own domain for Play-With-Compiler server
vim config/config.go
```

The PWC sandbox can be modified as well.

https://github.com/chunhualiao/freeCompilerCamp/blob/master/play-with-compilers/dockerfiles/dind/Dockerfile

After making proper changes, remove the current ```dind``` image if any and build a new one.
```bash
cd ~/freeCompilerCamp/play-with-compilers/dockerfiles/dind
sudo docker image rm franela/dind
sudo docker build --build-arg docker_storage_driver=vfs -f Dockerfile -t franela/dind .
```

4. Setup environment

```bash
mkdir ~/.go
export GOPATH=~/.go
cd ~/freeCompilerCamp/play-with-compilers
go get -v -d -t ./...
cd ~/.go/src/github.com/play-with-docker/play-with-docker
dep ensure
```

5. Start the server

```bash
cd ~/freeCompilerCamp/play-with-compilers
sudo docker-compose up
```

## Main Website Deployment

OS: Ubuntu 18.04

1. Clone FCC repository

```bash
# download the source code to proper folder.
# here we use user home folder as example
cd ~
git clone https://github.com/chunhualiao/freeCompilerCamp.git
```
 