# 批处理文件存 UTF-8 会变成乱码灾难

## 症状

写好的 `.cmd` 双击运行，出现一堆莫名其妙的错误：

```
'閲嶅缓闀滃儚锛堟敼浜?Dockerfile' 不是内部或外部命令，也不是可运行的程序
'AME' 不是内部或外部命令，也不是可运行的程序
'犲垎閽燂級...' 不是内部或外部命令，也不是可运行的程序
文件名、目录名或卷标语法不正确。
```

明明文件里写的是正常中文 `REM 重建镜像（改了 Dockerfile 时用）`。

## 根因

**cmd.exe 按系统 ANSI 代码页（简体中文是 GBK/936）解析批处理文件，不是按 UTF-8。**

即使文件开头有 `chcp 65001`，**那行本身也是被解析之后才生效的** —— 它没法救自己之前和同行的内容。

结果：UTF-8 编码的中文字节被按 GBK 解读，得到一堆乱码字符。这些乱码如果恰好出现在命令位置，就变成了"不是内部或外部命令"。

更糟的是乱码里可能包含 `?`、`&`、`|` 这类特殊字符，直接把命令拆坏。

## 解法

**方案 A：批处理文件只写 ASCII（推荐）**

最稳妥。注释、echo 全部用英文：

```bat
@echo off
chcp 65001 >nul
REM Rebuild image when Dockerfile changed
echo [1/2] Building image...
```

用户界面上的中文提示，交给容器内的 bash 或程序本身输出，不要写在 `.cmd` 里。

**方案 B：把文件存成 GBK 编码**

用记事本"另存为"选 ANSI，或用支持指定编码的编辑器。缺点是版本控制里别人用 UTF-8 打开会乱。

**方案 C：改成 PowerShell**

`.ps1` 支持 UTF-8 BOM，中文没问题。代价是多一层执行策略配置。

## 判断文件当前编码

```bash
file script.cmd
# script.cmd: UTF-8 Unicode text

# 看有没有 BOM
xxd script.cmd | head -1
```

## 验证

```bash
cmd //c ".\\script.cmd"
```

能看到正常输出、不出现 `不是内部或外部命令` 即通过。

## 附带经验

Git Bash 里执行 `.cmd` 要用 `cmd //c` （双斜杠），但**更常见的问题是 Git Bash 会把参数里的 `/opt/...` 自动转成 Windows 路径**：

```bash
# 会被错误转换
docker exec claude-devbox ls /opt/devbox/bin/

# 正确
MSYS_NO_PATHCONV=1 docker exec claude-devbox ls /opt/devbox/bin/
```

## 相关

- [vpn-does-not-apply-to-docker](vpn-does-not-apply-to-docker.md)
