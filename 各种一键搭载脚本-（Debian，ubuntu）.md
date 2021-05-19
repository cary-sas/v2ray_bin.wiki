## 安装SSR+BBR教程 

[参考来源]: https://suiyuanjian.com/124.html

```shell
wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocksR.sh  
chmod +x shadowsocksR.sh  
./shadowsocksR.sh 2>&1 | tee shadowsocksR.log  
```

####  安装BBR加速：  

```shell
wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh && chmod +x bbr.sh && ./bbr.sh  
```
##  Heroku 一键搭载xray脚本 ： 
https://github.com/yeahwu/xray-heroku
 
##  Oracle cloud xray一键脚本 ：

### 1，先删掉VPS防火墙与端口的限制

```shell
# Oracle cloud 默认登录用户不是root
sudo -i

#开放所有端口
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F
#Oracle自带的Ubuntu镜像默认设置了Iptable规则，关闭它
apt-get purge netfilter-persistent
#强制删除
rm -rf /etc/iptables && reboot
```

### 2，vless三种配置文件，支持切换，一键完成vless+tcp+xtls/vless+tcp+tls/vless+ws+tls多种配置

#### 一般选“vless+ws+tls”，即3

```shell
sudo -i
apt install socat
bash <(curl -Ls https://raw.githubusercontent.com/atrandys/xray/main/install_triple_config.sh)  
```

### 手动安装证书  

```shell
curl  https://get.acme.sh | bash   
```
### 3，Trojan-Go 一键安装
#### 一般选“Trojan-go + WS”  
```shell
bash <(curl -sL https://s.hijk.art/trojan-go.sh)
```


## OpenVZ VPS 安装BBR加速SSR

[参考来源]: https://www.liyunbo.cn/fuwuqitechnology/vps-install-open-google-bbr-ways.html

#### 打开服务器的控制面板（服务器自带的）打开 nat/tap  或者是TUN/TAP 功能  

```shell
wget https://raw.githubusercontent.com/kuoruan/shell-scripts/master/ovz-bbr/ovz-bbr-installer.sh  
chmod +x ovz-bbr-installer.sh  
./ovz-bbr-installer.sh  
```

 

## 2020年最新VULTR一键搭建SS/SSR脚本

[参考来源]: https://medium.com/@vpnssssr/2019%E5%B9%B4%E6%9C%80%E6%96%B0vultr%E4%B8%80%E9%94%AE%E6%90%AD%E5%BB%BAss-ssr%E8%84%9A%E6%9C%AC-%E5%B0%8F%E7%99%BD%E7%9C%8B%E4%BA%

```shell
wget --no-check-certificate -O shadowsocks-all.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks-all.sh  
chmod +x shadowsocks-all.sh  
./shadowsocks-all.sh 2>&1 | tee shadowsocks-all.log  
```

##### 根据需要选择，不懂的话直接选1，或者默认回车。下面会提示你输入你的 SS SERVER 的密码和端口。不输入就是默认。跑完命令后会出来你的 SS 客户端的信息。  

#### 

