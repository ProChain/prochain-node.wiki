# ProChain支付接口文档

时间：201912 版本：V0.4

**一、服务目的**

打通数字货币支付场景，为需求方提供数字货币支付接口。

[^_^]:流程如下：

[^_^]:![ProPay](https://static.chain.pro/website/propay.png)

**二、业务申请**

商户事先开通**AppCode(app_code)**和对应的**SecretKey(secret)**，声明需要调用的URL PATH或Body，方可调用相应接口。
加密算法采用RSA2。

ProChain公链Decimal为15

签名（**sign**）生成方式为：

- 排序

将除sign之外的非空参数，按照名称的字典序进行排序，最后加上Secret

- GET方式: 将上述字符串做MD5并转小写，如 Secret为：7a86n391ADce

```
URL参数为app_code=demo&biz_content={"aa":11,"bb":22}&method=propay.pay&timestamp=1546416695000

得到sign为：MD5(‘demo{"aa":11,"bb":22}propay.pay15464166950007a86n391ADce’) = b76fe80a8e482b2bcd1cfae83f498d21

最后访问参数为：biz_content={"aa":11,"bb":22}&method=propay.pay&sign=b76fe80a8e482b2bcd1cfae83f498d21&app_code=demo&timestamp=1546416695000
```

- POST方式:

```json
{
"app_code":"demo",
"method":"propay.pay",
"timestamp":1546416695000,
"biz_content":"{\"aa\":11,\"bb\":22}"
}
```

加密过程,将除sign之外的参数，按照名称的字典序进行排序，最后加上Secret。

MD5(‘demo{"aa":11,"bb":22}propay.pay15464166950007a86n391ADce’) = b76fe80a8e482b2bcd1cfae83f498d21

```json
{
"app_code":"demo",
"biz_content":"{\"aa\":11,\"bb\":22}",
"method":"propay.pay",
"sign":"b76fe80a8e482b2bcd1cfae83f498d21",
"timestamp":1546416695000
}
```

**三、调用方式**

数据服务接口均采用https连接，以GET/POST的方式进行调用，各调用参数使用UTF-8编码，响应数据均为JSON格式。

超时时间：建议设置为10-30秒

[^_^]:测试地址：http://192.144.158.245/pay/openapi/gateway

生产地址：https://block.chain.pro/pay/openapi/gateway

**IP白名单：建议双方开通IP白名单** <span id="des"></span>

返回结果状态及含义：

code=10000：调用成功有数据

code=20000：服务不可用

code=20001：授权权限不足

code=40001：缺少必选参数

code=40002：非法的参数

code=40004：业务处理失败

code=40006：用户身份认证错误（签名不对）

**四、ProPay提供的接口**

公共请求参数

| 参数名称       | 参数类型 | 是否必选 |最大长度| 参数描述                                                     |
| -------------- | -------- | -------- | ---------|---------------------------------------------- |
| app_code    | String   | 是     | 16 | ProPay分配给开发者用code                                                      |
| method             | String   | 是   |  100  | 接口名称                         |
| timestamp         | Long   | 是   |  13  | 请求发起四件戳（ms)                         |
| biz_content         | String   | 是 |   json    | 请求参数                      |
| sign         | String   | 是 |   32    | 签名                      |

公共响应参数

| 参数名称 | 参数类型 | 是否必选 | 参数描述 |
| -------- | -------- | -------- | -------- |
| code   | Long       | 是       | 状态     |
| msg  | String   | 是       | 消息     |
| err  | String   | 否 |异常明细             |
| biz_content  | String   | 是 |响应参数             |
| timestamp | Long | 是 |时间戳 
| sign  | String   | 是 |签名             |



**1 转账接口**

商户通过接口给用户转账

接口调用方：商户

接口名称：method=propay.transfer

方法：HTTP POST

接口输入参数：

| 参数名称       | 参数类型 | 是否必选 | 最大长度|参数描述                                                     |
| -------------- | -------- | -------- | -----|-------------------------------------- |
| order_id    | String   | 是      | 36 | 订单号                                                      |
| to_did    | String   | 是    | 42  | 接收账户                                                      |
| amount         | String   | 是     | 25 | 金额Decimal为15, 1PRA传参1000000000000000
| memo           | String   | 否    |   | 附言

```json
{"app_code":"demo",
"biz_content":"{\"order_id\":\"100029\",\"to_did\":\"did:pra:LsbTGSzqn1FtmTQTUwRxh7gUCZBSVev7cL\",\"amount\":\"10000000000000000\",\"memo\":\"幸运大转盘\"}",
"method":"propay.transfer",
"timestamp":"1546416695000",
"sign":"1ab6f82f5b0384f64695f3cd04cb38c6"}
```


biz_content:

| 参数名称    | 参数类型 | 是否必选 | 最大长度 | 参数描述 ｜
| ----------- | -------- | -------- | ------ | -------------------------------- |
| trade_no | String   | 是    |36   | 订单id，商户经订单查询接口获取结果 |

**五、商户提供的接口**

公共请求参数

| 参数名称       | 参数类型 | 是否必选 |最大长度| 参数描述                                                     |
| -------------- | -------- | -------- | ---------|---------------------------------------------- |
| app_code    | String   | 是     | 16 | ProPay分配给开发者用code                                                      |
| method             | String   | 是   |  100  | 接口名称                         |
| timestamp         | Long   | 是   |  13  | 请求发起四件戳（ms)                         |
| biz_content         | String   | 是 |   json    | 请求参数                      |
| sign         | String   | 是 |   32    | 签名                      |


**1 转账结果回调接口**

接口调用方：商户

接口名称：method=propay.transfer

方法：HTTP POST

接口输入参数：

| 参数名称       | 参数类型 | 是否必选 | 最大长度| 参数描述                                                     |
| -------------- | -------- | -------- | -----|----------------------------------------------- |
| order_id    | String   | 是    |  36 | 商家订单Id                                                      |
| trade_no    | String   | 是    |  36 |   订单Id                                                    |
| trx_id         | String   | 是 |  66    | 链上交易id                     |
| status | boolean   | 是   |  1  | 交易结果 |

返回结果：

biz_content:

| 参数名称    | 参数类型 | 是否必选 | 最大长度|参数描述                           |
| ----------- | -------- | -------- | --|-------------------------------- |
| success | boolean   | 是   |1   | true/false |

**六、ProPay网关异常处理**

http-status通信正常均返回200, 未捕获的异常会返回40*,50*等未知异常
通信成功,code=10000时,业务处理成功,其他均为失败.[点击查看编码](#des)

```json
{
"code": 40004,
"msg": "业务处理失败",
"sub_msg": "订单号123456789已存在，不能重复执行"
}

{
"code": 40006,
"msg": "API Code未授权或签名不正确",
"sub_msg": ""
}
```

