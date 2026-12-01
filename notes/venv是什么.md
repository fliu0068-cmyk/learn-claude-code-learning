# venv 是什么？为什么搜索要排除它？

> 日期：2026-12-01

## 1. venv 是什么

`venv` = Python 的**虚拟环境**：

```bash
python3.12 -m venv .venv
```

它会在 `.venv/` 下创建：

- 一个独立的 Python 解释器（`.venv/bin/python`）；
- 独立的 `pip`；
- 独立的 `site-packages/`，项目依赖（anthropic、pytest…）装在这里。

**目的**：不同项目用不同依赖版本，互不污染，不往系统 Python 里乱装包。

## 2. 为什么它必须被排除

- 它不是你的项目代码，是**依赖仓库**；
- 这个仓库的 `.venv`：80MB、**4435 个 `.py`**；
- 搜索 `*.py` 会把它们全算进来：噪声、token 浪费、统计错误；
- `.venv` 已被 `.gitignore` 忽略，但 **git 忽略 ≠ 文件搜索工具忽略**；`find`/`glob` 仍然看得到；
- 同类目录：`node_modules`、`.git`、`__pycache__`、`target`、`.pytest_cache`。

## 3. 怎么排除

```bash
# bash/find
find . -name '*.py' -not -path './.venv/*' -not -path './node_modules/*'

# ripgrep
rg --glob '!.venv/**' --glob '!node_modules/**' 'pattern'

# Python glob（需要自己过滤）
[p for p in glob('**/*.py', recursive=True) if '.venv' not in p]
```

更好的做法是**工具层默认 ignore**，而不是让模型每次自己写排除。

## 4. 一句话

> `.venv` 是“项目专用的 Python 依赖沙箱”，不是源码；搜索/统计/上下文都应该默认排除它。
