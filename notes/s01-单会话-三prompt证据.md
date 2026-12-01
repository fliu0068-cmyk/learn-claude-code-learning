# s01 单会话三 prompt：实际命令与“模型说错”的证据

> 日期：2026-12-01｜模型：DeepSeek `deepseek-chat`｜原始日志：`notes/evidence/s01-2026-12-01.txt`

## 1. 这次到底跑了什么

一条命令把三个 prompt 塞进同一个 s01 会话：

```bash
printf 'Create a file called hello.py ...\nList all Python files ...\nWhat is the current git branch?\nq\n' \
  | .venv/bin/python s01_agent_loop/code.py
```

实际发生 3 次 `bash` 工具调用（s01 只有 bash，没有 find/git 专用工具）：

| Prompt | 实际执行的 bash 命令 | 结果 |
|---|---|---|
| 1. 创建 hello.py | `cd <repo> && printf 'print("Hello, World!")\n' > hello.py && python3 hello.py` | 输出 `Hello, World!`，hello.py 生成 |
| 2. 列出 Python 文件 | `cd <repo> && ls -la *.py; find . -name "*.py" -not -path "*/.git/*"` | **只排除了 `.git`，没有排除 `.venv`** |
| 3. 当前 git 分支 | `cd <repo> && git branch --show-current; echo "---"; git status -sb \| head -5` | `learning`；`hello.py` 是 untracked |

## 2. 关键问题：模型说错了

Prompt 2 的最终回答里写：

> “Listing your project's Python files (excluding `.venv`, `.git`, and caches)”

但实际命令是：

```bash
find . -name "*.py" -not -path "*/.git/*"
```

**根本没有 `-not -path "*/.../.venv/*"`。** 它只是“声称”排除了 `.venv`。

另外它说“56 project files”，这个数字在日志里也没有直接证据；`find` 的真实输出被 `run_bash` 截断到 50,000 字符（`code.py:88`），模型看到的是截断版。

## 3. 和之前两次的对比

- 之前单独跑 prompt 2：两次都出现“先 find 含 .venv → 再 find 排除 .venv”；
- 这次单会话：只跑了一次 find，**没有排除 .venv，却在回答里声称排除了**；
- 说明模型行为有随机性，且**自我描述不可信**。

## 4. 结论

- 工具调用是真实的：命令、输出、文件、git 分支都能验证；
- 但模型对“自己做了什么”的总结可能是错的，必须用命令/日志/文件核对；
- 这正是 harness 需要“可观测性”的原因：记录工具调用、参数、输出，而不是只信模型的话；
- 单次实验不能下结论，需要多次运行 + 对照。

## 5. 值得 commit 的内容

- 本文（命令/结论/差异）
- `notes/evidence/s01-2026-12-01.txt`（原始会话，已去 ANSI）
- 不建议提交 `hello.py`（实验产物，已删除）
