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
def md5(buf):
    if isinstance(word, unicode):
        word = word.encode("utf-8")
    elif not isinstance(word, str):
        word = str(word)
    m = hashlib.md5()
    m.update(word)
    return m.hexdigest()
```
