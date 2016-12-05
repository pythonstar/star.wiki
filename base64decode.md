### 功能
解码一段base64编码的字符串。

### 参数
- s：字符串，base64编码的字符串。

### 返回值
解码后的字符串。

### 示例
```
print star.base64decode('MQ==')
```
等同于
```
base64.b64decode(s)
```