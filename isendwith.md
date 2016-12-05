### 功能
判断文件路径是否以指定内容结尾。

### 参数
- file：字符串，文件路径。
- endstring：字符串元组，以指定多个后缀。

### 返回值
布尔，若指定的多个后缀中有至少一个命中返回True，全部不命中返回False。

### 示例
```
# 不定参数会自动被存储为一个元组
print star.file.isendwith(filename, "txt", "apk")
```
等同效果：
```
print star.file.isEndWith(filename, ["txt", "apk"])
def isEndWith(file, endstring):
    return True in map(file.endswith, endstring)
```