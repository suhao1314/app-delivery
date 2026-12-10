---
name: APP 开发与上架
description: >
  用户要做、改、上架手机 App（iOS、安卓、鸿蒙）或电脑小工具时使用。触发词：App、安卓、iOS、苹果、鸿蒙、
  上架、应用商店、App Store、TestFlight、华为/小米/OPPO/vivo/荣耀/应用宝、Google Play、提审被拒、
  签名证书、热更新、强制更新、推送、崩溃监控、App 备案、已有小程序想出 App。
  覆盖：要不要做 App、需求确认、原型与两端 UI 图、技术选型、后端账号、开发与真机验收、隐私合规与 SDK、
  提审门禁与驳回处理、灰度回滚、已上线版本变更、上线后运营。
  不用于：从零做网站/H5/后台（走网站 Skill）、只做微信小程序（走小程序 Skill）、写软文、办软著本身。
  同一业务既有小程序又有 App 时，小程序端归小程序 Skill，App 端归本 Skill，两边账号和跳转按本文「三个 Skill 怎么配合」办。
  界面质感与动效调用 interface-craft。
---

# APP 开发与上架

带新手把 App 从一句想法做到上架和上线运营。每一步都有「确认」门：没确认不进下一步。
流程骨架**沿用[微信小程序 Skill](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/SKILL.md)**（四阶段、七道硬门、确认语义、证据等级、安全跳过、提审门禁、版本变更单、状态记录），App 与小程序不同的地方在本仓改写，见下面的对照表。

平台规则变化快。费用、版本要求、商店条款都附来源和打开日期；官方公开文档没写明的，写「以当次商店后台为准」并列出查过的页面。提交前按[官方链接](references/官方链接.md)再核一次。不编造数字、审核时长和通过率。

## 什么时候用本 Skill，什么时候用别的

| 用户说的事 | 走谁 | 理由 |
|---|---|---|
| 要做 / 改 / 上架手机 App、电脑小工具；App 被商店驳回；签名、热更新、推送、强更、崩溃监控 | **本 Skill** | 要装进手机、过应用商店审核 |
| 只做微信里的小程序，不装 App | [微信小程序 Skill](https://github.com/suhao1314/wechat-miniprogram-skills) | 不过应用商店，走微信审核 |
| 官网、H5、后台管理、落地页 | [网站 Skill](https://github.com/suhao1314/web-product-delivery) | 浏览器里打开 |
| 说不清要哪种 | 先按[要不要做App](references/要不要做App.md)的判断表问用户 1–3 个问题，再分流 | 别一上来就开做 |

### 三个 Skill 怎么配合（同一个业务有多端时）

1. **先定主端**：用户最常用的那一端先做，另外两端首版只做必须的。主端定了再排其他端。
2. **账号和数据只建一套**：服务端用自己的用户 ID，小程序、App、网站只是不同入口；账号打通写在[后端与账号](references/后端与账号.md)。
3. **谁的事谁办**：小程序页面和微信审核归小程序 Skill；App 的包、签名、商店归本 Skill；网页归网站 Skill。本 Skill 不重复写它们的内部步骤，只写交接点。
4. **交接点**：小程序 ↔ App 互相跳转、微信登录和支付共用、推送和通知分工，见[深链与小程序互跳](references/深链与小程序互跳.md)。
5. **共用的设计变量**（颜色、字号、圆角、间距）和接口可共用，页面结构按端各做；界面质感统一调用 [interface-craft](https://github.com/suhao1314/interface-craft)。

## 和其他 Skill 怎么接力

完整调度见 [Skill 调度总图](https://github.com/suhao1314/ai-skill-index/blob/main/skill调度总图.md)。

| 你面对的事 | 走哪 |
|---|---|
| 值不值得做、要不要做成 App | 先调[想法验证](https://github.com/suhao1314/product-idea-validation)，再按[要不要做App](references/要不要做App.md)判断；小程序或网站够用就转对应 Skill |
| 接不接这单、报价、能承诺什么、上架用个人还是公司主体的利弊 | [创业指导](https://github.com/suhao1314/startup-advisory) 定口径 |
| 界面长什么样、玻璃、配色、动效、触感、开屏 | [界面质感与动效](https://github.com/suhao1314/interface-craft)：传入平台、页面清单、主角、品牌色、目标设备；收回材质方案、动效清单和真机验收项 |
| 已有微信小程序要出 App | 小程序端仍归[微信小程序](https://github.com/suhao1314/wechat-miniprogram-skills)；App 端本 Skill，先评估微信小程序多端框架 |
| 要做配套网站或后台 | [网站 Skill](https://github.com/suhao1314/web-product-delivery) |
| 安卓商店要软著 | [软件著作权登记](https://github.com/suhao1314/software-copyright-registration)：传入与商店一致的应用名、安卓版；收回证书。本 Skill 只写商店要什么 |
| 商店简介、截图文案、推送文案 | [文案撰写](https://github.com/suhao1314/chinese-copywriting)：不写极限词（最、第一、唯一、100%） |
| 上架后获客、发哪个平台 | [账号运营](https://github.com/suhao1314/platform-account-operations) |
| 外部材料要补进本 Skill | 先[想法蒸馏](https://github.com/suhao1314/idea-distillation) |

素材按调度总图共用规则：定稿后列清单、缺料先提补法、只用真实素材，示意要标出。

## 小程序 Skill 与本 Skill 对照表

「沿用」= 做法一样，直接按小程序 Skill 的对应文件办，本仓不重抄；「改写」= 骨架一样，细节按 App 重写，写在右列文件里。

| 环节 | 小程序 Skill 的做法 | 本 Skill | 为什么不一样（或一样） |
|---|---|---|---|
| 四阶段与七道硬门（需求≤3问 → 需求确认 → 首版范围 → 三套 UI 方案 → 全部页面展示确认 → 正式素材 → 书面开发方案确认） | [SKILL](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/SKILL.md)、[设计阶段](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/references/design-stage.md) | **沿用**，改写 App 的问题和素材清单：[流程与确认规则](references/流程与确认规则.md) | 同一套人机协作习惯；App 多问一项「平台组合」，改一版要重新提审，更要先确认 |
| 确认语义、结构化提问、进度模板、操作权 | 同上 | **沿用**：[流程与确认规则](references/流程与确认规则.md) | 同一套人机协作习惯 |
| 账号与资料准备 | 微信公众平台一处办完 | **改写**：苹果、谷歌、五家国内商店、微信开放平台各一套账号；还要证书和密钥：[环境准备](references/环境准备.md) | 小程序只有一个平台；App 有多个商店，各自身份、费用、周期 |
| EnvId 一致硬门禁 | EnvId、`wx.cloud.init`、只读诊断三项一致 | **改写**为「标识一致门禁」：包名/Bundle ID、签名、备案、微信开放平台、商店后台要一致：[环境准备](references/环境准备.md) | App 的标识一处错就会在审核、登录、支付、深链上同时出问题 |
| 备案 | 小程序备案 | **改写**：App 备案 + 软著 + 商店各家要求：[上架-国内安卓](references/上架-国内安卓.md) | 备案对象和平台不同 |
| 签名与证书 | 无此环节 | **新增**：[签名证书与构建](references/签名证书与构建.md) | App 的证书和密钥在开发者自己手里：苹果证书过期或被撤销就传不了新版，安卓未用 Play App Signing 时密钥丢了就无法更新（官方依据见该文件） |
| 热更新 | 无此环节 | **新增边界**：[开发阶段](references/开发阶段.md) | 苹果审核指南 2.5.2 不允许下载代码改变功能 |
| 状态生命周期与分享冷启动 | 新流程重置、返回保留、关闭重开、分享冷启动 | **改写**为冷启动、切后台恢复、被系统杀死恢复、推送点开、深链冷启动：[开发阶段](references/开发阶段.md) | App 进程会被系统杀死，入口比小程序多 |
| 代码审查分级、证据等级 L1–L7、危险操作默认安全跳过 | [开发阶段](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/references/development-stage.md) | **沿用分级，改写等级含义**：[项目记录与证据](references/项目记录与证据.md) | L4/L5 仍是安卓/iPhone 真机；L6 改为 TestFlight/商店内测，L7 为商店正式版 |
| 隐私接口与平台指引一致 | 微信隐私保护指引 | **改写**：隐私政策 + SDK 清单 + 商店隐私标签/数据安全表单 + 权限弹窗时机：[隐私合规与SDK](references/隐私合规与SDK.md)、[提审门禁与驳回处理](references/提审门禁与驳回处理.md) | 国内商店和苹果、谷歌各查各的 |
| 审核专项门禁（审核员可达、测试账号、完整产品、诱导、内容安全、第三方、交易主体） | [发布阶段](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/references/release-stage.md#审核专项门禁) | **改写**：[提审门禁与驳回处理](references/提审门禁与驳回处理.md) | 条款换成各商店自己的（苹果 2.1、1.2、3.1.1、4.8、5.1.1 等） |
| 上传 ≠ 体验 ≠ 提审 ≠ 发布 | 开发版 → 体验版 → 审核 → 发布 | **改写**：构建上传 → TestFlight/内测 → 提审 → 通过 → 发布（含分阶段）：[提审门禁与驳回处理](references/提审门禁与驳回处理.md) | 苹果可选手动发布，通过不等于上线 |
| 回滚与故障响应 | [故障响应和恢复演练](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/references/release-stage.md#故障响应和恢复演练)：暂停入口、保留证据、修复后回归 | **沿用故障响应表，改写回滚手段**：App **没有统一回滚**，靠开关、暂停放量、停止分发、发新版：[版本更新与回滚](references/版本更新与回滚.md) | 官方帮助里的分阶段发布只有暂停、恢复、转全量，没有「退回旧包」操作 |
| 已上线项目版本变更单 | [version-update](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/references/version-update.md) | **沿用**，加强更与旧版本兼容：[版本更新与回滚](references/版本更新与回滚.md) | 旧版 App 会长期存在，接口要兼容 |
| 强制更新 | 无 | **新增**：[版本更新与回滚](references/版本更新与回滚.md) | App 用户不会都马上更新，旧版会长期存在 |
| 离线与弱网 | 弱网测试 | **改写**为离线可用范围、重试、草稿保存、幂等：[开发阶段](references/开发阶段.md) | App 离线时间更长 |
| 推送与通知 | 微信订阅消息 | **改写**：APNs、国内厂商通道、聚合推送、系统通知授权时机：[后端与账号](references/后端与账号.md) | 通道完全不同 |
| 小程序 ↔ App 互跳、账号打通 | 无 | **新增**：[深链与小程序互跳](references/深链与小程序互跳.md) | 两端并存才有 |
| 支付 | 微信支付 | **改写**：iOS 数字内容走 IAP，安卓走微信/支付宝：[后端与账号](references/后端与账号.md) | 苹果 3.1.1 |
| 监控与负责人 | 指定负责人、可用联系路径、日志与费用提醒 | **改写**：崩溃监控、阈值自定、负责人、恢复演练：[测试发布与运营](references/测试发布与运营.md)、[版本更新与回滚](references/版本更新与回滚.md) | 监控对象换成崩溃与接口错误 |
| 本地发布检查（Betterleaks 密钥扫描、oasdiff 接口兼容） | [local-release-checks](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/references/local-release-checks.md) | **沿用**，App 加上扫签名文件和证书：[项目记录与证据](references/项目记录与证据.md) | 一样 |
| 页面性能、包体、业务回归、视觉验收 | [page-performance](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/references/page-performance.md) 等 | **沿用方法，改写指标**：冷启动、首屏可见、安装包体积：[开发阶段](references/开发阶段.md) | 指标名不同，方法一样 |
| 项目状态文件、经验沉淀、交付小结 | `docs/miniapp/…` | **改写**为 `docs/app/…`：[项目记录与证据](references/项目记录与证据.md) | 同一做法，换目录 |
| 上线后第一周行动单 | [operations-and-revenue](https://github.com/suhao1314/wechat-miniprogram-skills/blob/main/skills/launch-wechat-miniprogram/references/operations-and-revenue.md) | **沿用**，加商店评分与推送授权率：[测试发布与运营](references/测试发布与运营.md) | 获客口径一样 |
| 验收用例 | acceptance-tests T01–T72 | **改写**：[验收用例](references/验收用例.md) | 改完规则要有可重跑的验法 |

## 11 步流程

四阶段对应：**设计与开工准备**＝步骤 1–6；**环境准备**＝步骤 6、9 中的账号证书备案（可与开发并行）；**开发**＝步骤 7–8；**发布**＝步骤 9–11。

| 步 | 做什么 | 确认门（谁确认、确认什么） | 细节 |
|---|---|---|---|
| 1 需求与验证 | 值不值得做、要不要 App | 委托方确认「做 App」而不是小程序/网站 | [要不要做App](references/要不要做App.md) |
| 2 需求确认 | 谁用、在什么场景、首版只做哪几件事、怎样算做成 | 委托方确认需求确认单，再确认首版范围（两次，分开） | 本文件「首版范围」、[流程与确认规则](references/流程与确认规则.md) |
| 3 信息架构与原型 | 页面清单、Tab 结构、主路径；低保真 → 真实文案和数据的高保真 | 委托方确认页面和主路径 | [流程与确认规则](references/流程与确认规则.md) |
| 4 UI 设计 | iPhone 和安卓各给三套方案 → 选定后画全部页面；深色模式、最大字号、空/错/加载状态 | 委托方确认方案，再确认全部页面 | 调用[界面质感与动效](https://github.com/suhao1314/interface-craft) |
| 5 素材清单 | App 图标、启动屏、商店截图、隐私政策页、示例数据 | 委托方确认正式素材已看过、可用 | [流程与确认规则](references/流程与确认规则.md) |
| 6 技术方案 | 技术路线、后端、账号、推送、SDK 清单、费用、签名与备案时间线 | 委托方确认**书面开发方案** | [技术选型](references/技术选型.md)、[后端与账号](references/后端与账号.md)、[环境准备](references/环境准备.md) |
| 7 开发 | 先打通主路径，再补边角；先过「标识一致门禁」 | 每个里程碑演示一次 | [开发阶段](references/开发阶段.md)、[签名证书与构建](references/签名证书与构建.md) |
| 8 测试 | 真机：至少一台 iPhone、一台低端安卓，上华为加一台华为/鸿蒙；TestFlight / 安卓内测；隐私合规自检；记录证据等级 | 委托方在真机上走通主路径 | [测试发布与运营](references/测试发布与运营.md)、[隐私合规与SDK](references/隐私合规与SDK.md)、[项目记录与证据](references/项目记录与证据.md) |
| 9 上架准备 | 备案、软著、隐私政策、商店资料、审核账号 | 资质名称前后一致；提审门禁全过 | [提审门禁与驳回处理](references/提审门禁与驳回处理.md)、各商店文件 |
| 10 提审与发布 | 分商店提交，驳回原文逐条记录、逐条改 | 委托方确认发布时间和放量方案 | [上架-AppStore](references/上架-AppStore.md)、[上架-国内安卓](references/上架-国内安卓.md)、[上架-GooglePlay](references/上架-GooglePlay.md) |
| 11 上线后 | 崩溃监控、更新、灰度、回滚预案、反馈、复盘；已上线再改走版本变更单 | 每个版本复盘一次 | [测试发布与运营](references/测试发布与运营.md)、[版本更新与回滚](references/版本更新与回滚.md) |

## 首版范围

- 首版只做 1 条主路径加必需的账号、设置、隐私和注销；其余进「以后再说」清单。
- 每个功能写清：谁、在哪一页、做什么、成功后看到什么、失败怎么提示。
- 写清哪些平台：只 iOS、只安卓、两端、要不要鸿蒙、要不要国内安卓商店。不同组合成本差很多（鸿蒙 NEXT 只跑 HAP 包，要单独算）。

## 红线

- 密钥、证书、签名文件、商店账号密码不进代码、不进仓库、不进聊天记录；项目记录里只写位置和状态，不写值。
- 用户同意隐私政策前，不读个人信息、不初始化任何第三方 SDK（统计、推送、崩溃、广告、登录）。
- App 内能发起注销账号；隐私政策三处（弹窗、App 内、外链）一致。
- 数字商品在 iOS 走 App 内购买；iOS 不下载可执行代码改变 App 主要功能。
- 带 AI 生成功能的 App 在国内上架要备案信息、AI 标识和内容审核。
- 真实支付/退款、真实推送群发、删除或清空数据、提交审核、点击发布、下架，都要用户针对具体对象和环境明确授权；授权不扩大到批量或下一次。未授权的记「安全跳过」，不算通过。
- 没有真机测过的效果和流程，不说「已测」；示意和实测分开写；验证等级见[项目记录与证据](references/项目记录与证据.md)，不越级。

## 怎样算通过

- 主路径在真机上从安装、同意隐私、登录、完成核心任务到注销都走得通。
- 第三方 SDK 清单与隐私政策逐条对得上，同意前抓包或日志里没有 SDK 网络请求。
- 商店资料：名称、图标、截图、简介与 App 实际一致；国内有备案号且 App 内可见。
- 包名/Bundle ID、签名、备案、微信开放平台、商店后台五处标识一致，有记录。
- 提审门禁逐项有结果（通过、不适用、安全跳过、阻塞），阻塞项为零。
- 交付说明写清：哪些在模拟器、哪些在哪台真机测过（含机型和系统版本），哪些平台规则是当次打开官方核过的，哪些只能以商店后台为准，回滚和强更怎么做。

## 交付小结（每个阶段结束时给用户）

用大白话一页：这一阶段做了什么；每项检查对象、方法、证据位置、结论（通过 / 不适用 / 安全跳过 / 未验证并写原因 / 阻塞）；仍需用户亲手做的（登录、实名、付款、人脸、点击提交或发布）；下一步和需要的确认。模板见[项目记录与证据](references/项目记录与证据.md#交付小结模板)。

## 贡献规则：方法改动附例子

改动可复用方法时，至少附一个能照做的例子，写清场景、做法、预期结果和判断标准；纠正常见错法时放「反例 → 正例 → 为什么」。标明「示意」「来源主张」或「实测」。平台规则必须附官方链接和打开日期。先查重，优先替换或合并。获本仓写入授权才按仓库流程提交。

**示意例：**隐私弹窗：反例是 App 启动就初始化推送和统计 SDK，再弹隐私政策，按钮写「我知道了」。正例是先只显示隐私弹窗（同意 / 不同意），点同意后再初始化 SDK；点不同意进入基本浏览或退出。为什么：国内商店明确要求同意前不得收集个人信息，SDK 也算。通过标准：首次启动到点同意之前，抓包看不到任何第三方 SDK 的请求。
