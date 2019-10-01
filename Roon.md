# 數播(Roon使用指南)

## 目录
- [软件准备](#软件准备)
- [登陆方式](#登陆方式)
- [参数设置](#参数设置)
- [音频加载](#音频加载)
- [格式支持](#格式支持)
- [播放控制](#播放控制)
- [遥控播放](#遥控播放)
- [Bridge搭建](#Bridge搭建)
- [设备适配测试](#设备适配测试)
- [派群云音乐库](#派群云音乐库)


***
# 软件准备
[返回目录](#目录)

- 软件下载地址：见TG群的群文件

  ![https://github.com/pin1group/3000web/blob/master/player_images/config00_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config00_roon.JPG)


- 软件安装说明：[和谐版安装说明](https://github.com/pin1group/3000web/blob/master/zip/%E5%92%8C%E8%B0%90%E7%89%88%E5%AE%89%E8%A3%85%E8%AF%B4%E6%98%8E.pdf)
- 说明档访问密码：TG群完整英文群名，注意字母大小写
- 此和谐版软件仅为群友体验之用，一切对其商用或以此获得非法收入的行为都与本群无关。

# 登陆方式
[返回目录](#目录)

- Roon的核心(Core)，即为音乐库，也是系统解析音频的所在。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config01_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config01_roon.JPG)


- 通过不同的遥控器(Remote)，可以控制核心(Core)处理相关的音频文件，并输出至相关的设备(Output)。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config02_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config02_roon.JPG)


- 遥控器(Remote)本身，也可控制核心(Core)处理相关的音频文件，并在遥控器(Remote)上进行播放。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config03_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config03_roon.JPG)


- 一台遥控器(Remote)，可以控制核心(Core)处理相关的音频文件，并输出给不同的多个设备(Output)。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config04_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config04_roon.JPG)


- 下表为不同设备实现不同Roon功能的分工图。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config05_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config05_roon.JPG)


# 参数设置
[返回目录](#目录)

- 无论是Roon，还是Roon Remote，在登陆Core之后等会出现Roon的播放界面。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config06_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config06_roon.JPG)

- Roon Server与Roon Bridge无播放界面。

- 初次进入Roon Core，请先进行设置。

- 为了保证和谐版不会失灵，请在第一次登陆后及时关闭“设置”-“关于”中的“自动更新”功能。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config18_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config18_roon.JPG)


- 在“通用”设置中，打开图示红色标记的开关，保证在音乐库显示时可以区别同一专辑/歌曲的不同版本。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config07_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config07_roon.JPG)


- 在"配置"中，请将红笔圈出的遥控器(Remote)开关打开，以便使用手机/平板的相应APP对Roon Core进行操作。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config13_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config13_roon.JPG)

- 同时，你可根据安装有Roon Core主机的性能，为其选择合适的缓存空间，用以保存音乐库的庞大信息。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config14_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config14_roon.JPG)

- 为了减轻Core主机的CPU压力，请适度调整Roon的实时分析功能，甚至将其关闭。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config15_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config15_roon.JPG)

- “音频”即输出(Output)，Roon为用户囊括了你本地网络中的所有音频输出设备，包括本地aux输出、USB声卡、蓝牙音箱、支持DLNA的智能音箱以及任何可作为音频输出通道(Bridge)的设备。

- “私密空间”的开关可以控制正在操作的设备是作为音频输出(Output)，还是作为遥控器(Remote)。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config16_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config16_roon.JPG)

- Roon Core会根据每个音频输出设备的性能提供对应的参数选项，比如蓝牙音箱只支持最高96khz的采样率，比如XMOS dac支持最高DSD512等，用户可根据设备能力进行自定义调整。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config17_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config17_roon.JPG)


***

# 音频加载
[返回目录](#目录)

- 在“储存”中打开“实时观察”的开关，可以保证添加的音乐库中的任何变动都能即时被系统识别并更新。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config08_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config08_roon.JPG)


- 在“通用”设置中，打开图示红色标记的开关，保证在音乐库显示时可以区别同一专辑/歌曲的不同版本。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config09_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config09_roon.JPG)


- 通过Raidrive或Rclone挂载的云盘（GoogeDrive, OneDrive, Dropbox等），可以轻松得导入Roon Core中作为本地音乐库。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config10_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config10_roon.JPG)


- 同时Roon Core也支持挂载本地NAS上的资源。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config11_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config11_roon.JPG)


- 作为强大的数播系统，Roon还支持账号登陆著名的Hi-res音乐库，如Tidal, qubuz等。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config12_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config12_roon.JPG)

***

# 格式支持
[返回目录](#目录)

- **支持的格式**
```diff
FLAC，AAC，MP3以及DSD的各种格式
```

- **不支持的格式**
```diff
APE，CUE和SACD
```

***

# 播放控制
[返回目录](#目录)

- 完成基本的配置之后，用户可在播放界面右下角的喇叭处，点击跳出当前播放能够进行音频输出的所有设备(Output)。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config19_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config19_roon.JPG)

- 选定一个设备(Output)后，就可以选择专辑/歌曲进行播放；之后，你还可以选定另一个空闲的设备(Output)，为其安排不同或相同的专辑/歌曲的播放。

- 当音频正在播放的时候，用户可以单击播放界面中下方的两点，对该输出设备(Output)的DSP进行进一步的调试。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config20_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config20_roon.JPG)

- 对于支持DSD解码的输出设备(Output)，可选择将所有音频(无论何种音乐格式，有损还是无损)都锁定在原生的Native DSD输出。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config21_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config21_roon.JPG)

- 有时，因作为Roon Core的主机性能不足，或短时间内传输带宽吃紧，将导致较高码率（或升频到高码率）的音频传输失败，这时可尝试打开“动态余量管理”的开关，并进行调试。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config22_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config22_roon.JPG)

***

# 遥控播放
[返回目录](#目录)

- 安卓设备作为Roon的遥控器(Remote)，可前往Google Play中搜索并安装。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config24_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config24_roon.JPG)

- 同时，安卓设备也可前往Roon官网下载[客户端](http://download.roonlabs.com/builds/RoonMobile.apk)


- iOS的Roon Remote在水果商店中可搜索并安装（中国区就有），请注意iOS版本号必须为11以上。

  ![https://github.com/pin1group/3000web/blob/master/player_images/config23_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config23_roon.JPG)

- 推荐Roon Server作为Core(消耗的主机性能最小)，iPad的Roon Remote作为遥控器(播放控制界面的选项最为完整，相当于Roon)。


***

# Bridge搭建
[返回目录](#目录)

- 对于已经拥有Volumio或Moode系统的群友，只要三句话，你就可以轻松（3分钟）的SSH登陆前者的系统后台搭建Roon Bridge。

- 对于树莓派3B及以下设备(armv7hf)，你需要这三句话：

```diff
curl -O http://download.roonlabs.com/builds/roonbridge-installer-linuxarmv7hf.sh
chmod +x roonbridge-installer-linuxarmv7hf.sh
sudo ./roonbridge-installer-linuxarmv7hf.sh
```

- 对于树莓派3B+，N1或贝壳云等设备(armv8)，你需要这三句话：

```diff
curl -O http://download.roonlabs.com/builds/roonbridge-installer-linuxarmv8.sh
chmod +x roonbridge-installer-linuxarmv8.sh
sudo ./roonbridge-installer-linuxarmv8.sh
```

- Bridge搭建完成后，用户可在Roon Core的音频设备中找到并选定使用。


***

# 设备适配测试
[返回目录](#目录)

**Roon Server**
- x86的群晖(Docker,Ubuntu 15) …… **OK**
- Win10主机 …… **OK**


**Roon Bridge**
- Nanopi Neo2 + LG G5 Hifi/XMOS DAC …… **OK**
- OrangePi Zero Plus + LG G5 Hifi/XMOS DAC …… **OK**
- N1/Beikeyun + LG G5 Hifi/XMOS DAC …… **OK**
- 树莓派3b/3b+ + LG G5 Hifi/XMOS DAC/i2S解码板 …… **OK**


**Roon Remote**
- 安卓手机 (三星、小米、一加） …… **OK**
- iPhone …… **OK**
- iPad (iOS11+) …… **OK** （推荐）



***

# 派群云音乐库
[返回目录](#目录)

- 为群友们都能玩上数播系统，本群特别提供了500G的谷歌盘云音乐库（将近3W首各种音乐），[获取地址](https://drive.google.com/open?id=1zdlfcv582CFwrPBUGUaFPyGcAlif3XTr)

  ![https://github.com/pin1group/3000web/blob/master/player_images/config99_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config99_roon.JPG)

- 将打开的云音乐库添加到自己的GoogleDrive中(须事先申请并开通自己的谷歌账户，并登陆谷歌网盘）

- 通过Rclone等方式将已经添加的云音乐库内容转存到自己的GoogleDrive中，须申请无限空间的GoogleDrive（转存和无限谷盘的申请/使用，请搜索油管或谷歌的相关教程）

- 在安装了Roon/Roon Server的主机上，安装Raidrive或Rclone，将自己的谷歌网盘挂载到本地。

- 在Roon的"配置"-"存储"中，将已经挂载的谷歌网盘中的MUSIC目录导入Roon Core中。

```diff
由于云音乐库文件夹分布众多，为加快刮削速度，

建议以不同的子目录作为音频源分批次添加到Roon Core中。
```

- 经过Roon Core的扫描加载，你就可以愉快的点播云音乐库里的3W音乐文件了。


***