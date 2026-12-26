# setsid nohup 手工拉起的进程，容器重启即丢

## 症状

容器里用后台方式手工拉起了服务（协作网关等）：

```bash
setsid nohup python3 /workspace/gateway/cli.py serve >> /tmp/gateway.log 2>&1 < /dev/null &
```

跑得好好的。某天容器重启（宿主重启 / Docker Desktop 重启 / `docker compose restart`）之后，服务没了：

```bash
docker exec claude-devbox ps aux | grep python3
# 只剩 ps 自己，服务进程不在
```

日志文件还在（如果日志落在挂载目录），进程没了。

## 根因

`restart: unless-stopped` 只保证 **PID 1（容器的 CMD，如 `sleep infinity`）** 重启，不会重放你后来手工敲的任何命令。手工 `setsid nohup` 的进程在容器文件系统之外没有注册，重启后自然消失。

.tm 会话同理：容器里没装 tmux 的话，后台服务只能这样裸跑，而裸跑必然不持久。

## 解法

把拉起动作写进 **entrypoint.sh**（镜像里 ENTRYPOINT 指向的脚本），每次容器启动自动执行。用端口探测做幂等，防止 `docker compose exec` 多进多拉、出现双实例：

```bash
# 8787 已监听则跳过，避免双实例
if [ -f /workspace/gateway/cli.py ] && ! (exec 3<>/dev/tcp/127.0.0.1/8787) 2>/dev/null; then
    setsid nohup python3 /workspace/gateway/cli.py serve >> /tmp/gateway.log 2>&1 < /dev/null &
fi
```

要点：

| 要点 | 说明 |
|---|---|
| 探测再拉起 | `(exec 3<>/dev/tcp/127.0.0.1/端口)` 是 bash 内置的 TCP 探测，失败才启动 |
| 日志追加 | `>> /tmp/gateway.log`，重启多次日志不断链 |
| `< /dev/null` | 断开 stdin，防止进程占住容器启动流程 |

改完 entrypoint.sh 要重建镜像（或 `docker cp` 进容器再重启）才生效。

## 验证

```bash
# 重启容器
docker compose restart

# 服务自动回来了
docker exec claude-devbox bash -c 'curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8787/healthz'
# 200
```

## 相关

- [root-bypass-needs-is-sandbox](root-bypass-needs-is-sandbox.md)
