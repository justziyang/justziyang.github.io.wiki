
# 前言
本教程适用于所有基于linux系统的服务器，但是如果是新手用户，建议使用vultr。

VPS（Virtual private server，虚拟专用服务器），个人用来搭建一些博客，跑跑脚本足够了。今天的教程就用VPS来搭建属于自己的shaodowsocks，一个人独占一条线路。

Vultr是美国的一个VPS服务商，全球有15个数据中心，可以一键部署服务器。采用分钟计费策略，可以在任何时间新建或者摧毁VPS。价格低廉，最便宜的只要2.5一个月，支持支付宝。最主要的是vultr是目前唯一一家可以随意换IP的商家。如果IP被封，直接删除服务器再开服务器就是新IP了。

vultr按分钟计费，有IPv4的套餐最低5美元一个月，不过并不是这么贵，因为vultr充值就赠送50美元，后台分享推特再赠送3美元。

vultr赠送50美元活动地址：https://www.vultr.com/?ref=7809315-4F 点开这个链接 注册 充25送50 美元

支持支付宝和微信支付，非常适合国人用户。注:注册后需1个月内充值25美元,否则无法参与充值25送50的活动.

建议先用微信支付一次获得赠送的50美元，下次重装系统或者换电脑，用不同的邮箱不同的支付方式再注册。 

### 收费

Vultr实际上是折算成小时来计费的，比如服务器是5美元1个月，那么每小时收费为5/30/24=0.0069美元 会自动从账号中扣费，只要保证账号有钱即可~而费用计算是从你开通时开始计算的，不管你有没有使用都会扣费，即使你处于关机状态，唯一停止计费的方法是Destroy掉这个服务器！
### vultr注册及开通VPS

首先点击https://www.vultr.com/?ref=7809315-4F 进入活动页面 

![](https://github.com/justziyang/justziyang.github.io/blob/master/vultr%E8%B4%A6%E5%8F%B7%E6%B3%A8%E5%86%8C.jpg)

然后输入邮箱和密码，邮箱使用国内邮箱也可以，密码不能小于十位，而且必须是大写字母+小写字母+数字的组合。输入好之后点击Create Account按钮。这时候注册的邮箱会收到一封验证邮件（有时候验证邮箱也会跑到邮件垃圾箱)，点击里面的验证按钮，就会跳转到vultr后台，然后再登录就可以了。

![](https://github.com/justziyang/justziyang.github.io/blob/master/vultr%E6%94%AF%E4%BB%98%E6%96%B9%E5%BC%8F%E5%92%8C%E9%87%91%E9%A2%9D.jpg)

然后在vultr后台左侧点击Billing，可以看到支付方式有支付宝和微信支付，国人用非常方便，这里选择支付宝或者微信，然后选择充值金额，点击下面的Pay with Alipay跳转到相应的支付工具进行支付就可以了。接下来点击后台右侧有一个漂浮的蓝色“+”号，开始创建服务器。

![](https://github.com/justziyang/justziyang.github.io/blob/master/vultr%E9%80%89%E6%8B%A9%E6%9C%BA%E6%88%BF.png)

目前2.5的还有迈尔密和纽约的没有售罄，对于ping值和速度要求不是特别高的可以选择这里的（毕竟美国东海岸城市，离国内有点远）~
推荐服务器使用洛杉矶的~

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%BB%B7%E6%A0%BC.jpg)

接下来选择操作系统，使用默认的cnetos7 64位的即可。下面是选择套餐，虽然有月付2.5美元的套餐，不过只有IPv6，我们就选择月付5美元的套餐就可以了。

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E6%9C%8D%E5%8A%A1%E5%99%A8%E9%85%8D%E7%BD%AE%E5%9B%BE.jpg)

之后在Additional Features中勾选Enable IPv6
其他都直接默认即可~ 最后点击右下角的Deploy Now开始新建~
注:服务器创建以后则开始计费.按分钟收费,直到服务器被从你的列表中destroy掉.

### 获取VPS登录信息

选择Deploy后，过个几分钟，就可以看到自己的服务器信息了，具体位置在Servers->Instances，点击选择你新建的实例：

点进去查看服务器信息，可以看到系统和IP之类的，点击小眼睛图标，就可以看到服务器密码了。

![](https://github.com/justziyang/justziyang.github.io/blob/master/vultr%E6%9C%BA%E5%9E%8B%E9%85%8D%E7%BD%AE.png)

其中，红框选中的部分从上到下依次是IP，用户名和密码~

### 使用xshell连接服务器

#### Windows连接VPS

1.下载Xsehll

直接在百度软件中心下载，下载后正常安装即可~ xshell大家可以在自己电脑用的安全软件比如360安全卫士的软件管家里自行下载，也可以直接百度xshell下载，下载正版的即可。下载之后安装的时候注意两点即可：安装类型选择“免费为家庭/学校”，语言选择Chinese simplified即简体中文即可。

![](https://github.com/justziyang/justziyang.github.io/blob/master/xshell%E8%BF%9E%E6%8E%A5%E6%9C%8D%E5%8A%A1%E5%99%A8.png)

接下来这里服务器名称这里随便写，只是个标记，重点是填写服务器IP。然后端口号用默认的22端口就可以（只有搬瓦工不是默认端口，搬瓦工的登录端口在搬瓦工发你的邮件里）。然后点击确定，用户名:root 密码:(就是刚才在网页服务器的管理后台点击小眼睛看到的的密码)就可以登录了。

如果显示如下图所示就表示连接成功了（如果是Vultr，那么连接成功标志应该是root@vultr）：

![](https://github.com/justziyang/justziyang.github.io/blob/master/xshell%E8%BF%9E%E6%8E%A5%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%88%90%E5%8A%9F.png)

#### Mac OS连接VPS

直接打开Terminal终端，输入：ssh root@43.45.43.21，(前边显示的IP 43.45.43.21 替换 为 你服务器的IP)之后输入你的密码就可以登录了（输入密码的时候屏幕上不会有显示）

![](https://github.com/justziyang/justziyang.github.io/blob/master/Mac%E8%BF%9E%E6%8E%A5vultr%E6%9C%8D%E5%8A%A1%E5%99%A8.png)

### 一键搭建shadowsocksR

登录VPS之后，复制以下代码，在xshell里右键选择粘贴，然后回车：

`wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/ssrmu.sh && chmod +x ssrmu.sh && bash ssrmu.sh`

接下来开始安装，首先选择1，然后回车

要显示的IP和域名，这里什么都不用输入，直接回车
用户名，这里随便起个名字，然后回车

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E5%BC%80%E5%A7%8B%E5%AE%89%E8%A3%85SSR.png)

接下来设置端口，不要用默认的，自己写个数字,我现在用的 8080 ，建议在3000-30000之间，输入数字之后回车

接下设置密码，设置好之后回车

然后设置加密方式，可以输入7或者10或者13，我现在用的10, 只输入一个即可，然后回车

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E8%AE%BE%E7%BD%AE%E5%8A%A0%E5%AF%86%E6%96%B9%E5%BC%8F.png)

然后设置用户协议插件之类的，这几个意义都不大，都直接回车即可(部分地区可能会因为网络供应商的原因导致服务器不可用,这个时候可以选择 origin,plain组合)

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E4%B8%80%E4%BA%9B%E6%8F%92%E4%BB%B6%E8%AE%BE%E7%BD%AE.png)

一直回车到这里，设置的用户可使用的总流量上限，这个比较有用，防止流量超标，直接输入数字即可，单位GB不用输入，这里根据实际需求设置,自己用的话可以不设置 直接回车

禁止的端口这里一般也不用设置，如果是用来玩游戏，不像让用户用来浏览网站，可以输入80，443 这里就什么都不输入直接回车

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E8%AE%BE%E7%BD%AE%E6%80%BB%E6%B5%81%E9%87%8F.png)

然后让确认是否开始安装，输入y 回车，就开始自动安装了

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E7%A1%AE%E8%AE%A4%E5%BC%80%E5%A7%8B%E5%AE%89%E8%A3%85.png)

一般5分钟左右，最多10分钟，出现如图页面，就安装成了。复制上面所有的信息，用txt或者word文档保存好。

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E5%AE%89%E8%A3%85%E6%88%90%E5%8A%9F.png)

### 连接SSR

接下来使用工具链接SSR就可以了。

[Shadowsocks官网地址(支持各平台)](https://shadowsocks.org/en/index.html)

[windows系统所用工具：点此下载](https://github.com/shadowsocks/shadowsocks-windows)

[安卓手机所用工具：点此下载](https://github.com/shadowsocks/shadowsocks-android)

[IOS系统工具：点此下载](https://ios.freeid.xyz) 也可复制 后边的网址(https://ios.freeid.xyz) 在ios系统的Safari浏览器打开 安装

## CentOS7 开启BBR加速

BBR 是 Google 提出的一种新型拥塞控制算法，可以使 Linux 服务器显著地提高吞吐量和减少 TCP 连接的延迟。

BBR解决了两个问题：

再有一定丢包率的网络链路上充分利用带宽。非常适合高延迟，高带宽的网络链路。

降低网络链路上的buffer占用率，从而降低延迟。非常适合慢速接入网络的用户。

项目地址:https://github.com/google/bbr

### 升级内核

开启 BBR 要求 4.10 以上版本 Linux 内核，可使用如下命令查看当前内核版本：

`uname -r`

可以得到类似如下的结果：

`3.10.0-514.10.2.el7.x86_64`

如果当前内核版本低于 4.10，可使用 ELRepo 源更新：

`sudo rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org`

`sudo rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm`

`sudo yum --enablerepo=elrepo-kernel install kernel-ml -y`

安装完成后，查看已安装的内核：

`rpm -qa | grep kernel`

得到结果如下：

`kernel-3.10.0-123.el7.x86_64`

`kernel-headers-3.10.0-514.16.1.el7.x86_64`

`kernel-ml-4.11.0-1.el7.elrepo.x86_64`

`kernel-tools-3.10.0-514.16.1.el7.x86_64`

`kernel-3.10.0-514.16.1.el7.x86_64`

`kernel-tools-libs-3.10.0-514.16.1.el7.x86_64`

在输出中看到 kernel-ml-4.11.0-1.el7.elrepo.x86_64 类似的内容，表示安装成功。

### 修改grub2引导

执行：

`sudo egrep ^menuentry /etc/grub2.cfg | cut -f 2 -d \'`

会得到如下结果：

`CentOS Linux 7 Rescue a0cbf86a6ef1416a8812657bb4f2b860 (4.11.0-1.el7.elrepo.x86_64)`

`CentOS Linux (4.11.0-1.el7.elrepo.x86_64) 7 (Core)`

`CentOS Linux (3.10.0-514.16.1.el7.x86_64) 7 (Core)`

`CentOS Linux (3.10.0-123.el7.x86_64) 7 (Core)`

`CentOS Linux (0-rescue-2d3f9371c20d3e90a544ccc814d485e3) 7 (Core)`

由于序号从0开始，设置默认启动项为1并重启系统：

`sudo grub2-set-default 1
reboot`

重启完成后，重新登录并重新运行uname命令来确认你是否使用了正确的内核：

`uname -r`

得到如下结果则升级成功：

`4.11.0-1.el7.elrepo.x86_64`

### 开启BBR

执行：

`echo 'net.core.default_qdisc=fq' | sudo tee -a /etc/sysctl.conf`

`echo 'net.ipv4.tcp_congestion_control=bbr' | sudo tee -a /etc/sysctl.conf`

`sudo sysctl -p`

完成后，分别执行如下命令来检查 BBR 是否开启成功：

`sudo sysctl net.ipv4.tcp_available_congestion_control`
输出应为 net.ipv4.tcp_available_congestion_control = bbr cubic reno

`sudo sysctl -n net.ipv4.tcp_congestion_control`
输出应为 bbr

`lsmod | grep bbr`
输出应类似 tcp_bbr  16384  28`

### 速度测试

需先在 firewalld 中开启 http 服务

`sudo dd if=/dev/zero of=500mb.zip bs=1024k count=500`

## Ubuntu开启BBR加速

BBR是Google开源的一套内核加速算法，可以让你搭建的shadowsocks/shadowsocksR速度上一个台阶，本一键搭建ss/ssr脚本支持一键升级最新版本的内核并开启BBR加速。

BBR支持4.9以上的，如果低于这个版本则会自动下载最新内容版本的内核后开启BBR加速并重启，如果高于4.9以上则自动开启BBR加速，执行如下脚本命令即可自动开启BBR加速：

`ss-fly/ss-fly.sh -bbr`

![](https://github.com/justziyang/justziyang.github.io/blob/master/ss-fly-bbr-success-new.png)

装完后需要重启系统，输入y即可立即重启，或者之后输入reboot命令重启。

判断BBR加速有没有开启成功。输入以下命令：

`sysctl net.ipv4.tcp_available_congestion_control`

如果返回值为：

`net.ipv4.tcp_available_congestion_control = bbr cubic reno`

后面有bbr，则说明已经开启成功了。




#
# 　　　┏┓　　　┏┓
# 　　┏┛┻━━━┛┻┓
# 　　┃　　　　　　　 ┃
# 　　┃　　　━　　　 ┃
# 　　┃　┳┛　┗┳　┃
# 　　┃　　　　　　　 ┃
# 　　┃　　　┻　　　 ┃
# 　　┃　　　　　　　 ┃
# 　　┗━┓　　　┏━┛Codes are far away from bugs with the animal protecting
# 　　　　┃　　　┃    神兽保佑,代码无bug
# 　　　　┃　　　┃
# 　　　　┃　　　┗━━━┓
# 　　　　┃　　　　　 ┣┓
# 　　　　┃　　　　 ┏┛
# 　　　　┗┓┓┏━┳┓┏┛
# 　　　　　┃┫┫　┃┫┫
# 　　　　　┗┻┛　┗┻┛
---------------------








