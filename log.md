### 功能
将日志保存到新建日志文件中。追加方式保存日志请用函数[loga](https://github.com/pythonstar/star/wiki/loga)。

### 参数
* s：      将要被输出到日志文件的内容
* file：   选填，默认为log.txt，也可以指定路径。
* mode：   选填，日志文件的打开方式，默认为读写+重新创建，也可以重新指定。

### 返回值
无

### 示例
```
star.log('hello')
star.log('hello', 'log.txt')
```