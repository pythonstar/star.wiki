### 功能
该类用于打印函数耗时，基本功能同[logtime](https://github.com/pythonstar/star/wiki/logtime)、[logtimewithname](https://github.com/pythonstar/star/wiki/logtimewithname)。非装饰器实现形式。

### 参数
字符串

### 返回值
无

### 示例
```
def scan():
    t = TimeRecorder(scan.func_name)
    time.sleep(1)
    return 1
```