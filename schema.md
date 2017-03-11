# 实体定义

## 用户数据实体
```
user_model {
  _id: Schema.Types.ObjectId, //id
  username: String, //用户名
  nickname: String, //昵称  第三方登录时，存储第三方用户的昵称
  passwd: String, //密码
  level: Number, //用户等级
  telephone: String, //用户电话
  email: String, //用户邮箱
  skill: Array, //技能
  access_token: String, //第三方token
  expire_time: String, //token的失效时间
  sns_type: Number, //第三方用户类型 微信 qq。。。 
  avatar: String, //头像 
  create_time: Date, //创建时间
  last_login_time: Date //最后登录时间
}
```

## 项目数据实体

```
project_model {
  _id: Schema.Types.ObjectId, //id
  uid: String, //上传的用户 id
  project_name: String, //项目名称
  description: String, //一句话描述
  detail: String, //简介
  imagePath: Array, //项目图片 字符串数组
  project_link: String, //链接
  developers: [{_id: Schema.Types.ObjectId, avator: String, nickname: String}],//开发者
  star_count: { type: Number, default: 0 },//开发者人数
  star_count: Number, //点赞数
  star_users: [{_id: Schema.Types.ObjectId, avator: String, nickname: String}], //点赞用户 存储用户id
  status: Number, //可用/禁用
  create_time: Date, //创建时间
  mod_time: Date //最后修改时间
}
```
## 开发者数据实体
```
developer_model {
  _id: Schema.Types.ObjectId, //id
  uid: Schema.Types.ObjectId, // 用户id
  avator: String,
  nickname: String
  pid: Schema.Types.ObjectId, // 参与项目id
  dev_skills: {type:[Number],default:[]}, // 开发技术栈
  create_time: Date //申请时间
}
```
## 留言板数据实体 
```
comment_model {
  _id: Schema.Types.ObjectId,
  user: { _id: Schema.Types.ObjectId, avator: String, nickname: String },
  pid: String, // 项目id
  content: String, // 评论内容
  comment_time: Date //评论时间
}
```