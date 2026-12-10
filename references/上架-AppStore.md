# 上架 Apple App Store

来源均为 2026-12-10 打开的官方页面，除非另注。提交前以当次官方页和 App Store Connect 为准。

| 项 | 内容 | 来源 |
|---|---|---|
| 开发者账号 | 中国大陆通过 Apple Developer App 注册，官方列示 **688 元/年**（99 美元），自动续订；个人或组织都可。组织需要 D-U-N-S 编码（待核当次流程）；个人账号的开发者名称显示法定姓名 | [成为会员](https://developer.apple.com/cn/programs/enroll/)；688 元为官方帮助页口径的二手整理，以购买页为准 |
| SDK 要求 | 2026-04-28 起必须用 Xcode 26 + iOS 26 SDK 构建 | [官方](https://developer.apple.com/support/upcoming-requirements/requirement-20260428a) |
| 中国大陆上架 | 必须有 **App 备案号**，App Store Connect 填的名称和备案一致；游戏要版号；AI 生成合成功能要大模型/算法备案 | [中国大陆合规信息](https://developer.apple.com/cn/help/app-store-connect/manage-compliance-information/view-china-mainland-compliance-information/)、IT之家 2023-09 报道 |
| 登录 4.8 | 第三方登录建主账号时，要同时提供 Sign in with Apple 这类隐私友好的登录方式；只用自家账号不需要 | [审核指南](https://developer.apple.com/app-store/review/guidelines/) |
| 注销 5.1.1(v) | 能创建账号就必须能在 App 内发起注销 | [官方](https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion/) |
| 隐私 | 隐私清单、第三方 SDK 签名、App Store 隐私标签如实填写 | 见[隐私合规与SDK](隐私合规与SDK.md) |
| 内购 3.1.1 | 课程、会员、虚拟服务等数字内容走 App 内购买；分成比例按当次官方页核（待核，不写数字） | [审核指南](https://developer.apple.com/app-store/review/guidelines/)、[小企业计划](https://developer.apple.com/app-store/small-business-program/) |
| 不下载代码 2.5.2 | 不能下载可执行代码改变 App 功能；JS 热更新有审核风险，默认不用 | 审核指南 |
| 测试 | TestFlight 内测、外测 | 官方 |
| 审核时长 | 官方未承诺固定时长；有开发者在 X 上抱怨等了一个多月（个例，来源主张） | — |

审核指南 2026-10-16 版有更新：AI 内容生成类 App 纳入 1.2「用户生成内容」管理（要有举报、屏蔽、内容过滤）。

## 常见被拒（对着改）

| 条款 | 被拒原因 | 怎么避免 |
|---|---|---|
| 2.1 完整性 | 崩溃、占位内容、审核账号用不了 | 提审前真机走完主路径；审核备注里给可用的测试账号和步骤 |
| 2.3 元数据 | 截图、描述和实际不符 | 截图用真实界面 |
| 4.2 最低功能 | 只是套网站、链接合集 | 要有 App 才有的价值：离线、推送、小组件、相机等 |
| 4.2.6 | 模板或生成器做出来的 App | 有自己的功能和内容 |
| 4.3 重复 | 同质化品类饱和、同一开发者多个相似 App | 讲清差异；不批量上相似 App |
| 4.8 | 只有微信登录 | 加 Sign in with Apple |
| 5.1.1(v) | 没有注销 | 设置页加注销 |
| 5.1.2 | 数据使用说明不清 | 隐私标签与实际一致 |
| 3.1.1 | 数字内容用外部支付 | 走 IAP |

## 提审清单

- [ ] Xcode 26 / iOS 26 SDK 构建
- [ ] 备案号、名称一致（中国大陆）
- [ ] 图标（可用 Icon Composer 做分层图标）、截图、描述、关键词、隐私政策网址、支持网址
- [ ] 隐私标签、隐私清单
- [ ] 审核测试账号和操作说明
- [ ] 注销入口、Sign in with Apple（如需要）
- [ ] 内购商品配置（如需要）
- [ ] 驳回时把原文逐条记下，逐条回复和修改
