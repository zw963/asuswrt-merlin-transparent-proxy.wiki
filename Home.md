# 使用华硕 merlin 架设透明代理

__Last updated on 2019/09/14__

## 目的
使用 `白名单` 方式，通过维护一份国内 IP/Domain 列表router ，实现自动翻墙的透明代理，为合理的科学上网提供便利。
这个教程的唯一目的是为个人学习、及满足工作查资料的需要， __请不要在国内的公共社区或公共场合传播__，由此
引发的不可预知的责任，本资源一概不承担，请见谅。

本文基于网络上大量资料整理，此不一一列举，没有大量网友的无私分享，就不会有这个文章。

本部署脚本最早基于华硕(ASUS) RT-AC66U，但在基于 ARM 架构的 RT-AC87U、RT-5300 上也可以运行。 
经过简单的 hack, 应该适用于任何支持 Entware 包管理的路由器, 因为思路是一样的。

## 需求

- 你的路由器支持 opkg 路由器包管理系统, [Entware-ng](https://github.com/Entware-ng/Entware-ng)
- 在宿主机使用 ssh 登陆路由器。见 [初始化 jffs](#初始化-jffs) 如何开启 ssh 登陆。
- 一定的 CLI 操作能力。
- 可以访问自由网络的 VPS, 并且已经部署 Shadowsocks server.（如果不知道如何部署，见 [自建 Shadowsocks server](#deploy-shadowsocks-server-to-my-vps)
- [可选] [自建 DNScrypt server](#deploy-dnscrypt-server-to-my-vps) 以提供更佳的 DNS 解析速度

## 初始化 Entware-ng

### 寻找一个 U 盘，容量不限，格式化这个 U 盘到 ext3 分区。

以 Linux 下为例： 你的 U 盘驱动器在路由器的设备号为 /dev/sdd1

__注意!! 以下操作需谨慎，确保指定正确的设备，因为这是格式化操作，因不了解危险性，造成的任何数据丢失，本教程不承担责任！__

```sh
# mkfs.ext3 /dev/sdd1
```

### 初始化 jffs

将 U 盘插入到路由器 U 口上，然后登陆路由器，按照以下提示操作：

1. 系统管理 => 系统设置
2. ``Format JFFS partition at next boot`` 选择 `是`。
3. ``Enable JFFS custom scripts and configs`` 选择 `是`。
4. ``Enable SSH`` 选择 `LAN+WAN`, 或者 `LAN` 如果你只想通过网线联网时, 才登录 ssh.
5. 如果希望无密码登陆，``SSH Authentication key``, 将你的 ``ssh公钥`` 粘帖到这里, 不懂啥是公钥, 请自行百度.
6. 最后, 点击 ``应用本页面设置``，等待提示完成后, __务必重新启动路由器__, 确保再次进来时, ``Format JFFS partition at next boot`` 选项已经恢复成 `否`.
7. 测试 ssh 登录是否成功, 假设 192.168.50.1 是你的路由器 IP:
```sh
$ ssh admin@192.168.50.1
```
8. 如果出现了如下提示符, 进入下一步.

ASUSWRT-Merlin RT-AC87U 380.65-0 Fri Feb  3 05:19:42 UTC 2017
admin@RT-AC87U-4A68:/tmp/home/root# 

8. 键入命令 `entware-setup.sh`, 来初始化包管理系统 opkg.
```sh
admin@RT-AC66U-20F0:/tmp/home/root# entware-setup.sh
```

如果你的 U 盘分区格式没问题，这个脚本会出现类似如下提示让你选择:

```sh
admin@RT-AC66U-20F0:/tmp/mnt/sda/asusware/etc# entware-setup.sh
Info:  This script will guide you through the Entware installation.
Info:  Script modifies "entware" folder only on the chosen drive,
Info:  no other data will be changed. Existing installation will be
Info:  replaced with this one. Also some start scripts will be installed,
Info:  the old ones will be saved on Entware partition with name
Info:  like /tmp/mnt/sda1/jffs_scripts_backup.tgz

Info:  Looking for available partitions...
[1] --> /tmp/mnt/sda
=>  Please enter partition number or 0 to exit
[0-1]: 
```

此时选择 1 即可, 等待安装完成.

如果运行 `opkg --version`, 返回对应的版本信息, 表示安装成功, `exit` 退出路由器.

对于较新的路由器，梅林提供了 `amtm` 命令来初始化 entware、swap 文件等，请查看 [相关文档](https://github.com/RMerl/asuswrt-merlin.ng/wiki/Entware)。


## 开始一键部署.

### 下载本项目到你的工作电脑上

下载 [链接](https://github.com/zw963/asuswrt-merlin-transparent-proxy/archive/master.zip).
如果你使用 mac 或 linux, 使用下面的 curl 命令就足够了.

```sh
$: curl -L https://github.com/zw963/asuswrt-merlin-transparent-proxy/archive/master.zip > transparent-proxy.zip
$: unzip transparent-proxy.zip
```

### 新增你的 shadowsocks.json 配置脚本

首先进入项目目录

```sh
$ cd ~/asuswrt-merlin-transparent-proxy-master
```

创建 shadowsocks 配置文件 router/opt/etc/shadowsocks.json 脚本.

```sh
$ touch router/opt/etc/shadowsocks.json
```

使用编辑器打开 shadowsocks.json, 内容示例如下.

```json
// 这只是一个例子, 如果你要复制作为模板, 先手动删除所有 // 开头的注释!
{
"server":"123.123.123.123",     // 这是你国外服务器地址(服务器上应该运行一个 shadowsocks server)
"server_port": 12345,           // ss-server 监听的端口
"local_address":"192.168.50.1",  // 确保这个地址设为你的路由器 ip 地址
"local_port": 1080,             // 无需更改
"password": "yours_password",   // ss-server 上设定的密码.
"timeout": 30,                  // 不用改
"method":"aes-256-cfb"          // ss-server 上设定的加密方式
}
```

### 运行一键部署脚本自动部署

此时有以下几个选择：

- [ss+dnsmasq+dnscrypt](https://github.com/zw963/asuswrt-merlin-transparent-proxy/blob/v0.5.4/ss%2Bdnsmasq%2Bdnscrypt) DNS 加密传输，可有效防止 DNS 投毒，老的 MIPS 架构路由器（AC66U 或更早）唯一工作方案.
  要求 VPS 上架设 DNScrypt server, 详见 [自建 DNScrypt server](#deploy-dnscrypt-server-to-my-vps)

- [ss+dnsmasq+dnscrypt2](https://github.com/zw963/asuswrt-merlin-transparent-proxy/blob/v0.5.4/ss%2Bdnsmasq%2Bdnscrypt2) 同上， 但是使用 dnscrypt-proxy2, 需要 ARM 架构的机器支持（AC68U 或更新），脚本内置 [红鱼DNS](https://www.rubyfish.cn/config-dnscrypt-proxy) 方案， 但为了较好的速度，这个也建议自建 DNScrypt server, 详见 [自建 dnscrypt server](#deploy-dnscrypt-server-to-my-vps)

- [v2ray+dnsmasq+dnscrypt2](https://github.com/zw963/asuswrt-merlin-transparent-proxy/blob/master/v2ray%2Bdnsmasq%2Bdnscrypt2), 使用 v2ray 取代了 shadowsocks, DNS 设置同上。

dnscrypt-proxy package 自带很多免费的 DNScrypt server, 详情, 查看 dnscrypt-proxy 的介绍.

__请注意: 下面的步骤是在你的宿主机(工作电脑上)的命令行下操作, 执行之前确保使用 ssh 可以正确登录路由器.__ 

```sh
$ ./ss+dnsmasq+dnscrypt admin@router.asus.com
```
或

```sh
$ ./ss+dnsmasq+dnscrypt2 admin@router.asus.com
```

下面是 ss+dnsmasq+dnscrypt 安装成功输出示例, 供部署参考.

```
╰─ $ ./ss+dnsmasq+dnscrypt admin@192.168.50.1
rsync is not installed in remote host, fallback to use scp command.
dnscrypt-proxy.sh                                                                                                                                           100%  186    73.8KB/s   00:00    
foreign_domains.conf                                                                                                                                        100%   34    12.1KB/s   00:00    
iptables.sh                                                                                                                                                 100% 4793     1.5MB/s   00:00    
iptables_disable.sh                                                                                                                                         100%  466   204.2KB/s   00:00    
patch_router                                                                                                                                               100% 1504   477.6KB/s   00:00    
restart_dnsmasq                                                                                                                                             100%   84    35.3KB/s   00:00    
shadowsocks.json                                                                                                                                            100%  194    85.8KB/s   00:00    
localips                                                                                                                                                    100%  265   109.0KB/s   00:00    
update_ip_whitelist                                                                                                                                         100%  488   199.2KB/s   00:00    
update_dns_whitelist                                                                                                                                        100%  463   191.2KB/s   00:00    
chinadns_chnroute.txt                                                                                                                                       100%  121KB   3.6MB/s   00:00    
user_ip_whitelist.txt                                                                                                                                       100%   35    14.3KB/s   00:00    
user_domain_name_whitelist.txt                                                                                                                              100%   42    18.3KB/s   00:00    
remote host missing bash, try to install it...
Installing bash (4.3.42-1a) to root...
Downloading http://pkg.entware.net/binaries/armv7/bash_4.3.42-1a_armv7soft.ipk
Installing libncurses (6.0-1c) to root...
Downloading http://pkg.entware.net/binaries/armv7/libncurses_6.0-1c_armv7soft.ipk
Installing libncursesw (6.0-1c) to root...
Downloading http://pkg.entware.net/binaries/armv7/libncursesw_6.0-1c_armv7soft.ipk
Configuring libncursesw.
Configuring libncurses.
Configuring bash.
***********************************************************
Remote deploy scripts is started !!
***********************************************************
opkg version 0.1.8
Package libc (2.23-6) installed in root is up to date.
Package libssp (6.3.0-6) installed in root is up to date.
Installing libev (4.22-1) to root...
Downloading http://pkg.entware.net/binaries/armv7/libev_4.22-1_armv7soft.ipk
Installing libmbedtls (2.4.2-1) to root...
Downloading http://pkg.entware.net/binaries/armv7/libmbedtls_2.4.2-1_armv7soft.ipk
Installing libpcre (8.40-2) to root...
Downloading http://pkg.entware.net/binaries/armv7/libpcre_8.40-2_armv7soft.ipk
Package libpthread (2.23-6) installed in root is up to date.
Installing libsodium (1.0.12-1) to root...
Downloading http://pkg.entware.net/binaries/armv7/libsodium_1.0.12-1_armv7soft.ipk
Installing haveged (1.9.1-5) to root...
Downloading http://pkg.entware.net/binaries/armv7/haveged_1.9.1-5_armv7soft.ipk
Installing libhavege (1.9.1-5) to root...
Downloading http://pkg.entware.net/binaries/armv7/libhavege_1.9.1-5_armv7soft.ipk
Installing zlib (1.2.11-1) to root...
Downloading http://pkg.entware.net/binaries/armv7/zlib_1.2.11-1_armv7soft.ipk
Installing libopenssl (1.0.2k-1) to root...
Downloading http://pkg.entware.net/binaries/armv7/libopenssl_1.0.2k-1_armv7soft.ipk
Configuring libev.
Configuring libpcre.
Configuring libmbedtls.
Configuring libsodium.
Configuring libhavege.
Configuring haveged.
Configuring zlib.
Configuring libopenssl.
Installing shadowsocks-libev (3.0.6-1) to root...
Downloading http://pkg.entware.net/binaries/armv7/shadowsocks-libev_3.0.6-1_armv7soft.ipk
Installing libudns (0.4-1) to root...
Downloading http://pkg.entware.net/binaries/armv7/libudns_0.4-1_armv7soft.ipk
Collected errors:
* resolve_conffiles: Existing conffile /opt/etc/shadowsocks.json is different from the conffile in the new package. The new conffile will be placed at /opt/etc/shadowsocks.json-opkg.
Configuring libudns.
Configuring shadowsocks-libev.
Installing dnscrypt-proxy (1.9.5-2) to root...
Downloading http://pkg.entware.net/binaries/armv7/dnscrypt-proxy_1.9.5-2_armv7soft.ipk
By default, dnscrypt-proxy will use the OpenDNS dnscrypt server.
You may choose another one if you wish:
Configuring dnscrypt-proxy.
skip install iptables
`"local_address":"192.168.50.1",' is replaced with `"local_address":"192.168.50.1",' for /opt/etc/shadowsocks.json
`UPSTREAM_PORT' is replaced with `65053' for /opt/etc/dnsmasq.d/foreign_domains.conf
`ss-local' is replaced with `ss-redir' for /opt/etc/init.d/S22shadowsocks
cat: can't open '/opt/share/dnscrypt-proxy/dnscrypt-resolvers.csv': No such file or directory
cat: can't open '/opt/share/dnscrypt-proxy/dnscrypt-resolvers.csv': No such file or directory
--2017-09-11 14:36:12--  https://raw.githubusercontent.com/felixonmars/dnsmasq-china-list/master/accelerated-domains.china.conf
Resolving raw.githubusercontent.com... 151.101.72.133
Connecting to raw.githubusercontent.com|151.101.72.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1392384 (1.3M) [text/plain]
Saving to: '/opt/etc/dnsmasq.d/accelerated-domains.china.conf.bak'

0K .......... .......... .......... .......... ..........  3%  152K 9s
50K .......... .......... .......... .......... ..........  7%  145K 8s
100K .......... .......... .......... .......... .......... 11%  107K 9s
150K .......... .......... .......... .......... .......... 14% 66.9K 11s
200K .......... .......... .......... .......... .......... 18% 83.9K 11s
250K .......... .......... .......... .......... .......... 22% 62.4K 12s
300K .......... .......... .......... .......... .......... 25% 74.7K 11s
350K .......... .......... .......... .......... .......... 29% 46.4K 12s
400K .......... .......... .......... .......... .......... 33% 34.8K 13s
450K .......... .......... .......... .......... .......... 36% 50.1K 13s
500K .......... .......... .......... .......... .......... 40% 83.3K 12s
550K .......... .......... .......... .......... .......... 44% 45.4K 12s
600K .......... .......... .......... .......... .......... 47% 39.2K 11s
650K .......... .......... .......... .......... .......... 51% 51.8K 11s
700K .......... .......... .......... .......... .......... 55% 27.6K 11s
750K .......... .......... .......... .......... .......... 58% 23.0K 11s
800K .......... .......... .......... .......... .......... 62% 26.7K 10s
850K .......... .......... .......... .......... .......... 66% 34.2K 10s
900K .......... .......... .......... .......... .......... 69% 74.2K 8s
950K .......... .......... .......... .......... .......... 73% 68.8K 7s
1000K .......... .......... .......... .......... .......... 77% 76.5K 6s
1050K .......... .......... .......... .......... .......... 80% 67.5K 5s
1100K .......... .......... .......... .......... .......... 84% 61.5K 4s
1150K .......... .......... .......... .......... .......... 88% 33.1K 3s
1200K .......... .......... .......... .......... .......... 91% 30.5K 2s
1250K .......... .......... .......... .......... .......... 95% 58.9K 1s
1300K .......... .......... .......... .......... .......... 99% 47.3K 0s
1350K .........                                             100%  287K=27s

2017-09-11 14:36:40 (49.6 KB/s) - '/opt/etc/dnsmasq.d/accelerated-domains.china.conf.bak' saved [1392384/1392384]

dnsmasq: syntax check OK.
server=/#/127.0.0.1#65053
Shutting down dnscrypt-proxy...              done. 
Starting dnscrypt-proxy...              done. 
dnsmasq: syntax check OK.
Checking ss-redir...              alive. 
Shutting down ss-redir...              done. 
Checking dnscrypt-proxy...              alive. 
Shutting down dnscrypt-proxy...              done. 
Checking haveged...              alive. 
Shutting down haveged...              done. 
Starting haveged...              done. 
Starting dnscrypt-proxy...              done. 
Starting ss-redir...              done. 
dnsmasq: syntax check OK.
server=/#/127.0.0.1#65053
Shutting down dnscrypt-proxy...              done. 
Starting dnscrypt-proxy...              done. 
Applying iptables rule, it may take several minute to finish ...
ss-redir not enable udp redir, skip UDP rule.
```

### 升级

github 下载最新代码, 以上方式再次运行以上命令即可.

### 临时关闭代理

```sh
$: ssh admin@router.asus.com /opt/etc/toggle_proxy.sh disable
```

## 手动部署

如果你不想配置 SSH 自动登录, 又对这个脚本做了什么不太放心, 你可以选择手动部署.

1. 打开 [脚本](https://github.com/zw963/asuswrt-merlin-transparent-proxy/blob/master/ss%2Bdnsmasq%2Bdnscrypt)，尝试搞明白那些命令在干什么。
2. ssh 登录路由器。
2. 手动一行一行的粘帖(或手敲)命令执行.

## 如何知道我部署成功了?

访问 http://www.ip111.cn

## 重置路由器
__如果部署出现问题，可以选择以下步骤进行恢复:__

1. 请拔掉 U 盘后, 重启路由器, 如果可以进入管理界面, 格式化 jffs 分区重来.
2. 点按路由器的重置按钮(按住不放几秒钟), 重置整个路由器.

## 用户自定义功能

### 添加 IP 白名单: (希望绕过代理，直连的 IP)

```
╰─ $ cat router/opt/etc/user_ip_whitelist.txt 
81.4.123.217 # 这个 ip 我希望直连
```

### 添加 Domain name 白名单 (希望绕过代理，直连的域名)
```
╰─ $ cat router/opt/etc/user_domain_name_whitelist.txt 
pkg.entware.net
```

注意： 如果你希望通过直连来提高访问某个国外网站的速度，你应该同时
IP 和 Domain name 白名单。

### 网址过滤功能: (应该被 blocked 的域名, 访问被拒绝)
```
╰─ $ cat router/opt/etc/user_domain_name_blocklist.txt 
www.baidu.com # 我不想访问百度
```

### 用户 GFW名单: (仅限于国外 IP 的域名, 国内 IP 无效, 强制该域名走代理)
```
╰─ $ cat router/opt/etc/user_domain_name_gfwlist.txt 
slackware.com
```

### 连接到远程 DNScrypt server 服务器.

#### 1. dnscrypt-proxy2

可以直接使用.

#### 2. dnscrypt-proxy

```
╰─ $ cat router/opt/etc/dnscrypt-proxy.sh 
resolver_address_with_port='服务器地址:端口'
provider_name='2.dnscrypt-cert.domain.com'  # domain.com 可以随便改，2.dnscrypt-cert 部分不要改
provider_key='3750:AED7:CEAB:DA91:137A:AFCD:3330:AEAA:2FEB:22AB:07FB:KVCE:3E72:31A3:5F1E:FE78' # 替换为你自己的.
# tcp_only=true # DNS 使用 TCP 代替 UDP, 开启这个后，dnsmasq 的域名缓存将失效, 但是可以有效的防止 DNS 投毒, 建议开启。(移除开始的那个 #)
```

### 更换 shadowsocks 服务

直接编辑路由器 /opt/etc/shadowsocks.json

最后路由器中运行 /opt/etc/patch_router 让更改生效.

或者使用提供的切换脚本方便在多个账号之间切换.

放入多个配置文件到 /opt/etc/, 文件名必须是 shadowsocks, 扩展名随意.

例如:

```sh
admin@RT-AC5300-5E70:/tmp/mnt/sda1/entware/etc# ls -l shadowsocks*
lrwxrwxrwx    1 admin    root            17 Nov  1 14:57 shadowsocks.json -> shadowsocks.config2
-rw-r--r--    1 admin    root           191 Oct 30 18:08 shadowsocks.config1
-rw-r--r--    1 admin    root           192 Oct 30 18:10 shadowsocks.config2
-rw-r--r--    1 admin    root           194 Oct 30 17:55 shadowsocks.config3
admin@RT-AC5300-5E70:/tmp/mnt/sda1/entware/etc# ./switch_proxy.sh
select one number:
1:shadowsocks.config1
2:shadowsocks.config2
3:shadowsocks.config3
1
Using config shadowsocks.config1
 Shutting down ss-redir...              done.
 Starting ss-redir...              done.
dnsmasq: syntax check OK.
 Shutting down dnscrypt-proxy...              done.
 Starting dnscrypt-proxy...              done.
iptables: Chain already exists.
```

### 路由器上的用户自定义名单重新部署后，消失了！

应该直接避免直接在路由器内 /opt/etc 下 编辑/创建 所需的用户名单。

首选的方式是，在你的宿主机创建名单文件， 然后通过部署命令，自动同步到路由器。


## 感谢

感谢以下项目的不断努力，才让我们探索自由，科学上网的愿望变为现实。

[Shadowsocks-libev](https://github.com/shadowsocks/shadowsocks-libev)

[ChinaDNS](https://github.com/shadowsocks/ChinaDNS)

[dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list)

[asuswrt-merlin](https://github.com/RMerl/asuswrt-merlin)

[Entware-ng](https://github.com/Entware-ng/Entware-ng)

[DNScrypt-wrapper](https://github.com/cofyc/dnscrypt-wrapper)

[DNScrypt-server-docker](https://github.com/DNSCrypt/dnscrypt-server-docker)

[V2ray 教程](https://toutyrater.github.io/)

## Deploy Shadowsocks server to my VPS

新增服务器端 [Shadowsocks部署脚本](https://github.com/zw963/asuswrt-merlin-transparent-proxy/blob/v0.5.4/deploy_ss_to_vps), 方便不会在服务器上配置 Shadowsocks 的网友, 本脚本应该在 Centos 7 与 Ubuntu 16.04 下完美工作.
欢迎测试和 [提 issue](https://github.com/zw963/asuswrt-merlin-transparent-proxy/issues/new).

操作步骤如下:

1. 购买一台可以连接外网的 VPS。 (推荐：linode, vultr 的日本主机或新加坡主机)
2. 配置 VPS 主机 ssh 自动登录.(root 权限)
3. 部署之前, 修改 [你的密码](https://github.com/zw963/asuswrt-merlin-transparent-proxy/blob/v0.3.6/ss-server/config.json#L4) 为你要设定的服务器密码。
4. 假设你的 VPS IP 地址是: 123.123.123.123, 运行: ``./deploy_ss_to_vps root@123.123.123.123``，等待完成。

补充:

基于你选择的服务商, 如果是 Centos 7 可能需要手动添加 ``epel`` 的 source 进来, 否则找不到 ``mbedtls-devel`` 这个包.

```sh
$: rpm -ivh http://download.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```

然后重新运行部署脚本.

有问题, 提 issue, 会不定期解决.


## Deploy DNScrypt server to my VPS

新增服务器端 [DNScrypt-server 部署脚本](https://github.com/zw963/asuswrt-merlin-transparent-proxy/blob/master/deploy_dnscrypt_to_vps)

### 手动使用 docker 命令安装
如果你自己的 VPS 已经安装 docker, 请在 VPS 上执行

```sh
docker run -d \
       --name=dnscrypt-server \
       -p 22337:443/udp \
       -p 22337:443/tcp \
       jedisct1/dnscrypt-server \
       init \
       -N example_2.online \
       -E 114.112.255.34:22337
```

如果你看到 docker 日志输出类似下面的结果：

```
Stamp for dnscrypt-proxy 2.x:
  sdns://AQcAAAAAAAAAFDExNC4xMTIuMjU1Lnw5trngi1Ai_iKVLz4LuqqA9IDIuZG5zY3J5cHQtY2VydC5leGFtcGxlXzIub25saW5l
```

则表示已经成功.

替换路由器内的 /opt/etc/dnscrypt-proxy.toml 为如下内容：

```
server_names = ['myserver', 'ea-dns.rubyfish.cn', 'uw-dns.rubyfish.cn']
listen_addresses = ['127.0.0.1:65053']
tls_cipher_suite = [52392, 49199]
block_ipv6 = true

[static]
[static.'ea-dns.rubyfish.cn']
stamp = 'sdns://AgQAAAAAAAAADzExNS4xNTkuMTU0LjIyNgAPZG5zLnJ1YnlmaXNoLmNuCi9kbnMtcXVlcnk'

[static.'uw-dns.rubyfish.cn']
stamp = 'sdns://AgQAAAAAAAAADDQ3Ljk5LjE2NS4zMQAPZG5zLnJ1YnlmaXNoLmNuCi9kbnMtcXVlcnk'

[static.'my-server']
stamp = 'sdns://AQcAAAAAAAAAFDExNC4xMTIuMjU1Lnw5trngi1Ai_iKVLz4LuqqA9IDIuZG5zY3J5cHQtY2VydC5leGFtcGxlXzIub25saW5l'
```

优先使用你自己的 dnscrypt server, 如果出现故障，将红鱼作为备用。

### 自动使用 docker 命令安装
如果你不确定， 请尝试使用一键部署脚本，尝试在 VPS 安装 docker 并启动 dnscrypt-server

```sh
$: ./deploy_dnscrypt_to_vps root@123.123.123.123
```

或尝试使用另一替代方案 [dnscrypt-wrapper](https://github.com/cofyc/dnscrypt-wrapper)。


## Deploy V2ray+Shadowsocks server to my VPS

[script](https://github.com/zw963/asuswrt-merlin-transparent-proxy/blob/master/server/v2ray-server/deploy_v2ray%2Bss_to_vps)

## QA

问： 您说的ssh公钥我在mac里面通过keygen生成，pub key我复制到路由器界面按照你wiki所说的系统设置的配置页面里，之后在terminal中使用ssh admin@192.168.50.1也是可以输入密码登录的，不知道这个方法是对的吗？还是我漏掉了什么？

答：设定完公钥后，确保重启路由器，让公钥生效？

问：部署直到 enabling_swap的时候就不动了。

这一步的确比较慢。如果你路由器内存够大，不想开启 swap,可以注释掉下面三行代码

# 打开swap
# echo 'Enabling swap'
# /opt/etc/enable_swap.sh
# add_service post-mount '/opt/etc/enable_swap.sh'




