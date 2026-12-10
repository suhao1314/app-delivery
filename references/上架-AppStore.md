# 上架 Apple App Store

来源均为 2026-12-10 打开的官方页面，除非另注。提交前以当次官方页和 App Store Connect 为准。

| 项 | 内容 | 来源 |
|---|---|---|
| 开发者账号 | 中国大陆通过 Apple Developer App 注册，官方列示 **688 元/年**（99 美元），自动续订；个人或组织都可。个人账号的开发者名称显示法定姓名。**组织账号必须提供法人实体的 D-U-N-S 编号**（见下节） | [成为会员](https://developer.apple.com/cn/programs/enroll/)；688 元以购买页为准 |
| SDK 要求 | 2026-04-28 起必须用 Xcode 26 + iOS 26 SDK 构建 | [官方](https://developer.apple.com/support/upcoming-requirements/requirement-20260428a) |
| 中国大陆上架 | 必须有 **App 备案号**，App Store Connect 填的名称和备案一致；游戏要版号；AI 生成合成功能要大模型/算法备案 | [中国大陆合规信息](https://developer.apple.com/cn/help/app-store-connect/manage-compliance-information/view-china-mainland-compliance-information/)、IT之家 2023-09 报道 |
| 登录 4.8 | 第三方登录建主账号时，要同时提供 Sign in with Apple 这类隐私友好的登录方式；只用自家账号不需要 | [审核指南](https://developer.apple.com/app-store/review/guidelines/) |
| 注销 5.1.1(v) | 能创建账号就必须能在 App 内发起注销 | [官方](https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion/) |
| 隐私 | 隐私清单、第三方 SDK 签名、App Store 隐私标签如实填写 | 见[隐私合规与SDK](隐私合规与SDK.md) |
| 内购 3.1.1 | 课程、会员、虚拟服务等数字内容走 App 内购买 | [审核指南](https://developer.apple.com/app-store/review/guidelines/) |
| 佣金率（中国内地，2026-03-15 起） | **标准 25%**（原 30%）；**App Store Small Business Program、Mini Apps Partner Program 符合条件的 IAP、以及满一年后的自动续费订阅：12%**（原 15%） | [苹果新闻 2026-03-13](https://developer.apple.com/cn/news/?id=dadukodv) |
| 佣金率（其他市场参考） | 小企业计划页仍写付费 App / IAP **15%**（上一日历年总收入 ≤100 万美元及新开发者可申请）；未参加小企业计划时其他市场常见标准抽成为 30%，订阅满一年后常见 15%——**以所在店面当次协议与财务报告为准** | [Small Business Program](https://developer.apple.com/app-store/small-business-program/)、[中文页](https://developer.apple.com/cn/app-store/small-business-program/) |
| 不下载代码 2.5.2 | 不能下载、安装或执行引入或改变 App 功能的代码；JS 热更新只能用于不改变功能的内容，默认不用 | [审核指南](https://developer.apple.com/app-store/review/guidelines/)；边界见[签名证书与构建](签名证书与构建.md) |
| 测试 | TestFlight：内部测试者最多 100 人，外部最多 10,000 人，外部可能需审核，单个构建最长可测 90 天 | [TestFlight overview](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/) |
| 审核时长 | 官方目标：至少 50% 的提交 24 小时内、90% 的提交 48 小时内审完——是目标不是承诺；紧急才可请求加急。有开发者在 X 上抱怨等了一个多月（个例，来源主张） | [Request an expedited review](https://developer.apple.com/help/app-review/after-submitting-for-review/request-expedited-review/) |

审核指南 2026-10-16 版有更新：AI 内容生成类 App 纳入 1.2「用户生成内容」管理（要有举报、屏蔽、内容过滤）。

## 组织账号与 D-U-N-S

来源：[D-U-N-S 编号](https://developer.apple.com/cn/help/account/membership/D-U-N-S/)（2026-12-10 打开）。

1. D-U-N-S 是邓白氏（Dun & Bradstreet）维护的九位企业识别码。加入 Apple Developer Program / Enterprise Program 时，Apple 用它核验组织身份。
2. **公司和教育机构必须提供为其法人实体注册的 D-U-N-S**；政府组织可选；**个人身份注册不需要**。不接受 DBA、虚构公司、商号、分公司以组织身份注册。
3. 注册前先在 Apple 流程里查找组织是否已有编号；没有则向 D&B 提交信息免费申请。可能被要求提供业务类型、员工人数、企业注册文件。
4. 申请后最多约 **5 个工作日**收到编号；加急不会缩短。收到后 D&B 还需最多约 **2 个工作日**把信息同步给 Apple，同步后才能以组织身份注册。
5. 若提示「贵组织不是法人实体」：可能是独资企业等状态，或法律状态未验证——独资企业/一人公司应按**个人**注册；若认为应是法人实体，准备完整企业注册文件联系 D&B 更正。
6. 中国大陆组织注册还可走 Apple Developer App 流程【[使用 App 注册](https://developer.apple.com/cn/help/account/membership/enrolling-in-the-app/)】。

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

逐项门禁（审核员可达、隐私一致、内购与外链、完整性、UGC、第三方、主体）和驳回处理流程见[提审门禁与驳回处理](提审门禁与驳回处理.md)；证书与签名见[签名证书与构建](签名证书与构建.md)。

- [ ] Xcode 26 / iOS 26 SDK 构建
- [ ] 备案号、名称一致（中国大陆）
- [ ] 图标（可用 Icon Composer 做分层图标）、截图、描述、关键词、隐私政策网址、支持网址
- [ ] 隐私标签、隐私清单
- [ ] 审核测试账号和操作说明
- [ ] 注销入口、Sign in with Apple（如需要）
- [ ] 内购商品配置完整、审核员可见、有恢复购买入口（如需要）
- [ ] Notes for Review 写清所有新功能（2.3.1(a)）
- [ ] 演示账号可登录、后端已开启（2.1(a)）
- [ ] 驳回时把原文逐条记下，逐条回复和修改
