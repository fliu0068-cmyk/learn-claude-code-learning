# 问题记录 05：交互审批 + 管道 stdin 会 EOF 崩溃

> 日期：2026-12-07｜来源：s06 三个 prompt 实验｜状态：已复现

## 1. 现象

s06 Prompt 3 中，父 Agent 在 task 之后尝试清理 `__pycache__`：

```text
[permission] Potentially destructive command
Allow? [y/N]
```

但脚本是通过管道喂 prompt 的，stdin 已经没有下一行：

```text
EOFError: EOF when reading a line
```

进程直接崩溃。

## 2. 原因

- `permission_hook` 用阻塞式 `input()` 等用户输入；
- 管道/自动化场景没有交互式 stdin；
- 子 Agent 和父 Agent 共用 hooks，各自都可能触发审批；
- 一次 `q` 被前一个审批消费，后一个审批就没输入了。

## 3. 影响

- 自动化/批处理跑 s06+ 会崩；
- 评测脚本很难稳定复现“拒绝/批准”分支；
- 生产 agent 不能依赖交互式 input。

## 4. 修复建议

1. 审批策略可配置：`always_deny` / `allow_list` / `env`；
2. 非交互环境检测 `sys.stdin.isatty()`，无 TTY 时默认拒绝并返回结构化原因；
3. 拒绝原因写进 tool_result，别只打印；
4. 测试里用 fake stdin / mock hook，不靠管道。

## 5. 一句话

> 交互式 `input()` 审批在管道/自动化下就是定时炸弹；s06 共用 hooks 让父/子都可能触发它。
