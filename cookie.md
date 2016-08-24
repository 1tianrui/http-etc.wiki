####Cookie
1.类别:

>会话cookie , 持久 cookie

>区别: 失效时间

通过setCookie设置响应首部，将对应cookie贴上去

Cookie的正式名称 Http状态管理机制

Cookie存储方式和浏览器设置相关
> domin   域

> allh       是否域中所有主机都获取cookie，还是只有指定名称的主机

> path      域中与cookie相关的路劲前缀

> secure   是否只有在使用SSL连接时才发送cookie

> expiration 过期

> name     变量的名字

> value     变量的值

不同站点使用不同的域----***domin***

cookie关联web站点部分---***路径前缀***        

每次请求浏览器会根据domin进行cookie的召回