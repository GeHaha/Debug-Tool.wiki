# Debug-Tool
###  界面
![上位机软件界面](https://github.com/GeHaha/Practice/blob/master/slam_car/pic/debug-tool.png)

### 通讯方式
1. 串口
2. TCP/UDP

### 数据包格式
 数据包：包头、数据段、CRC效验码

```
class SerialPackage:
    def __init__(self):
        self.Head = DataHead()
        self.byData = []               # data content, max size is 
        self.check = 0x0000
```


* 包头

由模块ID、数据长度、数据ID、接收长度构成共6个字节；

```
class DataHead:
    def __init__(self):
        self.__moduleId__ = MODULEID    # fixed for MODULEID  9.24  birthday
        self.dataId   = 0x0000
        self.dataLen  = 0x00
self.recvLen = 0x00
```


