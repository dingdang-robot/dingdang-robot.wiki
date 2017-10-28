# ChangeLog

本镜像适用于树莓派系列的主板。其他主机请参考 [手动安装教程](https://github.com/wzpan/dingdang-robot/wiki/install#%E6%89%8B%E5%8A%A8%E5%AE%89%E8%A3%85)。

为了节省您的下载时间，镜像一律使用最高等级的压缩率压缩。解压需耗时约 5 分钟。请下载完后先验证 MD5 值是否正确，然后耐心等待压缩完成。

镜像安装方法请参见：[镜像安装](https://github.com/wzpan/dingdang-robot/wiki/install#%E9%95%9C%E5%83%8F%E5%AE%89%E8%A3%85)

树莓派 pi 账号的密码默认是 raspberry 。

镜像安装完成后，务必遵循 [安装后续](https://github.com/wzpan/dingdang-robot/wiki/install#%E5%AE%89%E8%A3%85%E5%90%8E%E7%BB%AD) ，完成配置，并升级一下叮当和插件才使用。

## dingdang-2017-10-29

coming-soon

本次发布版本为预览版。

|  镜像  |  对应版本  | md5 值 | 说明 |
| ------ | --------- | ---- |  ---- |
| [dingdang-2017-10-29.img.gz](#) | [0.2.0](https://github.com/wzpan/dingdang-robot/releases/tag/v0.2.0) | 737bfb20c742605b81d1d85f2017bbc9 | [备选百度云下载地址](#) （密码：） |

## dingdang-2017-8-13

- **注意啦**：默认唤醒词由“叮当”更换为“嘿叮当”，以降低误识别率；
- 若干 bug 改进；
- 增强了微信控制的能力；
- 提高snowboy识别准确率；
- 增加插件的enable开关，支持通过配置文件开关插件；
- 改用sox播放mp3，缩短语音播放响应时间；
- 更换阿里云镜像源为USTC镜像源，修改raspi源（[#11](https://github.com/wzpan/dingdang-robot/issues/11)）；
- ReSpeaker 2-Mics Pi HAT 版专项优化：
  - 集成 ReSpeaker 2-Mics Pi HAT 驱动；
  - 唤醒、思考和说话时会配合 LED 灯控制（暂不支持音乐模式）；
  - 按钮可开关麦克风，从而开/关语音交互；
  - 开机启动。
- 感谢 @广东-豳默尒潴╮  帮忙上传镜像到百度云。感谢 @SMILEORIGIN 帮忙上传到钉盘。

分为两个版本：

* dingdang-2017-8-13.img：叮当原生镜像；
* dingdang-2017-8-13-respeaker.img：ReSpeaker 2-Mics Pi HAT 版镜像，集成了 ReSpeaker 的驱动支持。

|  镜像  |  对应版本  | md5 值 | 说明 |
| ------ | --------- | ---- |  ---- |
| [dingdang-2017-8-13.img.gz](https://share.weiyun.com/ca5a6c9e8a31ed86dd1ff602e5a1d62b) | [0.1.11](https://github.com/wzpan/dingdang-robot/releases/tag/v0.1.11) | 371ea0f57670c04a39186be45120b02d | [备选百度云下载地址](http://pan.baidu.com/s/1slLQLyd) （密码：23w8） [备选钉盘下载地址](https://space.dingtalk.com/s/gwHN4rkCzhPON_0D2gAgNjMwNTQ2YThjN2U2NGUyZmI3Y2EwMTNlMWExNGM2ODQ) (密码：hhAN)|
| [dingdang-2017-8-13-respeaker.img.gz](https://share.weiyun.com/eebc7fba68875923a683613cdb08bb97) | [respeaker-v0.1.0](https://github.com/wzpan/dingdang-robot/releases/tag/respeaker-v0.1.0) | 8bbae750a18920d2b122da0b0ad2b1b0 | [备选百度云下载地址](http://pan.baidu.com/s/1boR2KDx) （密码：i07y） |

## <del>dingdang-2017-6-11.img（已过时）</del>

- 大幅提升响应速度；
- 新增 SendQR 和天气插件；
- 新增 snowboy 离线唤醒引擎；
- 新增带 `[control]` 标题的邮件识别，支持邮件远程控制叮当；
- 新增带 `[echo]` 标题的邮件识别，直接阅读标题；
- 合成语音播放问题修复；
- 邮件新增 `enable` 开关，允许关闭邮件功能。
- 感谢 @啄木鸟㊣ 帮忙上传镜像到百度云！

|  镜像  |  对应版本  | md5 值 | 说明 |
| ------ | --------- | ---- |  ---- |
| [dingdang-2017-6-11.img.gz](https://share.weiyun.com/3403a509fd64369dd6895679c626a3cb) | [0.1.4](https://github.com/wzpan/dingdang-robot/releases/tag/v0.1.4) | e5ed37d2fea0c591496476c01fd1e7b4 | [备选百度云下载地址](http://pan.baidu.com/s/1boUNvXX) （密码：dwvo） |

## <del>dingdang-2017-5-20.img（已过时）</del>

- First release
- 感谢 @PHP开发者 帮忙上传镜像！

|  镜像  |  对应版本  | md5 值 | 说明 |
| ------ | --------- | ---- |  ---- |
| [dingdang-2017-5-20.img.gz](http://pan.baidu.com/s/1nuTMfax) 密码 vuby| [0.1.0](https://github.com/wzpan/dingdang-robot/releases/tag/0.1.0) | 4844ddbd62f509b063f9ae79404afcb9 | 首次发布 |

