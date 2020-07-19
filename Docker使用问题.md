1. 容器内部不能访问外网解决
* 找出宿主机的dns(nameserver)：vim /etc/resolv.conf
* 编辑/etc/docker/daemon.json文件（该文件不存在，需新建），输入内容：
```
  {"dns": ["10.0.0.2", "10.0.0.3"]}   
```
* 重启docker服务： systemctl restart docker.service
* 验证docker run -it alpine ping www.baidu.com

* * *

2. 容器内部不能使用vim
*  在使用docker容器时，有时候里边没有安装vim，敲vim命令时提示说：vim: command not found，这个时候就需要安装vim，可是当你敲apt-get install vim命令时，提示：  
* Reading package lists... Done  
* Building dependency tree         
* Reading state information... Done  
* E: Unable to locate package vim  
* 这时候需要敲：apt-get update，这个命令的作用是：同步 /etc/apt/sources.list 和 /etc/apt/sources.list.d 中列出的源的索引，这样才能获取到最新的软件包。  
* 等更新完毕以后再敲命令：apt-get install vim命令即可


* * *

3. 带命令-p映射端口就起不来并且报错：
Error response from daemon: Cannot start container eb9d501f56bc142d9bf75ddfc7ad88383b7388ca6a5959309af2165f1fff6292: iptables failed: iptables --wait -t nat -A DOCKER -p tcp -d 0/0 --dport 8081 -j DNAT --to-destination 
172.17.0.164:8080 ! -i docker0: iptables: No chain/target/match by that name.
 (exit status 1)
 
 * 重启docker服务： systemctl restart docker.service

* * *
