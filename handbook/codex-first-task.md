# GPT Plus 怎么用 Codex？从登录到跑完第一个可验证小任务

> **[okai66.com｜查看 ChatGPT Plus / Pro 充值报价](https://okai66.com/plus-price?utm_source=dsom-w-membership-handbook&utm_medium=referral&utm_campaign=codex-first-task&utm_content=quote)**
>
> 第三方商业推广，非 OpenAI 官方。请核对服务周期，勿分享密码、验证码或登录会话。

**用 Plus 账号登录 Codex，可以先用套餐内的额度，不用去 API 平台另充 Token。** 下面用 Codex CLI 演示。选择 **Sign in with ChatGPT**，不要误选 API Key。云端任务和可用功能还取决于账号与工作空间设置。

## 一次可验证的小任务：统计示例成绩并跑通测试

不要一上来就把 Codex 放进含 `.env`、真实密钥或线上代码的仓库。先建一个纯练习目录，跑通一次可本地复现的小改动。

### 1. 安装并检查 Codex CLI

先准备好 Python 3。已有 Node.js 和 npm 的电脑可以执行 `npm install -g @openai/codex`，再运行 `codex --version` 核对。已经安装就跳过这一步。其他环境请按 [Codex CLI 官方安装说明](https://learn.chatgpt.com/docs/codex/cli) 选择适合自己系统的安装方式。

### 2. 建干净目录并用 ChatGPT Plus 登录

以下示例在 macOS、Linux 或 Windows 的 WSL 终端操作。选择一个还不存在的练习目录名，写入 3 行虚构数据：

```bash
mkdir codex-demo && cd codex-demo &&
printf "math,88\nenglish,92\nphysics,85\n" > scores.csv
codex login
```

浏览器弹出后，选择 **Sign in with ChatGPT**，登录你已经开通 Plus 的那个 ChatGPT 账号。完成授权后立刻查一次当前登录方式：

```bash
codex login status
```

确认输出指向你的 ChatGPT 订阅账号，而不是 API Key。

### 3. 发一条范围明确的任务指令

在 `codex-demo` 目录运行 `codex` 进入交互界面，发送下面这条指令：

```text
只在当前目录操作。用 Python 3 标准库读取 scores.csv，新建 summary.py 计算并打印总分和平均分（保留 2 位小数）。再新建 test_summary.py，用 unittest 验证这两个结果并运行测试。不要修改 scores.csv，不要联网或安装依赖。
```

查看它准备修改的文件和运行的命令。这个任务只需要读取 1 份 CSV、创建 2 个 Python 文件和运行本地测试；若要求访问其他目录、上传文件或安装库，先停下来检查。

### 4. 可复制：首跑验收清单

在终端执行 `python3 summary.py`，应该看到总分 **265**、平均分 **88.33**（265 ÷ 3）。再执行 `python3 -m unittest -v test_summary`，确认至少运行了 1 项测试且结果为 OK，不能只看助手回复“已完成”。

```markdown
- [ ] `codex login status` 显示为 ChatGPT 账号登录（未误用 API Key）
- [ ] 结果是 265 和 88.33，独立运行测试通过，原始的 3 行数据未改写
- [ ] 目录内没有混入密钥、账单截图、`.env` 或登录会话文件
- [ ] 在 Codex CLI 输入 `/status`（或打开官网 Codex 用量页），能看到当前剩余额度与重置时间
```

## 不小心用了 API Key 怎么办？

如果你曾在终端跑过 `codex login --with-api-key`，或在 IDE 扩展/桌面端误点了 **Use API Key**，Codex 就会改走 OpenAI Platform 的按量计费，**不会**消耗你的 Plus 套餐额度。

按这三步切回 Plus：

1. **先查状态**：CLI 运行 `codex login status`（桌面端或 IDE 扩展打开个人菜单查看当前账号/API Key 状态）。
2. **清除旧凭证并重登**：运行 `codex logout` 清掉本地保存的认证信息，再运行 `codex login`，重新选 **Sign in with ChatGPT** 完成浏览器登录。
3. **检查自启动脚本与账单**：如果你把 API Key 写进了 shell 启动脚本，排查是否还有其他工具在自动调用它；已有消耗的，登录 OpenAI Platform 账单页核对时间与金额。不要在公开群聊、工单或仓库里粘贴密钥和完整日志。

## 充了 Plus，用 Codex 还要再充 Token 吗？

| 你现在的用法 | 还要另充 Token / 买额度吗？ | 说明 |
| :--- | :--- | :--- |
| 日常上手、每周几次集中写代码 | **不需要** | 直接使用 Plus 套餐包含的共享额度（ChatGPT 与 Codex 共用），用 `/status` 或用量页看重置时间 |
| 用完 Plus 额度但赶工不想等重置 | **按需可选** | 可在符合条件的账户中额外购买 ChatGPT 额度（credits）延续使用，无需立刻改套餐；也能继续用 ChatGPT 的 Instant 文本对话 |
| 脚本明确用自己的 API Key 调用 | **走 API 计费** | 以所用 API 组织为准，按 OpenAI API 平台费率单独计费，与 Plus 套餐分开算 |

想进一步分清“个人会员、Codex 与公司 API 组织”两本账怎么对账，可以看同仓的 [写代码用 ChatGPT 订阅、Codex 还是 API？](codex-budget.md)。如果每周编码强度已经明显超出 Plus，再看下面的升级对账和自测。

## 下一步

- [Codex Plus 升级 Pro 是补差价还是全付款？Plus 钱白花了吗？](codex-upgrade.md)
- [写代码用 ChatGPT 订阅、Codex 还是 API？](codex-budget.md)
- [ChatGPT Plus 额度不够用，值得升 Pro 吗？用 7 天记录算一次](limit-diary.md)
- [ChatGPT 会员首月手册首页](../README.md)

---

核对日期：2026-12-24 ｜ 官方参考：[在 ChatGPT 套餐中使用 Codex](https://help.openai.com/zh-hans-cn/articles/11369540-using-codex-with-your-chatgpt-plan) · [Codex CLI 官方文档](https://learn.chatgpt.com/docs/codex/cli) · [Codex 认证方式说明](https://learn.chatgpt.com/docs/auth) · [Codex 定价与包含用量](https://learn.chatgpt.com/docs/pricing)
