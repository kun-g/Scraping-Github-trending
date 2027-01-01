# 定时抓取Github Trending里的数据

作为一个间歇性“松鼠症”患者，有时候会花几个小时逛Github Trending，生怕漏掉什么重要的东西，说到底是心理作用罢了。

而这个Github Trend爬虫，就是我给自己开的一味药，都收集起来，就不怕漏掉啥了（虽然这个逻辑经不起推敲，不过确实部署这个爬虫之后，我再也没有逛过Github Trend）

* 基于[Github Actions](https://docs.github.com/en/actions)的爬虫
* 使用[click](https://github.com/pallets/click)实现了命令行参数
* 使用[Crontab Guru](https://crontab.guru/)来设置定时参数

# Repos
## 今日TOP10 
<!-- START OF DAILY_TOP10_REPOS -->
| 名字 | 简介 |
| :----: | :----: |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agents directory. |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production. |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows. |
| [soxoj/maigret](https://github.com/soxoj/maigret) | 🕵️‍♂️ Collect a dossier on a person by username from 30K websites |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else. |
| [shinyobjectz/raea](https://github.com/shinyobjectz/raea) | Render Anything Engine: tell your AI what to make. Videos, motion graphics, 3D and games in TypeScript, with Solid and Three.js, rendered on your own GPU. macOS, Linux and Windows. |
| [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) | 🪓 An orchestration engine for background tasks, AI agents, and durable workflows |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours. |
| [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) | UEFI pre-driver NVIDIA GPU unlocker ( SS+rebar+GPC/TPC etc.) for Windows Linux Hackintosh and all EFI-bootable system (Rust): SEC2 scrubber -> FWSEC/WPR2 -> signed Booter -> general-purpose arbitrary-PLM-attack falcgen-payload. Verified on most RTX 20 30 40 & GTX 16 Series. |
<!-- END OF DAILY_TOP10_REPOS -->

## 本周TOP10
<!-- START OF WEEKLY_TOP10_REPOS -->
| 名字 | 简介 |
| :----: | :----: |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser. |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode. |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An AI skill that provides design intelligence for building professional UI/UX across multiple platforms. |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | Open-source AI Character Reference Workbench & ComfyUI Plugin — 4-in-1 gallery with 1,000 Original Character Sheets (3-view + outfit breakdown), Pose (Depth), Costume & Portrait + GPT Image, Gemini, Qwen, Doubao, PixAI & ComfyUI Studio (中文 / EN / ไทย) |
| [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | Claude skills for LinkedIn. 12 Claude Code and Codex skills that write human-sounding LinkedIn posts, craft comments that get noticed, analyze your feed, and build a publishing cadence, all from your terminal. Content engineering by Creative Content Crafts. MIT. |
| [shinyobjectz/raea](https://github.com/shinyobjectz/raea) | Render Anything Engine: tell your AI what to make. Videos, motion graphics, 3D and games in TypeScript, with Solid and Three.js, rendered on your own GPU. macOS, Linux and Windows. |
<!-- END OF WEEKLY_TOP10_REPOS -->

## 本月TOP10
<!-- START OF MONTHLY_TOP10_REPOS -->
| 名字 | 简介 |
| :----: | :----: |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | Local inference engine optimized for NVIDIA Blackwell |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Cinematic launch films and motion design from code, directed by your coding agent. |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser. |
| [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、Knowledge、Plugins / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT Astra), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | Skills, prompts, and scripts used to build and reproduce Gemini model demos |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0. |
| [stablyai/orca](https://github.com/stablyai/orca) | Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime. |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达 |
| [openai/plugins](https://github.com/openai/plugins) | OpenAI Plugins |
<!-- END OF MONTHLY_TOP10_REPOS -->
