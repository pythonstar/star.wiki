### 功能
该装饰器限制一个函数的执行用时（单位s），如果函数执行时间超过指定时间，则抛出异常，异常类型：Exception。函数功能同[timelimited](https://github.com/pythonstar/star/wiki/timelimited)

### 参数
整数，单位s

### 返回值
无

### 示例
```
@star.timelimit(2)
def test():
    pass
```