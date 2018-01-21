 SoauthServer模块是oidc文档中所描述的op角色，运行此模块时请确保数据库连接正确, SoauthServer模块提供的功能主要有:
* 登录，登录使用RSA非对称加密，前端使用[JSEncrpt](http://travistidwell.com/jsencrypt/)进行数据加密。 js逻辑位于loginback.js中。
* 接收authorization_code请求, 验证rp端参数，根据请求类型选择发放Token还是code。
* 签名access_token(授权token), id_token(认证token), refresh_token(刷新token)。
* 第三方客户端批准。
* 解密token。


测试类
* [AbstractControllerTestNG](https://github.com/zhoujie123/Soauth/blob/master/SoauthServer/src/test/java/com/soauth/server/testcontroller/AbstractControllerTestNG.java) 类为接口(web package下)抽象类,主要通过MockMvc执行请求, 实例化接口
类似于集成测试环境。

* [ValidatorAuthorizationCodeAccessTokenTest](https://github.com/zhoujie123/Soauth/blob/master/SoauthServer/src/test/java/com/soauth/server/ValidatorAuthorizationCodeAccessTokenTest.java)类为模拟一个请求测试授权码模式下的Code和Token生成。

* [TestUserInfo](https://github.com/zhoujie123/Soauth/blob/master/SoauthServer/src/test/java/com/soauth/server/TestUserInfo.java)TestUserInfo 用于测试使用Token获取受保护资源。




SoauthServer客户端运行截图：
![clients_run](https://github.com/zhoujie123/Soauth/blob/master/SoauthServer/src/test/resources/image/clients_show.png)