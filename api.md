1.注册

- URL: api/register
- 请求方式: POST
- 请求参数:

```json
{
    "code": "sdfsdf", //调wx.login()获取的参数
    "uid": 12345, //学号
    "username": "xxxx", //姓名
    "identity": 0, //0.学生 1.老师
}
```

- 响应数据

```json
{
    "code": 0, //0表示成功，其他表示失败
    "message": "", //错误信息
    "data": {
        "access_token": "", //身份票据，发起其他请求时带上这个
        "token_type": "Bearer",
        "expires_in": "", //过期时间
    }
}
```

2.登录

- URL: api/login
- 请求方式: POST
- 请求参数:

```json
{
    "code": "sdfsdf", //调wx.login()获取的参数
}
```

- 响应数据

```json
{
    "code": 0, //0表示成功，其他表示失败
    "message": "", //错误信息
    "data": {
        "access_token": "", //身份票据，发起其他请求时带上这个
        "token_type": "Bearer",
        "expires_in": "", //过期时间
    }
}
```