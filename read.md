### 功能
该函数读取并返回文件内容。

### 参数
file：文件路径，将要读取内容的文件。

### 返回值
文件内容。如果有异常发生则返回None，如果文件内容为空，则返回空串而非None。

### 示例
```
print star.read('log.txt')
```
内部实现：
```
def read(filename, binary=True):
    try:
        with open(filename, 'rb' if binary else 'r') as f:
            return f.read()
    except Exception as e:
        print e
        return None
```