# npm 装 claude-code 静默丢掉 326MB 原生包

## 症状

```bash
npm install -g @anthropic-ai/claude-code
```

装了几分钟，最后报：

```
npm error code 1
npm error path /usr/local/lib/node_modules/@anthropic-ai/claude-code
npm error command failed
npm error command sh -c node -e "require('./install.cjs')"
npm error [@anthropic-ai/claude-code postinstall] Native package
"@anthropic-ai/claude-code-linux-x64" not found in full, because the disk
is full (the install needs about 650 MB free) or the download was cut off.
Install again.
```

**但磁盘明明有 900G 空间。**

加大 `fetch-timeout`、`fetch-retries` 之后报错一模一样，只是耗时更长。

## 根因

`@anthropic-ai/claude-code` 这个包是个**空壳 wrapper**，真正的 326MB 可执行文件在它的 `optionalDependencies` 里：

- `@anthropic-ai/claude-code-linux-x64`（Linux x64）
- `@anthropic-ai/claude-code-darwin-arm64` 等

**npm 对 optionalDependencies 的下载失败是静默跳过的** —— 不会让整个安装失败，只是那个包没装上。然后 wrapper 的 `postinstall` 去搬二进制时发现没有，再抛错误。

报错里的 "disk is full" 是它的猜测，不是事实。真正的信息是后半句 "the download was cut off"，而 npm 根本没告诉你 optional 依赖被跳过了。

所以加大超时没用 —— **根因是包被丢了，不是慢。**

## 解法

**不要装 wrapper，直接装原生包，然后手动软链。**

```bash
# 1. 只装原生包（这才是真正的内容）
npm install -g @anthropic-ai/claude-code-linux-x64

# 2. 软链到 PATH
ln -sf /usr/local/lib/node_modules/@anthropic-ai/claude-code-linux-x64/claude /usr/local/bin/claude

# 3. 验证
claude --version
```

原生包在 npmmirror 上有，国内直连也能下（实测 1 分钟）。

**不要试图先装原生包再装 wrapper** —— npm 会检测到"两份拷贝"并拒绝：

```
Global install: npm rm -g @anthropic-ai/claude-code @anthropic-ai/claude-code-linux-x64,
then npm i -g @anthropic-ai/claude-code.
```

## 包大小参考

| 项 | 大小 |
|---|---|
| 原生包解压后 | 约 312MB |
| 里面的 `claude` 单文件 | 326MB |
| npm 需要临时空间 | 约 650MB |

## 版本别写死

```bash
# 查最新版
npm view @anthropic-ai/claude-code version --registry=https://registry.npmmirror.com

# 查原生包是否有对应版本（两者版本号一致）
npm view @anthropic-ai/claude-code-linux-x64 version --registry=https://registry.npmmirror.com
```

## 验证

```bash
claude --version
# 2.1.355 (Claude Code)

claude --help | head -3
# Usage: claude [options] [command] [prompt]
```

## 相关

- [vpn-does-not-apply-to-docker](vpn-does-not-apply-to-docker.md)
