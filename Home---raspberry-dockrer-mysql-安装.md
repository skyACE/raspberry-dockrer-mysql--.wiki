Welcome to the raspberry-dockrer-mysql-- wiki!


树莓派Docker上安装Mysql
在树莓派上官方mysql镜像无法使用，因为树莓派的架构为arm
这里使用的映像是来自：[https://hub.docker.com/r/hypriot/rpi-mysql/]

pull映像：
docker pull hypriot/rpi-mysql
查看映像：
docker images
启动mysql实例：
docker run --name some-mysql -e MYSQL_ROOT_PASSWORD=123456 -d -p 3306:3306 hypriot/rpi-mysql
这里的默认密码是123456
客户端连接端口这里设置为3306
查看启动状态：
docker ps -a
如果显示有3306端口，则表示启动成功，如果有exit(代码)，则表示启动容器失败，可以使用
docker logs 容器名 查看日志
登陆mssql：
mysql -uroot -123456
切换数据库
use mysql;
显示表
show tables;
