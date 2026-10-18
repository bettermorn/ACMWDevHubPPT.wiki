# 开发中使用GitHub的方法

## IDE连接GitHub

- Python: Pycharm/Spyder
- Java: IDEA/Eclipse/Android Studio
- C++:Visual Studio/VS Code, etc. 在VS Code中查看代码local history，参考
[How to view the Git History in Visual Studio Code](https://bobbyhadz.com/blog/view-vscode-local-history) 即查看timeline，open changes. 

## GitHub Desktop
- [GitHub Desktop 使用文档](https://docs.github.com/en/desktop)

# Git参考
- 理解代码版本控制https://gitee.com/progit/    以及https://git-scm.com/book/zh/v2  
- 参考视频 [Git详解](https://www.bilibili.com/video/BV1Gv421i7wW) [『教程』一看就懂！Github基础教程](https://www.bilibili.com/video/BV1hS4y1S7wL) 以及其他视频 [github仓库中创建目录](https://www.bilibili.com/video/BV1re411k7qS)
- 具体细节[Git学习手册](https://git-scm.com/book/zh/v2/%E8%B5%B7%E6%AD%A5-Git-%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%9F)

# 用GitHub做敏捷开发软件项目管理
[用GitHub做敏捷开发软件项目管理](https://github.com/bettermorn/ACMWDevHubPPT/wiki/%E7%94%A8GitHub%E5%81%9A%E6%95%8F%E6%8D%B7%E5%BC%80%E5%8F%91%E8%BD%AF%E4%BB%B6%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86)


# 如何使用VCS建立代码仓库并使用

1. 一位开发者在github建立仓库

2. 在IDE里连接到仓库，通常可以使用https方式，较为简单，需要用github/gitee用户名和密码。VCS菜单有响应功能。也可以直接在command窗口用命令行 git clone https://,,,,.git/，然后用IDE打开项目。
3. 每个开发者分别在自己的IDE里提交(push)代码或者文档。
4. 其他开发者在IDE获取(pull)最新代码。
5. 所有开发者在IDE完成(push/pull)操作。
6. 开发者在自己的IDE查看仓库更新历史。
7. 注意：
* 解决冲突问题。
* 只能建一个仓库。


# Git 使用与分支管理规范

**版本**：v1.0  
**适用范围**：所有研发成员  
**目标**：统一团队 Git 使用方式，降低协作冲突，提高代码可追踪性、可审查性和可回滚性。

# 1. 规范目标

本规范用于解决以下问题：

- 分支命名混乱
- 提交信息不统一
- 历史记录难以阅读
- 合并方式不一致
- 冲突处理方式混乱
- 随意 force push 导致协作问题
- 主干分支不稳定

本规范的核心原则：

1. **主干稳定**
2. **个人分支灵活**
3. **公共分支禁止随意改写历史**
4. **所有合并必须可追踪、可审查、可回滚**
5. **优先降低团队协作成本，而不是追求个人习惯**

---

# 2. 分支模型

本团队采用以下分支类型：

- `main`
- `develop`（可选，若团队不使用可删除）
- `feature/*`
- `fix/*`
- `hotfix/*`
- `release/*`

---

## 2.1 main 分支

### 定义
`main` 为生产主干分支，始终保持可发布状态。

### 规则
- 禁止直接 push 到 `main`
- 必须通过 Pull Request / Merge Request 合并
- 必须通过 CI 检查
- 必须至少经过 1 人 Code Review
- 紧急修复也必须走规范流程（除非团队明确授权）

### 说明
`main` 代表当前可交付代码，不允许在该分支上直接开发功能。

---

## 2.2 develop 分支（可选）

> 如果团队采用 trunk-based development（主干开发），可以删除本节，不使用 `develop`。

### 定义
`develop` 为日常集成分支，用于汇总多个功能开发结果。

### 规则
- 日常功能先合入 `develop`
- 测试稳定后再进入 `main`
- 禁止直接在 `develop` 上开发
- 必须通过 PR 合并

### 适用场景
- 多人并行开发较多
- 存在独立测试环境
- 发布节奏按版本管理

如果团队规模不大、迭代快，建议**不使用 `develop`**，直接采用：
- feature → main

---

## 2.3 feature 分支

### 定义
用于开发新功能、优化已有功能、非紧急需求改动。

### 命名规范
```bash
feature/模块名-功能名
feature/user-avatar
feature/order-refund
feature/login-captcha
```

### 创建方式
从 `main` 或 `develop` 拉出（由团队流程决定）：

```bash
git checkout main
git pull origin main
git checkout -b feature/user-avatar
```

### 规则
- 一个 feature 分支只做一类功能改动
- 不允许把多个无关需求放在同一分支
- 分支生命周期尽量短
- 开发完成后通过 PR 合并
- 合并后应删除分支

---

## 2.4 fix 分支

### 定义
用于普通缺陷修复，不影响线上紧急可用性的问题。

### 命名规范
```bash
fix/模块名-问题名
fix/user-null-pointer
fix/order-price-calc
```

### 规则
- 从 `main` 或 `develop` 拉出
- 修复完成后通过 PR 合并
- 如果修复针对当前线上问题且需紧急上线，使用 `hotfix/*`

---

## 2.5 hotfix 分支

### 定义
用于线上紧急故障修复。

### 命名规范
```bash
hotfix/问题简述
hotfix/payment-callback-error
hotfix/login-token-expired
```

### 创建方式
必须从 `main` 拉出：

```bash
git checkout main
git pull origin main
git checkout -b hotfix/payment-callback-error
```

### 规则
- 仅修复线上紧急问题
- 禁止混入新功能
- 修复后必须优先合回 `main`
- 如果团队使用 `develop`，还必须同步合回 `develop`

---

## 2.6 release 分支

### 定义
用于版本发布准备、发布前测试、仅做发布相关修正。

### 命名规范
```bash
release/1.5.0
release/2.0.0
```

### 规则
- 只允许做发布必要修复
- 不允许继续叠加新功能
- 发布完成后合回 `main`
- 若使用 `develop`，也需回合 `develop`

---

# 3. 分支保护规则

以下分支必须配置保护策略：

- `main`
- `develop`（若使用）
- `release/*`（可选）

### 保护要求
1. 禁止直接 push
2. 禁止删除
3. 禁止非管理员 force push
4. 必须通过 CI
5. 必须通过 Code Review
6. PR 必须解决所有讨论项后方可合并

---

# 4. 提交规范

---

## 4.1 提交基本原则

每次 commit 应满足：

- 表达一个清晰意图
- 改动尽量聚焦
- 便于回滚
- 便于 review
- 不包含无关文件变更

禁止：
- 一个 commit 同时修改多个无关问题
- 把格式化、重构、业务改动混在一起
- 提交调试代码、临时代码、无意义文件

---

## 4.2 提交信息格式

推荐采用以下格式：

```bash
: 
```

示例：

```bash
feat: add avatar upload api
fix: correct refund amount calculation
refactor: simplify token validation logic
docs: update deployment instructions
test: add unit tests for order service
chore: upgrade eslint config
```

---

## 4.3 type 类型定义

### `feat`
新增功能

```bash
feat: add order export feature
```

### `fix`
修复缺陷

```bash
fix: handle null user profile
```

### `refactor`
重构，不改变外部行为

```bash
refactor: extract payment validation logic
```

### `docs`
文档变更

```bash
docs: update api usage examples
```

### `test`
测试相关

```bash
test: add integration tests for login flow
```

### `chore`
工具、配置、构建脚本等非业务改动

```bash
chore: upgrade node version to 20
```

### `style`
仅代码格式变更，不影响逻辑

```bash
style: format user service with prettier
```

### `perf`
性能优化

```bash
perf: reduce db queries in order list api
```

---

## 4.4 提交信息要求

### 应做到
- 使用英文或团队统一语言
- 清楚表达做了什么
- 主题句简洁明确
- 尽量不要超过一行太长

### 禁止使用
```bash
fix bug
update
修改一下
改了点东西
final
test
111
aaa
临时提交
```

---

# 5. 本地开发规范

---

## 5.1 开发前必须同步主干

开始新任务前：

```bash
git checkout main
git pull origin main
git checkout -b feature/xxx
```

禁止从过期分支直接复制新分支。

---

## 5.2 小步提交

建议：
- 一次完成一个逻辑点就提交
- 不要攒一个超大 commit
- 一个 PR 不要过大，尽量控制 review 成本

推荐：
- 小步开发
- 按功能点提交
- 在 PR 前再整理历史

---

## 5.3 个人分支同步主干方式

个人分支同步主干，默认使用 **rebase**：

```bash
git fetch origin
git rebase origin/main
```

原因：
- 保持个人分支历史整洁
- 避免大量 “merge main into feature” 噪音提交

---

## 5.4 公共分支禁止随意 rebase

如果一个分支是多人共同开发、已被多人拉取使用：

- 禁止随意 `rebase`
- 禁止随意 `push --force`

这类分支如需同步主干，使用：

```bash
git fetch origin
git merge origin/main
```

---

# 6. Pull Request / Merge Request 规范

---

## 6.1 所有代码合并必须通过 PR/MR

禁止：
- 直接 push 到主干
- 不经 review 合并代码
- 口头说一声就上线

---

## 6.2 PR 标题规范

建议格式：

```bash
[模块] 功能/修复说明
```

示例：

```bash
[User] add avatar upload support
[Order] fix refund amount calculation
[Auth] refactor token validation logic
```

---

## 6.3 PR 描述必须包含

每个 PR 应至少写明：

1. **背景**
2. **改动内容**
3. **影响范围**
4. **测试说明**
5. **风险说明**
6. **是否涉及数据库 / 配置 / 接口兼容**

模板示例：

```markdown
## 背景
需要支持用户头像上传功能。

## 改动内容
- 新增头像上传接口
- 增加文件大小校验
- 增加图片类型校验
- 前端增加上传入口

## 影响范围
- 用户中心
- 文件存储服务

## 测试说明
- 本地接口测试通过
- 单元测试通过
- 手工验证 jpg/png 上传成功
- 超大文件上传被拦截

## 风险说明
- 涉及文件存储配置
- 需确认生产环境 OSS 权限配置正确

## 其他
- 无数据库变更
- 无破坏性接口变更
```

---

## 6.4 PR 大小控制

建议：
- 普通 PR 控制在易于 review 的范围
- 如果改动过大，应拆分为多个 PR

经验建议：
- 尽量不要一次提交几千行逻辑变更
- 重构、格式化、业务修改尽量拆开

---

## 6.5 Review 规则

- 至少 1 名研发审批通过
- 核心模块建议 2 人审批
- 有评论必须响应
- 未解决 review 意见不得合并

Review 关注点包括：
- 正确性
- 可维护性
- 可读性
- 性能
- 安全性
- 边界条件
- 是否有测试

---

# 7. 合并策略规范

这是最核心的一部分。

---

## 7.1 总原则

- **个人分支开发阶段可 rebase**
- **公共分支禁止随意改写历史**
- **主干合并方式必须统一**

---

## 7.2 主干默认合并策略

### 推荐方案 A：Squash Merge
适用于：
- 业务系统
- 追求主干整洁
- 团队按 PR 追踪需求

规则：
- 一个 PR 合并到 `main` 时，默认使用 **Squash Merge**
- 分支内部零散提交不直接进入主干
- squash 后的提交信息应重新整理清楚

### 推荐原因
- `main` 历史简洁
- 一个需求对应一个提交
- 回滚操作直观

---

## 7.3 可选方案 B：Merge Commit (`--no-ff`)
适用于：
- 需要保留完整协作历史
- 审计要求高
- 想保留 PR 边界

规则：
- 合并到主干时统一使用 merge commit
- 保留完整分支历史
- 禁止开发者自行混用 squash / rebase merge

---

## 7.4 本团队默认建议

如果没有特殊要求，建议采用：

### 日常默认：
- **个人分支同步主干：rebase**
- **合入主干：squash merge**

如果项目需要保留完整历史，再改为：
- **合入主干：merge commit**

---

# 8. 合并前检查清单

PR 合并前必须确认：

- [ ] 代码已自测
- [ ] CI 已通过
- [ ] 冲突已解决
- [ ] Review 意见已处理
- [ ] 提交历史已整理
- [ ] 无调试代码
- [ ] 无无关文件改动
- [ ] 涉及配置修改已说明
- [ ] 涉及数据库变更已说明
- [ ] 涉及兼容性风险已说明

---

# 9. 冲突处理规范

---

## 9.1 冲突处理原则

冲突处理不是简单“选一边”，而是要理解双方改动意图。

禁止：
- 不看代码直接全选 current / incoming
- 解决冲突后不测试
- 让编译通过就算完事

---

## 9.2 处理流程

### 如果是 rebase 冲突
```bash
git fetch origin
git rebase origin/main
```

出现冲突后：

1. 打开冲突文件
2. 理解双方逻辑
3. 手动编辑为正确结果
4. 删除冲突标记
5. 标记解决：
   ```bash
   git add 
   ```
6. 继续 rebase：
   ```bash
   git rebase --continue
   ```

如需放弃：
```bash
git rebase --abort
```

---

## 9.3 如果是 merge 冲突

```bash
git merge origin/main
```

出现冲突后：

1. 修改冲突文件
2. `git add `
3. 提交 merge 结果：
   ```bash
   git commit
   ```

放弃：
```bash
git merge --abort
```

---

## 9.4 冲突解决后必须验证

必须至少完成：

- 编译 / 构建通过
- 单元测试通过（如有）
- 核心功能手测通过

---

# 10. 回滚规范

---

## 10.1 回滚原则

公共分支发现问题时，优先使用 **revert**，禁止直接改历史。

---

## 10.2 回滚普通提交

```bash
git revert 
```

---

## 10.3 回滚 merge commit

```bash
git revert -m 1 
```

执行前必须确认 merge commit 的父提交关系。

---

## 10.4 禁止在公共分支使用 reset + force push 回滚

禁止行为：

```bash
git reset --hard 
git push --force
```

适用于私有未共享分支的操作，不适用于公共分支。

---

# 11. Force Push 规范

---

## 11.1 允许场景

仅在以下场景允许 `push --force`：

- 个人未共享分支
- 提交 PR 前整理历史
- 明确确认无人依赖该分支

推荐使用：

```bash
git push --force-with-lease
```

而不是：

```bash
git push --force
```

---

## 11.2 禁止场景

以下场景禁止 force push：

- `main`
- `develop`
- `release/*`
- 多人共享开发分支
- 已通知他人基于该分支开发的分支

---

# 12. 分支删除规范

---

## 12.1 合并后删除分支

功能完成且已合入目标分支后，应删除远程与本地分支。

本地删除：
```bash
git branch -d feature/user-avatar
```

远程删除：
```bash
git push origin --delete feature/user-avatar
```

---

## 12.2 禁止长期保留无效分支

长期未使用分支会造成：
- 误操作
- 历史混乱
- 分支污染

建议定期清理。

---

# 13. 标签（Tag）规范

---

## 13.1 使用场景
Tag 用于标记版本发布节点。

示例：
```bash
v1.0.0
v1.2.3
v2.0.0-beta.1
```

---

## 13.2 创建方式

```bash
git tag -a v1.2.0 -m "release version 1.2.0"
git push origin v1.2.0
```

---

## 13.3 规则
- 只有发布负责人或管理员可打正式版本 Tag
- Tag 一经发布禁止修改
- 错误 Tag 应新建修正版本，不建议覆盖历史

---

# 14. 推荐命令清单

---

## 14.1 创建功能分支
```bash
git checkout main
git pull origin main
git checkout -b feature/xxx
```

---

## 14.2 查看状态
```bash
git status
```

---

## 14.3 提交代码
```bash
git add .
git commit -m "feat: add xxx"
```

---

## 14.4 同步主干（个人分支）
```bash
git fetch origin
git rebase origin/main
```



## 14.5 推送分支
```bash
git push origin feature/xxx
```

首次推送：
```bash
git push -u origin feature/xxx
```



## 14.6 整理提交历史
```bash
git rebase -i origin/main
```



## 14.7 查看分支图
```bash
git log --graph --oneline --all --decorate
```



## 14.8 删除分支
```bash
git branch -d feature/xxx
git push origin --delete feature/xxx
```



# 15. 常见禁止行为

以下行为原则上禁止：

- 直接向 `main` push
- 不经 review 合并代码
- 使用无意义 commit message
- 在一个分支中混入多个无关需求
- 在公共分支上 rebase 并 force push
- 解决冲突后不做验证
- 把调试代码提交到远程
- 合并前不看 CI 结果
- 热修复中夹带新功能
- 用个人习惯破坏团队统一规范


# 16. 特殊情况处理


## 16.1 紧急线上事故
若必须立即修复线上问题：

1. 从 `main` 拉 `hotfix/*`
2. 快速修复
3. 走最小化 review
4. 合回 `main`
5. 同步回 `develop` / 其他维护分支
6. 补充测试和事故记录


## 16.2 大型重构
大型重构建议：
- 拆小 PR
- 先做纯重命名 / 纯搬迁 / 纯格式化
- 再做逻辑修改
- 降低 review 难度和冲突概率


## 16.3 数据库变更
涉及数据库 migration 的 PR 必须额外说明：

- 是否向前兼容
- 是否需要灰度
- 是否能回滚
- 数据修复脚本如何执行


# 17. 建议的默认工作方式

如果团队没有特殊要求，建议采用以下默认流程：

### 开发流程
1. 从 `main` 拉 `feature/*`
2. 本地开发，小步提交
3. 个人分支用 `rebase main` 同步
4. 提交 PR
5. CI + Review
6. 使用 **Squash Merge** 合入 `main`
7. 删除分支

### 紧急修复流程
1. 从 `main` 拉 `hotfix/*`
2. 修复问题
3. 快速 review
4. 合入 `main`
5. 同步回其他分支
6. 打 Tag / 发布



# 18. 一句话总结

本规范的核心不是“命令怎么敲”，而是：

> **让团队代码历史稳定、清晰、可审查、可回滚、低冲突。**

统一策略比个人技巧更重要。



# 19. 简版速查表


## 分支使用
- 新功能：`feature/*`
- 普通修复：`fix/*`
- 线上紧急修复：`hotfix/*`
- 发布准备：`release/*`

## 主干规则
- 禁止直接 push `main`
- 必须走 PR
- 必须过 CI
- 必须 review

## 历史规则
- 个人分支可 rebase
- 公共分支禁随意 rebase
- 默认合主干用 squash merge（或团队指定 merge commit）

## 提交规则
- `feat:` 新功能
- `fix:` 修复
- `refactor:` 重构
- `docs:` 文档
- `test:` 测试
- `chore:` 工具/配置

## 禁止行为
- 直接 push 主干
- 公共分支 force push
- 无意义 commit message
- 合并前不测
- 冲突随便选一边