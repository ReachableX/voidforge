# 容器里没有声卡，语音输入必须先探硬件边界

## 症状

想给容器内的 Claude Code 做语音输入插件，直觉方案是「容器里起个录音服务、调浏览器 SpeechRecognition 识别」。动手后发现问题成对出现：

- 容器里 `/dev/snd` 和 `/proc/asound` 都不存在，`arecord`/`pactl` 等录音工具一个都没有；
- 浏览器 `SpeechRecognition`（Web Speech API）在 Chrome 上请求的是谷歌云服务，国内网络基本不可用，识别请求直接挂。

两条路同时堵死，纯容器内方案从物理上就不成立。

## 根因

1. **麦克风是宿主硬件**。Docker 容器默认没有任何设备挂载，`/dev/snd` 属于宿主内核设备，不显式 `--device /dev/snd`（且宿主音频栈可达）就永远看不到。音频采集只能发生在 Windows 宿主侧，这是物理边界，不是配置问题，绕不过去。
2. **Web Speech API 不是离线能力**。Chrome 的 `webkitSpeechRecognition` 把音频上传谷歌服务器识别，国内链路不可达；换 Edge 依赖 Azure 语音服务，同样受网络与账号约束。指望「浏览器自带的免费识别」在国内环境是空中楼阁。
3. 更普遍的教训：**选型前没探硬件与网络边界**。方案在纸面上自洽，但前提（有录音设备、识别服务可达）在目标环境里根本不成立。

## 解法

选型前先跑一轮环境探测，把「能做到什么」钉死再设计：

```bash
# 1. 硬件边界：有没有声卡与录音工具
ls /dev/snd /proc/asound 2>&1
which arecord pactl sox ffmpeg

# 2. 依赖边界：运行时与包管理
python3 --version; npm -v

# 3. 网络边界：模型/服务可达性
curl -sI https://huggingface.co --max-time 5
```

探测后按结果选架构，验证过的可行拆分：

- **录音放宿主**：Windows 端浏览器页面 `MediaRecorder` 采集（麦克风天然在宿主），录音文件/音频流进容器；
- **识别放容器**：本地 SenseVoice-Small（sherpa-onnx，模型约 230MB，中文强）或 faster-whisper，经自建 HTTP 接口识别，不依赖任何境外云服务；
- **结果回终端**：容器内 `tmux send-keys` 把文字灌进 Claude Code 的 TUI（claude 跑在 tmux 里），或最简方案复制到剪贴板手动 Ctrl+V。

## 验证

- `ls /dev/snd` 的结论与所选架构一致：容器方案不再假设「容器里能录音」；
- 宿主浏览器录音 → 容器内识别接口返回文本，全链路跑通且不访问境外服务；
- `tmux send-keys` 注入中文后，Claude Code 输入框里出现的是正确文字，无乱码。
