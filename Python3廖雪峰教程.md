[教程地址](https://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000)
# 配置
## pip换豆瓣源
在用户根目录下,创建一个名为`.pip`的目录,进入`.pip`目录后创建一个`pip.conf`的文件,输入:
```text
[global]
index-url = https://pypi.douban.com/simple
[install]
trusted-host=pypi.douban.com
```

# 基础
## and 和 or
python 中使用`and`和`or`表示逻辑与和逻辑或;使用`xor`表示异或

## raw_input()与input()
前者将输入处理成字符串，后者按照格式化输入

[区别分析](https://www.cnblogs.com/yunquan/p/6950685.html)

## 序列化(持久化)
把变量从内存中变成可存储或传输的过程称之为序列化，在Python中叫pickling，在其他语言中也被称之为serialization，marshalling，flattening等等，都是一个意思。Python提供了pickle模块来实现序列化。json模块的dumps()和loads()函数是定义得非常好的接口的典范。

# 模块
为了避免模块名冲突，Python又引入了按目录来组织模块的方法，称为包（Package）。引入了包以后，只要顶层的包名不与别人冲突，那所有模块都不会与别人冲突。

[Built-in Functions](https://docs.python.org/3/library/functions.html)
## Anaconda
[Anaconda入门使用指南](http://python.jobbole.com/87522/)