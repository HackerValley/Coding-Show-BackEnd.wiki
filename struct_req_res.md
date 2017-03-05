# 接口数据结构定义

## 响应结构

```json
{
    "status" : Number,//0表示成功
    "msg" : String,//失败时返回
    "data" : Object//成功时返回
}
```

## 分页请求公共参数

- page_size 分页大小
- page_num 当前页码数

## 分页响应数据结构

分页请求成功后返回如下结构：

```json
{
    status:0,
    data : {
        page_num:Number,
        page_size:Number,
        record_total:Number,//一共有多少记录符合当前查询条件
        page_total:Number,//这些记录一共能分多少页
        list:Array,//记录数组
        option:Object//其他一些配置项
    }
}