# VoidForge · 虚空熔炉

> 隔离、构建、全权限。把踩过的坑铸成可复用的砖。

一个持续生长的个人开发知识库。不绑定任何单一项目 —— 每条经验都以「症状 → 根因 → 解法 → 验证」的形式沉淀，供未来的自己和 AI 助手直接调用。

## 目录

```
skills/      可复用的操作型技能（Claude Code Skill 格式）
knowledge/   踩坑知识库，一条一个文件
```

## Skills

| 技能 | 用途 |
|---|---|
| [claude-code-docker-devbox](skills/claude-code-docker-devbox/SKILL.md) | 在 Docker 里搭一个 root + 免审批的 Claude Code 开发环境 |
| [a2a-gateway-collaboration](skills/a2a-gateway-collaboration/SKILL.md) | 与外部 AI 伙伴（生图/生视频）经自建网关做 A2A 协作：黑板式文件交付、防失忆、额度控制、inbox-signal 门铃 |
| [douyin-interest-card-dev](skills/douyin-interest-card-dev/SKILL.md) | 抖音兴趣卡从本地工程到上线送审：平台硬限制、上传管线、BGM 规则、审核红线 |
| [ai-prose-dehumanize](skills/ai-prose-dehumanize/SKILL.md) | 批量短句内容的去 AI 味文风改造 + 古诗词彩蛋：分层配口语度、逐条手法、脚本预检、合规引用 |
| [claude-main-controller](skills/claude-main-controller/SKILL.md) | 多模块工作区的 CONTROL.md 主控台调度：路由表、每模块一行状态、子代理只回结论 |
| [research-agent-loop](skills/research-agent-loop/SKILL.md) | 调研型 agent loop：三层规格（结论/机制/可照做规格）、任务书六要素、抽样反查、loop 复盘 |
| [personal-learning-system](skills/personal-learning-system/SKILL.md) | 个人学习系统设计模式：学练析沉淀闭环、按掌握度推进、check.py 自动快照、过程埋点、夜间审计 |

## Knowledge

| 条目 | 一句话 |
|---|---|
| [docker-hub-slow-in-cn](knowledge/docker-hub-slow-in-cn.md) | 直连 Docker Hub 被限速，用镜像站 90 秒拉完 1GB 镜像 |
| [vpn-does-not-apply-to-docker](knowledge/vpn-does-not-apply-to-docker.md) | 挂了 VPN，Docker 守护进程依然走裸连 |
| [npm-optional-deps-dropped](knowledge/npm-optional-deps-dropped.md) | npm 装 claude-code 静默丢掉 326MB 原生包 |
| [cmd-utf8-mojibake](knowledge/cmd-utf8-mojibake.md) | 批处理存 UTF-8 会被按 GBK 解析成乱码 |
| [provider-key-residue](knowledge/provider-key-residue.md) | 切换 API 供应商时旧配置残留，导致地址与模型不匹配 |
| [model-vs-model-name](knowledge/model-vs-model-name.md) | `_MODEL` 和 `_MODEL_NAME` 是完全不同的两回事 |
| [root-bypass-needs-is-sandbox](knowledge/root-bypass-needs-is-sandbox.md) | root 下开免审批模式必须设 IS_SANDBOX=1 |
| [wsl-mnt-slow](knowledge/wsl-mnt-slow.md) | WSL 访问 /mnt 只有 32MB/s，内部盘 960MB/s |
| [ccswitch-is-windows-gui](knowledge/ccswitch-is-windows-gui.md) | ccswitch 只管 Windows 侧配置，管不到容器和 WSL |
| [docker-data-location](knowledge/docker-data-location.md) | Docker 数据盘位置怎么查，别猜 C 盘 |
| [stdlib-only-gateway-design](knowledge/stdlib-only-gateway-design.md) | 纯标准库也能做受控 API 网关：幂等队列、限流分桶、文件安全全靠手写 |
| [token-explosion-summary-source](knowledge/token-explosion-summary-source.md) | 定时采集任务全量搜索烧 38M token，改用现成摘要源 + 日期锁 |
| [headless-worker-restricted-cwd](knowledge/headless-worker-restricted-cwd.md) | --restricted 会忽略用户设置致「未登录」，文件工具锁死在任务 cwd |
| [paid-generation-confirmation-gate](knowledge/paid-generation-confirmation-gate.md) | 积分扣费生成必须「产出必示人」，闸门写进长期记忆 |
| [voice-no-soundcard-in-container](knowledge/voice-no-soundcard-in-container.md) | 容器无 /dev/snd，麦克风物理在宿主；Web Speech API 国内不可用，选型前先探硬件边界 |
| [subagent-resume-after-kill](knowledge/subagent-resume-after-kill.md) | 子代理中断后，同角色新代理只做检查已有代码 + 收尾验证，不推翻重写 |
| [subagent-report-verify-before-relay](knowledge/subagent-report-verify-before-relay.md) | 子代理报告抽样反查（grep 定位 文件:行号）全命中才转述，防编造 |

## 写作约定

每条知识回答四个问题，缺一不可：

1. **症状** —— 看到什么报错/异常（原样贴出来，便于搜索命中）
2. **根因** —— 为什么会这样，讲机制不讲现象
3. **解法** —— 可直接执行的步骤
4. **验证** —— 怎么确认真的修好了

工具会变，机制不会。优先记录机制。
