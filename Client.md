_客户端模块充当oidc文档中的rp角色,运行客户端时，请确保SoauthServer已经开启，端口配置正确._

### 客户端作用
  * 负责组装参数向op发起token请求
  * 验证op端jwt签名
  * 验证一些必要的参数
  * 获取jwks接口的公钥
  * 加密token

### 客户端重要类讲解
> com.soauth.api.client.openid.connect.validator.AbstractValidator
  AbstractValidator类在Authorization code模式中负责使用HttpClient工具请求Token, 验证Token签名，加密Token.
 






