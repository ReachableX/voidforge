# Docker Hub 在国内被限速

## 症状

```
$ docker pull node:24-bookworm
27eaadc8f5a6: Pulling fs layer
75e0695c8c63: Pulling fs layer
...（30 分钟后仍未完成）
```

一个 1.63GB 的镜像，直连 Docker Hub 拉了三十分钟还卡在最后几层。加大超时、重试都没用。

## 根因

Docker Hub 的 CDN 在国内网络下被限速或半阻断。不是配置问题，也不是镜像太大 —— 是链路本身的速度上限很低（实测几十到一两百 KB/s）。

## 解法

**不要直连，用镜像站拉，然后改 tag。** 关键是拉的时候带上镜像站前缀，拉完再 tag 成官方名字。

```bash
# 1. 从镜像站拉（快得多）
docker pull docker.1ms.run/library/node:24-bookworm

# 2. 改回官方 tag，这样 Dockerfile 里的 FROM 不用改
docker tag docker.1ms.run/library/node:24-bookworm node:24-bookworm

# 3. 确认
docker images | grep node
```

实测对比：直连 30 分钟未完成；镜像站 **90 秒完成**。

### 可用的镜像站

按实测可用性排序：

| 镜像站 | 状态 |
|---|---|
| `docker.1ms.run` | ✅ 实测可用，速度快 |
| `docker.m.daocloud.io` | ✅ 可达 |
| `docker.1mx/dockerproxy.com` | ⚠️ 不稳定 |

探测方法（返回 401 是正常的，说明站点活着）：

```bash
for m in docker.1ms.run docker.m.daocloud.io; do
  curl -s -o /dev/null -w "$m -> %{http_code} %{time_total}s\n" "https://$m/v2/"
done
```

### 写成 `registry-mirrors` 靠不靠谱

`~/.docker/daemon.json` 里配 `registry-mirrors` 是另一条路，但**镜像站经常失效**，配一堆过期的进去反而让拉取更慢（Docker 会挨个试）。

**结论：手动 `docker pull <镜像站前缀>/<镜像>` 再 `docker tag` 最可控。** 把它写进构建脚本。

## 验证

```bash
docker images --format '{{.Repository}}:{{.Tag}} {{.Size}}' | grep node
# node:24-bookworm  1.63GB
```

构建时应该秒过 `FROM` 那层。

## 相关

- [vpn-does-not-apply-to-docker](vpn-does-not-apply-to-docker.md)
