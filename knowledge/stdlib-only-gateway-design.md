# 不用第三方依赖的 Python 网关（HTTP + SQLite）

## 症状

要给外部 AI（跑在别人云电脑里，装不了客户端）开一个受控 API 窗口：收任务、传文件、隔离执行、人工把关。第一反应是上 Flask/FastAPI + Celery + Redis + 数据库——但目标环境是一个 only-stdlib 的容器，引入依赖链意味着安装、版本、漏洞、重建全套维护成本。

## 根因

这个场景的并发量是「一次一个任务、几十次请求/分钟」，复杂度根本没到需要框架的程度。真正难的不是 HTTP 路由，而是三件容易被框架惯坏的事：

1. **幂等**：外网重试是常态，同一任务不能创建两份。
2. **限流分桶**：鉴权流量按 IP+token 分桶，免鉴权端点只能按 IP 分桶（没有 token 指纹可用）。
3. **安全边界**：路径穿越、符号链接逃逸、扩展名白名单、token 不落日志——框架不会替你做，反而用中间件堆叠把它们藏得看不见。

## 解法

`/workspace/gateway`（约 2400 行，全标准库，20 项单测不联网）验证过的配方：

| 关注点 | 做法 |
|---|---|
| HTTP 服务 | `http.server.ThreadingHTTPServer` + 手写路由；错误码显式返回（400/401/403/404/405/409/413/415/429） |
| 幂等任务队列 | 请求头 `Idempotency-Key` + 请求体 sha256 入 SQLite；同 key 同体返回同 task_id（重放 200），同 key 不同体 409。先入库再派 worker，worker 顺序消费 |
| 鉴权 | 单 Bearer token 存 600 权限文件，`hmac.compare_digest` 常量时间比较；不接受 query/Cookie 传递；`/healthz` 与信号端点外全部过鉴权 |
| 免鉴权信号端点 | `GET /api/inbox-signal` 只返回文件名列表的 sha256 前 16 位 digest + count，不含内容大小；digest 只对增/删/改名敏感；`GATEWAY_INBOX_SIGNAL=0` 可关 |
| 限流 | 每分钟滑动窗口计数，IP+token 分桶；免鉴权端点归入通用限速按裸 IP 分桶；超限返回 429 + `Retry-After` |
| 文件安全 | 共享区只开 inbox/tasks/outbox；上传仅 inbox；拒绝 `..`、绝对路径、隐藏文件、符号链接；扩展名白名单；canonical resolve 防逃逸；无删除接口（DELETE 405） |
| 子进程隔离 | 环境变量白名单转发（绝不传 token/key）；`--restricted` 禁 Bash；产物落 `staged/` 待人工 approve 才出 outbox |
| 审计 | 每请求一行 JSONL：时间/IP/路径/状态码/字节数/上传 sha256；不记请求体与 Authorization |

## 验证

```bash
python3 -m unittest discover -s gateway/tests -v   # 20 项测试全过，不联网不耗 API
# 幂等重放：同 Idempotency-Key 重发，两次返回同一 task_id，库里只有一条
# 无 token 打 /api/* 全 401；/api/inbox-signal 免 token 可用；DELETE 返回 405
```

上线后经外部 AI（Muse）真实调用验证：PUT 上传 sha256 回执、幂等重放、429 限流、digest 门铃均按预期工作。

## 相关

- [a2a-gateway-collaboration](../skills/a2a-gateway-collaboration/SKILL.md) —— 这个网关服务的协作范式
