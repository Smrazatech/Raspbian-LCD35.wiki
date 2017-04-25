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