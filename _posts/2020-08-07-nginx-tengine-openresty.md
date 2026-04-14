---
layout: post
title:  "实现 nginx、tengine 和 openresty 的应用资产识别"
date:   2020-08-07 14:42:06
category: Study
tags: regex
excerpt: 
comments: true
---
* content
{:toc} 
通过正则实现 nginx、tengine 和 openresty 的应用资产识别

## 理论
#### Github源码
[nginx](https://github.com/nginx/nginx)    [tengine](https://github.com/alibaba/tengine)    [openresty](https://github.com/openresty/openresty)

[docker-openresty](https://github.com/openresty/docker-openresty) [docker-tengine](https://www.jianshu.com/p/4d00e72c4117)





#### 官网
[Nginx](https://nginx.org/en/)    [tengine](http://tengine.taobao.org/)    [openresty](https://openresty.org/cn/)

#### Docker
| Name     | Docker image       |
| -------- | --------           |
| Nginx    | Nginix             |
| tengine  | axizdkr/tengine    |
| openresty| openresty/openresty|

#### 关系

Tengine 继承 ***Nginx-1.17.3*** 的所有特性

#### 识别
nginx -v
nginx version: nginx/1.19.1

Tengine version: Tengine/2.3.2
nginx version: nginx/1.17.3

nginx version: openresty/1.17.8.2
## 代码实现
正则
```regex
^nginx version: nginx\\/([\\d.]+)
Tengine version: Tengine\\/([\\d.]+)\nnginx version: nginx\\/1\\.17\\.3
nginx version: openresty\\/([\\d.]+)
```
