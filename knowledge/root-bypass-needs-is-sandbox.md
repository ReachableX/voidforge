# root 下开免审批模式必须设 IS_SANDBOX=1

## 症状

容器里以 root 身份运行，想让 Claude Code 不再询问权限：

```bash
claude --dangerously-skip-permissions
```

或者配置里设：

```json
{ "permissions": { "defaultMode": "bypassPermissions" } }
```

结果被拒绝，提示不能在 root/sudo 权限下使用跳过审批模式。

## 根因

Claude Code 有个安全设计：**`--dangerously-skip-permissions` 不允许在 root 或 sudo 权限下运行。**

理由很直接 —— root + 免审批 = 无限制的破坏能力。它认为正常用户不该这么跑。

但容器场景恰恰需要这个组合：容器是隔离的，root 是容器内的 root，破坏范围被容器边界限制住了。这是合法用途。

## 解法

**设 `IS_SANDBOX=1`，显式告诉 Claude Code "我知道自己在沙箱里"。**

在 `docker-compose.yml`：

```yaml
services:
  app:
    environment:
      IS_SANDBOX: "1"
```

或者容器内：

```bash
export IS_SANDBOX=1
```

然后 `bypassPermissions` 就生效了。

## 配套的 settings.json

```json
{
  "permissions": {
    "defaultMode": "bypassPermissions",
    "allow": [],
    "ask": [],
    "deny": []
  },
  "env": {
    "IS_SANDBOX": "1",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "DISABLE_AUTOUPDATER": "1"
  },
  "skipDangerousModePermissionPrompt": true
}
```

`skipDangerousModePermissionPrompt` 是另一个：跳过启动时"你确定要用危险模式吗"的确认框。

## 安全边界必须自己保证

设了 `IS_SANDBOX=1` 之后，**Claude Code 就不再有防护了**。隔离完全靠容器：

| 必须做 | 说明 |
|---|---|
| 只挂载工作目录 | `-v ./workspace:/workspace`，别挂 `C:\Users` |
| **绝对不要挂 docker.sock** | `-v /var/run/docker.sock:...` = 直接把宿主 root 交出去 |
| 不要用 `--privileged` | 除非你清楚后果 |
| `restart: unless-stopped` | 别用 `always`，崩了会无限重启 |

## 验证

```bash
docker exec <容器> bash -c 'whoami; echo $IS_SANDBOX'
# root
# 1

docker exec <容器> claude -p "执行 rm -f /tmp/test.txt 不要问我"
# 应该直接执行，不弹确认
```

## 相关

- [ccswitch-is-windows-gui](ccswitch-is-windows-gui.md)
- [docker-data-location](docker-data-location.md)
