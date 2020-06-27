
How to Install V2ray-Poseidon (Backend for V2board)

# Update Debian Server 
`apt update`
# upgrade Debian server 
`apt upgrade`
# Install BBR 
`wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh && chmod +x bbr.sh && ./bbr.sh`

# install V2ray-Poseidon

`curl -o go.sh -L -s https://raw.githubusercontent.com/ColetteContreras/v2ray-poseidon/master/install-release.sh`

`bash go.sh # Install latest version of v2ray-poseidon`

OR

`sudo bash go.sh --version v1.5.3 # Install target version of v2ray-poseidon`
OR
`bash install-release.sh`

# #install Config.json

`wget -O /etc/v2ray/config.json https://raw.githubusercontent.com/ColetteContreras/v2ray-poseidon/master/docker/v2board/tcp/config.json`

# #Edit the v2ray config.json 

open config file using this root 

`nano /etc/v2ray/config.json`

here you have to update JSON file according to your v2board panel 

Go to Your v2board Panel 
1.Server Configuration 
2. Server 
3. Add Communication key (Any Random) Copy that key paste in below
Config.json token portion. put your panel subdomain to webapi & change nodeid to 

![Json Image](https://github.com/waheedsabir/v2ray-poseidon/blob/master/download.png)

```
{ "poseidon": { 
"panel": "v2board", // 这一行必须存在，且不能更改
 "nodeId": 1, // 你的节点 ID 和 v2board 里的一致 change nodeid according to the V2board 
 "checkRate": 60, // 每隔多长时间同步一次配置文件、用户、上报服务器信息 
"webapi": "http or https://YOUR V2BOARD DOMAIN",// v2board 的域名信息 change domain to v2board panel ex. https://panel.example.com 
"token": "v2board token", // v2board 和 v2ray-poseidon 的通信密钥  add token key from v2board else if not exist create any random 

"speedLimit": 0, // 节点限速 单位 字节/s 0 表示不限速
"user": {
  "maxOnlineIPCount": 0,  // 用户同时在线 IP 数限制 0 表示不限制
  "speedLimit": 0         // 用户限速 单位 字节/s 0 表示不限速
},
//this line is optional to add port otherwise leave to 443. Remember to add this port to v2board otherwise face error 
"localPort": 10084 // 本地 api, dokodemo-door,　监听在哪个端口，不能和服务端口相同 
} }

```




# # Now install ssl
install curl first if there is no installation on server 

`apt-get install curl`

`apt-get install socat`

`curl  https://get.acme.sh | sh`

`~/.acme.sh/acme.sh --issue -d DOMAIN_NAME_SHOULD_BE_here --standalone -k ec-256`

`~/.acme.sh/acme.sh --installcert -d DOMAIN_NAME_SHOULD_BE_here  --fullchainpath /etc/v2ray/v2ray.crt --keypath /etc/v2ray/v2ray.key --ecc`


Just like add the domain name in this way
`~/.acme.sh/acme.sh --issue -d uk.lidlife.net --standalone -k ec-256`

Remeber to add domain name in this command line 

`~/.acme.sh/acme.sh --installcert -d uk.lidlife.net --fullchainpath /etc/v2ray/v2ray.crt --keypath /etc/v2ray/v2ray.key --ecc`


# # Now 

```ln /etc/v2ray/v2ray.crt /etc/v2ray/v2ray.key /home/```

**or** if hard link does not work than use symbolic link using ```-s``` 

```ln -s /etc/v2ray/v2ray.crt /etc/v2ray/v2ray.key /home/```

# # Now restart V2ray backend 

`service v2ray restart`

`systemctl enable v2ray`

`service v2ray status `

check status of working or error 

# # Next change in Node management(V2board )
1. Node mode > Any like uk 
2. Select  Group which you Create for Subscription 
3. Node Address subdomain  which you create 
4. TLS stand by
5.Connection Port & Services port 443 
6.Transfer Protocol  Websocket
7.Parent node 'no'

# Common Error 
* v2board File root dir error permission must be 755
* change v2board dirc permission to root to www
* Cert Key Domain error if not change in installation CERT 
* nodeid must be same in v2board and Config.json file 
* subdomain must be point to the ip (Cpanel Domain wizard )You can test by using `ping vpn.example.com`
* V2board key missing in Config.json file 
* v2board url is missing or wrong enter 
* Check error using `service v2ray status`

 







