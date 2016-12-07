### 功能
将gbk字符串转换为utf-8字符串。一般Python脚本的输入参数中如果有中文时，字符串的字符集便是gbk的，如果直接输出会有乱码，因此需要转换一下。

### 参数
- s：字符串，gbk字符串。

### 返回值
utf-8字符串。

### 示例
```
print star.gbk2utf8(sys.argv[1])
```
等同于
```
s.decode('gbk', 'ignore').encode('utf-8')
```