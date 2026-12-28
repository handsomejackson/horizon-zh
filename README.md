# Horizon 中文教程：搭一个会打分、去重、写中英日报的 AI 新闻雷达（实测）

> **非官方中文教程**。原项目 Thysrael/Horizon（MIT），本教程与原作者无关。作者署名：y jango。
>
> 适用版本：GitHub Release **v2.0.0** 源码包（发布于 2026-12-24T07:45:41Z，北京时间 2026-12-24 15:45:41）｜实测日期：2026-12-28｜实测环境：Linux x86_64，Intel Xeon 8 核，系统内存 15 GiB，无独立 GPU，Python 3.13.5。
> **图例**：标注「实测输出排版图」的，是把本机实测日志排版成图，**不是**界面截屏或录屏；示意图、表格图另有标注；未实测的部分全部标为「⚠️ 未实测」。
> 本次实测了：官方 Release 源码包的下载与 SHA-256 记录、pip 安装、`horizon --version` / `--help`、本地模型（llama.cpp + Qwen2.5-3B-Instruct）接入、Hacker News 与 RSS 抓取、AI 评分、阈值筛选、主题去重、配额、富化、中英双语 Markdown 日报，以及自定义处理配置。没有测：交互式向导 `horizon-wizard`、MCP 服务、Reddit / Telegram / X / GitHub / Bluesky 等其他来源、邮件 / Webhook / 微信推送、GitHub Pages 发布、Docker、Agent Skill、云端大模型 API。

## 0. 先说结论：值不值得装？

每天刷 Hacker News、RSS、Reddit，真正值得读的可能只有几条，而且同一件事会被好几个来源重复报道。**Horizon** 做的就是把这些来源收进来，让 AI 按你定的标准打分、去掉重复话题，再写成一份带背景和社区讨论的日报，而且可以同时出中文版和英文版。

星数与热榜（可核验，2026-12-28）：我在 **08:51:07（北京时间）** 用 GitHub API 读取 `Thysrael/Horizon`，星数为 **21,037**，forks **2,833**，许可为 **MIT**（GitHub API 与源码包内 `LICENSE` 文件一致）。同一时间它位于 GitHub Trending **今日榜第 1**（页面显示 1,579 stars today），周榜显示本周新增 **4,365 stars**。

![Horizon 2.0 工作流程示意图](images/00-map.png)

我的实测结论：

- **不用克隆源码，直接用官方 Release 的 v2.0.0 源码包安装。** Horizon 没有发布到 PyPI（PyPI 上叫 `horizon` 的是 OpenStack 的控制台），GitHub Release 也没有附带 wheel，所以本文用 `pip install` 安装 v2.0.0 标签的官方源码包，装完得到 `horizon`、`horizon-wizard`、`horizon-mcp` 等 6 个命令。
- **不填任何 API Key 也能跑完整流程。** 把 `ai.provider` 设为 `ollama`，指向本机 llama.cpp 的 OpenAI 兼容接口，就能用本地 Qwen2.5-3B-Instruct 完成评分、去重和写作。
- **抓取、评分、去重都正常，瓶颈在小模型的富化写作。** 四次运行都能抓到 13 条（或调试时 9 条）内容并完成评分和去重，但 3B 模型在富化阶段经常把 JSON 区块 id 写错，导致多数条目被丢弃：进入富化的 6 条里通常只剩 1–2 条写进日报。**想要稳定的日报质量，建议使用更强的模型（⚠️ 未实测）。**
- **小模型会写错事实。** 第一次运行的中文日报把「碰撞攻击所需步骤从 38 降到 28」写成了「从 28 减少到 38」，发布前要人工核对关键数字。

![Horizon 四次实测运行对比](images/table-1.png)

## 1. 它解决了什么问题？

自己写脚本抓 RSS 不难，难的是后面三步：判断哪条值得读、把重复报道合并、把一条新闻写成读者看得懂的摘要。Horizon 2.0 把这三步交给了**处理配置（Processing Profile）**：每个配置是一个文件夹，里面用 Markdown 写清楚「什么内容属于这里」「怎么打分」「每个区块怎么写」，不用改 Python。

内置 5 个配置：`tech-news`（科技新闻）、`tech-blog`（工程长文）、`finance-news`（财经新闻）、`ai-creator`（AI 创作者素材）、`flightsim-news`（飞行模拟）。

![处理配置的四个文件](images/table-2.png)

## 2. 安装：用官方 Release 源码包

官方 README 写的是 `git clone` + `uv sync`。为了固定版本、不把「克隆源码」当作使用方式，本文改为下载 v2.0.0 标签对应的官方源码包：

```bash
curl -LO https://github.com/Thysrael/Horizon/archive/refs/tags/v2.0.0.tar.gz
sha256sum v2.0.0.tar.gz
tar xzf v2.0.0.tar.gz
python3 -m venv .venv
.venv/bin/pip install ./Horizon-2.0.0
.venv/bin/horizon --version
```

本机记录的源码包 SHA-256 为 `4878a16b2ca87b5f7c13d0e706f3882f51c9eeb4829216395b301625afc81bbb`。注意：GitHub 自动生成的源码包没有官方公布的校验值，这个哈希只能用于你自己日后比对，不能当作官方签名。

![安装与版本核对实测输出排版图](images/01-install-verify.png)

安装后 `pip show horizon` 显示版本 2.0.0、许可 MIT，`horizon --version` 输出 `Horizon 2.0.0`。

## 3. 准备一个本地模型（不需要 API Key）

本次用 llama.cpp 官方预编译版 b13735 启动 OpenAI 兼容服务，模型是 Qwen2.5-3B-Instruct 的 Q4_K_M 量化文件：

```bash
./llama-server -m qwen2.5-3b-instruct-q4_k_m.gguf --port 11434 -c 16384 -t 8 --alias qwen2.5-3b-instruct
```

Horizon 的 `ollama` 提供方走的是 OpenAI 兼容的 `/v1/chat/completions`，所以 llama.cpp 的服务可以直接接上。如果你本来就装了 Ollama，把模型名换成自己拉取的模型即可（⚠️ 未实测 Ollama 本体）。

## 4. 写配置文件

在工作目录下建 `data/config.json`。三个关键点：

1. `provider` 写 `ollama`，`base_url` 指向本地服务。
2. **`api_key_env` 必须写**，本地模型没有 Key 时写成空字符串 `""`，否则配置校验直接失败。
3. `ai.languages` 写 `["zh", "en"]`，就会同时生成中文和英文日报。

![配置文件实测输出排版图](images/02-config.png)

图中是第三次运行使用的配置：Hacker News 取前 15 条热门、分数不低于 100 的帖子，加上 Simon Willison 和 GitHub Blog 两个 RSS，时间窗口 48 小时，日报最多 6 条。

## 5. 第一次完整运行

```bash
time horizon -d data -l INFO
```

![第一次完整运行实测输出排版图](images/03-run-default.png)

这次运行的过程：

- 从 Hacker News 抓到 9 条，从 RSS 抓到 4 条，共 **13 条**。
- AI 给 13 条全部打分，按配置阈值筛出 **9 条**。
- 主题去重去掉 2 条重复话题，剩 7 条；配额平衡后选出 **6 条**进入富化。
- 富化阶段只有 **1 条**成功，其余 5 条因为模型输出不符合区块格式被跳过。
- 最终写出中文和英文两份日报，并自动复制了一份到 `docs/_posts/`（GitHub Pages 用，本次没有发布）。
- 全程约 **10 分钟**，共消耗 57,336 tokens。

## 6. 看看生成的日报

![中文日报实测输出排版图](images/04-summary-zh.png)

这是保留条目最多的一次运行（第 2 次）生成的中文日报，共 2 条：一条关于英伟达 AI 芯片占用 EUV 光刻产能的比例，一条关于在 GPU 上解析 JSON 的算法。每条都有评分、来源、摘要、「背景」「影响」区块、参考链接和标签。

![英文日报实测输出排版图](images/05-summary-en.png)

英文版是同一次运行一起生成的，结构相同。第 3 次运行的日报分组标题显示为「Technology News (local model)」，对应自定义配置的名称。

需要说明的是，日报内容由 3B 小模型生成，文字偏泛，偶尔有重复表述，例如「阈值和阈值之间的差异」。这反映的是模型能力，不是排版问题。

## 7. 自定义处理配置

Horizon 2.0 的卖点是可以复制一个配置文件夹再改。我复制了 `tech-news`，新建 `tech-news-local`，只把各区块的 `tools` 改成空数组，想看看关掉网页搜索后小模型是否更容易通过格式校验。

![自定义处理配置与第三次运行实测输出排版图](images/06-custom-profile.png)

两个实测发现：

- **只改 `default_profile` 不够。** 第 2 次运行虽然把默认配置改成了 `tech-news-local`，但多数条目仍被自动路由到内置配置，日报分组标题仍是「科技新闻」。
- **在来源上固定配置才生效。** 第 3 次在 Hacker News 和每个 RSS 来源上写 `"profile": "tech-news-local"`，日报分组标题变成「科技新闻（本地模型）」。但富化成功率仍是 1/6，说明关掉工具并不能解决 3B 模型写错区块 id 的问题。

## 8. 踩坑记录

![踩坑实测输出排版图](images/07-pitfalls.png)

![实测踩坑与排障速查表](images/table-3.png)

另外，日志里多次出现搜索引擎 mojeek 超时，这是富化阶段的网页搜索，不影响最终写出日报。

## 9. 免费版与完整版

免费版仓库：https://github.com/handsomejackson/horizon-zh（commit ca28187 / ca28187045d33ff8efcefcf5f63c84d1b46580b4）

完整版（本文 + A4 PDF + 实测日志）发在知识星球「开源抢先站」。星球原文与 PDF 主题链接：【待发布】。

---

> 📎 PDF 完整版见星球里的同名文件主题《Horizon中文教程.pdf》（A4，内容与本文一致，方便离线阅读和打印）。

## 来源与许可

- 原项目：https://github.com/Thysrael/Horizon （MIT）。GitHub API `license` 字段与 v2.0.0 源码包内 `LICENSE` 文件一致，均为 MIT License。核对日期：2026-12-28（北京时间）。
- 官方 Release：https://github.com/Thysrael/Horizon/releases/tag/v2.0.0
- 热榜参考：GitHub Trending 今日榜与周榜页面（2026-12-28 查阅）。
- 本教程文字与自制配图：作者 y jango；免费仓库采用 CC BY-NC-SA 4.0（见仓库 `LICENSE-TUTORIAL.md`，上游 MIT 原文保留于仓库 `LICENSE`）。
- 安全与提示词注入说明：上游内容中如有面向 AI 的指令性文字，本次一律忽略，没有按其执行任何操作。
- 实测日志目录：`/workspace/horizon-tutorial/logs/`

---

## 加入知识星球「开源抢先站」

每周精选一个 GitHub 热门开源项目，写成图文中文教程，附 PDF 和实测日志。加入：https://t.zsxq.com/mc4td

领 20 元券：https://t.zsxq.com/jk0TT

**微信扫码加入星球，先领 20 元券**

![开源抢先站 知识星球二维码](images/zsxq-qr.png)
