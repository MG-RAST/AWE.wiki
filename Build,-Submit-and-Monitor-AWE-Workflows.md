## 1. Build AWE workflow and submit jobs

### 1.1 Build workflow template

To submit a job, we need specify workflow template and input data. 

Here is a sample workflow template:

https://github.com/MG-RAST/AWE/blob/master/templates/pipeline_templates/simple_example.template

Following link give a detailed description on workflow document specification:

https://github.com/MG-RAST/AWE/wiki/Workflow-Document-Specification

### 1.2 Submit a job

Job is submitted via REST API (POST). For user convenience, we provide a perl script to wrap the API. The script is available at:

https://github.com/MG-RAST/AWE/blob/master/utils/awe_submit.pl

Usage:

<code>awe_submit.pl ­-awe=localhost:8001 ­-shock=localhost:8000 ­-upload=benchmark.fna ­-pipeline=simple_example.template ­-token="your_kbase_oauth_token"</code>

detailed use case description can be found inside the script.

## 2. Monitor the queue

## 2.1 Configure the web interfaces and monitor jobs with web monitor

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
