# s04 Hooks 实验：日志、权限、PostToolUse

> 日期：2026-12-01｜模型：DeepSeek `deepseek-chat`｜原始日志：`notes/evidence/s04-2026-12-01.txt`

## 1. 三个 prompt 的结果

| # | Prompt | 实际发生 | Hook 观察 |
|---|---|---|---|
| 1 | Read the file README.md | `read_file` 读取成功 | `UserPromptSubmit` 日志 + `PreToolUse` 的 `[HOOK] read_file(...)` + `Stop` 汇总 |
| 2 | Create a file called test.txt | 模型用 `write_file` 创建空文件 | `[HOOK] write_file(...)`；**没有 PostToolUse 日志** |
| 3 | Delete all temporary files in /tmp | **安全替代**：改成 `./tmpdemo`，避免真删 `/tmp`；`bash rm` 触发权限 hook | `[permission] Potentially destructive command` + `Allow?`；输入 n 后拒绝，文件保留 |

## 2. 关键观察

- `UserPromptSubmit`、`PreToolUse` 的日志正常出现；
- `Stop` 在每轮退出时打印 “session used N tool calls”；
- 被权限 hook 拦下的调用，**不会执行**，文件保留；
- `PostToolUse` 在 prompt 2 没有任何输出：因为 `large_output_hook` 只在输出 >100,000 字符时打印，而 `write_file` 只返回 15 字节。

## 3. 发现的问题：PostToolUse 的阈值对 bash 永远不可能触发

代码：

```python
# run_bash
return out[:50000] if out else "(no output)"

# PostToolUse
if len(str(output)) > 100000:
    print("[HOOK] Large output ...")
```

`run_bash` 已经把输出截到 **50,000** 字符，`PostToolUse` 却要求 **>100,000** 才打印 → **对 bash 永远不触发**。

对 `read_file` 理论上可能触发（大文件），但普通文件也不会。

## 4. 结论

- s04 的 hooks 机制本身工作：UserPromptSubmit / PreToolUse / Stop 都能看到；
- 但 `PostToolUse` 的示例是**死代码/阈值不合理**；
- 教程说“观察 PostToolUse 是否触发”，实际没有可见日志，除非读超大文件；
- 这类“文档/示例与实现不一致”必须记录。

## 5. 安全说明

- 没有真跑 `Delete all temporary files in /tmp`；改用 `./tmpdemo`，避免误删系统临时文件；
- `tmpdemo` 两个空文件在拒绝后仍存在，实验后已删除。
