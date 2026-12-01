# s01 Agent Loop：第一次跑通

> 日期：2026-12-01｜模型：DeepSeek `deepseek-chat`（Anthropic 兼容端点）

## 1. 运行

```bash
printf '列出当前目录的文件\nq\n' | PATH="$PWD/.venv/bin:$PATH" .venv/bin/python s01_agent_loop/code.py
```

## 2. 实际发生了什么

1. 我输入“列出当前目录的文件”；
2. 模型返回一个 `tool_use`：`bash`，命令 `ls -la`；
3. 脚本执行 `ls -la`，把输出作为 `tool_result` 追加回 messages；
4. 模型基于结果给出最终总结（文件/目录列表）；
5. 没有新的 `tool_use` → 循环结束。

## 3. 核心代码形状

```python
while True:
    response = LLM(messages, tools)
    if response contains no tool_use:
        break
    execute tools
    append tool_results
```

- `tools`：这里只有一个 bash；
- `messages`：不断累积 assistant 的 tool_use 和 user 的 tool_result；
- **Agent = 模型 + Loop + 工具**，s01 只有这三样。

## 4. 我的结论

- Agent 不是“一个很复杂的框架”，最小形态就是一个 while 循环；
- 模型负责“决定调什么工具”，代码负责“执行并回填结果”；
- 真正的工程复杂度在后面的权限、上下文、子 agent、记忆、编排。

## 5. 还没懂/待追问

- `tool_use` 的 JSON 结构、多个 tool 并行时怎么处理？
- 工具报错/超时如何回填给模型？
- 模型一直调工具不停怎么办（最大轮数/预算）？
