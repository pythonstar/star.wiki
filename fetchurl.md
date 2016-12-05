### 功能
以urllib2.Request方式获取url源码，并通过设置User-Agent实现了简单的可抓取反爬虫站点。

### 参数
- url：字符串，网址。

### 返回值
url页面源码，失败返回None。

### 示例
```
print star.fetchurl('http://blog.csdn.net/asmcvc')
```