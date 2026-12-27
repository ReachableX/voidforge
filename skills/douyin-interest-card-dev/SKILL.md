---
name: douyin-interest-card-dev
description: 抖音兴趣卡（个人页作品）从本地工程到上线送审的全流程技能：平台硬限制、interest-card-cli 上传管线、BGM 规则、审核红线。当报错 CARD_CREATE_NOT_ALLOWED/CARD_NOT_FOUND、transfer-file 上传失败、配置 BgMusicUrl/BgmConfig、OpenCard 端能力受限，或提到兴趣卡、送审、提额时使用。
metadata:
  type: reference
---

# 抖音兴趣卡开发全流程

2026-12-24 ~ 12-27 做了 4 张兴趣卡（麒麟送福 / 锦鲤送好运 / 醒狮送吉祥 / 答案之书 2.0），从本地工程走到上传可预览。平台方是抖音创作者平台的「兴趣卡 / 个人页作品」，CLI 为 `interest-card-cli`（沙箱内置，版本会随容器重建丢失）。本文记平台机制与管线，具体玩法代码不搬运。

## 平台硬限制（踩过或核过的）

| 限制 | 机制 | 应对 |
|---|---|---|
| 项目数上限 | 新账号只能建 2 个项目，`create --blank` 返回 `CARD_CREATE_NOT_ALLOWED`（reason: `create_limit_publish` / `create_limit_raising`），**不可重试、不可绕过**；发布 1 张到 feed 或平台提额（1-3 日）后升到 5 | 建项目前先 `status` 盘点；多张卡并行时先排名额 |
| 传送文件白名单 | 图片 `png/jpg/webp/gif/svg`、音频 `mp3/wav/ogg/m4a/aac/flac`、视频 mp4；单文件上限（音频 10MiB）；**相邻两次上传必须间隔 ≥1.25s** | 串行上传 + `sleep 1.3`；URL 回填前不要 push/verify |
| BGM 只能走宿主 | 普通卡 BGM 只配在 `feed/feed-card.json` 的 `BgMusicUrl`（https、完整 query 保留）+ `BgmConfig`，由宿主播放；**禁止在 `opencard/src/**` 或落地页自建 `<audio>`/播放器** | verify 会完整下载 BGM 预检，URL 失效直接挂 |
| OpenCard 端能力受限 | 正式卡端（Lynx/OpenCard）没有浏览器那套 API：`pointer-events` / `@media` 查询部分不支持、`Video` 组件无 `loop` 属性 | `loop` 用 `onEnded` + `createVideoContext().seek(0)/play()` 重播；交互只做「轻点」（点击层 + Video onClick 转发），不要设计长按/滑动手势 |
| 视频解码兜底 | 平台预览/审核环境可能无 H.264 解码（Headless 复核时视频层报「加载失败」） | 视频 URL 为空 / `onError` 时必须回退静图，poster 必传 |

## 标准上传管线（已验证）

```
create --blank → pull <projectId> → 本地业务文件合并进拉取工程（保留 .dycard/ 模板）
→ transfer-file 逐个上传（.tmp/ 暂存、串行、间隔 ≥1.25s、失败至多重试 1 次）
→ 回填 URL：data/card.json 的 art.images/videos + feed/feed-card.json 的 AppID/CardAppID/背景
→ python3 tools/sync_data.py（唯一源同步到 opencard/src/preview 三处下游，禁止手改下游）
→ publish config（名称 4-20 字符：中文算 2 / 简介需 ≥120 字 / 别名标签各 2-10 汉字）
→ push（冲突用 resolve --keep local，push 前确认沙箱侧没有别的会话在改）
→ verify --json → 浏览器截图验收 → 用户确认 → precheck → publish submit（送审必须用户拍板）
```

两个多会话踩坑：

1. **沙箱侧会「闹鬼」**：另一个会话可能往沙箱 push 了未确认的产物（我们遇到过 MiniMax 生成的 176s BGM 被推上去）。push 报冲突时别无脑 keep remote，先 `status --json` 看远端改了什么，用 `resolve --keep local` 保用户确认过的版本。
2. **容器重建丢登录态**：CLI 版本和创作者登录都会丢，重建后要重装 CLI + 重新授权，别当成 bug 排查。

## 审核红线（写素材/文案时避开）

- 不写夸张承诺 / 迷信字眼（运势、改命）/ 抽奖导流；分享文案同标准。
- `searchAlias` / `searchTag` 里不要出现「排行榜」这类敏感能力词（排行榜能力本身有单独的合规要求：前 100 名、不造假行、授权弹窗规则等）。
- 素材用本地程序化绘制或已授权生成图，别搬第三方版权图；即梦生成的图注意裁掉角标。

## 付费生成的额度纪律

即梦按积分扣费（BGM 6 积分/首、图 2-3 积分/张）。规则：**小额可自主扣，但每次付费产出先给用户看效果，确认后再继续下一次**；禁止连续批量生成。素材规格前置（时长/尺寸/比例/无文字水印），一次生成对齐一次验收。

## 相关

- [a2a-gateway-collaboration](../skills/a2a-gateway-collaboration/SKILL.md) —— 素材由外部 AI（Muse）生成时，经协作网关交付与验收
