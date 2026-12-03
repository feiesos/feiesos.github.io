+++
date = '2026-11-18T18:00:54+08:00'
draft = false
title = '主站登录体系和JWT'
+++
# 主站登录体系和JWT
## JWT是什么？
JWT，即JSON Web Token，是一种基于JSON的开放标准，用于在网络应用见安全地传输信息。简单来说，它是一种轻量级的身份认证和授权方案，以JSON格式组织和传输信息。

JWT无状态、自包含，这样的特点让它能轻量地在不同服务之间传递身份校验信息，对分布式系统友好。

## JWT结构/组成
JWT实际上是一个被编码后的字符串，它由三部分组成，每部分使用`.`隔开，这三部分分别是Header、Payload和Signature。

**Header**，头部，主要存储签名算法（比如SHA256等）和令牌类型（一般就是“JWT”）。

例如：
```json
{
    "alg": "HS256",
    "typ": "JWT"
}
```
，对上面的json对象进行Base64编码后，就是JWT的第一部分。

**Payload**，载荷，存放需要传递的声名信息。可以分为三类，已注册声明（比如iss签发者、exp过期时间、iat签发时间等）、公共声明（公开信息，像UserID、Role等）、私有声明（应用内自定义的非公开信息）。

例如：
```json
{
    "sub": "142857",
    "UserID": "Feiesos",
    "Role": "administrator",
    "iat": 1518888888,
    "exp": 1518889999,
}
```
，同样，对这个JSON对象Base64编码后就成了JWT的第二部分。

**注意**：Payload部分默认不加密，所以不能存放敏感信息（比如明文密码）。

**Signature**，用于验证JWT的完整性，确保内容未被篡改。生成签名需要用到编码后的Header和Payload。

比如，使用HS256算法生成签名：
```json
{
    HMACSHA256(
        base64UrlEncode(header) + "." +
        base64UrlEncode(payload),
        secret
    )
}
```

## JWT双Token机制
JWT双Token机制通过使用两种令牌来实现身份认证：
- Access Token，访问令牌：短期有效，主要用于API访问时的身份验证
- Refresh Token，刷新令牌：长期有效，仅用于验证以生成新的Access Token

这种机制解决了单一令牌在安全性和用户体验之间的矛盾————短期有效的Access Token降低了令牌泄露的防线，而长期有效的Refresh Token则避免了用户频繁登录的麻烦。

### JWT双Token机制的安全性
Access Token每次随业务请求传输（容易暴露），得益于其短效特点，即使被窃攻击窗口也十分有限。

Refresh Token则更敏感，虽然暴露频率更低，但由于有效期长，一旦泄露危害是持续性的。

所以，双Token的安全逻辑是：牺牲Token刷新时的复杂性，换取凭证泄露后果的可控性。

### 保证双Token机制安全的有效实践
**对Refresh Token实施轮换与重用检测**
根据*OAuth2.0安全最佳实践*（面向公共客户端）的强制要求：
- Refresh Token每次使用后必须立即作废，签发一个新的；
- 每个Refresh Token被第二次出示时，应视为泄露信号，立即撤销该轮换链上的所有令牌（即强制该会话下线）。

**将Refresh Token存储在安全位置**
- Web端优先存放在配置了HttpOnly、Secure、SameSite的Cookie中；
- 移动端存入系统级安全存储(Android Keystore/iOS Keychain)。

**强制分令牌用途并使用独立密钥**
- 在JWT声明中加入显式的`token_use`(access/refresh)，并在业务接口上强制拒绝任何`token_use`不是`access`的令牌；
- 不要把Access Token和Refresh Token的签名密钥设为同一个，否则一旦Access Token密钥泄露，Refresh Token也将沦陷；

**赋予服务端主动撤销能力**
可以借助服务端存储实现令牌吊销：
- 记录Refresh Token的`jti`(唯一标识)，撤销时将其加入黑名单，并设置与令牌剩余有效期一致的TTL。
- 对于秒级吊销的场景，Access Token也可引入类似的黑名单机制兜底。

**绑定上下文，降低被盗令牌的可用性**
将Refresh Token与设备指纹、IP段、客户端标识等信息绑定。在刷新时校验上下文，异常则拒绝刷新并触发重新认证。这能提高攻击者拿到令牌后的利用门槛。

**设置合理的有效期上限**
Refresh Token必须有绝对过期时间，不能无线续期。这将是最后的兜底。

## x-gateway-web中的JWT
网关的本质是一堆“过滤器”串成的流水线，每个请求都要经过它。

本项目中有两种过滤器，分别是`filters/global/`（全局过滤器，每个请求都经过）和`filters/factorys/request/`（路由级过滤器，挂到具体路由上生效）。

JWT中的校验环节，正是路由级过滤器--TokenVerifyGatewayFilterFactory（Spring Cloud Gateway过滤器工厂，`apply(config)`返回真正的过滤器）。

### JWT签发
TokenServiceImpl#generateToken是本项目中的jwt签发方法，核心步骤如下：
1. 从动态配置里查询渠道
2. 从渠道的扩展配置中获取参数（iss、exp和signKey等）
3. 根据参数签名并设置已注册声明
4. Redis也存一份（过期时间一致，时钟哨兵）

*密钥是根据渠道动态下发的，也就是“一个渠道一个钥匙”。但本质上和minecloud里我写的JWT逻辑差不多，也是参数注入。*

### JWT校验
主站使用Redis额外存放jwt来实现有状态，从而保证令牌可以主动吊销。

代价是每个鉴权请求多一次redis读，且验证过滤器和签发都得用同一个`TOKEN_KEY`前缀。

---
