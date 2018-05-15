This page will walk through the steps to install Domoticz. You have two installation options: through a Docker container or through a local installation. Steps for both are included here.

## Domoticz Docker Container
### Find the USB location for container pass-through
When running the Docker container for Domoticz, you must specify a path to the USB device for the Domoticz container to follow. There are a few ways of doing this, and this document will outline using `dmesg` to find this path. Basically, `dmesg` is a Linux logging tool for device drivers, and you'll be concerned with only the most recent output from this tool:

1. Insert the Aeotec Z-Stick into a USB port on your computer.

2. Open a **Terminal** window, and enter:
`dmesg`

You're looking for the last few lines for `ttyACM#` or `ttyUSB#`, where # is a number. This corresponds to the device's _communication device class_ and path. As an example. refer to the screenshot below:
![](https://github.com/gc-intern/mad-jack/blob/master/s-out-dmesg.png?raw=true)

In the above example, our path would be `/dev/ttyACM0`.  Also take note of the **idVendor** and **idProduct** fields. Use these to confirm the correct path by listing all usb devices:
```
lsusb
```
You should find your USB device with **Sigma Designs, Inc.** as a manufacturer, and the **ID** will match the numbers you noted in the previous step. An example below:
![](https://github.com/gc-intern/mad-jack/blob/master/s-out-usb.png?raw=true)

The ID matches the **idVendor**:**idProduct** from above, confirming the correct path as `/dev/ttyACM0`.

### Building and running the Domoticz container

1. In a **Terminal** window, clone the dockerized Domoticz container from the SOFWERX Github:
```
git clone https://github.com/sofwerx/docker-domoticz.git
```
2. Navigate to the cloned directory:
```
cd /home/(your user name)/docker-domoticz
```
3. Use docker-compose to build the Domoticz image.
```
sudo docker-compose build
```
4. Create a container from the image:
``
sudo docker create \
```
Where
*-p

. Navigate your web browser to localhost:8080 to access the Domoticz dashboard.

## Local Installation
1. Download the  Domoticz tar file [here](https://releases.domoticz.com/releases/release/domoticz_linux_x86_64.tgz).
2. Extract the contents and navigate to its directory.
3. Start Domoticz by running Domoticz.sh
4. Navigate your web browser to localhost:8080 ti access the Domoticz dashboard.

