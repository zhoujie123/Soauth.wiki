 SoauthServer模块是oidc文档中所描述的op角色，运行此模块时请确保数据库连接正确, SoauthServer模块提供的功能主要有:
* 登录，登录使用RSA非对称加密，前端使用[JSEncrpt](http://travistidwell.com/jsencrypt/)进行数据加密。 js逻辑位于loginback.js中。
