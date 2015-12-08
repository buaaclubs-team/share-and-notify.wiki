**Leancloud：**

消息推送 web 端

前端将推送或站内信信息传到后端。 
后端接收后，发送http请求（ POST/1.1/push）到leancloud。

_Leancloud的push接口属性*：_

名称                       描述 

channels ：           推送给哪些频道，将作为条件加入 where 对象。
 
data     ：           推送的内容数据，JSON 对象，请参考 消息内容。

expiration_interval： 消息过期的相对时间，从调用API的时间开始算起，单位是「秒」。 

expiration_time ：    消息过期的绝对日期时间 

prod ：   仅对 iOS 有效。设置使用开发证书（dev）还是生产证书（prod）。当设备设置了 deviceProfile 时我们优先按照 deviceProfile 
指定的证书推送。 

push_time ：          定期推送时间 

where ：              检索 _Installation 表使用的查询条件，JSON 对象。




_前端代码部署_ 

可参考 https://leancloud.cn/docs/js_push.html
