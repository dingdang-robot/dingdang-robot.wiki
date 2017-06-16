# 配置

## Table of Contents

* [配置文件](#配置文件)
* [配置USB麦克风](#配置usb麦克风)
* [修改唤醒词](#修改唤醒词)
* [优化百度语音识别准确度](#优化百度语音识别准确度)
* [网易邮箱说明](#网易邮箱说明)
* [设置开机启动](#设置开机启动)

## 配置文件

配置文件位于 /home/pi/.dingdang/profile.yml 下。每次修改，需重启叮当生效。

``` yml
robot_name: 'DINGDANG'  # 必须使用大写
robot_name_cn: '叮当'
first_name: '伟洲'
last_name: '潘'
timezone: HKT

# 是否接入微信
wechat: true

# 当有邮件时，是否朗读邮件标题
read_email_title: true

# 当内容过长（> 200个字）时，是否继续朗读
# true：读
# false：改为发送内容
read_long_content: false

# 最长朗读内容（仅当 read_long_content 为 false 时有效）
max_length: 200

# 是否使用邮箱发送长内容而不是微信
prefers_email: false

# 勿扰模式，该时间段内不执行通知检查
do_not_bother:
    enable: true # 开启勿扰模式
    since: 23    # 开始时间
    till: 9      # 结束时间，如果比 since 小表示第二天

# TTS 服务配置
tts_engine: baidu-tts

# STT 服务配置
stt_engine: baidu-stt

# 百度语音服务
# http://yuyin.baidu.com/
baidu_yuyin:
    api_key: '填写你的百度应用的API Key'
    secret_key: '填写你的百度应用的Secret Key'
    per: 0  # 发音人选择 0：女生；1：男生；3：度逍遥；4：度丫丫

# 唤醒SST引擎
stt_passive_engine: sphinx
pocketsphinx:
    fst_model: '/home/pi/g014b2b/g014b2b.fst'                              
    hmm_dir: '/usr/share/pocketsphinx/model/hmm/en_US/hub4wsj_sc_8k' #optional

# snowboy 唤醒SST引擎（可选）
# https://snowboy.kitt.ai/dashboard
snowboy:
    model: '/home/pi/projects/dingdang/client/snowboy/dingdangdingdang.pmdl'  # 唤醒词模型
    sensitivity: "0.5"  # 敏感度

# 聊天机器人
# http://www.tuling123.com
robot: tuling
tuling:
    tuling_key: '填写你的图灵机器人API Key'

# 邮箱
email:
    enable: true
    address: '你的邮箱地址'
    password: '你的邮箱密码'  # 如果是网易邮箱，须填写应用授权密码而不是登录密码！
    smtp_server: 'smtp.163.com'
    smtp_port: '25'  # 这里填写非SSL协议端口号
    imap_server: 'imap.163.com'
    imap_port: '143'  # 这里填写非SSL协议端口号


# 拍照
# 需接入摄像头才能使用
camera:
    enable: false
    dest_path: "/home/pi/camera" # 保存目录
    quality: 5            # 成像质量（0~100）
    vertical_flip: true     # 竖直翻转
    horizontal_flip: false  # 水平翻转
    count_down: 3           # 倒计时（秒），仅当开启倒计时时有效
    sendToUser: true        # 拍完照是否发送到邮箱/微信    
    sound: true             # 是否有拍照音效


#######################
# 第三方插件的配置
#######################

# 在这里放第三方插件的配置
# https://github.com/wzpan/dingdang-contrib
```

## 配置USB麦克风

``` sh
sudo cp /usr/share/alsa/alsa.conf /usr/share/alsa/alsa-back.conf
sudo emacs /usr/share/alsa/alsa.conf
```

找到如下的内容：

```
defaults.ctl.card 0
defaults.pcm.card 0
```

改成：

```
defaults.ctl.card 1
defaults.pcm.card 1
```

之后重启 Raspberry Pi 。

完成后可以测试下命令行录音和播放，看看是否能正常工作。

录音：

``` sh
arecord -d 3 temp.wav
```

回放录音：

``` sh
aplay temp.wav
```

如果还有问题，可以参见 [Unable to set default input and output audio device on Raspberry jessie](https://raspberrypi.stackexchange.com/questions/39928/unable-to-set-default-input-and-output-audio-device-on-raspberry-jessie)

## 修改唤醒词

### 如果使用 PocketSphinx

* 在配置文件中修改 `robot_name` 和 `robot_name_cn` 配置项；
* 编写一个 keyword.txt 文件，包含至少两个名字的全拼：

```
DINGDANG
ROBOT
```

其中 `ROBOT` 替换为你需要的机器人名字的全拼。

* 到 [lmtool](http://www.speech.cs.cmu.edu/tools/lmtool-new.html) 里上传你刚刚创建的 keyword.txt 并编译成模型。
* 把得到的 `.dic` 文件和 `.lm` 文件分别重命名为 `dictionary` 和 `languagemodel`，替换 /home/pi/.dingdang/vocabularies/pocketsphinx-vocabulary/keyword 下的同名文件。
* 重新运行 dingdang ，看看新的唤醒词灵敏度如何。如果不理想，换成别的唤醒词。

### 如果使用 snowboy

* 到 https://snowboy.kitt.ai/ ，训练你自己的模型；
* 下载模型并上传到树莓派中；
* 修改 profile.yml 中 `snowboy` 的 `model` 的路径为你训练好的模型的路径。

## 优化百度语音识别准确度

可以将常用的指令写成一个 command.txt 文件，然后登录您的百度语音应用管理页面，在 【自定义设置】 的 【语音识别词库设置】 项目中，点击
 【进行设置】 按钮，上传该指令文件即可。文件内容示例：

```
音乐
下一首歌
下首歌
切歌
上一首歌
上首歌
停止
停止播放
暂停
暂停播放
重新播放
随机播放
单曲循环
大声
小声
大点声
小点声
大声点
小声点
歌单
榜单
几点
时间
邮件
邮箱
绕口令
笑话
搜索
```

## 网易邮箱说明

如果使用网易邮箱服务，需要访问如下页面，允许使用第三方客户端收发邮件：

http://config.mail.163.com/settings/imap/index.jsp?uid=你的邮箱地址

## 设置开机启动

如果希望开机启动叮当，可以这么做：

1. 创建 /home/pi/.dingdang 到 /root/.dingdang 的软链接：

``` sh
ln -s /home/pi/.dingdang /root/.dingdang
```

2. 如果你配置了 /home/pi/.asoundrc，也创建一个到 /root/.dingdang 的软链接：

``` sh
ln -s /home/pi/.asoundrc /root/.asoundrc
```

3. 将叮当的执行命令加到 /etc/rc.local 里的 `exit 0` 之前：

``` sh
#!/bin/sh -e
#
# rc.local
#
#
...
python /home/pi/dingdang/dingdang.py
exit 0
``` 

启动后如需登录微信，可以叫叮当“发送微信二维码”，将发送二维码图片到您邮箱用，再拿手机扫码即可。