
# 前言
本教程适用于所有基于linux系统的服务器，但是如果是新手用户，建议使用vultr。

如果觉得教程麻烦可以直接注册使用 翻墙功夫网 https://113.29.230.78:20518/#/register?code=3JaKKutQ 有10元90G流量包可选 且没有到期时间 约等于无限期使用。

下面进入正文

VPS（Virtual private server，虚拟专用服务器），个人用来搭建一些博客，跑跑脚本足够了。今天的教程就用VPS来搭建属于自己的shaodowsocks，一个人独占一条线路。

Vultr是美国的一个VPS服务商，全球有15个数据中心，可以一键部署服务器。采用分钟计费策略，可以在任何时间新建或者摧毁VPS。价格低廉，最便宜的只要2.5一个月，支持支付宝。最主要的是vultr是目前唯一一家可以随意换IP的商家。如果IP被封，直接删除服务器再开服务器就是新IP了。

vultr按分钟计费，有IPv4的套餐最低5美元一个月(NewYork的最低为3.5美元)，不过并不是这么贵，因为vultr充值就赠送100美元，后台分享推特再赠送3美元。

vultr赠送300美元活动地址：https://www.vultr.com/?ref=9886701-9J 点开这个链接 注册 充100送300 美元
vultr赠送10美元活动地址：https://www.vultr.com/?ref=7434606 点开这个链接 注册 充10送10 美元

支持支付宝和微信支付，非常适合国人用户。注:注册后需1个月内充值100美元,否则无法参与充值100送300的活动.

建议先用微信支付一次获得赠送的10美元，下次重装系统或者换电脑，用不同的邮箱不同的支付方式再注册。 

### 收费

Vultr实际上是折算成小时来计费的，比如服务器是5美元1个月，那么每小时收费为5/30/24=0.0069美元 会自动从账号中扣费，只要保证账号有钱即可~而费用计算是从你开通时开始计算的，不管你有没有使用都会扣费，即使你处于关机状态，唯一停止计费的方法是Destroy掉这个服务器！
### vultr注册及开通VPS

首先点击https://www.vultr.com/?ref=9886701-9J 进入活动页面 

![](https://github.com/justziyang/justziyang.github.io/blob/master/vultr%E8%B4%A6%E5%8F%B7%E6%B3%A8%E5%86%8C.jpg)

然后输入邮箱和密码，邮箱使用国内邮箱也可以，密码不能小于十位，而且必须是大写字母+小写字母+数字的组合。输入好之后点击Create Account按钮。这时候注册的邮箱会收到一封验证邮件（有时候验证邮箱也会跑到邮件垃圾箱)，点击里面的验证按钮，就会跳转到vultr后台，然后再登录就可以了。

![](https://github.com/justziyang/justziyang.github.io/blob/master/vultr%E6%94%AF%E4%BB%98%E6%96%B9%E5%BC%8F%E5%92%8C%E9%87%91%E9%A2%9D.jpg)

然后在vultr后台左侧点击Billing，可以看到支付方式有支付宝和微信支付，国人用非常方便，这里选择支付宝或者微信，然后选择充值金额，点击下面的Pay with Alipay跳转到相应的支付工具进行支付就可以了。接下来点击后台右侧有一个漂浮的蓝色“+”号，开始创建服务器。

![](https://github.com/justziyang/justziyang.github.io/blob/master/vultr%E9%80%89%E6%8B%A9%E6%9C%BA%E6%88%BF.png)

目前2.5的还有迈尔密和纽约的没有售罄，对于ping值和速度要求不是特别高的可以选择这里的（毕竟美国东海岸城市，离国内有点远）~
推荐服务器使用洛杉矶的~

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%BB%B7%E6%A0%BC.jpg)

接下来选择操作系统，使用默认的cnetos6 64位的即可。下面是选择套餐，虽然有月付2.5美元的套餐，不过只有IPv6，我们就选择月付5美元的套餐就可以了。

注:选择vps操作系统时，不要选centos7系统！点击图中的CentOS几个字，会弹出centos6，然后选中centos6！entos7默认的防火墙可能会干扰ssr的正常连接！

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E6%9C%8D%E5%8A%A1%E5%99%A8%E9%85%8D%E7%BD%AE%E5%9B%BE.jpg)

之后在Additional Features中勾选Enable IPv6 注:如果你的电脑系统可以用ipv6，那么可以勾选此项。大多数用户没有这个需求，但有一些用户可能会用到，所以补充了这部分内容。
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

直接打开Terminal终端，输入：`ssh root@43.45.43.21` ，(前边显示的IP 43.45.43.21 替换 为 你服务器的IP)之后输入你的密码就可以登录了（输入密码的时候屏幕上不会有显示）

![](https://github.com/justziyang/justziyang.github.io/blob/master/Mac%E8%BF%9E%E6%8E%A5vultr%E6%9C%8D%E5%8A%A1%E5%99%A8.png)

### 一键搭建shadowsocksR

登录VPS之后，复制以下代码，在xshell里右键选择粘贴，然后回车：
```objc
wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/ssr.sh && chmod +x ssr.sh && bash ssr.sh
````

接下来开始安装，首先选择1，然后回车

注:如果输入1后不能进入下一步，那么请退出xshell，重新连接vps服务器，然后输入快捷管理命令bash ssr.sh 再尝试。

要显示的IP和域名，这里什么都不用输入，直接回车
用户名，这里随便起个名字，然后回车

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E5%BC%80%E5%A7%8B%E5%AE%89%E8%A3%85SSR.png)

接下来设置端口，不要用默认的，自己写个数字,我现在用的 8080 ，建议在3000-30000之间，输入数字之后回车

注：关于端口的设置，总的网络总端口有6万多个，理论上可以任意设置。但是有的地区需要设置特殊的端口才有效，一些特殊的端口比如80、143、443、1433、3306、3389、8080。

接下设置密码，设置好之后回车

然后设置加密方式，可以输入7或者10或者13，我现在用的10, 只输入一个即可，然后回车

![](https://github.com/justziyang/justziyang.github.io/blob/master/%E8%AE%BE%E7%BD%AE%E5%8A%A0%E5%AF%86%E6%96%B9%E5%BC%8F.png)

然后设置用户协议插件之类的，这几个意义都不大，都直接回车即可(部分地区可能会因为网络供应商的原因导致服务器不可用,这个时候可以选择 origin,plain组合)

注意：如果协议是origin，那么混淆也必须是plain；如果协议不是origin，那么混淆可以是任意的。有的地区需要把混淆设置成plain才好用。因为混淆不总是有效果，要看各地区的策略，有时候不混淆（plain）让其看起来像随机数据更好。（特别注意：tls 1.2_ticket_auth容易受到干扰！请选择除tls开头以外的其它混淆！！！）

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

## CentOS6 开启BBR加速 一键加速VPS服务器

此加速教程为谷歌BBR加速,Vultr的服务器框架可以装BBR加速，加速后对速度的提升很明显，所以推荐部署加速脚本。该加速方法是开机自动启动，部署一次就可以了。

按照第二步的步骤，连接服务器ip，登录成功后，在命令栏里粘贴以下代码：

【谷歌BBR加速教程】

```objc
yum -y install wget
wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh
chmod +x bbr.sh
./bbr.sh
```

把上面整个代码复制后粘贴进去，不动的时候按回车，然后耐心等待，最后重启vps服务器即可。

演示开始，如图：
复制并粘贴代码后，按回车键确认

![](https://github.com/justziyang/justziyang.github.io/blob/master/bbr_1.png)

如下图提示，按任意键继续部署

![](https://github.com/justziyang/justziyang.github.io/blob/master/bbr_2.png)

![](https://github.com/justziyang/justziyang.github.io/blob/master/bbr_3.png)

部署到上图这个位置的时候，等待3～6分钟

![](https://github.com/justziyang/justziyang.github.io/blob/master/bbr_4.png)

最后输入y重启服务器，如果输入y提示command not found ，接着输入reboot来重启服务器，确保加速生效，bbr加速脚本是开机自动启动，装一次就可以了。

服务器重启成功并重新连接服务器后，输入命令lsmod | grep bbr 如果出现tcp_bbr字样表示bbr已安装并启动成功。如图：

![](https://github.com/justziyang/justziyang.github.io/blob/master/bbr_5.png)



## CentOS7 开启BBR加速

BBR 是 Google 提出的一种新型拥塞控制算法，可以使 Linux 服务器显著地提高吞吐量和减少 TCP 连接的延迟。

BBR解决了两个问题：

再有一定丢包率的网络链路上充分利用带宽。非常适合高延迟，高带宽的网络链路。

降低网络链路上的buffer占用率，从而降低延迟。非常适合慢速接入网络的用户。

项目地址:https://github.com/google/bbr

### 升级内核

开启 BBR 要求 4.10 以上版本 Linux 内核，可使用如下命令查看当前内核版本：

```objc
uname -r
```

可以得到类似如下的结果：

```objc
3.10.0-514.10.2.el7.x86_64
```

如果当前内核版本低于 4.10，可使用 ELRepo 源更新：

```objc
sudo rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
sudo rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-2.el7.elrepo.noarch.rpm
sudo yum --enablerepo=elrepo-kernel install kernel-ml -y
```

安装完成后，查看已安装的内核：

```objc
rpm -qa | grep kernel
```

得到结果如下：

```objc
kernel-3.10.0-123.el7.x86_64
kernel-headers-3.10.0-514.16.1.el7.x86_64
kernel-ml-4.11.0-1.el7.elrepo.x86_64
kernel-tools-3.10.0-514.16.1.el7.x86_64
kernel-3.10.0-514.16.1.el7.x86_64
kernel-tools-libs-3.10.0-514.16.1.el7.x86_64
```

在输出中看到 `kernel-ml-4.11.0-1.el7.elrepo.x86_64` 类似的内容，表示安装成功。

### 修改grub2引导

执行：

```objc
sudo egrep ^menuentry /etc/grub2.cfg | cut -f 2 -d \'
```

会得到如下结果：

```objc
CentOS Linux 7 Rescue a0cbf86a6ef1416a8812657bb4f2b860 (4.11.0-1.el7.elrepo.x86_64)
CentOS Linux (4.11.0-1.el7.elrepo.x86_64) 7 (Core)
CentOS Linux (3.10.0-514.16.1.el7.x86_64) 7 (Core)
CentOS Linux (3.10.0-123.el7.x86_64) 7 (Core)
CentOS Linux (0-rescue-2d3f9371c20d3e90a544ccc814d485e3) 7 (Core)
```

由于序号从0开始，设置默认启动项为1并重启系统：

```objc
sudo grub2-set-default 1
reboot
```

重启完成后，重新登录并重新运行uname命令来确认你是否使用了正确的内核：

```objc
uname -r
```

得到如下结果则升级成功：

```objc
4.11.0-1.el7.elrepo.x86_64
```

### 开启BBR

执行：

```objc
echo 'net.core.default_qdisc=fq' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_congestion_control=bbr' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

完成后，分别执行如下命令来检查 BBR 是否开启成功：

```objc
sudo sysctl net.ipv4.tcp_available_congestion_control
输出应为 
net.ipv4.tcp_available_congestion_control = bbr cubic reno

sudo sysctl -n net.ipv4.tcp_congestion_control
输出应为 bbr

lsmod | grep bbr
输出应类似 tcp_bbr  16384  28
```

### 速度测试

需先在 firewalld 中开启 http 服务

```objc
sudo dd if=/dev/zero of=500mb.zip bs=1024k count=500
```

## Ubuntu开启BBR加速

BBR是Google开源的一套内核加速算法，可以让你搭建的shadowsocks/shadowsocksR速度上一个台阶，本一键搭建ss/ssr脚本支持一键升级最新版本的内核并开启BBR加速。

BBR支持4.9以上的，如果低于这个版本则会自动下载最新内容版本的内核后开启BBR加速并重启，如果高于4.9以上则自动开启BBR加速，执行如下脚本命令即可自动开启BBR加速：

```objc
ss-fly/ss-fly.sh -bbr
```

![](https://github.com/justziyang/justziyang.github.io/blob/master/ss-fly-bbr-success-new.png)

装完后需要重启系统，输入y即可立即重启，或者之后输入reboot命令重启。

判断BBR加速有没有开启成功。输入以下命令：

```objc
sysctl net.ipv4.tcp_available_congestion_control
```

如果返回值为：

```objc
net.ipv4.tcp_available_congestion_control = bbr cubic reno
```

后面有bbr，则说明已经开启成功了。

#注意：其他系统请查阅以下网页查着对应安装方法
```objc
https://github.com/ToyoDAdoubi/doubi#ssr.sh
```

# Debian 9/10快速开启Google BBR的方法，实现高效单边加速

BBR 是谷歌公司的某个员工研发出来的服务器单边加速算法，Linux内核从4.9版开始集成BBR算法。相比锐速BBR的加速效果更为温和，并且占用内存小对服务器压力也很小，当时理想情况下是可以跑满整个服务器物理带宽，比锐速更加稳定，能够有效的降低服务器的网络丢包率，减少网络拥堵。
由于Debian 9默认的内核版本就是4.9.x，我们不需要像别的系统需要更换内核，直接就能开启BBR算法。

## 0、查看系统版本
```objc
root@vps:~# lsb_release -a

Distributor ID: Debian
Description: Debian GNU/Linux 9.4 (stretch)
Release: 9.4
Codename: stretch
```
## 1、修改系统变量
```objc
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
```
## 2、保存生效
```objc
sysctl -p
```
## 3、查看内核是否已开启BBR
```objc
sysctl net.ipv4.tcp_available_congestion_control
```
### 显示以下即已开启：
```objc
# sysctl net.ipv4.tcp_available_congestion_control
net.ipv4.tcp_available_congestion_control = bbr cubic reno
```
## 4、查看BBR是否启动
```objc
lsmod | grep bbr
```
### 显示以下即启动成功：
```objc
# lsmod | grep bbr
tcp_bbr                20480  14
```

# 常见问题参考解决方法：

## 1、用了一段时间发现ssr账号用不了了

首先ping一下自己的ip，看看能不能ping的通，ping不通那么就是ip被墙了，ip被墙时，xshell也会连接不上服务器，遇到这种情况重新部署一个新的服务器，新的服务器就是新的ip。关于怎么ping ip的方法，可以自行网上搜索，或者用xshell软件连接服务器来判断，连不上即是被墙了。vultr开通和删除服务器非常方便，新服务器即新ip，大多数vps服务商都没有这样的服务，一般的vps服务商可能会提供免费更换1次ip的服务。

## 2、刚搭建好的ssr账号，ip能ping通，但是还是用不了

首选排除杀毒软件的干扰，尤其是国产杀毒软件，比如360安全卫生、360杀毒软件、腾讯管家、金山卫生等。这些东西很容易干扰翻墙上网，如果你的电脑安装了这样的东西，建议至少翻墙时别用，最好卸载。其次，检查下SSR信息是否填写正确。浏览器的代理方式是否是ssr代理，即（HTTP）127.0.0.1 和1080。如果以上条件都排除，还是用不了，那么可以更换端口、加密方式、协议、混淆，或者更换服务器位置。另外，如果你的vps服务器配置的是SSR账号，即有协议和混淆且没有兼容原版(SS版），那么你必须使用SSSR客户端来使用账号，因为SS客户端没有填写协议和混淆的选项。

## 3、有的地区需要把混淆参数设置成plain才好用。

因为混淆不总是有效果，要看各地区的策略，有时候不混淆（plain）让其看起来像随机数据更好。

## 4、电脑能用但手机用不了

如果你的手机用的是SS客户端，SS客户端没有填协议和混淆的地方，如果你部署的协议和混淆的时候没有选择兼容原版（SS版），因此手机是用不了的。这个时候你把协议弄成兼容原版、混淆也设置成兼容原版即可。或者直接将协议设置成origin且混淆设置成plain。

## 5、vps的服务器操作系统不要用的太高，太高可能会因为系统的防火墙问题导致搭建的SSR账号连不上，如果你用的centos系统，建议用centos6，不要用centos7。如果你前面不小心装了centos7系统，那么只能重装系统或者重新部署新的vps服务器。

## 6、vultr服务商提供的vps服务器是单向流量计算，有的vps服务商是双向流量计算，单向流量计算对于用户来说更实惠。因为我们是在vps服务器上部署SSR服务端后，再用SSR客户端翻墙，所以SSR服务端就相当于中转，比如我们看一个视频，必然会产生流量，假如消耗流量80M，那么VPS服务器会产生上传80M和下载80M流量，vultr服务商只计算单向的80M流量。如果是双向计算流量，那么会计算为160M流量。

## 7、如果你想把搭建的账号给多人使用，不用额外设置端口，因为一个账号就可以多人使用。一般5美元的服务器可以同时支持40人在线使用。

如果想实现支持每个用户(端口)不同的加密方式/协议/混淆等，并且管理流量使用，可以参考多用户配置脚本：wget -N --no-check-certificate https://softs.fun/Bash/ssrmu.sh && chmod +x ssrmu.sh && bash ssrmu.sh 备用脚本：wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/ssrmu.sh && chmod +x ssrmu.sh && bash ssrmu.sh 安装后管理命令为：bash ssrmu.sh

注意：这个多用户配置脚本和教程内容的脚本无法共存！要想用这个脚本，把之前的脚本卸载，输入管理命令bash ssr.sh ，选择3，卸载ShadowsocksR即可卸载原脚本。

## 8、vultr服务器每月有流量限制，超过限制后服务器不会被停止运行，但是超出的流量会被额外收费。北美和西欧地区的服务器超出流量后，多出的部分收费为0.01美元/G。新加坡和日本东京（日本）为0.025美元/G，悉尼（澳大利亚）为0.05美元/G。把vultr服务器删掉，开通新的服务器，流量会从0开始重新计算。

## 9、vultr怎样才能申请退款呢？

vultr和其他的国外商家一样，都是使用工单的形式与客服联系，如果需要退款，直接在后台点击support，选择open ticket新开一个工单，选择billing question财务问题，简单的在文本框输入你的退款理由。比如：Please refund all the balance in my account。工单提交以后一般很快就可以给你确认退款，若干个工作日后就会退回你的支付方式。（全额退款结束后，账号可能会被删除）
如果英语水平不好，但是想和客服进行交流，可以用百度在线翻译，自动中文转英文和英文转中文。

## 10、路由器也可以配置ss/ssr账号，详见openwrt-ssr项目地址：https://github.com/ywb94/openwrt-ssr

## 11、如果电脑想用搭建的ss/ssr账号玩游戏，即实现类似VPN全局代理，可以用SSTAP，教程：https://www.jianshu.com/p/519e68b74646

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








