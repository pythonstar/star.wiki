### 功能
将unicode字符串转换为utf8字符串。

### 参数
- s：字符串，unicode字符串。

### 返回值
utf8字符串。

### 示例
```
print star.unicode2utf8(star.gbk2unicode(filename) + u"我")
```
等同于
```
return s.encode('utf-8')
```