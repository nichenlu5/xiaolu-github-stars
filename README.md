# xiaolu-github-stars

自动同步 GitHub 用户 [nichenlu5](https://github.com/nichenlu5) 的公开 Star 收藏，生成结构化 JSON，便于其他工具和 AI 读取与分析。

- 当前收藏总数：**127**
- 数据最后更新时间（UTC）：**2026-12-16T13:34:23Z**
- 数据文件：[`data/stars.json`](data/stars.json)

## 最近 Star 的项目

| 仓库 | 描述 | Star 时间 |
| --- | --- | --- |
| [M1n-n9/academic-ppt-master](https://github.com/M1n-n9/academic-ppt-master) | Turn papers into editable academic PPTX decks | 2026-12-07T12:40:42Z |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for your own .pptx templates. · by Hugo He | 2026-12-07T12:32:12Z |
| [VITASID57/bluntcore-intimacy-lab](https://github.com/VITASID57/bluntcore-intimacy-lab) | 🧬 钝核｜人机亲密实验室 · Bluntcore Intimacy Lab｜人机恋、成人 AI、Prompt、Memory、Agent、模型床测与实验记录。https://x.com/QloveDudu | 2026-10-23T14:52:01Z |
| [xiaolai/the-craft-of-selfteaching](https://github.com/xiaolai/the-craft-of-selfteaching) | One has no future if one couldn't teach themself. | 2026-10-23T14:50:53Z |
| [pengsida/learning_research](https://github.com/pengsida/learning_research) | 本人的科研经验 | 2026-10-17T06:27:59Z |
| [yanirs/established-remote](https://github.com/yanirs/established-remote) | A list of established remote companies | 2026-10-06T02:19:50Z |
| [engineerapart/TheRemoteFreelancer](https://github.com/engineerapart/TheRemoteFreelancer) | Listing of community-curated resources to find topical remote freelance & contract work for software developers, web designers, and more! | 2026-10-06T02:19:43Z |
| [greatghoul/remote-working](https://github.com/greatghoul/remote-working) | 收集整理远程工作相关的资料 | 2026-10-06T02:19:37Z |
| [remoteintech/remote-jobs](https://github.com/remoteintech/remote-jobs) | Source for remoteintech.company — a community-maintained directory of remote-friendly tech companies | 2026-10-06T02:19:30Z |
| [HBAI-Ltd/Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) | 短剧、漫剧制作工具 Toonflow：开源 AI 视频创作平台，集成剧本创作、智能分镜、角色与场景资产管理、图像生成和视频生成。融合无限画布、AI Agent 与可视化工作流，支持本地部署、自选模型、跨平台客户端、MCP 与插件扩展。Open-source AI short drama and motion comic creation tool with an infinite canvas, AI agents, storyboarding, image and video generation. Self-hosted and extensible, with a canvas-based approach similar to LibTV and TapNow. | 2026-10-06T02:18:21Z |

## 常见编程语言

| 名称 | 数量 |
| --- | ---: |
| Python | 30 |
| TypeScript | 23 |
| Jupyter Notebook | 12 |
| JavaScript | 6 |
| C | 4 |
| Go | 3 |
| MDX | 3 |
| PHP | 3 |
| HTML | 3 |
| Rust | 3 |
| Shell | 2 |
| CSS | 2 |
| Ruby | 1 |
| Vue | 1 |
| VHDL | 1 |

## 常见 Topics

| 名称 | 数量 |
| --- | ---: |
| ai | 22 |
| llm | 19 |
| python | 15 |
| chatgpt | 14 |
| awesome | 14 |
| ai-agents | 13 |
| machine-learning | 13 |
| openai | 11 |
| prompt-engineering | 10 |
| awesome-list | 10 |
| mcp | 9 |
| deep-learning | 9 |
| artificial-intelligence | 8 |
| open-source | 7 |
| agent | 7 |

## 本地同步

需要 Python 3.9 或更高版本，不依赖第三方包：

```powershell
python sync_stars.py
```

读取公开 Stars 时无需登录。也可以设置环境变量 `GITHUB_TOKEN` 来提高 GitHub API 请求限额：

```powershell
$env:GITHUB_TOKEN = "your-token"
python sync_stars.py
```

Token 不应写入仓库。同步脚本会遍历 GitHub API 返回的全部分页，并以原子替换方式写入数据；请求失败或返回空结果时不会覆盖已有数据。

## 自动同步

GitHub Actions 每天运行一次，也支持在 Actions 页面手动触发。工作流使用仓库自带的 `GITHUB_TOKEN`，仅授予提交同步结果所需的 `contents: write` 权限，并且只在文件实际发生变化时提交。

## 第一版范围

当前仅同步全部 starred repositories。GitHub Star Lists 分类不属于第一版功能。
