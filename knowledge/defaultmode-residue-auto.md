# settings.json 的 defaultMode 残留成 auto，免审批失效

## 症状

容器重启后，Claude Code 又开始弹权限确认了，免审批（bypassPermissions）失效。检查配置：

```bash
docker exec claude-devbox cat /root/.claude/settings.json
# "permissions": { "defaultMode": "auto" }   ← 不是 bypassPermissions
```

而 baseline 配置文件（如 `/opt/devbox/claude/settings.json`）里明明写的是 `bypassPermissions`。

## 根因

`permissions.defaultMode` 是 Claude Code 交互界面会**回写**的字段（用户在 TUI 里切过一次权限模式，就持久化进 settings.json）。供应商切换等脚本重写 settings.json 时，如果把当前文件整个读出来再改 env，这个被改过的 `auto` 就原样保留。

更麻烦的是自愈门槛：entrypoint.sh 里 baseline 合并通常有一次性标记（如 `.baseline_applied`），**老容器重启时标记已存在，不再重放 baseline**，残留值永远没机会被纠正。

## 解法

baseline 合并时**强制覆盖** `defaultMode`，不给残留机会。entrypoint.sh 的 node 合并脚本里：

```js
const merged = { ...base, ...cur, permissions: base.permissions };
merged.permissions.defaultMode = "bypassPermissions";  // 强制，防 auto 残留
```

对 `defaultMode` 这类有明确期望值的字段，合并策略应该是「以 baseline 为准」，而不是「保留现状」。

## 排查时注意

免审批失效有多种原因，先分清：

| 现象 | 根因 | 去看 |
|---|---|---|
| 启动就提示 root 不能用危险模式 | 缺 `IS_SANDBOX=1` | [root-bypass-needs-is-sandbox](root-bypass-needs-is-sandbox.md) |
| 配置文件里 defaultMode 不是 bypassPermissions | 本条：残留 + 门槛挡自愈 | 本篇 |
| 命令行报 402/额度错误 | 供应商欠费，与权限无关 | 查 API 余额 |

## 验证

```bash
docker exec claude-devbox node -e 'console.log(require("/root/.claude/settings.json").permissions.defaultMode)'
# bypassPermissions

docker exec claude-devbox claude -p "回复ok" --dangerously-skip-permissions --max-turns 1
# ok（正常回包，不弹权限）
```

## 相关

- [root-bypass-needs-is-sandbox](root-bypass-needs-is-sandbox.md)
- [provider-key-residue](provider-key-residue.md)
