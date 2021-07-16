# 支付平台接口文档
## 请求说明
### 必须参数说明
> 如无特殊说明, 接口必须传入以下参数

|key|值类型|说明|是否参与签名计算|
|:--|:--|:--|:--|
|sign|字符串|所有参数依照规则的计算结果|否|
|key|字符串|在支付平台生成的 API KEY|是|
|nonce|字符串|随机字符串, 需要保证短时间(10秒)内唯一, 重复nonce的请求会被拒绝|是|

### 签名计算规则
1. 将所有参数的key按照ASCII码从小到大排序
2. 参数值为空不参与签名
4. sign参数不参与签名
5. 将排序后的参与签名的参数key与value使用URL键值对的格式**(key1=value1&key2=value2)**组成字符串 得到 strA
6. strA 拼接上 security  **(在平台生成的 API SECURITY)** `strA + "&security=" + security` 得到 strB
7. 计算 strB 的 SHA256 **(使用 HmacSHA256)** 值并转为16进制, 得到签名

### 示例-JAVA
1. 引入依赖
```xml
<dependency>
    <groupId>live.lingting</groupId>
    <artifactId>payment-sdk</artifactId>
    <version>0.0.2-SNAPSHOT</version>
</dependency>
```
2. 签名 
```java
import live.lingting.sdk.util.MixUtils;
@SneakyThrows
String sign(String security, Map<String, Object> params) {
    return MixUtils.sign(security, params)
}
```

## 返回值说明
1. 所有接口返回值都是 json
2. 所有接口的返回值结构一致

> 示例

```json
{
    "code": int,
    "data": object,
    "message": string
}
```

> 说明

|key|值类型|说明|
|:--|:--|:--|
|code|纯数字|此次请求状态, 200 表示成功, 其他表示失败!|
|message|字符串|如果 `code` 值为 `200` , 则本值为 `Success`, 否则表示此次请求失败原因|
|data|对象|接口返回数据, 具体内容视接口而定, 可能是 对象, 数组, null|

## 参数说明
### 通用参数说明

|key|值类型|说明|
|:--|:--|---|
|projectTradeNo|字符串|项目交易号, 请在项目内部保证唯一; 注: 长度限制在50位以内|
|tradeNo|字符串|支付平台交易号, 下单后获取|
|notifyUrl|http地址|回调通知地址, 请保证外网可访问; 注: 长度限制在200以内|
|amount|字符串|金额, 单位依据支付货币确定, 具体参照下表. 注: 返回值中的amount字段与参数中的amount单位一致; 注: 小数保留4位, 小数点前请不要超过21位|

---
### `amount` [金额] 使用单位
|支付货币|单位|
|:--|:--|
|CNY| 元|

---
### `thirdPart` [第三方]
|第三方| 说明|
|:--|:--|
|WX|微信支付|
|ALI|支付宝支付|

---
### `mode` [支付模式]
|支付模式|说明|
|:--|:--|
|QR|二维码支付|
|TRANSFER|扫码转账|

## 虚拟货币充值使用流程
```sequence
用户->服务端: 申请虚拟货币充值
服务端->支付平台: 预下单请求
支付平台-->服务端: 返回 收款地址,交易号,过期时间
服务端->用户: 展示收款地址
支付平台-->>服务端: 在过期时间之前未提交hash,会收到充值失败回调
用户->服务端: 提交Hash(TxId)
服务端->支付平台: 提交hash请求
支付平台-->>服务端: 回调充值结果
服务端->用户: 根据充值结果修改用户数据
```

## 虚拟货币请求接口
1. 返回结果均为实际返回结构中 data 的值
2. 如无特殊说明, 接口请求参数使用json传递

---
### 预下单
#### 请求地址
`pay/virtual`

#### 请求方式
`POST`
#### 请求参数
|key|值类型|可选/必选|示例|说明|
|:--|:--|---|---|---|
|notifyUrl|http地址|必选|http://www.baidu.com |回调通知地址|
|projectTradeNo|字符串|必选|a1231|项目交易号|
|contract|字符串|必选|USDT|合约, 仅支持 `USDT`|
|chain|字符串|必选|OMNI|链, 仅支持 `OMNI` `ETH` `TRC`|
#### 返回结果

> 返回结果示例

```json
{
	"address": "收款地址",
	"tradeNo": "交易号",
	"expireTime": "过期时间, 如果在过期时间内未提交Hash, 则此次支付为失败, 会收到失败回调, 且不可重试",
}
```

#### 代码示例-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixVirtualPayResponse mixVirtualPayResponse = mixPay.virtualPay("项目交易号", SdkContract.USDT,
				Chain.OMNI);
}
```

---
### 提交hash
> 在预下单的 expireTime 时间之后, 无法提交hash. 

#### 请求地址
`pay/virtual/submit`

#### 请求方式
`POST`
#### 请求参数
|key|值类型|可选/必选|示例|说明|
|:--|:--|---|---|---|
|projectTradeNo|字符串|可选|a1231|项目交易号, 不能和`tradeNo`字段同时为空|
|tradeNo|字符串|可选|11131221afv|预下单接口返回的`tradeNo`字段, 不能和`projectTradeNo`字段同时为空|
|hash|字符串|必选|alfdkfahkdsljf|用户填写的hash|
#### 返回结果
> 无

#### 代码示例-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixVirtualSubmitResponse mixVirtualSubmitResponse = mixPay.virtualSubmit("平台交易号", "项目交易号", hash);
}
```

---
### 重试

> 虚拟货币支付收到重试回调后可以尝试重试
> 
> 每次尝试重试后, 可能会有新的重试回调
> 
> 收到失败回调表示不可重试
> 
> 仅在支付状态为重试时允许重试

#### 请求地址
`pay/virtual/retry`
#### 请求方式
`POST`
#### 请求参数
|key|值类型|可选/必选|示例|说明|
|:--|:--|---|---|---|
|projectTradeNo|字符串|可选|a1231|项目交易号, 不能和`tradeNo`字段同时为空|
|tradeNo|字符串|可选|11131221afv|预下单接口返回的`tradeNo`字段, 不能和`projectTradeNo`字段同时为空|
|hash|字符串|可选|alfdkfahkdsljf|重试允许更新Hash, 如果不需要更新, 则留空或者不传|
#### 返回结果

> 返回结果示例

```json
{
	"tradeNo": "交易号",
	"retryEndTime": "重试截止时间, 示例: 2021-10-13 14:05:20"
}
```

#### 代码示例-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixVirtualRetryResponse mixVirtualRetryResponse = mixPay.virtualRetry("平台交易号", "项目交易号", hash);
}
```

## 真实货币 `QR` 支付流程
```sequence
用户->服务端: 申请真实货币 QR 充值
服务端->支付平台: 真实货币下单
支付平台-->服务端: 返回 二维码信息,交易号
服务端->用户: 将二维码信息转为二维码展示给用户
Note left of 用户: 扫描二维码, 进入第三方付款
支付平台-->服务端: 回调充值结果
```

## 真实货币 `TRANSFER` 支付流程
```sequence
用户->服务端: 申请真实货币 TRANSFER 充值
服务端->用户: 展示从财务获取的收款二维码
Note right of 用户: 内部项目通过下面链接获取收款二维码
Note right of 用户: http://192.168.1.7:8092/display/PAY/payment
Note left of 用户: 扫描二维码, 进入第三方付款
用户->服务端: 输入付款成功后获得交易号(订单号)
服务端->支付平台: 真实货币下单
支付平台-->服务端: 回调充值结果
```

## 真实货币请求接口
1. 返回结果均为实际返回结构中 data 的值
2. 如无特殊说明, 接口请求参数使用json传递

---
### 下单
#### 请求地址
`pay`

#### 请求方式
`POST`

#### 请求参数
|key|值类型|可选/必选|示例|说明|
|:--|:--|---|---|---|
|notifyUrl|http地址|必选|http://www.baidu.com |回调通知地址|
|projectTradeNo|字符串|必选|a1231|项目交易号|
|subject|字符串|必选|Q币充值|商品信息|
|thirdPart|字符串|必选|WX|第三方, 仅支持 `WX` `ALI`|
|mode|字符串|必选|QR|支付模式, 仅支持 `QR` `TRANSFER`; 注: `WX` 不支持 `TRANSFET` 支付|
|currency|字符串|必选|CNY|支付货币, 仅支持 `CNY`|
|amount|字符串|可选|3.14|支付金额, 保留两位小数, `mode`值不为`TRANSFER`时必选|
|thirdPartTradeNo|字符串|可选|aa123123|第三方交易号, `mode`值为`TRANSFER`时必选|
#### 返回结果

> 返回结果示例

```json
{
	"qr": "二维码信息, mode=QR时不为空",
	"tradeNo": "交易号"
}
```

#### 代码示例-QR-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixRealPayResponse mixRealPayResponse = mixPay.realQrPay("12312413", new BigDecimal("0.01"),
ThirdPart.ALI, Currency.CNY, "测试-支付平台");
}
```

#### 代码示例-TRANSFER-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixRealPayResponse mixRealPayResponse = mixPay.realTransferPay("12312413", "987618723121",
ThirdPart.ALI, Currency.CNY, "测试-支付平台");
}
```

## 共用接口
1. 返回结果均为实际返回结构中 data 的值
2. 如无特殊说明, 接口请求参数使用json传递

---
### 强制重试
> 使指定交易强制进入重试阶段
> 
> 目前仅支持支付货币为 `USDT` 的交易
> 
> 仅对当前支付状态为 `WAIT` 的交易有效

#### 请求地址
`forcibly/retry`

#### 请求方式
`POST`
#### 请求参数
|key|值类型|可选/必选|示例|说明|
|:--|:--|---|---|---|
|projectTradeNo|字符串|可选|a1231|项目交易号, 不能和`tradeNo`字段同时为空|
|tradeNo|字符串|可选|11131221afv|预下单接口返回的`tradeNo`字段, 不能和`projectTradeNo`字段同时为空|
#### 返回结果
> 无

#### 代码示例-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixForciblyRetryResponse mixForciblyRetryResponse = mixPay.forciblyRetry("平台交易号", "项目交易号");
}
```


---
### 强制失败
> 使指定交易强制失败
> 
> 目前仅支持支付货币为 `USDT` 的交易
> 
> 仅对当前支付状态为 `WAIT` 或 `RETRY`  的交易有效
> 
> 如果支付状态为 `WAIT`, 会先变成 `RETRY`, 在变成 `FAIL`
> 
> 如果支付状态为 `RETRY`, 会直接进入 `FAIL`

#### 请求地址
`forcibly/fail`

#### 请求方式
`POST`
#### 请求参数
|key|值类型|可选/必选|示例|说明|
|:--|:--|---|---|---|
|projectTradeNo|字符串|可选|a1231|项目交易号, 不能和`tradeNo`字段同时为空|
|tradeNo|字符串|可选|11131221afv|预下单接口返回的`tradeNo`字段, 不能和`projectTradeNo`字段同时为空|
#### 返回结果
> 无

#### 代码示例-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixForciblyFailResponse mixForciblyFailResponse = mixPay.forciblyFail("平台交易号", "项目交易号");
}
```


---
### 查询
#### 请求地址
`query`

#### 请求方式
`POST`
#### 请求参数
|key|值类型|可选/必选|示例|说明|
|:--|:--|---|---|---|
|projectTradeNo|字符串|可选|a1231|项目交易号, 不能和`tradeNo`字段同时为空|
|tradeNo|字符串|可选|11131221afv|预下单接口返回的`tradeNo`字段, 不能和`projectTradeNo`字段同时为空|

#### 返回结果

> 返回结果示例

```json
{
	"tradeNo": "交易号",
	"projectId": "项目id",
	"projectTradeNo": "项目交易号",
	"thirdPartTradeNo": "如果该次支付使用虚拟货币, 该值为支付提交的HASH; 如果该次支付使用真实货币, 该值为第三方的交易号",
	"status": "支付状态  WAIT: 等待支付, RETRT: 重试,SUCCESS: 成功, FAIL: 失败",
	"amount": "支付金额, 示例: 3.14",
	"currency": "支付货币, 如果该次支付使用虚拟货币, 示例: USDT ; 如果该次支付使用真实货币, 示例: CNY",
	"chain": "链, 该次支付使用虚拟货币不为空",
	"retryEndTime": "重试截止时间, 如果支付状态为失败, 且该次支付使用虚拟货币, 则本值不为空; 示例: 2021-10-13 14:05:20",
	"address": "收款地址, 该次支付使用虚拟货币不为空",
	"thirdPart": "第三方, 该次支付使用真实货币不为空",
	"mode":"支付模式, 该次支付使用真实货币不为空",
	"desc":"描述-如果支付状态为失败, 表示失败原因",
	"notifyUrl": "通知地址, 下单时传入的通知地址",
	"notifyStatus": "通知状态, WAIT: 等待, ING: 正在通知, SUCCESS: 成功, FAIL: 失败",
	"completeTime": "完成时间",
	"createTime": "下单时间"
}
```

#### 代码示例-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixQueryResponse mixQueryResponse = mixPay.query("平台交易号", "项目交易号");
}
```

---
### 汇率查询
#### 请求地址
`rate`
#### 请求方式
`GET`

#### 请求参数
|key|值类型|可选/必选|示例|说明|
|:--|:--|---|---|---|
|currency|字符串|必选|USDT|支付货币, 仅支持 `CNY` `USDT`|

#### 返回结果

> 返回的结果为 1单位指定货币 可兑换多少单位 CNY

> 注: 真实货币单位参考 http://192.168.1.7/lingting/payment-platform/wikis/API%E4%BD%BF%E7%94%A8%E6%96%87%E6%A1%A3#amount-%E9%87%91%E9%A2%9D-%E4%BD%BF%E7%94%A8%E5%8D%95%E4%BD%8D

> 注: 虚拟货币单位: 个

> 返回结果示例

```text
3.14
```

#### 代码示例-Java
```java
public static void main(String[] args) {
	MixPay mixPay = new MixPay("服务器地址", "api key", "api security", "回调地址");
	MixRateResponse mixRateResponse = mixPay.rate("平台交易号", "项目交易号");
}
```

## 回调说明

### 回调方式
`POST`

### 回调参数类型
`application/json`

### 回调参数

> 回调参数示例

```json
{
	"tradeNo": "交易号",
	"projectId": "项目id",
	"projectTradeNo": "项目交易号",
	"thirdPartTradeNo": "如果该次支付使用虚拟货币, 该值为支付提交的HASH; 如果该次支付使用真实货币, 该值为第三方的交易号",
	"status": "支付状态  WAIT: 等待支付, RETRT: 重试,SUCCESS: 成功, FAIL: 失败",
	"amount": "支付金额, 示例: 3.14",
	"currency": "支付货币, 如果该次支付使用虚拟货币, 示例: USDT ; 如果该次支付使用真实货币, 示例: CNY",
	"chain": "链, 该次支付使用虚拟货币不为空",
	"retryEndTime": "重试截止时间, 如果支付状态为失败, 且该次支付使用虚拟货币, 则本值不为空; 示例: 2021-10-13 14:05:20",
	"address": "收款地址, 该次支付使用虚拟货币不为空",
	"thirdPart": "第三方, 该次支付使用真实货币不为空",
	"mode":"支付模式, 该次支付使用真实货币不为空",
	"desc":"描述-如果支付状态为失败, 表示失败原因",
	"notifyUrl": "通知地址, 下单时传入的通知地址",
	"notifyStatus": "通知状态, WAIT: 等待, ING: 正在通知, SUCCESS: 成功, FAIL: 失败",
	"completeTime": "完成时间",
	"createTime": "下单时间",
	"rate": "汇率, 可能为 null",
	"key": "api Key",
	"nonce": "随机字符串",
	"sign": "签名"
}
```

### 回调接收示例-Java
```java
package live.lingting.api.controller;

import com.hccake.ballcat.common.util.JsonUtils;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.context.annotation.Profile;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import live.lingting.sdk.constant.SdkConstants;
import live.lingting.sdk.domain.MixCallback;
import live.lingting.sdk.util.MixUtils;

/**
 * @author lingting 2021/6/15 19:30
 */
@Slf4j
@RestController
@RequiredArgsConstructor
@RequestMapping("test")
public class TestController {

	@PostMapping
	public String test(@RequestBody MixCallback callback) {
		log.info("收到请求: 参数: {}", JsonUtils.toJson(callback));
		log.info("收到请求: 验签: {}", MixUtils.verifySign("Api Security", callback));

		return SdkConstants.SUCCESS_BODY;
	}

}
```

### 注意事项
1. 请对每次回调进行验签
2. 如果确定回调信息无误请返回字符 `success`
3. 如果回调信息有问题, 请返回 `fail` 或者 具体信息
4. 如果回调通知失败(未返回 `success` 或请求异常 **[请求异常标准为 http 状态码不是200]** ), 会发起多次通知, 通知频率: 10分钟/20分钟/30分钟/1小时/2小时/3小时/6小时/12小时; 总计 25小时
5. 可能收到同一交易的多次通知(网络延迟或其他), 请保证能够正确的处理重复的通知
6. 不要再回调中进行耗时处理, 请求超时会视为通知失败! 建议在1分钟内处理完回调, 返回结果!



## FAQ
1. 迟迟没有收到回调?
> 请检查回调地址是否外网可以正确访问
>
> 检查请求日志, 查看是否已收到回调只是没有注意
>
> 如果交易为虚拟货币支付, 请检查提交的hash是否有效, 校验hash的最长时间为6个小时, 如果hash无效请耐心等待

2. 为什么我只收到失败回调?
> 如果是虚拟货币支付, 请检查hash是否填写正确
> 
> 如果是真实货币支付, 请确认是否正确付款

3. 如果我想不付钱就收到成功回调该怎么做?
> 请在本地搭建测试用后台, 配置文件中添加以下配置: 
```yaml
mix:
	api:
		test: true
   	
```
> 该配置可以开启测试用模式, 该模式下真实货币支付和虚拟货币支付按照以下逻辑处理
>
> 真实货币支付: 下单后该次支付有50%几率直接成功或者直接失败.
>
> 虚拟货币支付: 提交Hash后该次支付有50%几率直接成功或者直接失败.