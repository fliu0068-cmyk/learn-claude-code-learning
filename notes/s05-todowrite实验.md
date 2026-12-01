# s05 TodoWrite 实验：先列计划，再执行

> 日期：2026-12-01｜模型：DeepSeek `deepseek-chat`｜原始日志：`notes/evidence/s05-2026-12-01.txt`

## 1. 三个 prompt 的结果

| # | Prompt | 第一次工具 | TODO 步数 | 状态流转 | 工具调用数 |
|---|---|---|---|---|---|
| 1 | 重构 hello.py（类型注解/文档字符串/main guard） | `todo_write` | 3 | 0/3 → 1/3 → 3/3 | 8 |
| 2 | 创建 demo_pkg 包 + 测试 | `todo_write` | 4 | 0/4 → 2/4 → 4/4 | 22 |
| 3 | 检查并修复 example 的风格问题 | `todo_write` | 4 | 0/4 → 1/4 → 2/4 → 4/4 | 39 |

**结论：三个 prompt 的第一次工具调用都是 `todo_write`；状态确实从 pending → in_progress → completed。**

## 2. 实际观察

### Prompt 1

- 先列 3 步：读文件 → 重构 → 验证；
- 状态：`[>]` 读文件 → `[x]` 读文件、`[>]` 重构 → 全 `[x]`；
- 用 `write_file` 写回 hello.py，`bash` 运行验证。

### Prompt 2

- 先列 4 步：检查目录 → 创建包/工具 → 创建测试 → 跑测试；
- 状态：0/4 → 2/4（一次把前两步标完成）→ 4/4；
- 创建了 `demo_pkg/__init__.py`、`utils.py`、`tests/test_utils.py`，并跑了 pytest。

### Prompt 3

- 先列 4 步：盘点文件 → 跑风格检查/分诊 → 修问题 → 复跑验证；
- 中途模型尝试在 `/tmp/ruffcheck` 建 venv 并执行 `rm -rf venv`，**触发权限 hook**，弹 `Allow? [y/N]`；
- 我们输入的 `q` 被当成审批回答（拒绝），模型继续用其他方式检查/修复；
- 状态最终 4/4。

## 3. 观察到的“和教程不完全一致”的点

1. **状态不是每完成一步就更新**：会跳步（1/3 → 3/3；2/4 → 4/4），说明 `todo_write` 是模型主动调用，不是每个工具后自动更新；
2. **todo 不强制“必须逐步完成”**：模型可以一次把多个任务标 completed；
3. **Prompt 3 意外触发权限 hook**：模型为了装 `ruff`，尝试 `/tmp` 下 `rm -rf venv`；好在 gate 拦住了（这也说明“装工具”会带来危险命令）；
4. 输入 `q` 被审批消耗，导致后续交互错位（测试脚本问题，不是被测试代码问题）。

## 4. TodoWrite 到底解决什么

- 长任务里，模型容易“做着做着跑偏”；
- `todo_write` 把计划外化成可见列表，模型每轮能看到“还剩什么”；
- 它不是执行器，不改变工具权限；只是 **context 里的计划状态**；
- 约束很弱：只校验“同时最多一个 in_progress”，不强制状态只能一步步推进。

## 5. 产物处理

- `hello.py` 已用 `git checkout` 还原；
- `demo_pkg`、`__pycache__`、`.pytest_cache` 已删除；
- 提交的只有本笔记和原始日志。
