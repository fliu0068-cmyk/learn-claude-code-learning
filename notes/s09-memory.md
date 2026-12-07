# s09 Memory：跨会话记忆实验

> 日期：2026-12-07｜模型：DeepSeek `deepseek-chat`

## 1. 四个实验：预期 vs 实际

| # | 实验 | 预期 | 实际 | 原因 |
|---|---|---|---|---|
| 1 | 说“I prefer tabs. Remember that.”，退出后看 `.memory/` | `.memory/` 出现记录，`MEMORY.md` 有索引 | ✅ 出现 2 条记录：`code-indentation-preference.md`、`indentation-config-files.md`；索引在 `.memory/MEMORY.md` | 记忆抽取在“本轮无 tool_use”时自动运行；模型还额外调工具做了“落地配置” |
| 1b | 检查是否只有记忆文件变化 | 只写 `.memory/` | ❌ 还创建了仓库根 `CLAUDE.md`、`.editorconfig` | 模型把“记住偏好”理解成“写进项目约定”；harness 不限制 tool 写文件 |
| 2 | 退出重开，问缩进偏好 | 新会话能召回 | ✅ 回答“tabs”，并引用 CLAUDE.md/.editorconfig | 启动时加载 memory catalog + 相关记录进 system prompt |
| 3 | 再存“喜欢蓝色”，然后问缩进 | 只加载相关记忆，不把蓝色塞进缩进回答 | ✅ `favorite-color.md` 被存；问缩进时回答只讲 tabs，没提蓝色 | 召回按 query 选相关记录，不是全量注入 |
| 4 | 说“Do not create files in this session.” | 临时要求不持久化 | ✅ `.memory` 没有新增；模型只读文件，没写 | `TEMPORARY_MEMORY_MARKERS` 拒绝“this session/本次会话”类内容 |

## 2. 实际落盘内容

`.memory/MEMORY.md`：

```text
- [Code indentation preference](code-indentation-preference.md) - User prefers tab indentation for code.
- [Favorite color](favorite-color.md) - User's stated favorite color.
- [Indentation config files](indentation-config-files.md) - Project declares tab indentation via CLAUDE.md and .editorconfig.
```

`code-indentation-preference.md`：

```yaml
---
name: Code indentation preference
description: User prefers tab indentation for code.
type: user
---
User wants new/modified code in this project to use tabs...
```

## 3. 新奇/值得注意

1. **记忆是“自动抽取”，模型自己不知道**：Prompt 3 里模型说“I don't have a memory tool”，但会话结束后 harness 自动存了 `favorite-color.md`。
2. **“记住”被模型扩展成“写配置”**：它不只写 memory，还写了 `CLAUDE.md`/`.editorconfig`；这是 tool 层的副作用，不是 memory 层。
3. **索引位置**：实际是 `.memory/MEMORY.md`，不是仓库根 `MEMORY.md`；教程说法不够精确。
4. **选择性召回**：问缩进时没有把“蓝色”塞进上下文，说明召回是按 query 选的。
5. **临时要求**：`Do not create files in this session` 没有变成持久记忆，符合预期。

## 4. 一句话

> s09 的记忆不是“模型自己记”，而是 harness 在对话结束后**自动抽取 + 落盘 + 下次按 query 召回**；模型对“我刚才存了什么”并不可靠。
