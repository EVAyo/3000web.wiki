# 派群云音乐库

## 目录
- [云音乐库地址](#云音乐库地址)
- [云音乐库转存](#云音乐库转存)
- [云音乐库挂载](#云音乐库挂载)
- [云音乐库点播](#云音乐库点播)

***
# 云音乐库地址
[返回目录](#目录)

-  为群友们都能玩上数播系统，本群特别提供了**硕大**的谷歌盘云音乐库（**更新替换内容中，将于11月11日发布**），登陆TG群频道获取地址：[点击此处](https://t.me/NewPiN1Channel)


  ![https://github.com/pin1group/3000web/blob/master/player_images/config99_roon.JPG](https://github.com/pin1group/3000web/blob/master/player_images/config99_roon.JPG)



# 云音乐库转存
[返回目录](#目录)

-  将打开的云音乐库添加到自己的GoogleDrive中(须事先申请并开通自己的谷歌账户，并登陆谷歌网盘）

-  通过Rclone等方式将已经添加的云音乐库内容转存到自己的GoogleDrive中（转存和无限谷盘的申请/使用，请搜索油管或谷歌的相关教程）

-  推荐**AirExplorer**和**RcloneBrowser**进行可视化的转存作业。


# 云音乐库挂载
[返回目录](#目录)

谷歌网盘在本地的挂载，具体操作可参考“小溪之歌”的相关帖子，[点击此处](https://streamelody.github.io/2018/09/rclone-gdrive-baidupcs/)


# 云音乐库点播
[返回目录](#目录)

**方案一（推荐）**：

-  在安装了Roon/Roon Server的主机上，安装Raidrive或Rclone，将自己的谷歌网盘挂载到本地。

-  在Roon的"配置"-"存储"中，将已经挂载的谷歌网盘中的MUSIC目录导入Roon Core中。

-  Roon的安装使用说明，请参考三千问中的相关教程：[数播-Roon](https://github.com/pin1group/3000web/wiki/Roon)


```diff
由于云音乐库文件夹分布众多，为加快刮削速度，

建议以不同的子目录作为音频源分批次添加到Roon Core中。
```

-  经过Roon Core的扫描加载，你就可以愉快的点播云音乐库里的音乐文件了。




**方案二**：

-  在安卓设备上通过BubbleUPnP挂载云音乐库（不支持谷歌共享盘的挂载），点播并推送给局域网中支持UPnP服务的音频设备。

-  在iOS设备上可通过nPlayer挂载云音乐库并点播。

-  在电视盒上可通过KODI播放器的Gdrive插件挂载云音乐库并点播。


***