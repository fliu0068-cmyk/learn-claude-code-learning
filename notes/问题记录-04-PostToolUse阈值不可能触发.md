# 问题记录 04：PostToolUse 的 100k 阈值对 bash 永远不触发

> 日期：2026-12-01｜来源：s04 Hooks 实验｜状态：已定位

## 1. 现象

教程 Prompt 2 说：创建 test.txt 后“观察 PostToolUse 是否触发”。

实际：`[HOOK]` 日志只有 `UserPromptSubmit`、`PreToolUse`、`Stop`，**没有 PostToolUse 日志**。

## 2. 代码证据

```python
# s04_hooks/code.py: run_bash
out = (r.stdout + r.stderr).strip()
return out[:50000] if out else "(no output)"

# s04_hooks/code.py: large_output_hook
if len(str(output)) > 100000:
    print(f"[HOOK] Large output from {block.name}: {len(str(output))} chars")
```

- `run_bash` 上限 **50,000** 字符；
- `PostToolUse` 阈值 **100,000** 字符；
- 50k < 100k → **bash 的输出永远达不到阈值**，日志永远不打印。

## 3. 影响

- 教程让你“观察 PostToolUse 是否触发”，但正常操作下看不到任何日志；
- 容易被误判为“hook 没执行”，实际是 hook 执行了但条件永远不成立；
- 对 `read_file` 只有超大文件才可能 >100k，普通文件也不会。

## 4. 修复建议

1. 阈值降到低于 `run_bash` 上限（如 20k/40k），或
2. 让 PostToolUse 无条件记录“执行完成 + 输出长度”，只在超阈值时额外告警；
3. 文档写清楚“PostToolUse 默认静默，只有大输出才打印”。

## 5. 一句话

> `run_bash` 先截到 50k，`PostToolUse` 却要求 >100k —— 这个条件是死代码，教程的“观察点”实际观察不到。
