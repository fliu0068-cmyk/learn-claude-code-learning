# 问题记录 01：搜索吃到 .venv，且模型选了 bash 没用 glob

> 日期：2026-12-01｜来源：s02 四个 prompt 实验（Prompt 3）｜状态：已复现，待改进

## 1. 现象

Prompt：

```text
Find all Python files in this directory
```

s02 明明提供了 5 个工具（bash/read_file/write_file/edit_file/glob），但模型：

1. 先调 `bash` 执行 `find . -name "*.py" ...`，**包含 `.venv`**；
2. 输出太大（`.venv` 里 4435 个 `.py`，整条 find 4492 行 / ~400KB，`run_bash` 截断到 50k 字符）；
3. 模型再调一次 `bash`，加 `-not -path "./.venv/*"` 排除；
4. **全程没有使用 `glob` 工具**。

## 2. 证据

- 原始日志：`notes/evidence/s02-2026-12-01.txt`（Prompt 3 段：两次 `> bash`）；
- `.venv` 规模：
  ```bash
  du -sh .venv          # 80M
  find .venv -name '*.py' | wc -l   # 4435
  ```
- `run_bash` 截断：`return out[:50000]`（`s02_tool_use/code.py`）；
- `run_glob` 实现：
  ```python
  matches = sorted({ match for match in g.glob(pattern, root_dir=WORKDIR, recursive=True) ...})
  shown = matches[:200]
  ```
  → 如果模型用 `glob("**/*.py")`，**一样会吃到 `.venv`**，只是最多显示 200 条；所以“换 glob”也不自动解决问题。

## 3. 影响

- 噪声占上下文/token，模型要多跑一轮；
- 统计数字容易错（4492 vs 54/57，取决于是否排除 `.venv`）；
- 模型可能“声称排除了”但实际命令没排除（之前单会话出现过一次）；
- 说明 **工具存在 ≠ 模型会用**，且 **工具实现没有默认 ignore 策略**。

## 4. 原因分析（假设，待验证）

1. `bash` 最通用，模型训练里见得多，优先选 bash；
2. `glob` 的 description 只写“Find files matching a glob pattern; ** matches recursively”，没有说“优先用我/自动忽略依赖目录”；
3. `run_glob` 没有 ignore 规则，`.venv`/`node_modules` 仍会命中；
4. 系统提示只说“Use tools”，没有“搜索时排除依赖目录”。

## 5. 候选改进

- 工具层：`run_glob`/`run_bash` 默认 ignore `.venv`、`node_modules`、`.git`、`__pycache__`、`target`；
- 描述层：glob 的 description 加“prefer this over find; auto-ignores dependency dirs”；
- 系统提示：明确“搜索项目文件时排除依赖/构建目录”；
- 结果层：按条数截断 + 摘要，而不是只按字符截断；
- 评测：同一 prompt 跑 5 次，统计 bash vs glob、是否重跑、最终计数是否一致。

## 6. 结论

这不是“模型笨”，是 **工具选择 + 工具设计 + 提示约束** 三者共同的问题；单靠“再给一个 glob 工具”不够。
