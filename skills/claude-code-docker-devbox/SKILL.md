---
name: claude-code-docker-devbox
description: 在 Docker 容器中搭建 root + 免审批（bypassPermissions + IS_SANDBOX）的 Claude Code 隔离开发环境：镜像构建、docker-compose、供应商切换（ccs）、常驻服务自启。当搭建容器开发环境、改 dev.cmd/docker-compose、处理 ccs 供应商切换、容器免审批报错或镜像拉取缓慢时使用。
---

# Claude Code Docker 隔离开发环境

在容器里跑 Claude Code：root 身份、零审批、只能看到挂载进去的目录。

## 何时用

- 想让 Claude Code 自由安装依赖、删文件、跑构建，**不想每次点确认**
- 担心误操作波及宿主系统
- 需要多个 API 供应商（官方、中转站、DeepSeek 等）随时切换

## 核心决策

动手前先确认这三件事，避免白干：

| 决策 | 说明 |
|---|---|
| 工作目录放哪 | 容器挂载 Windows 盘约 32MB/s，跟 WSL 直放一样慢。要快就把代码放内部盘 |
| 网络怎么办 | Docker 守护进程**不继承 Windows 系统代理**，构建需显式 `--build-arg` 传代理 |
| 供应商怎么管 | ccswitch 只改 Windows 配置，容器内要独立方案 |

## 架构

```
宿主 E:\Workspace          →  /workspace          （工作目录，双向可见）
宿主 docker/providers/     →  /opt/devbox/providers （供应商 env，可写）
宿主 .claude-home/         →  /root/.claude        （容器内配置，独立）
```

容器内 `root` + `bypassPermissions` + `IS_SANDBOX=1`。

## 实施步骤

### 1. 基础镜像（绕开 Docker Hub 限速）

```bash
docker pull docker.1ms.run/library/node:24-bookworm
docker tag docker.1ms.run/library/node:24-bookworm node:24-bookworm
```

### 2. 装 Claude Code（关键坑）

**不要装 `@anthropic-ai/claude-code`** —— npm 会静默丢掉 326MB 原生包，postinstall 必失败。详见 [npm-optional-deps-dropped](https://github.com/ReachableX/voidforge/blob/main/knowledge/npm-optional-deps-dropped.md)。

```dockerfile
RUN npm config set registry https://registry.npmmirror.com \
    && npm install -g @anthropic-ai/claude-code-linux-x64 \
    && ln -sf /usr/local/lib/node_modules/@anthropic-ai/claude-code-linux-x64/claude /usr/local/bin/claude \
    && claude --version
```

### 3. 构建期代理

```dockerfile
ARG BUILD_PROXY=""
ENV http_proxy=${BUILD_PROXY} https_proxy=${BUILD_PROXY} \
    HTTP_PROXY=${BUILD_PROXY} HTTPS_PROXY=${BUILD_PROXY}
```

```bash
docker build --build-arg BUILD_PROXY=http://host.docker.internal:7897 -t claude-devbox .
```

### 4. 容器配置

```yaml
services:
  devbox:
    image: claude-devbox:latest
    user: root
    tty: true
    stdin_open: true
    environment:
      IS_SANDBOX: "1"          # root 下免审批的开关，必须有
    volumes:
      - ./workspace:/workspace
      - ./claude-home:/root/.claude
      - ./docker/providers:/opt/devbox/providers
    extra_hosts:
      - "host.docker.internal:host-gateway"
    shm_size: 1gb
```

**不要挂 `docker.sock`**，那等于把宿主 root 交出去。

### 5. 免审批配置

`/root/.claude/settings.json`：

```json
{
  "permissions": { "defaultMode": "bypassPermissions" },
  "env": { "IS_SANDBOX": "1", "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1" },
  "skipDangerousModePermissionPrompt": true
}
```

### 6. 供应商切换

从 ccswitch 的 SQLite 库只读导出，生成容器用 env 文件：

从 ccswitch 的 SQLite 库只读导出，生成容器用 env 文件：

```js
import { DatabaseSync } from 'node:sqlite'
const db = new DatabaseSync(dbPath, { readOnly: true })
const rows = db.prepare("select id,name,settings_config,is_current from providers where app_type='claude'").all()
```

容器内切换脚本要做的事（顺序不能错）：

1. **清空**所有供应商专属键
2. 铺基线 env
3. 写入新供应商 env
4. 清除 `settings.model` 免残留

详见 [provider-key-residue](https://github.com/ReachableX/voidforge/blob/main/knowledge/provider-key-residue.md)。

### 7. 容器内常驻服务（可选）

如果容器里还要跑协作网关之类的常驻服务，别用手工 `setsid nohup`——容器重启即丢。把拉起逻辑写进 entrypoint.sh，用端口探测做幂等（已监听就跳过，防双实例）：

```bash
if [ -f /workspace/gateway/cli.py ] && ! (exec 3<>/dev/tcp/127.0.0.1/8787) 2>/dev/null; then
    setsid nohup python3 /workspace/gateway/cli.py serve >> /tmp/gateway.log 2>&1 < /dev/null &
fi
```

详见 [setsid-process-lost-on-restart](https://github.com/ReachableX/voidforge/blob/main/knowledge/setsid-process-lost-on-restart.md)。

## 验证清单

逐条跑，全过才算成：

```bash
# 1. root + 沙箱标记
docker exec claude-devbox bash -c 'whoami; echo $IS_SANDBOX'
# root / 1

# 2. 免审批真的生效
docker exec claude-devbox bash -c 'cd /tmp && touch t && rm t && echo OK'
# OK

# 3. API 连通
docker exec claude-devbox claude -p "只回复两个字：通了"
# 通了

# 4. 供应商切换
docker exec claude-devbox bash -c 'ccs deepseek && ccs show'
# 显示 deepseek 的地址

# 5. 工具链
docker exec claude-devbox bash -c 'node -v; git --version; python3 -V; uv --version'
```

## 安全边界（必读）

设了 `IS_SANDBOX=1` 后 Claude Code 不再有防护。隔离完全靠容器配置：

| 必须做 | 原因 |
|---|---|
| 只挂载工作目录 | 别挂 `C:\Users`、其他盘符 |
| 绝不挂 `docker.sock` | 等于交出宿主 root |
| 不用 `--privileged` | 除非明确知道后果 |
| 工作目录纳入 git | 容器内删除不询问、不可恢复 |

## 常见坑速查

| 现象 | 去看 |
|---|---|
| 拉镜像几十分钟 | [docker-hub-slow-in-cn](https://github.com/ReachableX/voidforge/blob/main/knowledge/docker-hub-slow-in-cn.md) |
| 挂了 VPN 还慢 | [vpn-does-not-apply-to-docker](https://github.com/ReachableX/voidforge/blob/main/knowledge/vpn-does-not-apply-to-docker.md) |
| claude 装不上 | [npm-optional-deps-dropped](https://github.com/ReachableX/voidforge/blob/main/knowledge/npm-optional-deps-dropped.md) |
| 免审批被拒绝 | [root-bypass-needs-is-sandbox](https://github.com/ReachableX/voidforge/blob/main/knowledge/root-bypass-needs-is-sandbox.md) |
| 切了供应商还提示旧模型 | [provider-key-residue](https://github.com/ReachableX/voidforge/blob/main/knowledge/provider-key-residue.md) |
| /model 菜单分不清 | [model-vs-model-name](https://github.com/ReachableX/voidforge/blob/main/knowledge/model-vs-model-name.md) |
| .cmd 出现乱码错误 | [cmd-utf8-mojibake](https://github.com/ReachableX/voidforge/blob/main/knowledge/cmd-utf8-mojibake.md) |
| 项目读写很慢 | [wsl-mnt-slow](https://github.com/ReachableX/voidforge/blob/main/knowledge/wsl-mnt-slow.md) |
| 供应商配置不同步 | [ccswitch-is-windows-gui](https://github.com/ReachableX/voidforge/blob/main/knowledge/ccswitch-is-windows-gui.md) |
| 容器重启后常驻服务/进程没了 | [setsid-process-lost-on-restart](https://github.com/ReachableX/voidforge/blob/main/knowledge/setsid-process-lost-on-restart.md) |
| 免审批失效，配置里 defaultMode 变成 auto | [defaultmode-residue-auto](https://github.com/ReachableX/voidforge/blob/main/knowledge/defaultmode-residue-auto.md) |

## 参考实现

完整可跑的项目见同仓库 `examples/` 或用户本地 `E:\ClaudeWorkspace`。
