## 1. Install AWE

(The commands at each step are examples for Ubuntu)

### 1.1 Install prerequisite software

<code>sudo apt-get -y install mongodb-server bzr make gcc mercurial git</code>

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

## 5. Monitor the queue (web interfaces)
