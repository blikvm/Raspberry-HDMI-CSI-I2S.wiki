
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
* 1 The raspberry pi driver hands over all controls to the user or the user's application. By default, EDID is not loaded on the chip so that it can tell which resolutions the HDMI source supports. If you do not have an EDID file, you can create the file edid.txt and copy the following contents to edid.txt.
00ffffffffffff005262888800888888  
1c150103800000780aEE91A3544C9926  
0F505400000001010101010101010101  
010101010101011d007251d01e206e28  
5500c48e2100001e8c0ad08a20e02d10  
103e9600138e2100001e000000fc0054  
6f73686962612d4832430a20000000FD  
003b3d0f2e0f1e0a2020202020200100  
020321434e041303021211012021a23c  
3d3e1f2309070766030c00300080E300  
7F8c0ad08a20e02d10103e9600c48e21  
0000188c0ad08a20e02d10103e960013  
8e210000188c0aa01451f01600267c43  
00138e21000098000000000000000000  
00000000000000000000000000000000  
00000000000000000000000000000000  
Then use the following command to push it to the device.
`v4l2-ctl --set-edid=file=edid.txt --fix-edid-checksums`  
* 2 The driver will not automatically switch to the detected resolution. Use the command to view the currently entered resolution
`v4l2-ctl --query-dv-timings`  
* 3 Use the following command to set the.
`v4l2-ctl --set-dv-bt-timings query`  
* 4 Save video and sound using GStreamer  
  `gst-launch-1.0 v4l2src io-mode=5 ! video/x-raw, format=UYVY, framerate=25/1 ! v4l2h264enc output-io-mode=4 ! video/x-h264,profile=high ! h264parse ! queue ! matroskamux name=mux ! filesink location=foo.mkv alsasrc device=hw:1 ! audio/x-raw,rate=48000,channels=2 ! audioconvert ! avenc_aac bitrate=48000 ! aacparse ! queue ! mux.`  
* 5 If the video and audio are well connected, you will get a playable video foo.kmv under the path of running the above command. If the input video source has sound, you will hear the corresponding sound. Note that the GST command version tested here is below 1.18. If your GStreamer is 1.18 or above, you can try the following test statement. In addition, alsasrc device = HW: 1 represents the sound card of tc358743. You can use "arecord - L" to query.   
`gst-launch-1.0 -vvv v4l2src ! "video/x-raw,framerate=30/1,format=UYVY" ! v4l2h264enc extra-controls="controls,h264_profile=4,h264_level=13,video_bitrate=256000;" ! "video/x-h264,profile=high, level=(string)4.2" ! h264parse ! queue ! matroskamux name=mux ! filesink location=foo.mkv alsasrc device=hw:1 ! audio/x-raw,rate=48000,channels=2 ! audioconvert ! avenc_aac bitrate=48000 ! aacparse ! queue ! mux.`

## Remove the restriction of raspberry pie 1080p30fps & test image
As of October 11, 2021, raspberry pi official website image cannot call input above 1080p30fps. Here is a compiled kernel image that can be used for testing. Download the following three files：
https://mgk9cjip0o.feishu.cn/file/boxcn4OeYZ6pwf0oP89PNNSdRql
https://mgk9cjip0o.feishu.cn/file/boxcnQzakN6cuMvErk23bXoPtRc
https://mgk9cjip0o.feishu.cn/file/boxcnyAu7xOLBhjc40lVeR7Wozf
