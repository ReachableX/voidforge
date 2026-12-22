# ccswitch 只管 Windows 侧，管不到容器和 WSL

## 症状

在 Windows 上用 ccswitch 切好了供应商，浏览器能正常访问 API。

但进了 WSL 或 Docker 容器，Claude Code 还是用旧配置，或者干脆没配置。

会误以为是"登录状态没同步"或"密钥没带过去"。

## 根因

**ccswitch 是个 Windows GUI 程序，它做的事本质只有一件：改写 `C:\Users\<你>\.claude\settings.json`。**

而 Linux 侧读的是另一份文件：

| 环境 | 读的配置文件 |
|---|---|
| Windows Claude Code | `C:\Users\<你>\.claude\settings.json` |
| WSL 里的 Claude Code | `/home/<你>/.claude/settings.json` |
| Docker 容器里的 Claude Code | `/root/.claude/settings.json`（容器内） |

**三个完全独立的文件，互不相通。** 这不是哪个工具的缺陷，是不同操作系统的配置目录天然分离。

所以"WSL 能不能直接同步 ccswitch" —— 不能，跟用 WSL 还是 Docker 无关。

## 解法：读库 + 导出 + 注入

ccswitch 的配置存在 SQLite 库里，**可以只读地取出它的配置，自己生成 Linux 侧的 env 文件**。

### 库的位置

```
C:\Users\<你>\.cc-switch\cc-switch.db        # 主库（SQLite）
C:\Users\<你>\.cc-switch\live-state.json     # 当前激活哪个供应商
```

### 表结构（关键部分）

```sql
CREATE TABLE providers (
    id TEXT NOT NULL,
    app_type TEXT NOT NULL,      -- app_type='claude' 筛出 Claude Code 的
    name TEXT NOT NULL,          -- 供应商显示名
    settings_config TEXT NOT NULL, -- JSON，里面有 env 段
    is_current BOOLEAN,
    ...
    PRIMARY KEY (id, app_type)
);
```

### 只读读取

Node 24 内置 `node:sqlite`，无需装依赖：

```js
import { DatabaseSync } from 'node:sqlite'

const db = new DatabaseSync('C:/Users/xxx/.cc-switch/cc-switch.db', { readOnly: true })
const rows = db.prepare("select id, name, settings_config, is_current from providers where app_type='claude'").all()
db.close()

const env = JSON.parse(rows[0].settings_config).env
// { ANTHROPIC_BASE_URL: '...', ANTHROPIC_AUTH_TOKEN: '...', ... }
```

**`readOnly: true` 很重要** —— 保证不会改动宿主配置。ccswitch 用 WAL 模式，只读打开能读到已提交数据，不会干扰它运行。

### 生成 Linux 侧配置

把 env 写成 `.env` 文件，容器/ WSL 启动时读它拼进 `settings.json`。

## 为什么不直接软链 Windows 的 settings.json

```bash
ln -s /mnt/c/Users/xxx/.claude/settings.json ~/.claude/settings.json
```

看起来聪明，实际有坑：

1. 每次读配置都要跨 9p，慢
2. Linux 和 Windows 版本的 Claude Code 可能写不同格式，互相破坏
3. 权限/锁机制不同，容易冲突
4. 一旦 Linux 侧写坏，Windows 侧也跟着坏

**生成独立副本更安全。**

## 验证

```bash
# Windows 侧
sqlite3 ~/.cc-switch/cc-switch.db "select name, is_current from providers where app_type='claude'"

# 导出的 env 文件
cat providers/scnet.env | sed 's/sk-.*/sk-***/'

# 容器内生效了吗
docker exec <容器> bash -c 'echo $ANTHROPIC_BASE_URL'
```

## 通用教训

**跨系统共享"工具配置"，通常要走"导出 → 适配 → 注入"，而不是共享文件本身。**

同类：Windows 的 SSH 配置、Git 凭据、IDE 设置，到 WSL 里都得重来一遍，除非用 `gh auth login` 这类有官方跨平台机制的工具。

## 相关

- [provider-key-residue](provider-key-residue.md)
