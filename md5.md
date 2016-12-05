### 功能
计算一段内容的MD5值（小写）。

### 参数
- buf：待计算MD5的内容。

### 返回值
32个字符长度的字符串，小写MD5。

### 示例
```
print star.md5('hello')
print star.md5(1)
```
内部实现：
```
def md5hex(buf):
    if isinstance(buf, unicode):
        buf = buf.encode("utf-8")
    elif not isinstance(buf, str):
        buf = str(buf)
    m = hashlib.md5()
    m.update(buf)
    return m.hexdigest()
```
