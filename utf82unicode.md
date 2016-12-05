### 功能
将utf8字符串转换为unicode字符串。

### 参数
- s：字符串，utf8字符串。

### 返回值
unicode字符串。

### 示例
```
print star.utf82unicode(s)
```
等同于
```
s.decode('utf-8', 'ignore')
```