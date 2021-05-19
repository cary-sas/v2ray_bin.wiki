### 一键搭建SS/SSR脚本合集

[参考来源]: https://medium.com/@vpnssssr/2019%E5%B9%B4%E6%9C%80%E6%96%B0vultr%E4%B8%80%E9%94%AE%E6%90%AD%E5%BB%BAss-ssr%E8%84%9A%E6%9C%AC-%E5%B0%8F%E7%99%BD%E7%9C%8B%E4%BA%

```shell
wget --no-check-certificate -O shadowsocks-all.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks-all.sh  
chmod +x shadowsocks-all.sh  
./shadowsocks-all.sh 2>&1 | tee shadowsocks-all.log  
```

##### 根据需要选择，不懂的话直接选1，或者默认回车。下面会提示你输入你的 SS SERVER 的密码和端口。不输入就是默认。跑完命令后会出来你的 SS 客户端的信息。  