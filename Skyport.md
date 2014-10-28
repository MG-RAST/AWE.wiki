##Create Docker images

Docker images can be created either with Dockerfiles or manually by making a snapshot of a container.

### Dockerfiles
Dockerfiles contain installation instructions (similar to a Bash script) that are used to build Docker images. Each RUN instruction is executed in its own container. The filesystem modifications of each container are saved in an image layer. The resulting image from this build process consists of multiple layers representing the history of the build process.

A simple example:
```shell
docker build -t skyport/velvet:1.2.10 https://raw.githubusercontent.com/MG-RAST/Skyport/master/dockerfiles/velvet/Dockerfile
```

Examples for such Dockerfiles can be found 

[https://github.com/MG-RAST/Skyport/tree/master/dockerfiles](https://github.com/MG-RAST/Skyport/tree/master/dockerfiles)

Documentation for Dockerfiles:

[https://docs.docker.com/reference/builder/](https://docs.docker.com/reference/builder/)

### 


##Upload Docker Images to Shock