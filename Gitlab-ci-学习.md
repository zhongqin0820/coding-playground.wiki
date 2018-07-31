# 创建日期
20180731

# 参考资料
- [CSDN总结：Gitlab CI/CD](https://blog.csdn.net/u010511236/article/details/79360140)
- [官方:yaml文件书写README](https://docs.gitlab.com/ee/ci/yaml/README.html)
- [官方:Executors 执行载体README](https://docs.gitlab.com/runner/executors/README.html)


# 与Heroku关联
可以参考[这篇配置](https://www.jianshu.com/p/e5dc2807200d)

- 需要在gitlab配置两个环境变量：`HEROKUAPP_NAME`（应用名）与`HEROKU_API_KEY`（用户密钥）【从heroku获得对应键值】
- 使用`dpl`进行持续发布

# 结束语
感觉对于`git`，我依旧只会`git clone `与 `git push `...
