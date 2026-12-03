---
description: 发版流程：生成更新日志、同步版本号、创建并推送 vX.Y.Z Git tag
alwaysApply: false
enabled: true
---

# 发版流程

当用户提出“发版”“发布新版本”“更新版本”“生成更新日志”“打 tag”“推送 tag”等需求时，按本规则执行。发版由 AI 根据 Git 变更自动推导版本内容和更新日志，不再人工维护 `scripts/version.js` 或根目录 `CHANGELOG.md`。

## 前置检查

1. 先确认工作区状态干净；如果有未提交变更，先向用户确认处理方式，不擅自 stash、提交或丢弃。
2. 确认当前分支、最新提交和远端状态；真实发版必须基于 `main` 分支。若 `dev` 等开发分支存在未合入 `main` 的提交，发版前先取得用户确认，并将这些提交合入 `main` 后再继续。
3. 读取 `version.json` 的 `version` 作为当前版本源。
4. 查找最近的 `vX.Y.Z` tag；如果没有 tag，则根据 `version.json` 和 Git 历史向用户确认基线。
5. 分析从最近 tag 到当前 `main` 的提交信息、diff 和影响范围；信息不足时先询问用户，不猜测功能点。

## 版本号判断

版本号遵循 SemVer：

- 破坏性变更、API 不兼容调整：升 `major`。
- 向下兼容的新功能：升 `minor`。
- 问题修复、安全修复、性能优化、依赖升级：升 `patch`。
- 仅文档、格式或纯重构且不影响用户行为：先询问用户是否需要发版。

## 更新日志生成

1. 只维护 `apps/website/guide/changelog.md`，不再创建或恢复根目录 `CHANGELOG.md`。
2. 在文件顶部版本说明之后、最新版本条目之前插入新条目，保持倒序。
3. 标题格式使用 `## [X.Y.Z] - YYYY-MM-DD`，日期使用当前日期。
4. 按现有风格分组：新增、改进、修复、安全、其他；无内容的分组不要保留。
5. 内容从提交信息和 diff 归纳，写用户可感知的变化，不写无意义的提交哈希或内部文件路径。
6. 同步更新 `version.json` 的 `changelog` 数组，只保留最新的结构化条目与既有条目。
7. 同步更新 `apps/fnapp/manifest` 的 `changelog` 文案和 `apps/website/guide/deploy/feiNiu.md` 中标记“当前”的版本说明，使其与新版本号一致。

## 版本文件同步

AI 必须把所有应用版本同步为新版本号：

- `version.json`：`version` 和最新 `changelog`。
- `package.json`：`version`。
- `apps/server/package.json`：`version`。
- `apps/web/package.json`：`version`。
- `apps/web/src/utils/version.js`：`VERSION.version`。
- `apps/web/public/version.json`：`version` 和最新 `changelog`。
- `apps/fnapp/manifest`：`version` 和 `changelog` 文案。
- `apps/fnapp/app/docker/docker-compose.yaml`：镜像 tag 中的版本号。
- `apps/website/guide/changelog.md`：顶部更新日志。
- `apps/website/guide/deploy/feiNiu.md`：标记“当前”的版本说明。

## 提交与 Tag

1. 完成版本文件和更新日志后，做一致性校验：所有 JSON 可解析，上述文件版本号一致，changelog 顶部版本正确。
2. 提交版本变更，提交信息使用 `chore(release): vX.Y.Z`。
3. 确保版本变更已合入 `main`，切回 `main` 并拉取最新提交。
4. 创建 annotated tag：`git tag -a vX.Y.Z -m "Release vX.Y.Z"`。
5. 推送当前分支提交，再只推送本次 tag：`git push origin main`，然后 `git push origin vX.Y.Z`。
6. 禁止使用 `git push --tags`；推送前确认远端不存在同名 tag。

## 验证与收尾

- 确认本地和远端都能看到 `vX.Y.Z` tag。
- 确认 `version.json`、各应用版本文件、文档站 changelog、`apps/fnapp/manifest` 的 `changelog` 文案和 `apps/website/guide/deploy/feiNiu.md` 的“当前”版本标记一致。
- 告知用户发版提交与 tag 已完成，并提示到 CNB 手动点击“构建生产 docker 镜像”按钮发布镜像。
- 本次规则流程不自动构建、不推送 Docker 镜像，不修改 `.cnb.yml` 或 `.cnb/web_trigger.yml`。

## 禁止事项

- 不重建 `scripts/version.js`。
- 不重建根目录 `CHANGELOG.md`。
- 不修改 CNB 手动镜像构建流水线。
- 不自动执行镜像构建或部署。
- 不创建未经用户确认的版本号或发布内容。
