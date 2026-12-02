# Billu b0x

将下载好的靶机导入vm，并设置nat模式

### 1-信息收集

首先扫描同网段有哪些在线设备

```
nmap -sP 192.168.20.0/24
```

![image-20251115152643374](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115152643374.png)

扫描得到192.168.20.142

扫描此端口开放了哪些服务

```
nmap -T4 -A -sV 192.168.20.142
```

![image-20251115152716458](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115152716458.png)

22和80端口开放

22 ssh  80 http

访问80端口：

![image-20251115152916353](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115152916353.png)

先用dirsearch工具对192.168.20.142进行目录扫描，发现：

```
dirsearch http://192.168.20.142
```

![image-20251204222456504](C:/Users/晴晴/AppData/Roaming/Typora/typora-user-images/image-20251204222456504.png)

或者是使用御剑：

![image-20251115153504210](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115153504210.png)

依次访问这些：

192.168.20.142/test.php

![image-20251115153617872](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115153617872.png)

192.168.20.142/add.php一个上传页面，可能是文件上传，但是上传后没有反应

![](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115153741293.png)



192.168.20.142/head.php

192.168.20.142/index.php都是主页登录页面

 192.168.20.142/show.php

192.168.20.142/c.php都是空白页面

![image-20251115154329133](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115154329133.png)

### 2-漏洞检测

渗透测试

1.sql注入

主页有SQLI的提示，试试sql注入：

![image-20251115154624252](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115154624252.png)

先试试是否存在sql注入：输入1’ or 1=1 or ‘1    1’ OR 1=1 OR '1均登录失败

![image-20251115155307399](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115155307399.png)



记得前面192.168.20.142/test.php  尝试输入?file=index.php![image-20251115155529055](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115155529055.png)

试试是否存在文件包含漏洞，回车并没有反应

改bp抓包试试，改为POST方法发包

加上Content-Type:application/x-www-form-urlencoded![image-20261027215245741](../../../AppData/Roaming/Typora/typora-user-images/image-20261027215245741.png)

读取到index.php的源码

```
为什么改POST请求之后要加Content-Type:application/x-www-form-urlencoded？
首先，get和post参数位置不同，一般get常见是：GET /test.php?file=index.php HTTP/1.1 参数在url query里面，服务器直接解析query string 不需要Content-TypePOST
然而，改为post，如果参数在url里面POST /test.php?file=index.php HTTP/1.1这其实不需application/x-www-form-urlencoded，因为 body 是空的，但当参数放在body里面时，需要声名body格式，就像上图所示，不加的话服务器可能不知道body解析，取不到参数，解释失败
```

分析源码 存在sql注入

![image-20251115160449169](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115160449169.png)



因`$pass` 和 `$uname` 直接拼进 SQL，这是典型注入点

此我们可以在输入pass时，再输入\符号 将uname逃逸出来

即：uname：or 1=1 --+（永真）

​        pass=123\   成功跳转

![image-20251115161019754](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115161019754.png)

2.文件上传

show user

![image-20251115161248853](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115161248853.png)

右键复制头像，能得到图片路径http://192.168.20.142/uploaded_images/jack.jpg

![image-20251115161528702](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115161528702.png)

访问：[192.168.20.142/uploaded_images](http://192.168.20.142/uploaded_images/)

![image-20251115161645370](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115161645370.png)

因此我们可以上传一个·webshell到这个目录拿下这个·靶机

选择ADD USER添加用户和头像

![image-20251115161921046](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115161921046.png)

尝试上传一句话木马.php文件，提示只能上传图片格式

### 3-漏洞利用

bp抓包试试，读取页面源码

![image-20251115162221114](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115162221114.png)



这里是白名单机制，不存在文件上传漏洞

![image-20251115162505931](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115162505931.png)

我们再试试目录下其他文件，读取代码

![+](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115162724135.png)



发现数据库账号和密码，登录看看

![image-20251115162948891](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115162948891.png)

查找一番之后并没有什么发现

继续目录探测：

```
dirsearch -u http://192.168.20.142/phpmy
```

![image-20261029124806148](../../../AppData/Roaming/Typora/typora-user-images/image-20261029124806148.png)

扫描出这些 我们依次进行文件包含查看源代码

![image-20261029124939428](../../../AppData/Roaming/Typora/typora-user-images/image-20261029124939428.png)

user:root

passwd:roottoor

回忆前面信息收集的时候开放的有一个22端口 可以尝试ssh连接

```
ssh 192.168.20.142@root
```

![image-20261029125153940](../../../AppData/Roaming/Typora/typora-user-images/image-20261029125153940.png)

用户名root就是root权限 拿下靶机



**方法二：文件包含**

再读取panel.php,发现文件包含漏洞

![image-20251115165044152](C:\Users\晴晴\AppData\Roaming\Typora\typora-user-images\image-20251115165044152.png)

点击Add Users 然后点击Continue 然后bp抓包查看 发现是load参数作用选项 将其改成add发包：

![image-20251118221038881](C:/Users/晴晴/AppData/Roaming/Typora/typora-user-images/image-20251118221038881.png)



点击`Add Users`，然后点击`Continue`，然后`BurpSuite`抓包看看

![image-20261028214618391](../../../AppData/Roaming/Typora/typora-user-images/image-20261028214618391.png)

通过尝试发现参数load调试系统页面

![image-20261028214757060](../../../AppData/Roaming/Typora/typora-user-images/image-20261028214757060.png)

![image-20261028214859877](../../../AppData/Roaming/Typora/typora-user-images/image-20261028214859877.png)

尝试目录遍历读取/etc/passwd

![image-20261028215142131](../../../AppData/Roaming/Typora/typora-user-images/image-20261028215142131.png)成功读取 存在文件包含漏洞

### 4-提权

反弹shell：

利用思路：可以上传一个反弹shell的脚本，然后通过文件包含这个漏洞访问触发反弹拿到低权限的shell

kail里面有自带的php-reverse-shell.php脚本

![image-20261028215802630](../../../AppData/Roaming/Typora/typora-user-images/image-20261028215802630.png)

因此可以利用这个脚本伪装成.jpg文件进行文件上传

![image-20261028220058282](../../../AppData/Roaming/Typora/typora-user-images/image-20261028220058282.png)

![image-20261028220221703](../../../AppData/Roaming/Typora/typora-user-images/image-20261028220221703.png)

直接放行 上传成功

![image-20261028220301531](../../../AppData/Roaming/Typora/typora-user-images/image-20261028220301531.png)

右键找一下图像上传的路径地址

![image-20261028220456572](../../../AppData/Roaming/Typora/typora-user-images/image-20261028220456572.png)

找到http://192.168.20.142/uploaded_images/1.jpg

先去kali里面开启监听

![image-20261028220613457](../../../AppData/Roaming/Typora/typora-user-images/image-20261028220613457.png)



然后再利用文件包含漏洞去访问这个图像

![image-20261028220806263](../../../AppData/Roaming/Typora/typora-user-images/image-20261028220806263.png)



![image-20261028221047094](../../../AppData/Roaming/Typora/typora-user-images/image-20261028221047094.png)

反弹成功  升级shell到交互模式

```
python -c "import pty; pty.spawn('/bin/bash')"
```

![image-20261028221301279](../../../AppData/Roaming/Typora/typora-user-images/image-20261028221301279.png)

提权

尝试sudo提权 没有sudo位 提权失败

![image-20261028221410858](../../../AppData/Roaming/Typora/typora-user-images/image-20261028221410858.png)

尝试suid提权

```
find / -perm -4000 -type f 2>/dev/null
```

![image-20261028221548769](../../../AppData/Roaming/Typora/typora-user-images/image-20261028221548769.png)

分析观察发现没有可以执行suid的临时文件

内核漏洞

![image-20261028221738609](../../../AppData/Roaming/Typora/typora-user-images/image-20261028221738609.png)

uname -a发现`3.13`的内核版本 我们通过searchsploit搜索这个内核看是否存在内核漏洞

![image-20261028221942535](../../../AppData/Roaming/Typora/typora-user-images/image-20261028221942535.png)

太棒了存在内核漏洞 Linux 内核 overlayfs 本地提权漏洞的利用代码。标题表示受影响范围大致是 Linux 内核 3.13.0 到 3.19 之间的某些 Ubuntu 版本

```
searchsploit linux/local/37292.c -m //移到当前目录下
```

查看一下利用规则

![image-20261028223054369](../../../AppData/Roaming/Typora/typora-user-images/image-20261028223054369.png)

首先在kali里面开启web服务37292.c 所在文件夹

![image-20261028223319701](../../../AppData/Roaming/Typora/typora-user-images/image-20261028223319701.png)

终端里面直接wget拉取

![image-20261028223519214](../../../AppData/Roaming/Typora/typora-user-images/image-20261028223519214.png)

按照利用规则

![image-20261028224225537](../../../AppData/Roaming/Typora/typora-user-images/image-20261028224225537.png)

提权到root拿下靶机
