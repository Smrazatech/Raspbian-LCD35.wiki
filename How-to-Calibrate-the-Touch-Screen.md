Step 1：Install Xinput

`cd LCD-show `

`sudo dpkg -i -B xinput-calibrator_0.7.5-1_armhf.deb`


Step 2:Execute touch calibration commands

`DISPLAY=:0.0 xinput_calibrator`

![](https://github.com/SmrazaKeen/Photo/raw/master/LCD-show/Calibrate/01.jpg)

Then the screen will pop up to touch the calibration interface, you should click one by one with the touch pen on the four calibration points to complete the calibration. After the calibration is completed, the new touch parameters will be displayed, as follow:

![](https://github.com/SmrazaKeen/Photo/raw/master/LCD-show/Calibrate/02.jpg)

Step 3:Modify and Save the calibration of Touch parameter

`sudo nano /etc/X11/xorg.conf.d/99-calibration.conf`

As follow:

![](https://github.com/SmrazaKeen/Photo/raw/master/LCD-show/Calibrate/03.jpg)

If the touch screen is not accurate or the reverse is displayed after running the screen calibration procedure, run the following command and then restart, and run the screen calibration program :
`cd LCD-show`

`sudo dpkg -i -B xserver-xorg-input-evdev_1%3a2.10.3-1_armhf.deb`

`sudo cp -rf /usr/share/X11/xorg.conf.d/10-evdev.conf /usr/share/X11/xorg.conf.d/45-evdev.conf`

`sudo reboot`
