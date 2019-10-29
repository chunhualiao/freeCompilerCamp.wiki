# Introduction

FreeCompilerCamp (FreeCC) is composed of two parts, 
* the main website that contains the tutorials and 
* the Play-With-Compiler (PWC) server that contains the sandbox for users. 

The main website is hosted by ```Jekyll``` on the port 4000. Optionally, You could use ```Apache/Nginx``` to forward the corresponding request on the port 80 to 4000 if the main website and PWC are not deploy on the same server. For example, forward ```classroom.mydomain.com``` to ```classroom.mydomain.com:4000``` for user's convenience. 
* Apache and Nginx are two popular open source web servers
* Jekyll is a simple, extendable, static site generator. It accepts input text written in your favorite markup language and generate a corresponding static website. 

The PWC server is hosted by ```haproxy```, which is functionally similar with ```Nginx``` and also listens to the port 80. It cannot run simultaneously with ```Apache/Nginx``` because one port can be only listened by one program.
It's composed of three docker images ```haproxy```, ```pwd``` and ```l2```. We only need to run ```pwd``` to work with the main website. Then it won't conflict with http server.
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

## Clone FreeCC repository

```bash
# download the source code to proper folder.
# here we use user home folder as example
cd ~
git clone https://github.com/chunhualiao/freeCompilerCamp.git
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

## Install Goland and Others

```bash
sudo apt install go-dep golang-go docker-compose
```

## Install a web server

install nginx or apache, not both. We use apace as an example:
```bash
sudo apt install apache2
```
If you want to know more, you can consult official website of Ubuntu on how to install [Apache2](https://help.ubuntu.com/lts/serverguide/httpd.html#http-installation)

Test your apache installation
```
sudo systemctl status apache2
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

## Prepare proper domains 

While you can use IP address to access your server, it is more convenient for users if you register your domain. 

For example,
*  ```mydomain.com``` for the main entry, the port 80 is forwarded to classroom.mydomain.com
* ```classroom.mydomain.com``` for class room using text tutorials. It is forwarded to IP:5020 OR mydomain.com:5020
* ```lab.mydomain.com``` for PWC, the sandbox terminal using dockers.  It is forwarded to IP:5010 OR mydomain.com:5010
Exactly how this can be done depends on the domain regstration company you use. Please Refer to their documentation to configure your domain and sub domain names. 

We use GoDaddy and here is some more info.
* https://github.com/chunhualiao/freeCompilerCamp/wiki/Setup-FreeCC-Domain

## Configure user and group

Add your current user account in Ubuntu, such as ```user1``` to ```docker``` group.

```bash
sudo usermod -aG docker user1 
```

And then logout and login the user once. This is needed to make sure the user is added to the group.

# Play-With-Compiler Deployment

Total deployment time can range anywhere between 5-8 hours. Majority of the time will be spent in building the docker files. Rest of the time is spent in making sure of all prerequisites and other deployment steps.

1. Customization of Docker

PWC sandbox can use the default docker image as follows.
```bash
sudo docker pull franela/dind
```

franela/dind is a docker image named Play-With-Docker, gives you the experience of having a free Alpine Linux Virtual Machine in the cloud where you can build and run Docker containers and even create clusters with Docker features like Swarm Mode. Under the hood DIND or Docker-in-Docker is used to give the effect of multiple VMs/PCs. To know more, you can read
* https://hub.docker.com/r/franela/dind/

Or optionally, a customized docker image can be provided instead. 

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

2. Setup playground domain or IP:port address

Goto the play-with-compiler directory (```cd ~/freeCompilerCamp/play-with-compilers```) and check the configuration file ```config\config.go``` and go to the following line.
```go
flag.StringVar(&PlaygroundDomain, "playground-domain", "localhost", "Domain to use for the playground")
```
Change ```localhost``` to ```lab.mydomain.com``` or ```IP:5010```mentioned above.  

3. Create ```l2``` container

```bash
mkdir ~/.go
export GOPATH=$HOME/.go
cd ~/freeCompilerCamp/play-with-compilers
go get -v -d -t ./...
cd $HOME/.go/src/github.com/play-with-docker/play-with-docker
dep ensure
cd $HOME/freeCompilerCamp/play-with-compilers
docker-compose up
```
The last step will fail but that's fine. It is only used to generate the ```l2``` docker container, which is required by next step.
Remove generated ```pwd```container.
```bash
docker stop pwd
docker rm pwd
```

4. Start the PWC server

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

To test the server, you can access lab.yourdomain.com or IP_address:5010. The "Play with Docker" frontpage should show up. 
* Click "Start"  to start intances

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


# Main Website Deployment

1. Setup domain

Check the configuration file ```compiler-classroom\_config.yml and go to the line starting with ```url:```. The domain for the main website should be filled here.
```
url: "http://mydomain.com"
```
Check the line starting with ```pwdurl:```. The domain for the PWC server should be added.
```
pwdurl: http://lab.mydomain.com
```
Or using IP:port format instead
```
pwdurl: http://IP:5010
```

2. Start the compiler classroom server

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

# Setup Domain Names

Check the following wiki page to configure domains and Nginx to forward requests on port 80 to proper ports for FreeCC.
https://github.com/chunhualiao/freeCompilerCamp/wiki/Setup-FreeCC-Domain

The main and PWD servers are wrapped into two docker instances, exposing common ports http(80) and https (443). They also individually expose one special port. 
* ```<pt1>```:  for the PWC sandbox server .  We use port 5010 for the container running the PWC sandbox server
* ```<pt2>```:  for the main website . We use port 5020 for the container hosting the main website. 

The sandbox, PWC server that uses port 3000, runs in the docker container. When a regular request from port 80 to sandbox is coming, we need first forward that request to the unique port ```<pt1>``` and then pass to the docker port 3000.
To do this, add the following code to Apache configuration, which is located at ```/etc/apache2/sites-available/000-default.conf```.

```
<VirtualHost *:80>
        ServerName lab.freecompilercamp.org
        ProxyPass / http://lab.freecompilercamp.org:5010/
</VirtualHost>
```

So, any access to ```lab.freecompilercamp.org``` will be passed to ```lab.freecompilercamp.org:5010```. Since we have mounted port ```5010``` to docker port 3000 during deployment, all domain setting for PWC server is done.

The main website is hosted by Jekyll, which uses port 4000 by default in the docker container. During deployment, we have assign host port ```5020``` to its docker port 4000. The rest job is to add proper forwarding in the same Apache configuration file above.

```
<VirtualHost *:80> 
        ProxyPreserveHost On
        ServerName classroom.freecompilercamp.org
        ProxyPass / http://classroom.freecompilercamp.org:5020/
        ProxyPassReverse / http://classroom.freecompilercamp.org:5020/
</VirtualHost> 

<VirtualHost *:80> 
        ServerName www.freecompilercamp.org
        ProxyPass / http://classroom.freecompilercamp.org:5020/
</VirtualHost> 

<VirtualHost *:80> 
        ServerName freecompilercamp.org
        ProxyPass / http://classroom.freecompilercamp.org:5020/
</VirtualHost> 
````

The subdomain ```classroom``` is used for flexibility. In the future, after applying the user account system a new landing page with authorization might be inserted before the classroom interface. That landing page would use the root domain ```freecompilercamp.org``` and direct user to the ```classroom.freecompilercamp.org``` after logging in.

Restart Apache server to apply the new configuration. Users don't need to handle any special port, they can input the original web address ```freecompilercamp.org``` as usual. The server will automatically forward the requests to proper docker containers. 

# Reference

[Official guide of PWD deployment](https://github.com/play-with-docker/play-with-docker/blob/master/README.md)

[Deploying PWD in your own infrastructure](https://github.com/play-with-docker/play-with-docker/wiki/Deploying-PWD-in-your-own-infrastructure)

[Running Play with Docker on AWS](https://www.n0r1sk.com/post/running-play-with-docker-on-aws/)

[Deploying play-with-docker.com on my machine](https://jmkhael.io/deploying-play-with-docker-com-on-my-machine/)