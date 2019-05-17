# 

https://www.right.com.cn/forum/thread-396711-1-1.html


今天到手一个斐讯N1砖机，插电啥都不显示，灯亮，短接法不行，1%就凉了

准备工具：   

硬件
  1. TTL线  
  2. USB双公头  
  3. 小电线若干(焊接)  

軟件:
  1. N1 降级包N1_V2.19_imgs  解压后包含:`bootloader.img` ﹑ `recovery.img` ﹑  `boot.img`   
        - 链接：https://pan.baidu.com/s/1QqPRTpTwud7mzn6UzJhghg   (提取码：mm5h)
  2. Webpad的2.2线刷包  
     - Webpad的2.2线刷包，里面包含很多工具  
        - https://www.znds.com/tv-1119524-1-1.html  
     - Webpad的2.2线刷包地址  
       -  https://www.znds.com/tv-1118656-1-1.html  

　　　　
　　　　



1. 首先拆开盒子，焊接TTL，主板上标志很明显，都写好了。
   我这个不知道为啥GND死活焊不，于是打表找了C109空焊的C标志那个点也是GND点。
   - RX  接TTL上的 TXD  
   - TX  接TTL上的 RXD  
   - GND 接 GND  

2. 接上TTL，设备管理器看下com多少。  如查得: 设置波率为115200   

3. 将N1_V2.19_imgs解压，`bootloader.img` ﹑ `recovery.img` ﹑  `boot.img`  三个文件放入U盘根目录，然后插入盒子。  

 
4. 然后打开Putty，设置同样的com口和波率  
  


5. n1电源通电，正常会有显示的，一直按CTRL+C正常会进入Uboot模式。
   
   然后分别输入以下三个命令  
   ```Ruby
   usb_update  bootloader bootloader.img
   usb_update  recovery recovery.img
   usb_update  boot  boot.img
   ```

6. 成功后，putty先别动。  
   先看Webpad大神的刷机教程。直到USB_Burning_Tool这个工具点击开始之后，

   U盘拔下，双USB公头连接电脑和盒子。  
 

   putty输入reboot，一直按CTRL+C进入uboot后输入命令update，  
   如果正常，USB_Burning_Tool会有进度条，等待刷机完成点击停止，断电重启即可。  


   刷机中  
 
7. 刷机完成，即救砖完成  
 
8. 如果不正常，盒子断电，重新打开USB_Burning_Tool，检查驱动是否正确，或者换个刷机包，然后再输入命令。  
