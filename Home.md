1. 安装openresty,对于 Mac OS X 或 macOS 用户，强烈推荐您使用 homebrew 包管理工具安装 OpenResty。
    `
    brew install openresty/brew/openresty
    `

2. 更新openresty
    `
    brew untap homebrew/nginx
    `

3. 安装PCRE
    `
    brew update
    brew install pcre openssl
    `

4. 检查是否安装openresty
    `
    openresty -v
    `

5. 设置环境变量
    > 默认安装地址：/usr/local/opt/openresty/nginx/sbin
    `
    export PATH=${PATH}:/usr/local/opt/openresty/nginx/sbin 
    `

6. 启动nginx
    > 执行下面命令即可
    `
    nginx
    `

7. 检查是否启动成功
    `http://localhost`
    
8. 指定配置文件启动
    > 切换到创建的工作空间
    `cd /Users/huangwei/openresty`

    > 执行下面命令
    `nginx -p `pwd`/ -c conf/nginx.test.conf`

    > 验证
    `curl http://localhost:8080/`

9. 关闭
    `nginx -s stop`
    
10. 重启/刷新
    `nginx -s reload`