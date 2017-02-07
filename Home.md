# 吉农所
## 接口列表
| 接口名 | 说明 | 备注 |
| :------------ | :------------- | :------------- |
| [提现](http://api.518yin.com/Jnapi/pay/cash) |  |  | 

***
### 提现
***

#### 接口调用请求说明

```
http请求方式：POST
URL：http://api.518yin.com/Jnapi/pay/cash
Remark：p参数传递
```
#### 传入参数

| 参数 | 类型 | 是否必须 | 说明 | 备注 |
| :------------ | :------------- | :------------- | :------------- | :------------ |
| LoginId | String  | 是 | 手机号 |
| SessionId | String  | 是 | 用户标识 |
| Money | string | 是 | 提现金额 |
| HashedPassword | string | 是 | 密码 |
| BindCardId | string | 是 | 绑卡ID |

#### 返回参数

+ 正确

```
{
    "code": "E201",
    "msg": "",
    "result": {
        "WithdrawID": "125"
    }
}
```
##### result返回参数

| 参数 | 类型 | 说明 |
| :------------ | :------------- | :------------- |
| WithdrawID | string | 充值ID |


