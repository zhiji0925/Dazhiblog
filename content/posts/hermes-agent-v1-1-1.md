---
title: 拆解 Hermes Agent v1.1.1：一条登录修复，和它身后滚进来的 45 个 PR
date: 2026-12-28T16:55:04+08:00
tags:
  - Hermes Agent
  - 版本更新
  - 补丁版
author: BigZhi
---

**TL;DR**：v1.1.1 是一个补丁版——唯一「显性修复」是让 Hermes Mobile 客户端能在 v1.1.0 网关上重新登录；其余内容只是把 v1.1.0 之后合入的 45 个 PR 一并打给所有渠道。官方的完整整理版 changelog，留给了 v1.2.0。

### 一、为什么是「补丁版」而不是「整理版」

Hermes Agent v1.1.1 于 2026 年 12 月 24 日发布（UTC 20:49，北京时间已是 12 月 25 日凌晨 04:49）。官方正文第一段就把它定性为 patch release，用一句话交代了全部来龙去脉：修手机端登录、卷起 45 个 PR、整理版等 v1.2.0。

最能说明「补丁」二字分量的，是它的 tag 指向的 commit `4f19896848cf`——恰好就是手机登录修复 PR #175946 的合并提交本身。从 git 的角度看，这个版本基本就是「那一个修复提交」。对照 v1.1.0 的「The Marquee Release」：那一版正文是 103,319 字符的完整 curated notes，而 v1.1.1 正文只有 3,661 字符，体量差了近 30 倍。官方在正文里明说「Full curated notes for this window ship with v1.2.0」——也就是说，这 45 个 PR 里大部分连一句人话的 changelog 都还没写，先把补丁推出去，再回头整理。

### 二、手机端登录：一条 header 修好整个客户端

根因要从 v1.1.0 说起。那一次（PR #172663）在 `POST /auth/native/token` 和 `POST /auth/native/refresh` 的 JSON body 里新增了一个 `login_id` 字段。问题是，已发布的手机客户端会拒绝不认识的 key：Android 直接登录失败，iOS 则是在首个 access token 过期后被卡住。

修法很克制（#175946）：`login_id` 不再写进 body，改成通过响应头 `X-Hermes-Login-Id` 返回；body 恢复成 v1.0.8 时的样子，这样已装机的 app 只要网关一升级就恢复正常，**不需要发新版 app**。同时，为了让 v1.1.0 的桌面端继续工作，服务端会识别出它仍从 body 里找 id（凭 `X-Hermes-Session-Token: null` 或 httpx 默认 User-Agent 判断），单独给它保留一份 body 副本。改动分散在几处：`dashboard_auth/routes.py` 负责返回 header 并只为 v1.1.0 客户端保留 body；登录流程记住「这个客户端读 body」，回滚后 v1.1.0 仍能读 records 文件；网关连接与 Electron 各端点先读 header 再读 body，刷新返回里没有 id 就保留已存的；测试直接驱动真实的 token、refresh、logout 路由。

> **受影响人群**：任何用已发布的 Hermes Mobile 客户端连 v1.1.0 网关的人——Android 登录直接失败，iOS 在首个 token 过期后卡住。**处理办法**：把网关升到 v1.1.1，已安装的手机 app 无需升级即可恢复。

> **已知 edge case**：一个在本次更新前已登录的网关到网关连接，如果中间代理替换了它的 User-Agent，会在下次刷新时丢掉存储的 login id。它自己的访问不受影响；但如果桌面端因此再让你重新登录，或某次登出没送达远端网关，把那条连接重新登录一次即可。

PR 里的端到端实测覆盖了五类客户端，结果如下：

| 客户端 | 结果 |
|---|---|
| Released iOS（1.0.0，模拟器） | v1.1.0 上登录后 token 过期卡住；同一网关重启为修复版后无需重登即恢复并送达滞留消息 |
| Released Android（1.0.0，模拟器） | 登录、聊天、刷新、重启、登出全通过 |
| Desktop v1.1.0（网关升级） | 刷新、断网、重启后登录保持 |
| Desktop v1.0.8 | 保持登录，登出仍仅本地 |
| 修复版 Desktop（代理丢弃未知响应头） | 保持登录并完整登出 |

这轮修复有完整的社区接力：@Felskiiz 写了第一个修复并在 iPhone 上确认，@mjharavind、@Bounty13、@Oxyaxion、@whyyagswhy 分别负责报告、追踪与 review。PR 里也如实标注了边界：没有在真机上跑过，也没有测过 live Nous 登录；网关重启那几秒 refresh 会短暂返回 503，普通 v1.1.0 重启也一样。

### 三、45 个 PR 里，值得拎出来的七件事

先说窗口有多大。官方在「About this release」里给出的数字，我逐一用 GitHub API 复算，四项完全一致：

| 指标 | 官方值 | 独立复算 |
|---|---|---|
| non-merge commits | 275 个 | ✅ 完全一致（275 个 commit 全为单 parent） |
| changed files | 604 个 | ✅ 完全一致（diff 计数） |
| 新增 / 删除行 | +46,447 / −4,354 | ✅ 完全一致（逐 hunk 统计） |
| merged PRs | 45 个 | ✅ 可还原（发布区间内合入数） |
| closed issues | 30 个 | ⚠️ 按时间窗实搜是 31 个，差 1 可解释 |

「45 个 PR」这个口径值得说清楚：它不是「v1.1.0..v1.1.1 提交祖先里的全部 PR」——那其实是 52 个。多出的 7 个是在 v1.1.0 tag 已打、但 release 还没发布的那 90 分钟里合入的，官方只算了发布区间内合入的 45 个。30 个 closed issues 也一样有个小尾巴：按时间窗实搜是 31 个，多出的 #174470 关闭于 2026-12-24T20:11:15Z，推断是官方统计时用了更早的一次快照。

这 45 个里，官方点名的七件事都对应到了具体 PR：

| 亮点 | PR | 一句话 |
|---|---|---|
| 大 subagent fan-out 排队 + 花费上限 | #171421 | 9 个任务不再因只能跑 2 个而被拒，剩下的排队、有空位再启 |
| 选浏览器与 profile | #175052 | 选哪个浏览器、哪个 profile 的登录态，含已存密码 |
| 音视频跨轮保留 | #175783 + #175750 | 追问附件视频/音频不再丢；能看视频的模型拿到真视频而非 32 帧 |
| prompt-cache miss 归因 | #170220 | `/context` 与 Desktop 的 cache pill 会解释为什么 miss |
| 按机器筛群聊 agent | #175433 | 建群聊时按机器筛选，右键改群聊名/设置 |
| 文件预览查找与全选 | #175857 + #175850 | Cmd/Ctrl+F、Cmd/Ctrl+A 只作用于预览正文 |
| Linux AppImage 回滚保护 | #174208 | 替换失败时恢复上一个 AppImage，激活不兼容即拒 |

这几件里最值得单拎的是 #171421：一次 delegate 调用被包装成一个滚动窗口——最多 `max_concurrent_children` 个 subagent 同时跑，跑完一个再放一个；外加一个花费上限 `max_cost_usd_per_call`，一旦已完成的 subagent 累计估费触顶，排队中的任务就返回 `cancelled`、不再启动。注意「滚动队列 + 花费上限」这套措辞出自该 PR 的代码与 `delegation.md` 文档，正文里其实只写了「更大的批次总体可能花更多」。

其余几件各有用处。选浏览器与 profile（#175052）：Hermes 以前只能用系统默认浏览器，profile 只能写在 config.yaml，现在 Settings → Browser 列出已装浏览器和各自 profile，agent 用谁的登录态（含已存密码）你说了算，选不了的选择会被拒绝并说明原因、绝不回退到别的身份。音视频跨轮保留（#175783 + #175750）：以前附个视频、问完第一句再追问，模型手里已经没这个视频了，只剩文本占位、常常胡编；现在最新的视频/音频会在每次追问时重发，`--resume` 和网关重启后也有效，只要 Hermes 还留着副本（约 24 小时），配套让能看视频的模型（Gemini、Qwen、MiMo、GLM 等）拿到带声音的真视频而非最多 32 帧的抽帧。prompt-cache miss 归因（#170220）：以前 miss 只告诉你缓存冷还是热，现在 `/context` 与 Desktop cache pill 会说出 miss 之前改了什么，并区分「意料中的 miss」和「意外」，意外还带 confidence。Linux AppImage 回滚保护（#174208）：替换后的 AppImage 若启动失败或被拒，`RelaunchingAppImageUpdater` 会把上一个恢复回来（约 60 秒的有界 supervisor 守护），更早的 D7b 状态兼容闸门也会在任何 swap、teardown、symlink 切换前先拒绝，保住现有安装不动。

### 四、怎么更新到 v1.1.1

四种渠道，官方给的路径很直接：

| 渠道 | 做法 |
|---|---|
| CLI | `hermes update`，或重新跑安装器 |
| Docker / Hermes Cloud | 拉 `nousresearch/hermes-agent:stable`（或 `:latest`）并重建容器 |
| Desktop | 用应用内更新器，或下载 release 里的构建 |
| Microsoft Store | 由 Store 自动更新 |

### 结尾：看点不在修 bug，在节奏与取舍

v1.1.1 真正的信息量，不在「手机登录修好了」这条修复本身，而在于它暴露出的两件事。一是节奏：一天多的时间，275 个 commit、604 个文件、+46,447 行新增，45 个 PR 滚滚合入——这正是官方敢于让补丁版「先推再说」的底气。二是取舍：官方明确把「完整整理」留到 v1.2.0，宁可先发一个 3,661 字符的补丁说明，也不愿意为了写 changelog 耽误推送。等到 v1.2.0 落地，这 45 个 PR 才真正有了人话的解释。

顺带一提：写本文时 v1.1.2 已经出来了——它同样是 patch，正文写着「卷起自 v1.1.1 以来合入的 343 个 PR」，整理版依旧挂在 v1.2.0 上。本机 `hermes --version` 显示 `Hermes Agent v1.1.1 · stable`，MSIX 构建号 `2026.8587.2368.0`，正是 release 里 Windows Universal 的那个包名。
