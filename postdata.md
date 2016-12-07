### 功能
该函数通过使用urllib2.Request来实现post数据功能。参考函数[post](https://github.com/pythonstar/star/wiki/post)。

### 参数
- url：字符串，请求页面网址。
- data：字典，待发送数据。
- headers：字典，发送数据头。可选，默认为None。

### 返回值
字符串，返回的应答数据。

### 示例
```
print star.postdata("http://www.xxxx.com/track/123456/send", {'param1': 0, "param2": 0})
```