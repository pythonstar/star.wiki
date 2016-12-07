
### 功能
查找所有可匹配的内容。参考函数[find](https://github.com/pythonstar/star/wiki/find)，[search](https://github.com/pythonstar/star/wiki/search)。

### 参数
- reg：字符串，正则表达式。
- content：字符串，待查找字符串。

### 返回值
元素为元组的列表，匹配失败返回None。

### 示例
```
s = 'dd10aa20ccdd30aa40ccdd50aa60ccdd70aa80cc'
r = star.findall('dd(.*?)aa(.*?)cc', s)

# [('10', '20'), ('30', '40'), ('50', '60'), ('70', '80')]
```

等同：
```
re.findall(reg, content)
```