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

此时用户输入(仅做示例,不区别大小写)
    com10

step2, 校验本地文件,下载固件

    Start check local bin files ...
    local files check error.
    start to download file from cloud
    
    
    get file: boot_v1.6.bin 
    {u'url': u'http://a.vvlogic.com/boot_v1.6.bin', u'add': u'0x0', u'sha1': u'3160a34d245dbb77cbfc1ff0e86db3dbb89b91dd',                 u'filename': u'boot_v1.6.bin'}
    downloading file : http://a.vvlogic.com/boot_v1.6.bin ...
    download done
    file sha1 check pass


    get file: esp_init_data_default.bin 
    {u'url': u'http://a.vvlogic.com/esp_init_data_default.bin', u'add': u'0xfc000', u'sha1': u'cf4d04ec6ebceefe5210b06464f0522f2f44d7c0', u'filename': u'esp_init_data_default.bin'}
    downloading file : http://a.vvlogic.com/esp_init_data_default.bin ...
    download done
    file sha1 check pass
    
    
    get file: blank.bin 
    {u'url': u'http://a.vvlogic.com/blank.bin', u'add': u'0xfe000', u'sha1': u'e0c66649d1434eca3435033a32634cb90cef0f31', u'filename': u'blank.bin'}
    downloading file : http://a.vvlogic.com/blank.bin ...
    download done
    file sha1 check pass


    config.json open error.
    get file: config.json 
    {u'url': u'http://a.vvlogic.com/config.json', u'add': u'0x6f000', u'sha1': u'', u'filename': u'config.json'}
    downloading file : http://a.vvlogic.com/config.json ...
    download done
    file sha1 check skip


    get file: user1.1024.new.2.bin 
    {u'url': u'http://a.vvlogic.com/user1.1024.new.2.bin', u'add': u'0x1000', u'sha1': u'e4efbe6ce3ca867c7cb73aeca14607aaefc38dbf', u'filename': u'user1.1024.new.2.bin'}
    downloading file : http://a.vvlogic.com/user1.1024.new.2.bin ...
    download done
    file sha1 check pass
    Update config file?(y/n)

程序会检查本地文件(包含固件和配置文件), 如果检查不通过,或者缺失,或者版本号不匹配,则从云端下载这些文件.
如果检查通过,则打印以下信息:

    Start check local bin files ...
    all files check ok with version :  1

step3, 生成配置文件,config.json.

    Update config file?(y/n)

这部分对用户来说是可选的,用户可以直接编辑文件 config.json (选择n), 也可以使用向导生成(选择y).
这配置的意义见[配置文件说明](https://github.com/coffeerr2004001/serT/wiki/serT-%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E8%AF%B4%E6%98%8E)
当选择y后,用户需要确认以下配置:

    Wifi config mode: 
    1 for Airkiss or smartConfig(default).
    2 for Fixed in config file.
用户可以输入1,2,或者直接回车默认, 下同.

当用户选择2时, 需要进行以下配置:
    Enter ap ssid:
    demoap
    Enter ap password:
    demopass
其中demoap和demopass就是路由器的用户名和密码.

mqtt服务器的配置

    mqtt server config: 
    1 for eclipse iot broker(iot.eclipse.org:1883)(default).
    2 for vvloigc debug broker(f.vvlogic.com:9001,vv@vv) .
    3 for user specific.

当选择3时,需要制定mqtt服务器.

    Enter mqtt server name:
    f.vvlogic.com
    Enter mqtt server port(default 1883):
    9001
    Enter mqtt username (default null):
    vv
    Enter mqtt password:
    vv

设置波特率:

    Select baudrate: 
    1 for 115200(default)
    2 for 9600
    3 for 74880

设置datatopic:

    Data topic: 
    datadata

step4, 使用esptool烧写:

    Updated local config.json file
    start write boot_v1.6.bin to 0x0
    esptool.py v1.3
    Connecting....
    Running Cesanta flasher stub...
    .......................

注意esptool有一定概率烧写失败, 注意重新开始.







