# Git 2.23 新增命令：switch 与 restore

Git 2.23 引入 `switch` 和 `restore` 的核心动机是把 `checkout` 这个"瑞士军刀"式的命令拆成两个职责单一的命令：**切分支**和**恢复文件**。

---

## git switch — 专职切换分支

```bash
# 切换到已有分支
git switch main

# 创建并切换到新分支（等同 checkout -b）
git switch -c feat/login

# 基于远程分支创建本地跟踪分支
git switch -c feat/login origin/feat/login

# 切换到上一个分支（等同 cd -）
git switch -

# 切换到某个 tag 或 commit（进入 detached HEAD）
git switch --detach v1.0.0

# 强制切换，丢弃当前未提交的修改
git switch -f main
```

## git restore — 专职恢复文件

```bash
# 丢弃工作区的修改（从暂存区恢复）
git restore app.js

# 取消暂存（从 HEAD 恢复到暂存区，等同 reset HEAD）
git restore --staged app.js

# 同时丢弃工作区 + 取消暂存
git restore --staged --worktree app.js

# 从指定 commit 恢复文件到工作区
git restore --source=HEAD~2 app.js

# 恢复整个目录
git restore src/

# 从某个分支恢复文件
git restore --source=main -- config.json
```

---

## 与 checkout 的对比

| 场景 | `checkout`（旧） | `switch` / `restore`（新） |
|---|---|---|
| 切换分支 | `git checkout main` | `git switch main` |
| 创建并切换分支 | `git checkout -b feat` | `git switch -c feat` |
| 进入 detached HEAD | `git checkout v1.0.0` | `git switch --detach v1.0.0` |
| 切换到上一个分支 | `git checkout -` | `git switch -` |
| 丢弃工作区文件修改 | `git checkout -- app.js` | `git restore app.js` |
| 取消暂存 | `git checkout HEAD -- app.js`（不精确，常用 `reset`） | `git restore --staged app.js` |
| 从指定 commit 恢复文件 | `git checkout HEAD~2 -- app.js` | `git restore --source=HEAD~2 app.js` |
| 从另一分支取文件 | `git checkout main -- config.json` | `git restore --source=main -- config.json` |

## 核心差异总结

`checkout` 把"切分支"和"恢复文件"混在一个命令里，只靠参数形式区分——比如 `git checkout main` 是切分支，而 `git checkout -- main` 是恢复名为 `main` 的文件，一个 `--` 之差语义完全不同，容易误操作。

拆分后语义明确：`switch` 只动 HEAD，`restore` 只动文件，不会互相干扰。

> `checkout` 本身没有被废弃，三者可以并存使用。
