# Fablab London - Internet of Things 

![Node MCU](http://www.seeedstudio.com/depot/images/113990105%201.jpg)

1. [Setting up the software toolchain](https://github.com/SmartSouth/FABLAB/wiki#setting-up-the-software-toolchain)

4. [The anatomy of code](https://github.com/SmartSouth/FABLAB/wiki#the-anatomy-of-code)

3. [Social media and IoT: IFTTT](https://github.com/SmartSouth/FABLAB/wiki#social-media-and-iot-ifttt)

4. [Blynk app](https://github.com/SmartSouth/FABLAB/wiki#blynk_app)

5. [An online dashboard: io.adafruit.com](https://github.com/SmartSouth/FABLAB/wiki#an-online-dashboard-ioadafruitcom)

## Setting up the software toolchain

1. Download the Arduino IDE from <https://www.arduino.cc/en/Main/Software>

2. Install the IDE and go to 'Settings' or 'Preferences' and copy-paste the following link to the '_Additional Board Manager URLs'_ field: http://arduino.esp8266.com/stable/package_esp8266com_index.json
![ifttt5](https://cloud.githubusercontent.com/assets/16908189/13906743/0b9ecb10-eed6-11e5-9450-fb0a2ad64c7a.jpg)

3. Open Boards Manager from Sketch > Include Library > Manage Libraries menu and install esp8266 platform (and don't forget to select your ESP8266 board from Tools > Board menu after installation).
![ardu_libraries_manager](https://cloud.githubusercontent.com/assets/16908189/13905827/a0d0cf08-eec2-11e5-8aa7-c84ff12f0ca8.jpg)

4. Download and install the USB driver from [https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)

5. Connect the board with the USB cable. The settings in 'Tools' menu should look like this:

![ardu_esp](https://cloud.githubusercontent.com/assets/16908189/13906766/91a8e0c4-eed6-11e5-8f76-20da6be84d03.jpg)

 


## The anatomy of code

Open a new sketch in the Arduino code editor and copy-paste the following sketch: [Blink.ino](https://github.com/SmartSouth/FABLAB/blob/master/Blink.ino) Upload the sketch! 

## Social media and IoT: IFTTT

1. Register on ifttt.com and create a new 'recipe'. ![IFTTT recipe](https://cloud.githubusercontent.com/assets/16908189/13905978/d361c384-eec5-11e5-9514-9c7ccf8058e2.jpg) For the trigger, set the 'Maker' channel. You will need to add the channel and take note of the 'key' you get (which looks something like this: 'rRC7V7RFkcBqqvNoPoijnn'). Once you selected the channel, click on 'Receive Web Requests' 
![ifttt2](https://cloud.githubusercontent.com/assets/16908189/13906098/7d6c05d8-eec6-11e5-8f08-c818ba73acdb.jpg)
Write 'fablab' in the 'Event Name' field!
![ifttt3](https://cloud.githubusercontent.com/assets/16908189/13906114/cea165e2-eec6-11e5-9e60-7e5daf6283c0.jpg)
In the 'Chose Action Channel' and write 'gmail' int field. Add the channel and click on 'Send An Email'.
![ifttt4](https://cloud.githubusercontent.com/assets/16908189/13906135/2f10d7d2-eec7-11e5-86c7-2fe7c1cfe755.jpg)
Finally, set an email address where IFTTT sends an email every time the trigger event happens. 
3. Copy and paste the following code to the Arduino IDE: [IFTTT.ino](https://github.com/SmartSouth/FABLAB/blob/master/IFTTT.ino) 
4. Update the WIFI network credentials (WIFI network name and password) and insert your key at the top of the code at 'const char *privateKey'. Upload the code and you're ready to go!


## Blynk_app

1. Download and install the 'Blynk' app from your phones app store 

2. Register when prompted

3. Create a new project and email yourself the key! 

## An online dashboard: io.adafruit.com