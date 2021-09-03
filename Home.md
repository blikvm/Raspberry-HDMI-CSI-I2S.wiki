## Welcome to the Raspberry-HDMI-CSI-I2C wiki!
### **Module introduction**
C780 is a module that converts HDMI into CSI-2 video & I2S audio. It has two versions: C780A(15pin,CSI-2 2 channel) and C780B(22pin,CSI-2 4 channel).

![C780A](https://github.com/ThomasVon2021/Raspberry-HDMI-CSI-I2C/blob/main/images/C780A.jpg)
![C780B](https://github.com/ThomasVon2021/Raspberry-HDMI-CSI-I2C/blob/main/images/C780B.jpg)
## Hardware parameters
**C780A**
* HDMI input: supports up to 1080P50fps on raspberry pi(Limited by the number of CSI-2 channels)
* HDMI to CSI-2 bridge chip:Toshiba TC358743XBG
* 2 CSI-2 channels & clock
* CSI-2 interface: 15 pin FPC seat, spacing 1.0 mm
* Size: 30 x 65 mm (unbroken PCB size); 30 x 45 mm (PCB size after breaking)
* Install:6 x M2.5
* Power supply:3.3V
* Weight: 9g  

**C780B**
* HDMI input: supports up to 1080650fps on raspberry pi
* HDMI to CSI-2 bridge chip:Toshiba TC358743XBG
* 4 CSI-2 channels & clock
* CSI-2 interface: 22 pin FPC seat, spacing 0.5 mm
* Size: 30 x 65 mm (unbroken PCB size); 30 x 45 mm (PCB size after breaking)
* Install:6 x M2.5
* Power supply:3.3V
* Weight: 9g

## Supported hardware versions
* C780A supports raspberry pi zero, 3a, 3b, 3b +, 4b, CM3 and CM4;
* C780B supports raspberry pi CM3 and CM4
