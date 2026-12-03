+++
date = '2026-11-19T20:00:00+08:00'
draft = false
title = 'OAuth 2.0的授权模式与具体流程'
+++
# OAuth 2.0的授权模式与具体流程

## OAuth是什么？
OAuth 2.0是一个开放的**授权**协议，解决的问题很简单：如何让第三方应用在**不接触用户密码**的前提下，获得访问用户资源的有限权限。

比如"用GitHub账号登录某个网站""授权某个小程序读取你的网盘文件"，背后都是OAuth。

核心思想：**用短期、有范围限制的Access Token代替用户密码。**

**注意**：OAuth 2.0本身只管"授权"（允许A访问我的资源），不管"认证"（我是谁）。认证需要OIDC，文末会提到。

## 四个角色
- **Resource Owner，资源所有者**：用户本人
- **Client，客户端**：想访问用户资源的第三方应用
- **Authorization Server，授权服务器**：认证用户、征得同意、颁发令牌
- **Resource Server，资源服务器**：存放资源的API服务

授权服务器和资源服务器可以是同一个系统，也可以拆开（比如网关统一验令牌，后面挂一堆资源服务）。

## 授权码模式（Authorization Code）
最完整、最安全的模式，适用于**有后端的Web应用**。它的关键设计是：先拿一个临时的**授权码code**，再由后端用code去换token。

流程如下：

1. 客户端把用户重定向到授权服务器：
```
GET /authorize?response_type=code&client_id=xxx
    &redirect_uri=https://app.com/callback&scope=read&state=随机串
```
2. 用户在授权服务器登录，并同意授权。
3. 授权服务器重定向回`redirect_uri`，携带`code`和`state`：
```
https://app.com/callback?code=abc123&state=随机串
```
4. 客户端先校验`state`（防CSRF），再**在后端**用code换令牌：
```
POST /token
grant_type=authorization_code&code=abc123
&redirect_uri=...&client_id=xxx&client_secret=yyy
```
5. 授权服务器返回`access_token`（通常还有`refresh_token`）。
6. 客户端携带令牌访问资源：`Authorization: Bearer <token>`。

### 为什么这样设计更安全
- token不经过浏览器地址栏，只走后端通道；
- code是一次性的、生命周期很短；
- 换token需要`client_secret`，只有真正的客户端后端才持有。

### 两个容易忽略的参数
- **`state`**：客户端生成的随机串，回调时必须原样校验，用来防止CSRF（攻击者把自己的授权结果塞给你）。
- **`redirect_uri`**：授权服务器必须与注册时的地址**精确匹配**，否则授权码可能被重定向到攻击者的地址。

## 授权码 + PKCE
授权码模式依赖`client_secret`，但SPA、移动App、桌面应用**没法保密**这个密钥（代码和安装包都在用户手里）。PKCE（Proof Key for Code Exchange）就是为此而生，现在推荐**所有客户端**都使用。

在授权码模式基础上多做三件事：

1. 客户端生成随机的`code_verifier`，计算：
```
code_challenge = BASE64URL(SHA256(code_verifier))
```
2. 授权请求时带上`code_challenge`和`code_challenge_method=S256`；
3. 换token时带上原始的`code_verifier`，授权服务器重新计算哈希并比对，一致才发token。

这样即使授权码被截获（比如手机上恶意App劫持了回调），攻击者没有`code_verifier`，也换不到token。

*思路上有点像"先交一个哈希承诺，后面再揭晓原文"，和之前学过的一些密码学承诺机制很像。*

## 简化模式（Implicit，不推荐）
早期为纯前端应用设计：跳过授权码，授权服务器**直接在URL fragment中返回Access Token**：
```
https://app.com/callback#access_token=xxx&token_type=bearer
```

问题很明显：token暴露在浏览器历史、Referer和页面脚本中，没有客户端认证，也无法安全地刷新。OAuth 2.1 已将其移除，**应改用授权码 + PKCE**。

## 密码模式（Resource Owner Password Credentials，不推荐）
用户直接把用户名密码交给客户端，客户端拿去换token：
```
POST /token
grant_type=password&username=u&password=p&client_id=xxx
```

这违背了OAuth "不让第三方接触密码"的初衷，也无法支持多因素认证。只适合**高度信任的自家应用**或遗留系统迁移。OAuth 2.1 同样已移除。

## 客户端凭证模式（Client Credentials）
适用于**服务对服务**的调用，没有用户参与，客户端代表**自己**访问资源。
```
POST /token
grant_type=client_credentials&client_id=xxx&client_secret=yyy&scope=...
```

授权服务器验证客户端身份后直接返回Access Token，一般没有Refresh Token（过期了重新申请就行）。典型场景：微服务之间调用、定时任务、后台批处理。

## 设备码模式（Device Code）
适用于**输入受限的设备**：智能电视、命令行工具、IoT设备。比如`gh auth login`就是这个流程。

1. 设备请求`/device/code`，拿到`device_code`、`user_code`和`verification_uri`；
2. 设备展示提示："请在手机或电脑访问xxx.com/device，输入`ABCD-1234`"；
3. 用户在另一台设备上打开地址，输入`user_code`并授权；
4. 设备同时**轮询**`/token`（携带`device_code`），直到用户授权完成，拿到Access Token。

输入工作转移到了有键盘、有浏览器的设备上，而设备自身只负责轮询。

## 刷新令牌（Refresh Token）
严格来说不是授权模式，而是**续期机制**。Access Token过期后：
```
POST /token
grant_type=refresh_token&refresh_token=zzz&client_id=xxx
```

获得新的Access Token（授权服务器也可能同时轮换出新的Refresh Token）。这样Access Token可以设得很短，降低泄露风险，又不用让用户反复登录。

*这和上一篇讲的JWT双Token机制是同一个思路，包括Refresh Token的轮换与重用检测，OAuth安全最佳实践里也有同样的要求。*

## 如何选择
| 场景 | 推荐模式 |
|---|---|
| 有后端的Web应用 | 授权码 |
| SPA / 移动App / 桌面应用 | 授权码 + PKCE |
| 服务间调用，无用户参与 | 客户端凭证 |
| 电视、CLI、IoT | 设备码 |
| 自家老系统迁移 | 密码模式（尽量避免） |
| 任何新项目 | **不要用简化模式** |

## OAuth与OIDC
OAuth 2.0 回答的是"你能访问什么"，不回答"你是谁"。如果直接拿Access Token当作登录凭证，会引发各种身份混淆问题。

**OpenID Connect（OIDC）**在OAuth 2.0 之上补了认证这一层：
- 授权请求中`scope`带上`openid`；
- 授权服务器额外返回一个 **ID Token**（JWT格式），里面包含用户身份信息（`sub`、`iss`、`aud`、`exp`等）；
- 提供`/userinfo`端点获取用户详情。

我们平时说的"第三方登录"，本质上是 **OAuth 2.0 授权码流程 + OIDC**。

## 小结
- OAuth的本质是**用受限令牌代替密码**；
- 有用户参与：授权码（SPA/移动端加PKCE）；没有用户：客户端凭证；输入受限：设备码；
- 简化模式和密码模式已被淘汰，别再用；
- Access Token要短命，配合Refresh Token续期，并做好轮换；
- 要做"登录"，用OIDC，别只靠OAuth。

---
