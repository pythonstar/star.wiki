### 功能
以requests.get方式获取url源码。参考函数：[fetchurl](https://github.com/pythonstar/star/wiki/fetchurl)。
参考函数：[fetchurl](https://github.com/pythonstar/star/wiki/fetchurl)、[gethtmlex](https://github.com/pythonstar/star/wiki/gethtmlex)

### 参数
- url：字符串，网址。
- decode：布尔，是否解码，默认根据页面编码进行解码。

### 返回值
url页面源码。

### 示例
```
print star.gethtml('https://www.douban.com/')
```
对有些采取了反爬虫措施的站点，将会失效，例如：
```
print star.fetchurl('http://blog.csdn.net/asmcvc')
```