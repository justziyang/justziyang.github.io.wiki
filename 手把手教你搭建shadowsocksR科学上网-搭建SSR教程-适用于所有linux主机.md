Welcome to the justziyang.github.io wiki!
# 前言
本教程适用于所有基于linux系统的服务器，但是如果是新手用户，建议使用vultr。
最大原因：vultr是目前唯一一家可以随意换IP的商家。如果IP被封，直接删除服务器再开服务器就是新IP了。vultr按分钟计费，有IPv4的套餐最低3.5美元一个月，不过并不是这么贵，因为vultr充值就赠送50美元，后台分享推特再赠送3美元。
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
