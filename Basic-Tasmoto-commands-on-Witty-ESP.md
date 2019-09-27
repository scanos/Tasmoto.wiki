To change the dimmer value
cmnd/sonoff_witty12/SENSOR/dimmer 0 or Dimmer 0 
To change the color value of built in LED
cmnd/sonoff_witty12/SENSOR/Color #FBE274 or Color #FBE274

To turn the device on and off 
cmnd/sonoff_witty12/POWER ON

Check status
stat/sonoff_witty12/STATUS

Basic Rules 
rule1 on Backlog SR04#Distance<100 do Dimmer 80; delay 10; do Dimmer 0 endon
rule2 on SR04#Distance<100 do WebSend [192.168.1.198] POWER1 1 endon on SR04#Distance>100 do WebSend [192.168.1.198] POWER1 0 endon
rule1 on SR04#Distance<100 do Backlog WebSend [192.168.1.198] POWER1 1; delay 3000; WebSend [192.168.1.198] POWER1 0 endon