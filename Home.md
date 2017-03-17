Welcome to the Interface_Document wiki!

ipos-admin-web

# 1，后台用户注册

* url ：/register

* method ：get

# 输入参数 ：
 参数  | 参数名称 |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | name    |  string |  Y  | 用户名称
  2   | password|  String |  Y  | 用户密码
  3   | roleId  |  Long   |  Y  | 角色id

 # 输出 ：
 {}

 # 备注 ：

 ## 2，用户登录

 * url ：/login/submit

 * method ：post

# 输入参数 ：
 参数  | 参数名称 |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | username |  string |  Y  | 用户名称
  2   | password |  String |  Y  | 用户密码
  3   | authcode |  String |  Y  | 验证码

# 输出 ：
{}

# 备注 ：

# 3，注销

* url : /logout

* method : get

# 输入参数 ：
 参数  | 参数名称 |  类型   |  必传 | 描述
-------------------------------------------- 

# 输出 ：ModelAndView(重定向到登录页面)

# 备注 ：

# 4，增加用户

* url ：/add

* method ：get

# 输入参数 ：
 参数  | 参数名称 |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | name     |  string |  Y  | 用户名称
  2   | password |  String |  Y  | 用户密码

# 输出 ：
{}

# 备注 ：

# 5，修改用户

* url ：/update

* method ：get

# 输入参数 ：
 参数  | 参数名称 |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | id       |  Long   |  Y  | id
  2   | name     |  string |  Y  | 用户名称
  3   | password |  String |  Y  | 用户密码
  4   | status   |  Byte   |  Y  | 状态

# 输出 ：

# 备注 ：

## 6，修改用户密码

* url ：/update/pasword

* method ：get

## 输入参数 ：
 参数  | 参数名称    |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | id          |  Long   |  N  | id
  2   | username    |  string |  N  | 用户名称
  3   | OldPassword |  String |  Y  | 用户旧密码
  4   | newPassword |  Byte   |  Y  | 新密码

# 输出 ： 

# 6，删除用户

* url ：/delete

* method ：get

# 输入参数 ：
 参数  | 参数名称    |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | id          |  Long   |  N  | id

# 输出 ：
{}

# 备注 ：

## 7，删除用户列表

* url ：/delete/list

* method ：get

## 输入参数 ：
 参数  | 参数名称    |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | List<Long> |  list   |  N  | ids

## 输出 ：
{}

## 8，获得随机验证码图片

* url ：/authCode/get

* method ：get 

## 输入参数 ：无

## 输出 ：无

## 备注 ：

=================================================================

广告(AdvController)

## 1，增加广告

* url ：/adv/add

* method :get

## 输入参数 ：
 参数  | 参数名称    |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | name      |  String  |  N  | id
  2   | type      |  Integer |  Y  | 文件错误类型
  3   | url       |  String  |  N  | 地址
  4   | StartTime |  String  |  N  | 开始时间
  5   | endTime   |  String  |  N  | 结束时间
  6   | status    |  Integer |  N  | 状态
  7   | spacing   |  Integer |  N  | 地址
 
 ## 输出 ：{}

## 2，修改广告

* url :/adv/update

* method : get

## 输入参数 ：
 参数  | 参数名称    |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | id        |  Long    |  Y  | id
  2   | name      |  Integer |  Y  | 名称
  3   | type      |  String  |  N  | 类型
  4   | url       |  String  |  N  | 地址
  5   | startTime |  String  |  N  | 开始时间
  6   | endTime   |  String  |  N  | 结束时间
  7   | status    |  Integer |  N  | 状态 
  8   | spacing   |  Integer |  N  | 

## 输出 ：{}

## 备注 ：

## 3，广告列表

* url ：/adv/list

* method ：get

## 输入参数 ：
 参数  | 参数名称   |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | name      |  String  |  N  | id
  2   | page      |  Integer |  Y  | 页数
  3   | size      |  Integer |  Y  | 条数

## 输出 ：
advs：[
		{
			id:"" //
			name:"" //
			type:Byte //类型
			url:"" //地址
			beginTime:D //开始时间
			endTime:D 结束时间
			createTime:D//创建时间
			status:Byte  //状态
			spacing:Byte //
			isDeleted:L //
		},{}
	]

## 备注 ：

## 4，广告详情

* url ：/adv/info

* method : get

## 输入参数 ：
 参数  | 参数名称 |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | id      |  Long   |  Y  | id
 
## 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "id": 1,
    "name": "TFBOYS 蒙牛酸酸乳廣告 15s",
    "type": 1,
    "url": "https://o93qmsoro.qnssl.com/lnntvViReoP46S-uketuiKNhBgO-",
    "beginTime": "2016-11-30",
    "endTime": "2017-12-01",
    "createTime": "2016-07-27",
    "status": 1,
    "spacing": 15,
    "isDeleted": 0
  }
}

## 备注 ：

## 5，删除广告

* url ：/adv/delete

* method ：get

## 输入参数 ：
 参数  | 参数名称 |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | id      |  Long   |  Y  | id

## 输出 ：
{
  "code": "0",
  "message": "success"
}

## 备注 ：

### 6，批量删除广告

* url ：/adv/delete/list

* method ：get

### 输入参数 ：
 参数  | 参数名称 |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | ids      |  Long   |  Y  | ids

### 输出 ：{}

### 备注 ：

=====================================================

广告位(AdvPositionController)

## 1，增加广告位

* url ：/advposition/add

*  method ：get

## 输入参数 ：
 参数  |  参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | id            |  String  |  N  | id
  2   | addId         |  Integer |  Y  | 
  3   | adNameType    |  String  |  N  | 
  4   | adProvinceCity|  String  |  Y  | 
  5   | status        |  Byte    |  N  |

## 输出 ：
{
  "code": "0",
  "message": "success"
}

## 备注 ：

## 2，根据城市检查广告

* url ：/advposition/proCityChecked

* method ：get

## 输入参数 ：
 参数  |  参数名称    |  类型  |  必传 | 描述
-------------------------------------------- 
  1   | id          |  Long  |  N  | 
  2   | proCity     |  String|  Y  | 

 ## 输出 ：
{
  "code": "0",
  "message": "success",
  "data": true
}

 ## 备注 ：

## 3，广告位修改

* url ：/advposition/update

* method ：get

## 输入参数 ：
 参数  |  参数名称     |  类型    |  必传 | 描述
-------------------------------------------- 
  1   | id            |  Long   |  Y  | 
  2   | addId         |  String |  Y  | 
  3   | adNameType    |  String |  Y  | 
  4   | adProvinceCity|  String |  Y  | 
  5   | status        |  Byte   |  Y  | 

## 输出 ：
{
	date:{}
	code:0
	messgae:"" //
}

## 备注 ：

## 4，广告位列表

* url ：/advposition/list

* method ：get

## 输入参数 ：
 参数  |   参数名称     |  类型    | 必传 | 描述
-------------------------------------------- 
  1   | adIds          |  Long   |  Y  | 
  2   | status         |  Integer|  Y  | 状态
  3   | adProvinceCity |  String |  Y  | 广告地址
  4   | page           |  Integer|  Y  | 页数
  5   | size           |  Integer|  Y  | 条数

## 输出 ：



{
  "code": "0",
  "message": "success",
  "data": {
    "page": 0,
    "size": 5,
    "total": 0,
    "list": [
		    	{
					id:L //
					adId:"" //广告id
					adNameType:"" //
					adProvinceCity:"" //广告地址
					status:Byte //状态
				},{}
    		]
  }
}


## 备注 ：

## 5，url列表

* url : /advposition/urlList

* method : get

## 输入参数 ：
 参数  |   参数名称  |  类型    | 必传 | 描述
-------------------------------------------- 
  1   | advProId    |  Long   |  Y  | 广告位id

## 输出 ：
{
	code:0
	message:
	data:
		[
			{
				url:"" //地址
				type:Integer //类型
				spacing:Byte //
			},{}
		]
}

## 备注 ：

## 6，广告位详情

* url ：/advposition/info

* method ：get

## 输入参数 ：
 参数  |   参数名称     |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | id            |  Long   |  Y  | 
  2   | adId          |  String |  Y  | 广告id
  3   | adNameType    |  String |  Y  | 
  4   | adProvinceCity|  String |  Y  | 地址
  5   | status        |  Byte   |  Y  | 状态

  ## 输出 ：
  {
  	code:0
  	message:"" //
  	data:
  		{
  			id:L //
  			adId:L //
  			adNameType:"" //
  			adProvinceCity:"" //
  			status:Byte //
  			adcs:
  				[
  					{
	  					id:L //
	  					name:"" //名称
	  					type:"" //类型
	  					url:"" //地址
	  					beginTime:D //开始时间
	  					endTime:D //结算时间
	  					createTime:D //创建时间
	  					status:Byte //状态
	  					spacing:Byte //
	  					isDeleted:L //
  					},{}
  				]
  		}
  }

## 备注 ：

## 7，广告位删除

* url ：/advposition/delete

* method ：get

## 输入参数 ：
 参数  |   参数名称  |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | id         |  Long   |  Y  | 

## 输出 ：
{
	code:0
	message:""
	data:{}
}

## 备注 ：

## 8，广告位列表删除

* url ：/advposition/delete／list

* method ：get

## 输入参数 ：
 参数  |   参数名称  |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | ids         | String |  Y  | 

## 输出 ：
{
	code:0
	message:""
	data:{}
}

## 备注 ：

==========================================================

倍全同步（BqSynController）

## 1，倍全商品同步

* url : /bqsync/manual

* method : get

## 输入参数 ：
 参数  |   参数名称  |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | storeId  | Long  |  Y  | 店铺id
  2   | openId   | String|  Y  |
  3   | skus     | String|  Y  |

## 输出 ：
{
	code:0
	message:"" //
	data:{}
}

## 备注 ：

=====================================================

公用方法（CommUtilsController）

### 1，禁用

* url ：/common/device/status

* method : get

### 输入参数 ：无

### 输出参数 ：

{
  "code": "0",
  "message": "success",
  "data": {
    "0": "已禁用",
    "1": "未禁用"
    }
}

### 备注 ：

### 2，激活

* url ：/coommon/device/activestatus

* method ：get

### 输入参数 ：无

### 输出参数
{
  "code": "0",
  "message": "success",
  "data": {
    "0": "未激活",
    "1": "已激活"
    }
}

### 备注 ：

### 3，状态 

* url ：/common/advposition/stauts

* method ：get

### 输入参数 ：无

### 输出参数
{
  "code": "0",
  "message": "success",
  "data": {
    "0": "暂停",
    "1": "开启"
  }
}

### 备注 ：

### 4，分类列表

* url : /common/category/list

* method : get

### 输入参数 ：无

### 输出参数
{
	code:0
	message:"success"
	data:
		[
			{
				cateId:L //
				cateName:"" //
				isDelete:Integer //
				sysTime:L //
				sequenceL //
 			},{}
		]
}

### 备注 ：

===============================================

## 1，批量上传

* url ：/device/batchUpload

* method ：

## 输入参数 ：
参数  |    参数名称    |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | MultipartFile | Long  |  Y  | 店铺id

## 输出 ：
{
	code:0
	message:""
	data:{}
}

## 备注 ：

## 2，通知

* url ：/device/notity

* method : get

## 输入参数 ：无

## 输出 ：
{
  "code": "0",
  "message": "success",
  "data": "notify"
}

## 备注 ：

====================================================

财务（FinanceController）

### 1，财务提现列表

* url : /finance/withdraw/list

* method : get

### 输入参数 ：
参数  |    参数名称    |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | userId    | Long    |  Y  | 用户id
  2   | startTime | String  |  Y  | 开始时间
  3   | endTime   | Long    |  Y  | 结束时间
  4   | status    | Long    |  Y  | 状态
  5   | name      | Long    |  Y  | 名称
  6   | page      | Integer |  Y  | 第几条
  7   | size      | Integer |  Y  | 每页多少条

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "page": 0,
    "size": 5,
    "total": 0,
    "list": [
    			{
    				"id":L
    				"withdrawCode":""流水号
    				"applyTime":"" //申请时间
    				"status": Integer //状态
    				"storeName":"" //店铺名称
    				"applyAmount":BigDecimal //申请金额
    				"fee":BigDecmail //手续费
    				"shouldAmount":BigDecmail //应提现金额
    				"factAmount":BigDecmail //实际提现金额
    				"remark":"" //备注
    				"bankSn":"" //银行卡号
    				"handler":"" //操作人
    			},{}
    		]
  }
}







商品（GoodsSpecController）

## 1，商品列表

* url ：/goodsspec/list

* method ：get

## 输入参数 ：
 参数  |  参数名称 |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | goodsName| Long   |  N  | 店铺id
  2   | barcode  | String |  N  | 条形码
  3   | cateId   | Long   |  N  | 分类id
  4   | image    | String |  N  | 图片
  5   | page     | Integer|  Y  | 页数
  6   | size     | Integer|  Y  | 条数


 ## 输出 ：
 {
  "code": "0",
  "message": "success",
  "data": {
    "page": 0,
    "size": 3,
    "total": 0,
    "list": [
    			{
 				spuId:L //
 				barcode:"" //条形码
 				imageUtl:"" //图片地址
 				goodsName:"" //商品名称
 				cateId:L //分类id
 				isDeleted:L //
 				createTime:D //创建时间
 				updateTime: D //修改时间
 				},{}
    		]
  }
}
 
 ## 备注 ：

 ## 2，添加商品

 * url ：/goodsspec/add

 * method ：get

## 输入参数 ：
 参数  | 参数名称  |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | goodsName| Long   |  Y  | 店铺id
  2   | barcode  | String |  Y  | 条形码
  3   | cateId   | Long   |  Y  | 分类id
  4   | imageUrl | String |  Y  | 图片
 
## 输出 ：
 {
 	code:0
 	message:""
 	data:{}
 }

## 备注 ：

## 3，商品详情

* url ：/goodsspec/info

* method : get

## 输入参数 ：
 参数  | 参数名称  |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | barcode  | String  |  Y  | 条形码

## 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "spuId": 462,
    "barcode": "6903252714036",
    "imageUrl": "http://img.bqmart.cn/data/files/store_42/goods_95/small_201412180951353498.jpg",
    "goodsName": "康师傅桶面红烧牛肉119g方便面",
    "cateId": 6,
    "isDeleted": 0
  }
}

## 备注 ：

## 4，商品修改

* url ：/goodsspec/update

* method ：get

## 输入参数 ：
 参数  | 参数名称  |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | goodsName| Long   |  Y  | 店铺id
  2   | barcode  | String |  Y  | 条形码
  3   | cateId   | Long   |  Y  | 分类id
  4   | imageUrl | String |  Y  | 图片
 
## 输出 ：
 {
 	code:0
 	message:"success"
 }

 ## 备注 ：

 ### 5，商品列表删除

 * url ：/goodsspec/delete/list

 * method ：get

 ### 输入参数 ：
 参数  | 参数名称  |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | ids      | String  |  Y  | 

### 输出 ：
{
	code:0
	message:"" //
	data:{}
}

### 备注 ：

================================================================

首页（IndexController）

### 1，首页页面

* url ：/index/echarts/map

* method ：get


### 输入参数 ：
 参数  |  参数名称  |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | userId     | Long  |  Y  | 店铺id
  2   | accessToken| String|  Y  | 请求记录与校验

### 输出 ：
{
	code:0
	message:""
	data:
		{
			title:
			[
				{String},{}
			]
			charts:
			[
				{
					name:"" //
					total:I //
					newStore:I //
					sellAmount:B //
				},{}
			]
			lastUpdateTime:"" //最后修改时间
			nextUpdateTime:"" //下次修改时间
		}
}

### 备注 ：

===================================================================

运营管理（OperateController）

### 1，添加成就

* url ：/operate/attainment/add

* method : get

### 输入参数 ：
 参数  | 参数名称  |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | userId   | Long   |  N  | 用户id
  2   | name     | String |  Y  | 名称
  3   | type     | int    |  Y  | 类型
  4   | picUrl   | String |  Y  | 地址
  5   | tasks    | String |  Y  | 任务
  6   | filtered | boolean|  N  | 是否筛选。默认不筛选
  7   | storeTds | String |  N  | 店铺id

  ### 输出 ：
 {
  	code:0
  	message:""
  	data:null
 }

### 备注 ：

### 2，修改成就

* url ：/operate/attainment/update

* method ：post

### 输入参数 ：
 参数  | 参数名称  |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | attainId | Long   |  Y  | 成就id
  2   | userId   | Long   |  Y  | 用户id
  3   | name     | String |  Y  | 名称
  4   | type     | int    |  Y  | 类型
  5   | picUrl   | String |  Y  | 
  6   | tasks    | String |  Y  | 
  7   | filtered | boolean|  Y  | 是否筛选，默认不筛选
  7   | storeIds | String |  Y  | 店铺id

 ### 输出 ：
{
	code:0
	message:""
}

### 备注 ：

### 3，成就列表

* url ：/operate/attainment/list

* method ：get

### 输入参数 ：
 参数  | 参数名称 |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId  | Long    |  N  | 用户id
  2   | name    | String  |  N  | 名称
  3   | page    | Integer |  Y  | 页码
  4   | size    | Integer |  Y  | 条数

### 输出 ：

{
  "code": "0",
  "message": "success",
  "data": {
    "page": 1,
    "size": 2,
    "total": 6,
    "list": [
      {
        "id": 6,
        "name": "特仑苏",
        "type": 0,
        "typeDesc": "显性",
        "maxLevel": 1
      },{}
    ]
  }
}

### 4，成就详情

* url ：/operate/attainment/info

* method ：get

### 输入参数 ：
 参数  | 参数名称 |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | attainId| Long   |  Y  | 成就id
  2   | userId  | Long   |  Y  | 用户id

### 输出 ：
{
	"code":0
	"message":"success"
	"data":
		{
			id:L //
			name:"" //
			type:I //
			picUrl:"" //
			tasks:[]
		},{}
}

### 备注 ：

### 5，成就删除

* url ：/operate/attainment/delete

* method ：get

### 输入参数 ：
 参数  | 参数名称 |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | ids     | String |  Y  |

### 输出 ：
{
	"code":"0"
	"message":"success"
}

### 备注 ：

### 6，奖励增加

* url ：/operate/rewards/add

* method ：post

### 输入参数 ：
 参数  |  参数名称  |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | userId    | Long   |  Y  | 用户id
  2   | name      | String |  Y  | 名称
  3   | type      | Integer|  Y  | 类型
  4   | appIds    | String |  Y  | 
  5   | totalNum  | Integer|  Y  | 总数量
  6   | totalPrice| Double |  Y  | 总价格
  7   | couponType| Integer|  Y  | 优惠类型
  8   | minPrice  | Double |  Y  | 最小金额
  9   | macPrice  | Double |  Y  | 最大金额
  10  | effectDays| Integer|  Y  | 
  11  | useWay    | Integer|  Y  | 
  12  | preType   | Integer|  Y  | 
  13  | ruleType  | Integer|  Y  | 
  14  | priceLimit| Double |  Y  | 价格限制
  15  | maxGetNum | Integer|  Y  | 
  16  | sendDays  | Integer|  Y  | 
  17  | barcode   | String |  Y  | 条形码
 
 ### 输出 ：
 {
 	"code":0
 	"message":"success"
 }

### 备注 ：

### 7，奖励修改

* url ：/operate/rewards/update

* method ：post

### 输入参数 ：
 参数  |  参数名称   |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | rewardId   | Long    |  Y  | 奖励id
  2   | userId     | Long    |  Y  | 用户id 
  3   | name       | String  |  Y  | 名称
  4   | type       | Integer |  Y  | 类型
  5   | appIds     | String  |  Y  | 
  6   | totalNum   | Integer |  Y  | 总数量
  7   | totalPrice | Double  |  Y  | 总价格
  8   | couponType | Integer |  Y  | 优惠类型
  9   | minPrice   | Double  |  Y  | 最小金额
  10  | maxPrice   | Double  |  Y  | 最大金额
  11  | effectDays | Integer |  Y  | 
  12  | useWay     | Integer |  Y  | 
  13  | preType    | Integer |  Y  | 
  14  | ruleType   | Integer |  Y  | 
  15  | priceLimit | Double  |  Y  | 价格限制
  16  | maxGetNum  | Integer |  Y  | 
  17  | beginTime  | String  |  Y  | 开始时间
  18  | endTime    | String  |  Y  | 结束时间
  19  | sendDays   | Integer |  Y  | 
  20  | barcode    | String  |  Y  | 条形码

 ### 输出 ：
 {
 	"code":"0"
 	"message":"success"
 }

 ### 备注 ：

 ### 8，奖励列表

 * url ：/operate/rewards/list

 * method ：get

### ：输入参数
  参数 | 参数名称  |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId   | Long    |  N  | 用户id
  2   | name     | String  |  N  | 名称 
  3   | page     | Integer |  Y  | 野马
  4   | size     | Integer |  Y  | 条数

### 输出 ：

{
  "code": "0",
  "message": "success",
  "data": {
    "page": 1,
    "size": 2,
    "total": 5,
    "list": [
      {
        "id": 7,
        "name": "特仑苏优惠",
        "type": 3,
        "typeDesc": "发放单品优惠券"
      },{}
    ]
  }
}

### 备注 ：

### 9，奖励详情

* url ：/operate/rewards/info


* method ：get

### 输入参数 ：
  参数 | 参数名称  |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | userId   | Long   |  N  | 用户id
  2   | rewardId | Long   |  Y  | 奖励id

### 输出 ：
{
	code:0
	message:"success"
	data:
		{
			id:L //
			name:"" //名称
			type:I //类型
			adAuth:"" //开启广告收益权限（type为2时返回）
			apps:[] //（type为1时返回）
			coupon:Map // （type为1时返回）
		}
}

### 备注  ：

### 10，删除奖励

* url ：/operate/rewards/delete

* method : get

### 输入参数 ：

  参数 | 参数名称 |  类型  | 必传 | 描述
-------------------------------------------- 
  1    |  ids   | String |  Y  | 

 ### 输出 ：
 {
 	code:0
 	message:""
 	data:null
 }

 ### 备注 ：

 #### 11，获取奖励类型的app

 * url ：/operate/rewards/app/list

 * method ：get

 #### 输入参数 ：无

 #### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": []
}

#### 备注 ：

### 12，付款列表页面

* url ：/operate/payment/list

* method :get

### 输入参数 ：
  参数 | 参数名称   |  类型  |  必传 | 描述
-------------------------------------------- 
  1   | userId    | Long    |  N  | 用户id
  2   | name      | String  |  N  | 用户名
  3   | storeName | String  |  N  | 店铺名
  4   | payStatus | Integer |  N  | 支付状态
  5   | page      | Integer |  Y  | 店铺名
  6   | size      | Integer |  Y  | 支付状态

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "page": 1,
    "size": 2,
    "total": 3,
    "list": [
	      {
	        "cardId": 1,
	        "name": "fghjff",
	        "bankName": "xghj",
	        "cardCode": "124575447785435689",
	        "bankAddress": " 6\"—\"—8",
	        "waitPayment": "48.00",
	        "storeName": "无心的博客",
	        "storeId": 8,
	        "status": 1
	      },{}
   		 ]
  }
}

### 备注 ：

#### 13，添加支付记录

* url ：/operate/payment/record/add

* method ：get

#### 输入参数
 参数 | 参数名称   |  类型  |  必传 | 描述
-------------------------------------------- 
  1   | userId         | Long   |  N  | 用户id
  2   | cardId         | Long   |  Y  | 
  3   | payMoney       | Double |  Y  | 支付金额
  4   | payDate        | String |  Y  | 支付时间
  5   | payBankName    | String |  Y  | 支付银行名称
  6   | paySerialNumber| String |  Y  | 
  7   | payMonth       | String |  N  | 
  8   | type           | Integer|  N  | 支付方式，0：奖励付款，1:广告，2:优惠卷

 #### 输出 ：
 {
 	code:0
 	message:""
 	data:int
 }

 #### 备注 ：

 #### 14，支付记录列表

 * url ：/operate/payment/record/list

 * method ：get

 #### 输入参数
 参数 | 参数名称  |  类型  |  必传 | 描述
-------------------------------------------- 
  1   | userId  | Long   |  Y  | 用户id
  2   | cardId  | Long   |  Y  | 
  3   | page    | Integer|  Y  | 页ma
  4   | size    | Integer|  Y  | 条数

 #### 输出 ：
 {
 	code:0
 	message:""
 	data:
 		[
 			{
 				id:L //
 				type:I //
 				StoreId:L //店铺id
 				StoreName:"" //店铺名称
 				cardId:L //
 				cardName:"" //
 				cardCode:"" //
 				payBankName:"" //支付银行名称
 				payBankAddress:"" //支付银行地址
 				paySerialNumber:"" //
 				payMoney:BigDecimal //
 				payMonth:D //
 				payDate:D //
 				creator:"" //
 				createTime:D //创建时间
 				IsDeleted:L //
 			},{}
 		]
 }

 #### 备注 ：

 #### 15，广告收益添加

 * url ：/operate/adv/baseIncome/add

 * method ：get

#### 输入参数 ：
 参数 | 参数名称  |  类型     |  必传 | 描述
-------------------------------------------- 
  1   | userId  | Long      |  Y  | 用户id
  2   | income  | BigDecimal|  Y  | 金额

#### 输出 ：
{
	code:0
	message:"success"
}

#### 16，广告收益修改

* url ：/operate/adv/baseIncome/update

* method ：get

#### 输入参数 ：
 参数 | 参数名称 |  类型      |  必传 | 描述
-------------------------------------------- 
  1   | userId | Long       |  N  | 用户id
  2   | id     | Long       |  N  | 
  2   | income | BigDecimal |  Y  | 金额

#### 输出 ：
{
	"code":"0"
	"message":"success"
}

#### 备注 ：

### 17，单品详情

* url : /operate/goodsSpec/info

* method : get

### 输入参数 ：
 参数 | 参数名称   |  类型  |  必传 | 描述
-------------------------------------------- 
  1   | barcode  | String |  Y   | 条形码

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "barcode": "6902265900610",
    "goodsName": "海天味极鲜900ml",
    "category": "调料蘸料",
    "imgUrl": "http://img.bqmart.cn/data/files/store_42/goods_21/small_201501141050218887.jpg"
  }
}
### 备注 ：

#### 18，全球购收益增加

* url ：/operate/global/baseIncome/add

* method ：get

#### 输入参数 ：
 参数 | 参数名称  |  类型     |  必传 | 描述
-------------------------------------------- 
  1   | userId  | Long      |  N   | 用户id
  2   | income  | BigDecimal|  Y   | 金额

#### 输出 ：
{
	"code":"0"
	"message":"success"
}

#### 19，全球购收益修改

* url : /operate/global/baseIncome/update

* method : get

#### 输入参数 ：
 参数 | 参数名称 |  类型     |  必传 | 描述
-------------------------------------------- 
  1   | userId | Long      |  N   | 用户id
  2   | id     | Long      |  Y   | 
  3   | income | BigDecimal|  Y   | 金额

#### 输出 ：
{
	"code":"0"
	"message":"success"
}

#### 备注 ：

#### 20，生成激活码

* url ：/operate/cdkey/batch/add

* method ：get

#### 输入参数 ：
 参数 | 参数名称 |  类型     |  必传 | 描述
-------------------------------------------- 
  1   | userId | Long    |  Y   | 用户id
  2   | count  | Integer |  Y   | 数量
  3   | remark | String  |  Y   | 

#### 输出 ：
{
	"code":"0"
	"message":"success"
	"data":
		{
			batchName:"" //
			total:I //
			status:I //
			remark:"" //
			owner:"" //
			updateUserId:L //
			updateTime:D //
			createUserId:L //
			createTime:D //
			isDelete:L //
		}
}

#### 备注 ：

#### 21，生成激活码列表

* url : /operate/cdkey/batch/list

* method : get

#### 输入参数 ：
参数 | 参数名称 |  类型     |  必传 | 描述
-------------------------------------------- 
  1   | userId | Long    |  N   | 用户id
  2   | page   | Integer |  Y   | 页码
  3   | size   | Integer |  Y   | 条数

#### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "page": 1,
    "size": 2,
    "total": 5,
    "list": [
      {
        "id": 5,
        "createTime": "2017-03-07 21:56",
        "creator": "18810955818",
        "remark": "ce",
        "totalNum": 5,
        "usedNum": 2,
        "status": 0
      },{}
    ]
  }
}

#### 备注 ：

#### 22，无效的验证码

* url ：/operate/cdkey/invaild/batch

* method ：get

#### 输入参数 ：
参数  | 参数名称 |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | userId  | Long   |  Y   | 用户id
  2   | batchId | Long   |  Y   | 

#### 输出 ：
{
	code:0
	message:""
	data:int
}

#### 备注 ：

#### 23，导出

* url ：/operate/cdkey/export/batch

* method ：get

#### 输入参数 ： 
参数  | 参数名称 |  类型   |  必传 | 描述
-------------------------------------------- 
  1  | batchId  | Long   |  Y   | 

#### 输出 ：
{
	"code":"0"
	"message":"success"
}

#### 备注 ：

====================================================================

应用管理（PackageController）

### 1，app列表

* url ：/package/app/list

* method ：get

### 输入参数 ：
 参数 | 参数名称|  类型  |  必传 | 描述
-------------------------------------------- 
  1  | name   | String |  N   | 
  2  | page   | Long   |  Y   | 
  3  | size   | Long   |  Y   | 

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "page": 1,
    "size": 2,
    "total": 5,
    "list": [
      {
        "id": 16,
        "name": "posbqapk",
        "version": "1.0",
        "versionCode": 1,
        "url": "https://o93qmsoro.qnssl.com/beiquan1.0.2_posbq.apk"
      },{}
    ]
  }
}

### 备注 ：

### 2，app增加

* url ：/package/app/add

* method ：get

### 输入参数 ：
 参数 | 参数名称|  类型  |  必传 | 描述
-------------------------------------------- 
  1  | name   | String |  Y   | 名称
  2  | url    | String |  Y   | 地址
  3  | type   | Integer|  Y   | 类型

### 输出 ：
{
	"code":"0"
	"message":"success"
}

### 备注 ：

#### 3，app修改视图

* url ：/package/app/update/view

* method ：get

#### 输入参数 ：
 参数 | 参数名称|  类型  |  必传 | 描述
-------------------------------------------- 
  1   | id     | Long  |  Y   | 名称

#### 输出 ：

{
  "code": "0",
  "message": "success",
  "data": {
    "id": 2,
    "name": "goodsImportTemplate",
    "version": "1",
    "icon": "http://o7b6z06mk.bkt.clouddn.com/icon-1460358228131@2x(20160614181738).png",
    "url": "https://o93qmsoro.qnssl.com/Ipos商品模板.xls",
    "type": 0
  }
}

#### 备注 ：

### 4，app修改

* url ：/package/app/update

* method ：get

### 输入参数 ：
 参数 | 参数名称|  类型   |  必传 | 描述
-------------------------------------------- 
  1   | id    | Long    |  Y   | 
  2   | name  | String  |  Y   | 名称
  3   | url   | String  |  Y   | 地址
  4   | type  | Integer |  Y   | 类型

### 输出 ：
{
	"code":"0"
	"message":""
}

### 备注 ：

### 5，app删除

* url ：/package/app/delete

* method ：get

### 输入参数 ：
 参数 | 参数名称|  类型   |  必传 | 描述
-------------------------------------------- 
  1   | ids   | String  |  Y   | 

### 输出 ：
{
	"code":"0"
	"message":"success"
}

### 备注 ：
 
===================================================================

上传下载（QiniuUploadController）

## 1，上传 

* url ： /qiniu/uptoken

* method ：get

## 输入参数 ：无

## 输出 ：
{
  "uptoken": "az4AJ4iMNUywZfow3DNQiezV2AyRyWH14MoTsqMo:tjRmciL-jHlF7xIvOvURLalo60Q=:eyJzY29wZSI6ImJlaXF1YW4iLCJkZWFkbGluZSI6MTQ4OTAzMzgxOX0="
}

## 2,下载

* url ：/qinin/domain

* method ：get

## 输入参数 ：无

## 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "domain": "https://o93qmsoro.qnssl.com/"
  }
}

========================================================================

行政工具类（RegionController）

## 1，省

* url ：/region/provinces

* method ：get

## 输入参数 ：无

## 输出 ：
{
  "code": "0",
  "message": "success",
  "data": [
    {
      "code": "110000",
      "name": "北京市"
    },{}
  ]
}

## 备注 ：

## 2，城市

* url ：/region/cities

* method : get

## 输入参数 ：
 参数 | 参数名称       |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | userId       | Integer |  N   | 用户id
  2   | provinceCode | String  |  Y   | 省会码
  3   | accessToken  | String  |  N   | 请求校验与记录

## 输出 ：
{
  "code": "0",
  "message": "success",
  "data": [
    {
      "code": "340100",
      "name": "合肥市"
    },{}
  ]
}

## 备注 ：

## 3，区域

* url ：/region/areas

* method : get

 参数 | 参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | userId      | Integer |  N   | 用户id
  2   | cityCode    | String  |  Y   | 城市码
  3   | accessToken | String  |  N   | 请求校验与记录

{
  "code": "0",
  "message": "success",
  "data": [
    {
      "code": "340102",
      "name": "瑶海区"
    },{}
  ]
}

## 备注 ：

==========================================================================

数据报表（ReportController）

### 1，终端查询

* url ：/report/device/list

* method ：get

### 输入参数：
 参数 | 参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | startTime   | String  |  Y   | 开始时间
  2   | endTime     | String  |  Y   | 结算时间
  3   | provinceCode| String  |  Y   | 省码
  4   | cityCode    | String  |  Y   | 城市码
  5   | areaCode    | String  |  Y   | 区域码

### 输出参数 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "title": [
      "2017-02-22",
      "2017-02-23",
      "2017-02-24",
      "2017-02-25",
      "2017-02-26",
      "2017-02-27",
      "2017-02-28",
      "2017-03-01",
      "2017-03-02",
      "2017-03-03",
      "2017-03-04",
      "2017-03-05",
      "2017-03-06",
      "2017-03-07",
      "2017-03-08",
      "2017-03-09"
    ],
    "charts": [
      {
        "name": "激活终端",
        "type": "line",
        "data": [
          2,
          0,
          0,
          0,
          0,
          2,
          1,
          2,
          1,
          3,
          0,
          2,
          1,
          7,
          0,
          0
        ]
      }
    ]
  }
}

### 备注 ：

### 2，店铺查询

* url ：/report/store/list

* method ：get

### 输入参数：
 参数 | 参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | startTime   | String  |  Y   | 开始时间
  2   | endTime     | String  |  Y   | 结算时间
  3   | provinceCode| String  |  Y   | 省码
  4   | cityCode    | String  |  Y   | 城市码
  5   | areaCode    | String  |  Y   | 区域码

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "title": [
      "2017-02-22",
      "2017-02-23",
      "2017-02-24",
      "2017-02-25",
      "2017-02-26",
      "2017-02-27",
      "2017-02-28",
      "2017-03-01",
      "2017-03-02",
      "2017-03-03",
      "2017-03-04",
      "2017-03-05",
      "2017-03-06",
      "2017-03-07",
      "2017-03-08",
      "2017-03-09"
    ],
    "charts": [
      {
        "name": "总店铺数",
        "type": "line",
        "data": [
          150,
          150,
          151,
          151,
          151,
          151,
          151,
          151,
          152,
          153,
          153,
          153,
          154,
          157,
          157,
          157
        ]
      },
      {
        "name": "新增店铺数",
        "type": "line",
        "data": [
          1,
          0,
          1,
          0,
          0,
          0,
          0,
          0,
          1,
          1,
          0,
          0,
          1,
          3,
          0,
          0
        ]
      },
      {
        "name": "活跃店铺数",
        "type": "line",
        "data": [
          54,
          51,
          52,
          49,
          51,
          52,
          49,
          49,
          52,
          54,
          49,
          53,
          50,
          57,
          1,
          0
        ]
      }
    ]
  }
}


### 3，订单查询

* url ：/report/order/list

* method ：get

### 输入参数：
 参数 | 参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | startTime   | String  |  N   | 开始时间
  2   | endTime     | String  |  N   | 结算时间
  3   | provinceCode| String  |  N   | 省码
  4   | cityCode    | String  |  N   | 城市码
  5   | areaCode    | String  |  N   | 区域码

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "title": [
      "2017-02-22",
      "2017-02-23",
      "2017-02-24",
      "2017-02-25",
      "2017-02-26",
      "2017-02-27",
      "2017-02-28",
      "2017-03-01",
      "2017-03-02",
      "2017-03-03",
      "2017-03-04",
      "2017-03-05",
      "2017-03-06",
      "2017-03-07",
      "2017-03-08",
      "2017-03-09"
    ],
    "charts": [
      {
        "name": "订单数量",
        "type": "line",
        "data": [
          3,
          6,
          3,
          4,
          7,
          9,
          3,
          8,
          6,
          4,
          3,
          4,
          5,
          3,
          0,
          0
        ]
      },
      {
        "name": "销售额",
        "type": "line",
        "data": [
          184,
          160,
          64,
          97,
          187,
          565.9,
          61.5,
          193.6,
          219.5,
          79.8,
          76.3,
          115.2,
          170.1,
          110,
          0,
          0
        ]
      }
    ]
  }
}

### 备注 ：

### 4，结算单查询

* url ：/report/bill/list

* method ：get

### 输入参数：
 参数 | 参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | startTime   | String  |  N   | 开始时间
  2   | endTime     | String  |  N   | 结算时间
  3   | provinceCode| String  |  N   | 省码
  4   | cityCode    | String  |  N   | 城市码
  5   | areaCode    | String  |  N   | 区域码

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "title": [
      "2017-02-22",
      "2017-02-23",
      "2017-02-24",
      "2017-02-25",
      "2017-02-26",
      "2017-02-27",
      "2017-02-28",
      "2017-03-01",
      "2017-03-02",
      "2017-03-03",
      "2017-03-04",
      "2017-03-05",
      "2017-03-06",
      "2017-03-07",
      "2017-03-08",
      "2017-03-09"
    ],
    "charts": [
      {
        "name": "结算单数量",
        "type": "line",
        "data": [
          1893,
          1907,
          1976,
          2100,
          2230,
          1999,
          2297,
          2148,
          2205,
          2517,
          2379,
          2322,
          2272,
          1856,
          2,
          0
        ]
      },
      {
        "name": "销售额",
        "type": "line",
        "data": [
          77320.4,
          1212454.5,
          85330.2,
          78021.4,
          88853.4,
          99642.9,
          89496.5,
          90658.2,
          94785.2,
          85287.3,
          84063.3,
          92607.3,
          71060.7,
          64979.1,
          70.2,
          70.2
        ]
      }
    ]
  }
}

### 备注 ：

### 5，销量查询

* url : /report/sales/list

* method : get

### 输入参数：
 参数 |  参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | startTime     | String |  N   | 开始时间
  2   | endTime       | String |  N   | 结算时间
  3   | provinceCode  | String |  N   | 省码
  4   | cityCode      | String |  N   | 城市码
  5   | areaCode      | String |  N   | 区域码
  6   | storeId       | Long   |  N   | 店铺id
  7   | cateId        | Long   |  N   | 分类id
  8   | barcode       | String |  N   | 条形码
  9   | nameOrBarCode | String |  N   | 
  10  | sort          | Integer|  N   | 排序类型
  11  | page          | Integer|  Y   | 页码
  12  | size          | Integer|  Y   | 每页条数
 
### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "page": 1,
    "size": 2,
    "total": 5658,
    "list": [
      {
        "goodsUuid": "155b55fdff0-9ead29a61844b3",
        "goodsName": "海天味极鲜900ml",
        "barcode": "6902265900610",
        "quantity": 1,
        "cateName": "调料蘸料"
      },{}
    ]
  }
}

### 备注 ：

### 6，销量数据导出

* url ：/report/sales/export

* method ：get

### 输入参数：
 参数 |  参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | startTime    | String |  N   | 开始时间
  2   | endTime      | String |  N   | 结算时间
  3   | provinceCode | String |  N   | 省码
  4   | cityCode     | String |  N   | 城市码
  5   | areaCode     | String |  N   | 区域码
  6   | sort         | Integer|  N   | 排序
  7   | cateId       | Long   |  N   | 分类id
  8   | barcode      | String |  N   | 条形码

### 输出 ：无

### 备注 ：

### 7，会员数据查询

* url ：/report/user/list

* method ：get

### 输入参数：
 参数 |  参数名称      |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | startTime    | String |  Y   | 开始时间
  2   | endTime      | String |  Y   | 结算时间
  3   | provinceCode | String |  Y   | 省码
  4   | cityCode     | String |  Y   | 城市码
  5   | areaCode     | String |  Y   | 区域码

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "title": [
      "2017-02-22",
      "2017-02-23",
      "2017-02-24",
      "2017-02-25",
      "2017-02-26",
      "2017-02-27",
      "2017-02-28",
      "2017-03-01",
      "2017-03-02",
      "2017-03-03",
      "2017-03-04",
      "2017-03-05",
      "2017-03-06",
      "2017-03-07",
      "2017-03-08",
      "2017-03-09"
    ],
    "charts": [
      {
        "name": "总会员",
        "type": "line",
        "data": [
          2,
          3,
          4,
          6,
          7,
          8,
          11,
          12,
          14,
          16,
          16,
          22,
          27,
          27,
          27,
          27
        ]
      },
      {
        "name": "新增会员",
        "type": "line",
        "data": [
          2,
          1,
          1,
          2,
          1,
          1,
          3,
          1,
          2,
          2,
          0,
          6,
          5,
          0,
          0,
          0
        ]
      },
      {
        "name": "活跃会员",
        "type": "line",
        "data": [
          2,
          1,
          1,
          2,
          1,
          1,
          3,
          1,
          2,
          2,
          0,
          6,
          5,
          0,
          0,
          0
        ]
      }
    ]
  }
}

### 备注 ：

======================================================================

销售（SaleController）

###  1，销售历史

* url ：/sales/import/history

* method : get

### 输入参数：
 参数 |  参数名称  |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | channel  | Integer |  Y   | 渠道
  2   | storeId  | Long    |  Y   | 店铺id
  3   | endDate  | String  |  Y   | 结束时间
  4   | days     | Integer |  Y   | 
  5   | salt     | String  |  Y   | 

### 输出 ：
{
	code:0
	message:""
	data:
		{boolean}
}

### 备注 ：

============================================================================

验证码（SmsController）

#### 1，发送验证码

* url ：/api/sms/send/code

* method ：get

#### 输入参数：
 参数 |   参数名称   |  类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile      | String |  Y   | 电话
  2   | accessToken | String |  N   | 请求记录与校验

### 输出 ：
{
  "code": "0",
  "message": "success"
}

#### 备注 ：

==========================================================================

店铺（StoreController）

## 1，获取店铺信息

* url ：/store/info

* method ：get

## 输入参数 ；
 参数 | 参数名称  |  类型 | 必传 | 描述
-------------------------------------------- 
  1   | userId  | Long  |  N   | 用户id
  2   | storeId | Long  |  Y   | 店铺id

## 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "storeName": "倍全便利店",
    "name": "小白",
    "phoneMobile": "15510616923",
    "storeAddress": "山东省济南市历下区"
  }
}

## 输出 ：

### 2，查询店铺

* url ：/store/list/area

* method ：get

## 输入参数 ；
 参数 |  参数名称     |  类型  | 必传 | 描述
-------------------------------------------- 
  1   | attainId     | Long   |  Y   | 
  2   | barcode      | String |  Y   | 店铺id
  3   | provinceCode | String |  Y   | 省码
  4   | cityCode     | String |  Y   | 城市码
  5   | areaCode     | String |  Y   | 区域码

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": [
    {
      "storeId": 1,
      "storeName": "缤果时光",
      "provinceName": "北京市",
      "cityName": "北京市",
      "countyName": "昌平区",
      "choose": false
    },{}
  ]
}

### 备注 ：

### 3，导出店铺销量数据

* url ：url ：/store/data/export

* method ：get

### 输入参数 ：
 参数 |  参数名称   |  类型  | 必传  | 描述
-------------------------------------------- 
  1   | startDate | String |  Y   | 开始时间
  2   | endDate   | String |  Y   | 结束时间
  3   | cityCode  | String |  Y   | 城市码

### 输出 ；
{
	"code":"0"
	"message":"success"
	data:""
}

### 备注 ：

### 4，导出结算单数据

* url ：/store/billdata/export

* method ：get

### 输入参数 ：
 参数 |  参数名称   |  类型  | 必传  | 描述
-------------------------------------------- 
  1   | startDate | String |  Y   | 开始时间
  2   | endDate   | String |  Y   | 结束时间


### 输出 ：
{
	"code":"0"
	"message":"success"
	"data":""
}

### 备注 ：

============================================================================================

店铺数据展示（StoreDataController）

### 1，根据省展示店铺数量

* url ：/storedata/count/province

* method : get

### 输入参数 ：

### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "formName": "各省店铺统计",
    "titles": [
      "未知",
      "北京市",
      "河北省",
      "山西省",
      "内蒙古自治区",
      "福建省",
      "山东省",
      "湖南省",
      "四川省",
      "云南省",
      "甘肃省"
    ],
    "charts": [
      {
        "name": "总数",
        "type": "bar",
        "data": [
          2,
          5,
          3,
          9,
          1,
          7,
          81,
          2,
          1,
          1,
          7
        ]
      },
      {
        "name": "新增",
        "type": "bar",
        "data": [
          1,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0
        ]
      },
      {
        "name": "ipos总数",
        "type": "bar",
        "data": [
          0,
          5,
          2,
          0,
          1,
          0,
          12,
          0,
          0,
          0,
          7
        ]
      },
      {
        "name": "bpos总数",
        "type": "bar",
        "data": [
          2,
          0,
          1,
          9,
          0,
          7,
          69,
          2,
          1,
          1,
          0
        ]
      },
      {
        "name": "ipos新增（七天）",
        "type": "bar",
        "data": [
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0
        ]
      },
      {
        "name": "bpos新增（七天）",
        "type": "bar",
        "data": [
          1,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0
        ]
      }
    ]
  }
}

{
	code:0
	message:"" //
	{
		formName:"" //图名称
		titles：
			["",,,,,,,,]: //省集合
		maxHeight:I //
		charts:
			[
				{
					name:"" //数据名称
					type:"" //图类型，例如：柱状，折线
					data:[] //数据集合
				},{}
			]
	}
}

### 备注 ：

### 2，根据近7天结算单数量展示店铺数量

* url ：/storedata/billcount/every

* method : get

### 输入参数：无

### 输出 ：
{
	code:0
	message:"" //
	{
		formName:"" //整体图名称
		chartName:"" //图表名称
		titles：
			["",,,,,,,,]: //省集合
		maxHeight:I //
		charts:
			[
				{
					name:"" //数据名称
					type:"" //图类型，例如：柱状，折线
					data:[] //数据集合
				},{}
			]
	}
}

### 备注：

### 3，根据近7天结算单金额展示店铺数量

* url ：/storedata/billamount/every

* method : get

### 输入参数 ：无

### 输出参数
{
	code:0
	message:"" //
	{
		formName:"" //整体图名称
		chartName:"" //图表名称
		titles：
			["",,,,,,,,]: //省集合
		maxHeight:I //
		charts:
			[
				{
					name:"" //数据名称
					type:"" //图类型，例如：柱状，折线
					data:[] //数据集合
				},{}
			]
	}
}

### 备注 ：

### 3，根据近7天订单数量展示店铺数量

* url ：/storedata/ordercount/every

* method : get

### 输入参数 ：无

### 输出 ：
{
	code:0
	message:"" //
	{
		formName:"" //整体图名称
		chartName:"" //图表名称
		titles：
			["",,,,,,,,]: //省集合
		maxHeight:I //
		charts:
			[
				{
					name:"" //数据名称
					type:"" //图类型，例如：柱状，折线
					data:[] //数据集合
				},{}
			]
	}
}

### 备注 ：

### 4，根据近7天订单数量展示店铺数量

* url ：/storedata/ordercount/every

* method ： get

### 输入参数 ： 无

### 输出 ：
{
	code:0
	message:"" //
	{
		formName:"" //整体图名称
		chartName:"" //图表名称
		titles：
			["",,,,,,,,]: //省集合
		maxHeight:I //
		charts:
			[
				{
					name:"" //数据名称
					type:"" //图类型，例如：柱状，折线
					data:[] //数据集合
				},{}
			]
	}
}

### 备注 ：

### 5，根据近7天订单金额金额展示店铺数量

* url ：/storedata/orderamount/every

* method : get

### 输入参数 ：无

### 输出 ：
{
	code:0
	message:"" //
	{
		formName:"" //整体图名称
		chartName:"" //图表名称
		titles：
			["",,,,,,,,]: //省集合
		maxHeight:I //
		charts:
			[
				{
					name:"" //数据名称
					type:"" //图类型，例如：柱状，折线
					data:[] //数据集合
				},{}
			]
	}
}

### 备注 ：

=======================================================================================

系统设置（SystemController）

#### 1，管理员列表

* url ： /system/admin/user/list

* method : get

#### 输入参数 ：
 参数 |  参数名称 |  类型   | 必传  | 描述
-------------------------------------------- 
  1   | page    | Integer |  Y   | 页码
  2   | size    | Integer |  Y   | 条数

#### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "page": 1,
    "size": 2,
    "total": 12,
    "list": [
      {
        "adminUserId": 1,
        "operateTime": "2017-02-05 15:35:17",
        "ipAddress": "127.0.0.1",
        "name": "13522204027",
        "actor": "刘正航",
        "createTime": "2016-05-12 15:51:45"
      },{}
    ]
  }
}

#### 备注 ：

#### 2，增加管理员

* url ：/system/admin/user/add

* method : get

#### 输入参数 ：
 参数 |  参数名称 |  类型   | 必传  | 描述
-------------------------------------------- 
  1   | name     | String |  Y   | 用户名
  2   | password | String |  Y   | 密码
  3   | actor    | String |  Y   | 头衔

#### 输出 ：
{
  "code": "0",
  "message": "success"
}

#### 备注 ；

##### 3，根据ID查管理员

* url ：/system/admin/user/update/view

* meethod ：get

##### 输入参数 ：
 参数 |  参数名称 |  类型 | 必传  | 描述
-------------------------------------------- 
  1   |  id     | Long  |  Y   | 

#### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "id": 1,
    "name": "13522204027",
    "password": "bf098d1716d87a7882b86f1217d69daf",
    "status": 1,
    "actor": "刘正航"
  }
}


##### 备注 

#### 4，执行修改管理员

* url ：/system/admin/user/update

* method ：get

#### 输入参数 ：
 参数 |  参数名称  |  类型   | 必传  | 描述
-------------------------------------------- 
  1   |  id       | Long   |  Y   | 
  2   |  name     | String |  N   | 名称
  3   |  password | String |  N   | 密码
  4   |  status   | Byte   |  N   | 用户状态：可用1,冻结4,删除9
  5   |  actor    | String |  N   | 头衔

#### 输出 ：
{
  "code": "0",
  "message": "success"
}

#### 备注 ：

#### 5，删除用户

* url ：/system/admin/user/delete

* method : get

#### 输入参数 ：
 参数 |  参数名称  |  类型   | 必传  | 描述
-------------------------------------------- 
  1   |  ids     | String  |  Y   | 

#### 输出 ：
{
  "code": "0",
  "message": "success"
}

#### 备注 ：

#### 6，商品详情

* url ：/system/goods/database/total

* method : get

#### 输入参数 ：无

#### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "amount": 1799341,
    "date": "2017-03-09"
  }
}

#### 备注 ：

##### 7，商品数据导入

* url ：/system/goods/database/lead/in

* method ：get

##### 输入参数 ：无

##### 输出 ：
{
	code:0
	message:"" //
}

##### 备注 ：

##### 8，商品导入通知

* url : /system/goods/lead/notity

* method ：get

##### 输入参数 ：无

##### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": "notify"
}

##### 备注 ：

##### 9，商品导出

* url ：/system/goods/database/lead/loaderror

* method : get

##### 输入参数 ：无

##### 输出 ： 无 

##### 10，商品导出失败详情

* url ：／system/goods/database/lead/loaderrorinfo

* method ：get

##### 输入参数 ：无

##### 输出 ：
{
  "code": "0",
  "message": "success"
}

###### 备注 ：

#### 11，清理商品数据

* url ：/system/goods/database/clean

* method : get

#### 输入参数 ：无

#### 输出 ：
{
	code:0
	message:"" //
	data:{}
}

#### 备注 ；

#### 12，商品分类列表

* url ：/system/goods/category/list

* method ：get

#### 输入参数 ：
 参数 |  参数名称  |  类型   | 必传  | 描述
-------------------------------------------- 
  1   |  page    | Integer |  Y   | 页码
  2   |  size    | Integer |  Y   | 条数

#### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "page": 1,
    "size": 2,
    "total": 29,
    "list": [
      {
        "cateId": 1,
        "cateName": "奶乳饮品",
        "sequence": 2
      },{}
    ]
  }
}

#### 备注 ：

#### 13，增加商品分类

* url ：/system/goods/category/add

* method ：get

#### 输入参数 ：
 参数 |  参数名称  |  类型   | 必传  | 描述
-------------------------------------------- 
  1   |  cateName | String |  Y   | 分类名字
  2   |  sequence | Long   |  Y   | 序列

#### 输出 ：
{
	"code":"0"
	"message":"success" //
}

##### 14，查商品分类准备修改

* url ：/system/goods/category/update/view

* method : get

##### 输入参数 ：
 参数 |  参数名称  |  类型 | 必传  | 描述
-------------------------------------------- 
  1   |  cateId  | Long  |  Y   | 分类id

##### 输出 ：
{
  "code": "0",
  "message": "success",
  "data": {
    "cateId": 1,
    "cateName": "奶乳饮品",
    "sequence": 2
  }
}

##### 备注 ：

#### 15，商品分类修改

* url ：/system/goods/category/update

* method : get

####  输入参数 ：
 参数 |  参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  cateId   | Long   |  Y   | 分类id
  2   |  cateName | String |  Y   | 分类名称
  2   |  seqence  | Long   |  Y   | 序列

#### 输出 ：
{
	"code":"0"
	"message":"success" //
}

#### 备注 ：

#### 16，商品分类删除

* url ：/system/goods/categroy/delete

* method ：get

#### 输入参数 ：
 参数 |  参数名称 |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  ids    | String |  Y   | 

#### 输出 ：
{
	"code":"0"
	"message":"success" //
}

#### 备注 ：

=========================================================================

ipos-ps-web

广告（AdvPositionController）

## 1，广告列表

* url ：/adv/list

* method ：get

## 输入参数 ：
 参数 |  参数名称     |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  userId      | String |  Y   | 用户id
  1   |  storeId     | String |  Y   | 店铺id
  1   |  accessToken | String |  Y   | 请求记录与校验

## 输出 ：
{
  "code": 1,
  "message": "success",
  "data": [
    {
      "type": 0,
      "url": "https://o93qmsoro.qnssl.com/FiyGQTXaiJAGqA11ScCQZgW2aBP0",
      "beginTime": 1483718400000, //开始时间
      "endTime": 1512662400000, //结算时间
      "spacing": 15 //间隔时间
    },{}
  ]
}

## 备注 ：


## 备注 ：

## 2，终端定时同步最新广告

* url ： /adv/update

* method : get

## 输入参数 ：
 参数 |  参数名称   |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  imeCode   | String |  Y   | 

## 输出 ：
{
  "code": 1,
  "message": "success",
  "data": [
 		 {
		"type":Integer //类型
		"url":"" //
		"beginTime":L //开始时间
		endTime:L //结算时间
		spacing:I //间隔时间
		},{}
	]
}

## 备注 ：

=======================================================================

app（AppPackageController）

## 1，app列表

* url ：/app/list

* method ：get

## 输入参数 ：
 参数 |  参数名称      |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  storeId     | Long   |  N   | 店铺id
  2   |  accessToken | String |  N   | 请求的记录与校验

## 输出 ：
{
  "code": 1,
  "message": "success",
  "data": [
    {
      "name": "爱奇艺视频HD",
      "version": "5.3.1",
      "versionCode": 103,
      "icon": "https://o93qmsoro.qnssl.com/da3a019ef9f54a5b881c1d8fda58aad7",
      "url": "https://o93qmsoro.qnssl.com/iqiyi-hd.apk",
      "packageName": "com.qiyi.video.pad",
      "type": 1
    }
  ]
}

## 备注 ：

===============================================================================

倍全通知（BeiquanNotifyController）

### 1，倍全商品app，解绑请求，倍全后台给ipos消息推送

* url : /beiquan/token/notity

* method : get

### 输入参数 ：
 参数 |  参数名称   |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  bqstoreId | Stirng |  Y   | 倍全店铺id
  2   |  salt      | String |  Y   | 签名

### 输出 ：
{
  "code": 1,
  "message": "success"
}

### 备注 ：

### 2，倍全商户端扫码确定后，发送绑定店铺给pos端

* url ： /beiquan/oauth/notity

* method ：get

### 输入参数 ：
 参数 |    参数名称    |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  storeId     | Stirng |  Y   | 店铺id
  2   |  bqStoreId   | String |  Y   | 倍全店铺id
  3   |  bqStoreName | String |  Y   | 倍全店铺名称
  4   |  state       | Integer|  Y   | 授权
  5   |  code        | String |  Y   | 授权码
  6   |  salt        | String |  Y   | 签名

### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "code": "null",
    "message": "null"
  }
}

### 备注 ：

### 3，倍全店铺订单支付状态通知

* url : /beiquan/order/motity

* mrthod : get

### 输入参数 ：
 参数 |  参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  orderSn | Stirng |  Y   | 交易号
  2   |  salt    | String |  Y   | 签名

### 输出 ：
{
	"code":"0"
	"message":"success" //
}

### 备注 ：

=============================================================================

结算单（BillController）

### 1，根据日期查结算单列表数据

* url ：/bill/listByDate

* method ：get
### 输入参数 ：
 参数 | 参数名称 |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  type  | int    |  Y   | 类型
  2   |  date  | String |  Y   | 日期

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "amount": 0,
    "profit": 0,
    "list": []
  }
}

## 备注 ：

### 2，根据结算查商品列表

* url ：/bill/goods/list

* method :get

## 输入参数 ：
 参数 | 参数名称 |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  type  | int    |  Y   | 类型
  2   |  date  | String |  Y   | 日期

## 输出 ：
{
  "code": "0",
  "msg": "success",
  "data": {

 		 }
}
















======================================================================================

商品（GoodsController）

## 1，商品查询

* url ：/goods/search

* method : get

## 输入参数 ：
### 输入参数 ：
 参数 | 参数名称 |  类型  | 必传  | 描述
-------------------------------------------- 
  1   |  q     | Stirng |  Y   | 商品名称

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": [
    {
      "id": 133546,
      "goodsUuid": "15919fa480d-beaed2547c9181",
      "storeId": 34,
      "barcode": "6901028071468",
      "barcodeSegment": null,
      "imageUrl": "http://img.bqmart.cn/data/files/store/51291041c62cbb2d9e160097e984ba2e.jpg",
      "goodsName": "中南海",
      "goodsNamePinyin": "znh",
      "purchasePrice": null,
      "price": 9,
      "cateId": 19,
      "unit": 0,
      "stockNum": 999,
      "stockRestTime": 1482199541367,
      "creationDate": 1482199541000,
      "lastUpdateDate": 1482199541000,
      "isDeleted": 0,
      "synTime": 1482199549965001,
      "salesVolume": null
    },{}
  ]
}

## 备注 ：

### 2，商品分类列表

* url ：/goods/vategory/list

* method ：get

### 输入参数 ：
 参数 | 参数名称 | 类型 | 必传  | 描述
-------------------------------------------- 
  1  | storeId | Long |  Y   | 店铺id

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": [
    {
      "cateId": 27, //分类id
      "cateName": "泉水饮料", //分类名称
      "channel": null, //渠道
      "isDeleted": 0,
      "synTime": 1489044355118002, //同步时间
      "sequence": 1 //序列
    },{}
  ]
}

### 备注 ：

### 3，商品分类数量

* url ：/goods/category/amount

* method :get

### 输入参数 ：

 参数 | 参数名称 | 类型 | 必传  | 描述
-------------------------------------------- 
   1  | storeId | Long |  Y   | 店铺id
   1  | cateId  | Long |  Y   | 分类id

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": 42 //数量
}

## 4，列表

* url ：/goods/toplist

* method ：get

## 输入参数 ：

 参数 | 参数名称 | 类型 | 必传  | 描述
-------------------------------------------- 
  1  | cateId | Long |  Y   | 分类id

## 输出
{
  "code": 1,
  "msg": "",
  "data": [
    {
      "id": 133173, //
      "goodsUuid": "15919fa28b9-be9289fb231f46", //商品编号
      "storeId": 34, //店铺id
      "barcode": "6921168504022", //商品条形码
      "barcodeSegment": null, //
      "imageUrl": "http://img.bqmart.cn/data/files/store/b491e3d4ce0e437cba4f0da27c726ee0.jpg", //图片地址
      "goodsName": "农夫山泉尖叫纤维型运动饮料瓶装550ml", //商品名称
      "goodsNamePinyin": "nfsqjjxwxydylpz550ml", //
      "purchasePrice": 3, //购买价格
      "price": 4, //售价格
      "cateId": 27, //分类ID
      "unit": 0, //单位
      "stockNum": 999, //库存
      "stockRestTime": 1482199540139, //
      "creationDate": 1482199540000, //创建时间
      "lastUpdateDate": 1482634810000, //最后修改时间
      "isDeleted": 0, //是否删除
      "synTime": 1482634810477001, //同步时间
      "salesVolume": null //销售量
    },{}
  ]
}

## 备注 ：

## 4，根据商品编码获取商品

* url : /goods/get

* method : get 

## 输入参数
 参数 |  参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1  | goodsUuod | String |  Y   | 商品编码	

## 输出 :
{
  "code": 1,
  "msg": "",
  "data": {
			id:Long
			goodsUuid:"" //商品编码
			storeId:L //店铺ID
			barcode:"" //条形码
			barcodeSegment:I //
			imageUrl:"" //图片地址
			goodsName:"" //商品名称
			goodsNamePinyin:"" //
			purchasePrice:BigDecmail //购买价格
			price:BigDecmail //价格
			cateId:L //分类id
			unit:Integer //
			stockNum:Integer //库存
			stockRestTime:Long //
			creationDate:Date //创建时间
			lastUpdateDate:Date //最后修改时间
			isDeleted:Integer //是否删除
			synTime:L //同步时间
			salesVolum:Integer //销售量
		}
}	

## 备注 ：

## 5，根据条形码查出商品

* url : /goods/getByBarcode

* method : get

## 输入参数
 参数 |  参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  barcode | String |  Y   | 条形码

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
			id:Long
			goodsUuid:"" //商品编码
			storeId:L //店铺ID
			barcode:"" //条形码
			barcodeSegment:I //
			imageUrl:"" //图片地址
			goodsName:"" //商品名称
			goodsNamePinyin:"" //
			purchasePrice:BigDecmail //购买价格
			price:BigDecmail //价格
			cateId:L //分类id
			unit:Integer //
			stockNum:Integer //库存
			stockRestTime:Long //
			creationDate:Date //创建时间
			lastUpdateDate:Date //最后修改时间
			isDeleted:Integer //是否删除
			synTime:L //同步时间
			salesVolum:Integer //销售量
		}
}

## 备注 ：

## 6，商品列表

* url ：/goods/list

* method ：get

## 输入参数 :
 参数 |  参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  cateId | Long |  Y   | 条形码
  1   |  next   | Long |  Y   | 条形码

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "next": 22,
    "list": [
      {
        "id": 133175, //
        "goodsUuid": "15919fa28e0-beb425056b40ee", //商品编号
        "storeId": 34, //店铺id
        "barcode": "6921168559176", //商品条形码
        "barcodeSegment": null,//
        "imageUrl": "http://img.bqmart.cn/data/files/store/a592798063b5965c4f69581dc5d5518e.jpg", //图片地址
        "goodsName": "农夫山泉饮用天然水4L", // 商品名称
        "goodsNamePinyin": "nfsqyytrs4L",  //
        "purchasePrice": null, //购买价格
        "price": 9, //售价
        "cateId": 27, //分类id
        "unit": 0, //商品单位
        "stockNum": 999, //库存
        "stockRestTime": 1482199540159, //库存重置时间
        "creationDate": 1482199540000, //创建时间
        "lastUpdateDate": 1482199540000, //最后修改时间
        "isDeleted": 0, //是否删除
        "synTime": 1482199541984001, //同步时间
        "salesVolume": null //销售量
      },{}
    ]
  }
}

## 备注 ：

## 7，增加修改商品

* url ：/goods/addOrUpdate

* method ：post

## 输入参数 ：
 参数 |  参数名称       |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  goodUuid      | String     |  N   | 商品编码
  1   |  barcode       | String     |  N   | 条形码
  1   |  goodsName     | String     |  Y   | 商品名称
  1   |  purchasePrice | BigDecmail |  Y   | 采购价
  1   |  price         | BigDecmail |  Y   | 价格
  1   |  cateId        | Long       |  N   | 分类id
  1   |  stockNum      | Integer    |  N   | 库存
  1   |  imageUrl      | String     |  N   | 图片地址
  1   |  unit          | Integer    |  N   | 商品单位

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "goodsUuid": "e8ef01339fe35982f039a327d9681ba6"
  }
}

## 备注 ：

## 8，根据商品编号删除

* url : /goods/del

* method : get 

## 输入参数 ：
 参数 |  参数名称       |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  goodUuid      | String     |  N   | 商品编码

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {}
}

## 备注 ：

### 9，根据商品条形码查商品说明

* url ：/goods/spec/getByBarcode

* method ：get

### 输入参数 ：
 参数 |  参数名称       |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  barcode      | String     |  Y   | 商品条码

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "spuId": 126539, //
    "barcode": "690128591219", // 商品条形码
    "imageUrl": "http://img.bqmart.cn/data/files/store_42/goods_198/small_201412181423184174.jpg", //图片地址
    "goodsName": "怡宝纯净水555ml", // 商品名称
    "cateId": 27, // 分类id
    "isDeleted": 0, // 是否删除
    "price": 0, // 售价
    "quantity": 0 // 数量
  }
}

### 备注 ：

## 10，商品导入模版地址

* url ：/goods/importTemplate

* method ：get

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "url": "https://o93qmsoro.qnssl.com/Ipos商品模板.xls\""
  }
}

## 备注 ：

数据显示（MyDataController）

## 1，店铺销售情况

* url ：/data/dashboard

* method : get

## 输入参数 ：
 参数 |  参数名称       |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  userId      | Long        |  N   | 用户id
  2   |  storeId     | Long        |  N   | 店铺id
  3   |  beginDate   | String      |  N   | 开始时间
  4   |  endDate     | String      |  N   | 结束时间
  5   |  accessToken | accessToken |  N   | 用于请求与验证

## 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "storeId": 34,
    "storeName": "倍全便利店",
    "title": [
      "2017-03-02",
      "2017-03-03",
      "2017-03-04",
      "2017-03-05",
      "2017-03-06",
      "2017-03-07",
      "2017-03-08",
      "2017-03-09"
    ],
    "maxHeight": 100,
    "charts": [
      {
        "name": "总销量",
        "type": "bar",
        "data": [
          0,
          0,
          0,
          0,
          0,
          2,
          7,
          0
        ]
      },
      {
        "name": "线上销售额",
        "type": "line",
        "data": [
          0,
          0,
          0,
          0,
          0,
          0,
          0,
          0
        ]
      },
      {
        "name": "线下销售额",
        "type": "line",
        "data": [
          0,
          0,
          0,
          0,
          0,
          23.9,
          70.2,
          0
        ]
      },
      {
        "name": "总利润",
        "type": "line",
        "data": [
          0,
          0,
          0,
          0,
          0,
          -31.9,
          17.6,
          0
        ]
      }
    ]
  }
}

## 备注 

### 2，列表

* url ：/data/shift/list

* method ：get

### 输入参数 ：
 参数 |  参数名称       |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  userId      | Long      |  N   | 用户id
  2   |  storeId     | Long      |  N   | 店铺id
  3   |  startDate   | beginDate |  Y   | 开始时间
  4   |  endDate     | endDate   |  Y   | 结束时间
  5   |  accessToken | String    |  N   | 用于请求与验证
  6   |  imeCode     | String    |  N   | 

###	 输出 ：
{
  "code": 1,
  "message": "success",
  "data": [
    {
      "storeId": 34, // 店铺id
      "userId": 142, //用户id
      "recordDate": "2017-01-03", //记录时间
      "userName": "黄先生", //用户名
      "loginTime": "2017-01-03 20:20", //登录时间
      "logoutTime": "2017-01-04 14:08", //退出时间
      "offLineAmount": 0, //线下金额
      "onLineAmount": 0, //线上金额
      "cashOffLine": 0, //线下现金
      "aliOffLine": 0, //线下支付宝
      "wechatOffLine": 0, //线下微信
      "unionOffLine": 0, //
      "refundOffLine": 0, //线下退款
      "cashOnLine": 0, //线上现金
      "aliOnLine": 0, // 线上支付宝
      "wechatOnLine": 0 //线上微信
    },{}
  ]
}

### 备注 ：

### 3，本周排名

* url ：/data/sales/rank/date

* method ：get

### 输入参数 ：
 参数 |  参数名称    |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  channel   | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId   | Long    |  N   | 店铺id

### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "rank": 1, //等级
    "totalAmount": 0, //总金额
    "highestAmount": 0, //最高金额
    "countryName": "历下区", //区名称
    "countryCode": "370102" //区域码
  }
}

### 备注 ：

#### 4，按日期查销售额

* url ：/data/sales/simple/info

* method ：get

#### 输入参数 :
 参数 |  参数名称    |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  channel   | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId   | Long    |  N   | 店铺id
  2   |  startDate | String  |  Y   | 开始时间
  2   |  endDate   | String  |  Y   | 结束时间

#### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "totalAmount": 89.1, BigDecmail//销售额
    "totalBills": 5, Integer//总单数
    "totalSales": 9, Integer//总销量
    "totalProfit": -11.9  BigDecmail//总利润
  }
}

#### 备注 ：

#### 5，分渠道销售情况

* url ：/data/sales/channel/info

* method : get

#### 输入参数 ：
 参数 |  参数名称    |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  channel   | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId   | Long    |  N   | 店铺id
  2   |  startDate | String  |  Y   | 开始时间
  2   |  endDate   | String  |  Y   | 结束时间

#### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "offlineAmount": 89.1, BigDecmail //门店销售额
    "onlineAmount": 0, BigDecmail //网店销售和
    "offlineAmountScale": 100, Double //门店销售额占比
    "onlineAmountScale": 0, Double //网店销售额占比
    "offlineSales": 9, Integer //门店销量
    "onlineSales": 0, Integer //网店销量
    "offlineSalesScale": 100, Double //门店销量占比
    "onlineSalesScale": 0, Double //网店销量占比
    "offlineCustomerPrice": 17.82, BigDecmail //门店客单价
    "onlineCustomerPrice": 0 BigDecmail //网店客单价
  }
}

### 备注 ：

#### 6，分类销售占比

* url ：/data/sales/categpry/scale

* method ：get

#### 输入参数 ：
 参数 |  参数名称    |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  channel   | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId   | Long    |  N   | 店铺id
  2   |  startDate | String  |  Y   | 开始时间
  2   |  endDate   | String  |  Y   | 结束时间

#### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": [
    {
      "cateId": 1, Long //分类id
      "cateName": "奶乳饮品", String //分类名称
      "salesAmount": 49, BigDecmail //销售金额
      "salesScale": 55 BigDecmail //销售比例
    },{}
  ]
}

#### 备注 ：

##### 7，排名商品分类

* url ：/date/sales/goods/rank/category

* method ：get

##### 输入参数
 参数 |  参数名称    |   类型      | 必传  | 描述
-------------------------------------------- 
  1   |  channel   | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId   | Long    |  N   | 店铺id
  3   |  startDate | String  |  Y   | 开始时间
  4   |  endDate   | String  |  Y   | 结束时间

##### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": [
    {
      "cateId": 34, Long //分类ID
      "cateName": "整箱购物" String //分类名称
    },{}
  ]
}

#### 8，商品销售排名

* url ：/data/sales/goods/rank

* method ：get

#### 输入参数 ：
 参数 |  参数名称   | 类型    | 必传  | 描述
-------------------------------------------- 
  1   |  channel  | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId  | Long    |  N   | 店铺id
  3   |  startDate| String  |  Y   | 开始时间
  4   |  endDate  | String  |  Y   | 结束时间
  5   |  type     | String  |  Y   | 分类 0:按销售额   1:按销量  2:按周转   3:按毛利率
  6   |  next     | Long    |  Y   | 第几条
  7   |  pageSize | String  |  N   | 每页条数
  8   |  cateId   | Long    |  N   | 分类id

#### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "next": 11,
    "list": [
      {
        "rank": 2, Integer//等级
        "goodsId": 26166, Long//商品id
        "goodsName": "益达至尊金银花味", String //商品名称
        "cateId": 0, Long //分类id
        "cateName": "未分类", String //分类名称
        "sales": 34, Integer //销售量
        "salesAmount": 306, BigDecmail //销售额
        "turnoverDays": 99999, Integer //周转天数
        "grossMargin": 0 Double //总利润
      },{}
    ]
  }
}

#### 备注 ：

#### 9，会员，订单

* url ：/data/member/simple/info

* method ：get

#### 输入参数 ：
 参数 |  参数名称   | 类型    | 必传  | 描述
-------------------------------------------- 
  1   |  channel  | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId  | Long    |  N   | 店铺id

#### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "offlineBuyerNum": 5, Integer //门店消费人数
    "offlineBuyerAddNum": 3, Integer //门店比上周新增消费人数
    "onlineBuyerNum": 0, Integer //网店消费人数
    "onlineBuyerAddNum": 0, Integer //网店比上周偶新增人数
    "totalMemberNum": 4, Integer //总会员数
    "newMemberNum": 0, Integer //新增会员
    "newMemberAddNum": -1, Integer //比上周新增会员数
    "loseMemberNum": 3 Integer //流失会员
  }
}

#### 备注 ：

#### 10，畅销商品困尊预警

* url ：/data/sales/best/warning

* method : get

#### 输入参数
 参数 |  参数名称   | 类型    | 必传  | 描述
-------------------------------------------- 
  1   |  channel  | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId  | Long    |  N   | 店铺id
  3   |  next     | Long    |  Y   | 第几条
  4   |  pageSize | Integer |  N   | 几条

#### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "next": null,
    "list": [
      {
        "goodsId": 279619, Long //商品id
        "goodsName": "ty", String //商品名称
        "stockNum": 40 Long //库存
      },{}
    ]
  }
}

#### 备注 ：

#### 11，滞销商品提醒

* url ：/data/sales/dull/warning

* method ：get

####  输入参数 ：
 参数 |  参数名称   | 类型    | 必传  | 描述
-------------------------------------------- 
  1   |  channel  | Integer |  Y   | 渠道 0:ipos   1:bpos
  2   |  storeId  | Long    |  N   | 店铺id
  3   |  next     | Long    |  Y   | 第几条
  4   |  pageSize | Integer |  N   | 几条

#### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "next": 11,
    "list": [
      {
        "goodsId": 133173, Long//商品id
        "goodsName": "农夫山泉尖叫纤维型运动饮料瓶装550ml", String //商品名称
        "imageUrl": "http://img.bqmart.cn/data/files/store/b491e3d4ce0e437cba4f0da27c726ee0.jpg", String //图片地址
        "stockNum": 999 Integer //库存
      },{}
    ]
  }
}

#### 备注 ：

==================================================================================

订单 （OrderController）

## 1，查可接单状态

* url ：/oeder/storeInfo

* method ：get 

## 输入参数 ：
 参数 |    参数名称     | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId       | Long   |  N  | 渠道 0:ipos   1:bpos
  2   |  storeId      | Long   |  N   | 店铺id
  3   |  acccessToken | Long   |  Y   | 第几条

## 输入参数 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "storeId": 34, Long //店铺id
    "storeName": "倍全便利店", Stirng//店铺名称
    "state": 2, Integer //店铺状态
    "tel": "15510616923", String //店铺联系方式
    "address": "山东省济南市历下区酒仙桥", String //店铺地址
    "businessHours": "08:00-21:00", String //营业时间
    "notice": "欢迎购", String //公告语
    "deliveryAmount": 2, Integer //交易金额
    "postPrice": 2  Integer //运送费
  }
}

## 备注 ：

## 2，更改可接单状态

* url ：/order/upCanOrder

* method : get

## 输入参数 ：
 参数 |    参数名称     | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId      | Long    |  N   | 用户id
  2   |  storeId     | Long    |  N   | 店铺id
  3   |  status      | Integer |  Y   | 店铺状态
  4   |  accessToken | Long    |  N   | 每个请求夫人记录与验证

## 输出 ：
{
  "code": 1,
  "message": "success"
}

## 备注 ：

## 3，查看所有历史订单

* url ：/order/historys

* method : get

## 输入参数 ：
 参数 |    参数名称     | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId      | Long    |  N   | 用户id
  2   |  storeId     | Long    |  N   | 店铺id
  3   |  status      | Integer |  N   | 店铺状态
  4   |  startTime   | String  |  N   | 开始时间
  5   |  endTime     | String  |  N   | 结束时间
  6   |  page        | Long    |  N   | 第几条
  7   |  size        | Integer |  Y   | 每页条数
  8   |  accessToken | String  |  N   | 每个请求夫人记录与验证

## 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "page": 1, Long //第几条
    "size": 1, Integer //每页条数
    "total": 5, Long //总条数
    "list": [
      {
        "orderId": 1779, //Long //订单id
        "code": "14877681700003402001", String //订单号
        "payPrice": 13.8, BigDecmail //总价=商品价格+配送费
        "postPrice": 2, BigDecmail //配送费
        "goods": [
          {
            "barcode": "6935145301061", String //商品条码
            "goodsId": 3427, Long //商品id
            "goodsName": "锐澳混合水果味（宾治）伏特加鸡尾酒（预", String //上面名称
            "goodsPrice": 11.8, BigDecmail //商品价格
            "buyTotalPrice": 11.8, BigDcmail //购买商品价格
            "goodsCount": 1 Integer // 购买数量
          }
        ],
        "status": 2, Integer //店铺状态
        "statusStr": "待送达", String //
        "addrUserName": "测试", String //收货人
        "addrUserMobile": "15510616923", String //收货电话
        "addrInfo": "倍全", String //收货地址
        "postTime": "及时送", String //送货时间
        "totalCount": 1, Integer //订单商品数量
        "remark": "", String //用户备注
        "createTime": "2017-02-22 20:56:16" String //下单时间
      }
    ]
  }
}

## 备注 ：

## 4，查看某一天的订单

* url ：/order/history

* method ：get

## 输入参数 ：
 参数 |    参数名称     | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId      | Long    |  N   | 用户id
  2   |  storeId     | Long    |  N   | 店铺id
  3   |  targetTime  | String  |  Y   | 
  4   |  status      | Integer |  N   | 店铺状态
  5   |  accessToken | String  |  N   | 每个请求夫人记录与验证
  6   |  page        | Integer |  Y   | 第几条
  7   |  size        | Integer |  Y   | 每页条数

## 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "page": 1, Long //第几条
    "size": 1, Integer //每页条数
    "total": 5, Long //总条数
    "list": [
      {
        "orderId": 1779, //Long //订单id
        "code": "14877681700003402001", String //订单号
        "payPrice": 13.8, BigDecmail //总价=商品价格+配送费
        "postPrice": 2, BigDecmail //配送费
        "goods": [
          {
            "barcode": "6935145301061", String //商品条码
            "goodsId": 3427, Long //商品id
            "goodsName": "锐澳混合水果味（宾治）伏特加鸡尾酒（预", String //上面名称
            "goodsPrice": 11.8, BigDecmail //商品价格
            "buyTotalPrice": 11.8, BigDcmail //购买商品价格
            "goodsCount": 1 Integer // 购买数量
          }
        ],
        "status": 2, Integer //店铺状态
        "statusStr": "待送达", String //
        "addrUserName": "测试", String //收货人
        "addrUserMobile": "15510616923", String //收货电话
        "addrInfo": "倍全", String //收货地址
        "postTime": "及时送", String //送货时间
        "totalCount": 1, Integer //订单商品数量
        "remark": "", String //用户备注
        "createTime": "2017-02-22 20:56:16" String //下单时间
      }
    ]
  }
}

## 备注 ：

## 5，查看今天的订单

* url ：／order/today

* method : get

## 输入参数 ：
 参数 |    参数名称     | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId      | Long    |  N   | 用户id
  2   |  storeId     | Long    |  N   | 店铺id
  3   |  status      | Integer |  N   | 店铺状态
  4   |  startTime   | String  |  N   | 开始时间
  5   |  endTime     | String  |  N   | 结束时间
  6   |  page        | Long    |  N   | 第几条
  7   |  size        | Integer |  Y   | 每页条数
  8   |  accessToken | String  |  N   | 每个请求夫人记录与验证

## 输入 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "page": 1, Long //第几条
    "size": 1, Integer //每页条数
    "total": 5, Long //总条数
    "list": [
      {
        "orderId": 1779, //Long //订单id
        "code": "14877681700003402001", String //订单号
        "payPrice": 13.8, BigDecmail //总价=商品价格+配送费
        "postPrice": 2, BigDecmail //配送费
        "goods": [
          {
            "barcode": "6935145301061", String //商品条码
            "goodsId": 3427, Long //商品id
            "goodsName": "锐澳混合水果味（宾治）伏特加鸡尾酒（预", String //上面名称
            "goodsPrice": 11.8, BigDecmail //商品价格
            "buyTotalPrice": 11.8, BigDcmail //购买商品价格
            "goodsCount": 1 Integer // 购买数量
          }
        ],
        "status": 2, Integer //店铺状态
        "statusStr": "待送达", String //
        "addrUserName": "测试", String //收货人
        "addrUserMobile": "15510616923", String //收货电话
        "addrInfo": "倍全", String //收货地址
        "postTime": "及时送", String //送货时间
        "totalCount": 1, Integer //订单商品数量
        "remark": "", String //用户备注
        "createTime": "2017-02-22 20:56:16" String //下单时间
      }
    ]
  }
}

## 备注 ：

## 6，

* url ：/order/newOrderHint

* method : get

## 输入参数 ：
 参数 |    参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId     | Long   |  N   | 用户id
  2   |  storeId    | Long   |  N   | 店铺id
  3   |  imeCode    | String |  N   | 
  4   |  accessToken| String |  N   | 请求的记录与验证

## 输出 ：
{
  "code": 1,
  "message": "success",
  "data": false
}

## 备注 ：

## 6，

* url ：/order/toBeConfirmed

* method : get

## 输入参数 ：
 参数 |    参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId     | Long   |  N   | 用户id
  2   |  storeId    | Long   |  N   | 店铺id
  3   |  imeCode    | String |  N   | 
  4   |  accessToken| String |  N   | 请求的记录与验证

  ## 输出 ：
  {
  "code": 1,
  "message": "success",
  "data": 0
}

## 备注 ：

## 6，取消订单

* url ：/order/toBeConfirmed

* method : get

## 输入参数 ：
 参数 |    参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId     | Long   |  N   | 用户id
  2   |  storeId    | Long   |  N   | 店铺id
  3   |  reason     | String |  Y   | 退货原因
  4   |  accessToken| String |  N   | 请求的记录与验证

## 输出 ：
{
  "code": 1,
  "message": "success"
}

## 备注 ：

## 7，设为无效订单

* url ：/order/invalid

* method : get

## 输入参数 ：
 参数 |    参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId     | Long   |  N   | 用户id
  2   |  storeId    | Long   |  N   | 店铺id
  3   |  reason     | String |  Y   | 退货原因
  4   |  accessToken| String |  N   | 请求的记录与验证

## 输出 ：
{
  "code": "101001",
  "msg": "用户已取消订单",
  "data": {}
}

## 备注 ：

## 8，确认订单

* url ：/order/confirm

* method : get

## 输入参数 ：
 参数 |    参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId     | Long   |  N   | 用户id
  2   |  orderId    | Long   |  Y   | 店铺id
  3   |  accessToken| String |  N   | 请求的记录与验证

## 输出 ：
{
  "code": 1,
  "message": "success"
}

## 备注 ：

## 9，完成订单

* url ：/order/confirm

* method : get

## 输入参数 ：
 参数 |    参数名称  | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  userId     | Long   |  N   | 用户id
  2   |  orderId    | Long   |  Y   | 店铺id
  3   |  accessToken| String |  N   | 请求的记录与验证

## 输出 ：
{
  "code": 1,
  "message": "success"
}

## 备注 ：

==============================================================================

七牛（QiniuUploadController）

## 1，

* url ：/qiniu/uptoken

* method :get

## 输入参数 ：无

## 输出 ：
{
  "uptoken": "az4AJ4iMNUywZfow3DNQiezV2AyRyWH14MoTsqMo:ETppXrpbtITr58YHPkUiUfW8SAw=:eyJzY29wZSI6ImJlaXF1YW4iLCJkZWFkbGluZSI6MTQ4OTEzMTMwOX0="
}

## 2，

* url ：/qiniu/uptoken/new

* method ：get

## 输入参数 ：

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "uptoken": "az4AJ4iMNUywZfow3DNQiezV2AyRyWH14MoTsqMo:_mtTGKoLHbQqJlJa3izPgWnBLfs=:eyJzY29wZSI6ImJlaXF1YW4iLCJkZWFkbGluZSI6MTQ4OTEzMTMzN30="
  }
}

## 备注 ：

========================================================================

销售 （SellController）

### 1，

* url : /shoppingcart/enterAndAdd

* method : get

### 输入参数 ：
 参数 |    参数名称     | 类型   | 必传  | 描述
-------------------------------------------- 
  1   |  barcode      | Stirng  |  Y   | 条形码
  2   |  goodsName    | String  |  Y   | 商品名称
  3   |  price        | String  |  Y   | 价格
  4   |  purchasePrice| String  |  Y   | 进价
  5   |  unit         | Integer |  Y   | 商品单位

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "goodsAmount": 8.8, BigDecmail //商品名称
    "goods": {
      "id": null, Long //
      "billGoodsUuid": null, String //
      "billUuid": null, String //
      "storeId": 34, Long //店铺id
      "goodsUuid": "43e52c29a33c1652ba480a2d4bc2a09a", String //商品uuid
      "type": 1, Integer //类型
      "barcode": "6902538004045", String //商品条形码
      "imageUrl": null, String //图片地址
      "goodsName": "汤达人", String //商品名称
      "cateId": 0, Long //分类id
      "purchasePrice": 7.7, BigDecmail //进价
      "price": 8.8, BigDecmail //价格
      "quantity": null, Integer //数量
      "weight": 1, Integer //重量
      "unit": 1, Integer //单位
      "profit": null, BigDecmail //利润
      "creationDate": 1489128457993, Stirng //创建时间
      "synTime": 1489128457993, String //同步时间
      "amount": 8.8 BigDecmail //总价
    }
  }
}

## 备注 ：

### 2，购物车增加商品

* url ：/shoppingcart/goods/incr

* method : get

### 输入参数 ：
 参数 |  参数名称   | 类型   | 必传  | 描述
-------------------------------------------- 
  1  |  goodsUuid | Stirng |  Y   | 商品uuid唯一

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "goodsAmount": 0,
    "goods": {
    			"id":"1" Long //
    			"billGoodsUuid":"12345678" String //结算商品uuid
    			"billUuid":"1568761a1f0-9fa4f31f4022b5" // 结算uuid
    			"storeId": 34 Long //店铺id
    			"goodsUuid":"155960fbfb1-9d30717bd0ec44" String //商品uuid
    			"type":1 Integer //类型
    			"barcode":"6901285991219" String //条形码
    			"imageUrl":"wdf" String //图片地址
    			"goodsName":" 汤达人" String //商品名称
    			"cateId":27 Long //分类id
    			"purchasePrice":"8.8" BigDecmail //进价
    			"price":"8.8" BigDecmail //价格
    			"quantity":33 Integer //数量
    			"weight":2.2 Double //重量
    			"unit":2 Integer //单位
    			"profit": 0.9 BigDecmail //利润
    			"creationDate": 2017-2-2 Date //创建日期
    			"synTime":123456789 Long //同步时间
  			}
  }
}

### 备注 ：

### 3，修改购物车商品 

* url ：/shopping/goods/update

* method : get

### 输入参数 ：
 参数 |  参数名称   | 类型   | 必传  | 描述
-------------------------------------------- 
  1  |  goodsUuid | Stirng |  Y   | 商品uuid唯一
  2  |  weight    | Double |  Y   | 重量

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "goodsAmount": 0,
    "goods": {
        		"id":"1" Long //
    			"billGoodsUuid":"12345678" String //结算商品uuid
    			"billUuid":"1568761a1f0-9fa4f31f4022b5" // 结算uuid
    			"storeId": 34 Long //店铺id
    			"goodsUuid":"155960fbfb1-9d30717bd0ec44" String //商品uuid
    			"type":1 Integer //类型
    			"barcode":"6901285991219" String //条形码
    			"imageUrl":"wdf" String //图片地址
    			"goodsName":" 汤达人" String //商品名称
    			"cateId":27 Long //分类id
    			"purchasePrice":"8.8" BigDecmail //进价
    			"price":"8.8" BigDecmail //价格
    			"quantity":33 Integer //数量
    			"weight":2.2 Double //重量
    			"unit":2 Integer //单位
    			"profit": 0.9 BigDecmail //利润
    			"creationDate": 2017-2-2 Date //创建日期
    			"synTime":123456789 Long //同步时间
			}
  }
} 

### 备注 ：

### 4，

* url ：／shoppingcart/goods/decr

* method  ： get

### 输入参数 ：
 参数 |  参数名称   | 类型   | 必传  | 描述
-------------------------------------------- 
  1  |  goodsUuid | Stirng |  Y   | 商品uuid唯一

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "goodsAmount": 0,
    "goods": {
        		"id":"1" Long //
    			"billGoodsUuid":"12345678" String //结算商品uuid
    			"billUuid":"1568761a1f0-9fa4f31f4022b5" // 结算uuid
    			"storeId": 34 Long //店铺id
    			"goodsUuid":"155960fbfb1-9d30717bd0ec44" String //商品uuid
    			"type":1 Integer //类型
    			"barcode":"6901285991219" String //条形码
    			"imageUrl":"wdf" String //图片地址
    			"goodsName":" 汤达人" String //商品名称
    			"cateId":27 Long //分类id
    			"purchasePrice":"8.8" BigDecmail //进价
    			"price":"8.8" BigDecmail //价格
    			"quantity":33 Integer //数量
    			"weight":2.2 Double //重量
    			"unit":2 Integer //单位
    			"profit": 0.9 BigDecmail //利润
    			"creationDate": 2017-2-2 Date //创建日期
    			"synTime":123456789 Long //同步时间
			}
  }
}

### 备注 ：

#### 5，修改购物车价格

* url ：/shoppingcart/goods/change/price

* method ：get

#### 输入参数 ：
 参数 |  参数名称   | 类型      | 必传  | 描述
-------------------------------------------- 
  1  |  goodsUuid | Stirng    |  Y   | 商品uuid唯一
  2  |  price     | BigDecmail|  Y   | 价格

#### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "goodsAmount": 0,
    "goods": {
        		"id":"1" Long //
    			"billGoodsUuid":"12345678" String //结算商品uuid
    			"billUuid":"1568761a1f0-9fa4f31f4022b5" // 结算uuid
    			"storeId": 34 Long //店铺id
    			"goodsUuid":"155960fbfb1-9d30717bd0ec44" String //商品uuid
    			"type":1 Integer //类型
    			"barcode":"6901285991219" String //条形码
    			"imageUrl":"wdf" String //图片地址
    			"goodsName":" 汤达人" String //商品名称
    			"cateId":27 Long //分类id
    			"purchasePrice":"8.8" BigDecmail //进价
    			"price":"8.8" BigDecmail //价格
    			"quantity":33 Integer //数量
    			"weight":2.2 Double //重量
    			"unit":2 Integer //单位
    			"profit": 0.9 BigDecmail //利润
    			"creationDate": 2017-2-2 Date //创建日期
    			"synTime":123456789 Long //同步时间
			}
  }
}

#### 备注 ：

## 6，

* url ：/shoppingcart/addmoney

* method : get

## 输入参数 ：
 参数 |  参数名称   | 类型      | 必传  | 描述
-------------------------------------------- 
  1  |  goodsUuid | Stirng    |  Y   | 商品uuid唯一
  2  |  price     | BigDecmail|  Y   | 价格

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "goodsAmount": 8.8,
    "goods": {
      "id": null, Long //
      "billGoodsUuid": null, String //
      "billUuid": null, String //
      "storeId": 34, Long //
      "goodsUuid": "1559653fcf5-9e29b3ec0eeed3", String //
      "type": 2, Integer //
      "barcode": null, String //
      "imageUrl": null, String //
      "goodsName": null, String //
      "cateId": null, Long //
      "purchasePrice": null, BigDecmail //
      "price": 8.8, BigDecmail //
      "quantity": 1, Integer //
      "weight": 1, Integer //
      "unit": 0, Integer //
      "profit": null, BigDecmail //
      "creationDate": 1489131944491, Long //
      "synTime": 1489131944491, Long //
      "amount": 8.8 BigDecmail //
    }
  }
}

## 备注 ：

## 7，

* url ：/shoppingcart/change

* method : get

## 输入参数 ：
 参数 | 参数名称 | 类型   | 必传  | 描述
-------------------------------------------- 
  1  |  type   | Stirng |  Y   | 类型
  2  |  cart   | String |  Y   | 购物车

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
  			"amount":8.8 BigDecmail //价格
          }
}

## 8，购物车列表

* url ：/shoppingcart/list

* method : get

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "goodsAmount": 0,
    "amount": null,
    "change": null,
    "discountPct": null,
    "paymentType": null,
    "wipe": null,
    "list": []
  }
}

## 备注 ：

## 9，清空购物车

* url ：/shoppingcart/clear

* method :get

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {}
}

## 备注 ：

## 10，

* url ：/bill/open

* method : get

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "amount": 0,
    "change": null
  }
}

## 备注 ：

## 11，

* url ：/bill/change

* method : get 

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "amount": 0,
    "change": null
  }
}

## 备注 ：

## 12，

* url ：pay/changeAmount

* method : get

## 输入参数 ：
 参数 | 参数名称 | 类型    | 必传  | 描述
-------------------------------------------- 
  1  |  amount  | Stirng |  Y   | 金额

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "amount": 8.8,
    "change": null
  }
}

## 备注 ：

## 13，

* url ：/pay/changePayment

* method : get 

## 输入参数 ：
 参数 | 参数名称 | 类型  | 必传  | 描述
-------------------------------------------- 
  1  |  type  | int    |  Y   | 类型
  2  |  cash  | Stirng |  Y   | 现金金额

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "amount": 0,
    "change": 11
  }
}

## 备注 ：

## 14，

* url ：/pay/discount

* method ：get

## 输入参数 ：
 参数 |  参数名称    | 类型  | 必传  | 描述
-------------------------------------------- 
  1  |  discountNum | int  |  Y   | 类型

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "amount": 0,
    "change": null
  }
}

## 备注 ：

## 15，

* url ：/pay/wipe

* mrthod : get 

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "amount": 0,
    "change": null
  }
}

## 备注 ：

### 17，验证优惠卷

* url ：/pay/coupon/verify

* method : get

### 输入参数：
 参数 |  参数名称    | 类型  | 必传  | 描述
-------------------------------------------- 
  1  |  baskets    | String  |  Y   | 购物车
  2  |  couponCode | Stirng  |  Y   | 优惠卷条码

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "couponId": 1,  Long//
    "couponCode": "000000001300" String //
    "rules":""  String //
    "effectTime": "2016-09-29" String //
    "price":"8.8" BigDecmail //
    "title": "" String //
  }
}

### 备注 ：

### 18，

* url ：/pay/pos/commit

* method ：get

### 输入参数 ：
 参数 |  参数名称    |  类型   | 必传  | 描述
-------------------------------------------- 
  1  |  storeId     | Long   |  N   | 店铺id
  2  |  userId      | Long   |  N   | 用户id
  3  |  vipNumber   | Stirng |  N   | 
  4  |  type        | Integer|  Y   | 类型
  5  |  payType     | Integer|  Y   | 支付类型1 现金, 2 支付宝, 3 微信支付,4刷卡,5 面对面付款(倍全pos专用), 6 微信扫码支付(商家扫用户), 7京东扫码支付, 8 支付宝条码支付												(商家扫用户)
  6  |  baskets     | Stirng |  Y   | 购物车
  7  |  stockAdd    | Integer|  Y   | 
  8  |  cash        | Stirng |  N   | 现金
  9  |  wipe        | boolean|  N   | 
  10 |  discountNum | Integer|  N   | 折扣
  11 |  couponCode  | Stirng |  N   | 优惠卷条码
  12 |  payStatus   | Integer|  N   | 支付是否完成  默认已经支付


库存（StockController）

### 1，增加商品

* url ：/stock/goods/add

* method : get 

### 输入参数 ：
 参数 |  参数名称   |  类型   | 必传  | 描述
-------------------------------------------- 
  1  |  type      | Integer  |  Y   | 店铺id
  2  |  goodsUuid | String   |  Y   | 商品uuid

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "categoryNum": 0,
    "quantity": 0,
    "goodsAmount": 0,
    "goods": {
    	"stockGoodsId":0, Long //
    	"stockId":0, Long//
    	"storeId":0, Long//
    	"goodsUuid":"1559614fd28-9d560f2ebd76be", String//
    	"barcode":"4891599366808", String //
    	"imageUrl":"wwww.baidu.com", String //图片地址
    	"goodsName":"汤达人", String//商品名称
    	"purchasePrice":"8.8", BigDecmail //进价
    	"quantity":0 Integer, //数量
    	"weight":2.2 Double, //重量
    	"unit":0 Integer, //单位
    	"date":2016-06-06, Date //时间
    	"price":"8.88", BigDecmail //售价
    	"stockNum":0, Integer //库存
    	"cateId":0 Long //分类id
	}
  }
}
 
### 备注 ：

### 2，增加商品

* url ：/stock/goods/incr

* method : get 

### 输入参数 ：
 参数 |  参数名称   |  类型    | 必传  | 描述
-------------------------------------------- 
  1  |  type      | Integer  |  Y   | 店铺id
  2  |  goodsUuid | String   |  Y   | 商品uuid

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "quantity": 0,//商品数量
    "goodsAmount": 0, //商品金额
    "qty":0 Integer, //数量
    "weight":0 Integer, //重量
    "amount"0 BigDecmail //总金额
  }
}

### 备注 ：

### 3，修改商品

* url ：/stock/goods/update

* method : get 

### 输入参数 ：
 参数 |  参数名称    |  类型   | 必传  | 描述
-------------------------------------------- 
  1  |  type      | Integer  |  Y   | 店铺id
  2  |  goodsUuid | String   |  Y   | 商品uuid
  3  |  weight    | Double   |  Y   | 商品重量

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "quantity": 0,//商品数量
    "goodsAmount": 0, //商品金额
    "qty":0 Integer, //数量
    "weight":0 Integer, //重量
    "amount"0 BigDecmail //总金额
  }
}

### 备注 ：

### 3，修改商品

* url ：/stock/goods/decr

* method : get 

### 输入参数 ：
 参数 |  参数名称    |  类型   | 必传  | 描述
-------------------------------------------- 
  1  |  type      | Integer  |  Y   | 店铺id
  2  |  goodsUuid | String   |  Y   | 商品uuid

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "quantity": 0,//商品数量
    "goodsAmount": 0, //商品金额
    "qty":0 Integer, //数量
    "weight":0 Integer, //重量
    "amount"0 BigDecmail //总金额
  }
}

### 备注 ：

## 4，列表 

* url ：/stock/goods/list

* method : get

## 输入参数 ：
 参数 |  参数名称 |  类型   | 必传  | 描述
-------------------------------------------- 
  1  |  type    | Integer |  Y   | 类型
  2  |  stockId | Long    |  Y   | 

## 输出 ：    
{
  "code": 1,
  "msg": "",
  "data": {
  "list":[
  		{
  		"stockGoodsId":0, Long //
    	"stockId":0, Long//
    	"storeId":0, Long//
    	"goodsUuid":"1559614fd28-9d560f2ebd76be", String//
    	"barcode":"4891599366808", String //
    	"imageUrl":"wwww.baidu.com", String //图片地址
    	"goodsName":"汤达人", String//商品名称
    	"purchasePrice":"8.8", BigDecmail //进价
    	"quantity":0 Integer, //数量
    	"weight":2.2 Double, //重量
    	"unit":0 Integer, //单位
    	"date":2016-06-06, Date //时间
    	"price":"8.88", BigDecmail //售价
    	"stockNum":0, Integer //库存
    	"cateId":0 Long //分类id
  		},{}
  	]
  	}
}

## 备注 ：

店铺（StoreController）

## 1，登录

* url ：/store/login

* method : get

## 输入参数 ：
 参数 |  参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1  |  imeCode  | String |  Y   | 
  2  |  userName | String |  Y   | 用户名
  3  |  password | Stirng |  Y   | 密码

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "creationDate": 1479900980000, Long //创建时间
    "isDeleted": 0, Integer //是否删除
    "lastUpdateDate": 1479900980000, Long //最后修改时间
    "mobile": null, String //用户登录名
    "permissionCodes": "11,12,13,21,22,31,32,41,51,52,53,54,61,71,72,81,91,92,101,111,121,131,141", String //
    "personName": "小白", String //店主名称
    "phoneMobile": "15510616923", String //联系电话
    "storeId": 34, Long //店铺id
    "synTime": 1479900979744001, Long //同步时间
    "type": 1, Integer //
    "userId": 68, Long //用户id
    "username": null, String //用户名
    "token": "209a82ef1f141a4fb13cc0985dccbcd237bed45e4250ef349fe9354b1e32bcf615acfabdb19"
  }
}

## 2，手机端登录

* url ：/store/mlogin

* method : get

## 输入参数 ：
 参数 |  参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1  |  userName | String |  Y   | 用户名
  2  |  password | Stirng |  Y   | 密码

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "creationDate": 1479900980000,
    "isDeleted": 0,
    "lastUpdateDate": 1479900980000,
    "mobile": null,
    "permissionCodes": "11,12,13,21,22,31,32,41,51,52,53,54,61,71,72,81,91,92,101,111,121,131,141",
    "personName": "小白",
    "phoneMobile": "15510616923",
    "storeId": 34,
    "synTime": 1479900979744001,
    "type": 1,
    "userId": 68,
    "username": null,
    "token": "6f632786a33d2dd3ed529c65bbdf6e6f99c68b8e8201ede3102e4f615bf4b66b15acfb75455"
  }
}

## 备注 ：

### 3，地区列表

* url ：/store/region/list

* method : get

### 输入参数 ：
 参数 |  参数名称 |  类型   | 必传  | 描述
-------------------------------------------- 
  1  |  type    | Integer |  Y   | 类型
  2  |  pCode   | Stirng  |  Y   | 编码

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": [
    {
      "code": "110000",
      "name": "北京市"
    },{}
  ]
}

### 备注 ：

### 4，发送验证码

* url ：/store/checkcode/send

* method : get

## 输入参数 ：
 参数 |  参数名称    |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | phoneMobile | String |  Y   | 联系方式

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": "7716"
}

## 备注 ：

### 4，找回密码发送验证码

* url ：/store/pwdfind/sendcode

* method : get

### 输入参数 ：
 参数 |  参数名称    |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | phoneMobile | String |  Y   | 联系方式

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": "7726"
}

### 备注 ：

## 5，查店铺

* url ：/store/get

* method : get

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "storeId": 34, Long //店铺id
    "state": 2, Integer //店铺状态
    "storeName": "倍全便利店", String //店铺名称
    "tel": "15510616923", String //电话
    "provinceCode": "370000", String //省编码
    "cityCode": "370100", String //城市编码
    "countyCode": "370102", String //区编码
    "address": "山东省济南市历下区", String //地址详情
    "addressCode": "370000,370100,370102", String //地址详情对应的编码
    "streetName": "酒仙桥", String //街道名称
    "startTime": "08:00", String //营业开始时间
    "endTime": "21:00", String //结束营业时间
    "deliveryArea": "8", String //
    "deliveryAmount": 2, BigDecmail //交易金额
    "postPrice": 2, BigDemail //邮费
    "notice": "欢迎购", String //店铺公告
    "bindDevice": false, 
    "qrCode": "https://o93qmsoro.qnssl.com//Fu8u75Pl9SxYz2zYbBydwkFQS4il?qrcode/1/level/H",
    "qrCodeZfb": "https://o93qmsoro.qnssl.com/FgnFIwx44iu0xwKYtKYKMJl_MFYy?imageView2/1/w/500/q/100",
    "qrCodeWx": "https://o93qmsoro.qnssl.com/FkhLqgCj1F1BuA2i-qZdoWo-zqps?imageView2/1/w/500/q/100",
    "qrCodeDown": "https://o93qmsoro.qnssl.com//Fv1Q-gZmghSAonWMjq5Sf1rxlHkF?qrcode/1/level/H",
    "showInfo": true,
    "imeCode": "",
    "channel": null,
    "creationDate": 1479900980000,
    "lastUpdateDate": 1489055602000,
    "synTime": 1489544262882001,
    "qrCodePromotion": null,
    "qrCodePromotionUrl": "https://o93qmsoro.qnssl.com//FrsTGxYwdnZqJlS8pgoxU3uW4DfP?qrcode/1/level/H",
    "bqStoreOpenId": null,
    "bqStoreAccessToken": null
  }
}

## 备注：

## 6，修改店铺信息

* url ：/store/update

* method : post

## 输入参数 ：
 参数 |  参数名称    |  类型   | 必传  | 描述
-------------------------------------------- 
  1  |  storeName   | String |  Y   | 店铺名称
  2  |  addressCode | Stirng |  Y   | 地址编码
  3  |  streeName   | String |  Y   | 街道名称
  4  |  notice      | Stirng |  Y   | 店铺公告

## 输出 ：
{
  "code": 1,
  "msg": "",
}

## 备注 ：

### 7，验证会员

* url ：/store/member/verify

* method : get

### 输入参数 ：
 参数 |  参数名称    |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | phoneMobile | String |  Y   | 联系方式

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data":{
  	"userId":1, Long //
  	"mobile":"12345678912"  String //
  }
}

### 备注 ：

### 8，优惠卷列表

* url ：/store/coupon/list

* method : get

### 输入参数 ：
 参数 | 参数名称 |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | next    | Long   |  Y   | 第几条

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "next": null,
    "list": [
      {
        "storeCouponId": 28, Long //店铺优惠卷id
        "source": 1, Integer //来源 0.系统发放（系统直接发给用户的） 1.店铺发放   2.系统发给店铺由店铺发给用户   3.系统作为奖励发给店铺的优惠券
        "title": "通用优惠券", Stirng //优惠卷标题
        "useWay": 0, Integer//使用方式    0.通用券    1.线上使用券   2.店铺使用券
        "totalNumber": 603, Integer //总数量
        "sendNumber": 7, Integer //已发放数量
        "denomination": "1元", String //优惠卷金额
        "status": 1 Integer //优惠卷状态 未开始0    已开始1   已发完2    已过期3    已取消4
      },{}
    ]
  }
}

### 备注 ：

### 9，优惠卷详情 ：

* url ：/store/coupon/info

* method : get

### 输入参数 ：
 参数 | 参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | couponId | Long   |  Y   | 优惠卷id

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "storeCouponId": 1, Long //优惠卷id
    "source": 1, Integer //来源 0.系统发放（系统直接发给用户的） 1.店铺发放   2.系统发给店铺由店铺发给用户   3.系统作为奖励发给店铺的优惠券
    "sourceDesc": "通用优惠券", String //
    "title": "通用优惠券", Stirng //优惠卷标题
    "useWay": 0, Integer //使用方式    0.通用券    1.线上使用券   2.店铺使用券
    "totalNumber": 100, Integer //优惠卷的总数量
    "totalPrice": 500, BigDecmail //优惠卷的总金额
    "sendNumber": 2, Integer //已发放的数量
    "sendPrice": 10, BigDecmail //已发放的金额
    "useNumber": 0, Integer //使用过的数量
    "usePrice": 0, BigDevmail //使用过的金额
    "denomination": "5元", String //面额
    "beginTime": null, String //开始营业时间
    "endTime": null, String //营业结束时间
    "effectDays": 30, Integer //有效期
    "rules": "20元以上可用\n", String //使用条件
    "getRules": "赠送给全部会员", Stirng //
    "status": 4 Integer //优惠卷状态 未开始0    已开始1   已发完2    已过期3    已取消4
  }
}

### 备注 ：

### 10，成就认为完成列表

* url ：/store/attain/list

* method : get

### 输出参数 ：
 参数 | 参数名称 |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | next    | Long   |  Y   | 第几条

### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "next": null,
    "list": [
      {
        "attainId": 1, Long //成就id
        "name": "开张大吉", String //
        "currentLevel": 1, Integer //
        "totalLevel": 1, Integer //
        "iconUrl": "https://o93qmsoro.qnssl.com/FqL56bNX94_XM74MMSYstX2vTIPr", String //
        "recordId": null, Long //
        "status": 2, Integer //
        "currentTask": {
          "behaviors": [
            {
              "totalNum": 1, 
              "behaviorId": 1,
              "currentNum": 1,
              "title": "首次创建优惠券"
            },{}
          ],
          "taskId": 1
        },
        "reward": {
          "rewardId": 1,
          "name": "开启广告播放",
          "type": 2
        }
      }
    ]
  }
}

### 备注 ：

#### 11，奖励列表

* url ：/store/reach/reward/list

* method ：get

#### 输入参数 ：
 参数 | 参数名称 |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | next    | Long   |  Y   | 第几条

#### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "next": null,
    "list": [
      {
        "rewardRecordId": 36,
        "title": "广告收入",
        "type": 2,
        "desc": ""
      },{}
    ]
  }
}

#### 备注 ：

#### 12，广告收入列表

* url ：/store/adv/income/list

* method : get

#### 输入参数 ：
 参数 | 参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | storeId  | Long    |  Y   |  店铺id
  2  | next     | Integer |  Y   | 第几条
  3  | pageSize | Integer |  Y   | 每页条数

#### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "next": 1, Integer //
    "list": [
    	{
    		"date":"2017-01-01", String //
    		"income":"" String //
    	},{}
    ]
  }
}

#### 备注 ：

#### 13，全球购收入列表

* url ：/store/global/income/list

* method : get

#### 输入参数 ：
 参数 | 参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | storeId  | Long    |  Y   |  店铺id
  2  | next     | Integer |  Y   | 第几条
  3  | pageSize | Integer |  Y   | 每页条数

#### 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "next": 1, Integer //
    "list": [
    	{
    		"date":"2017-01-01", String //
    		"income":"" String //
    	},{}
    ]
  }
}

#### 备注 ：

### 14，发送修改奖励发放账户的验证码

* url ：/store/changeCardCode/send

* method : get

### 输入参数 ：无

### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "phoneMobile": "15510616923"
  }
}

#### 备注 ：

#### 15，奖励列表

* url ：/store/reward/income/list

* method : get

#### 输入参数 ：
 参数 | 参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | storeId  | Long    |  Y   |  店铺id
  2  | next     | Integer |  Y   | 第几条
  3  | pageSize | Integer |  Y   | 每页条数

#### 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "next": null,
    "list": [
    	{
    		"title":"标题", String //
    		"source":1, Integer // 
    		"date":"", Stirng //
    		"income":"" //
    	},{}
    ],
    "totalPay": "0.00", String //
    "waitPay": "0.00" String //
  }
}

## 备注 ：

## 16，天气预报

## url ：/store/weather

## method : get

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "message": "success",
  "data": {
    "temp":"4" String //温度
    "weather":"晴" String //天气
    "city":"北京市" String //城市
  }
}

## 备注 ：

==================================================================================================================================

供应商（SupplierController）

## 1，增加或修改

* url ：/supplier/addOrUpdate

* method : get

## 输入参数 ：
 参数 | 参数名称  |  类型  | 必传  | 描述
-------------------------------------------- 
  1  | supplierId| Long   |  Y   | 供应商id
  2  | name      | String |  Y   | 供应商名称
  3  | tel       | String |  Y   | 联系方式

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
    "supplierId": 15, Long //供应商id
    "storeId": 34, Long //店铺id
    "supplierName": "蒙牛", String //供应商名称
    "tel": "13639334635" String //联系方式
  }
}

## 备注 ：

## 2，供应商列表

* url : /supplier/list

* method : get

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": [
    {
    "supplierId": 15, Long //供应商id
    "storeId": 34, Long //店铺id
    "supplierName": "蒙牛", String //供应商名称
    "tel": "13639334635" String //联系方式
    },{}
  ]
}

## 备注 ：

=====================================================================

同步（SysController）

### 1、心跳接口

* url： /sys/heartbeat

* method : post

##### 输入参数：
  参数 | 参数名称 | 类型 | 必传 | 描述 
 -------------------------------------  
   1  |imeCode  | Long |  Y  | 机器序列号
   2  |storeId  | Long |  Y  | 店铺id

##### 输出：

{
	time:148229298229292,//
	pullData:{}
}


#### 备注 ：



## 2、上传接口

* url： /sys/synUp

* method : post

##### 输入参数：
 参数 | 参数名称 | 类型   | 必传 | 描述 
 ----------------------------------------
  1  | name    | String | Y | 表名称
  2  | data    | String | Y | 上传json数据

## 输出：

{
	
}


## 备注 ：



### 3、下载接口

* url： /sys/synDown

* method : get

##### 输入参数：
 参数 | 参数名称 | 类型   | 必传 | 描述 
 ----------------------------------------
   1 | name    | String | Y   | 表名称
   2 | synTime | Long   | Y   | 同步时间

##### 输出：

{
	根据不同name返回不同的列表[]
}


#### 备注 ：



### 4、检测更新

* url： /sys/checkUpdate

* method : get

##### 输入参数：
 参数 | 参数名称 | 类型   | 必传 | 描述 
---------------------------------------
  1  | version | String |  Y  | 表名称
  2  | imeCode | String |  N  | 机器序列号
  3  | storeId | Long   |  N  | 店铺id
  4  | channel | String |  N  | 渠道

##### 输出：

{
	version:"3.0",//版本
	url:"http://www.baidu.com/url",//下载链接
}


#### 备注 ：



#### 5、同步倍全数据

* url： /sys/sync/bqinfo/manual

* method : get

#### 输入参数：
 参数 | 参数名称 | 类型   | 必传 | 描述 
--------------------------------------------------
  1  | skus    | String | Y   | 商品条码,多个sku拼接用","
  2  | openId  | String | Y   | 开放品台分配的店铺openid
  3  | storeId | Long   | Y   | 店铺id

#### 输出：

{
	
}

#### 备注 ：

用户（UserController）

## 1，用户列表

* url : /user/list

* method : get

## 输入参数 ：无

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": [
    {
      "userId": 68, Long //用户id
      "storeId": 34, Long //店铺id
      "phoneMobile": "15510616923", String //联系方式
      "username": null, String //用户名
      "password": null, String //密码
      "personName": "小白", String //店铺名称
      "mobile": null,
      "type": 1,
      "permissionCodes": "11,12,13,21,22,31,32,41,51,52,53,54,61,71,72,81,91,92,101,111,121,131,141",
      "creationDate": 1479900980000, Long //创建时间
      "lastUpdateDate": 1479900980000,
      "isDeleted": 0,
      "synTime": 1479900979744001
    },{}
  ]
}

## 备注 ：

## 2，增加或更新用户信息

* url ：/user/addOrUpdate

* method : post

## 输入参数 ：
 参数 | 参数名称   |  类型   | 必传 | 描述 
--------------------------------------------------
  1  | userId     | Long   | Y   | 用户id
  2  | mobile     | String | Y   | 手机号
  3  | username   | String | Y   | 用户名
  4  | password   | String | Y   | 密码
  5  | personName | String | Y   | 联系人

## 输出 ：
{
  "code": 1,
  "msg": "",
  "data": {
 	userId:100,//用户id
	storeId:10,//店铺id
	phoneMobile:"18810955818",//用户手机号
	username:"小明",//用户名
	password:"haudi729238dajancja8383",//密码
	personName:"小明",//姓名
	mobile:"18810955818",//电话
	permissionCodes:"41,51,61,101,121,131",//权限code
	creationDate:"2017-01-01",//创建时间
	lastUpdateDate:"2017-01-01",//最后更新时间
	isDeleted:0,//标记删除
	synTime:147283838182883883,//同步时间
  }
}

## 备注 ：

## 3、删除用户（员工）

* url： /user/del

* method : post

##### 输入参数：
 参数 | 参数名称 | 类型 | 必传 | 描述 
 ----------------------------------
  1  | userId  | Long | Y   | 用户id

## 输出：

{
	
}

	
## 备注 ：


## 4、用户权限

* url： /user/permissionCodes

* method : post

## 输入参数：无 

## 输出：

{
	permissionCodes:"41,51,61,101,121,131",//权限code
	personName:"小明",//姓名
}

	
## 备注 ：































































### 1，购物车商品列表

* url ：/api/basket/goods

* method ：get

#### 输入参数 ：
 参数  |   参数名称  |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | storeId    |  Long   |  Y  | 店铺id
  2   | userId     |  Long   |  Y  | 用户id
  3   | accessToken|  String |  Y  | 验证

##### 输出：
{
	code:0
	message:"" //
	data:
		[
			{
				channel://渠道
				channelName:""//渠道名称
				channlItems:
					[
						{
							storeId:L//店铺id
							goodsId:L//商品id
							specId:L//全球购商品id
							goodsName:""//商品名称
							imageUrl:""//地址
							cateId:I//分类id
							cateName:""//分类名称
							price:B//价格
							quantity:I//
							sortOrder:I//
							stock:I//商品库存
							},{}
					]
			},{}
			
		]
}
####  备注 ：


#### 2，购物车增加商品

* url ：/api/basket/goods/add

* method ： post

###### 输入参数 ：

参数  |   参数名称   |   类型      | 必传 | 描述
-------------------------------------------- 
  1   | storeId     |  Long      |  Y  | 店铺id
  2   | userId      |  Long      |  Y  | 用户id
  3   | goodsId     |  Long      |  Y  | 商品id
  4   | channel     |  Integer   |  Y  | 商品来源渠道（0:普通店铺，1:全球购店铺商品）
  5   | specId      |  Long      |  Y  | 全球购商品id
  6   | productName |  String    |  Y  | 产品名称（channel=1时必传）
  7   | productImage|  String    |  Y  | 
  8   | productPrice|  BigDecimal|  Y  | 产品价格（channel=1时必传）
  9   | accessToken |  String    |  Y  | 请求校验与记录

##  输出：
{
	code:0
	message:"" //
	data:boolean
}

###  备注 ：

#### 3，购物车删除商品

* url ：/api/basket/goods/delete
 
* method ：post

##### 输入参数 ： 

 参数  |   参数名称  |  类型   |  必传 | 描述
-------------------------------------------- 
  1   | storeId    |  Long   |  Y  | 店铺id
  2   | userId     |  Long   |  N  | 用户id
  3   | goodsId    |  Long   |  Y  | 商品id（与不同的channel对应）
  4   | channel    |  Integer|  Y  | 商品来源渠道（0:普通店铺，1:全球）
  5   | accessToken|  String |  Y  | 请求校验与记录

 ## 输出 ：
 {
	code:0
	message:"" //
	data:boolean
}

### 备注 ：

#### 4，购物车修改商品

* url ：/api/basket/goods/update

* method ：post

##### 输入参数 ：
参数  |   参数名称   |   类型      | 必传 | 描述
-------------------------------------------- 
  1   | storeId     |  Long      |  Y  | 店铺id
  2   | userId      |  Long      |  N  | 用户id
  3   | goodsId     |  Long      |  Y  | 商品id
  4   | channel     |  Integer   |  Y  | 商品来源渠道（0:普通店铺，1:全球购店铺商品）
  5   | specId      |  Long      |  Y  | 全球购商品id
  6   | productName |  String    |  Y  | 产品名称（channel=1时必传）
  7   | productImage|  String    |  Y  | 
  8   | productPrice|  BigDecimal|  Y  | 产品价格（channel=1时必传）
  9   | quantity    |  Integer   |  Y  | 修改后的数量
  10  | accessToken |  String    |  Y  | 请求校验与记录

## 输出 ：
{
	code:0
	message:"" //
	data:boolean
}

### 备注 ：

#### 5，购物车同步

* url ：/api/basket/goods/sync

* method : post

##### 输入参数 ：
参数  |   参数名称   |   类型      | 必传 | 描述
-------------------------------------------- 
  1   | storeId     |  Long      |  Y  | 店铺id
  2   | userId      |  Long      |  Y  | 用户id
  3   | baskets     |  String    |  Y  | 修改后的数量
  4   | accessToken |  String    |  Y  | 请求校验与记录

##### 输出 ：
{
	code:0
	message:"" //
	data:{}
}
													{
														channel:I //商品来源渠道（0:普通店铺，1:全球购店铺）
														productId: L//产品id
														specId: L //全球购商品id
														productName:"" //产品名称
														productImage:"" //产品图片
														productPrice:B //价格
														productNum:I //产品数量
													}

### ：备注

#### 6，购物车订单同步

* url ：/api/basket/goods/total

* method ：get

##### 输入参数 ：
参数  |   参数名称   |   类型      | 必传 | 描述
-------------------------------------------- 
  1   | storeId     |  Long      |  Y  | 店铺id
  2   | userId      |  Long      |  Y  | 用户id
  3   | accessToken |  String    |  Y  | 请求校验与记录


### ：输出 ：
{
	code:0
	message:"" //
	data:
		{
			storeId:L //店铺id
			userId:L //用户id
			totalCount:I //同步后数量
		}
}

### 备注 ：

=======================================================================

#### 1，店铺分类详情

* url ：/api/store/categorys/info

* method ：get

##### 输入参数 ：
参数  |   参数名称   |   类型      | 必传 | 描述
-------------------------------------------- 
  1   | id         |  Long      |  Y  | id
  2   | accessToken|  String    |  Y  | 请求校验与记录


###### 输出 ：
{
	code:0
	meaaage:"" //
	data:
		{
			goodsId:L //商品id
			goodsName:""//商品名称
			storeId:L //店铺id
			storeName:"" //店铺名称
			cateId:L //分类id
			cateName:"" //分类名称
			imageUrl:"" //图片地址
			sortOrder:I //
			price:B //价格
			basketCount:I //购物车数量
			stock:I //库存
			status:I //状态（0:正常销售，1:补货中）
			channel:I //商品来源渠道（0:默认普通店铺，1:全球购）
		}
}

### 备注 ：

### 2，店铺分类列表

* url ：/api/store/categorys

* method ：get

##### 输入参数 ：
参数  |   参数名称   |   类型     | 必传 | 描述
-------------------------------------------- 
  1   | storeId    |  Long      |  Y  | 店铺id
  2   | accessToken|  String    |  Y  | 请求校验与记录


### 输出 ：
{
	code:0
	message:"" //
	data:
		[
			{
				cateId:L //分类id
				cateName:"" //分类名称
				sortOrder:I //
			},{}
		]
}

## 备注 ：

=======================================================

#### 1，全球购商品列表

* url ：/api/global/goods/list

* method ：post

##### 输入参数 ：
参数  |   参数名称     |   类型     | 必传 | 描述
-------------------------------------------- 

### 输出 ：
{
			
	id:L //
	name: //
	banner: //
	always:
		[
			{
				xml: //
				rand:"" //
				name:"" //
				list:
					[
						{
						goodsId:L //商品id
						specId:L //全球购id
						channel:I //渠道
						storeId:L //店铺id
						storeName:"" //店铺名称
						sku:L //
						cateName:"" //分类名称
						cateId:L //分类id
						price:B //价格
						imgeUrl: "" //图片地址
						goodsName:"" //商品名称
						stock:I //库存
						},{}
					]
			},{}
		]		
}

### 备注 ：

#### 2，全球购商品详情

* url ：/api/global/goods/detail

* method ：post

##### 输入参数 ：
参数  |   参数名称    |   类型    | 必传 | 描述
-------------------------------------------- 
  1   | goodsId      |  Long    |  Y  | 商品id
  2   | channel      |  Integer |  Y  | 渠道
  3   | userId       |  Long    |  N  | 用户id
  4   | storeId      |  Long    |  N  | 店铺id

#### 输出 ：
{
	goodsId:L //商品id
	specId:L //全球购id
	storeId:L //店铺id
	cateId:L //分类id
	sku:L //
	stock:I //库存
	imgeUrl:"" //图片地址
	description:"" //描述
	goodsName:"" //商品名称
	tags:"" //标签
	price:B //价格
	specName1:"" //
	specName2: //
	brand:"" //商品
	basketCount:I //购物数量
	channel:I //渠道
}

### 备注 ：

====================================================================

### 1，商品分页条数

* url : /api/store/goods

* method : get

##### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long    |  Y  | 用户id
  2   | storeId    |  Long    |  Y  | 店铺id
  3   | cateId     |  Long    |  Y  | 分类id
  4   | page       |  Integer |  Y  | 页数
  5   | size       |  Integer |  Y  | 条数
  6   | accessToken|  String  |  Y  | 请求验证与记录
  
 #### 输出 ：
 
 goods:[
 	{
 		id:L //
 		goodsUuid:"" //
 		storeId:L //店铺id
 		barcode:"" //条形码
 		barcodeSegment:I //
 		imgeUrl:"" //图片地址
 		goodsName:"" //商品名称
 		goodsNamePinyin:"" //
 		purchasePrice:B //采购价
 		price:B //售价
 		cateId:L //分类id
 		uuit:I //
 		stockNum:I //库存最小值
 		stockResTime:L //
 		creationDate:D //时间
 		lasUpdateDate:D //最后修改时间
 		idDelete:I //
 		synTime:L //同步时间
 		salesVolume:I //
 	},{}
 ]

### 备注 ：

#### 2，店铺商品列表

* url ：/api/store/goods/next

* method ：get

##### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long    |  Y  | 用户id
  2   | storeId    |  Long    |  Y  | 店铺id
  3   | cateId     |  Long    |  Y  | 分类id
  4   | next       |  Integer |  Y  | 下页
  5   | size       |  Integer |  Y  | 条数
  6   | accessToken|  String  |  Y  | 请求验证与记录

#### 输出 ：
 goods:
 	[
 		{
 			id:L //
 			goodsUuid:"" //
 			storeId:L //店铺id
 			barcode:"" //条形码
 			barcodeSegment:I //
 			imgeUrl:"" //图片地址
 			goodsName:"" //商品名称
 			goodsNamePinyin:"" //
 			purchasePrice:B //采购价
 			price:B //售价
 			cateId:L //分类id
 			uuit:I //
 			stockNum:I //库存最小值
 			stockResTime:L //
 			creationDate:D //时间
 			lasUpdateDate:D //最后修改时间
 			idDelete:I //
 			synTime:L //同步时间
 			salesVolume:I //
 		},{}
 	]
 

 ### 备注 ：

 ##### 3，条件查询商品列表

 * url ：/api/store/goods/query/next

 * method : get

##### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long    |  Y  | 用户id
  2   | storeId    |  Long    |  Y  | 店铺id
  3   | query      |  String  |  Y  | 查询条件
  4   | next       |  Integer |  Y  | 下页
  5   | size       |  Integer |  Y  | 条数
  6   | accessToken|  String  |  Y  | 请求校验与记录

#### 输出 ：
 
 	[
 		{
 			id:L //
 			goodsUuid:"" //
 			storeId:L //店铺id
 			barcode:"" //条形码
 			barcodeSegment:I //
 			imgeUrl:"" //图片地址
 			goodsName:"" //商品名称
 			goodsNamePinyin:"" //
 			purchasePrice:B //采购价
 			price:B //售价
 			cateId:L //分类id
 			uuit:I //
 			stockNum:I //库存最小值
 			stockResTime:L //
 			creationDate:D //时间
 			lasUpdateDate:D //最后修改时间
 			idDelete:I //
 			synTime:L //同步时间
 			salesVolume:I //
 		},{}
 	]
 

 ### 备注 ：

=======================================================

## 1，订单列表

* url : /api/order

* method : get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long    |  Y  | 用户id
  2   | storeId    |  Long    |  Y  | 店铺id
  3   | status     |  Integer |  Y  | 状态
  4   | page       |  Integer |  Y  | 页数
  5   | size       |  Integer |  Y  | 条数
  6   | accessToken|  String  |  N  | 请求校验与记录

### 输出 ：
{
	[
		{
			id:L //
			code:"" //状态吗
			storeId:L //店铺id
			userId:L //用户id
			userName:"" //用户名称
			addrId:L //
			addrUserName:"" //
			addrUserMobile:"" //
			addrInfo:"" //
			totalPrice:B //总价格
			postPrice:B //
			payId:L //支付id
			payType:Byte //支付类型
			payCode:"" //支付码
			channel:I //渠道
			source:I //根源
			status:I //状态
			couponId:L //
			couponAmount:B //
			cancelUser:L //取消用户
			cancelReason:"" //取消原因
			profit:B //利润
			remark:S //评论
			fndUserId:L //
			updateDate:D //修改时间
			createTime:D //创建时间
			synTime:D //同步创建
		},{}
	]
} 

### 备注 ：

## 2，查询预订单的商品

* url : /api/order/prepare

* method : get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long    |  Y  | 用户id
  2   | storeId    |  Long    |  Y  | 店铺id
  3   | accessToken|  String  |  Y  | 请求校验与记录
  4   | baskets    |  String  |  Y  | 购物车

### 输出 ：

{
	storeId:L //店铺id
	storeName:"" //店铺名称
	totalPrice:B //
	address:
			{
				id:L //
				userId:L // 用户id
				consignee:"" //
				mobile:"" //电话
				provinceCode:"" //省会码
				cityCode:"" //城市码
				countryCode:"" //区域码
				street:"" //街道
				coordinate:"" //
				isDefault:Byte //
			}
	channelItems:
				[
					{
						channel:I //渠道
						channelName:"" //渠道名称
						totalPrice:B //
						postPrice:B //
						quantity:I //
						goods:
						 [
						 	{
						 		goodsId:L //商品id
						 		specId:L //全球购物id
						 		goodsName:"" //商品码
						 		storeId:L //店铺id
						 		cateId:L //分类id
						 		cateName:"" //分类名称
						 		imageUrl:"" //图片地址
						 		quantity:I //
						 		sortOrder:I //
						 		purchasePrice:B //
						 		price:B //价格
						 		channel:I //渠道
						 		shortageCount
						 	},{}
						 ]
						coupon:
							{
							couponId:L //
							couponCode:"" //
							couponCodeUrl:"" //
							source:"" //
							useWay:I //
							title:"" //
							rules:"" //
							price:B //
							status:I //
							effectTime:"" //
							}
					},{}
				]
}

### 备注 ：

### 2，增加订单

* url ：/api/order／add

* method ：get

## 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long    |  Y  | 用户id
  2   | storeId    |  Long    |  Y  | 店铺id
  3   | addressId  |  Long    |  Y  | 请求校验与记录
  4   | baskets    |  String  |  Y  | 订单商品信息
  5   | ip         |  Long    |  N  | 
  6   | openId     |  Long    |  N  | 
 
 #### 输出 ：
 {
 	orderId:L //订单id
 	payType:I //支付类型
 	payment:"" //支付字符串
 	{map类型的}
 	goods:
 		[
 			{
 				goodsId:L //商品id
 				goodsName:"" //商品名称
 				storeId:L //店铺id
 				cateId:L //分类id
 				cateName:"" //分类名称
 				imageUrl:"" //图片地址
 				quantity:I //
 				sortOrder:I //
 				purchashPrice:B //
 				price:B //价格
 				shortageCount:I //
 			},{}
 		]
 	shortageStatus:I //
 }

## 备注 ：

### 3，订单详情

* url : /api/order/info

* method : post

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long    |  Y  | 用户id
  2   | orderId    |  Long    |  Y  | 订单id
  3   | accessToken|  String  |  Y  | 请求校验与记录
  
### 输出 ：
{
	id:L //
	status:I //状态
	statusStr:"" //
	code:"" //
	createTime:"" //创建时间
	addrId:L //
	addrUderName:"" //
	addUserMobile:"" //
	addrInfo:"" //
	userId:L //用户id
	totalPrice:B //总价
	postPrice:B //
	amount:B //
	remark:"" //评论
	cancelUserName:"" //取消用户
	cancelReason:"" //取消原因
	couponAmount:B //
	channel:I //渠道
	payType:I //支付类型
	goodslist:
		[
			{
				goodsId:L //商品id
				goodsName:"" //商品名称
				quantity:I //
				imageUrl:"" //图片地址
				price:B //价格
			}，{}
		]
}

## 备注 ：

### 4，订单取消

* url ：/api/order/cancel

* method ：get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long    |  Y  | 用户id
  2   | orderId    |  Long    |  Y  | 订单id
  3   | accessToken|  String  |  Y  | 请求校验与记录

### 输出 ：
{
	id:L //
	code:"" //
	storeId:L //店铺id
	userId:L //用户id
	userName:"" //用户名
	addrId:L //
	addrUserName:"" //
	addrUserMobile:"" //
	addrInfo:"" //
	totalPrice:B //总价
	postTime:"" //
	payId:L //支付id
	payType:Byte //支付类型
	payCode://"" //支付码
	channel:I //渠道
	source: I //
	couponId:L //优惠id
	couponAmount:B //优惠金额
	cancelReason:"" //取消原因
	profit:B //利润
	remart:"" //
	fndUserId:L //
	updateTime:D //修改时间
	createTime:D //创建时间
	synTime:L //同步时间
}

### 备注 ：

### 5，订单支付 

* url /api/order/pay

* method get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | orderId    |  Long    |  Y  | 订单id
  2   | payType    |  Long    |  Y  | 支付类型
  3   | returnUrl  |  String  |  Y  | 
  4   | openId     |  Long    |  N  | 
  
### 输出 ：
{
	payType:I //支付类型
	payment:"" //
	{map类型}
}

## 备注 ：

### 6，订单确认  

* url ：/api/order/confirm

* method ：get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | orderId    |  Long    |  Y  | 订单id
 
 ### 输出 ：
{
	id:L //
	code:"" //
	storeId:L //店铺id
	userId:L //用户id
	userName:"" //用户名
	addrId:L //
	addrUserName:"" //
	addrUserMobile:"" //
	addrInfo:"" //
	totalPrice:B //总价
	postTime:"" //
	payId:L //支付id
	payType:Byte //支付类型
	payCode://"" //支付码
	channel:I //渠道
	source: I //
	couponId:L //优惠id
	couponAmount:B //优惠金额
	cancelReason:"" //取消原因
	profit:B //利润
	remart:"" //
	fndUserId:L //
	updateTime:D //修改时间
	createTime:D //创建时间
	synTime:L //同步时间
}

## 备注 ：

=========================================================

#### 1，支付宝回调

* url ：/api/pay/ali/notify

* method ：post

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | orderId    |  Long    |  Y  | 订单id

### 输出 ：

## 备注 ：

##### 2，微信交易查询

* url : /api/pay/wechat/pay/query

* meethod : get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | orderId    |  Long    |  Y  | 订单id

#### 输出 ：
{
	return_code:"" //
	return_msg:"" //
	appid:"" //
	mch_id:"" //
	sub_mch_id:"" //
	nonce_str:"" //
	sign:"" //
	result_code:"" //
	err_code:"" //
	err_code_des:"" //
	trade_state:"" //
	device_info:"" //
	openid:"" //
	is_subscribe:"" //
	trade_type:"" //
	bank_type:"" //
	total_fee:"" //
	coupon_fee:""//
	fee_type:"" //
	transaction_id:"" //
	out _trade_no:"" //
	attach:"" //
	time_end:"" //
}

## 备注 ：

##### 3，支付宝交易查询

* url ：/api/pay//ali/pay/query

* method ：get

## 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | orderId    |  Long    |  Y  | 订单id

### 输出 ：

## 备注 ：

##### 4，退款

* url ：/api/pay/ali/pay/query

* method ：get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | orderId    |  Long    |  Y  | 订单id

### 输出 ：
{}

## 备注 ：

##### 5，微信退款查询

* url ：/api/pay/wechat/refund/query

* method : get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | orderId    |  Long    |  Y  | 订单id

### 输出 ：
{
	return_code:"" //
	return_msg:"" //
	result_code:"" //
	err_code:"" //
	err_code_des:"" //
	appid:"" //
	mch_id:"" //
	nonce_str:"" //
	sign:"" //
	device_info: //
	transaction_id: //
	out_trade_no:"" //
	refound_count:i //
	out_refound_no:"" //
	refound_id:"" //
	refound_channel:"" //
	refound_fee:"" //
	coupon_refound_fee:"" //
	refound_ststus:"" //
}

### 备注 ：

##### 6，支付宝退款查询

* url ：/api/pay/ali/refund/query

* method : get

### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | orderId    |  Long    |  Y  | 订单id

#### 输出 ：

## 备注 ：

=======================================================

#### 1，发送验证码

* url ：/api/sms/send/code

* method ：get

#### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | storeId    |  Long    |  Y  | 店铺id
  2   | storeNane  |  String  |  Y  | 店铺名称
  3   | mobile     |  String  |  Y  | 电话
  4   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	code:O //验证码
	message:"" //信息
	data:{}
}

#### 备注 ：

#### 2，

* url : /api/sms/send/voice

* method :get

#### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | 
  5   | accessToken|  String  |  y  | 请求记录和校验

#### 输出 ：
{
	code:O //
	message:"" //
	data:{}
}

### 备注 ：

#### 3，优惠通知		

* url ：/api/sms/coupon/notify

* method ：get

#### 输入参数 ：
参数  |   参数名称     |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | （微信登录时绑定使用）
  5   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	code:O //
	message:"" //
	data{}
}

### 备注 ：

##### 4，优惠到期通知

* url ：/api/sms/coupon/expire/notify

* method ：get

#### 输入参数 ：
参数  |   参数名称     |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | （微信登录时绑定使用）
  5   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	code:0 //
	message:"" //
	data{}
}

### 备注 ：

#### 5，验证验证码

* url ：/api/sms/verify/code

* method ：get

#### 输入参数 ：
参数  |   参数名称     |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | （微信登录时绑定使用）
  5   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	code:O //
	message:"" //
	data:{}
}

## 备注 ：

##### 6，

* url ：/api/sms/voice/verify/code

* method ：get

#### 输入参数 ：
参数  |   参数名称     |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | （微信登录时绑定使用）
  5   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	code:O //
	message:"" //
	data:{}
}

### 备注 ：

##### 7，系统不允许

* url : /api/sms/system/admin/disable

* method : get

#### 输入参数 ：
参数  |   参数名称     |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | （微信登录时绑定使用）
  5   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	code:O //
	message:"" //
	data:{}
}

### 备注 ：

##### 8，系统允许

* url ：/api/sms/system/admin/ennabled

* method ：get

#### 输入参数 ：
参数  |   参数名称     |   类型  | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | （微信登录时绑定使用）
  5   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	code:O //
	message:"" //
	data:{}
}

### 备注 ：

==================================================

#### 1，公共的服务

* url ：/api/static/sms/verifycode

* method : get

#### 输入参数 ：
参数  |   参数名称     |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | （微信登录时绑定使用）
  5   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	code:O //
	message:"" //
	data:{}
}

### 备注 ：

==================================================

### 1，店铺详情

* url ：/api/store/info

* method ：get

#### 输入参数 ：
参数  |  参数名称    |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | id         |  Long    |  Y  | 电话
  2   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	storeId:L //店铺id
	storeName:"" //店铺名称
	state:I //
	tel:"" //联系方式
	address:"" //地址
	businessHours:"" //
	notice:"" //
	deliveryArea:"" //
	deliverAmount:B //
	postPrice:B //
	globalValid:boolean //
	liverVaild:boolean //
}

### 备注 ：

=====================================================

### 1，店铺用户登录

* url ：/api/user/login

* method : get

#### 输入参数 ：
参数  |   参数名称     |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | mobile     |  String  |  Y  | 电话
  2   | storeId    |  String  |  Y  | 店铺id
  3   | authcode   |  String  |  Y  | 权限码
  4   | openId     |  String  |  N  | （微信登录时绑定使用）
  5   | accessToken|  String  |  Y  | 请求记录和校验

#### 输出 ：
{
	userId:L //用户id
	mobile:"" //联系电话
	accesstoken:"" //请求记录和校验
}

## 备注 ：

### 2，店铺用户详情

* url ：/api/user/info

* method ：get

#### 输入参数 ：
参数  |   参数名称  |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | id         |  Long   |  Y  | 电话
  2   | accessToken|  String |  Y  | 请求记录和校验

#### 输出 ：
{
	id:L //
	mobile:"" //电话
	password:"" //密码
	status:Byte //状态
}

## 备注 ：

### 3，店铺用户列表

* url ：/api/user/list

* method ：get

#### 输入参数 ：
参数  |   参数名称  |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | page       |  Integer|  Y  | 页码
  2   | size       |  Integer|  Y  | 条数
  3   | accessToken|  String |  Y  | 请求记录和校验

#### 输出 ：
{
	goods:
		[
			{
				id:L //
				mobile:"" //电话
				password:"" //密码
				accesstoken:"" //请求记录和校验
				createTime:D //创建时间
				status:Byte //状态
			},{}
		]
}

### 备注 ：

### 4，用户地址

* url ：/api/user/address

* method ：get

#### 输入参数 ：
参数  |   参数名称  |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long   |  Y  | 页码
  2   | accessToken|  String |  Y  | 请求记录和校验

#### 输出 ：
{
	resultList:
		[
			{
				id:L //
				userId:L //用户id
				consignee:"" //
				mobile:"" //电话
				provinceCode:"" //省会码
				cityCode:"" //城市码
				countryCode:"" //区域码
				street:"" //街道
				coordinate:"" //
				isDefault:Byte //
			},{}
		]
}

### 备注 ：

#### 5，用户地址删除

* url ：/api/user/address/delete

* method ：get

#### 输入参数 ：
参数  |   参数名称  |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long   |  Y  | 页码
  2   | addressId  |  Long   |  Y  | 地址id
  3   | addressId  |  String |  Y  | 请求记录和校验

#### 输出 ：
{}

### 备注 ：

#### 6，用户地址编辑

* url ：/api/user/address/edit

* method ：get

#### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | addressId   |  Long   |  Y  | 地址id
  2   | userId      |  Long   |  Y  | 用户id
  3   | consignee   |  String |  Y  | 收货人
  4   | mobile      |  String |  Y  | 电话
  5   | provinceCode|  String |  Y  | 省会码
  6   | cityCode    |  String |  Y  | 城市码
  7   | countryCode |  String |  Y  | 区域码
  8   | street      |  String |  Y  | 街道
  9   | accessToken |  String |  Y  | 请求记录和校验

#### 输出 ：
{}

### 备注 ：

#### 7，用户地址详情

* url ：/api/user/address/info

* method ：get

#### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId      |  Long   |  Y  | 用户id
  2   | adressId    |  Long   |  Y  | 地址id
  9   | accessToken |  String |  Y  | 请求记录和校验

#### 输出 ：
{
	id:L //
	userId:L //用户id
	consignee:"" //收货人
	mobile:"" //电话
	provinceCode:"" //省会码
	cityCode:"" //城市码
	countryCode:"" //区域码
	street:"" //街道
	coordinate:"" //
	isDefault:Byte //
}

### 备注 ：

#### 8，登录记录

* url ：/api/user/login/record

* method ：get

#### 输入参数 ：
参数  |   参数名称   |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long   |  Y  | 用户id
  2   | storeId    |  Long   |  Y  | 店铺id
  3   | accessToken|  String |  Y  | 请求记录和校验
 
  #### 输出 ：
{
	code:O //
	message:"" //
	data:{}
}

### 备注 ：

#### 9，用户优惠列表

* url ：/api/user/coupon/list

* method ：get

#### 输入参数 ：
参数  |   参数名称  |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long   |  Y  | 用户id
  2   | storeId    |  Long   |  Y  | 店铺id
  3   | next       |  Integer|  Y  | 下条记录
  4   | status     |  Integer|  Y  | 状态
  5   | size       |  Integer|  Y  | 条数
  6   | accessToken|  String |  Y  | 请求记录和校验

#### 输出 ：
{}

### 备注 ：

##### 10，新的优惠列表

* url ：/api/user/coupon/new/list

* method ：get

#### 输入参数 ：
参数  |   参数名称  |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long   |  Y  | 用户id
  2   | storeId    |  Long   |  Y  | 店铺id
  3   | accessToken|  String |  Y  | 请求记录和校验

#### 输出 ：
{
	results:
		[
			{
				couponId:L //优惠id
				couponCode:"" //优惠码
				couponCodeUrl:"" //优惠码url
				source:"" //
				useWay:I //
				title:"" //
				rules:"" //
				price:B //价格
				status:I //状态
				effectTime:"" //
			},{}
		]
}

### 备注 ：

##### 11，可获得优惠列表

* url : /api/user/coupon/available/list

* method : get

#### 输入参数 ：
参数  |   参数名称  |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | userId     |  Long   |  Y  | 用户id
  2   | storeId    |  Long   |  Y  | 店铺id
  3   | next       |  Integer|  Y  | 下一页
  4   | size       |  Integer|  Y  | 条数
  5   | channel    |  Integer|  Y  | 渠道
  6   | baskets    |  String |  Y  | 购物车
  7   | accessToken|  String |  Y/.  | 请求记录和校验

#### 输出 ：
{
	availabList:
		[
			{
				couponId:L //优惠id
				couponCode:"" //优惠码
				couponCodeUrl:"" //优惠码地址
				title:"" //标题
				info:"" //详情
				rules:"" //规章
				storeCouponId:L //店铺优惠id
				userId:"" //用户id
				storeId:L //店铺id
				source:"" //
				useWay:I //
				type:I //类型
				barcode:"" //条形码
				status:I //状态
				price:B //价格
				goodsId: //商品id
				effectTime:D //产生时间
				effectDays:I //产生天数
				orderId:L //订单id
				billId: L //结算id
				createTime:D //创建时间
				isChecked:I //
				isDelete:L //
			},{}
		]
}

### 备注 ：

=============================================================

#### 1，微信用户授权

* url ：/api/web/weChat/authorize

* method ：post

#### 输入参数 ：
参数  |   参数名称  |   类型   | 必传 | 描述
-------------------------------------------- 
  1   | code      |  String  |  Y  | 
  2   | appId     |  String  |  Y  | 

#### 输出 ：
{
	openId:"" //
	unionId:"" //
	isBand:I //0:未绑定，1:已绑定
	userId:L //用户id
	mobile:"" //联系方式
	accesstoken:"" //请求记录与校验
}

### 备注 ：

##### 2，绑定微信用户和原有用户
* url ：api/web/weChat/user/bind

* method ：post

#### 输入参数 ：
参数  |   参数名称  |   类型  | 必传 | 描述
-------------------------------------------- 
  1   | userId    |  Long   |  Y  | 用户id
  2   | openId    |  String |  Y  | 

#### 输出 ：
{}





