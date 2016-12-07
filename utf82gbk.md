### 功能
将utf-8字符串转换为gkb字符串。

### 参数
- s：字符串，utf-8字符串。

### 返回值
gkb字符串。

### 示例
```
print star.utf82gbk('我')
```
等同于
```
s.decode('utf-8', 'ignore').encode('gbk')
```