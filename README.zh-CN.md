![Everyday Agent Skills](assets/cover-1280x640.png)

[English](README.md)

# Everyday Agent Skills

这 6 个 skill 连起来是一条路：

1. 先学会一样本事；
2. 把它做成拿得出手的作品；
3. 发出去之前把好关；
4. 带着作品去找工作；
5. 有了钱，拿自己的盈亏记录看哪些日子适合交易；
6. 最后回头写一篇诗意的复盘。

每个都能单独用，你可以跳着用，也可以从 #1 开始。skill 用英文写，AI 会用你说的语言回复。

## Skills

按一个人往前走的顺序。

| # | Skill | 槽点 | 解决办法 |
| --- | --- | --- | --- |
| 1 | [step-by-step-teaching](skills/step-by-step-teaching/SKILL.md)<br>阶梯式渐进教学 | 「让 AI 教我新东西，第二步就听不懂了。」 | 从零开始，一次只教一个新概念，练会了再往下。 |
| 2 | [visual-layout-taste](skills/visual-layout-taste/SKILL.md)<br>视觉排版品味 | 「间距全都一样，页面还是死板。」 | 按人眼看着舒服来排：有重点，有留白，交付前先过审美关。 |
| 3 | [content-review-gates](skills/content-review-gates/SKILL.md)<br>内容审校把关 | 「我还没点头，AI 就往下走了，尺寸和字幕还漏查。」 | 先查内容和格式，视频再查尺寸、字幕和双语，等你点头才发。 |
| 4 | [destiny-job-hunt](skills/destiny-job-hunt/SKILL.md)<br>四盘合参找工作 | 「算命的不看我的履历，改简历的不告诉我什么时候动。」 | 四盘合参，先拿你的过往履历验准，再结合真实岗位给方向，按年份给节奏。 |
| 5 | [bazi-trading-day-backtest](skills/bazi-trading-day-backtest/SKILL.md)<br>八字交易日回测 | 「书上说今天旺我，我的账户不一定同意。」 | 先看你的命盘，再用你的全部历史盈亏回测每个日干和日支，最后给接下来的日子评级：有利、一般、小心。 |
| 6 | [poetic-retro](skills/poetic-retro/SKILL.md)<br>诗意复盘 | 「AI 写的复盘，不是流水账就是鸡汤。」 | 先看清这段时间的真实状态，再配一句贴切的古诗文：日复盘放开头，其它放结尾。 |

## 不知道先装哪个？按你当下的事选一组

- **想学点新东西，再做成拿得出手的作品：** [step-by-step-teaching](skills/step-by-step-teaching/SKILL.md) + [visual-layout-taste](skills/visual-layout-taste/SKILL.md)。一次学一个新概念，再把成果排得好看。
- **准备把东西发出去，或者去找工作：** [content-review-gates](skills/content-review-gates/SKILL.md) + [destiny-job-hunt](skills/destiny-job-hunt/SKILL.md)。发出去之前先把好关，再看看哪些工作方向适合你、什么时候动。
- **想回头看看自己的交易和这段时间：** [bazi-trading-day-backtest](skills/bazi-trading-day-backtest/SKILL.md) + [poetic-retro](skills/poetic-retro/SKILL.md)。用自己的盈亏看看哪些日子适合你，再用一篇不像流水账的复盘收尾。

## 安装

任选一种。

- **会用命令行：** 先装好 Node.js，再运行 `npx skills add honeykumquat/everyday-agent-skills`，选要装的 skill 和你的 AI 工具。问到安装范围时选 Global，在哪个文件夹都能用。
- **能上传 skill 的 AI 应用：** 在本页点 Code > Download ZIP，解压，把 `skills/` 里要用的那个文件夹单独压成 zip 上传。传不上去，就只传里面的 `SKILL.md`。
- **其它 AI 助手：** 把 `SKILL.md` 传进对话，说「照这份 skill 做」。

## 免责声明

`destiny-job-hunt` 和 `bazi-trading-day-backtest` 仅供参考，不构成职业、财务或投资建议。

## 维护
由蜜金桔维护。有问题或想法，欢迎在这个仓库的 Issues 里提。

## 许可证

[MIT](LICENSE)

## 获取更新

- **会用命令行：** 运行 `npx skills update`；装的时候选了 Global，这里也选 Global。
- **手动安装：** 在本页点 Watch > Custom > Releases，有新版会通知你。收到后重新下载 ZIP，用新的换掉旧的。
