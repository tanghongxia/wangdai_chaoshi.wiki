###请求方式
用户添加接口
post
###接口地址
agent-api.a.com/users-add 
请求参数说明：
 
| 参数 |是否必须 |注释|
|------|------|------|
|username  | 是  | 账号 |
|password  | 是  | 密码|
| confirm_password  | 是  | 确认密码 |
| nickname  | 是  | 名称 |
| parking  | 是  | 补货设定 |
| enabled  | 是  | 状态|
| amount  | 是  | 信用额度|
| identity  | 是  | 身份|
|is_allow_multiple_bets  | 是  | 是否允许倍数投注|
| a_retreat  | 是  | 退水设定|
| proportion  | 是  | 分公司及下级占成权限总和|
| report_detailed_type  | 是  | 查看报表明细状态|
| report_summary_type  | 是  | 查看报表汇总状态|

调用例子：
测试环境路径：http://xxx.xxxx.com/rest/v1/serverPwd/add
参数：
```json
{
    'success':true
}
```
错误返回结果：
```json
{
    "message": "The given data was invalid.",
    "errors": {
        "amount": [
            "amount 必須是一個整數。"
        ]
    }
}
```
