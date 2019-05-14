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

# 关于Git的使用
感觉对于`git`，我依旧只会`git clone `与 `git push `...

Git使用提升：[Here are all the Git commands I used last week, and what they do.](https://medium.freecodecamp.org/git-cheat-sheet-and-best-practices-c6ce5321f52)

## 对修改进行操作
```shell
# 合并当前分支与对象分支branch
git merge <branch> 
# 查看修改状态
git status
git diff --stat

# 根据Commits ID回退到某个提交
git checkout <Commits ID>
# 回退后的提交，需要加上-f
git push -f origin master

# 整合本地的细粒度提交（还未提交到远端仓库）
git rebase -i HEAD~4
# 需要对pop up 的提交信息做修改，使用fixup 忽略提交信息，只保持一个pickup提交信息
# 使用--amend保持修改
git commit --amend

```

## 对Release进行操作

```shell
git tag -a <tagName> -m "Info"
# 推送所有本地标签到远端仓库
git push origin --tags
```

## `git diff`对内容进行比较
```bash
# 罗列出两个commit之间的文件变化情况
git diff commit1 commit2 --stat
# 比较两个commit之间的某个文件详细的修改情况
git diff commit1 commit2 <filepath>
# 比较两个commit之间的所有文件详细的修改情况
git diff commit1 commit2
```

## git clone 
```shell
# 表示只克隆最近一次的提交记录，在只希望运行项目的时候很有用
git clone --depth=1 repoLink
```

## git pull
遇到冲突文件是删除的状态，需要手动在本分支进行删除，否则`git add .`之后依旧保留文件...

所以，遇到conflict的情况，一定要fix，不会自动删除。

## 使用 git submodules进行工作
- [Git-工具-子模块](https://git-scm.com/book/zh/v2/Git-%E5%B7%A5%E5%85%B7-%E5%AD%90%E6%A8%A1%E5%9D%97)
### 克隆含有子模块的项目
- 默认会包含该子模块目录,但其中还没有文件,必须使用**`git submodules init`以及`git submodules update`**拉取代码.

- 或者,在`git clone`时使用`--recursive`选项.

### 在包含子模块的项目上工作
- `git fetch`拉取上游分支来更新本地代码.使用`git merge`对其进行合并.
