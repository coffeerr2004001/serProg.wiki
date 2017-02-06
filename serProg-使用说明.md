serProg 依赖 esptool 库, 使用前需要先安装[esptool](https://github.com/espressif/esptool)

使用python 运行入口文件 top.py.

step1: windows 系统中, 程序会扫描可用串口, 此时需要确保serT设备已经连接到对应的串口(虚拟串口), 并且进入loader模式.

esp芯片,需要进入loader模式才能烧写,

详见[2A-ESP8266__IOT_SDK_User_Manual文档](http://espressif.com/en/products/hardware/esp8266ex/resources)

对与serT板而言,需要按下按键,复位(或者加电), 使esp芯片进入loader烧写模式.

对于modemcu等板子,连接了DTR,RTS信号用于模拟按键过程, 这个步骤可以省略.

    Available com port:
    ----
    COM10: USB-SERIAL CH340 (COM10) [USB VID:PID=1A86:7523 SER=7 LOCATION=1-4.1.4]
    COM14: USB Serial Port (COM14) [USB VID:PID=0403:6010 SER=7]
    COM15: USB Serial Port (COM15) [USB VID:PID=0403:6010 SER=7]
    Enter com number





