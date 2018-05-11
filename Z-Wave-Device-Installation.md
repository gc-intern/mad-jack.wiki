Once you have Domoticz up and running, installation and configuration of your Z-Wave devices can be completed right from the Domoticz dashboard. **Note:** Domoticz uses the Open Z-Wave standard. If using a Z-Wave sensor not listed in the Device overview page, please ensure its compatibility with Open Z-Wave by referencing the list of supported devices [here](https://github.com/OpenZWave/open-zwave/tree/master/config).

## Controller Installation
1. Insert the Aeotech Z-Stick into a USB drive.
2. In the Domoticz dashboard, navigate to **Hardware > Devices**.
3. Near the bottom of the page, you will see the section to add a new device. From the dropdown menu, select **Aeotech Z-Stick Gen 5**
4. Below that, select the device location, usually **/dev/sda1** or similar.
5. Click **Add**. The page will refresh and the device list will update, showing the Z-Stick.

## Sensor-Controller Pairing
1. Unplug the Z-Stick, and press the pair button on top. The LED circle will flash blue.
2. For each sensor, press the pair button.
 **For the ZP3102:** On the back of the device, there is a small recess leading to the pair/reset button. Insert a paperclip into this opening to pair the device with the Z-Stick controller.
 **For the ZP3111:** Open the sensor by releasing the security tabs on the top of the device. On the sensor PCB, press the button on the lower right of the board to enable pairing.
3. The Z-Stick will flash once to indicate successful pairing. Reconnect the Z-Stick to the host machine.
4. The sensors will be displayed in the Domoticz dashboard under **Hardware > Devices**.

**Note:** It may take a few minutes for the Domoticz device list to refresh and display the sensors.

## Sensor Location
Place the sensors within 10 meters of the Z-Stick, on a wall about 5 feet up from the ground.






