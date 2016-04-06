知识竞赛API说明文档
# 1、REST基础概念
 	在REST中的一切都被认为是一种资源。
	每个资源由URI标识。
 	使用统一的接口。处理资源使用POST，GET，PUT，DELETE操作类似创建，读取，更新和删除（CRUD）操作。
 	无状态。每个请求是一个独立的请求。从客户端到服务器的每个请求都必须包含所有必要的信息，以便于理解。通信都是通过展现。例如XML，JSON以状态为角度，提出将状态移植到客户端处理的新思路。 提出一个既适于客户端应用又适于服务端的应用的、统一的Web视图。适合B/S C/S S/S。 HTTP客户端与HTTP服务器之间的差别，对架构来说无所谓。一个软件应可以既充当Web客户端又充当Web服务器，而无须采用两套完全不同的APIs。
# 2、REST 规范
-----------------------------------------------------------(参考http://www.zhihu.com/question/27785028)
Server的API如何设计才满足RESTful要求?
首先几点。
1. REST描述的是在网络中client和server的一种交互形式；REST本身不实用，实用的是如何设计 RESTful API（REST风格的网络接口）；
2. Server提供的RESTful API中，URL中只使用名词来指定资源，原则上不使用动词。“资源”是REST架构或者说整个网络处理的核心。
比如：
http://api.qc.com/v1/newsfeed: 获取某人的新鲜; 
http://api.qc.com/v1/friends: 获取某人的好友列表;
http://api.qc.com/v1/profile: 获取某人的详细信息;
3. 用HTTP协议里的动词来实现资源的添加，修改，删除等操作。即通过HTTP动词来实现资源的状态扭转：
GET 用来获取资源，
POST 用来新建资源（也可以用于更新资源），
PUT 用来更新资源，
DELETE 用来删除资源。
比如：
DELETE http://api.qc.com/v1/friends: 删除某人的好友 （在http parameter指定好友id）
POST http://api.qc.com/v1/friends: 添加好友
UPDATE http://api.qc.com/v1/profile: 更新个人资料

外加一些附带的 best practices：
1. URL root:
https://example.org/api/v1/*
https://api.example.com/v1/*
2. API versioning:
可以放在URL里面，也可以用HTTP的header：
/api/v1/
3. URI使用名词而不是动词，且推荐用复数。
BAD
/getProducts
/listOrders
/retrieveClientByOrder?orderId=1
GOOD
GET /products : will return the list of all products
POST /products : will add a product to the collection
GET /products/4 : will retrieve product #4
PATCH/PUT /products/4 : will update product #4
4. 保证 HEAD 和 GET 方法是安全的，不会对资源状态有所改变（污染）。
比如严格杜绝如下情况：
GET /deleteProduct?id=1
5. 资源的地址推荐用嵌套结构。
比如：
GET /friends/10375923/profile
UPDATE /profile/primaryAddress/city
6. 警惕返回结果的大小。如果过大，及时进行分页（pagination）或者加入限制（limit）。HTTP协议支持分页（Pagination）操作，在Header中使用 Link 即可。
7. 使用正确的HTTP Status Code表示访问状态：HTTP/1.1: Status Code Definitions
8. 在返回结果用明确易懂的文本（String。注意返回的错误是要给人看的，避免用 1001 这种错误信息），而且适当地加入注释。
9. 关于安全：
自己的接口就用https，加上一个key做一次hash放在最后即可。考虑到国情，HTTPS在无线网络里不稳定，可以使用Application Level的加密手段把整个HTTP的payload加密。有兴趣的朋友可以用手机连上电脑的共享Wi-Fi，然后用Charles监听微信的网络请求（发照片或者刷朋友圈）。
如果是平台的API，可以用成熟但是复杂的OAuth2。 

3、接口定义
1、系统认证资源
1.1 创建认证码资源 url: exams/authorize/
	由服务器生成的一个6位随机数、服务器时间、在客户端第一次请求页面时将其发回客户端，作为用户登录的临时验证资源。

 
1、url: exams/authorize/
2、请求字段参数说明：
字段名称	类型	是否必填（Y/N）	说明
method	string	Y	请求方式 POST
client_id	string	Y	分配的客户id，用于识别客户
sign	string	Y	MD5(method+client_id+key); key为双方约定好的密钥串。
说明：veri_code的有效时间控制在三分钟内。
3, 返回json示例
```````{```````
	```````"code": 0,```````
	```````"message":"获取认证码成功",```````
    ```````"rst": {```````
		```````"auth_id":"1111",```````
        ```````"veri_code":"100111",```````
		```````"create_time"：“2015/11/11 10:11:11”```````
    ```````}```````
```````}```````

1.2 查询认证码资源 url: exams/authorize/{authid}
***

在客户端请求发送提供验证码信息，通过服务端校验之后再进行登录token创建。
1、url: exams/authorize/{autoid}
2、请求字段参数说明：
3, 返回json示例
```````{```````
	```````"code": 0,```````
	```````"message":"验证码校验成功",```````
    ```````"rst": {```````
		```````" veri_code":"100111"，```````
		```````"client_id":"1111111",```````
		```````"create_time":"2015/11/11 10:11:11"```````
    ```````}```````
```````}```````

1.2令牌资源管理
1、创建token  url：exams/token/  POST
	url: exams/token/  
令牌是1个比较特殊的资源，用户每次登录请求，可认为是向认证服务请求建立token资源，故按Ｒestful原则，采用POST创建token资源，POST请求表单中包含用户登录名和登录密码等认证信息，如果认证通过，则按规则生成创建新令牌（Token）返回,其中token包含了用户的部分信息，使用加密方式。在后面的所有请求中都把这个token放在Authentication头中。
	请求字段说明：
键值名称	类型	是否必须(Y/N)	备注
method	string	Y	post
userName	string	Y	用户登录名称
password	string	Y	用户密码
veri_code	string	Y	填写第一步获取的ver_code参数
sign	string	Y	签名摘要MD5(method+password+veri_code +key)

	返回json示例
{
	"code": 0,
	"message":"创建成功",
    "rst": {
        "token ":"*****************",
		"create_time":"2014/11/11 22:00:21"
    }
   
}


2、读取token url：exams/token/{token}  GET
	url: exams/token/{token} 
	“获取令牌中用户信息”服务，该服务是提供Token解析、有效性验证，并将登录用户的信息返回给请求的客户端。
	请求字段说明：
键值名称	类型	是否必须(Y/N)	备注
method	string	Y	get

1.	返回json示例
{
	"code": 0,
	"message":"创建成功",
    "rst": {
        "username ":"XXXXX",
		"userid ":"XXXXX",
		"login_ip"："192.6.24.4"，
		"login_time":"2014/11/11 22:00:2"
    }
   
}


1.2用户资源管理

	------------------------------- 待补充--------------------------------------
1、注册用户 url : exams/users/ post
2、更新用户url : exams/users/{userName} put
3、删除用户url : exams/users/{userName} delete
3、查询url : exams/users/{userName}?param=xxxx& get 

1.3生成一张试卷并返回题目
如果用户在指定的考试科目场次还没有提交试卷，并且该试卷没有作废，则返回已生成的试卷；否则，生成最新试卷，并返回题目。如果没有可用的考试科目，或者考试科目已经结束，则报错，提示无科目可考。
1, url: exam/paper/{subject_id}
3, 请求参数字段说明：
键值名称	类型	是否必须(Y/N)	备注
subject_id	Int	Y	科目id
token	string	Y	token

4 返回json示例：
字段说明
键值名称	类型	是否必填（Y/N）	说明
epid	Int	Y	试卷id
questions	Array	Y	题目集合
que_type	Int	Y	题目类别1为单选；2为多选
list	Array		问题集合
..qid	Int	Y	题目编号
..desc	String	Y	题目内容
..choides	Array	Y	答案集合
....choid	Int	Y	答案id
....choid_desc	String	Y	答案内容

请求json示例：

{
  "code": 0,
  "message:"创建成功",
  "rst": {
    "epid": 10,
    "questions": [
      {
        "que_type": "1",
        "list": [
          {
            "qid": 1,
            "catid": 1,
            "desc": "问题描述问题描述问题描述问题描述问题描述问题描述",
            "choices": [
              {
                "choid": 1,
                "desc": "选项描述选项描述选项描述选项描述选项描述选项描述选"
              },
              {
                "choid": 2,
                "desc": "选项描述选项描述选项描述选项描述选项描述选项描述选"
              },
              {
                "choid": 3,
                "desc": "选项描述选项描述选项描述选项描述选项描述选项描述选"
              },
              {
                "choid": 4,
                "desc": "选项描述选项描述选项描述选项描述选项描述选项描述选"
              }
            ]
          }
        ]
      },
      {
        "que_type": "2",
        "list": [
          {
            "qid": 1,
            "catid": 1,
            "desc": "问题描述问题描述问题描述问题描述问题描述问题描述",
            "choices": [
              {
                "choid": 1,
                "desc": "选项描述选项描述选项描述选项描述选项描述选项描述选"
              },
              {
                "choid": 2,
                "desc": "选项描述选项描述选项描述选项描述选项描述选项描述选"
              },
              {
                "choid": 3,
                "desc": "选项描述选项描述选项描述选项描述选项描述选项描述选"
              },
              {
                "choid": 4,
                "desc": "选项描述选项描述选项描述选项描述选项描述选项描述选"
              }
            ]
          }
        ]
      }
    ]
  }
}
1.2、提交试卷答案并返回分数
1, url: exam/paper/answers
2, method: post
3, 请求参数(urlParam) :

键值名称	类型	是否必填（Y/N）	说明
Answers	Array		题目集合
..qid	Int	Y	题目编号
..que_type	Int	Y	题目类别1为单选；2为多选
..choid	String	Y	答案集合将多项选择题的答案以"|"线组合；


请求json示例：
{
  "answers": [
    {
      "qid": 1,
	  "que_type":"1",
      "choid": "1|2|3"
    },
    {
      "qid": 2
	  "que_type":"2",
      "choid": "1|2|4"
    }
  ]
}

2、科目资源管理

1.1、新增科目
1, url: /api/subject
2, method: POST
3, 请求参数(urlParam) :

键值名称	类型	是否必填（Y/N）	说明
subject_name	Array		科目名称
start_time	Datetime	Y	科目开始时间
end_time	Datetime	Y	科目结束时间

请求json示例

{
	"subject_name":"第一轮",
	"start_time":"2014-10-12 14:00",
	"end_time":"2014-10-12 14:00"
}


4、返回json格式

{
    "rst": {
        "subject_id":"100"
    },
    "code": 0
	"message":"创建成功"
}

1.2、更新科目
1, url: /api/subject/{id}
2, method: PUT
3, 请求参数(urlParam) :

{
	"subject_id":"100",
	"subject_name":"第一轮",
	"start_time":"2014-10-12 14:00",
	"end_time":"2014-10-12 14:00"
}


4、返回json格式

{
    "rst":{
		"subject_id":"100",
		"subject_name":"第一轮",
		"start_time":"2014-10-12 14:00",
		"end_time":"2014-10-12 14:00"
	},
    "code": 0,
	"message":"修改成功"
}

1.3、删除科目
1, url: /api/subject/{id}
2, method: DELETE
3, 请求参数(urlParam) :

{
	"subject_id":"100"
}


4、返回json格式

{
    "rst": {
    },
    "code": 0,
	"message":"删除成功"
}

1.4、查询科目
1, url: /api/subject/{id}
2, method: GET
3, 请求参数(urlParam) : 查询条件

{
	"subject_id":"100"
}


4、返回json格式

{
    "rst": {
	"subject_list":[
{
	"subject_id":"100",
	"subject_name":"第一轮",
	"start_time":"2014-10-12 14:00",
	"end_time":"2014-10-12 14:00"
},
{
	"subject_id":"101",
	"subject_name":"第一轮",
	"start_time":"2014-10-12 14:00",
	"end_time":"2014-10-12 14:00"
}

]
    },
    "code": 0,
	"message":"查询成功"
}

2 题目资源管理
2.1新增题目
1, url: /api/question
2, method: POST
3, 请求参数(urlParam) :
请求json格式示例：
{
  "subject_id": "100",
  "que_type_id": "1",
  "que_desc":"REST和soap的区别？"
}

4, 返回json示例：
{
    "rst": {
		"que_id":"1"
    },
    "code": 0,
	"message":"创建成功"
}

2.2 修改题目
1, url: /api/question/{id}
2, method: PUT
3, 请求参数(urlParam) :
请求json格式示例：
{
  "subject_id": "100",
  "que_type_id": "1",
  "que_desc":"REST和soap的区别？"
}

4, responseBody
{
    "rst": {
		"que_id":"1"
    },
    "code": 0,
	"message":"创建成功"
}

2.3 删除题目
1, url: /api/question/{id}
2, method: DELETE
3, 请求参数(urlParam) :
请求json格式示例：
{
  "subject_id": "100",
  "que_type_id": "1",
  "que_desc":"REST和soap的区别？"
}

4, responseBody
{
    "rst": {
		"que_id":"1"
    },
    "code": 0,
	"message":"创建成功"
}

2.4查询题目列表
1, url: /api/question
2, method: GET
3, 请求参数(urlParam) :
请求json格式示例：
{
  "subject_id": "100",
  "que_type_id": "1",
  "que_desc":"REST和soap的区别？"
}

4, responseBody
{
    "rst": {
		"que_id":"1"
    },
    "code": 0,
	"message":"创建成功"
}

字段说明：
que_id：题目id
3 答案资源管理
----------
3.1新增答案
1, url: /api/answers
2, method: POST
3, 请求参数(urlParam) :
请求json格式示例：
{
  "que_id": "100",
  "choices": [
    {
      "content ": "aaaaaaaaaaaa",
      "isRight": "1"
    },
    {
      "content ": "bbbbb",
      "isRight": "1"
    },
    {
      "content ": "cccccccc",
      "isRight": "1"
    },
    {
      "content ": "ddddddddd",
      "isRight": "1"
    }
  ]
}

4, 响应json示例
{
  "rst": {
    "choice_list": [
      {
        "choice_id": "111"
      },
      {
        "choice_id": "222"
      },
      {
        "choice_id": "333"
      },
      {
        "choice_id": "444"
      }
    ]
  },
  "code": 0,
  "message": "创建成功"
}

3.2 修改答案
1, url: /api/answers/{id}
2, method: PUT
3, 请求参数(urlParam) :
请求json格式示例：
{
  "subject_id": "100",
  "que_type_id": "1",
  "que_desc":"REST和soap的区别？"
}

4, responseBody
{
    "rst": {
		"que_id":"1"
    },
    "code": 0,
	"message":"创建成功"
}

3.3 删除答案
1, url: /api/answers/{id}
2, method: DELETE
3, 请求参数(urlParam) :
请求json格式示例：
{
  "choice_list": [
    {
      "choice_id": "100"
    },
    {
      "choice_id": "100"
    },
    {
      "choice_id": "100"
    }
  ]
}

4, responseBody
{
    "rst": {
		"que_id":"1"
    },
    "code": 0,
	"message":"创建成功"
}

3.4查询答案列表
1, url: /api/answers/{que_id}
2, method: GET
3, 请求参数(urlParam) :
请求json格式示例：
{
  "que_id": "100",
}
4, responseBody
{
  "rst": {
    "choices": [
      {
        "choice_id": "1111",
        "content ": "aaaaaaaaaaaa",
        "isRight": "Y"
      },
      {
        "choice_id": "1111",
        "content ": "bbbbb",
        "isRight": "1"
      },
      {
        "choice_id": "1111",
        "content ": "cccccccc",
        "isRight": "1"
      },
      {
        "choice_id": "1111",
        "content ": "ddddddddd",
        "isRight": "1"
      }
    ]
  },
  "code": 0,
  "message": "查询成功"
}

4 规则管理

4.1新增规则
1, url: /api/rule?method=POST
2, method: POST
3, 请求参数(urlParam) :
键值名称	类型	是否必填（Y/N）	说明
subject_id	int	Y	科目id
exam_title	string	Y	试卷标题
exam_time	string	Y	考试时间
exam_score	string	Y	满分值
exam_desc	string	Y	试卷说明
exam_percent	array	Y	题型比例数组
.. que_type	int	Y	题型
.. exam_total	int	Y	试题数
.. exam_count	int	Y	分数
remark1	string	N	备注1
remark2	string	N	备注2


请求json格式示例：
{
  "subject_id": "100",
  "que_title": "222",
  "que_score": "100",
  "que_time": "30",
  "que_desc": "ddddddddddddd",
  "que_percent": [
    {
      "que_type": "1",
      "que_total": "11",
      "que_count": "33"
    },
    {
      "que_type": "2",
      "que_total": "11",
      "que_count": "33"
    }
  ],
  "remark1": "",
  "remark2": ""
}

4, 返回json示例
{
    "rst": {
		"rule_id":"1"
    },
    "code": 0,
	"message":"创建成功"
}

4.2 修改规则
1, url: /api/rule/{id}
2, method: post
3, 请求参数(urlParam) :
请求json格式示例：
{
  "rule_id":"1111",
  "subject_id": "100",
  "que_title" : "222",
  "que_score" : "100",
  "que_time"  : "30",
  "que_desc"  : "ddddddddddddd",
  "que_percent":[
		
  {
	"que_type": "1",
		"que_total": "11",
		"que_count": "33"
  },
  {
  "que_type": "2",
		"que_total": "11",
		"que_count": "33"
  }
	
  
  ],
  "remark1":"",
  "remark2":""
}

4, responseBody
{
    "rst": {
		"que_id":"1"
    },
    "code": 0,
	"message":"创建成功"
}

4.3 删除规则
1, url: /api/rule/{id}
2, method: DELETE
3, 请求参数(urlParam) :
请求json格式示例：
{
  "rule_id": "100"
}

4, responseBody
{
    "rst": {
		"rule_id":"1"
    },
    "code": 0,
	"message":"删除成功"
}

4.4查询规则列表
1, url: /api/rule/{ruleid}
2, method: GET
3, 请求参数(urlParam) :
请求json格式示例：
{"subject_id": "100"}

4, responseBody
  {
  "rst": {
    "subject_id": "100",
    "que_title": "222",
    "que_score": "100",
    "que_time": "30",
    "que_desc": "ddddddddddddd",
    "que_percent": [
      {
        "que_type": "1",
        "que_total": "11",
        "que_count": "33"
      },
      {
        "que_type": "2",
        "que_total": "11",
        "que_count": "33"
      }
    ],
    "remark1": "",
    "remark2": ""
  },
  "code": 0,
  "message": "创建成功"
}

三、错误码参考表


四、模拟器

 

***

***

***

***
