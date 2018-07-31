# 创建日期
20180731

# 参考资料
- [CSDN总结：Gitlab CI/CD](https://blog.csdn.net/u010511236/article/details/79360140)
- [官方:yaml文件书写README](https://docs.gitlab.com/ee/ci/yaml/README.html)：★★★★★
- [官方:Executors 执行载体README](https://docs.gitlab.com/runner/executors/README.html)

# 基础概念
通过在项目的根目录放置.gitlab-ci.yml文件来触发pipline，文件书写遵循yml语法。**如果只想在master分支触发，则需要使用except关键字进行指定**

- .gitlab-ci.yml：配置文件
- stage：阶段，按照定义的先后顺序执行
- job：在jobs中指定对应的stage，在其下定义script字段定义对应的脚本
- script：其中定义执行脚本命令
- 其他...

# 与Heroku关联
可以参考[这篇配置](https://www.jianshu.com/p/e5dc2807200d)

- 需要在gitlab配置两个环境变量：`HEROKUAPP_NAME`（应用名）与`HEROKU_API_KEY`（用户密钥）【从heroku获得对应键值】
- 使用`dpl`进行持续发布

## Heroku部署Go语言应用的坑
- 在Heroku部署Go Web应用，不可以指定端口。需要使用环境变量`$PORT`
- 在Procfile或heroku.yml中声明`web: webApplicationName`，应用名不可以包含`dash line`
- 在`Gopkg.toml`中需要配置`[metadata.heroku]`的内容包括
```toml
[metadata.heroku]
  root-package = "github.com/grafana/grafana"# 应用根目录
  go-version = "1.10.3"# 指定的go version
  install = [ "./pkg/cmd/grafana" ] # 指定编译的应用
  ensure = false # dep ensure
```

## Heroku部署调试
可以使用`heroku logs --tail`查看详细的build log

# 结束语
感觉对于`git`，我依旧只会`git clone `与 `git push `...

Git使用提升：[Here are all the Git commands I used last week, and what they do.](https://medium.freecodecamp.org/git-cheat-sheet-and-best-practices-c6ce5321f52)
