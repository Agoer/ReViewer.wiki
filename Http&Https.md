### 1. 定义
HTTP: 超文本传输协议（Htpertext Transfer Protocol）.用于 在 Clint 与 Server 之间交换信息。
HTTPS: 安全的超文本传输协议 （Secure Hypertext Transfer Protocol）。在原来 HTTP 的基础上，使用安全套接字层（SSL） 进行信息交换。是一种使用 TLS/SSL 加密的 HTTP 协议。
TLS/SSL 安全传输层协议 （Transport Layer Security）。是介于 TCP 和 HTTP 之间的一层安全协议，不影响原有的 TCP 协议和 HTTP 协议。

> 图解如下

![](http://images.lusongsong.com/zb_users/upload/2017/10/201710243082_489.jpg)

### 2. 区别
HTTP协议采用明文传输信息，存在信息窃听、信息篡改和信息劫持的风险，而协议 TLS/SSL 具有身份验证、信息加密和完整性校验的功能，可以避免此类问题。

### 3. 原理
> HTTPS 协议的主要功能基本都依赖于 TLS/SSL 协议，本节分析安全协议的实现原理。

TLS/SSL 的功能实现主要依赖于三类基本算法：散列函数 Hash、对称加密和非对称加密，其利用非对称加密实现身份认证和密钥协商，对称加密算法采用协商的密钥对数据加密，基于散列函数验证信息的完整性。
![](http://images.lusongsong.com/zb_users/upload/2017/10/201710246469_344.jpg)
