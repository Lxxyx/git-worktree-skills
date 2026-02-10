# Git Worktree Skills

Git 工作流增强 skills，支持 Claude Code、Codex 等多个 AI Agent。

## 安装

使用 [skills.sh](https://skills.sh) CLI 安装：

```bash
# 安装所有 skills
npx skills add Lxxyx/git-worktree-skills/wt-init
npx skills add Lxxyx/git-worktree-skills/wt-pr
npx skills add Lxxyx/git-worktree-skills/wt-resolve
npx skills add Lxxyx/git-worktree-skills/wt-merge

# 或安装单个 skill
npx skills add Lxxyx/git-worktree-skills/wt-init
```

## Skills 列表

| Skill | 功能 |
|-------|------|
| `wt-init` | 根据任务描述自动重命名分支为 `type/description` 格式 |
| `wt-pr` | 自动检测 PR、提交更改、生成 PR 标题和描述 |
| `wt-resolve` | 自动检测并解决与远程的 Git 冲突 |
| `wt-merge` | 合并当前分支到 main/master，自动处理冲突 |

## 使用方法

在 AI Agent 中直接使用斜杠命令：

```
/wt-init
> 请输入当前任务：修复登录页面 bug
> 分支已重命名为：fix/login-page-bug

/wt-pr
> 已创建 PR: feat: 添加用户登录接口

/wt-resolve
> 检查远程分支...
> 自动合并完成，无冲突

/wt-merge
> 合并 feat/login-page 到 main
> 推送完成，是否删除源分支？[y/N]
```

## 配置

- **分支命名**：`type/description` 格式（如 `feat/user-auth`, `fix/login-bug`）
- **PR 描述**：简洁版（标题 + 简要描述）
- **冲突解决**：自动优先，无法自动解决时提示用户

## 支持的 Agent

- Claude Code
- Codex CLI
- Cursor
- GitHub Copilot
- VSCode
- Windsurf
- 其他支持 Agent Skills 标准的工具

## License

MIT
