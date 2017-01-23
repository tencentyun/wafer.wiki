![Java SDK](https://cloud.githubusercontent.com/assets/1901286/22193914/e2b46646-e179-11e6-8621-7bfc9bdc36b4.png)

## 镜像服务

[Java SDK 镜像](http://market.qcloud.com/products/1347)是[腾讯云微信小程序一站式解决方案](https://www.qcloud.com/solution/la?utm_source=wafer&utm_medium=wiki&utm_campaign=github)的组成部分，提供业务服务器的 Java 版本 SDK 支持和 Demo 服务。

SDK 为服务器提供会话服务和信道服务的支持，会话服务提供业务请求中识别小程序用户的能力，信道服务提供小程序业务中实时长连接通信能力。详情请查看[会话服务](https://github.com/tencentyun/wafer/wiki/%E4%BC%9A%E8%AF%9D%E6%9C%8D%E5%8A%A1)和[信道服务](https://github.com/tencentyun/wafer/wiki/%E4%BF%A1%E9%81%93%E6%9C%8D%E5%8A%A1)的文档。

## 部署方式

推荐直接使用[一站式部署](https://github.com/tencentyun/wafer/wiki/%E4%B8%80%E7%AB%99%E5%BC%8F%E9%83%A8%E7%BD%B2)的方式来使用本镜像，也可以选择自行使用[镜像部署](https://github.com/tencentyun/wafer/wiki/%E9%95%9C%E5%83%8F%E9%83%A8%E7%BD%B2)。

使用一站式部署分配到的业务服务器，会自动安装 Java SDK 镜像并自动完成配置，可以直接用于运行小程序的 Demo。使用镜像自行部署需要开发者使用会话服务器镜像搭建会话服务并且完成配置。

更多部署方式对比可以参考[此文档](https://github.com/tencentyun/wafer/wiki#%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F)。

## 内容清单

本镜像包括：

1. CentOS 7.2 64 位操作系统
2. Apache/2.4.6
3. Tomcat/7.0 with JVM 1.8.0
4. Wafer 小程序解决方案业务服务器 SDK 和 Demo

## 环境 FAQ

#### 如何重启 Tomcat 务？

运行 `service tomcat restart`

#### 如何重启 Apache HTTP 服务？

运行 `service http restart`

#### Tomcat 相关目录在哪儿？

在 `/usr/share/tomcat/` 下，
  * `conf` 目录存放配置
  * `logs` 目录存放日志
  * `weapps` 目录存放应用，包括 Java SDK 的 Demo

#### 如何启动并访问 Tomcat 的在线管理功能？

修改 `/usr/share/tomcat/conf/tomcat-users.xml`，找到下面的注释行去掉注释并修改用户密码：

```xml
<!--<user username="admin" password="password" roles="manager-gui,admin-gui" />-->
```

修改后保存，并且重启 Tomcat 服务（`service tomcat restart`），然后使用 `http://my.server.ip.com/manager/html` 进行访问。可以快速通过 Web 界面上传和部署 War 包。

#### SDK 配置文件在哪儿？

在 `/etc/qcloud/sdk.config`

#### 如何更新 SDK 版本？

重新编译后发布到 Tomcat 应用目录。