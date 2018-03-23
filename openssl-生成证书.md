### 1.使用openssl 生成证书

```
下面自行颁发不受浏览器信任的证书 
cd /usr/local/nginx/conf/key

1、创建服务器私钥，并输入口令 
openssl genrsa -des3 -out server.key 1024

2、创建签名请求的csr证书 
openssl req -new -key server.key -out server.csr

3、加载ssl支持的Nginx并使用私钥是除去必须的口令 
cp server.key server.key.org 
openssl rsa -in server.key.org -out server.key

4、标记证书使用上述私钥和csr
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
```


*** 
### 配置nginx
```
server {
    listen 8888;
    server_name 192.168.0.216;
    autoindex on;
    root /usr/local/nginx;
    ssl on;
    ssl_certificate /usr/local/nginx/conf/key/server.crt;
    ssl_certificate_key
    /usr/local/nginx/conf/key/server.key;

}
```
`需要的模块 -–with-http_ssl_module`


`./nginx`

### 网页访问

https://192.168.0.216:8888
