# 常见错误自助

* 启动后报如下错误：![](http://onmw7y6f4.bkt.clouddn.com/vocabularies.png)

  - 请确保 [vocabularies.zip 已下载并解压到正确位置](https://github.com/wzpan/dingdang-robot/wiki/install#%E5%AE%89%E8%A3%85-phonetisaurus-m2m-aligner-%E4%BB%A5%E5%8F%8A-mitlm)。

* 启动后报这个错误是什么原因？

```
Cannot connect to server socket err = No such file or directory
Cannot connect to server request channel
jack server is not running or cannot be started
```

  - PyAudio 的提醒信息。不影响工作，不用管。

* 启动后报这个错误是什么原因？

```
Traceback (most recent call last):
  File "dingdang.py", line 11, in <module>
    from client import tts
  File "/home/pi/dingdang/client/tts.py", line 25, in <module>
    import diagnose
  File "/home/pi/dingdang/client/diagnose.py", line 9, in <module>
    import pip.req
  File "/usr/lib/python2.7/dist-packages/pip/__init__.py", line 74, in <module>
    from pip.vcs import git, mercurial, subversion, bazaar  # noqa
  File "/usr/lib/python2.7/dist-packages/pip/vcs/mercurial.py", line 9, in <module>
    from pip.download import path_to_url
  File "/usr/lib/python2.7/dist-packages/pip/download.py", line 25, in <module>
    from requests.compat import IncompleteRead
ImportError: cannot import name IncompleteRead
```

  - pip 的问题。重装 pip 。例如可以使用 `easy_install` 安装：

``` sh
easy_install pip
```

* 启动后报下面这样的错误：![](http://onmw7y6f4.bkt.clouddn.com/6B78F63BD70AAE479C11EDCEADA45306.jpg)

  - /home/pi/.dingdang/profile.yml 格式错误。请检查你的内容是不是破坏了YAML格式要求。

* 微信登录成功了，但发出的指令没有任何响应。

  - 发给微信里自己的微信账号，而不是发给文件传输助手。比如，你的微信昵如果是“赵日天”，那么就找到“赵日天”这个微信号，进去发信息。

* 关了终端后叮当就不工作了，怎么办？

  - 应该使用 tmux 或 screen 或 nohup 等终端复用工具来挂机。

* OpenFST 编译好久啊。

  - 耐心等待。