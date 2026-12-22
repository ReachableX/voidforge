# 切换 API 供应商时旧配置残留

## 症状

从供应商 A 切到 B，再切回 A 之后：

- Claude Code 提示 `ANTHROPIC_MODEL is set to deepseek-v4-flash`（明明已经切回 SCNet）
- `/model` 菜单里所有选项长得一模一样
- API 调用能通，但用的是错的模型名
- 明明是 SCNet 的地址和密钥，却指定了 deepseek 的模型

## 根因

切换脚本做的是**合并**而不是**替换**：

```js
// 错误做法
settings.env = { ...settings.env, ...newProviderEnv }
```

合并只覆盖新供应商**有的**键。上一个供应商独有的键（比如 deepseek 有 `ANTHROPIC_MODEL`，SCNet 没有）会**永远留在那里**。

于是最终配置是 A 的地址 + B 的模型名，一个谁都不认识的缝合怪。

## 解法

**切换前先把所有供应商专属键清空，再写新的。**

```js
const PROVIDER_KEYS = [
  'ANTHROPIC_AUTH_TOKEN',
  'ANTHROPIC_API_KEY',
  'ANTHROPIC_BASE_URL',
  'ANTHROPIC_MODEL',
  'ANTHROPIC_SMALL_FAST_MODEL',
  'ANTHROPIC_DEFAULT_OPUS_MODEL',
  'ANTHROPIC_DEFAULT_OPUS_MODEL_NAME',
  'ANTHROPIC_DEFAULT_SONNET_MODEL',
  'ANTHROPIC_DEFAULT_SONNET_MODEL_NAME',
  'ANTHROPIC_DEFAULT_HAIKU_MODEL',
  'ANTHROPIC_DEFAULT_HAIKU_MODEL_NAME',
  'ANTHROPIC_DEFAULT_FABLE_MODEL',
  'ANTHROPIC_DEFAULT_FABLE_MODEL_NAME',
  'CLAUDE_CODE_SUBAGENT_MODEL'
]

const next = { ...(settings.env || {}) }
for (const k of PROVIDER_KEYS) delete next[k]   // 关键：先清空
Object.assign(next, baselineEnv, newProviderEnv) // 再铺基线 + 新值
settings.env = next

// 还要清掉 /model 的选择残留
delete settings.model
```

**同时要分清两类键：**

| 类型 | 处理 |
|---|---|
| 供应商专属（地址、密钥、模型名） | 每次切换清空重写 |
| 环境基线（超时、代理、沙箱开关） | 保留，不要动 |

## 为什么 `delete settings.model` 也要做

Claude Code 的 `/model` 选择会写进 `settings.json` 的顶层 `model` 字段（如 `"model": "haiku"`）。切换供应商后这个选择仍然存在，会把新供应商锁在旧槽位上。

## 验证

```bash
# 切回 A 之后，B 独有的键必须消失
ccs scnet
node -e 'const s=require("/root/.claude/settings.json");
  console.log("ANTHROPIC_MODEL:", s.env.ANTHROPIC_MODEL || "(已清除)");
  console.log("BASE_URL:", s.env.ANTHROPIC_BASE_URL);
  console.log("model字段:", s.model || "(已清除)")'
```

期望输出：

```
ANTHROPIC_MODEL: (已清除)
BASE_URL: https://api.scnet.cn/api/llm/anthropic
model字段: (已清除)
```

## 通用教训

**凡是"覆盖式配置合并"，都要问一句：旧配置里多出来的键去哪了？**

同类问题会出现在：环境变量管理、Docker Compose `env_file` 叠加、Kubernetes ConfigMap 合并、任何「profile 切换」场景。

## 相关

- [model-vs-model-name](model-vs-model-name.md)
- [ccswitch-is-windows-gui](ccswitch-is-windows-gui.md)
