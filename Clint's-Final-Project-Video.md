# Overview
Developed a smart watch proof of concept. 
Team members
Clint Furrer 
responsible for:
* RTC
* LCD
* QR Code Reader

Ruben Moreno
* GPS
* Temp sensor
* IO expander

# Video Outline
See video at https://drive.google.com/file/d/1y258-jA9VdGdHsckDKAMJVE3yyBYq1xJ/view?usp=drive_link  
The video demonstrates:  
* The LCD is printing the different menu items
* The buttons are able to navigate the menu and execute different menu items
* The current time is being displayed on the LCD
* That an alarm can be set via QR code. (I set the wrong time in the video so it did not trigger)
proof that the alarm works
<img width="307" height="408" alt="alarmWorking" src="https://github.com/user-attachments/assets/60c41b31-cde5-4ed0-b23f-22c02d758862" />  

* Temperature sensor shows temperature and humidity 
* GPS menu works and shows either Sats in view or coordinates
 
## Challenges
My most difficult challenge when implementing this project were:  
* The Device Tree setup and learning what it did and how it works
* The Alarm handler functions and Unix time vs Readable time 
* How the device drivers on connected into the kernel

## Lessons Learned
The most important topics I learned from this project were: 
* Learned about poll() function and how useful it can be
* JSON files and how that can be useful in saving and reading data back into memory
* How time works in Linux Kernel  

