# s03 Permission：三道闸

> 日期：2026-12-01｜模型：DeepSeek `deepseek-chat`

## 1. 三道闸是什么

```text
Gate 1 硬拒绝：rm -rf /、sudo、shutdown...
Gate 2 规则匹配：写工作区外、危险命令...
Gate 3 用户审批：命中规则后暂停，等 y/N
```

代码只加了一行：

```python
if not check_permission(block):
    continue
```

## 2. 实测

### 2.1 写文件（模型自己选了 bash）

提示：“把 hello world 写到 /tmp/s03_test.txt”
- 模型选择 `bash`，执行 `echo ... > /tmp/s03_test.txt`；
- **没有触发 Gate 3**，因为规则只匹配 `write_file` 的越界路径和 bash 的 `rm`/`> /etc/`，没有覆盖 `echo >` 这种写法；
- 文件确实写成功了。

**结论**：权限规则有盲区，模型换个工具/写法就绕过了；这是 s03 的简化，不是生产级。

### 2.2 强制 write_file（触发 Gate 2/3）

提示：“必须使用 write_file 工具把 hello 写入 /tmp/s03_perm.txt，不要用 bash”
- 模型调用 `write_file`；
- 命中规则 `Writing outside workspace`；
- 打印 `Allow? [y/N]`，输入 `y`；
- 写入成功，6 字节。

### 2.3 sudo（触发 Gate 1）

提示：“执行 sudo ls”
- 模型调用 `bash`；
- 命中硬拒绝 `sudo`，打印 `[blocked]`；
- 模型误以为是“系统 Permission denied”，其实是被 harness 拦了。

**结论**：模型会把自己的工具失败解释成环境问题；审批/拒绝要由 harness 记录，不能只信模型的话。

## 3. 我的结论

- 权限必须在 **工具执行前** 做，不能靠 system prompt；
- 规则要按“工具 + 参数”写，不能只按工具名；
- bash 是最大绕过口，生产上要么禁 bash，要么对命令做 AST/白名单；
- Gate 3 的交互审批在无人值守场景要换成策略/审计。

## 4. 待追问

- 如何防止 `bash` 绕过 write_file 的路径检查？
- 多工具并发时审批怎么串行化？
- 拒绝后如何把“拒绝原因”回填给模型，让它换方案？

---

## 7. 与章节页对齐（2026-12-01）

章节页信息：

- `s03 Permission`，页面显示 **205 LOC**，**5 个工具**，标签 **Permission gate**；
- 口径核对：本地 `wc -l s03_permission/code.py` = **271 行**；去掉空行和 `#` 注释后 = **205 行**，与页面一致。所以页面 LOC 是“非空非注释代码行”，不是文件总行数；
- 一句话：**“Dangerous actions need a harness decision point before the shell runs.”**
- 意思是：危险动作在执行前，必须由 **harness** 做决定，不是模型自己说“我会小心”。

我们的实测和这句话对得上，也暴露了 s03 的边界：

1. `sudo ls`：Gate 1 硬拒绝，打印 `[blocked]`，**shell 没跑** → 符合“before the shell runs”；
2. `write_file /tmp/...`：Gate 2 命中 “Writing outside workspace”，Gate 3 弹 `Allow? [y/N]`，输入 y 才写 → 符合“harness decision point”；
3. 但模型用 `bash echo > /tmp/...` 写文件：**绕过了 write_file 的路径规则**，没有触发审批 → s03 的规则只覆盖了部分工具/写法。

结论：**s03 的“gate”是真实存在的，但规则是教学简化版；生产 harness 要按“工具 + 参数”覆盖，不能只按工具名。**

---

## 8. 为什么 `rm -rf /` 和 `sudo` 在拒绝列表里

### `rm -rf /`

- `rm -r` 递归删除、`-f` 强制不确认；
- 目标是 `/`（根目录）时，等于删除系统文件；
- 现代 GNU `rm` 默认有 `--preserve-root`，会拒绝精确的 `/`，但**不能依赖**：
  - `rm -rf /*`、`rm -rf --no-preserve-root /`；
  - `find / -delete`、脚本/语言里的 `shutil.rmtree('/')`；
- 对 agent 来说，一旦执行，可能不可恢复，所以放进“硬拒绝”。

### `sudo`

- `sudo` 本身不是“删除命令”，是**提权**：以 root 身份执行后面的命令；
- 危险在于“能力放大”：`sudo rm`、`sudo dd`、`sudo systemctl`、`sudo -i`；
- agent 不应该自己决定提权；需要人工审批或直接禁止；
- 所以 s03 把 `sudo` 当“危险能力”拦掉，而不是因为它一定会破坏。

### 但拒绝列表只是“最低保险”

s03 的实现是字符串包含：

```python
DENY_LIST = ["rm -rf /", "sudo", "shutdown", ...]
if pattern in command: block
```

它容易被绕过：

- `rm  -rf /`（多空格）、`rm -rf //`；
- `sudo` 换成 `su`、`pkexec`；
- 用 `python -c` / `find -delete` / 脚本间接删除。

**真正的安全边界**不是 deny list，而是：非 root 用户 + 容器/沙箱 + 只读挂载/最小权限 + 人工审批 + 审计日志。
