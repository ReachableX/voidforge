# 挂了 VPN，Docker 依然走裸连

## 症状

Windows 上开着 Clash，浏览器和命令行访问外网都正常。但：

- `docker pull` 依然慢得要死
- `npm install` 依然 `ECONNRESET`
- 明明挂了梯子，Docker 里的程序却像是没挂

## 根因

**Docker Desktop 的拉镜像是 WSL2 虚拟机里的守护进程干的活，它默认不继承 Windows 的系统代理设置。**

系统代理写在注册表 `HKCU\...\Internet Settings`，只对 Windows 原生应用生效。Docker 守护进程跑在 `docker-desktop` 那个 WSL 发行版里，是 Linux 进程，看不到这个设置。

所以出现「浏览器飞快、Docker 龟速」的割裂现象。

## 解法

### 方案 A：构建期显式传代理（推荐）

`docker build` 支持 `--build-arg`，在 Dockerfile 里接住它：

```dockerfile
ARG BUILD_PROXY=""
ENV http_proxy=${BUILD_PROXY} \
    https_proxy=${BUILD_PROXY} \
    HTTP_PROXY=${BUILD_PROXY} \
    HTTPS_PROXY=${BUILD_PROXY}
```

构建时传入宿主 IP+端口：

```bash
docker build --build-arg BUILD_PROXY=http://host.docker.internal:7897 -t myimage .
```

**注意**：`host.docker.internal` 在容器内指向宿主。Linux 上需要 `--add-host=host.docker.internal:host-gateway`。

### 方案 B：容器运行时也要用代理

`docker-compose.yml` 里：

```yaml
services:
  app:
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      HTTP_PROXY: http://host.docker.internal:7897
      HTTPS_PROXY: http://host.docker.internal:7897
```

### 方案 C：Docker Desktop 全局设置

Settings → Resources → Proxies，填 `http://127.0.0.1:7897`。这会让守护进程本身走代理，但只影响 pull，不影响容器内。

## 验证容器能否摸到宿主代理

```bash
docker run --rm --add-host=host.docker.internal:host-gateway node:24-bookworm bash -c '
  getent hosts host.docker.internal
  curl -s -x http://host.docker.internal:7897 -o /dev/null -w "%{http_code}\n" https://registry.npmjs.org/
'
```

返回 `200` 说明通路正常。

## 坑中坑：WSL 里不能用 127.0.0.1

WSL2 里 `127.0.0.1:7897` **不通**。要用宿主的实际 IP：

```bash
# 从 /etc/resolv.conf 拿宿主 IP
HOST_IP=$(grep nameserver /etc/resolv.conf | awk '{print $2}')
curl -x http://$HOST_IP:7897 https://registry.npmjs.org/
```

这跟容器里用 `host.docker.internal` 是同类问题：**Linux 侧的 127.0.0.1 是它自己，不是 Windows。**

## 怎么找宿主代理端口

```bash
# Git Bash
for p in 7890 7897 1080 10809 10808 8080 2080; do
  (echo > /dev/tcp/127.0.0.1/$p) >/dev/null 2>&1 && echo "开放: $p"
done

# 读 Windows 系统代理设置
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" | grep -i proxy
```

注意 `ProxyEnable=0` 不代表端口没开 —— Clash 的 TUN 模式或允许局域网时端口照样在监听。

## 相关

- [docker-hub-slow-in-cn](docker-hub-slow-in-cn.md)
- [wsl-mnt-slow](wsl-mnt-slow.md)
