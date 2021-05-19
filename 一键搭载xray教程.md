### 涵盖vless三种配置文件，支持切换，一键完成vless+tcp+xtls/vless+tcp+tls/vless+ws+tls多种配置
  
#### 线路好推荐选“vless+xtls”，即1
#### 线路不好一般选“vless+ws+tls”，即3

```shell
sudo -i
apt install socat
bash <(curl -Ls https://raw.githubusercontent.com/atrandys/xray/main/install_triple_config.sh)  
```

### 手动安装证书  （如果自动安装不成功）

```shell
curl  https://get.acme.sh | bash   
```