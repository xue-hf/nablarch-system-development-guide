# 版本管理规则

## 分支创建规则

原则上遵循[git flow](https://nvie.com/posts/a-successful-git-branching-model/)。

开发期间，只需要关注`develop`分支和`feature`分支即可。
`master`和`release`等分支在开发时无需关注。

基本流程如下：
- 从`develop`分支创建`feature`分支
- `feature`分支开发完成后合并到`develop`分支
- 如果`feature`分支存在时间较长，请适时将`develop`分支的变更合并进来

创建功能分支时，请使用`feature/<功能名>`的格式。

`<功能名>`根据要开发的功能或用户故事命名。
理想情况下，名称应能让人大致了解内容，但由于变更详情会记录在提交注释中，因此即使分支名无法区分也没有问题。


## 合并到develop分支

只有经过功能确认和代码审查的Pull Request才能合并到`develop`分支。

`develop`分支是全体开发人员共用的分支。如果向该分支提交包含编译错误或缺陷的代码，将影响全体开发人员的工作。
例如，以下代码禁止提交：

- 会发生编译错误的代码
- 存在格式错误的配置文件（会导致应用程序无法启动）

如果发现自己的提交导致了错误，请立即处理。
即使是注释掉等方式，也请尽快消除错误。
这是为了不给其他开发人员造成困扰。


## feature分支的生命周期

如果`feature`分支存在时间过长，与`develop`分支的差异会变大，
合并时可能会出现故障。
请按以下方式操作，避免与`develop`分支的差异过大：

- 以小单位开发`feature`分支并合并到`develop`分支
- 如果`feature`分支存在时间较长，请在开发过程中将`develop`分支的变更合并进来

在将`feature`分支合并到`develop`分支之前，请先（通过`git fetch`、`git pull`等方式）
确认`develop`分支是否有更新。
如果确认后发现与`develop`分支差异较大，请先将`develop`分支合并到`feature`分支进行功能确认，
然后再合并到`develop`分支。


## 禁止force push

禁止执行force push。

请不要强行进行rebase操作。提交日志变乱也没关系。

`develop`分支在GitBucket上的设置中配置为禁止force push。
