#  自定义节点

### 注意事项：

1.操作系统只支持centos7以上 debian8以上，ubuntu16以上

2.会自动关闭443，80和你传入的端口，且会占用你的443端口和传入的端口

3.请确保域名添加了正确的 A 记录

4.确保外网可以访问443端口

### 安装:

` /bin/bash <(curl -sL https://github.com/liaojiwei1/goku/raw/main/galan.sh) 你的域名 端口1 端口2`

你的域名修改为绑定机器的域名，如(wwww.galan.com)

端口1 端口2: 为两个小于65535的数字，非法传入会默认为（10011，10012）
例：

`/bin/bash <(curl -sL https://gokuapp.oss-cn-hongkong.aliyuncs.com/v2/vless/galan.sh) www.galan.com 10023 10024`

### 卸载：

`/bin/bash <(curl -sL https://github.com/liaojiwei1/goku/raw/main/uninstall.sh)`

***
