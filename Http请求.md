
方法：GET还是POST，GET仅请求资源，POST会附带用户数据；

路径：/full/url/path；

域名：由Host头指定：Host: www.sina.com.cn

以及其他相关的Header；

HTTP协议是一种文本协议，所以，它的格式也非常简单。HTTP GET请求的格式：

>GET /path HTTP/1.1

Header1: Value1

Header2: Value2

Header3: Value3

每个Header一行一个，换行符是\r\n。

HTTP POST请求的格式：

>POST /path HTTP/1.1

Header1: Value1

Header2: Value2

Header3: Value3


body data goes here...

当遇到连续两个\r\n时，Header部分结束，后面的数据全部是Body。

HTTP响应的格式：

>200 OK

Header1: Value1

Header2: Value2

Header3: Value3

>body data goes here...


HTTP本质
>浏览器发送一个HTTP请求；

服务器收到请求，生成一个HTML文档；

服务器把HTML文档作为HTTP响应的Body发送给浏览器；

浏览器收到HTTP响应，从HTTP Body取出HTML文档并显示。
