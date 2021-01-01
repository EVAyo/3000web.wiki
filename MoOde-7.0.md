# 數播(MoOde使用指南)

## 目录
- [固件准备](#固件准备)
- [数播登陆方式](#数播登陆方式)
- [参数设置](#参数设置)
- [自定义音源挂载](#自定义音源挂载)
- [播放界面定制](#播放界面定制)
- [音乐点播](#音乐点播)
- [设备适配](#设备适配)
   

***
# 固件准备
[返回目录](#目录)

- 固件下载地址：[点击此处](https://t.me/NewPiN1Channel)

- 刷机方法：请仔细查看固件中包含的说明档

- 此固件仅为群友体验之用，一切对其商用或以此获得非法收入的行为都与本群无关。

***
# 数播登陆方式
[返回目录](#目录)

- 方法一：
浏览器输入：http://moode.local/

- 方法二：
前往路由器中查找数播的IP地址并输入浏览器，如192.168.1.123

- 注意事项：某些浏览器由于保护策略无法使用方法一登陆。


***
# 参数设置
[返回目录](#目录)

- 首次登陆MoOde，请先进行参数配置后再进行挂载音源等操作；

- 选择右上角的菜单，点击“**Config**”

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config01.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config01.jpg)


1. 设置音频参数，点击“**Audio**”

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg)

* 播放解码器设定，点击“**Edit**”

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config03.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config03.jpg)


* “**Output Device**”列表中选择你需要声音输出的设备名，默认是HDMI软解；若插入USB声卡或解码器后，则可以选择它

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config04.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config04.jpg)


* “**DSD Support**”列表中选择你如何处理DSD音源的解码，Native为硬解（需要解码器适配）；Dop为软解成PCM输出

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config05.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config05.jpg)

* “**Mix Type**”为音量控制的方法，Software为界面控制音量大小（强烈建议终端设备为耳机的用户设置这个模式，否则耳膜Boom……）；Disabled为100%输出并由播放终端的音箱或耳机来控制实际音量


* “**SoX Resampling**”为软升频的操作，可人为将16/44.1的普通无损音源升频到24/96的Hi-Res体验，实际升频效果以个人操作及脑放程度为准。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config06.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config06.jpg)


* “**Audio buffer size**”为播放音乐的缓存，为了更好的点播体验，建议把默认的4M提高到32M以上。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config07.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config07.jpg)


* **Airplay**为水果设备的音乐推送服务；**Spotify**为该app的推送服务；**Squeezelit**为ROON的音乐推送服务，用户可根据自身情况来设置。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config08.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config08.jpg)


* **UPnP/DLNA**为专业无损音乐推送服务，安卓用户推荐用BubbleUPnP来配合使用，具体请参考：[數播(BubbleUPnP使用指南)](https://github.com/real-pin1group/3000web/wiki/BubbleUPnP)。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config09.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config09.jpg)


_注意：UPnP中的A/V Services及OpenHome Services建议按如下图进行设置，否则可能会导致UPnP的播放列表无法完整传输过来MoOde中_

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config10.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config10.jpg)

2. 设置网络参数，点击“**Network**”

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg)

* 当网线连接的时候，默认为DHCP自动获取IP地址，建议用户手动锁定MoOde的IP地址，以便日常登陆访问。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config11.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config11.jpg)


* 若需要设定WiFi连接，用户需首先点击“**Scan**”，之后在SSID的下拉列表中选择你需要连接的2.4G或5G WiFi热点，输入WiFi密码后，点击“**Connect**”即可完成连接。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config12.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config12.jpg)


* 输入WiFi密码后，点击“**Connect**”即可完成连接，连接完成后，WiFi Status会自动显示连接状态，包括可通过WiFi访问的MoOde IP地址。

_注意：点击连接WiFi后，请勿手动刷新页面，否则将可能无法连通，需要将上述步骤再完整执行一遍_

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config13.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config13.jpg)


3. 设置系统参数，点击“**System**”

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg)
- 点击正中间顶部的“**Audio Config**”，进入MPD的设置

![https://github.com/pin1group/3000web/blob/master/player_images/config04_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config04_moode.JPG)

* 默认的设置已完善，无须再调整；
* 需要只连接WIFI的用户，可关闭 **Wait for eth0 address** 即可；
* 需要自定义Hostname来方便 http://xxx.local/ 登陆，请在SSH中输入**armbian-config**指令，并进去修改Hostname。


***
# 自定义音源挂载
[返回目录](#目录)

* 挂载音源，点击“**Library**”

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg)

* 点击“**Create**”，创建新的音源，一般是NAS的音乐文件夹

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config14.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config14.jpg)

* 点击“**Scan**”后，在下拉列表中找到你本地NAS上已经分享的连接

* 注意：
> 若为匿名账号，请在UserID中输入**guest**，Password留空

> 若SAMBA源为高版本，请在**Advanced-Mount flags**中设定vers=3.0 (默认值为1.0)

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config15.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config15.jpg)


* NFS源挂载，需要在**Path-Edit**中手动输入链接地址。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config16.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config16.jpg)


* 音源挂载完毕后，请回到首页，按右上角列表中的“**Update Library**”，MoOde就会对进行刮削。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config17.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config17.jpg)


* 过一会儿后，按首页的刷新图标，将会自动出现NAS字样，其中就是MoOde对你所添加音源的刮削列表；首页右上角的转圈仍为停止，说明此时刮削工作仍未完成，建议不要进其他行任何操作。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config18.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config18.jpg)


* 若用户因特殊原因，想立即中止刮削并保留之前的刮削结果列表，请至**Config-Audio-MPD Options-MPD Settings**，点击“**Restart**”，等它完成页面的自动刷新且给出MPD Restart已完成的提示后，中止刮削的动作才算完成。

_注意：每次刮削操作完成后，需等待若干时间，后台才能完成相关文件的索引工作，才能再次进行刮削操作。_

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config19.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config19.jpg)


***
# 播放界面定制
[返回目录](#目录)

* 点击右上角下拉菜单，选择“**Preferences**”

1. 在Appearance中设定你喜欢的主题与字体颜色

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config20.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config20.jpg)


2. 在Library中设定Tag和海报墙视角下的首页风格配置

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config21.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config21.jpg)


***

# 音乐点播
[返回目录](#目录)

* 在首页左上角的Library下拉列表，可以选择不同的索引风格，包括**Folder**（文件夹）、**Tag**（文件信息）、**Album**（海报墙）。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config22.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config22.jpg)


1. 在**Folder**（文件夹）索引模式下点播：点击文件夹图标，在弹出的列表中选择/添加到播放列表。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config23.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config23.jpg)


2. 在**Tag**（文件信息）索引模式下点播：点击专辑/歌曲图标，在弹出的列表中选择/添加到播放列表。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config25.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config25.jpg)


3. 在**Album**（海报墙）索引模式下点播：点击专辑/歌曲图标，在弹出的列表中选择/添加到播放列表。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config27.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config27.jpg)


4. 在播放界面，可通过点击歌曲名旁边的**...**对播放列表进行删减或播放顺序调整。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config24.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config24.jpg)


5. 在播放界面，可通过点击**专辑封面**跳转回到首页；

6. 若需要更新专辑列表信息，可右击专辑图标并选择“**Update this Folder**”。

***

# 设备适配
[返回目录](#目录)

**当前已经适配固件的设备：**

- 树莓派3B/3B+/4 （请至[官方地址下载](https://github.com/moode-player/moode/releases)）
- N1
- 贝壳云
- OrangePi Zero Plus
- NanoPi Neo2 (屏幕功能未适配）


***