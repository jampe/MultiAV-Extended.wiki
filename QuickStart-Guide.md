# Installation
The following steps have to be executed in order to get MultiAV:Extended working. The guide is written for ubuntu bionic, but should work with other distributions with minor adjustments as well.
1. Make sure your system is up to date.
```
sudo apt update
```
2. Install docker
```
sudo snap install docker
```
3. [**Optional**] Install docker-machine. Note: docker-machine is required when using auto-scale only. If you do not plan to use this feature, skip this step. For additional information regarding docker-machine, use the official documentation at: https://docs.docker.com/machine/.
```
base=https://github.com/docker/machine/releases/download/v0.16.0 &&
  curl -L $base/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine &&
  sudo install /tmp/docker-machine /usr/local/bin/docker-machine
```
4. Install git, python3 and pip for python3:
```
sudo apt install git python3 python3-pip
```
5. Clone the MultiAV:Extended repository
```
git clone https://github.com/danieljampen/multiav.git
```
6. Install MultiAV:Extended via pip. This automatically installs all dependency packages as well.
```
cd multiav
pip3 install -e . 
```

# Configuration
MultiAV:Extended is configured via one config file called config.cfg. The file is annotated with additional comments explaining most of the parameters. For additional information about the configuration file, checkout the config.cfg page of the wiki [here](https://github.com/danieljampen/multiav/wiki/Configuration).
```
vi multiav/config.cfg
```
# Start the web interface
MultiAV:Extended can be used as python module (see the python api documentation [here]()) or via web interface. To start the web interface and the REST API, execute the following command:
```
cd multiav
sudo python3 scripts/runserver.py
```
Per default, the web server listens on port 8080. Access the web interface via http://localhost:8080
### Web interface deployment
MultiAV:Extended uses web.py as framework. Please refer to the web.py documentation for multiple deplyoment examples [here](http://webpy.org/cookbook/#deployment)