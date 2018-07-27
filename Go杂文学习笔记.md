# 创建日期
20180727

# 项目组织
对于多项目的组织,使用软链接!

`ln -s /project/directory /gopath/src/project-director`

# 关于go test
**主要是可以使用`-run regexp`来指定想要测试的函数!!!**
```shell
go help testflag

#这里我介绍几个我们常用的参数：

#-bench regexp 执行相应的 benchmarks，例如 -bench=.
#-cover 开启测试覆盖率
#-run regexp 只运行 regexp 匹配的函数，例如 -run=Array 那么就执行包含有 Array 开头的函数
#-v 显示测试的详细命令

#需要在go test 后面再指定我们需要测试的test.go 文件和 它的源文件
go test -v xxx.go xxx_test.go
```

# dep
dep是go语言依赖管理工具，对于空的项目使用 `dep init` 初始化依赖配置，其会生成**三个文件(夹)**:
- `Gopkg.toml`
- `Gopkg.lock`
- `vendor/` 

我们可以使用 `dep ensure -add github.com/pkg/errors` 添加依赖，运行之后，其会在 toml 文件中添加如下锁：

```toml
[[constraint]]
  name = "github.com/pkg/errors"
  version = "0.8.0"
```

**目前市场上常用的包管理工具主要有godep、glide、dep**