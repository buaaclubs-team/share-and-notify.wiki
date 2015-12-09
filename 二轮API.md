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

### 用户登陆： ###
	POST /api/users/login
	具体不变，多了用户头像返回：user_head 是一个URL

### 用户参加社团个数： ###
 登陆以后在头像下面显示的那个

	GET /api/:u_id/clubs/num
	返回：json, num: 参加社团个数

### 用户报名活动个数: ###
 登陆以后在头像下面显示的那个

	GET /api/:u_id/articles/activities/num
	返回：json, num: 报名活动个数

### 所有文章展示 ###
包括咨询和活动，按照时间顺序一次返回十个

	GET /api/articles/:page_id
	返回方式与一轮相同

### 所有咨询展示 ###
仅包括咨询，按照时间顺序一次返回十个

	GET /api/articles/news/:page_id
	返回方式与一轮相同

### 所有活动展示 ###
仅包括活动，按照时间顺序一次返回十个

	GET /api/articles/activities/:page_id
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
	:uid 评论人学号 :name 评论人姓名 :user_head 评论人头像
	:content 评论详情 :time 评论时间 :comment_id 评论id

### 对当前文章评论： ###
	POST /api/articles/:article_id/comments/create
	要求登陆 即headers中要有 uid 和token
	body中以json格式 :content 评论内容
	返回200评论成功，404发送失败

### 报名 ###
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

	
### 手机验证 ###
(1) 发送验证码

	GET /api/users/phone_num/verify/code
	返回200发送成功，404发送失败

(2) 验证验证码

	POST /api/users/phone_num/verify
	请求中body中： json格式 :code 放置验证码

	返回200验证成功，404验证失败
	
### 邮箱验证 ###
（1）发送验证邮件

	GET /api/users/email/verify/
	返回200发送成功，404发送失败

（2）验证，这个部分不需要前端做

	用户点击邮件中的链接自动转跳到认证成功页面
	GET /api/users/email/verify/:hash_code

	
### 修改密码 ###
方式暂定
	
	是否需要邮箱验证或者手机验证？另外在登陆界面可以利用这个API提供忘记密码功能
	
	
	
	
	
## 4、社团列表（社团广场之类的） ##

### 返回社团列表 ###
返回几个或者全部？

	GET /api/users/clubs/abstract/:page_id
	返回json: 
	:txt指向一堆数据，其中每组数据为：
	:name 社团名 :head_url 社团头像
	:introduce 社团介绍 :time 社团建立时间

### 社团活动列表: ###
与社团页面调用API相同，仅包括活动，按照时间顺序一次返回十个

	GET /api/articles/activities/:page_id
	返回方式与一轮相同
	
### 报名社团： ###
	POST /api/users/clubs/apply/:club_id
	请求body：json格式 :reason 申请理由
	返回200发送成功，404发送失败
	
	
	
	
	
	
## 5、已报名活动 ##
以下均要求登陆 即headers中要有uid和token
	
### 已报名活动列表 ###
	GET /api/users/articles/activities/all
	返回json: 
	:txt指向一堆数据，其中每组数据为：
	title：活动题目 :article_id 活动id

#### 取消报名 ####
	GET /api/users/articles/activities/cancel/:article_id
	返回200取消成功，404取消失败

	
	
	
	
	
## 6、已报名社团 ##
以下均要求登陆 即headers中要有uid和token

### 已报名活动列表 ###
	GET /api/users/clubs/all
	返回json:
	:txt指向一堆数据，其中每组数据为：
	:name 社团名 :head_url 社团头像 :club_id 社团id(不是社团uid)
	:status 0审批中，1已加入

### 取消报名 ###
	GET /api/users/clubs/cancel/:club_id
	返回200取消成功，404取消失败
	
	
	
	
	
# 社团界面 #
以下均要求登陆 即headers中要有uid和token

## 1、社员管理 ##

### 社员名单 ###
不包括申请中的学生

	GET /api/clubs/members/all
	返回json: 
	:txt指向一堆数据，其中每组数据为：
	:uid 学生学号 :name 学生姓名 :phone_num 手机号 :email email
	:time　入社时间 :user_head 头像
	
### 发送email ###
	POST /api/clubs/members/sendemail
	请求中body json格式 uids 发送的学生学号 content 通知内容
	返回200发送成功，404发送失败
	
### 发送短信 ###
	POST /api/clubs/members/sendmessage
	请求中body json格式 uids 发送的学生学号 content 通知内容
	返回200发送成功，404发送失败

#### 导出名单 ####
	具体实现方式待讨论
	POST /api/clubs/users/export
	请求中body json格式 uids 发送的学生学号
	
	
	
	
	
## 2、社员审批 ##

### 申请人 ###
	GET /api/clubs/members/apply
	返回json：
	:txt指向一堆数据，其中每组数据为：
	:uid 学生学号 :name 学生姓名 :time　报名时间
	:reason 报名理由 :user_head 头像

### 同意 ###
	GET /api/clubs/members/apply/accept/:user_id
	返回200发送成功，404发送失败

### 不同意 ###
	POST /api/clubs/members/apply/refuse/:user_id
	请求body json格式 :reason 拒绝原因
	返回200发送成功，404发送失败

	
	
	
	
## 3、活动，咨询 ##

### 创建新活动，咨询 ###
创建大部分与之前相同，请求中body比之前多两个值：

	:date：活动截止日期 :type：0是新闻，1是活动

### 修改活动，咨询 ###
修改也大部分与之前相同，请求中body比之前多两个值：

	:date：活动截止日期 :type：0是新闻，1是活动

### 所有咨询展示 ###
仅包括咨询，按照时间顺序一次返回十个

	GET /api/articles/news/:page_id
	返回方式与一轮相同

### 所有活动展示 ###
仅包括活动，按照时间顺序一次返回十个

	GET /api/articles/activities/:page_id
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
	:uid 评论人学号 :name 评论人姓名 :user_head 评论人头像
	:content 评论详情 :time 评论时间 :comment_id 评论id

### 回复评论： ###
	POST /api/clubs/articles/:article_id/comments/reply/:comment_id
	请求body json格式 :reply 回复内容
	

	
	
## 4、社团信息 ##
暂定