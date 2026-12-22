# WSL 访问 /mnt 慢 30 倍

## 症状

在 WSL 或 Docker 容器里操作 Windows 盘上的项目，`npm install`、`git status`、构建都慢得反常，风扇狂转。

代码没变，环境没变，就是慢。

## 实测数据

用 200MB 顺序写入测（`dd ... conv=fdatasync`）：

| 位置 | 速度 | 相对倍数 |
|---|---|---|
| WSL 访问 `/mnt/e`（Windows 盘） | **32.5 MB/s** | 1x |
| WSL 内部盘 `/tmp` | **960 MB/s** | 30x |
| 容器访问挂载的 E 盘 | **33.2 MB/s** | 1x |
| 容器内部盘 `/tmp` | **1.1 GB/s** | 34x |

## 根因

WSL2 访问 Windows 文件系统走的是 `9p` 或 `drvfs` 协议，跨越了虚拟化边界。每次文件操作都要经过一层转换，**尤其是大量小文件操作**（`node_modules`、`.git`）开销被放大得更厉害。

顺序大文件写入还有 32MB/s，小文件随机读写会慢到令人发指。

Docker Desktop 在 WSL2 后端下挂载 Windows 目录，是同一套机制，所以速度一模一样。

## 解法

按优先级：

**1. 代码放 Linux 内部盘**

```bash
# 快 30 倍
~/projects/myapp
/root/projects/myapp
```

**2. 必须放 Windows 盘时，至少把最吃 IO 的目录搬走**

```bash
# 把 node_modules 放到内部盘，软链过去
mkdir -p ~/.node_modules_store/myapp
ln -s ~/.node_modules_store/myapp /mnt/e/project/myapp/node_modules
```

**3. 用 WSL 的 `wsl.conf` 调整挂载选项**

```ini
# /etc/wsl.conf
[automount]
enabled = true
options = "metadata,uid=1000,gid=1000,umask=22,fmask=11"
```

`metadata` 能改善权限处理，但对速度提升有限。

## 结论：选型时的取舍

这就是为什么我建议「代码放哪个盘」是个**先决决策**，而不是事后优化：

| 场景 | 建议 |
|---|---|
| 性能优先，不需要 Windows 侧访问 | 代码放 WSL 内部盘 |
| 需要 Windows 编辑器同时打开 | 放 Windows 盘，接受 32MB/s |
| 只要隔离 + 免审批 | 用 Docker 挂载工作目录，跟 WSL 直放一样快 |

**注意：容器挂载 Windows 盘和 WSL 直接访问一样慢，两者没有优劣。** 所以"为性能换方案"是伪命题 —— 要么算法变了（放内部盘），要么没变。

## 验证

```bash
# 在你关心的目录里跑
dd if=/dev/zero of=./.speedtest bs=1M count=200 conv=fdatasync
rm -f ./.speedtest
```

## 相关

- [docker-hub-slow-in-cn](docker-hub-slow-in-cn.md)
- [vpn-does-not-apply-to-docker](vpn-does-not-apply-to-docker.md)
