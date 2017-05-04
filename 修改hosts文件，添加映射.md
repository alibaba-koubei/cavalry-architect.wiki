#### 一、添加hosts映射
现在我们给我们的应用定一个任意的临时域名，比如 http://mydemoapp.com

支付宝授权登录授权需要提供一个授权回调地址，为了方便本地开发，我们在本地hosts文件中添加一个映射。
windows下hosts文件在`C:\Windows\System32\drivers\etc`，macOS系统下 `/ect/hosts`，打开并在最后添加一行 
```
127.0.0.1 mydemoapp.com
```



#### 二、设置授权回调地址
登录开放平台 https://openhome.alipay.com/platform/appManage.htm ，打开你创建的应用，点击**基础环境**标签下**授权回调地址**的设置，输入
```
http://mydemoapp.com:8080/alipay/authcallback
```
并保存。
注意域名必须和你定的临时域名一致，不要丢了8080端口
设置好之后点击下方提交审核