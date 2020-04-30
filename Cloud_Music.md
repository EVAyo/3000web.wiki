# 派群云音乐库

## 目录
- [云音乐库地址](#云音乐库地址)
- [云音乐库转存](#云音乐库转存)
- [云音乐库挂载](#云音乐库挂载)
- [云音乐库点播](#云音乐库点播)

***
# 云音乐库地址
[返回目录](#目录)

-  为群友们都能玩上数播系统，且为了防止**恶意盗链**与无限盘可能**翻车**造成的无法访问风险，本群特别提供了的谷歌云音乐盘的**在线试听租用服务**，服务详情可登陆TG群咨询获取：[点击此处](https://t.me/PIN1Group)


  ![https://github.com/real-pin1group/3000web/blob/master/player_images/Music(PIN1Group)_20200501.JPG](https://github.com/real-pin1group/3000web/blob/master/player_images/Music(PIN1Group)_20200501.JPG)



# 云音乐库转存（不推荐）
[返回目录](#目录)

-  将打开的云音乐库添加到自己的GoogleDrive中(须事先申请并开通自己的谷歌账户，并登陆谷歌网盘）

-  通过Rclone等方式将已经添加的云音乐库内容转存到自己的GoogleDrive中（转存和无限谷盘的申请/使用，请搜索油管或谷歌的相关教程）

-  推荐**AirExplorer**和**RcloneBrowser**进行可视化的转存作业。



# 云音乐库挂载
[返回目录](#目录)

谷歌网盘在本地的挂载，具体操作可参考“小溪之歌”的相关帖子，[点击此处](https://streamelody.github.io/2018/09/rclone-gdrive-baidupcs/)

```diff
【派群云音乐盘挂载之七步曲】
1. SSH登陆设备后台
2. sudo apt-get install screen git && curl https://rclone.org/install.sh | sudo bash
3. rclone config --> 新建Music --> GoogleDrive --> 选择能够访问云音乐盘的谷歌账户 --> 选择为Team Drive --> 选择 Music (PIN1Group) --> 确认操作后退出q
4. mkdir -p -r /mnt/GoogleDrive
5. rclone mount Music:/ /mnt/GoogleDrive --copy-links --no-gzip-encoding --no-check-certificate --allow-other --allow-non-empty --umask 000
6. df -h 确认云音乐盘已经成功挂载到NAS
7. 之后只需将/mnt/GoogleDrive设置成Samba分享出来，再由数播软件/系统添加这个分享地址即可完成刮削/点播动作。

```

# 云音乐库点播
[返回目录](#目录)

**方案一（Roon）**：

-  在安装了Roon/Roon Server的主机上，安装Raidrive或Rclone，将自己的谷歌网盘挂载到本地。

-  在Roon的"配置"-"存储"中，将已经挂载的谷歌网盘中的云音乐盘的文件夹分别导入Roon Core中。

-  Roon的安装使用说明，请参考三千问中的相关教程：[数播-Roon](https://github.com/pin1group/3000web/wiki/Roon)


```diff
由于云音乐库文件夹分布众多，为加快刮削速度，

建议以不同的子目录作为音频源分批次添加到Roon Core中。
```

-  经过Roon Core的扫描加载，你就可以愉快的点播云音乐库里的音乐文件了。

-  **根据网络状况，Roon完整刮削一遍云音乐盘可能需要5-15天+，消耗800G+的流量**！

......


**方案二（MoOde）**：

-  在NAS主机上安装Rclone，将已关联自己谷歌网盘的云音乐盘挂载到本地。

-  在NAS中将挂载的云音乐盘通过Samba或NFS方式共享给局域网使用。

-  在MoOde的Library中挂载SMB/NFS方式的云音乐盘，并利用Moode进行刮削加载。

-  MoOde的安装使用说明，请参考三千问中的相关教程：[数播-MoOde](https://github.com/pin1group/3000web/wiki/MoOde)

-  **根据网络状况，MoOde完整刮削一遍云音乐盘可能需要3-10天+，消耗500G+的流量**！


......

**方案三（BubbleUPnP方案）**：

-  在安卓设备上可通过**BubbleUPnP**的**Google drive**模块加载云音乐库，点播并推送给局域网中支持UPnP/Airplay服务的音频设备。
-  推荐直接推送到**MoOde**的**UPnP服务器**上（无须耗时刮削音乐库）。
-  BubbleUPnP的安装使用说明，请参考三千问中的相关教程：[数播-BubbleUPnP](https://github.com/real-pin1group/3000web/wiki/BubbleUPnP)

......

**方案四（手机方案）**：

-  在安卓或iOS设备上通过[nPlayer](https://github.com/real-pin1group/3000web/wiki/nPlayer)挂载云音乐库，点播并推送给局域网中支持UPnP/Airplay服务的音频设备。

-  在安卓或iOS设备上通过**海贝音乐**挂载NAS上的云音乐库（_海贝音乐仅支持Guest账号的Samba挂载_），点播并推送给局域网中支持UPnP/Airplay服务的音频设备。

-  在iOS设备上可通过**Boom**的Google drive模块加载云音乐库，点播并推送给局域网中支持UPnP/Airplay服务的音频设备（对节点要求较高，且刮削时间/方式有很大出入，有待考验）

-  在电视盒上可通过**KODI**播放器的Gdrive插件挂载云音乐库并点播。


***