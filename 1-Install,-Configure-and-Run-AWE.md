# 1. Installation
The recommended installation method is with Docker. If you prefer a manual installation please use our Dockerfiles for instructions. Note that these Dockerfiles create statically compiled binaries that you can easily use without Docker. (Also note that the AWE worker binary is named awe-client.)

The easiest way to install AWE is to use docker images. Requirement is an installation of Docker, e.g. using ubuntu:

```bash
sudo apt-get update && sudo apt-get -y install docker.io
```

Optional: Docker requires quite some disk space, you can set these environment variables to tell docker to use ephemeral disk space in the docker config file:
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

## Get AWE Docker image
Download AWE image from DockerHub:
```bash
sudo docker pull skyport/awe
```

Optional: You can also build the image on you own from Dockerfiles. The Dockerfiles for AWE worker and AWE server can be found here:

AWE worker and AWE server:
[https://github.com/MG-RAST/Skyport/tree/master/dockerfiles/awe](https://github.com/MG-RAST/Skyport/tree/master/dockerfiles/awe)

MongoDB:
[https://github.com/MG-RAST/Skyport/tree/master/dockerfiles/mongodb](https://github.com/MG-RAST/Skyport/tree/master/dockerfiles/mongodb)

Example:
```shell
docker build -t skyport/awe:latest https://raw.githubusercontent.com/MG-RAST/Skyport/master/dockerfiles/awe/Dockerfile
```

If you want to create minimal AWE containers that contain only a statically compiled binary without any OS base image, see this documentation:

[https://github.com/wgerlach/AWE_develop](https://github.com/wgerlach/AWE_develop)

# 2. Run AWE
## AWE worker
The AWE worker will store files on the host in the DATADIR directory. Do not forget to specifiy the AWE server url. Here the AWE worker is completely configured by command line parameters and does not need a configuration file.  This command will run AWE worker as a demonized container:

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


## AWE server

### awe-server configuration file template:

https://raw.githubusercontent.com/MG-RAST/AWE/master/templates/awes.cfg.template

Config file specification is available at, or use "awe-server --help"

https://github.com/MG-RAST/AWE/wiki/AWE-config-file-manual

### MongoDB	
AWE server requires a MongoDB instance:

Dowload/build MongoDB image:
```shell
docker pull skyport/mongodb
or
docker build -t skyport/mongodb:latest https://raw.githubusercontent.com/MG-RAST/Skyport/master/dockerfiles/mongodb/Dockerfile
```

MongoDB example invocation:
```bash
docker run -d --name awe-mongodb -v /media/ephemeral/awe-server/mongodb/:/data/db --expose=27017 skyport/mongodb:latest /usr/bin/mongod
```


### Shock
For installation and configuration of Shock, please refer to https://github.com/MG-RAST/Shock

### Execute AWE server

Replace variable: ${PUBLIC_IPV4} !
```bash
/usr/bin/docker run --rm --name awe-server -p 80:80 -p 8001:8001 -v /media/ephemeral/awe-server/awe-server.cfg:/awe-config/awe-server.cfg -v /media/ephemeral/awe-server/data/:/mnt/data/awe/  --link=awe-mongodb:mongodb  skyport/awe:latest /gopath/bin/awe-server --hosts=mongodb  --debuglevel=1 --conf=/awe-config/awe-server.cfg  --use_app_defs=yes --site-port=80 --api-port=8001 --api-url=http://${PUBLIC_IPV4}:8001 --site-url=http://${PUBLIC_IPV4}:80 --title=myAWEserver --recover
```
Comments:<br>
port 80: AWE server monitor<br>
port 8001: AWE server API<br>
"-v" mounts host to container directories <br>
"--link" connects AWE server and mongodb

	
AWE options:	
--recover: if this flag is set,	awe-server will	automatically recover the queue before last time it was shut down.
--debug:	set the	debug log level	from 0	to 3, by default debug log is not printed
--dev: print simple queue statistics to stdout every 10 seconds
	

Check logs:	
* Log location: \<path/to/awe/logs\> configured in config file.
* Log types: access.log, error.log, debug.log, event.log, perf.log


# 4. AWE Web Monitor
TODO: this requires update, this is partly automatic now.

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