### 功能
以requests.get方式获取url源码。与[gethtml](https://github.com/pythonstar/star/wiki/gethtml)不同的是，通过设置headers可以抓取设置了反爬虫的站点。
参考函数：[fetchurl](https://github.com/pythonstar/star/wiki/fetchurl)

### 参数
- url：字符串，网址。

### 返回值
url页面源码。

### 示例
```
print star.gethtmlex('http://blog.csdn.net/asmcvc')
```