# 文件上传接口

### 上传
* post方式：`/api/upload`
* 上传的字段必须是`attachment`,附件的意思

### 参数说明
```
{
"code": 200,
    "data": {
        "pic_src": "http://www.coding-show.com/upload/2017/1/19/148479803862522d3c23e7324bc25.jpg"
    }
}
```
* `code`表示状态
* `data`是返回的数据
* `pic_src`是文件的路径
