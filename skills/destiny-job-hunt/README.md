![Chinese Astrology for Job Hunting](assets/cover-1280x640.png)

# destiny-job-hunt · 四盘合参找工作

[English](#english) · [中文](#中文)

## English

An AI assistant skill that reads four birth charts next to your real resume, then gives practical job-search advice.

**What makes it different:** it reads your past first and checks that against your resume. If the charts miss, it says so and tones down or drops the forecast.

### What you give it
- Birth date, time (to the minute, if you know it), city and sex
- A resume, or your LinkedIn profile as text or PDF
- Optional: preferred location, salary floor, job descriptions

### What you get
- Basic data for four charts: BaZi (八字), Zi Wei Dou Shu (紫微斗数), Western astrology and Qi Zheng Si Yu (七政四余)
- A check of past periods: Match, Partial or Miss
- 2 to 4 job directions, each tied to real experience
- Resume keywords and a one-line introduction
- A 5 to 10 year rhythm: Push, Steady or Rest
- Good days and hours to apply or interview

### Install
Pick one way.

- **Command line:** install Node.js, then run `npx skills add honeykumquat/everyday-agent-skills --skill destiny-job-hunt` and pick your AI tools. When it asks for the installation scope, choose Global so it works in every folder.
- **AI apps that accept skill uploads:** on the repository's main page, choose Code > Download ZIP, unzip it, then zip the `skills/destiny-job-hunt/` folder and upload that. If the zip is refused, upload only the `SKILL.md` inside.
- **Any other AI assistant:** attach `SKILL.md` to your chat and say "Follow this skill."

### Try it
> Which kind of work suits me? I'll send my birth details and resume.

> Which years should I push for a career change, and which should I consolidate?

> I can interview on Tuesday or Thursday next week. Which is better, and at what time?

### Good to know
- For reflection and fun. It is not career, financial, legal or medical advice.
- Real experience and the job description always outrank the charts.
- Chart calculations can be wrong. Check them with charting software, especially Qi Zheng Si Yu.
- Birth details and resumes are private. The skill tells your AI assistant not to save or share them unless you ask. Don't post yours in issues here.
- The cover image was made with AI.

## 中文

一个给 AI 助手用的 skill：把四套命盘和你的真实简历放在一起看，给出能直接用的求职建议。

**特别的地方：** 先说过去，再和简历对照。没对上就直说，后面的预测也会降低把握，或者干脆不给。

### 你要给
- 出生年月日、时间（知道的话精确到分钟）、城市、性别
- 简历，或 LinkedIn 个人页的文字或 PDF
- 可选：想去的地点、薪资底线、在看的 JD

### 你会得到
- 四套盘的基本信息：八字、紫微斗数、西洋星盘、七政四余
- 过去验证：对上了、部分对、没对上
- 2 到 4 个岗位方向，每个都对应真实经历
- 简历关键词和一句话定位
- 5 到 10 年节奏：冲刺、稳步、休整
- 适合投递或面试的日子和时段

### 安装
任选一种。

- **会用命令行：** 先装好 Node.js，再运行 `npx skills add honeykumquat/everyday-agent-skills --skill destiny-job-hunt`，选你的 AI 工具。问到安装范围时选 Global，在哪个文件夹都能用。
- **能上传 skill 的 AI 应用：** 在仓库首页点 Code > Download ZIP，解压，把 `skills/destiny-job-hunt/` 文件夹单独压成 zip 上传。传不上去，就只传里面的 `SKILL.md`。
- **其它 AI 助手：** 把 `SKILL.md` 传进对话，说「照这份 skill 做」。

### 可以这样问
> 我适合什么工作？我把出生信息和简历发给你。

> 哪几年适合拼一把转行，哪几年适合守？

> 下周二和周四都能面试，哪天好，几点好？

### 使用前请知道
- 只供参考和自我探索，不构成职业、财务、法律或医疗建议。
- 真实经历和 JD 永远优先于盘面。
- 排盘可能有误，请用排盘软件核对，尤其是七政四余。
- 出生信息和简历是隐私。skill 会要求 AI 助手不经你同意不保存、不外发。也请不要把自己的信息贴在这里的 issue 里。
- 封面图由 AI 生成。
