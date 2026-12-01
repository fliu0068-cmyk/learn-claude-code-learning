# s01 find 实验：证据、对照与评估

> 日期：2026-12-01｜模型：DeepSeek `deepseek-chat`｜目的：验证“模型看到 find 太大后自己重跑”是真是假

## 1. 结论先说

- **实验是真的**：s01 实际运行，工具调用和输出都在终端里有记录；
- 第一轮 `find` 命令实际输出 **4492 行 / 400,957 字节**；
- 但 s01 的 `run_bash` 会截断：`return out[:50000]`（`s01_agent_loop/code.py:88`）；
- 所以模型收到的是 **≤50,000 字符**的截断结果，不是完整 4492 行；
- 在仓库里跑 2 次，**2/2 都先跑包含 `.venv` 的 find，再自己排除 `.venv` 重跑**；
- 在干净目录（只有 3 个 `.py`）跑 1 次，**1/1 只用一条命令就结束**，没有重跑。

## 2. 证据

### 2.1 输出规模

```bash
find . -name "*.py" -not -path "*/node_modules/*" -not -path "*/.git/*" | wc -l
# 4492
find . -name "*.py" -not -path "*/node_modules/*" -not -path "*/.git/*" | wc -c
# 400957
find . -name "*.py" -not -path "*/.venv/*" -not -path "*/node_modules/*" -not -path "*/.git/*" | wc -l
# 57
```

### 2.2 harness 截断

```python
out = (r.stdout + r.stderr).strip()
return out[:50000] if out else "(no output)"
```

所以“几千行撑爆上下文”这个说法**不准确**；真正发生的是“400KB 被截到 50KB，仍包含大量 `.venv` 噪声”。

### 2.3 仓库内两次运行

两次都出现：
1. `find ...`（包含 `.venv`）；
2. 第二次 `find ... -not -path "./.venv/*"`；
3. 最后总结项目文件。

### 2.4 干净目录对照

```text
/tmp/s01_clean/{a.py,b.py,sub/c.py}
```

模型只调用一次：

```bash
ls -la; echo "---"; find . -maxdepth 2 -name "*.py" -type f | sort
```

直接列出 3 个文件，没有重跑。

## 3. 怎么评估

- 这**不是脚本写死的重试**，是模型根据第一轮工具结果调整了命令；
- 但也不能说“模型因为几千行才重跑”——它看到的是 50k 截断版；更准确：**结果里大量 `.venv` 噪声触发了它的调整**；
- 行为**依赖环境**：仓库有 `.venv` 会重跑，干净目录不会；
- 样本很小（2 次 + 1 次），模型有随机性，不能当统计结论。

## 4. 对 harness 的启示

- `run_bash` 的 50k 截断是必要的，否则 400KB 真会爆上下文；
- 但截断只解决“长度”，不解决“噪声”：`.venv` 仍占 50k；
- 生产 harness 要加：工作区排除规则、输出过滤、按需分页/摘要，而不是只截断；
- prompt 里也应该限定“排除 .venv/node_modules”，否则模型要自己发现。

## 5. 修正记录

- 上一版 `notes/s01-三个prompt实验.md` 写“几千行撑爆上下文”，已改为“4492 行输出被截到 50k 字符，模型看到的是截断版”。
