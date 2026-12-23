# Codex Plus 升级 Pro 是补差价还是全付款？Plus 钱白花了吗？

> **[okai66.com｜已在该商家下单？查询订单状态](https://okai66.com/order?utm_source=dsom-w-membership-handbook&utm_medium=referral&utm_campaign=codex-upgrade&utm_content=order_lookup)**
>
> 第三方查单入口，非 OpenAI 官方。仅限在 OKAI66 下单的用户。

**不是一律补差价，也不一定要再付一整月。** 你用 ChatGPT 账号登录 Codex 时，升的是 ChatGPT 的 Plus → Pro。今天扣多少，看原平台确认页的当次应付；Plus 余期有没有抵扣或单独处理，要看账单明细，不能只用两个月费相减。

**原来的 Plus 钱是不是白花了？** 已经用过的那段时间买的是当时的权益。剩下的日子有没有折算才是要查的地方。尤其不要保留着 Apple 的 Plus，又在网页上新买一份 Pro。

## 编码用户升级前，先核对这两件事

1. **查 Codex 授权方式**：CLI 运行 `codex login status`（桌面端或 IDE 扩展打开个人菜单查看）。如果你当前是用 **API Key** 登录，升级 ChatGPT Pro **不会**让 API 账单并入套餐；必须切回 **Sign in with ChatGPT** 并核对登录的是同一账号（切法见 [GPT Plus 怎么用 Codex？](codex-first-task.md)）。
2. **查当前 Plus 的收款渠道**：升级必须回到原收款平台（网页 OpenAI / Apple App Store / Google Play）。如果是通过第三方商家购买的周期，官网页面无法替你折抵商家订单；先回原商家查询订单周期与规则，不要直接在官网重复下单。

## 对账案例：月中 Plus 升 Pro 100，确认页看哪 5 项？

假设小周在网页端使用 Plus，月中要用 Codex 做一次跨文件重构。下面两列演示的是**怎样读一张假设的升级确认单**，不是对某个平台的抵扣或续费日承诺。按美国月费、不含税计算：

| 核对项 | 假设确认页这样写 | 怎样处理 |
| :--- | :--- | :--- |
| **原订阅与渠道** | Plus · 网页（OpenAI） | 确认操作入口显示“升级/更改套餐”，不是另开一份新订阅 |
| **Plus 余期** | 明确列出抵扣 −$10 | 没有明确抵扣记录就不能自己减掉 $10；留意原账单是否另作调整 |
| **Pro 100 整期标价** | $100.00 / 月 | 核对币种、本地化标价及税费是否另计 |
| **当日应付** | $100 − $10 = $90 | 若页面显示应付 $100，先按 $100 做预算，查清原套餐后再确认 |
| **下次续费日** | 假设标为 1 月 16 日 | 以页面实际日期为准，不沿用旧提醒，也不默认从今天重算 |

如果升级后银行短信数字和预期有出入，先看账单发票明细里的“原价 / 折抵项 / 税费 / 汇率”，再区分是预授权还是已入账，不要因为觉得扣多了就立刻取消刚升好的套餐（取消只停下期续费，不会自动退款；需要退款须按原渠道另行申请审核）。

## Pro 100 写代码能用多久？不要猜，用 3 天自测表算

Pro 100 的共享用量按周计算，没有 Plus 共享额度的 5 小时窗口限制。模型、推理强度、任务范围和上下文不同，消耗也会变。**对写代码的人，更有用的问题是“这周剩下的额度够不够跑完这次发布？”**

决定长期留 Pro 100、买临时 credits，还是回退 Plus 前，连续记 3 天真实编码任务（每次任务前后用 `/status` 或打开 [Codex 用量页](https://chatgpt.com/codex/settings/usage) 看剩余百分比变化）：

| 日期 | 代表性编码任务 | 本地 / 云端 | 模型与速度档 | 任务前后用量变化 | 能否先降耗（减 MCP / 缩上下文） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 第 1 天（假设） | 跨 6 个文件重构并补单测 | 本地 CLI | 标准速度 | 84% → 77% | 指定相关目录，缩短日志 |
| 第 2 天 | | | | | |
| 第 3 天 | | | | | |

比如第 1 天用掉 7 个百分点，余量 77%。假设类似重构都消耗 7 个百分点且没有其他任务，重置前大约还能跑 11 轮。如果另外 2 天同类任务分别消耗 9、11 个百分点，用较高的 11 估算，按 77% 这次读数只够约 7 轮。要是计划还有 8 轮，就要给重试留出时间。不同窗口、刚跨重置点的读数不能放在一起算。

### 给编码用户的 3 条取舍建议

- **经常等短窗口重置**：如果每次等候都耽误交付，先算每周因此损失的工时，再与升档的实付差额比较。若问题是单次输入过长，单看周额度并不解决问题。
- **只是单周赶上线**：先对比“Plus + 额外购买 ChatGPT 额度（credits）”与“升级 Pro 100 用满 1 个月后取消下期续费”哪个更贴合你的真实消耗。
- **先减少无效消耗**：试着只指定要改的模块和必要测试，去掉无关日志和工具。记录在同等验收标准下是否少了重试。

另外，Pro 100 包含符合条件的 API 额度福利，但该额度**只能用于关联组织的 API 调用，不能叠加到 ChatGPT 账号登录的 Codex 套餐次数里**，详见 [写代码用 ChatGPT 订阅、Codex 还是 API？](codex-budget.md)。

## 下一步

- [GPT Plus 怎么用 Codex？从登录到跑完第一个可验证小任务](codex-first-task.md)
- [ChatGPT Plus 额度不够用，值得升 Pro 吗？用 7 天记录算一次](limit-diary.md)
- [写代码用 ChatGPT 订阅、Codex 还是 API？](codex-budget.md)
- [想停 1 个月，ChatGPT 怎么取消自动续费？](renew-or-stop.md)
- [ChatGPT 会员首月手册首页](../README.md)

---

核对日期：2026-12-24 ｜ 官方参考：[ChatGPT Pro 档位说明](https://help.openai.com/zh-hans-cn/articles/9793128-about-chatgpt-pro-tiers) · [在 ChatGPT 套餐中使用 Codex](https://help.openai.com/zh-hans-cn/articles/11369540-using-codex-with-your-chatgpt-plan) · [Codex 定价与包含用量](https://learn.chatgpt.com/docs/pricing) · [避免在 iOS、Android 与网页重复扣款](https://help.openai.com/zh-hans-cn/articles/20001043-how-do-i-avoid-being-charged-twice-if-i-subscribe-to-chatgpt-on-ios-android-and-the-web) · [如何申请 ChatGPT 订阅退款](https://help.openai.com/zh-hans-cn/articles/7232895-how-do-i-request-a-refund-for-my-chatgpt-subscription)
