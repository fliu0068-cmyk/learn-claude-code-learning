# s01 三个 prompt 实验：实际发生了什么

> 日期：2026-12-01｜模型：DeepSeek `deepseek-chat`｜cwd：learn-claude-code 仓库根

## Prompt 1：创建 hello.py

输入：

```text
Create a file called hello.py that prints "Hello, World!"
```

实际发生：

1. 模型调用 `bash`：
   ```bash
   printf 'print("Hello, World!")\n' > hello.py && cat hello.py && python3 hello.py
   ```
2. 工具输出：文件内容 + `Hello, World!`
3. 模型总结：“Created hello.py ... verified it runs correctly.”
4. 仓库根出现 `hello.py`（实验后已删除，未提交）。

观察：s01 只有 bash，没有 write_file，所以模型用 shell 重定向写文件；它还会顺手 `cat` + 运行来验证。

## Prompt 2：列出所有 Python 文件

输入：

```text
List all Python files in this directory
```

实际发生：

1. 第一次 `find . -name "*.py"` **包含了 `.venv`**，命令实际输出 **4492 行 / 400,957 字节**；
2. 但 s01 的 `run_bash` 只截取前 **50,000 字符**喂给模型（`code.py:88`）；模型看到的是截断版，里面仍有大量 `.venv` 路径；
3. 模型**自己重跑**并排除 `.venv/.git/node_modules`；
3. 最终统计：52 个 Python 文件，按 `agents/`、17 章、`skills/`、`tests/` 分类总结。

观察：这是 s01 最有意思的一幕——模型根据截断后的工具结果**自我纠正**；如果不会重跑，5 万字符的 `.venv` 噪声会占上下文（不是几千行全量，harness 有截断）。

## Prompt 3：当前 git 分支

输入：

```text
What is the current git branch?
```

实际发生：

1. 模型调用 `git branch --show-current`；
2. 输出 `learning`；
3. 模型回答：“The current git branch is learning.”

观察：依赖 cwd 是 git 仓库；在非 git 目录会得到 fatal。

## 总结：s01 的循环怎么决定“继续/结束”

- 模型返回 `tool_use` → 执行工具 → 结果作为 `tool_result` 追加 → 继续循环；
- 模型返回纯文本、没有 `tool_use` → 退出循环；
- **工具选择、是否重试、怎么总结，都是模型决定的**；harness 只负责执行和回填。
