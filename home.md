#  自定义节点

### 注意事项：

1.操作系统只支持centos7以上 debian8以上，ubuntu16以上

2.会自动**关闭443，80和你传入的端口**，且会占用你传入的端口

3.请确保域名添加了正确的 A 记录

4.确保外网可以访问你的**连接端口**

### 安装:

` /bin/bash <(curl -sL https://github.com/galan12/goku/raw/main/galan.sh) 你的域名 端口1 端口2`**连接端口**

你的域名修改为绑定机器的域名，如(wwww.galan.com)

端口1 端口2: 为两个小于65535的数字，非法传入会默认为（10011，10012）
例：

`/bin/bash <(curl -sL https://github.com/galan12/goku/raw/main/galan.sh) www.galan.com 11100 11200 11300`

### 卸载：

`/bin/bash <(curl -sL https://github.com/galan12/goku/raw/main/uninstall.sh)`

***
