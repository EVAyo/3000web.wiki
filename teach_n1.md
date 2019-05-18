# N1教程

## 目录
* [N1使用指南](#N1使用指南)
* [N1教程-降级-打开U盘启动命令](#N1教程-降级-打开U盘启动命令)
* [N1刷Armbian](#N1刷Armbian)
* [N1备份还原EMMC](#N1备份还原EMMC)
* [N1疑难](#N1疑难)   

***
# N1使用指南
[目录](#目录)

![https://github.com/pin1group/3000web/blob/master/player_images/N1Guide.jpg](https://github.com/pin1group/3000web/blob/master/player_images/N1Guide.jpg)

- 超清版下载地址：
[N1使用指南UHD版](https://github.com/pin1group/3000web/blob/master/zip/N1%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97UHD%E7%89%88_20190515.rar)
- 解压密码：`**PIN1Group**`


# N1教程-降级-打开U盘启动命令
[目录](#目录)


本教程只是将固件刷进固件U盘，插上是固件系统，拔掉是电视盒子(自行刷W大/YFF等TV固件)。
如果没有刷成功，请按照教程一步一步认真重新刷一遍。


```diff
注意:
- 1. 降级成功后，盒子显示版本号依然不变

- 2. 务必断网进行降级，以免官方强制升级，导致变砖 (可能需要短接或TTL救砖)

+   方法: 断网/拔掉路由器WAN口网络
```

　　  
  
教程大纲  
A. 准备工具  
B. 烧录固件U盘准备  
C. 原厂N1盒子降级-打开U盘启动   

　　  
  

　　  
  
A.准备工具

**注意:**   
**`降级过程请断互联网`**，以免官方强制升级，导致变砖 (可能需要短接或TTL救砖)

1. 硬件：　
     - N1盒子 (原厂默认没降级﹑没开U盘系统自动启动)
     - U盘  
     - HDMI线
     - 可 HDMI 的 显示屏 / TV
     - 鼠标
     - PC
     - 路由器 


2. 软件：
     - N1盒子 一键降级工具  (https://www.right.com.cn/forum/thread-340279-1-1.html)
     - 固件 
     - U盘烧录工具 :
          -  建议: Etcher ( https://www.balena.io/etcher/ )
          - win32diskimager
          - USB Image Tool  

　　  
  
B. 烧录固件U盘准备 

1. 下载固件，解压固件

2. 使用烧录工具将固件烧入U盘，写入完成后，拔出U盘待用。
　　  
  
   <img width = "700" src="https://github.com/pin1group/3000web/blob/master/images/etcher.png" alt="图片" align=center />  

   **`建议`**: Etcher界面  
　　  
   <img width = "700" src="https://github.com/pin1group/3000web/blob/master/t_images/win32diskimager01.png" alt="图片" align=center />  

    Win32diskimager 界面   
    (注意：二次写入固件前需要先将内存卡中所有分区删除！)  

　　  
  
C. 原厂N1盒子降级-打开U盘启动    

注意:    
 - 降级成功后，**`盒子显示版本号依然不变`**

 - **`务必断网进行降级`**，以免官方强制升级，导致变砖 (可能需要短接或TTL救砖)  
    方法: 断网/拔掉路由器WAN口网络  

如果店家已刷过固件，即代表已降级刷过机。  
可以跳过降级步骤，直接到 **`[第3步:打开U盘启动]`** 。 


1. 准备工作:
   1) 用`HDMI线`把N1盒子连至`显示屏`，同时把`鼠标`插入`N1盒子USB口`。
   2) 将 N1盒子 连入路由器 获取内网ip
        建议: 断网进行降级，防止官方强制升级 ，导致变砖 。  
        方法: 断网/拔掉路由器WAN口网络  


2. N1降级
   1) 在N1盒子上开启adb : 连续多次(4次)点击 “固件版本号”  
       <img width = "500" src="https://github.com/pin1group/3000web/blob/master/t_images/n1set02.png" alt="图片" align=center />      
        
  
   2) 盒子通过有线或Wifi 后， 纪录获取的 **`IP地址`** （如下图IP为192.168.2.105) 。
       <img width = "500" src="https://github.com/pin1group/3000web/blob/master/t_images/n1set03.png" alt="图片" align=center />      
       
  
   3) 使用电脑连接盒子， 打开 `一键降级工具` ， 进行降级工作:  
      选择［２］进行N1盒子降级， 输入盒子IP ，出现如下图所示：  
       <img width = "500" src="https://github.com/pin1group/3000web/blob/master/t_images/n1set04.png" alt="图片" align=center />     
       
   4) 按任意键开始降级。降级成功后(**`盒子显示版本不变`**)，等待盒子重启。
      <img width = "500" src="https://github.com/pin1group/3000web/blob/master/t_images/n1set05.png" alt="图片" align=center />      
 


    

3. 打开U盘启动命令
   1) 盒子重启后，再次打开 `一键降级工具` ，选［３］进入线刷模式：  
      **注意:**  
      `线刷模式原用于刷入TV固件双公头线`，此处**`借用打开U盘系统启动命令`**。)  
    
   2) 当`提示用双公头线连接`的时候，按任意键继续(固件U盘全过程不用双公头线)。  
      **注意:**  
      - N1盒子重启那刻，插上固件U盘。
      - 如果在N1自带系统开启后，插入U盘会污染盒子文权限 -- **`但只影响日后把系统刷入EMMC`**
      - 日后把系统刷入EMMC，可重刷固件U盘。  
    
      盒子出现下图所示  
      <img width = "500" src="https://github.com/pin1group/3000web/blob/master/t_images/n1set06.png" alt="图片" align=center />      
     

      此处代表N1盒子开机时，能够成功自动启动U盘上的系统。
      <img width = "500" src="https://github.com/pin1group/3000web/blob/master/t_images/n1set07.png" alt="图片" align=center />      
 
      部份无法正常运作情况原因: 
      - 刷固件错误或失败，重新刷固件。
      - 没打开U盘系统启动命令
      - 挑U盘原因，请更换U盘或SD卡+读卡器重新刷固件。

4. 所有步骤已经完成，路由器可以恢复上网。



    　　  
    　　  


# N1刷Armbian 
[目录](#目录)  
感謝 HintLee  

注意: 
1. 降级完成后，版本号不变
2. 務必断网情況(断开路由器WAN)下降级，以免官方强制升级，造成系统错误。

教程链接：https://www.cnblogs.com/HintLee/p/9866485.html
　　　  
　　　  
　　　  
　　　  
# N1备份还原EMMC
[目录](#目录)  

```diff
+ 注意: 
- 刷机有风险，请自行承担。
- 1. 建议: 在刷写  原机EMMC 前，最好先用 ddbr 指令备份 原EMMC分区 (可用作救分区表)。
- 2. 借用DDBR，理论上可以借用 (备份及还原 DDBR档) 切换各种已刷过的EMMC系统，减少各种复杂刷机步骤。
     如从 小钢炮<>Openwrt<>电视盒子<> Armbian
```

參考帖子:  N1 eMMC 镜像，理论上可以用于TTL救砖  
https://www.right.com.cn/forum/thread-335882-1-1.html
帖子自带N1原机EMMC镜像，以后还原EMMC分区作用。


1. U盘写入XQ7大神的Armbian 5.60版 ( 任何armbian包皆可，只是使用借用ddbr命令 )  
     链接：https://share.weiyun.com/5MouLHG 密码：yrs6pj  [20190111更新]   

   **Etcher**  
   <img width = "700" src="https://github.com/pin1group/300web/blob/master/images/etcher.png" alt="图片" align=center />  
　　  

 
2. N1盒子启动`U盘固件系统 `   
    使用 `SSH工具` 连入N1的 Armbian系统，先进行帐号初始化。（**`Xshell / Final Shell 等SSH工具`**）   
    或者  
    在N1盒子上插入键鼠﹑显示器进行  
     ```ruby
     Armbian帐号:　　root  
     Armbian密码:　　1234  
     ```
     <img width = "500" src="https://github.com/pin1group/300web/blob/master/t_images/winscp01.png" alt="图片" align=center />  　　  
    输入原密码一次，更改密码输入两次 ，Ctrl+C取消新建用户


3.   再次使用`SSH工具`连入N1的 Armbian系统 ,  先执行
     ```ruby
     ddbr
     ```
     `backup` 　即备份EMMC  
     `restore` 　即还原EMMC备份档  
     <img width = "500" src="https://github.com/pin1group/300web/blob/master/t_images/ddbr01.png" alt="图片" align=center />  

     备份档案大小会根据U盘大小进行压缩。 (U盘容量建议4G以上)  
     完成后，可以使用 Putty工具 提取位于 `/ddbr/` 下的 `.img.gz`档案  
　　　  
　　　  
　　　  
　　　  
***

# N1疑难
[目录](#目录)  

N1无法正常运作固件U盤情况    
原因:     
      - 刷固件错误或失败，重新刷固件。  
      - 没打开U盘系统启动命令  
      - 挑U盘原因，请更换U盘或SD卡+读卡器重新刷固件。  