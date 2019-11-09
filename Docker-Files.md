There are three important files which need to be updated:

* Dockerfile.base - This is the base docker file which loads the ubuntu environment. 
* Dockerfile.middle - In this docker file we add the user and user group required for the docker environment. This file is dependent upon fcc_docker:0.1, which is an image built from Dockerfile.base.
* Dockerfile.dind - This is the main docker file. This is the file where we up setup our environment, add required tools, like LLVM and ROSE, etc. This file is dependent upon fcc_dind:0.1, which is an image built from Dockerfile.middle.

To build a docker file we use the following command:

```bash
docker build --build-arg docker_storage_driver=vfs -f <docker_file_name> -t <image_name> .
```

In our case we will build the three files individually in the order Dockerfile.base, Dockerfile.middle and the Dockerfile.dind
```bash
cd ~/freeCompilerCamp/play-with-compilers/dockerfiles/dind
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.base -t fcc_docker:0.1 .
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.middle -t fcc_dind:0.1 .
docker build --build-arg docker_storage_driver=vfs -f Dockerfile.dind -t franela/dind .
```

The order of build is important as the files are dependent on other files.