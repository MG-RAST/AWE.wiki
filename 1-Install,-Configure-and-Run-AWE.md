# 1. Installation
You can either use docker to install AWE or do a manual installation. (Note that the AWE worker binary is named awe-client.)

## 1.0 Docker-based installation
(instructions are experimental)
The easiest way to install a AWE worker is to use docker images. Requirement is an installation of Docker, e.g. using ubuntu:

```bash
sudo apt-get update && sudo apt-get -y install docker.io
```

Docker requires quite some disk space, you can set these environment variables to tell docker to use ephemeral disk space in the docker config file:
```bash
# /etc/default/docker.io
export TMPDIR=/media/ephemeral/tmp/
export DOCKER_OPTS="-g=/media/ephemeral/docker"
```

Create tmp dir:
```bash
mkdir /media/ephemeral/tmp/
```
And restart docker: 
```bash
sudo service docker.io restart
```

### Get AWE image
You can either A) use a pre-compiled image from Docker Hub, e.g.:

```bash
sudo docker pull skyport/awe
```

Or B), compile from Dockerfiles. The Dockerfiles for AWE worker and AWE server can be found here:

AWE worker and AWE server (without MongoDB):
[https://github.com/MG-RAST/Skyport/tree/master/dockerfiles/awe](https://github.com/MG-RAST/Skyport/tree/master/dockerfiles/awe)

AWE server _with_ MongoDB, depends on AWE base image above:
[https://github.com/MG-RAST/Skyport/tree/master/dockerfiles/awe-server-with-mongodb](https://github.com/MG-RAST/Skyport/tree/master/dockerfiles/awe-server-with-mongodb)

Example:
```shell
docker build -t skyport/awe:latest https://raw.githubusercontent.com/MG-RAST/Skyport/master/dockerfiles/awe/Dockerfile
#only needed if you run MongoDB inside the AWE server container
docker build -t skyport/awe-server:latest https://raw.githubusercontent.com/MG-RAST/Skyport/master/dockerfiles/awe-server-with-mongodb/Dockerfile
```

If you want to create minimal AWE containers that contain only a statically compiled binary without any OS base image, see this documentation:

[https://github.com/wgerlach/AWE_develop](https://github.com/wgerlach/AWE_develop)

### Run AWE worker
The AWE worker will store files on the host in the DATADIR directory. Do not forget to specifiy the AWE server url. This command will run AWE worker as a demonized container:

```bash
export DATADIR=/media/ephemeral/awe-client/
mkdir -p ${DATADIR}
/usr/bin/docker run -d --name awe-client -v /var/run/docker.sock:/var/run/docker.sock -v ${DATADIR}:${DATADIR}  skyport/awe /gopath/bin/awe-client --data=${DATADIR}/data --logs=${DATADIR}/logs --workpath=${DATADIR}/work  --serverurl=<awe_server> --group=docker --supported_apps=*
```

To run in foreground replace "-d" with "-t -i --rm" 
```bash
/usr/bin/docker run -t -i --rm --name ...
```

Verify the container is running:
```bash
sudo docker ps
```




## 1.1 Installation without Docker
If you want to do a manual installation you can follow these instruction. The installation steps in the following are examples for Ubuntu.

```shell
sudo apt-get -y install mongodb-server bzr make gcc mercurial git
```

Note that mongodb-server is only needed for the AWE server.

### 1.1.1 Install Go programming language:
```bash
apt-get install golang
```

or

```bash
cd ~
mkdir -p ~/gopath
hg clone -u release https://code.google.com/p/go
cd ~/go/src ./all.bash
export GOPATH=/home/<user>/gopath
export PATH=$PATH:/home/<user>/go/bin:/home/<user>/gopath/bin
export PATH=$PATH:${GOPATH}/src/github.com/MG-RAST/AWE/utils
```

Note:
* replace \<user\> with proper user name 
* Optional: edit .bashrc to export above environmental variable automatically for future use 

### 1.1.2 Get AWE source code and install

```bash
go get github.com/MG-RAST/AWE/...
```
or, if you want to include the git commit number in the binary

```bash
export GITHASH=$(git -C ${GOPATH}/src/github.com/MG-RAST/AWE rev-parse HEAD)
echo ${GITHASH}
go get -ldflags "-X github.com/MG-RAST/AWE/lib/conf.GIT_COMMIT_HASH ${GITHASH}" github.com/MG-RAST/AWE/...
```
	
Both awe-server and awe-client binaries are compiled at this point. Test with:

```bash
${GOPATH}/bin/awe-client --help
${GOPATH}/bin/awe-client --show_git_commit_hash
```

### 1.1.3 Get Shock source code and install

<code>go get github.com/MG-RAST/Shock/...</code>
	
* Shock can be installed on different machine, following step 1.1, 1.2, and 1.4
* For detailed Shock configuration, please refer https://github.com/MG-RAST/Shock

# 2. Configure AWE

awe-server config file template:

https://raw.githubusercontent.com/MG-RAST/AWE/master/templates/awes.cfg.template

awe-client config file template:

https://raw.githubusercontent.com/MG-RAST/AWE/master/templates/awec.cfg.template

Config file specification is available at:

https://github.com/MG-RAST/AWE/wiki/AWE-config-file-manual

# 3. Run AWE server and clients

## 3.1	Run awe-server
	
1. Make sure local accessible MongoDB is	running	
2. Make sure at	least one Shock	instance is running and	accessible via http	
3. Start awe-server by command:	

<code>awe-server –conf \<path/to/cfg\> [-recover] [-dev] [-debug 0-3]</code>
	
Options:	
-recover: if this flag is set,	awe-server will	automatically recover the queue before last time it was shut down.
-debug:	set the	debug log level	from 0	to 3, by default debug log is not printed
-dev: print simple queue statistics to stdout every 10 seconds
	
## 3.2	Run awe-client

<code> awe-client –conf \<path/to/cfg\> [-profile \<path/to/profile\>] [-debug 0-3]</code>
	
## 3.3	Check logs	
	
* Log location: \<path/to/awe/logs\> configured in config file.
	
* Log types: access.log, error.log, debug.log, event.log, perf.log


# 4. AWE Web Monitor

# 4.1 Configure the web interfaces and monitor jobs with web monitor
**WARNING**: Soon deprecated. The default configuration will be automatically set up and does only require the port to be defined on which the AWE Monitor listens.

1) Configure the web site path in awe.cfg for awe-server

e.g.
 
    [Directories]
    Site=/Users/wtang/gopath/src/github.com/MG-RAST/AWE/site   #where the js are
    [Ports]
    site-port=8080    #what port you want to use as the web interface

2) Create a config file (config.js) under server machine $GOPATH/src/MG-RAST/AWE/site/js

you can rename config.js.tt to config.js, and edit the content of config.js:

e.g.

    var RetinaConfig = {
        "awe_ip": "http://140.221.84.148:8000",
        "workflow_ip": "http://140.221.84.148:8000/awf"
    }

* 140.221.84.148:8000 is the external server API URL. 
* After above configuration, your web interface can be accessed by: http://140.221.84.148:8080/
* You can use localhost as the ip address, but then you can only access the web interface from the local machine by http://localhost:8080

# Notes
To update vendorized code in AWE
```bash
cd AWE
go get -v github.com/mjibson/party
party -d vendor -c -u
```