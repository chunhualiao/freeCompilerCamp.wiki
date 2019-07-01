## Introduction

FreeCompilerCamp (FCC) is composed of two parts, the main website that contains the tutorials and the Play-With-Compiler (PWC) server that contains the sandbox for users. 

The main website is hosted by ```Jekyll``` on the port 4000. Optionally, You could use ```Apache/Nginx``` to forward the corresponding request on the port 80 to 4000 if the main website and PWC are not deploy on the same server. For example, forward ```classroom.mydomain.com``` to ```classroom.mydomain.com:4000``` for user's convenience. 

The PWC is hosted by ```haproxy```, which is functionally similar with ```Nginx``` and also listens to the port 80. It cannot run simultaneously with ```Apache/Nginx``` because one port can be only listened by one program.

## Prerequisite

OS: Ubuntu 18.04

1. Enable kernel modules:

```bash
sudo modprobe overlay
sudo modprobe xt_ipvs
```

2. Clone FCC repository

```bash
# download the source code to proper folder.
# here we use user home folder as example
cd ~
git clone https://github.com/chunhualiao/freeCompilerCamp.git
```

3. Install required packages

Follow the official guide to install docker.
https://docs.docker.com/install/linux/docker-ce/ubuntu/

```bash
sudo apt install go-dep golang-go docker-compose
```


## Play-With-Compiler Deployment

1. Customization

PWC sandbox can use the default docker image as follows.
```bash
sudo docker pull franela/dind
```

Or a customized docker image can be provided. An example to build FCC sandbox image is given.
Under ```/play-with-compilers/dockerfiles/dind/```, there are three Dockerfile: [Dockerfile.base](https://github.com/chunhualiao/freeCompilerCamp/blob/master/play-with-compilers/dockerfiles/dind/Dockerfile.base), [Dockerfile.middle](https://github.com/chunhualiao/freeCompilerCamp/blob/master/play-with-compilers/dockerfiles/dind/Dockerfile.middle), and [Dockerfile.dind](https://github.com/chunhualiao/freeCompilerCamp/blob/master/play-with-compilers/dockerfiles/dind/Dockerfile.dind). First two are used for environment preparation. The third one is to customize the sandbox.

After making proper changes, remove the current ```dind``` image if any and build a new one.
```bash
cd ~/freeCompilerCamp/play-with-compilers/dockerfiles/dind
sudo docker image rm franela/dind
sudo docker build --build-arg docker_storage_driver=vfs -f Dockerfile.base -t FCC_docker:0.1 .
sudo docker build --build-arg docker_storage_driver=vfs -f Dockerfile.base -t FCC_dind:0.1 .
sudo docker build --build-arg docker_storage_driver=vfs -f Dockerfile.base -t franela/dind .
```

2. Start the server

```bash
cd ~/freeCompilerCamp/play-with-compilers
sudo docker run -d \
        -e DIND_IMAGE=franela/dind \
        -e GOOGLE_RECAPTCHA_DISABLED=true \
        -e MAX_PROCESSES=10000 \
        -e EXPIRY=4h \
        --name pwd \
        -p 80:3000 \
        -p 443:3001 \
        -v /var/run/docker.sock:/var/run/docker.sock -v sessions:/app/pwd/ \
        --restart always \
        franela/play-with-docker:latest ./play-with-docker --name pwd --cname host1 --save ./pwd/sessions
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

2. Start server

```bash
cd ~/freeCompilerCamp/compiler-classroom 
sudo docker-compose up
```

## Reference

[Official guide of PWD deployment](https://github.com/play-with-docker/play-with-docker/blob/master/README.md)

[Deploying PWD in your own infrastructure](https://github.com/play-with-docker/play-with-docker/wiki/Deploying-PWD-in-your-own-infrastructure)

[Running Play with Docker on AWS](https://www.n0r1sk.com/post/running-play-with-docker-on-aws/)

[Deploying play-with-docker.com on my machine](https://jmkhael.io/deploying-play-with-docker-com-on-my-machine/)