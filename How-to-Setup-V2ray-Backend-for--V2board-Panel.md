
How to Install V2ray-Poseidon (Backend for V2board)

# Update Debian Server 
`apt update`
# upgrade Debian server 
`apt upgrade`
# Install BBR 
`wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh && chmod +x bbr.sh && ./bbr.sh`

# install V2ray-Poseidon

`curl -o go.sh -L -s https://raw.githubusercontent.com/ColetteContreras/v2ray-poseidon/master/install-release.sh`

`sudo bash go.sh # Install latest version of v2ray-poseidon`

OR

`sudo bash go.sh --version v1.5.3 # Install target version of v2ray-poseidon`
OR
`bash install-release.sh`

#install Config.json

`wget -O /etc/v2ray/config.json https://raw.githubusercontent.com/ColetteContreras/v2ray-poseidon/master/docker/v2board/tcp/config.json`

#Edit the v2ray config.json 

open config file using this root 

`nano /etc/v2ray/config.json`

here you have to update JSON file according to your v2board panel 

Go to Your v2board Panel * Server Configration * Server * Add Communication key (Any Random) Copy that key paste in 
Config.json token portion. put your panel domain to webapi & change node id 



`{`
  `"poseidon": {`
    `"panel": "v2board",         //   ^y  ^`  ^l  ^e     ^x ^|   ^l  ^t  ^m ^c  ^{  ^t `
    `"nodeId": 1,                //     ^z^d ^j^b ^b  ID  ^r^l v2board  ^g^l ^z^d  ^` ^g `
    `"checkRate": 60,            //   ^o ^z^t  ^z ^u  ^w  ^w  ^p^l     ^`    ^e^m    ^v^g    ^`^a ^t  ^h  ^`^a  ^j ^j  ^|^m ^j  ^y     ^a `
    `"webapi": "http or https://YOUR V2BOARD DOMAIN",// v2board  ^z^d ^=^= ^p^m    ^a`
    `"token": "v2board token",   // v2board  ^r^l v2ray-poseidon  ^z^d ^`^z     ^f ^r `

    `"speedLimit": 0, //  ^j^b ^b  ^y^p ^`^=  ^m^u  ^m   ^w ^j^b/s 0         ^m ^y^p ^`^=`
    `"user": {`
      `"maxOnlineIPCount": 0,  //  ^t  ^h  ^p^l ^w  ^|     IP  ^u  ^y^p ^h  0         ^m ^y^p ^h `
      `"speedLimit": 0         //  ^t  ^h  ^y^p ^`^=  ^m^u  ^m   ^w ^j^b/s 0         ^m ^y^p ^`^=`
    `}`
  `}`
`}`

### Later its look something like this

{
  "poseidon": {
    "panel": "v2board",         //   ^y  ^`  ^l  ^e     ^x ^|   ^l  ^t  ^m ^c  ^{  ^t 
    "nodeId": 2,                //     ^z^d ^j^b ^b  ID  ^r^l v2board  ^g^l ^z^d  ^` ^g 
    "checkRate": 60,            //   ^o ^z^t  ^z ^u  ^w  ^w  ^p^l     ^`    ^e^m    ^v^g    ^`^a ^t  ^h  ^`^a  ^j ^j  ^|^m ^j  ^y     ^a 
    "webapi": "https://panel.lidlife.com",// v2board  ^z^d ^=^= ^p^m    ^a
    "token": "ausidhgnagudhga1,",   // v2board  ^r^l v2ray-poseidon  ^z^d ^`^z     ^f ^r 

    "speedLimit": 0, //  ^j^b ^b  ^y^p ^`^=  ^m^u  ^m   ^w ^j^b/s 0         ^m ^y^p ^`^=
    "user": {
      "maxOnlineIPCount": 0,  //  ^t  ^h  ^p^l ^w  ^|     IP  ^u  ^y^p ^h  0         ^m ^y^p ^h 
      "speedLimit": 0         //  ^t  ^h  ^y^p ^`^=  ^m^u  ^m   ^w ^j^b/s 0         ^m ^y^p ^`^=
    }
  }
}

# Now install ssl

`apt-get install socat`

`curl  https://get.acme.sh | sh
~/.acme.sh/acme.sh --issue -d DOMAIN_NAME_SHOULD_BE_here --standalone -k ec-256`


`~/.acme.sh/acme.sh --installcert -d DOMAIN_NAME_SHOULD_BE_here  --fullchainpath /etc/v2ray/v2ray.crt --keypath /etc/v2ray/v2ray.key --ecc`


Just like add the domain name in this way
`~/.acme.sh/acme.sh --issue -d uk.lidlife.net --standalone -k ec-256`

Remeber to add domain name in this command line 

`~/.acme.sh/acme.sh --installcert -d uk.lidlife.net --fullchainpath /etc/v2ray/v2ray.crt --keypath /etc/v2ray/v2ray.key --ecc`


# Now 
ln /etc/v2ray/v2ray.crt /etc/v2ray/v2ray.key /home/

# Now restart V2ray backend 
`service v2ray restart`
`systemctl enable v2ray`
# Next change in Node management(V2board 
1. Node mode > Any like uk 
2. Select  Group which you Create for Subscription 
3. Node Address subdomain  which you create 
4. TLS stand by
5.Connection Port & Services port 443 
6.Transfer Protocol  Websocket
7.Parent node 'no'
 







