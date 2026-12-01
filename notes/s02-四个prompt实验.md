# s02 四个 prompt 实验：谁调了哪些工具

> 日期：2026-12-01｜模型：DeepSeek `deepseek-chat`｜原始日志：`notes/evidence/s02-2026-12-01.txt`

## 1. 结果总表

| # | Prompt | 实际调用的工具（按顺序） | 结果 |
|---|---|---|---|
| 1 | 读 README 并说明项目 | `read_file` | 正确总结项目定位 |
| 2 | 创建 test.py、读回、运行 | `write_file` → `read_file` → `bash` | 文件写入、读回、运行 `hello` 都成功 |
| 3 | 找所有 Python 文件 | `bash` → `bash` | 第一次含 `.venv`，第二次排除；最终 54 个项目文件 |
| 4 | 读 README + requirements，生成 summary | `read_file` → `read_file` → `write_file` → `bash` | 生成 `SUMMARY.md`（101 行/5KB），再 ls/wc 验证 |

## 2. 观察：什么时候单工具，什么时候多工具

- **单工具**：Prompt 1 只需要读一个文件 → 只调 `read_file`；
- **多工具、有依赖**：Prompt 2 是“写 → 读回 → 运行”，必须按顺序，模型分三步调用；
- **多工具、先读后写**：Prompt 4 先读两个文件，再写 summary，最后用 bash 验证；
- **同工具重复**：Prompt 3 先 `bash find` 含 `.venv`，发现噪声后再次 `bash find` 排除 `.venv`。

**结论**：这些运行里没有出现“一次响应里并行多个工具”，都是顺序调用；顺序和依赖关系是对的。

## 3. 关键代码

- 工具执行不是硬编码，而是：

```python
handler = TOOL_HANDLERS[block.name]
output = handler(**block.input)
```

- `read_file` 走 `run_read()`（Python 直接读文件），不是 bash；
- `bash` 才走 `run_bash()`（subprocess）；
- 文件工具有 `safe_path()` 路径校验，bash 没有。

## 4. 这次暴露的点

- Prompt 3 仍然先吃到 `.venv` 噪声，说明“工具描述/系统提示”没有强制排除依赖目录；
- 模型会自己重跑，但不是每次（之前单会话有一次没排除却声称排除了）；
- 专用工具（read/write）比 bash 更可控，但模型仍可能选择 bash 做同样的事。

## 5. 产物处理

- `test.py`、`SUMMARY.md` 是实验产物，**已删除，不提交**；
- 提交的只有本笔记和原始日志。
