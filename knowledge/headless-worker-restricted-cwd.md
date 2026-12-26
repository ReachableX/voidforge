# 无头 worker 沙箱：--restricted 忽略用户设置 + 文件工具锁死在 cwd

## 症状

给网关 worker（`claude -p` 无头模式加 `--restricted`）派任务，worker 启动即失败，`claude` exit 1 报未登录。修好登录后，又发现 worker 读不了 `/workspace/output/...` 等 cwd 外的绝对路径（用户目录下明明有 settings.json 配着 API 供应商）。

## 根因

`--restricted` 的语义是**忽略用户设置**，不只是禁工具：

1. 它会跳过 `$HOME/.claude/settings.json`，而该文件里除了权限，还有鉴权/模型配置——于是 worker 拿不到任何凭证，报「未登录」。症状长得像 token 问题，其实是设置文件被整体无视。
2. `--restricted` 同时把文件工具（Read/Write/Glob/Grep）限制在**任务临时工作目录**内。这是设计行为不是 bug：cwd 外的绝对路径一律拒绝，哪怕是挂载进来的工作区目录。
3. 附带推论：worker 每个任务都是全新会话（零记忆），上一任务学到的任何东西它都不知道。

## 解法

1. **显式传回设置**：网关启动 worker 时加 `--settings $HOME/.claude/settings.json`，让 claude 自己去读鉴权/模型配置。网关进程不读取、不记录、不经环境变量转发文件内容，token 依然不经过网关。
2. **接受 cwd 限制，把文件送进去**：需要 worker 碰的文件，先上传到共享区 `inbox/`，任务挂 `input_files`（worker 会把输入复制到任务目录 `work/input/`）。产物写进任务目录的 `staged/`，人工 approve 后才提升到 `outbox/`。
3. **上下文随任务走**：worker 失忆是常态而非故障——把任务规格写成 md 随 input_files 传入（见 a2a skill 的铁律 2），不要指望它记得任何事。
4. 工具白名单只给 `Read/Glob/Grep/Write/Edit/WebSearch/WebFetch`，禁 `Bash/Agent/Task/NotebookEdit`——无头 + 受控场景下 shell 能力是最大的不可控面。

## 验证

```bash
# 修好后：之前失败的任务重新入队，执行成功
# status=done, attempts=2（首次 --restricted 缺设置失败，修复后重跑成功）
# cwd 内读写正常：历史任务读 inbox 文件、写 staged 并 approve 入 outbox
# cwd 外读取被拒：派一个读 /workspace/output/... 的任务，worker 报路径不允许（符合设计）
```

## 相关

- [a2a-gateway-collaboration](../skills/a2a-gateway-collaboration/SKILL.md) —— 铁律 2（worker 失忆）与本文的失忆根因同源
