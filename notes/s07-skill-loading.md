# s07 Skill Loading：目录先给，正文按需加载

> 日期：2026-12-07｜模型：DeepSeek `deepseek-chat`｜原始日志：`notes/evidence/s07-2026-12-07.txt`

## 1. 三个 prompt 的结果

| # | Prompt | 工具调用 | 结果 |
|---|---|---|---|
| 1 | What skills are available? | **0** | 直接列出 4 个技能：agent-builder / code-review / mcp-builder / pdf |
| 2 | Load code-review and follow instructions | `load_skill(code-review)` + **17 次 bash** | 输出完整 code review，找到真问题 |
| 3 | Review README and load the relevant skill first | **先 1 次 bash**，再 `load_skill(agent-builder)`，再 5 次 bash（共 24） | 输出 README review；**没有“先 load”** |

## 2. 系统提示里只有目录

代码：

```python
def build_system_prompt():
    return (
        f"You are a coding agent at {WORKDIR}...\n"
        f"Skills available:\n{SKILL_LOADER.catalog()}\n\n"
        "Use load_skill to read the full instructions when a skill applies."
    )
```

`catalog()` 只返回：

```text
- agent-builder: ...
- code-review: ...
- mcp-builder: ...
- pdf: ...
```

**没有 SKILL.md 正文。**

Prompt 1 没调任何工具就答出 4 个技能，证明它只看到了目录。

## 3. load_skill 才返回完整正文

```python
def load(self, name):
    skill = self.skills.get(name)
    if skill:
        return skill["content"]   # 完整 SKILL.md
```

Prompt 2 调 `load_skill(code-review)` 后，回答里出现了 skill 的检查清单（安全/性能/可维护性），并实际找出：

- `skills/agent-builder/scripts/init_agent.py:54` 的 `history=[]` 可变默认参数；
- `shell=True` + 子串 deny list 不是安全边界；
- s03 的两套 matcher 语义不一致。

这说明：**正文加载后，模型的审查深度明显变了。**

## 4. 新奇/值得注意

1. **目录便宜、正文贵**：目录只有 4 行，正文是完整 SKILL.md；按需加载省 context。
2. **Prompt 3 没有“先 load”**：它先跑了一次 bash 看 README，才 `load_skill(agent-builder)`。  
   说明“先加载技能”是建议，不是强制；模型会先探索再决定。
3. **skill 也会过时**：code-review 过程中发现 scaffold 默认 `claude-sonnet-5-5` 是不存在的模型 id——技能文档本身也可能有陈旧内容。
4. **没有文件改动**：三个 prompt 都是只读；`git status` 干净。

## 5. 一句话

> s07 的核心是 **progressive disclosure**：system prompt 只放“技能目录”，模型需要时才 `load_skill` 把完整 SKILL.md 拉进上下文。
