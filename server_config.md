# 服务器域名配置

由于牵扯到第三方帐号的回调地址问题，如果想测试第三方帐号登录，必须得保证当前服务通过www.coding-show.com域名进行访问。

## hosts文件修改

在hosts文件中增加这么一行：

```
127.0.0.1    www.coding-show.com
```

## 反向代理配置

我们假定node服务器启动的时候端口是8800.

### apache
增加如下vhost配置信息：

```
<VirtualHost *:80>
	ServerAdmin webmaster@dummy-host.example.com
	ServerName www.coding-show.com
	ServerAlias coding-show.com
	ProxyRequests Off
	<Proxy *>
		Order deny,allow
		Allow from all
	</Proxy>

	ProxyPassReverse / http://127.0.0.1:8800/
	ProxyPass / http://127.0.0.1:8800/
</VirtualHost>
```

### nginx 

```
upstream backend {
    server 127.0.0.1:8800;
}

server {
    listen       80;
    server_name  www.coding-show.com coding-show.com;

    access_log  logs/code.access.log;
    error_log  logs/code.error.log;

    location ^~ /api/ {
        proxy_pass  http://backend;
        proxy_redirect off;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;    
        proxy_set_header Host $http_host;
        proxy_connect_timeout   120;
        proxy_send_timeout      120;
        proxy_read_timeout      120;
    }
    
    location ^~ /upload/ {
	root /opt/attach/;
        expires 1d;
    }    



    location = /favicon.ico {
        log_not_found off;
        access_log off;
    }
    location / {
        root /opt/nodeapp/Coding-Show-vue/dist/;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   html;
    }

}

```