## 1. Install AWE (server and client)

(The commands at each step are examples for Ubuntu)

### 1.1 Install prerequisite software

<code>sudo apt-get -y install mongodb-server bzr make gcc mercurial git</code>

Note that mongodb-server is only needed for the AWE server.

### 1.2 Install	Go programming language:

```bash
cd ~
mkdir -p ~/gopath
hg clone -u release https://code.google.com/p/go
cd ~/go/src ./all.bash
export GOPATH=/home/<user>/gopath
export PATH=$PATH:/home/<user>/go/bin:/home/<user>/gopath/bin
export PATH=$PATH:/home/<user>/gopath/src/github.com/MG-RAST/AWE/utils
```

Note:
* replace \<user\> with proper user name 
* Optional: edit .bashrc to export above environmental variable automatically for future use 

### 1.3 Get AWE source code and install

<code>go get github.com/MG-RAST/AWE/...</code>
	
* both awe-server and awe-client binaries are compiled at this point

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
