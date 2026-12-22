# `_MODEL` 和 `_MODEL_NAME` 是两回事

## 症状

`/model` 菜单里几个选项名字一模一样，完全分不清谁是谁：

```
1. Default (recommended)  Use the default model (currently SCNet-Max[1m])
2. SCNet-Max              Custom Opus model
3. SCNet-Max              Custom Fable model
4. SCNet-Max              Custom Sonnet model
❯ 5. SCNet-Max ✔          Custom Haiku model
```

## 根因

Claude Code 用**两组**环境变量描述模型，很多人只注意到了第一组：

| 变量 | 作用 |
|---|---|
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | **实际发给 API 的模型 ID** |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_NAME` | **`/model` 菜单里显示的名字** |

如果供应商只有一个模型（比如 SCNet 只有 `SCNet-Max`），把四个槽位都填上同一个名字，`_MODEL` 正确了，但 `_NAME` 也一样，菜单自然全变成 `SCNet-Max`。

## 解法

**`_MODEL` 保持真实 ID 不动，只给 `_NAME` 加槽位标注：**

```js
for (const slot of ['OPUS', 'SONNET', 'HAIKU', 'FABLE']) {
  const idKey = `ANTHROPIC_DEFAULT_${slot}_MODEL`
  const nameKey = `ANTHROPIC_DEFAULT_${slot}_MODEL_NAME`
  if (next[idKey] && next[nameKey]) {
    next[nameKey] = `${next[idKey]} [${slot.toLowerCase()}]`
  }
}
```

效果：

```
2. SCNet-Max [opus]      Custom Opus model
3. SCNet-Max [fable]     Custom Fable model
4. SCNet-Max [sonnet]    Custom Sonnet model
5. SCNet-Max [haiku]     Custom Haiku model
```

实际发出的仍然是 `SCNet-Max`，不影响 API 调用。

## 完整的模型相关变量

```
ANTHROPIC_MODEL                     全局默认模型（优先级最高，会覆盖下面所有槽位）
ANTHROPIC_SMALL_FAST_MODEL          小/快速模型（旧名）
CLAUDE_CODE_SUBAGENT_MODEL          子代理用的模型
ANTHROPIC_DEFAULT_OPUS_MODEL        /model 选 opus 时实际用的
ANTHROPIC_DEFAULT_SONNET_MODEL      /model 选 sonnet 时实际用的
ANTHROPIC_DEFAULT_HAIKU_MODEL       /model 选 haiku 时实际用的
ANTHROPIC_DEFAULT_FABLE_MODEL       /model 选 fable 时实际用的
```

**注意优先级**：设了 `ANTHROPIC_MODEL` 之后，`/model` 菜单里选什么都不生效，它会一直用这个。这就是为什么切换供应商时残留的 `ANTHROPIC_MODEL` 会导致"菜单形同虚设"。

## 验证

```bash
# 1. 检查配置
node -e 'const s=require("/root/.claude/settings.json");
  for (const k of Object.keys(s.env)) if (k.includes("MODEL")) console.log(k,"=",s.env[k])'

# 2. 实际调一次，确认能用
claude -p "只回复两个字：正常"
```

## 附带：`unrecognized_model` 警告是正常的

```
[claude-code:unrecognized_model] {"model":"SCNet-Max[1m]","query_source":"sdk"}
```

这是 Claude Code 不认识非官方模型名，于是**假设上下文窗口是 1M**。只是提示，不影响使用。要消除得等它支持自定义模型元数据。

## 相关

- [provider-key-residue](provider-key-residue.md)
