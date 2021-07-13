欢迎来到 go-mobileqq-api wiki！[[English](https://github.com/elap5e/go-mobileqq-api/wiki)]

## MobileQQ Bot API

Bot API 是一个基于 HTTP 的接口，帮助开发人员构建以 MobileQQ 非官方客户端为基础的机器人。
我们会努力兼容为开发者精心设计的 [Telegram Bot API](https://core.telegram.org/bots/api)。

详情请参考 [MobileQQ Bot API wiki](https://github.com/elap5e/go-mobileqq-api/wiki/MobileQQ-Bot-API)。

## MobileQQ Client API

你可以通过以下命令将 Client API 添加到你的项目中来构建你专属的机器人。

```shell
go get -u github.com/elap5e/go-mobileqq-api
```

Client API 文档可在 [pkg.go.dev](https://pkg.go.dev/github.com/elap5e/go-mobileqq-api) 获得。
同时你也可以参考 [MobileQQ Client API wiki](https://github.com/elap5e/go-mobileqq-api/wiki/MobileQQ-Client-API)。

## Features

### 账户

1. 更新登陆状态

### 认证

1. 滑块验证（点击本地链接，滑动滑块即可完成验证）
2. 图像验证（已经与 iTerm2 集成）
3. 短信验证（支持刷新短信验证码）
4. 密码以及无密码登陆
5. 自动处理认证请求
6. 自动处理设备注册
7. 上传图像/照片（支持 HTTP 代理）

### 消息

1. 删除消息（撤回消息暂未实现）
2. 获取消息
3. 发送消息
4. 处理在线推送消息
5. 处理推送消息
6. 处理推送已读（未完全实现）

## Packages

### 加密

1. ECDH 密钥交换
2. TEA 加密/解密

### 编码

1. JCE Marshal/Unmarshal
2. Markdown 语法（包括表情包处理，未完全实现）
3. OICQ Marshal/Unmarshal
4. UNI Marshal/Unmarshal

### RPC

1. Codec 接口
2. 心跳包
3. 推送消息
4. TCP 连接测试
5. 上传 Highway

### 其他

1. Bytes（未完全实现）
2. Protobuf（未完全实现）
3. TLVs（未完全实现）

## TODO

> 咕咕咕

1. 完全支持 `Markdown` 消息（Release `v0.1.0-alpha`）
2. 多用户登录（Release `v0.1.0-alpha`）
3. 使用本地数据库缓存（Release `v0.1.0`）
4. 支持更多的协议（Release `v0.1.0`）
5. 兼容 `Telegram Bot API`（正在进行中）
