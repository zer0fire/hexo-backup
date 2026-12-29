---
title: Codex 命令分类笔记
date: 2026-12-13 22:10:44
tags:
---

### 1. 开发与代码管理

| 命令 | 一句话说明 | 使用例子 |
|---|---|---|
| /init | 生成项目的 AGENTS.md 开发规范文件 | 新建项目时初始化开发规范 |
| /plan | 进入计划模式，先设计方案再实施 | /plan 设计局域网文件传输功能 |
| /goal | 设置一个持续追踪的任务目标 | /goal 完成聊天功能并通过所有测试 |
| /review | 让 Codex 审查代码，找出潜在问题 | 提交代码前选择审查未提交的修改 |
| /diff | 查看当前 Git 代码变更 | 检查 Codex 刚刚修改了哪些代码 |
| /mention | 将指定文件引入对话上下文 | /mention docs/protocol.md |
| /worktree | 创建独立的 Git 工作目录 | 在独立目录中开发文件传输功能 |

(learn.chatgpt.com (https://learn.chatgpt.com/docs/developer-commands?surface=cli))

### 2. 对话与上下文管理

| 命令 | 一句话说明 | 使用例子 |
|---|---|---|
| /new | 开启一个全新的对话 | 聊天功能开发完，开始新的任务 |
| /clear | 清空终端界面并开启新对话 | 清理屏幕，重新开始讨论 |
| /compact | 压缩历史对话，释放上下文空间 | 连续开发两小时后压缩上下文 |
| /recap | 总结当前对话，方便回顾进度 | 午休回来后查看之前做了什么 |
| /resume | 恢复以前保存的对话 | 继续昨天的开发任务 |
| /fork | 复制当前对话，创建独立的对话分支 | 保留原方案，同时探索另一套架构 |
| /side | 开启一个临时旁支对话 | /side 给我解释一下 TCP 粘包 |
| /rename | 重命名当前对话 | /rename 局域网设备发现开发 |
| /copy | 复制回答、代码块或选中的内容 | 复制刚生成的代码 |
| /export | 将完整对话导出为 Markdown | /export session.md |
| /archive | 归档当前对话，保留历史记录 | 项目阶段结束后整理对话 |
| /exit | 退出 Codex CLI | 今天开发结束 |

(learn.chatgpt.com (https://learn.chatgpt.com/docs/developer-commands?surface=cli))

### 3. 模型、权限与配置

| 命令 | 一句话说明 | 使用例子 |
|---|---|---|
| /model | 切换模型或调整推理强度 | 复杂架构设计时选择 High |
| /fast | 开启或关闭快速响应模式 | 快速处理简单的代码修改 |
| /permissions | 设置 Codex 可以自主执行哪些操作 | 阅读陌生项目时选择 Read Only |
| /status | 查看当前模型、权限、上下文等状态 | 查看上下文还剩多少 |
| /usage | 查看账号的 Token 使用情况 | 查看近期用量 |
| /config | 打开终端偏好设置 | 修改通知设置 |
| /memories | 管理 Codex 的记忆功能 | 设置是否使用历史记忆 |
| /experimental | 管理实验性功能 | 查看有哪些新功能可以体验 |
| /debug-config | 查看配置来源及生效情况 | 排查 config.toml 配置问题 |

(learn.chatgpt.com (https://learn.chatgpt.com/docs/developer-commands?surface=cli))

### 4. Agent、Skills 与工具

| 命令 | 一句话说明 | 使用例子 |
|---|---|---|
| /agents | 打开 Agent 管理中心 | 查看和切换正在工作的 Agent |
| /subagents | 查看或切换当前任务的子 Agent | 查看 QA Agent 的测试进度 |
| /skills | 浏览和选择可用技能 | 选择 PDF 技能处理文档 |
| /mcp | 查看已配置的 MCP 服务和工具 | /mcp verbose 查看服务详情 |
| /plugins | 浏览、安装和管理插件 | 查找 GitHub 插件 |
| /apps | 浏览并引用已连接的应用 | 选择已连接的外部应用 |
| /hooks | 查看和管理生命周期钩子 | 查看已配置的自动化操作 |
| /ps | 查看后台终端任务及最近输出 | 查看后台测试是否还在运行 |
| /stop | 停止当前会话的所有后台终端任务 | 关闭后台运行的开发服务器 |

(learn.chatgpt.com (https://learn.chatgpt.com/docs/developer-commands?surface=cli))

### 5. 界面与个性化

| 命令 | 一句话说明 | 使用例子 |
|---|---|---|
| /theme | 切换代码高亮主题 | 选择喜欢的暗色主题 |
| /statusline | 自定义底部状态栏 | 显示模型、Git 分支、剩余上下文 |
| /title | 自定义终端窗口标题 | 显示当前项目名称 |
| /vim | 切换 Vim 输入模式 | 使用 Vim 快捷键编辑提示词 |
| /keymap | 自定义快捷键 | 修改常用操作的按键 |
| /pets | 设置终端宠物 | /pets off 关闭宠物 |
| /app | 在桌面应用中继续当前对话 | 从终端切换到桌面端 |