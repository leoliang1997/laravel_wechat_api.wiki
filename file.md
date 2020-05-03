1. 文件列表

- URL: api/file-list
- 请求方式: GET
- 请求参数:

```json
{
    "cid": "",
    "page": 1, //分页
    "page_size": 100
}
```

- 响应数据

```json
{
    "code": 0,
    "message": "",
    "data": {
        "page": {
            "page": 0,
            "page_size": 20,
            "page_count": 2, //共有多少页
            "total_count": 100 //共有多少条记录
        },
        "list": [
            {
                "file_name": 1, //课程id
                "created_at": "2020-04-22", //上传时间
                "uploaded_by": "", //上传者
                "download_url": "" //下载链接
            }
        ]
    }
}
```

2. 上传文件

- URL: api/upload
- 请求方式: POST
- 请求参数:

```json
{
    "file_name": "", //上传的文件名称
    "cid": ""
}
```

- 响应数据

```json
{
    "code": 0,
    "message": "",
    "data": []
}
```