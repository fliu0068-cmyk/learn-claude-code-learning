# 问题记录 06：Memory 的副作用与模型自我报告

> 日期：2026-12-07｜来源：s09 四个实验｜状态：已复现

## 1. 现象

### 1.1 记忆抽取顺手改了仓库

只说了“I prefer using tabs. Remember that.”，结果除了 `.memory/` 两条记录，还创建了：

- `CLAUDE.md`（项目约定）
- `.editorconfig`（indent_style=tab）

这不是“记忆文件”，是对工作区的真实修改。

### 1.2 模型说“没有 memory tool”，但记忆被自动存了

Prompt 3 里模型回答：

> “I don't have a memory tool available in this session, so I can't save that persistently.”

但会话结束后，`.memory/favorite-color.md` 出现了。

## 2. 原因

- 记忆抽取发生在 **agent loop 的“本轮无 tool_use”分支**，是 harness 自动做的，不在模型的 tool 列表里；
- 模型只能看到 tool 列表，所以它不知道“后台会自动存”；
- “记住 tab”被模型理解成“同时写项目约定”，于是它调 `write_file` 写了 CLAUDE.md/.editorconfig；
- harness 没有限制“记忆抽取期间不能写工作区”。

## 3. 影响

- 用户以为“只是记个偏好”，仓库却被改了；
- 模型对“我有没有存记忆”的自我报告不可信；
- 自动化测试时，`.memory` 和配置文件的副作用会污染工作区。

## 4. 修复建议

1. 记忆抽取与工作区写入**分离**：抽取只允许写 `.memory/`；
2. 如果模型要写项目配置，应作为显式工具调用并让用户确认；
3. 在 system prompt 里告诉模型“记忆由 harness 自动处理，你不需要（也不应该）自己写配置文件”；
4. 记录“本轮是否触发记忆抽取”，让模型/用户可观测。

## 5. 一句话

> 记忆是 harness 的“后台动作”，不是模型的工具；模型不知道它，才会一边说“没工具”一边被存记忆，一边“记住偏好”一边改仓库。
