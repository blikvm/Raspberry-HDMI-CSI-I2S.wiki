
> Drivers C780A and C780B depend on raspberry kernel drivers. The following instructions apply to kernel version 5.4 or later. You can use uname - A to view the corresponding version on the terminal. The following instructions are mainly for reference:
[www.raspberrypi.org](https://www.raspberrypi.org/forums/viewtopic.php?f=38&t=281972 )

## raspistill
This method is applicable to the quick test of C780A using only video. It is worth noting that the compatibility between raspistill and tc358743xbg is not particularly good. Users with problems can refer to the use gstreamer.
* 1 After connecting all the cables, power on the raspberry pi, the C780 indicator lights up normally, turn on the raspberry pi terminal, and enter the following command.  
`ls /dev`  
* 2 In the file name output from the terminal, find out whether video0 appears. If it appears correctly, it indicates that the module has been driven successfully and works normally. Instead of looking at the configuration section below, skip to step 4.  
* 3 If the video0 file is not found, please try to enter the following command on the command line to upgrade the raspberry pie kernel, which needs to be done under the condition of raspberry pie networking.  
`sudo apt-get update`  
`sudo apt-get upgrade`  
* 4 Modify the configuration of raspberry pi, turn on the camera module and input the terminal.  
`sudo raspi-config`  
![3-1](https://github.com/ThomasVon2021/Raspberry-HDMI-CSI-I2C/blob/main/images/3-1.png)  
Move the cursor to the camera option and select enable. When you exit raspi config, you will be asked to restart. You can power off and restart raspberry pi.  
![3-2](https://github.com/ThomasVon2021/Raspberry-HDMI-CSI-I2C/blob/main/images/3-2.png)   
Note: if the video0 file in the / dev path is not found after 3-4 steps, the following troubleshooting scheme is available:
> 1. Confirm whether the HDMI input device has a signal, and test whether it is displayed normally through the screen;
> 2. Confirm whether the resolution and frame rate of HDMI input device are below the maximum input resolution and frame rate;
If there are no problems with the above two points, Google can't solve them well according to the error report. It is recommended to download the latest official image of raspberry pi again. 
* 5 Take pictures with raspistill
Raspistill function: run the camera at the specified time, and capture JPG pictures if necessary.
Use format:  
`raspistill [options]`   
Give several specific examples:  
`#Take a picture after a delay of two seconds (in milliseconds) and save it as image.jpg.`    
`raspistill -t 2000 -o image.jpg`                                         
`#Take a custom size photo. `   
`raspistill -t 2000 -o image.jpg -w 640 -h 480`                           
`#Record a 5-second video clip (1080p25) using the default settings.`    
`raspivid -t 5000 -o video.h264`                                          
`#Save to file a 5-second encoded camera stream image`    
`raspivid -t 5000 -o - > my_ file.h264`       

## Drive configuration
* 1 Edit /boot/config.txt and add the line to the end of the file.
`dtoverlay=tc358743`  
If four CSI-2 channels are used to correctly connect C780B to CM3 or CM4 computing module hardware, the following code needs to be added.
`dtoverlay=tc358743,4lane=1`  
* 2 Use "dmesg | grep CMA" to check the amount of memory allocated to the CMA heap.
`pi@raspberrypi:~ $ dmesg | grep cma`  
`[ 0.000000] cma: Reserved 256 MiB at 0x000000001ec00000`  
If the file allocated to CMA is less than 96MB, edit /boot/config.txt and add.
`dtoverlay=cma,cma-128`  
* 3 Both C780A and A780B support capturing stereo audio from HDMI signal source. Edit /boot/config.txt and add the following code to create audio devices.
`Dtoverlay = tc358743 audio`   
* 4 Restart raspberry pi. If all goes well, you should get a /dev/video0 device. Using "arecord - L" will tell you whether the sound card of tc358743 is loaded correctly
## gstreamer
