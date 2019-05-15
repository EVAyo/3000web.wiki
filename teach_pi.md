# Pi教程

## NanoPi Neo2 如何刷入固件
 
1. 准备工作：  
- 设备： Orange Pi Zero Plus / NanoPi Neo2     
- 工具： Micro usb数据线、TF卡、读卡器  
- 网络： 猫、路由、网线、电脑、浏览器  
- 软件：   
   - Etcher【建议：全平台】  
   - Win32DiskImager【windows】  

2. 具体步骤：   
　　  
  2.1. 下载固件，並解压  
　　  
  2.2. 写入固件到TF卡  
  
   将TF卡插入读卡器，并连接至PC端。  
   开启写入软件选择，选择xxx.img，点击写入，即完成固件的写入。  

   **Etcher**  
   <img width = "700" src="https://github.com/pin1group/3000web/blob/master/images/etcher.png" alt="图片" align=center />  
　　   
   
   **Win32DiskImager**  
   (注意：二次写入固件前需要先将内存卡中所有分区删除！)  
   <img width = "700" src="https://github.com/pin1group/3000web/blob/master/t_images/win32diskimager01.png" alt="图片" align=center />  
　　    
  2.3. 启动Pi  
      将TF卡插入 Pi 的卡槽中，再用网线接入到路由器Lan口。  
      以及使用Microusb口为供电 (可用手机5v充电头/路由器/光猫USB供电) 。  
　　  
      等待10秒后  
      -Pi主板亮起绿灯(neo2是红灯)，即表示启动成功。  
      -亦可插上网线，网卡灯亮(闪)即表示启动成功。  
　　  
2.4.  进入Pi后台 
      刷机完成后将Pi连接主路由Lan口，然后进主路由找Pi的IP 。  
      浏览器输入ip即可进入后台 。  

