# s06 三个 prompt 实验：subagent 真实日志

> 日期：2026-12-07｜模型：DeepSeek `deepseek-chat`｜原始日志：`notes/evidence/s06-2026-12-07.txt`

## 1. 结果

| # | Prompt | 子 Agent 工具调用 | 父 Agent 工具调用 | 结果 |
|---|---|---|---|---|
| 1 | 找测试框架 | 11 | 1（task） | 完成，父只收到结论 |
| 2 | 读 agents/ 所有 .py 并总结 | 23 | 2 | 完成，父只收到总结 |
| 3 | 建 string_tools.py + 父验证 | 11 | 2+ | 子 Agent 完成创建/验证；父清理时触发权限，stdin 耗尽 → EOF 崩溃 |

## 2. 新奇的观察

1. **父 Agent 的工具计数明显更少**：子 Agent 11/23 次调用，父 Agent 只有 1/2 次 task；说明子 Agent 的 tool calls 没有进父 messages。
2. **`[sub]` 日志能看到子 Agent 的每一步**，但父 Agent 最终只看到 `task` 返回的文本。
3. **父 Agent 拿到 task 结果后还能继续用自己的工具**：Prompt 3 父 Agent 又去 bash 验证/清理，不是“task 结束就退出”。
4. **子 Agent 和父 Agent 共用权限 hooks**：子 Agent 的 `rm -rf __pycache__` 触发了 Gate 2，提示 `Allow?`。
5. **不是沙箱**：子 Agent 创建的 `string_tools.py` 直接落在工作区，父 Agent 能看到。

## 3. Prompt 3 的崩溃：交互审批 + stdin 耗尽

子 Agent 先触发一次审批：

```text
[permission] Potentially destructive command
Tool: bash(... rm -rf s06_subagent/example/__pycache__ ...)
Allow? [y/N]
```

我们的输入 `q` 被这次审批消费（当成拒绝），子 Agent 继续。

随后父 Agent 又触发一次审批：

```text
Tool: bash(... find ... -exec rm -rf {} + ...)
Allow? [y/N]
```

此时 stdin 已经空了 → `EOFError: EOF when reading a line`，进程崩溃。

**原因不是 subagent 逻辑，而是：交互式 `input()` 审批 + 非交互 stdin（管道）不兼容。**

## 4. 值得注意的结论

- subagent 的“隔离”只是 messages 隔离，不是权限/文件隔离；
- 子 Agent 也会触发权限门，父/子共用 hooks；
- 自动化跑 s06 时，必须避免 `rm -rf __pycache__` 这类清理命令，或提供非交互审批策略；
- 父 Agent 在 task 之后仍可调用工具，教程说的“只接收最终文本”指的是**子 Agent 的历史**，不是父 Agent 不能继续行动。

## 5. 产物处理

- `s06_subagent/example/string_tools.py` 已删除；
- `__pycache__` 已清理；
- 只提交本笔记和原始日志。
