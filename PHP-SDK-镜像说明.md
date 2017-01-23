![PHP SDK](https://cloud.githubusercontent.com/assets/1901286/22192011/5a33ba28-e16b-11e6-93c8-973e24139144.png)

## 镜像服务

本 [PHP SDK 镜像](http://market.qcloud.com/products/1345)是[腾讯云微信小程序一站式解决方案](https://www.qcloud.com/solution/la?utm_source=wafer&utm_medium=wiki&utm_campaign=github)的组成部分，提供业务服务器的 PHP 版本 SDK 支持和 Demo 服务。

SDK 为服务器提供会话服务和信道服务的支持，会话服务提供业务请求中识别小程序用户的能力，信道服务提供小程序业务中实时长连接通信能力。详情课查看[会话服务](https://github.com/tencentyun/wafer/wiki/%E4%BC%9A%E8%AF%9D%E6%9C%8D%E5%8A%A1)和[信道服务](https://github.com/tencentyun/wafer/wiki/%E4%BF%A1%E9%81%93%E6%9C%8D%E5%8A%A1)的文档。

## 部署方式

推荐直接使用[一站式部署](https://github.com/tencentyun/wafer/wiki/%E4%B8%80%E7%AB%99%E5%BC%8F%E9%83%A8%E7%BD%B2)的方式来使用本镜像，也可以选择自行使用[镜像部署](https://github.com/tencentyun/wafer/wiki/%E9%95%9C%E5%83%8F%E9%83%A8%E7%BD%B2)。

使用一站式部署分配到的业务服务器，会自动安装 PHP SDK 镜像并自动完成配置，可以直接用于运行小程序的 Demo。使用镜像自行部署需要开发者使用会话服务器镜像搭建会话服务并且完成配置。

更多部署方式对比可以参考[此文档](https://github.com/tencentyun/wafer/wiki#%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F)。

## 内容清单

本镜像包括：

1. CentOS/7.2 操作系统
2. Nginx/1.10
3. PHP/5.6，已安装 MySQL 扩展
4. Wafer 小程序解决方案业务服务器 SDK 和 Demo

## 环境 FAQ

#### Nginx 安装路径和配置文件在哪里？

在 `/etc/nginx` 目录下，其中 PHP Demo 的配置文件是 `/etc/nginx/conf.d/php-weapp-demo.conf`

#### 如何重启 PHP 服务？

执行 `service php-fpm restart`

#### PHP Demo 目录在哪儿？

在 `/data/release/php-weapp-demo`

#### SDK 配置文件在哪儿？

在 `/etc/qcloud/sdk.config`

#### PHP 日志路径在哪儿？如何配置？

默认日志路径在 `/data/release/php-weapp-demo/application/logs`，可以修改 `/data/release/php-weapp-demo/install_qcloud_sdk.php` 里面的 `Conf::setLogPath()` 修改日志路径。

#### 如何更新 SDK 版本？

进入 `/data/release/php-weapp-demo`，然后执行命令 `composer update`