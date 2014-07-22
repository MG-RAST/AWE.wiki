1. [[Install AWE|https://github.com/MG-RAST/AWE/wiki/Manual-to-Get-Started#1-install-awe]]
2. [[Configure AWE|https://github.com/MG-RAST/AWE/wiki/Manual-to-Get-Started#2-configure-awe]]
3. [[Run AWE|https://github.com/MG-RAST/AWE/wiki/Manual-to-Get-Started#3-run-awe-server-and-clients]]
4. [[Build workflow and submit jobs|https://github.com/MG-RAST/AWE/wiki/Manual-to-Get-Started#4-build-awe-workflow-and-submit-jobs]]
5. [[Monitor the queue|https://github.com/MG-RAST/AWE/wiki/Manual-to-Get-Started#5-monitor-the-queue]]


## 1. Install AWE

(The commands at each step are examples for Ubuntu)

### 1.1 Install prerequisite software

<code>sudo apt-get -y install mongodb-server bzr make gcc mercurial git</code>

Note that mongodb-server is only needed for the AWE server.

### 1.2 Install	Go programming language:

<code>   cd ~</code>

<code>   mkdir -p ~/gopath </code>

<code>   hg clone -u release https://code.google.com/p/go </code>

<code>   cd ~/go/src ./all.bash </code>

<code>   export GOPATH=/home/\<user\>/gopath </code>

<code>   export PATH=$PATH:/home/\<user\>/go/bin:/home/<user>/gopath/bin </code>

<code>   export PATH=$PATH:/home/\<user\>/gopath/src/github.com/MG-RAST/AWE/utils </code>

Note:
* replace \<use\r> with proper user name 
* Optional: edit .bashrc to export above environmental variable automatically for future use 

### 1.3 Get AWE source code and install

<code>go get github.com/MG-RAST/AWE/...</code>
	
* both awe-server and awe-client are installed at this point

### 1.4 Get Shock source code and install

<code>go get github.com/MG-RAST/Shock/...</code>
	
* Shock can be installed on different machine, following step 1.1, 1.2, and 1.4
* For detailed Shock configuration, please refer https://github.com/MG-RAST/Shock

## 2. Configure AWE

awe-server config file template:

https://raw.githubusercontent.com/MG-RAST/AWE/master/templates/awes.cfg.template

awe-client config file template:

https://raw.githubusercontent.com/MG-RAST/AWE/master/templates/awec.cfg.template

Config file specification is available at:

https://github.com/MG-RAST/AWE/wiki/AWE-config-file-manual

## 3. Run AWE server and clients

### 3.1	Run awe-server
	
1. Make sure local accessible MongoDB is	running	
2. Make sure at	least one Shock	instance is running and	accessible via http	
3. Start awe-server by command:	

<code>awe-server –conf \<path/to/cfg\> [-recover] [-dev] [-debug 0-3]</code>
	
Options:	
-recover: if this flag is set,	awe-server will	automatically recover the queue before last time it was shut down.
-debug:	set the	debug log level	from 0	to 3, by default debug log is not printed
-dev: print simple queue statistics to stdout every 10 seconds
	
### 3.2	Run awe-client

<code> awe-client –conf \<path/to/cfg\> [-profile \<path/to/profile\>] [-debug 0-3]</code>
	
### 3.3	Check logs	
	
* Log location: \<path/to/awe/logs\> configured in config file.
	
* Log types: access.log, error.log, debug.log, event.log, perf.log

## 4. Build AWE workflow and submit jobs

### 4.1 Build workflow template

To submit a job, we need specify workflow template and input data. 

Here is a sample workflow template:

https://github.com/MG-RAST/AWE/blob/master/templates/pipeline_templates/simple_example.template

Following link give a detailed description on workflow document specification:

https://github.com/MG-RAST/AWE/wiki/Workflow-Document-Specification

### 4.2 Submit a job

Job is submitted via REST API (POST). For user convenience, we provide a perl script to wrap the API. The script is available at:

https://github.com/MG-RAST/AWE/blob/master/utils/awe_submit.pl

Usage:

<code>awe_submit.pl ­-awe=localhost:8001 ­-shock=localhost:8000 ­-upload=benchmark.fna ­-pipeline=simple_example.template ­-token="your_kbase_oauth_token"</code>

detailed use case description can be found inside the script.

## 5. Monitor the queue

## 5.1 Configure the web interfaces and monitor jobs with web monitor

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

## 5.2 monitor resources using REST APIs

https://github.com/MG-RAST/AWE/wiki/AWE-APIs