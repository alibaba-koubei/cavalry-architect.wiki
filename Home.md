本工程旨在使用maven的archetype命令快速搭建蚂蚁金融云项目，在底层包装好对金融云各种资源的使用，以及开放平台接口的授权过程

准备工作
确保已经安装了jdk1.8，maven3

打开命令行，执行
```
mvn archetype:generate -DarchetypeRepository=http://mvn.cloud.alipay.com/nexus/content/repositories/releases/ -
DarchetypeGroupId=com.koubei.cavalry -DarchetypeArtifactId=cavalry-archetype-archetype -DarchetypeVersion=1.0
```
```
Define value for property 'groupId': com.koubei.agen
Define value for property 'artifactId': quality-platform
Define value for property 'version' 1.0-SNAPSHOT: :
Define value for property 'package' com.koubei.agen: :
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
core模块可以写核心业务逻辑，数据库访问等等
web模块可以写页面访问所需的controller，HTML、css、和图片等等静态资源

启动项目
打开web模块下的类SpringBootWebApplication，这是spring-boot的主类，运行main函数