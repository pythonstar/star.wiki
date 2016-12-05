### 功能
将日志以追加方式保存到日志文件中。每次新建日志文件请用函数[log](https://github.com/pythonstar/star/wiki/log)。

### 参数
* s：      将要被输出到日志文件的内容
* file：   选填，默认为log.txt，也可以指定路径。

### 返回值
无

### 示例
```
star.loga('hello')
star.loga('hello', 'log.txt')
```