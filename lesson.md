1. 老师创建课程

- URL: api/create
- 请求方式: POST
- 请求参数:

```json
{
    "name": "", //课程名
}
```

- 响应数据

```json
{
    "code": 0,
    "message": "",
    "data": {"cid": ""}
}
```

2.学生查看课程列表

- URL: api/lesson-list
- 请求方式: GET
- 请求参数:

```json
{
    "keyword": "", //课程搜索关键字，没有则是全部
    "page": 0, //当前页
    "page_size": 20//每页大小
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
                "cid": 1, //课程id
                "lesson_name": "", //课程名称
                "uid": 1, //老师id
                "teacher_name": "", //老师名称
                "is_join": 0, //是否已经加入该课程 0.未加入 1.已加入
            }
        ]
    }
}
```

3. 学生加入课程

- URL: api/join
- 请求方式: POST
- 请求参数:

```json
{
    "cid": 1, //课程id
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

4. 老师/学生查看自己加入/创建的课程

- URL: api/my-lesson
- 请求方式: GET
- 请求参数:

```json
{
    "page": 0, //当前页
    "page_size": 20//每页大小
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
                "cid": 1, //课程id
                "lesson_name": "", //课程名称
                "uid": 1, //老师id
                "teacher_name": "", //老师名称
                "status": 0, //当前是否在签到，0. 未在签到，1.正在签到
            }
        ]
    }
}
```

5. 老师查看加入课程的学生名单

- URL: api/student-list
- 请求方式: GET
- 请求参数:

```json
{
    "cid": "", //课程ID
    "page": 0, //当前页
    "page_size": 20//每页大小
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
                "name": "", //学生名称
                "uid": 0, //学生id
            }
        ]
    }
}
```

6. 老师发起签到/学生签到

- URL: api/start-sign-in
- 请求方式: POST
- 请求参数:

```json
{
    "cid": "", //课程名
    "command": "111", //签到口令
    "latitude": "", //纬度
    "longitude": "" //经度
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

7. 老师结束签到

- URL: api/end-sign-in
- 请求方式: POST
- 请求参数:

```json
{
    "cid": "",
}
```

- 响应数据

```json
{
    "code": 0,
    "message": "",
    "data": {"cid": 1}
}
```

8. 老师查看考勤历史

- URL: api/sign-in-history
- 请求方式: GET
- 请求参数:

```json
{
    "cid": "",
    "page": 0,
    "page_size": 20,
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
                "kid": 1, //考勤记录id
                "name": "", //课程名
                "start_time": "2020-04-11 18:00", //考勤开始时间
                "end_time": "2020-04-11 19:00" //考勤结束时间
            }
        ]
    }
}
```

9. 老师查看每次考勤的具体情况

- URL: api/sign-in-detail
- 请求方式: GET
- 请求参数:

```json
{
    "kid": "",
    "page": 0,
    "page_size": 20,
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
                "uid": "s12121", //学生id
                "name": "", //学生姓名
                "distance": 111, //距离
                "status": 0, //签到状态 0.未签到 1.已签到 2.失败
            }
        ]
    }
}
```

10. 查看课程的签到状态

- URL: api/sign-in-status
- 请求方式: GET
- 请求参数:

```json
{
    "cid": ""
}
```

- 响应数据

```json
{
    "code": 0,
    "message": "",
    "data": {"status": 1} //0.未签到 1.正在签到
}
```

11.删除课程

- URL: api/delete
- 请求方式: POST
- 请求参数:

```json
{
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

12.删除学生

- URL: api/delete-student
- 请求方式: POST
- 请求参数:

```json
{
    "cid": "",
    "uid": ""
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

13.随机点名

- URL: api/roll-call
- 请求方式: GET
- 请求参数:

```json
{
    "cid": "",
    "num": 10, //点名数量
}
```

- 响应数据

```json
{
    "code": 0,
    "message": "",
    "data": {
        "list": [
            {
                "uid": "",
                "name": ""
            }
        ]
    }
}
```

14. 课堂答疑状态

- URL: api/qa-status
- 请求方式: GET
- 请求参数:

```json
{
    "cid": "",
}
```

- 响应数据

```json
{
    "code": 0,
    "message": "",
    "data": {"status": 0} //0.未答疑 1.正在答疑
}
```

15. 开始答疑

- URL: api/start-qa
- 请求方式: POST
- 请求参数:

```json
{
    "cid": "",
}
```

```json
{
    "code": 0,
    "message": "",
    "data": []
}
```

16.结束答疑

- URL: api/end-qa
- 请求方式: POST
- 请求参数:

```json
{
    "cid": "",
}
```

```json
{
    "code": 0,
    "message": "",
    "data": []
}
```

17. 问题列表

- URL: api/question-list
- 请求方式: GET
- 请求参数:

```json
{
    "cid": "",
    "page": 0,
    "page_size": 20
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
                "uid": "s12121", //学生id
                "name": "", //学生姓名
                "question": "" //问题描述
            }
        ]
    }
}
```

18.学生提问

- URL:api/ask-question
- 请求方式 POST
- 请求参数

```json
{
    "cid": "",
    "question": ""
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