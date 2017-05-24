# ChangeLog

为了节省您的下载时间，镜像一律使用最高等级的压缩率压缩。解压需耗时约 5 分钟。请下载完后先验证 MD5 值是否正确，然后耐心等待压缩完成。

刷镜像的命令：

``` sh
dd if=dingdang-*.img of=/dev/sdX bs=2M # 注意 sdX 应该替换成你实际的SD卡盘符，
                                       # 可用 fdisk -l 查看
```

刷镜像的过程不会有任何进度提示，但不是卡死。如果想知道进度，可以另外开一个窗口执行：

``` sh
watch -n 5 pkill -USR1 ^dd$  # 可能会需要root权限
```

然后回去看 **原来** 的那个终端就会每5秒打印一次进度信息。


|  版本  |  对应镜像  | md5 值 | 说明 |
| ------ | --------- | ---- |  ---- |
| [0.1.0](https://github.com/wzpan/dingdang-robot/releases/tag/0.1.0) | [dingdang-2017-5-20.img.gz](https://share.weiyun.com/a1945f04f1a6cc0090835ac0847100a6) | 4844ddbd62f509b063f9ae79404afcb9 | 首次发布 |