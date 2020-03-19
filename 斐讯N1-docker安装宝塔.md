教程一


本帖最后由 startwish 于 2020-2-29 10:30 编辑


宝塔+lnmp环境，需要3.7G空间

软件版本：
宝塔7.1.1
Nginx -Tengine2.2.4(2.3.0)
MySQL 5.5.62
PHP-7.2

这个镜像在小钢炮的docker上构建

已经push到docker上

docker链接：https://hub.docker.com/repository/docker/startwish/n1-bt-lnmp
docker上的readme显示效果比较好

按步骤在ssh输入以下命令即可在N1上搭建好

第一步：获取docker镜像

docker pull startwish/n1-bt-lnmp:latest
复制代码

第二步：打开网卡的混杂模式

ip link set eth0 promisc on
复制代码

第三步：给docker创建网络

docker network create -d macvlan --subnet=192.168.2.0/24 --gateway=192.168.2.1 -o parent=eth0 macnet
复制代码

其中的192.168.2.0/24是我主路由的网段，192.168.2.1是我主路由的IP地址，也就是网关地址，这两个根据自己的实际情况修改

第四步：创建容器

docker run -it --name web --restart always --network macnet startwish/n1-bt-lnmp /start.sh
复制代码

其中的web是容器名字，可以自行修改。用这条命令创建容器后，容器开机自启，并且启动后会自动启动面板和环境。

注意

1.mysql在创建后的第一次启动可能会启动失败，在创建容器后手动输入

/etc/init.d/mysqld start
复制代码

即可启动

2.容器的IP可以用 docker inspect 容器ID | grep IPAddress 查看；容器ID通过 docker container ls 可以看到

3.docker容器的网络分配似乎是从192.168.X.2开始的，如果访问不到容器，可能是IP冲突，在路由器设置一下即可

信息

宝塔面板登录页面是

你的IP:8888/startwish

账号startwish

密码startwish

系统root账户的密码是startwish



教程二





自己用docker安装的宝塔，包含nginx/mysql5.6/php5.6和7.2
先安装docker在安装Portainer。然后上传即可
理论上支持所有arm64设备，但是又可能会出现兼容性问题
链接: https://pan.baidu.com/s/1DDAkkTxMDmQIMIP-29ce8g 提取码: fext
运行模式：docker run -i -t -d -p 20:20 -p 21:21 -p 80:80 -p 443:443 -p 888:888 -p 8000:8000 -p 6655:6655  bt
后台端口6655      账号:rong  密码可以直接重置即可