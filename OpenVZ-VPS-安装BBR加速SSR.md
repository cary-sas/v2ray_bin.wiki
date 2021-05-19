### OpenVZ VPS 安装BBR加速SSR

[参考来源]: https://www.liyunbo.cn/fuwuqitechnology/vps-install-open-google-bbr-ways.html

#### 打开服务器的控制面板（服务器自带的）打开 nat/tap  或者是TUN/TAP 功能  

```shell
wget https://raw.githubusercontent.com/kuoruan/shell-scripts/master/ovz-bbr/ovz-bbr-installer.sh  
chmod +x ovz-bbr-installer.sh  
./ovz-bbr-installer.sh  