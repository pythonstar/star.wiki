### 功能
以urllib.urlretrieve方式下载网络文件。

### 参数
- url：字符串，网址。
- f: 字符串，本地文件路径。

### 返回值
成功返回本地文件路径，失败返回None。

### 示例
```
star.download('http://blog.csdn.net/asmcvc', '1.png')
```