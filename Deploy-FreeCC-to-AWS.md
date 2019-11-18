# Introduction

Before you get started, you may want to quickly review the important concepts involved in deploying this system since many different technologies are invovled. All the technical jargons can be very confusing to beginners. 
* [Glossary](https://github.com/chunhualiao/freeCompilerCamp/wiki/Glossary)

Also, since FreeCC is a customization of the official Play-with-docker pakcage (PWD). You may want to gain some experiences of installating PWD on a local machine first (this is simpler) before trying out FreeCC on an AWS instance (which is more complex).
* [Deploy Play-with-docker-on-Ubuntu](https://github.com/chunhualiao/freeCompilerCamp/wiki/Deploy-Play-With-Dock-on-a-local-Ubuntu-18.04-machine)

FreeCompilerCamp (FreeCC) is composed of two parts,  both are dockerized:
* the compiler classroom web server that contains the text tutorials and 
* the Play-With-Compiler (PWC) server that contains the sandbox for users. 

The classroom website is hosted using GitPages and Jekyll. 
* https://github.com/freeCompilerCamp/freecompilercamp.github.io
* Jekyll is a simple, extendable, static site generator. It accepts input text written in your favorite markup language and generate a corresponding static website. 

The PWC server is hosted by a composite container on port 5010:3000 (external port:internal port). It's composed of three docker images 
* ```haproxy```: the portal web site, 
* ```l2```: after login, the users will see this web interface to start and manage sessions, and to show a terminal
* ```pwd```: the actual docker-in-docker terminal container 

HAProxy is free, open source software that provides a high availability load balancer and proxy server for TCP and HTTP-based applications that spreads requests across multiple servers. It is written in C and has a reputation for being fast and efficient.

# Prerequisite

## An Instance on AWS
With the following configuration
* OS: Ubuntu 18.04  
* t2.xlarge, more cpus/memory, better, if you can afford it
* 20 GB SSD, more is better
* Network Security group: open ssh (22), http (80), https(443) and one more Custom TCP ports 5010 for inbound traffic

Read more about how to configure the network security group and assign your instance's network settings to use it:
* https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html

## Enable kernel modules:

```bash
sudo modprobe overlay
sudo modprobe xt_ipvs
```

Overlay filesystem allows one, usually read-write, directory tree to be overlaid onto another, read-only directory tree. All modifications go to the upper, writable layer.

You can run the following command to check if the required modules are loaded
```
lsmod | grep overlay
lsmod | grep xt_ipvs
```

You can add two lines into /etc/modules-load.d/modules.conf to automatically load the modules at boot time
```
overlay
xt_ipvs
```

## Install Docker

Follow the official guide to install docker.
https://docs.docker.com/install/linux/docker-ce/ubuntu/

Mostly you need to run the following command lines:
```
# install apt-repo first
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update

# Install docker 
 sudo apt-get install docker-ce docker-ce-cli containerd.io
```

test the installation, type
```
docker
```
The help info. of docker should show up.

We create a Docker swarm because this is needed by PWD:
```
sudo docker swarm init
```

## Configure user and group

Add your current user account in Ubuntu to ```docker``` group.

```bash
sudo usermod -aG docker $USER
```

The current account is added into to the docker group to run the Docker commands without sudo .

And then logout and login the user once. This is needed to make sure the user is added to the group.

## Install Goland and Others

Install golang-go and go-dep because we need it later for the Play With Docker dependencies. Also Install docker-compose because we need it later to start Play With Docker. 

```bash
sudo apt install go-dep golang-go docker-compose

# Prepare golang path and environment
mkdir ~/.go
export GOPATH=$HOME/.go

```

## Prepare proper domains 

While you can use IP address to access your server, it is more convenient for users if you register your domain. 

For example,
*  ```mydomain.com``` for the main entry, using gitpages customized domain name support
* ```lab.mydomain.com``` for PWC, the sandbox terminal using dockers.  It is forwarded to mydomain.com:5010
Exactly how this can be done depends on the domain regstration company you use. Please Refer to their documentation to configure your domain and sub domain names. 

Here is some more info.
* https://github.com/chunhualiao/freeCompilerCamp/wiki/Setup-FreeCC-Domain

# Play-With-Compiler Deployment

Total deployment time can range anywhere between 5-8 hours. Majority of the time will be spent in building the docker files. Rest of the time is spent in making sure of all prerequisites and other deployment steps.

## Clone FreeCC repository

```bash
# download the source code to proper folder.
# here we use user home folder as example
cd ~
git clone https://github.com/freeCompilerCamp/play-with-compiler
```
## Prepare Docker image

There are two options: using the default docker image, or using a customized one. 

Let's see how to use the default one first:

PWC sandbox can use the default docker image as follows.
```bash
sudo docker pull franela/dind
```

franela/dind is a docker image named Play-With-Docker, gives you the experience of having a free Alpine Linux Virtual Machine in the cloud where you can build and run Docker containers and even create clusters with Docker features like Swarm Mode. Under the hood DIND or Docker-in-Docker is used to give the effect of multiple VMs/PCs. To know more, you can read
* https://hub.docker.com/r/franela/dind/

However, the default image exposes sudo priviledge to visitors. Visitors can mount host device in RW mode and cause damages. As mentioned by the author of PWD, this is intentional. '''The environment in play-with-docker.com has some extra security and scalability features which are not part of the open source project. If you want to know more about enterprise pricing..''' [Issue 366](https://github.com/play-with-docker/play-with-docker/issues/366)

Or alternatively, a customized docker image can be provided instead. We use a customized docker image with LLVM and ROSE installed and an user account without sudo priviledge for enhanced security. 

An example to build FreeCC sandbox image is given.
Under ```/play-with-compilers/dockerfiles/dind/```, there are three Dockerfile: 
* [Dockerfile.base](https://github.com/chunhualiao/freeCompilerCamp/blob/master/play-with-compilers/dockerfiles/dind/Dockerfile.base), 
* [Dockerfile.middle](https://github.com/chunhualiao/freeCompilerCamp/blob/master/play-with-compilers/dockerfiles/dind/Dockerfile.middle), and 
* [Dockerfile.dind](https://github.com/chunhualiao/freeCompilerCamp/blob/master/play-with-compilers/dockerfiles/dind/Dockerfile.dind). 

First two are used for environment preparation. The third one is to customize the sandbox.

After making proper changes, remove the current ```dind``` image if any and build a new one.
```bash
cd ~/play-with-compilers/dockerfiles/dind
docker image rm franela/dind
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.base -t fcc_docker:0.1 .
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.middle -t fcc_dind:0.1 .
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.dind -t fcc_final:0.1 .
```

Building of docker file might take a long time depending upon the complexity of the docker file. Our `Dockerfile.dind` contains commands for downloading and building Clang/LLVM and ROSE compilers. Building this docker file will take around 4-6 hours based upon the speed of your system.

## Setup GO environment

```bash
cd ~/play-with-compilers

# Download dependencies of the go project used to program PWD
go get -v -d -t ./...
cd $HOME/.go/src/github.com/play-with-docker/play-with-docker

# Ensure all dependencies are met
dep ensure
```
It will import required modules from the original play-with-docker repository. Therefore, some configuration changes won't be effective. We need to make the modifications manually inside ```$GOPATH/src/github.com/play-with-docker/play-with-docker```.

## Setup playground domain

Go to the play-with-docker directory (```$GOPATH/src/github.com/play-with-docker/play-with-docker```) and check the configuration file ```config/config.go``` and go to the following line.
```go
flag.StringVar(&PlaygroundDomain, "playground-domain", "localhost", "Domain to use for the playground")
```
Change ```localhost``` to ```lab.mydomain.com```.

## Setup the customized docker image

After building the customized docker image, we need to set PWC to use this particular image. To do this, go to the play-with-docker directory (```$GOPATH/src/github.com/play-with-docker/play-with-docker```) and check the file ```./api.go```. Go to the following line.

```playground := types.Playground{Domain: config.PlaygroundDomain, DefaultDinDInstanceImage: "franela/dind", AvailableDinDInstanceImages: []string{"franela/dind"}, AllowWindowsInstances: config.NoWindows, DefaultSessionDuration: d, Tasks: []string{".*"}, Extras: map[string]interface{}{"LoginRedirect": "http://localhost:3000"}}```

Change the default ```franela/dind``` to ```fcc_final:0.1``` or any other your own docker image tag.

## Setup example

Please check the following modification we made for reference. Since our server uses Apache to listen to port 80, we use the port 5010 instead for this specific purpose.

```
diff -r /home/ubuntu/play-with-docker/api.go play-with-docker/api.go
55c55
<       playground := types.Playground{Domain: config.PlaygroundDomain, DefaultDinDInstanceImage: "franela/dind", AvailableDinDInstanceImages: []string{"franela/dind"}, AllowWindowsInstances: config.NoWindows, DefaultSessionDuration: d, Tasks: []string{".*"}, Extras: map[string]interface{}{"LoginRedirect": "http://localhost:3000"}}
---
>     playground := types.Playground{Domain: config.PlaygroundDomain, DefaultDinDInstanceImage: "freecompilercamp/pwc:1.0", AvailableDinDInstanceImages: []string{"freecompilercamp/pwc:1.0"}, AllowWindowsInstances: config.NoWindows, DefaultSessionDuration: d, Tasks: []string{".*"}, Extras: map[string]interface{}{"LoginRedirect": "http://localhost:3000"}}
diff -r /home/ubuntu/play-with-docker/config/config.go play-with-docker/config/config.go
58c58
<       flag.StringVar(&PlaygroundDomain, "playground-domain", "localhost", "Domain to use for the playground")
---
>       flag.StringVar(&PlaygroundDomain, "playground-domain", "lab.freecompilercamp.org:5010", "Domain to use for the playground")
diff -r /home/ubuntu/play-with-docker/docker-compose.yml play-with-docker/docker-compose.yml
7c7
<             - "80:8080"
---
>             - "5010:8080"
```

## Start PWD services

```bash
cd $HOME/play-with-compilers
docker-compose up -d
```

Three serivces will be started
* haproxy: frontend website, using port 80
* l2: backend website, exposing three ports: 443 (https), 8022 (->22 ssh port) , 8053 (->53/tcp)
* pwd: the PWD container, no exposed port

You can check their status:
```
docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                                              NAMES
b7b2beb577c6        golang              "/bin/sh -c 'ssh-key…"   32 seconds ago      Up 29 seconds                                                                          pwd
7b8536f902e3        haproxy             "/docker-entrypoint.…"   42 seconds ago      Up 30 seconds       0.0.0.0:80->8080/tcp                                               haproxy
8f82793a350a        golang              "/bin/sh -c 'ssh-key…"   11 days ago         Up 41 seconds       0.0.0.0:443->443/tcp, 0.0.0.0:8022->22/tcp, 0.0.0.0:8053->53/tcp   l2
```

## To test the server

you can access lab.yourdomain.com. The "Play with Docker" frontpage should show up. 
* If you click "Start"  to start instances, it will go to the next webpage showing "No connection to server". This is expected since this installation method won't support this feature for now. 
 
You can also check on the AWS server:
```
 docker container ls
CONTAINER ID        IMAGE                             COMMAND                  CREATED             STATUS              PORTS                                           NAMES
f2c82b1a85b1        golang              "/bin/sh -c 'ssh-key…"   About an hour ago   Up About an hour                                                                       pwd
cb1d60dcee45        golang              "/bin/sh -c 'ssh-key…"   About an hour ago   Up About an hour    0.0.0.0:443->443/tcp, 0.0.0.0:8022->22/tcp, 0.0.0.0:8053->53/tcp   l2
004331c0ab3e        haproxy             "/docker-entrypoint.…"   About an hour ago   Up About an hour    0.0.0.0:80->8080/tcp                                               haproxy
```
As you can see, the HAPROXY container is running and listening at port 80. 

If you want to stop or restart the PWD server, you can use one of the following command lines
```
docker stop pwd
docker restart pwd
```

# Classroom Website Deployment
GitPages is used to host the classroom website now.

## Setup domain

Check the configuration file ```compiler-classroom\_config.yml and go to the line starting with ```url:```. The domain for the main website should be filled here.
```
url: "http://mydomain.com"
```

Check the line starting with ```pwdurl:```. The domain for the PWC server should be added.
```
pwdurl: http://lab.mydomain.com
```
## Testing
Go to mydomain.come in your browser. Your classroom website should show up.

# Reference

[Official guide of PWD deployment](https://github.com/play-with-docker/play-with-docker/blob/master/README.md)

[Deploying PWD in your own infrastructure](https://github.com/play-with-docker/play-with-docker/wiki/Deploying-PWD-in-your-own-infrastructure)

[Running Play with Docker on AWS](https://www.n0r1sk.com/post/running-play-with-docker-on-aws/)

[Deploying play-with-docker.com on my machine](https://jmkhael.io/deploying-play-with-docker-com-on-my-machine/)