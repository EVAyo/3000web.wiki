# 數播(MoOde使用指南)

## 目录
- [固件准备](#固件准备)
- [数播登陆方式](#数播登陆方式)
- [参数设置](#参数设置)
- [音频文件加载](#音频文件加载)
- [播放界面定制](#播放界面定制)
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
* 需要只连接WIFI的用户，可关闭 Wait for eth0 address 即可；
* 需要自定义Hostname来方便http://xxx.local/登陆，请在SSH中输入armbian-config指令，并进去修改Hostname。


4. 挂载音源，点击“**Library**”

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config02.jpg)

* 点击“**Create**”，创建新的音源，一般是NAS的音乐文件夹

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config14.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config14.jpg)

* 点击“**Scan**”后，在下拉列表中找到你本地NAS上已经分享的连接

* 注意：
> 若为匿名账号，请在UserID中输入**guest**，Password留空

> 若SAMBA源为高版本，请在Advanced-Mount flags中设定vers=3.0 (默认值为1.0)

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config15.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config15.jpg)


* NFS源挂载，需要在Path-Edit中手动输入链接地址。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config16.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config16.jpg)


* 音源挂载完毕后，请回到首页，按右上角列表中的“**Update Library**”，MoOde就会对进行刮削。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config17.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config17.jpg)


* 过一会儿后，按首页的刷新图标，将会自动出现NAS字样，其中就是MoOde对你所添加音源的刮削列表；首页右上角的转圈仍为停止，说明此时刮削工作仍未完成，建议不要进其他行任何操作。

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config18.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config18.jpg)


* 若用户因特殊原因，想立即中止刮削并保留之前的刮削结果列表，请至Config-Audio-MPD Options-MPD Settings，点击“**Restart**”，等它完成页面的自动刷新且给出MPD Restart已完成的提示后，中止刮削的动作才算完成。

_注意：每次刮削操作完成后，需等待若干时间，后台才能完成相关文件的索引工作，才能再次进行刮削操作。_

![https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config19.jpg](https://github.com/real-pin1group/3000web/blob/master/player_images/Moode_config19.jpg)


***
# 音频文件加载
[返回目录](#目录)

- 进入“**Library**”，点击“**Create**”加载内网中的NAS资源

![https://github.com/pin1group/3000web/blob/master/player_images/config07_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config07_moode.JPG)


- 先扫描内网的NAS设备后选择存有音频文件的NAS分区（建议EDIT将加载NAS的具体地址编辑上去，而非NAS的HOST名称）
- 输入加载分区的访问账号与密码，若默认为**匿名访客**模式，请在**User ID**的项目内填入**guest**，密码留空
- 设置加载分区的名称后，点击左上角的SAVE按钮，并返回上一页

![https://github.com/pin1group/3000web/blob/master/player_images/config08_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config08_moode.JPG)


- 成功加载分区后，播放资源里就能有该地址的选择：点击NAS

![https://github.com/pin1group/3000web/blob/master/player_images/config09_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config09_moode.JPG)


- 第一次加载成功NAS分区，地址前面会有绿色的✔
- 第一次加载的分区，数播系统将自带扫描其内所有目录下的音频文件及相关封面等，右上角有标识加载中的转圈（扫描时间长短视文件多寡为准）
- 之后若加载分区内新增或更新了音频内容，可点击UPDATE进行资料库的更新扫描

![https://github.com/pin1group/3000web/blob/master/player_images/config07_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config07_moode.JPG)


- 若要加载某个目录或音频文件到播放列表，可点击该目录或音频文件前的图标弹出相关菜单

![https://github.com/pin1group/3000web/blob/master/player_images/config10_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config10_moode.JPG)

***
# 播放界面定制
[返回目录](#目录)

- 若MPD的Volume Control设置成**Disabled**，播放界面中的播放音量即不可调整，音量由终端（音箱、功放等）负责控制；
- 若MPD的Volume Control设置成**Software**，播放界面中的播放音量**默认为0**，请按实际需求进行调整

![https://github.com/pin1group/3000web/blob/master/player_images/config11_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config11_moode.JPG)


- 点击右上角菜单，选择Appearance，可对播放界面进行定制

![https://github.com/pin1group/3000web/blob/master/player_images/config12_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config12_moode.JPG)


- 可加载自己喜欢的壁纸作为播放界面的背景图案，壁纸大小不得大于1M，Alpha blend(背景图透明度）设置成1.0以下即可

![https://github.com/pin1group/3000web/blob/master/player_images/config13_moode.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config13_moode.JPG)


***

# 设备适配
[返回目录](#目录)

**当前已经适配固件的设备：**

- 树莓派3B/3B+/4
- N1
- 贝壳云
- OrangePi Zero Plus
- NanoPi Neo2 (屏幕功能暂时未适配）


***