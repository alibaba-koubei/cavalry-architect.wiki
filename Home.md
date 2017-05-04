本工程旨在使用maven的archetype命令快速搭建蚂蚁金融云项目，在底层包装好对金融云各种资源的使用，以及开放平台接口的授权过程

阅读对象：基于蚂蚁金融云搭建应用，接入支付宝开放接口的java开发者
技能要求：javaweb开发，maven，spring-boot(基于spring的轻量级易用框架)

# 一、准备工作
* 确保已安装 JDK1.8
* 确保已安装 maven3
* 创建金融云应用
* 修改hosts文件，添加映射 127.0.0.1 myapp.com
如果对以上准备工作有任何疑问，可点击进入详情页


打开命令行，执行
```
mvn archetype:generate -DarchetypeRepository=http://mvn.cloud.alipay.com/nexus/content/repositories/releases/ -
DarchetypeGroupId=com.koubei.cavalry -DarchetypeArtifactId=cavalry-archetype-archetype -DarchetypeVersion=1.0
```

创建过程中会让你指定项目的groupId和artifactId等信息    
__groupId__ 指定项目所属机构或组织的名称，为了演示这里填com.koubei.demo  
_______artifactId_______ 会成为项目名称，推介使用数字小写字母和横线-，不能带有点号"."，为了演示，这里填my-first-demo  
_______version和package_______ 可直接回车使用默认值 

```
Define value for property 'groupId': com.koubei.demo
Define value for property 'artifactId': my-first-demo
Define value for property 'version': 1.0-SNAPSHOT
Define value for property 'package': com.koubei.agen
```

看到以下信息表明项目已经创建成功
```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 01:03 min
[INFO] Finished at: 2017-05-03T17:13:32+08:00
[INFO] Final Memory: 16M/146M
[INFO] ------------------------------------------------------------------------
```

使用IntelliJ IDEA或者eclipse导入项目，可以看到项目包含两个模块，一个是core，一个是web
* core模块 写核心业务逻辑，数据库访问等等
* web模块 写页面访问所需的controller，HTML、css、和图片等等静态资源

启动项目
打开web模块下的类SpringBootWebApplication，这是spring-boot的主类，运行main函数
启动成功后，浏览器中打开地址 
[http://myapp.com:8080/cavalry-console/index.html](http://myapp.com:8080/cavalry-console/index.html)
注意上面我们已经配置过hosts，所以myapp.com能映射到127.0.0.1即localhost
![fdsaf](http://www.lessons4living.com/images/penclchk.gif)
控制台初始账号：admin，密码：admin@cav
选择左侧资源配置栏，在页面打开 _基础配置_ 面板，填入你的appId，应用秘钥，支付宝公钥，domain：http://myapp.com:8080/alipay/authcallback

