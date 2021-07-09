Docker 基础与实战笔记
一、	常用指令
1、	镜像查找：docker search XXX
2、	镜像拉取：docker pull XXX
3、	镜像查看：docker images
4、	容器运行：docker run -i –t –-name <容器名称> <镜像名称> /bin/bash
5、	容器启动：docker start <容器名称>
6、	容器重启：docker restart <容器名称>
7、	连接正在运行的容器：docker attach <容器名称>
8、	终止容器：在容器内部：输入exit或者ctrl+D。在容器外部使用：docker stop <容器名称>
9、	从外部运行容器内的命令：docker exec <容器名称> <命令> <形式参数>（该命令需容器处于运行状态）
10、	删除已创建的容器：docker rm <容器名称>
11、	删除镜像：docker rmi <镜像名称>:<标签>

二、	Dockerfile示例及说明
Docker新镜像的创建依赖于dockerfile和一个已有的基础镜像。一个标准的dockerfile文件格式如下：
FROM ubuntu:14.04
MAINTAINER Foo Bar <foo@bar.com>
RUN apt-get update
RUN apt-get install –y nginx
RUN echo “\ndaemon off;”>>/etc/ngnix/ngnix.conf

VOLUME [“/data”,”/etc/ngnix/site-enabled”,”/var/log/ngnix”]

WORKDIR /etc/ngnix

CMD [“ngnix”]

EXPOSE 80
EXPOSE 443

FORM：指定基于的基础镜像。Docker镜像基于已创建的镜像。指令格式为<镜像名称><标签>
MAINTAINER：维护者信息
RUN：运行shell脚本或命令
VOLUME：要与主机共享的目录
CMD：指定容器启动时执行的文件或shell脚本
WORKDIR：为CMD中设置的可执行文件设置运行目录。
EXPOSE：与主机相连的端口号

在dockerfile的路径下执行以下命令：
docker build –tag hello:0.1。可以生成新的镜像
docker run –name hello –nginx –d –p 80:80 –v /root/data:/data hello:0.1
-d 在后台运行容器
-p 80:80 将主机的80号端口与容器的80号端口连接起来，并暴露到外部。
–v /root/data:/data hello:0.1 将主机/root/data目录连接到容器的/data目录，将文件放入/root/data目录下，能从容器读取相应文件。

三、	镜像和容器的信息查看
查看镜像历史：docker history hello:0.1
从容器复制文件：docker cp <容器名称>：<路径><主机路径>
从容器的修改中创建镜像：docker commit –a “Foo Bar <foo@bar.com>” -m “add hello.txt” hello-nginx hello:0.2
使用diff命令检查容器文件的修改：docker diff <容器名称>
使用inspect命令查看详细信息：docker inspect <镜像或容器名称>

