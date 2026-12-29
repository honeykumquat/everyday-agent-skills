# bazi-trading-day-backtest · 八字交易日回测

[English](#english) · [中文](#中文)

## English

An AI assistant skill that reads your BaZi (八字) birth chart, then tests day pillars against your own trading history, instead of trusting the textbook.

**What makes it different:** your real P&L decides, not theory. Ratings are written before the open and scored afterwards, and misses are reported as plainly as hits.

### What you give it
- Birth date and time, or your four pillars
- Your full realized P&L history: a Robinhood connection, or a CSV from any broker (date, symbol, realized gain, plus price, time and side if available)

### What you get
- Win rate and total P&L for each day stem and branch
- A simple rule: favorable (有利), neutral (一般) or caution (小心)
- Ratings for about the next two weeks
- Daily, weekly, monthly and yearly reviews against a plain baseline

### Install
Pick one way.

- **Command line:** install Node.js, then run `npx skills add honeykumquat/everyday-agent-skills --skill bazi-trading-day-backtest` and pick your AI tools. When it asks for the installation scope, choose Global so it works in every folder.
- **AI apps that accept skill uploads:** on the repository's main page, choose Code > Download ZIP, unzip it, then zip the `skills/bazi-trading-day-backtest/` folder and upload that. If the zip is refused, upload only the `SKILL.md` inside.
- **Any other AI assistant:** attach `SKILL.md` to your chat and say "Follow this skill."

### Good to know
- For reflection and fun. It is not financial advice and never changes your position limits or stop-losses.
- A rule fitted to the past can fail on new days. Small samples prove little.
- Birth details and trading records are private. Don't post yours in issues here.

## 中文

一个给 AI 助手用的 skill：先看你的八字命盘，再拿你自己的交易盈亏去检验日柱，不直接照搬书上的喜用神。

**特别的地方：** 真实盈亏说了算。评级在开盘前写好，收盘后打分，没中也照实说。

### 你要给
- 出生日期和时间，或直接给四柱
- 完整的已实现盈亏：连接 Robinhood，或任何券商导出的 CSV（日期、代码、盈亏，有价格、时间和买卖方向更好）

### 你会得到
- 每个日干、日支的胜率和总盈亏
- 一条简单规则：有利、一般、小心
- 大约未来两周的评级
- 每日、每周、每月、每年复盘，并和基准胜率对比

### 安装
任选一种。

- **会用命令行：** 先装好 Node.js，再运行 `npx skills add honeykumquat/everyday-agent-skills --skill bazi-trading-day-backtest`，选你的 AI 工具。问到安装范围时选 Global，在哪个文件夹都能用。
- **能上传 skill 的 AI 应用：** 在仓库首页点 Code > Download ZIP，解压，把 `skills/bazi-trading-day-backtest/` 文件夹单独压成 zip 上传。传不上去，就只传里面的 `SKILL.md`。
- **其它 AI 助手：** 把 `SKILL.md` 传进对话，说「照这份 skill 做」。

### 使用前请知道
- 只供参考和娱乐，不是投资建议，也不会改动你的仓位上限和止损。
- 用过去的数据定出的规则，遇到新的日子可能失灵；样本小说明不了什么。
- 出生信息和交易记录是隐私，请不要贴在这里的 issue 里。
