### 功能
计算一段内容的base64编码（大写）。

### 参数
- buf：字符串，待计算base64编码的内容

### 返回值
base64编码字符串。

### 示例
```
print star.base64encode('1')
```
等同于
```
base64.b64encode(buf)
```