This page will walk through the steps to install Domoticz. You have two installation options: through a Docker container or through a local installation. Steps for both are included here.

## Domoticz Docker Container
1. In a Terminal window, clone the dockerized Domoticz container from Github:
```
git clone https://github.com/sofwerx/docker-domoticz.git
```
2. Navigate to the cloned directory:
```
cd /home/(your user name)/docker-domoticz
```
3. Build the docker image from the dockerfile:
```
sudo docker build .
```

This may take a few minutes.
4. Navigate your web browser to localhost:8080 to access the Domoticz dashboard.

## Local Installation
1. Download Domoticz tar file [here](https://releases.domoticz.com/releases/release/domoticz_linux_x86_64.tgz).
2. Extract the contents and navigate to its directory.
3. Start Domoticz by running Domoticz.sh
4. Navigate your web browser to localhost:8080 ti access the Domoticz dashboard.