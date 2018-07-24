# 前言
烧录的系统是最新的stretch

烧录系统时，需要在`/boot`新增一个空的名为`ssh`的文本文件；更多注意事项参考[此文](https://blog.csdn.net/weixin_41656968/article/details/79592624)

如果想要重新烧录系统，需要格式化优盘；使用`DISKPART`进入磁盘管理；使用`list disk`列出所有磁盘；找到优盘对应的磁盘编号`diskid`;

使用`select 优盘的diskid`选中磁盘，使用`clean`进行格式化，重新划分磁盘！更多内容可以参考[此文](https://blog.csdn.net/xiejx618/article/details/52382049)

# WIFI配置
直接在`raspi-config`的`NETWORK`选项卡设置。

`ssid : wifi名（暂时只支持2.4G网络，5G连接不了）`，可以使用`sudo iwlist wlan0 scan | grep -i wifi名`找一下是否有你的wifi信号

`psk : wifi密码`

配置完，可以利用`sudo ifdown wlan0`接着`sudo ifup wlan0`看看是否连接成功。

# 更换apt-get 软件源
由于GFW的原因，国内下载官方源会很慢，可以更换成国内源。

```bash
sudo nano /etc/apt/sources.list
# 注释原有的内容，在文件末尾添加如下两行内容（不加#）
# deb http://mirrors.aliyun.com/raspbian/raspbian/ stretch main non-free contrib
# deb-src http://mirrors.aliyun.com/raspbian/raspbian/ stretch main non-free contrib
# 保存，退出编辑
sudo apt-get update       #更新系统软件
sudo apt-get upgrade       #更新已安装的包
```

# 实验
## 安装wiringPi
可以参考[此文:WiringPi介绍及安装方法](https://blog.csdn.net/qintaiwu/article/details/73741722)
```bash
# 克隆源码并进入源码目录
git clone git://git.drogon.net/wiringPi
cd wiringPi
# 开始编译
./build
# 检查是否安装成功
gpio -v

# 安装python wrapper，最好先换源
pip install wiringpi
```

## 实验注意事项
使用c代码进行实验时，需要注意编译时根据头文件引用加上库依赖

**注意接线的引脚，最好先接地线，最后拔地线**

# 其它问题
## 解决命令别名不存在问题
`-bash: ll: command not found`
```shell
vi ~/.bashrc # 找到命令对应的alias，有则取消注释，没有则添加alias
```

## 扩展存储空间
可以参考[此文](https://www.jianshu.com/p/6588f935d41c)，解决`fatal: write error: No space left on device`问题
但是似乎只需要在`raspi-config`中`enable Expand FileSystem`即可。

## pip换源
可以参考[这篇文章](https://blog.csdn.net/heimu24/article/details/79284526)

## 使用总线读取io数据设置
在config.txt增加一行：`dtoverlay=w1-gpio`

## 使用nohup后台运行程序
`nohup python xxx.py 2>&1 1>log &`

更进一步的内容，可以参考[此文](https://www.jianshu.com/p/86adb6d5347b)