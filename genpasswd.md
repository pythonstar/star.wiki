### 功能
生成随机密码。

### 参数
- length：整数，指定密码长度。
- chars：可选。密码字符集，默认为：string.letters + string.digits。

### 返回值
字符串，length长度的随机密码。

### 示例
```
print star.genpasswd(8)
```
内部实现：
```
def genpasswd(length=8, chars = string.letters + string.digits):
    return ''.join([choice(chars) for i in range(length)])
```
