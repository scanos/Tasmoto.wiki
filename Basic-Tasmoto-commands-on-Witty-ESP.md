## To change the dimmer value
cmnd/sonoff_witty12/SENSOR/dimmer 0 or Dimmer 0 
To change the color value of built in LED
cmnd/sonoff_witty12/SENSOR/Color #FBE274 or Color #FBE274

## To turn the device on and off 
cmnd/sonoff_witty12/POWER ON

## Check status
stat/sonoff_witty12/STATUS

## Basic Rules 
rule1 on Backlog SR04#Distance<100 do Dimmer 80; delay 10; do Dimmer 0 endon
rule2 on SR04#Distance<100 do WebSend [192.168.1.198] POWER1 1 endon on SR04#Distance>100 do WebSend [192.168.1.198] POWER1 0 endon
rule1 on SR04#Distance<100 do Backlog WebSend [192.168.1.198] POWER1 1; delay 3000; WebSend [192.168.1.198] POWER1 0 endon
## Find out information on Time
15:09:25 CMD: stat/sonoff_witty12/STATE 7
15:09:25 RSL: stat/sonoff/RESULT = {"Time":"2019-09-27T15:09:25","Uptime":"0T06:24:54","Heap":13,"SleepMode":"Dynamic","Sleep":50,"LoadAvg":20,"POWER":"OFF","Dimmer":80,"Color":"CCCCCC","HSBColor":"0,0,80","Channel":[80,80,80],"Scheme":0,"Fade":"OFF","Speed":1,"LedTable":"ON","Wifi":{"AP":1,"SSId":"BTHub6?????","BSSId":"A0:39:EE:5B:CC:2C","Channel":11,"RSSI":56,"LinkCount":1,"Downtime":"0T00:00:11"}}
