##基础
###请求方式
post
###接口地址
agent-api.a.com/users-add
 
##服务器相关接口

 
请求参数说明：
 
| 参数 |是否毕传 |注释|
|------|------|
|ip  | ip  | 服务器的管理网IP |
调用例子：
测试环境路径：http://xxx.xxxx.com/rest/v1/serverPwd/add
参数：
```json
{
    ip:"192.168.66.1"
}
```
返回结果：
```json
{
    "code": 0,
    "info": "[rest] 添加设备密码成功"
}
```

————————————————
版权声明：本文为CSDN博主「李_亿」的原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/Xingshuai0711/article/details/89708174
