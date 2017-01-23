![C# SDK](https://cloud.githubusercontent.com/assets/1901286/22193790/ea7a3366-e178-11e6-958d-2f5bba672b36.png)

## 镜像服务

[Node SDK 镜像](http://market.qcloud.com/products/1346)是[腾讯云微信小程序一站式解决方案](https://www.qcloud.com/solution/la?utm_source=wafer&utm_medium=wiki&utm_campaign=github)的组成部分，提供业务服务器的 .NET 版本 SDK 支持和 Demo 服务。

SDK 为服务器提供会话服务和信道服务的支持，会话服务提供业务请求中识别小程序用户的能力，信道服务提供小程序业务中实时长连接通信能力。详情请查看[会话服务](https://github.com/tencentyun/wafer/wiki/%E4%BC%9A%E8%AF%9D%E6%9C%8D%E5%8A%A1)和[信道服务](https://github.com/tencentyun/wafer/wiki/%E4%BF%A1%E9%81%93%E6%9C%8D%E5%8A%A1)的文档。

## 部署方式

推荐直接使用[一站式部署](https://github.com/tencentyun/wafer/wiki/%E4%B8%80%E7%AB%99%E5%BC%8F%E9%83%A8%E7%BD%B2)的方式来使用本镜像，也可以选择自行使用[镜像部署](https://github.com/tencentyun/wafer/wiki/%E9%95%9C%E5%83%8F%E9%83%A8%E7%BD%B2)。

使用一站式部署分配到的业务服务器，会自动安装 Node SDK 镜像并自动完成配置，可以直接用于运行小程序的 Demo。使用镜像自行部署需要开发者使用会话服务器镜像搭建会话服务并且完成配置。

更多部署方式对比可以参考[此文档](https://github.com/tencentyun/wafer/wiki#%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F)。

## 内容清单

本镜像包括：

1. Window Server 2012 R2 标准版 64 位操作系统
2. 已安装 IIS 8.5 和 .Net Framework 4.5
4. Wafer 小程序解决方案业务服务器 SDK 和 Demo

## 环境 FAQ

#### 如何重启服务？

直接重新启动 IIS 即可。

#### .NET Demo 目录在哪儿？

在 `C:\inetpub\wwwroot`

#### SDK 配置文件在哪儿？

在 `C:\qcloud\sdk.config`，具体配置方法请参考[这篇文档](https://github.com/tencentyun/wafer/wiki/%E6%9C%8D%E5%8A%A1%E7%AB%AF-SDK-%E9%85%8D%E7%BD%AE)。

#### 如何更新 SDK 版本？

重新编译后发布到 IIS 上