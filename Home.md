# java编写对比测试接口

 场景一：compare_type=1
>
>  根据file里面的aid&uid请求两个url， 比较两个url返回的json内容中的各Feature值
>

 

 场景二：compare_type=2

> 根据file里面的aid&uid请求new_url，比较url返回的json内容中的Feature值和文件中是否相同

### 输入：

```
{
      "file_name": "data.csv",
      "old_request":{
            "type":"POST",
            "body":"",
            "url": "http://baidu.com?aid=${aid}&uid=${uid}"
            },
      "new_request":{
            "type":"GET",
            "body":"",
            "url": "http://baidu.com?aid=${aid}&uid=${uid}"
            },
      "compare_type":1,
      "compare_scope":"100,200"
    }
```
参数说明：

| 参数名           | -                            |
| ------------- | ---------------------------- |
| filename      | 文件名，已经在服务本地                  |
| request_url   | url中${}中的值需要在file中获取         |
| compare_type  | 对比方式                         |
| compare_scope | 100，200 代表从文件中的100行到200行进行对比 |

data.csv  格式

| aid       | uid     | Feature1 | Feature2 | Feature3 |
| --------- | ------- | -------- | -------- | -------- |
| 387658974 | 3453453 | 32       | true     | 深圳       |
| 97629087  | 246356  | 767      | true     | 浙江       |

new_request、old_request返回 格式：

```
{
  "code": 0,
  "data": {
    "Feature1": 20,
    "Feature2": false,
    "Feature3": "杭州"
  },
  "error": null,
  "extMsg": {
    "costTime": 657
  },
  "success": true
}
```

### 输出

```
    {
      "code":0,
      "data":{
            "information":{
                "file_name": "data.csv",
                "old_request":{
                "type":"POST",
                "body":"",
                "url": "http://baidu.com?aid=${aid}&uid=${uid}"
                },
                "new_request":{
                "type":"GET",
                "body":"",
                "url": "http://baidu.com?aid=${aid}&uid=${uid}"
                },
                "compare_type": 1
                "compare_scope":"100,200"
                },
               "create_time":"2017-12-15 13:20:34"
            },
            "statistics":{
                "percentage":"70%",
                "Feature1":{
                    "avg_time":12.3,
                    "excuted":2000,
                    "failed":14
                },
                "Feature2":{
                    "avg_time":12.3,
                    "excuted":100,
                    "failed":1
                }
            },
             "failed_cases":{
              "Feature1":[
                "2017-12-15 13:20:34 1.43(新))!=1.53(老)||http://3333.com?aid=3434,http://5555.com?aid=3434",
                "2017-12-15 13:23:34 1.43(新))!=1.53(老)||http://3333.com?aid=3434,http://5555.com?aid=3434",
                "2017-12-15 13:24:34 request timeout||http://3333.com?aid=3434",
                "2017-12-15 13:24:34 code=502||http://3333.com?aid=3434",
                "2017-12-15 13:24:34 request failed||http://3333.com?aid=3434"
              ]
            }
      }
    }
```

