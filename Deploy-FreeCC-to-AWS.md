# Introduction

Before you get started, you may want to quickly review the important concepts involved in deploying this system since many different technologies are invovled. All the technical jargons can be very confusing to beginners. 
* [Glossary](https://github.com/chunhualiao/freeCompilerCamp/wiki/Glossary)

Also, since FreeCC is a customization of the official Play-with-docker pakcage (PWD). You may want to gain some experiences of installating PWD on a local machine first (this is simpler) before trying out FreeCC on an AWS instance (which is more complex).
* [Deploy Play-with-docker-on-Ubuntu](https://github.com/chunhualiao/freeCompilerCamp/wiki/Deploy-Play-With-Dock-on-a-local-Ubuntu-18.04-machine)

FreeCompilerCamp (FreeCC) is composed of two parts,  both are dockerized:
* the compiler classroom web server that contains the text tutorials and 
* the Play-With-Compiler (PWC) server that contains the sandbox for users. 

The classroom website is hosted by a ```Jekyll``` container on the port 5020:4000 (external port: internal port) 
* Apache and Nginx are two popular open source web servers
* Jekyll is a simple, extendable, static site generator. It accepts input text written in your favorite markup language and generate a corresponding static website. 

The PWC server is hosted by a composite container on port 5010:3000 (external port:internal port). It's composed of three docker images 
* ```haproxy```: the portal web site, with a welcome login page (using docker ID by default)
* ```l2```: after login, the users will see this web interface to start and manage sessions, and to show a terminal
* ```pwd```: the actual docker-in-docker terminal container 

We only need to run ```l2```+ ```pwd``` to work with our main website. Then it won't conflict with our native apache http server.
* HAProxy is free, open source software that provides a high availability load balancer and proxy server for TCP and HTTP-based applications that spreads requests across multiple servers. It is written in C and has a reputation for being fast and efficient.

# Prerequisite

## An Instance on AWS
With the following configuration
* OS: Ubuntu 18.04  
* t2.xlarge, more cpus/memory, better, if you can afford it
* 20 GB SSD, more is better
* Network Security group: open ssh (22), http (80), https(443) and two more Custom TCP ports 5010, 5020 for inbound traffic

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
*  ```mydomain.com``` for the main entry, the port 80 is forwarded to classroom.mydomain.com
* ```classroom.mydomain.com``` for class room using text tutorials. It is forwarded to IP:5020 OR mydomain.com:5020
* ```lab.mydomain.com``` for PWC, the sandbox terminal using dockers.  It is forwarded to IP:5010 OR mydomain.com:5010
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
git clone https://github.com/chunhualiao/freeCompilerCamp.git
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
cd ~/freeCompilerCamp/play-with-compilers/dockerfiles/dind
docker image rm franela/dind
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.base -t fcc_docker:0.1 .
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.middle -t fcc_dind:0.1 .
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.dind -t franela/dind .
```

Building of docker file might take a long time depending upon the complexity of the docker file. Our `Dockerfile.dind` contains commands for downloading and building Clang/LLVM and ROSE compilers. Building this docker file will take around 4-6 hours based upon the speed of your system.

## Setup playground domain or IP:port address

Goto the play-with-compiler directory (```cd ~/freeCompilerCamp/play-with-compilers```) and check the configuration file ```config\config.go``` and go to the following line.
```go
flag.StringVar(&PlaygroundDomain, "playground-domain", "localhost", "Domain to use for the playground")
```
Change ```localhost``` to ```lab.mydomain.com``` or ```IP:5010```mentioned above.  

## Start PWD services

```bash
cd ~/freeCompilerCamp/play-with-compilers

# Download dependencies of the go project used to program PWD
go get -v -d -t ./...
cd $HOME/.go/src/github.com/play-with-docker/play-with-docker

# Ensure all dependencies are met
dep ensure
cd $HOME/freeCompilerCamp/play-with-compilers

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

We only keep l2 container. 

```bash
# we stop haproxy to avoid conflicting with apache web server used for class-room later.
docker stop haproxy

# we stop and remove pwd
docker stop pwd
docker rm pwd
```

## Start the PWC server

```bash
cd ~/freeCompilerCamp/play-with-compilers
docker run -d \
        -e DIND_IMAGE=franela/dind \
        -e GOOGLE_RECAPTCHA_DISABLED=true \
        -e MAX_PROCESSES=10000 \
        -e EXPIRY=2h \
        --name pwd \
        -p 5010:3000 \
        -p 443:3001 \
        -v /var/run/docker.sock:/var/run/docker.sock -v sessions:/app/pwd/ \
        --restart always \
        franela/play-with-docker:latest ./play-with-docker --name pwd --cname host1 --save ./pwd/sessions
```
In the code above, -e EXPIRY=1h is used to specify the expiration time for each terminal, we changed it from the default 4h to 2h.

## To test the server

you can access lab.yourdomain.com or IP_address:5010. The "Play with Docker" frontpage should show up. 
* If you click "Start"  to start intances, it will go to next webpage showing "No connection to server". This is expected since this installation method won't support this feature for now. 
 
You can also check on the AWS server:
```
 docker container ls
CONTAINER ID        IMAGE                             COMMAND                  CREATED             STATUS              PORTS                                           NAMES
251ad71e390c        franela/dind                      "dockerd-entrypoint.…"   About an hour ago   Up About an hour    2375-2376/tcp                                   bmrruik7_bmrruls7n35g00eq19v0
ec33da70f950        franela/play-with-docker:latest   "./play-with-docker …"   About an hour ago   Up 5 seconds        0.0.0.0:5010->3000/tcp, 0.0.0.0:443->3001/tcp   pwd
```
As you can see, the PWD container is running and listening at port 5010. 

If you want to stop or restart the PWD server, you can use one of the following command lines
```
docker stop pwd
docker restart pwd
```

# Classroom Website Deployment

## Install a web server
This is need to deploy this class room website. 

install nginx or apache, not both. We use apace as an example:
```bash
sudo apt install apache2
```
If you want to know more, you can consult official website of Ubuntu on how to install [Apache2](https://help.ubuntu.com/lts/serverguide/httpd.html#http-installation)

Start and test your apache installation
```
sudo systemctl start apache2
sudo systemctl status apache2
```
If it reports errors, it is possible there is port conflict with PWD's haproxy web server. Try to stop it
```
docker stop haproxy
```

It should show that apache2 service is active on your machine.
```
apache2.service - LSB: Apache2 web server
   Loaded: loaded (/etc/init.d/apache2; bad; vendor preset: enabled)
  Drop-In: /lib/systemd/system/apache2.service.d
           └─apache2-systemd.conf
   Active: active (running) 
```

If not running, you can start the web service manually

```
sudo systemctl start apache2
```

You can also open a web browser and access your AWS instance's public IP. It should display the Apache2 Ubuntu Default Page.


## Setup domain

Check the configuration file ```compiler-classroom\_config.yml and go to the line starting with ```url:```. The domain for the main website should be filled here.
```
url: "http://mydomain.com"
```
Or using IP:port format instead
```
url: http://IP:5020
```

Check the line starting with ```pwdurl:```. The domain for the PWC server should be added.
```
pwdurl: http://lab.mydomain.com
```
Or using IP:port format instead
```
pwdurl: http://IP:5010
```

## Start the compiler classroom server

This server uses Jekyll to convert tutorials written in Markdown format to static webpages. It is designed to be accessible via the port 5020.  

```bash
cd ~/freeCompilerCamp/compiler-classroom 
docker-compose up -d
```
Test the main site: access http://IP:5020  or domain:5020

Or you can check the container running the website, on the AWS machine
```
docker container ls
CONTAINER ID        IMAGE                             COMMAND                  CREATED             STATUS              PORTS                                           NAMES
d0f1a300ebe8        jekyll/jekyll:3                   "/usr/jekyll/bin/ent…"   42 minutes ago      Up About a minute   35729/tcp, 0.0.0.0:5020->4000/tcp               compilerclassroom_jekyll_1
```
As you can see, the Jekyll web server is running and listening to port 5020. 

You can use the following command to restart the Jekyll server
```
docker-compose restart
```

## Testing
Go to URL  IP:5020 in your browser. 

# Reference

[Official guide of PWD deployment](https://github.com/play-with-docker/play-with-docker/blob/master/README.md)

[Deploying PWD in your own infrastructure](https://github.com/play-with-docker/play-with-docker/wiki/Deploying-PWD-in-your-own-infrastructure)

[Running Play with Docker on AWS](https://www.n0r1sk.com/post/running-play-with-docker-on-aws/)

[Deploying play-with-docker.com on my machine](https://jmkhael.io/deploying-play-with-docker-com-on-my-machine/)