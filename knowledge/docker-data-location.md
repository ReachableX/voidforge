# Docker 数据到底在哪块盘，别靠猜

## 症状

担心 Docker 镜像把 C 盘撑爆，或者以为已经迁移到 D 盘但不确定。

凭"程序装在 C 盘"推断数据也在 C 盘 —— **这是错的**。

## 根因

Docker Desktop 的**程序目录**和**数据目录**是两个完全独立的位置，可以分别配置：

- 程序：默认 `C:\Program Files\Docker\Docker`
- 数据：WSL2 后端下是一个 `ext4.vhdx` 虚拟磁盘，位置可自定义

所以看到程序在 C 盘，不代表镜像也在 C 盘。

## 怎么查

### 方法一：读 Docker Desktop 设置（最准）

```bash
cat "$APPDATA/Docker/settings-store.json" | grep -i wsl
```

或者：

```bash
cat "/c/Users/<你>/AppData/Roaming/Docker/settings-store.json"
```

找 `CustomWslDistroDir` 字段：

```json
{
  "CustomWslDistroDir": "D:\\WSL\\Docker\\DockerDesktopWSL"
}
```

### 方法二：看实际磁盘文件大小

```bash
ls -la "D:/WSL/Docker/DockerDesktopWSL/"
du -sh "D:/WSL/Docker/DockerDesktopWSL/"*
```

输出类似：

```
31G  D:/WSL/Docker/DockerDesktopWSL/disk
132M D:/WSL/Docker/DockerDesktopWSL/main
```

`disk` 就是存放所有镜像和容器的虚拟磁盘。

### 方法三：从 Docker 内部看

```bash
docker info | grep -i "docker root dir"
```

但 WSL2 后端下这个显示的是 Linux 内的路径，看不到宿主实际位置。

## 实测数据和结论

某台机器上：

| 项 | 位置 | 大小 |
|---|---|---|
| 程序 | `C:\Program Files\Docker\Docker` | 几 GB |
| 数据 | `D:\WSL\Docker\DockerDesktopWSL\disk` | 31G |
| D 盘剩余 | — | 80G |

**结论：数据在 D 盘，C 盘只有程序本身。**

## 常见误解

| 误解 | 实际 |
|---|---|
| "程序在 C 盘，数据也在 C 盘" | 两者独立配置 |
| "`docker system df` 显示的大小是宿主占用" | 那是逻辑大小，虚拟磁盘不会自动收缩 |
| "删了镜像磁盘就小了" | `vhdx` 不会自动 shrink，要手动优化 |

## 回收空间

```bash
# 清理未使用的镜像、容器、网络、构建缓存
docker system prune -a

# 查看可回收
docker system df
```

但注意：**`vhdx` 文件本身不会因此变小**，只是内部空间被标记为空闲。要真正压缩，得在 Hyper-V 里 `Optimize-VHD`，或者删除重建。

## 怎么迁移数据盘

Docker Desktop → Settings → Resources → Advanced → 修改 "Disk image location"。

**迁移前先 `docker system prune`**，否则搬的是一堆垃圾。

## 通用教训

**"程序装在哪"和"数据存在哪"是两个问题。** 遇到磁盘空间、备份、迁移类判断，永远实际去查，不要从安装路径推断。

## 相关

- [wsl-mnt-slow](wsl-mnt-slow.md)
