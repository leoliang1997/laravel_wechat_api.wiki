1. 注册

- URL: api/register
- 请求方式: POST
- 请求参数:

```json
{
    "code": "sdfsdf", //调wx.login()获取的参数
    "name": "xxxx", //姓名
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

2. 登录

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

3. 查看用户信息(方便测试)

- URL: api/info
- 请求方式: GET
- 请求参数:

```json
{
    "token": "sdfsdf", //上面获得的access_token,可以放在header里或者放在查询参数里，建议放在header里
}
```

- 响应数据

```json
{
    "code": 0, //0表示成功，其他表示失败
    "message": "", //错误信息
    "data": {
        "id": 11,
        "name": "小梁测试",
        "email": null,
        "email_verified_at": null,
        "created_at": "2020-04-06 14:02:09",
        "updated_at": "2020-04-06 14:02:09",
        "identity": 1
    }
}
```