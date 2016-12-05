### 功能
计算一段内容的MD5值（小写）。

### 参数
- buf：待计算MD5的内容。

### 返回值
32个字符长度的字符串，小写MD5。

### 示例
```
print star.md5('hello')
```
内部实现：
```
def md5(buf):
    m2 = hashlib.md5()
    m2.update(buf)
    return m2.hexdigest()
```
