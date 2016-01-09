# 用户界面： #
## 1、用户首页 ##

### 用户注册： ###
（1）检测用户是否存在

	GET /api/users/register/check/:uid
	返回：json
	状态码200成功，404不成功

（2）注册

	POST /api/register
	具体不变，成功后多了用户头像返回：user_head 是一个URL
 
(3) 实名验证

	POST /api/users/register/checkiden
	请求body体中： json格式 :stu_num 学号 :iden_num 身份证号
	返回：返回200验证成功，并以json格式返回姓名 :name姓名
	返回404验证失败

### 手机验证 ###
(1) 发送验证码

	POST /api/users/phone_num/verify/code
	请求body中：json格式 :phone_num 手机号 
	返回200发送成功，404发送失败

(2) 验证验证码

	POST /api/users/phone_num/verify
	请求中body中： json格式 :phone_num 手机号 :code 将验证码hash之后发送
	返回200验证成功，404验证失败, 401手机未发送验证码

### 用户登陆： ###

	POST /api/users/login
	具体不变，多了用户头像返回：user_head 是一个URL

### 忘记密码: ###
（1）以邮箱方式, 后端会给用户email发送邮件，用户点击邮件应当进入修改密码页面(页面跳转由后端做)

	POST /api/users/forgetpassword/email
	请求body体： 以json方式 :stu_num 学号
	返回200，发送成功 返回404，找不到该用户 返回401 用户邮箱未验证
	
	用户点击邮件中的链接自动转跳到修改密码页面
	GET /api/users/forgetpassword/email/verify/:uid/:hash_code	
（2）以手机发送验证码方式，后端给用户发送验证码，前端接收用户发送的验证码后，如果返回正确，则进入修改密码界面

	发送验证码

	POST /api/users/forgetpassword/phone_num/send
	请求body中：json格式 :stu_num 学号
	返回200，发送成功 返回404，找不到该用户 返回401 用户手机号未验证

	验证验证码

	POST /api/users/forgetpassword/phone_num/verify
	请求中body中： json格式 :stu_num 学号 :code 将验证码hash之后发送
	返回200，发送成功 返回404，找不到该用户 返回401 用户手机号未验证

### 用户参加社团个数和报名活动个数： ###
 登陆以后在头像下面显示的那个

	GET /api/users/statistics
	返回：json, club_num: 参加社团个数; activity_num: 报名活动个数

### 所有文章展示 ###
包括咨询和活动，按照时间顺序一次返回5个

	GET /api/articles/:page_id/:club_id/:kind
	:club_id 社团账号  当为“-1”时，代表查看所有社团的文章； :kind 为0时查看咨询，为1时查看活动，为2时均查看
	返回方式与一轮相同


	
	
	
	
	
## 2、文章详情页面（包括咨询和活动） ##

### 获得文章详情： ###
	GET /api/articles/detail/:article_id
	返回json：
	title：文章标题 content：文章内容 head_url：社团头像
	type：0是新闻，1是活动（可报名）
	date：活动截止日期（新闻无用）

### 获得当前活动已报名名单: ###
与社团部分的不同,防止手机号等泄露

	GET /api/users/articles/activities/:article_id/list
	返回json：
	txt：指向一堆数据，其中每组数据为：
	uid： 学生学号 name： 学生姓名 user_head： 头像

### 获得当前文章的评论： ###
	GET /api/articles/:article_id/comments
	返回json:
	:txt指向一堆数据，其中每组数据为：
	:uid 评论人学号或者社团uid :type 1表示社团，0表示用户
	:name 评论人姓名或者社团名称 :user_head 评论人头像或者社团头像
	:content 评论详情 :time 评论时间 :comment_id 评论id
	

### 对当前文章的评论或者对评论的回复： ###  （已测）
发表评论或回复，如果是评论的回复则同时发送系统通知给被回复的用户, 后端判断如果commnet_id不等于-1则查找该comment_id评论对应用户，向其发送站内信

	POST /api/users/articles/:article_id/comments/reply/:reply_id
	：reply_id为被回复的评论的id，如果是新创建的一条回复，则该处填写-1；
	要求登陆 即headers中要有 uid 和token
	body中以json格式 :content 评论内容 
	返回200评论成功，404发送失败

### 报名活动 ###
	暂定于之前相同即可，前端可以考虑弹出一个输入框，用户可以输入备注等
	
	
	
	
	
## 3、个人信息页面 ##

以下均要求登陆 即headers中要有uid和token

个人信息详情等需要讨论，比如加入一些信息，学院，爱好等等

### 返回个人信息： ###
	GET /api/users/detail
	返回json
	:uid 学生学号 :name 学生姓名 :phone_num 手机号 :email email
	:user_head 头像 :phone_num_verify 0没验证，1已验证
	:email_verify 0没验证，1已验证

### 修改个人信息： ###
	POST /api/users/edit
	body中以json格式放置，其中修改的东西就替换掉
	:uid 学生学号 :name 学生姓名 :phone_num 手机号 :email email

### 修改头像： ###
暂定，实现方式讨论

	上传图片存储到后端？然后后端将URL保存至该用户头像处？即后端处理图片处理。
	另外是否需要在文章编辑页面提供图片存储功能？
	
### 修改邮箱或者邮箱验证 ###
（1）发送验证邮件

	POST /api/users/email/verify/
	请求body中: json格式 :stu_num(即用户的uid) :email 用户email（如果修改邮箱，这里就放修改后的，如果不修改只验证，就放原来的）
	返回200发送成功，404用户不存在

（2）验证，这个部分需要前端配合，认证成功页面需要加入一些信息，由后端通过

	用户点击邮件中的链接自动转跳到认证成功页面
	GET /api/users/email/verify/:uid/:hash_code

	
### 修改密码 ###
方式暂定
	
	是否需要邮箱验证或者手机验证？另外在登陆界面可以利用这个API提供忘记密码功能
	
	
	
	
	
## 4、社团列表（社团广场之类的） ##

### 按社团类别返回相应的社团列表 ###
   GET /api/users/clubs/abstracts/：category     
         科技类：keji  实践类：shijian 体育类：tiyu        
   返回json:       
	:txt指向一堆数据，其中每组数据为：
	:name 社团名 :head_url 社团头像
	:category 社团类型
        :club_num 社团人数
### 返回社团列表 ###   XCC                 
一次返回20个  

	GET /api/users/clubs/abstract/:page_id
	返回json: 
	:txt指向一堆数据，其中每组数据为：
	:name 社团名 :head_url 社团头像
	:category 社团类型
        :club_num 社团人数

### 社团活动列表: ###   xcc
返回一个社团的，与社团页面调用API相同，仅包括活动，按照时间顺序一次返回十个    

	GET /api/articles/activities/:page_id
        header 存放club_account
	返回方式与一轮相同
	
### 报名社团： ###          （已测）
	POST /api/users/clubs/apply/:club_id
	请求body：json格式 :reason 申请理由
	返回200发送成功，404发送失败
	
	
	
	
	
	
## 5、已报名活动 ##
以下均要求登陆 即headers中要有uid和token
	
### 已报名活动列表 ###
这个按照时间顺序返回，即最前面显示的应当是最新报名的活动，另外这里应当可以有链接可以指向相关活动的页面？

	GET /api/users/articles/activities/all
	返回json: 
	:txt指向一堆数据，其中每组数据为：
	:article_title 活动题目 
	:head_url 社团头像
	:club_name 社团名称
	:article_id 活动的article_id
	:article_abstract 活动的概要
	:time 活动发布时间


#### 取消报名 ####
	GET /api/users/articles/activities/cancel/:article_id
	返回200取消成功，404取消失败

	
	
	
	
	
## 6、已加入社团 ##
以下均要求登陆 即headers中要有uid和token

### 已加入社团列表 ###
这里已加入和审批中都会显示出来

	GET /api/users/clubs/all
	返回json:
	:txt指向一堆数据，其中每组数据为：
	:name 社团名 :head_url 社团头像 :club_id 社团id(不是社团uid) :club_num 社团目前总人数
	:status 0审批中，1已加入

### 退出社团 ###
后端发送站内信通知社团

	POST /api/users/clubs/cancel/:club_id
	请求body中放json，reason: 原因什么的	
	返回200取消成功，404取消失败
	
## 7、站内信页面 ##
展示收到的站内信，已读未读
	
### 查看站内信 ###
查看所有未读站内信     （已测）

	POST /api/users/webmails/readall
	请求header里存放用户 uid token
	返回json格式的所有站内信的社团名称、内容（前端只显示部分内容，并且区分已读未读）

### 查看某个站内信 ###
查看一个站内信       （已测）

	POST /api/users/webmails/usergetcontent/:webmail_id
	请求header里存放用户 uid token
	返回json格式的该站内信的社团名称、内容（前端显示全部内容，若该站内信之前未读则）
	
	
# 社团界面 #
以下均要求登陆 即headers中要有uid和token

## 1、社员管理 ##

### 社员名单 ###  XCC
不包括申请中的学生  

	GET /api/clubs/members/all
	返回json: 
	:txt指向一堆数据，其中每组数据为：
	:uid 学生学号 :name 学生姓名 :phone_num 手机号 :email email
	:time　入社时间 :user_head 头像
	
### 发送通知 ###
短信，email，站内信均通过这个API（如果合到一起不方便可以跟后端说将API分开）

	POST /api/clubs/infrom
	请求中body json格式 uids 发送的学生学号 content 通知内容
	type 数字 0表示站内信 1表示信息 2表示email
	返回200发送成功，404发送失败（各种可能的错误原因= =？）
	402 表示短信剩余条数已经不够了 
	405 表示选中的某些用户的邮箱或者手机未认证：看你选的是短信还是email，返回内容中以json
	返回未认证用户名单 :users[] 然后里面是一堆用户的信息 包括 name： 姓名；stu_num：即用户的uid
	

### 导出名单 ###  XCC

具体实现方式待讨论，另外这个API应当也可以用于活动报名处 
	GET /api/clubs/users/export/:uid
	uid为社团帐号
	

### 强制退社 ###  XCC
强制让某些社员退社 
	
	POST /api/clubs/members/forcequit
	请求中body json格式 uids 发送的学生学号 reason 原因
	返回200发送成功，404发送失败
	
	
## 2、社员审批 ## 

### 申请人列表 ###
	GET /api/clubs/members/apply
	返回json：
	:txt指向一堆数据，其中每组数据为：
	:uid 学生学号 :name 学生姓名 :time　报名时间
	:reason 报名理由 :user_head 头像

### 同意 ###  XCC
学生收到站内信通知 

	POST /api/clubs/members/apply/accept
	headres里   :uid(社团账号)
	body里   存放一个Json数组，各个元素为学号 :uids
	返回200发送成功，404发送失败

### 不同意 ###  XCC
学生收到站内信通知 
	
	POST /api/clubs/members/apply/refuse
	headres里   :uid(社团账号)
	body里   存放一个Json数组 :uids  :reason 拒绝原因
	返回200发送成功，404发送失败

	
	
	
	
## 3、活动，咨询 ##

前端在做的时候如果有需要记得通知后端修改。这一部分不知道前端具体的组织形式，应该需要修改

### 创建新活动，咨询 ###
创建大部分与之前相同，请求中body比之前多两个值：

	:date：活动截止日期 :type：0是新闻，1是活动

### 修改活动，咨询 ###
修改也大部分与之前相同，请求中body比之前多两个值：

	:date：活动截止日期 :type：0是新闻，1是活动

### 所有咨询展示 ###
包括咨询和活动，按照时间顺序一次返回5个

	GET /api/articles/:page_id/:club_id/:kind
	:club_id 社团账号  当为“-1”时，代表查看所有社团的文章； :kind 为0时查看咨询，为1时查看活动，为2时均查看
	返回方式与一轮相同


### 当前活动已报名名单 ###
社团使用版本，因为进行了身份验证，可以给隐私信息

	POST /api/clubs/articles/detail/:article_id/list
	返回json：
	:txt指向一堆数据，其中每组数据为：
	:uid 学生学号 :name 学生姓名 :phone_num 手机号 :email email
	:time　报名时间 :content 备注 :user_head 头像

### 获得当前文章的评论： ###     
	GET /api/articles/:article_id/comments
	返回json:
	:txt指向一堆数据，其中每组数据为：
	:uid 评论人学号或者社团uid :name 评论人姓名或者社团名称 :user_head 评论人头像或者社团头像
	:content 评论详情 :time 评论时间 :comment_id 评论id

### 回复评论： ###
发送站内信给用户通知收到一则回复？     （已测）

	POST /api/clubs/articles/:article_id/comments/reply/:reply_id
	请求body json格式 :reply 回复内容
	   reply_id为回复的那条评论的id，若为新建的评论，则为-1
	

	
	
## 4、社团信息 ##
短信数量暂时放一下

### 返回社团信息 ###

	GET /api/clubs/detail
	
	返回json:
	:name 名字 :introction 社团介绍 :head_url 头像 :category 社团类型，string，就是比如什么科技类社团啊之类的

### 修改社团信息 ###
 
	POST /api/clubs/edit
	
	body体放置json
	:name 名字 :introction 社团介绍 :category 社团类型
	如果修改了就替换，没修改就放置原来的

	成功返回200 失败返回404	

### 修改头像 ###

	这个实现还得再研究

### 上传四张图片 ###

	同上




## 5、通知页面 ##
可以查找以往通知， 对于以往通知继续发送通知, 支持更改方式

### 展示以往通知 ###
按照时间顺序一次返回5个

	GET /api/clubs/informs/all
	
	返回：json格式数组
	uids:string Json格式存的一堆学生学号
	content:string
	type:0表示站内信 1表示信息 2表示email
	time string 创建时间

### 继续发送通知 ###
可以更改方式，和原来的不一样 然后用户是一样的，就是把之前收到的uids再放到这里的uids就可以了

	POST /api/clubs/infrom
	请求中body json格式 uids 发送的学生学号 content 通知内容
	type 数字 0表示站内信 1表示信息 2表示email
	返回200发送成功，404发送失败（各种可能的错误原因= =？）
	402 表示短信剩余条数已经不够了 
	405 表示选中的某些用户的邮箱或者手机未认证：看你选的是短信还是email，返回内容中以json
	返回未认证用户名单 :users[] 然后里面是一堆用户的信息 包括 name： 姓名；stu_num：即用户的uid


## 6、站内信页面 ##
与用户的站内信页面相同 展示收到的站内信，已读未读

### 查看站内信 ###
查看所有未读站内信                （已测）

	POST /api/clubs/webmails/readall
	请求header里存放用户 uid token
	返回json格式的所有站内信的信息，并且区分已读未读
	:webmail_id int 站内信id
	:sender_id int 社团id， 若为系统通知，则为-1
	:sender_name:string
	:receiver_id:int
	:receiver_type:int 0:users 1:clubs
	:content:string
	:ifread int 0:not yet 1:already
	:time string 创建时间