# GitHub 入门与 Obsidian 同步指南

> 这是你的第一份 GitHub 学习笔记，存放在本地的 Obsidian 笔记库中，并与 GitHub 仓库 `xixifusiq-lgtm/obsidian-notes` 绑定。

## 1. 核心概念速查

| 概念 | 英文 | 通俗理解 |
| :--- | :--- | :--- |
| 仓库 | Repository | 存放笔记/代码的文件夹（云端一份，本地一份） |
| 克隆 | Clone | 第一次把 GitHub 云端仓库下载到本地 |
| 暂存 | Stage (`git add`) | 挑选好哪些修改要放进本次快照 |
| 提交 | Commit | 给当前修改拍一张带备注的「版本快照」 |
| 推送 | Push | 把本地的新快照上传到 GitHub 云端 |
| 拉取 | Pull | 把 GitHub 云端的最新改动同步回本地 |
| 分支 | Branch | 平行宇宙：在不影响主线（`main`）的情况下尝试新改动 |

## 2. 日常三板斧命令

当你修改了笔记，想手动同步到 GitHub 时，在仓库目录下依次执行：

```bash
git status                  # 1. 查看哪些文件有改动
git add .                   # 2. 把所有改动加入暂存区
git commit -m "更新笔记"     # 3. 拍一张版本快照并写备注
git push                    # 4. 推送到 GitHub 云端
```

如果换了设备或在 GitHub 网页端改过内容，先拉取最新内容：

```bash
git pull
```

## 3. 学习实战清单

- [x] 在 GitHub 创建私有仓库 `obsidian-notes`
- [x] 使用 `git clone` 将仓库克隆到本地
- [x] 配置 `.gitignore` 忽略临时文件
- [x] 用 Obsidian 打开本仓库文件夹
- [x] 在 Obsidian 中安装并启用 **Git** 社区插件
- [x] 修改本笔记（例如把上面的方框改成 `[x]`），完成第一次 Commit 和 Push
- [x] 在 GitHub 网页上查看自己的提交历史（Commits）

---
相关笔记：[[欢迎使用Obsidian]]
