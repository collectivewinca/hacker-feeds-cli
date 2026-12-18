# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-18 06:23:49 UTC

Runtime note: executed with NODE_OPTIONS=--require /tmp/hf-polyfill.js

## 1. Weekend Build Ideas with Demand

**Query:** What should I build this weekend that has demand?

**Command:**
```bash
echo '[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set' ; node bin/main.js --json github -s weekly -l typescript ; node bin/main.js --json reddit -t webdev -s top
```

**Output:**
```text
[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set
- Fetching feeds...
{
  "source": "github",
  "since": "weekly",
  "language": "typescript",
  "items": [
    {
      "author": "twobirdsfly",
      "repo": "Hentai-Park",
      "avatar": "https://github.com/twobirdsfly.png",
      "repo_link": "https://github.com/twobirdsfly/Hentai-Park",
      "desc": "跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1991,
      "added_stars": 13305,
      "builtBy": [
        {
          "username": "twobirdsfly",
          "href": "https://github.com/twobirdsfly",
          "avatar": "https://avatars.githubusercontent.com/u/96719161"
        },
        {
          "username": "GdUniverse",
          "href": "https://github.com/GdUniverse",
          "avatar": "https://avatars.githubusercontent.com/u/160712409"
        },
        {
          "username": "remmylove",
          "href": "https://github.com/remmylove",
          "avatar": "https://avatars.githubusercontent.com/u/71435948"
        },
        {
          "username": "wym572",
          "href": "https://github.com/wym572",
          "avatar": "https://avatars.githubusercontent.com/u/3462704"
        },
        {
          "username": "yundexinqing",
          "href": "https://github.com/yundexinqing",
          "avatar": "https://avatars.githubusercontent.com/u/49636761"
        }
      ]
    },
    {
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14624,
      "added_stars": 3418,
      "builtBy": [
        {
          "username": "koala73",
          "href": "https://github.com/koala73",
          "avatar": "https://avatars.githubusercontent.com/u/996596"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "SebastienMelki",
          "href": "https://github.com/SebastienMelki",
          "avatar": "https://avatars.githubusercontent.com/u/5787993"
        }
      ]
    },
    {
      "author": "MiniMax-AI",
      "repo": "minimax-code",
      "avatar": "https://github.com/MiniMax-AI.png",
      "repo_link": "https://github.com/MiniMax-AI/minimax-code",
      "desc": "MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 443,
      "added_stars": 940,
      "builtBy": [
        {
          "username": "hetaoBackend",
          "href": "https://github.com/hetaoBackend",
          "avatar": "https://avatars.githubusercontent.com/u/45447813"
        },
        {
          "username": "SaladDay",
          "href": "https://github.com/SaladDay",
          "avatar": "https://avatars.githubusercontent.com/u/92240037"
        },
        {
          "username": "yujiachen-y",
          "href": "https://github.com/yujiachen-y",
          "avatar": "https://avatars.githubusercontent.com/u/28509046"
        },
        {
          "username": "1anZhang",
          "href": "https://github.com/1anZhang",
          "avatar": "https://avatars.githubusercontent.com/u/7406491"
        },
        {
          "username": "zephyr-fallow",
          "href": "https://github.com/zephyr-fallow",
          "avatar": "https://avatars.githubusercontent.com/u/283546196"
        }
      ]
    },
    {
      "author": "PurpleDoubleD",
      "repo": "locally-uncensored",
      "avatar": "https://github.com/PurpleDoubleD.png",
      "repo_link": "https://github.com/PurpleDoubleD/locally-uncensored",
      "desc": "The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1254,
      "added_stars": 2708,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "PurpleDoubleD",
          "href": "https://github.com/PurpleDoubleD",
          "avatar": "https://avatars.githubusercontent.com/u/224399100"
        },
        {
          "username": "Kizerfluid",
          "href": "https://github.com/Kizerfluid",
          "avatar": "https://avatars.githubusercontent.com/u/311560202"
        },
        {
          "username": "dorengstearns",
          "href": "https://github.com/dorengstearns",
          "avatar": "https://avatars.githubusercontent.com/u/74570837"
        }
      ]
    },
    {
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 12455,
      "added_stars": 19640,
      "builtBy": [
        {
          "username": "nwparker",
          "href": "https://github.com/nwparker",
          "avatar": "https://avatars.githubusercontent.com/u/4138956"
        },
        {
          "username": "brennanb2025",
          "href": "https://github.com/brennanb2025",
          "avatar": "https://avatars.githubusercontent.com/u/79079362"
        },
        {
          "username": "AmethystLiang",
          "href": "https://github.com/AmethystLiang",
          "avatar": "https://avatars.githubusercontent.com/u/6427696"
        },
        {
          "username": "Jinwoo-H",
          "href": "https://github.com/Jinwoo-H",
          "avatar": "https://avatars.githubusercontent.com/u/73622457"
        },
        {
          "username": "OrcaWin",
          "href": "https://github.com/OrcaWin",
          "avatar": "https://avatars.githubusercontent.com/u/293788423"
        }
      ]
    },
    {
      "author": "ArnasDon",
      "repo": "wacrm",
      "avatar": "https://github.com/ArnasDon.png",
      "repo_link": "https://github.com/ArnasDon/wacrm",
      "desc": "Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8087,
      "added_stars": 692,
      "builtBy": [
        {
          "username": "ArnasDon",
          "href": "https://github.com/ArnasDon",
          "avatar": "https://avatars.githubusercontent.com/u/61235555"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ivanmercedes",
          "href": "https://github.com/ivanmercedes",
          "avatar": "https://avatars.githubusercontent.com/u/53806989"
        },
        {
          "username": "opastorello",
          "href": "https://github.com/opastorello",
          "avatar": "https://avatars.githubusercontent.com/u/68306729"
        }
      ]
    },
    {
      "author": "monid-ai",
      "repo": "monid",
      "avatar": "https://github.com/monid-ai.png",
      "repo_link": "https://github.com/monid-ai/monid",
      "desc": "Monid - OpenRouter for agent tools. Join our community at https://discord.gg/rQzztcgJV8",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 840,
      "added_stars": 605,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ZqyDaoDao",
          "href": "https://github.com/ZqyDaoDao",
          "avatar": "https://avatars.githubusercontent.com/u/23370107"
        },
        {
          "username": "ooctoo777",
          "href": "https://github.com/ooctoo777",
          "avatar": "https://avatars.githubusercontent.com/u/305637168"
        },
        {
          "username": "sdivyanshu90",
          "href": "https://github.com/sdivyanshu90",
          "avatar": "https://avatars.githubusercontent.com/u/97019230"
        },
        {
          "username": "FeiyouG",
          "href": "https://github.com/FeiyouG",
          "avatar": "https://avatars.githubusercontent.com/u/33943746"
        }
      ]
    },
    {
      "author": "Leonxlnx",
      "repo": "cinetic",
      "avatar": "https://github.com/Leonxlnx.png",
      "repo_link": "https://github.com/Leonxlnx/cinetic",
      "desc": "Cinematic launch films and motion design from code, directed by your coding agent.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 222,
      "added_stars": 1093,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Leonxlnx",
          "href": "https://github.com/Leonxlnx",
          "avatar": "https://avatars.githubusercontent.com/u/219127460"
        },
        {
          "username": "ThomasKirst",
          "href": "https://github.com/ThomasKirst",
          "avatar": "https://avatars.githubusercontent.com/u/4458383"
        },
        {
          "username": "mogheess",
          "href": "https://github.com/mogheess",
          "avatar": "https://avatars.githubusercontent.com/u/49838847"
        }
      ]
    },
    {
      "author": "bookorbit",
      "repo": "bookorbit",
      "avatar": "https://github.com/bookorbit.png",
      "repo_link": "https://github.com/bookorbit/bookorbit",
      "desc": "BookOrbit: Your Reading Space",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 622,
      "added_stars": 808,
      "builtBy": [
        {
          "username": "neonsolstice",
          "href": "https://github.com/neonsolstice",
          "avatar": "https://avatars.githubusercontent.com/u/18559658"
        },
        {
          "username": "chrismansell26",
          "href": "https://github.com/chrismansell26",
          "avatar": "https://avatars.githubusercontent.com/u/213777310"
        },
        {
          "username": "jadehawk",
          "href": "https://github.com/jadehawk",
          "avatar": "https://avatars.githubusercontent.com/u/333657"
        }
      ]
    },
    {
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6441,
      "added_stars": 1898,
      "builtBy": [
        {
          "username": "ajmallesh",
          "href": "https://github.com/ajmallesh",
          "avatar": "https://avatars.githubusercontent.com/u/178829317"
        },
        {
          "username": "ezl-keygraph",
          "href": "https://github.com/ezl-keygraph",
          "avatar": "https://avatars.githubusercontent.com/u/252853768"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "keygraphVarun",
          "href": "https://github.com/keygraphVarun",
          "avatar": "https://avatars.githubusercontent.com/u/182007681"
        },
        {
          "username": "george-keygraph",
          "href": "https://github.com/george-keygraph",
          "avatar": "https://avatars.githubusercontent.com/u/244620289"
        }
      ]
    },
    {
      "author": "genspark-ai",
      "repo": "genoffice",
      "avatar": "https://github.com/genspark-ai.png",
      "repo_link": "https://github.com/genspark-ai/genoffice",
      "desc": "Free, open-source AI Office suite: Docs, Sheets, Slides, PDF, Markdown and HTML editors with a built-in AI agent, plus a `genoffice` CLI and agent skill so Claude Code, Codex and Cursor can create and edit real .docx/.xlsx/.pptx files locally. Bring your own key. macOS, Windows & Linux.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2038,
      "added_stars": 1221,
      "builtBy": [
        {
          "username": "aniruddhaadak80",
          "href": "https://github.com/aniruddhaadak80",
          "avatar": "https://avatars.githubusercontent.com/u/127435065"
        },
        {
          "username": "tokg-venv",
          "href": "https://github.com/tokg-venv",
          "avatar": "https://avatars.githubusercontent.com/u/233973883"
        },
        {
          "username": "merrick-2002",
          "href": "https://github.com/merrick-2002",
          "avatar": "https://avatars.githubusercontent.com/u/229679677"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "mubaroqadb",
          "href": "https://github.com/mubaroqadb",
          "avatar": "https://avatars.githubusercontent.com/u/207960632"
        }
      ]
    },
    {
      "author": "garrytan",
      "repo": "gstack",
      "avatar": "https://github.com/garrytan.png",
      "repo_link": "https://github.com/garrytan/gstack",
      "desc": "Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 21464,
      "added_stars": 1392,
      "builtBy": [
        {
          "username": "garrytan",
          "href": "https://github.com/garrytan",
          "avatar": "https://avatars.githubusercontent.com/u/19957"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Barack-zero-to-one",
          "href": "https://github.com/Barack-zero-to-one",
          "avatar": "https://avatars.githubusercontent.com/u/121355791"
        },
        {
          "username": "test22345",
          "href": "https://github.com/test22345",
          "avatar": "https://avatars.githubusercontent.com/u/17983607"
        }
      ]
    },
    {
      "author": "Marker-Inc-Korea",
      "repo": "AutoRAG",
      "avatar": "https://github.com/Marker-Inc-Korea.png",
      "repo_link": "https://github.com/Marker-Inc-Korea/AutoRAG",
      "desc": "Open-source (Apache-2.0) local-first, no-Docker Personal Librarian agent, CLI & MCP server for local semantic file search across PDFs, Office docs, email, chats, and coding sessions. Powers Dazzi (Mac & Windows)",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 578,
      "added_stars": 498,
      "builtBy": [
        {
          "username": "vkehfdl1",
          "href": "https://github.com/vkehfdl1",
          "avatar": "https://avatars.githubusercontent.com/u/28955029"
        },
        {
          "username": "bwook00",
          "href": "https://github.com/bwook00",
          "avatar": "https://avatars.githubusercontent.com/u/96727832"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sisyphus-dev-ai",
          "href": "https://github.com/sisyphus-dev-ai",
          "avatar": "https://avatars.githubusercontent.com/u/238992291"
        }
      ]
    },
    {
      "author": "ahmedkhaleel2004",
      "repo": "gitdiagram",
      "avatar": "https://github.com/ahmedkhaleel2004.png",
      "repo_link": "https://github.com/ahmedkhaleel2004/gitdiagram",
      "desc": "Visualize any GitHub codebase: free interactive architecture diagrams and one-minute explainer videos. Replace 'hub' with 'diagram' in any GitHub URL.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1532,
      "added_stars": 547,
      "builtBy": [
        {
          "username": "ahmedkhaleel2004",
          "href": "https://github.com/ahmedkhaleel2004",
          "avatar": "https://avatars.githubusercontent.com/u/111161052"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10223,
      "added_stars": 11441,
      "builtBy": [
        {
          "username": "miguel-heygen",
          "href": "https://github.com/miguel-heygen",
          "avatar": "https://avatars.githubusercontent.com/u/229591595"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "jrusso1020",
          "href": "https://github.com/jrusso1020",
          "avatar": "https://avatars.githubusercontent.com/u/7664106"
        },
        {
          "username": "vanceingalls",
          "href": "https://github.com/vanceingalls",
          "avatar": "https://avatars.githubusercontent.com/u/337856"
        },
        {
          "username": "ukimsanov",
          "href": "https://github.com/ukimsanov",
          "avatar": "https://avatars.githubusercontent.com/u/165517112"
        }
      ]
    },
    {
      "author": "netease-youdao",
      "repo": "LobsterAI",
      "avatar": "https://github.com/netease-youdao.png",
      "repo_link": "https://github.com/netease-youdao/LobsterAI",
      "desc": "Open-source, local-first desktop AI agent powered by DeepSeek Harness (DSH) — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom, Feishu, DingTalk, QQ, Telegram & Discord.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1072,
      "added_stars": 332,
      "builtBy": [
        {
          "username": "btc69m979y-dotcom",
          "href": "https://github.com/btc69m979y-dotcom",
          "avatar": "https://avatars.githubusercontent.com/u/263803556"
        },
        {
          "username": "liuzhq1986",
          "href": "https://github.com/liuzhq1986",
          "avatar": "https://avatars.githubusercontent.com/u/91402026"
        },
        {
          "username": "fisherdaddy",
          "href": "https://github.com/fisherdaddy",
          "avatar": "https://avatars.githubusercontent.com/u/4586817"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "liugang519",
          "href": "https://github.com/liugang519",
          "avatar": "https://avatars.githubusercontent.com/u/4019717"
        }
      ]
    },
    {
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7334,
      "added_stars": 1092,
      "builtBy": [
        {
          "username": "wyuc",
          "href": "https://github.com/wyuc",
          "avatar": "https://avatars.githubusercontent.com/u/18752201"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cosarah",
          "href": "https://github.com/cosarah",
          "avatar": "https://avatars.githubusercontent.com/u/117187635"
        },
        {
          "username": "LING-6150",
          "href": "https://github.com/LING-6150",
          "avatar": "https://avatars.githubusercontent.com/u/181122961"
        },
        {
          "username": "YizukiAme",
          "href": "https://github.com/YizukiAme",
          "avatar": "https://avatars.githubusercontent.com/u/104178195"
        }
      ]
    },
    {
      "author": "arjun988",
      "repo": "blender-skills",
      "avatar": "https://github.com/arjun988.png",
      "repo_link": "https://github.com/arjun988/blender-skills",
      "desc": "94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 711,
      "added_stars": 1821,
      "builtBy": [
        {
          "username": "arjun988",
          "href": "https://github.com/arjun988",
          "avatar": "https://avatars.githubusercontent.com/u/95240136"
        },
        {
          "username": "ericli-meshy",
          "href": "https://github.com/ericli-meshy",
          "avatar": "https://avatars.githubusercontent.com/u/226583145"
        }
      ]
    },
    {
      "author": "openclaw",
      "repo": "openclaw",
      "avatar": "https://github.com/openclaw.png",
      "repo_link": "https://github.com/openclaw/openclaw",
      "desc": "The AI that really does things. Any OS. Any Platform. The lobster way. 🦞",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 83247,
      "added_stars": 813,
      "builtBy": [
        {
          "username": "steipete",
          "href": "https://github.com/steipete",
          "avatar": "https://avatars.githubusercontent.com/u/58493"
        },
        {
          "username": "vincentkoc",
          "href": "https://github.com/vincentkoc",
          "avatar": "https://avatars.githubusercontent.com/u/25068"
        },
        {
          "username": "obviyus",
          "href": "https://github.com/obviyus",
          "avatar": "https://avatars.githubusercontent.com/u/22031114"
        },
        {
          "username": "roboclaw-bot",
          "href": "https://github.com/roboclaw-bot",
          "avatar": "https://avatars.githubusercontent.com/u/309084314"
        },
        {
          "username": "shakkernerd",
          "href": "https://github.com/shakkernerd",
          "avatar": "https://avatars.githubusercontent.com/u/165377636"
        }
      ]
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 404
✖ Request failed. Check network/API settings and try again.
```

## 2. Monthly Stack Trends

**Query:** What stack trends should I follow this month?

**Command:**
```bash
node bin/main.js --json github -s monthly -l go ; node bin/main.js --json github -s monthly -l python ; node bin/main.js --json echojs -s latest -c 10
```

**Output:**
```text
- Fetching feeds...
{
  "source": "github",
  "since": "monthly",
  "language": "go",
  "items": [
    {
      "author": "BaaRai",
      "repo": "ARTEX",
      "avatar": "https://github.com/BaaRai.png",
      "repo_link": "https://github.com/BaaRai/ARTEX",
      "desc": "ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 16314,
      "added_stars": 39703,
      "builtBy": [
        {
          "username": "BaaRai",
          "href": "https://github.com/BaaRai",
          "avatar": "https://avatars.githubusercontent.com/u/130491490"
        },
        {
          "username": "Autumn-27",
          "href": "https://github.com/Autumn-27",
          "avatar": "https://avatars.githubusercontent.com/u/53844290"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Coff0xc",
          "href": "https://github.com/Coff0xc",
          "avatar": "https://avatars.githubusercontent.com/u/184964491"
        },
        {
          "username": "sisantaChhatoi",
          "href": "https://github.com/sisantaChhatoi",
          "avatar": "https://avatars.githubusercontent.com/u/87436029"
        }
      ]
    },
    {
      "author": "Tencent",
      "repo": "LoopForge",
      "avatar": "https://github.com/Tencent.png",
      "repo_link": "https://github.com/Tencent/LoopForge",
      "desc": "Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts and human approval gates. Includes Local workflows for coding assistants.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 979,
      "added_stars": 4644,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Robert0622",
          "href": "https://github.com/Robert0622",
          "avatar": "https://avatars.githubusercontent.com/u/53806540"
        },
        {
          "username": "crispinhu27",
          "href": "https://github.com/crispinhu27",
          "avatar": "https://avatars.githubusercontent.com/u/353173575"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        }
      ]
    },
    {
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8008,
      "added_stars": 4537,
      "builtBy": [
        {
          "username": "multica-agent",
          "href": "https://github.com/multica-agent",
          "avatar": "https://avatars.githubusercontent.com/u/280515704"
        },
        {
          "username": "Bohan-J",
          "href": "https://github.com/Bohan-J",
          "avatar": "https://avatars.githubusercontent.com/u/52446949"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "forrestchang",
          "href": "https://github.com/forrestchang",
          "avatar": "https://avatars.githubusercontent.com/u/7857126"
        },
        {
          "username": "NevilleQingNY",
          "href": "https://github.com/NevilleQingNY",
          "avatar": "https://avatars.githubusercontent.com/u/145280634"
        }
      ]
    },
    {
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15095,
      "added_stars": 1005,
      "builtBy": [
        {
          "username": "torkelo",
          "href": "https://github.com/torkelo",
          "avatar": "https://avatars.githubusercontent.com/u/10999"
        },
        {
          "username": "bergquist",
          "href": "https://github.com/bergquist",
          "avatar": "https://avatars.githubusercontent.com/u/618863"
        },
        {
          "username": "ryantxu",
          "href": "https://github.com/ryantxu",
          "avatar": "https://avatars.githubusercontent.com/u/705951"
        },
        {
          "username": "ashharrison90",
          "href": "https://github.com/ashharrison90",
          "avatar": "https://avatars.githubusercontent.com/u/20999846"
        }
      ]
    },
    {
      "author": "cli",
      "repo": "cli",
      "avatar": "https://github.com/cli.png",
      "repo_link": "https://github.com/cli/cli",
      "desc": "GitHub’s official command line tool",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 9529,
      "added_stars": 887,
      "builtBy": [
        {
          "username": "mislav",
          "href": "https://github.com/mislav",
          "avatar": "https://avatars.githubusercontent.com/u/887"
        },
        {
          "username": "vilmibm",
          "href": "https://github.com/vilmibm",
          "avatar": "https://avatars.githubusercontent.com/u/98482"
        },
        {
          "username": "BagToad",
          "href": "https://github.com/BagToad",
          "avatar": "https://avatars.githubusercontent.com/u/47394200"
        },
        {
          "username": "williammartin",
          "href": "https://github.com/williammartin",
          "avatar": "https://avatars.githubusercontent.com/u/1611510"
        },
        {
          "username": "babakks",
          "href": "https://github.com/babakks",
          "avatar": "https://avatars.githubusercontent.com/u/36728931"
        }
      ]
    },
    {
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3679,
      "added_stars": 2074,
      "builtBy": [
        {
          "username": "bradfitz",
          "href": "https://github.com/bradfitz",
          "avatar": "https://avatars.githubusercontent.com/u/2621"
        },
        {
          "username": "danderson",
          "href": "https://github.com/danderson",
          "avatar": "https://avatars.githubusercontent.com/u/1918"
        },
        {
          "username": "raggi",
          "href": "https://github.com/raggi",
          "avatar": "https://avatars.githubusercontent.com/u/348"
        },
        {
          "username": "josharian",
          "href": "https://github.com/josharian",
          "avatar": "https://avatars.githubusercontent.com/u/67496"
        },
        {
          "username": "andrew-d",
          "href": "https://github.com/andrew-d",
          "avatar": "https://avatars.githubusercontent.com/u/1079173"
        }
      ]
    },
    {
      "author": "JuliusBrussee",
      "repo": "caveman",
      "avatar": "https://github.com/JuliusBrussee.png",
      "repo_link": "https://github.com/JuliusBrussee/caveman",
      "desc": "why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7460,
      "added_stars": 6829,
      "builtBy": [
        {
          "username": "JuliusBrussee",
          "href": "https://github.com/JuliusBrussee",
          "avatar": "https://avatars.githubusercontent.com/u/104168679"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "nikpushkarski",
          "href": "https://github.com/nikpushkarski",
          "avatar": "https://avatars.githubusercontent.com/u/11289396"
        },
        {
          "username": "AmirF194",
          "href": "https://github.com/AmirF194",
          "avatar": "https://avatars.githubusercontent.com/u/26088029"
        }
      ]
    },
    {
      "author": "google-gemini",
      "repo": "gemini-api-cli",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-api-cli",
      "desc": "An (experimental) CLI for the Gemini API",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 373,
      "added_stars": 4785,
      "builtBy": [
        {
          "username": "philschmid",
          "href": "https://github.com/philschmid",
          "avatar": "https://avatars.githubusercontent.com/u/32632186"
        },
        {
          "username": "wanlin31",
          "href": "https://github.com/wanlin31",
          "avatar": "https://avatars.githubusercontent.com/u/67486458"
        },
        {
          "username": "MarkDaoust",
          "href": "https://github.com/MarkDaoust",
          "avatar": "https://avatars.githubusercontent.com/u/1414837"
        },
        {
          "username": "LyalinDotCom",
          "href": "https://github.com/LyalinDotCom",
          "avatar": "https://avatars.githubusercontent.com/u/2363526"
        },
        {
          "username": "2ynn",
          "href": "https://github.com/2ynn",
          "avatar": "https://avatars.githubusercontent.com/u/41802320"
        }
      ]
    },
    {
      "author": "GopeedLab",
      "repo": "gopeed",
      "avatar": "https://github.com/GopeedLab.png",
      "repo_link": "https://github.com/GopeedLab/gopeed",
      "desc": "A fast, modern download manager for HTTP, BitTorrent, Magnet, HlS(m3u8), FTP and ed2k. Cross-platform, built with Golang and Flutter.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1977,
      "added_stars": 2448,
      "builtBy": [
        {
          "username": "monkeyWie",
          "href": "https://github.com/monkeyWie",
          "avatar": "https://avatars.githubusercontent.com/u/13160176"
        },
        {
          "username": "pugaizai",
          "href": "https://github.com/pugaizai",
          "avatar": "https://avatars.githubusercontent.com/u/85693457"
        },
        {
          "username": "hugetiny",
          "href": "https://github.com/hugetiny",
          "avatar": "https://avatars.githubusercontent.com/u/19659202"
        },
        {
          "username": "ElliotCHEN37",
          "href": "https://github.com/ElliotCHEN37",
          "avatar": "https://avatars.githubusercontent.com/u/109361374"
        }
      ]
    },
    {
      "author": "avelino",
      "repo": "awesome-go",
      "avatar": "https://github.com/avelino.png",
      "repo_link": "https://github.com/avelino/awesome-go",
      "desc": "A curated list of awesome Go frameworks, libraries and software",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 13866,
      "added_stars": 6213,
      "builtBy": [
        {
          "username": "avelino",
          "href": "https://github.com/avelino",
          "avatar": "https://avatars.githubusercontent.com/u/31996"
        },
        {
          "username": "mholt",
          "href": "https://github.com/mholt",
          "avatar": "https://avatars.githubusercontent.com/u/1128849"
        },
        {
          "username": "kirillDanshin",
          "href": "https://github.com/kirillDanshin",
          "avatar": "https://avatars.githubusercontent.com/u/9026581"
        },
        {
          "username": "dmitshur",
          "href": "https://github.com/dmitshur",
          "avatar": "https://avatars.githubusercontent.com/u/1924134"
        },
        {
          "username": "kazhuravlev",
          "href": "https://github.com/kazhuravlev",
          "avatar": "https://avatars.githubusercontent.com/u/7666955"
        }
      ]
    },
    {
      "author": "goharbor",
      "repo": "harbor",
      "avatar": "https://github.com/goharbor.png",
      "repo_link": "https://github.com/goharbor/harbor",
      "desc": "Harbor is a CNCF graduated open-source container registry to manage container images and other OCI artifacts securely with policies, role-based access control, vulnerability scans and signing.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5503,
      "added_stars": 534,
      "builtBy": [
        {
          "username": "ywk253100",
          "href": "https://github.com/ywk253100",
          "avatar": "https://avatars.githubusercontent.com/u/5835782"
        },
        {
          "username": "reasonerjt",
          "href": "https://github.com/reasonerjt",
          "avatar": "https://avatars.githubusercontent.com/u/2390463"
        },
        {
          "username": "wy65701436",
          "href": "https://github.com/wy65701436",
          "avatar": "https://avatars.githubusercontent.com/u/2841473"
        },
        {
          "username": "steven-zou",
          "href": "https://github.com/steven-zou",
          "avatar": "https://avatars.githubusercontent.com/u/5753287"
        },
        {
          "username": "wknet123",
          "href": "https://github.com/wknet123",
          "avatar": "https://avatars.githubusercontent.com/u/5027302"
        }
      ]
    },
    {
      "author": "tailscale",
      "repo": "tailcat",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailcat",
      "desc": "like netcat, but over Tailscale's data plane, without Tailscale's control plane",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 599,
      "added_stars": 2545,
      "builtBy": [
        {
          "username": "bradfitz",
          "href": "https://github.com/bradfitz",
          "avatar": "https://avatars.githubusercontent.com/u/2621"
        },
        {
          "username": "danderson",
          "href": "https://github.com/danderson",
          "avatar": "https://avatars.githubusercontent.com/u/1918"
        },
        {
          "username": "andrew-d",
          "href": "https://github.com/andrew-d",
          "avatar": "https://avatars.githubusercontent.com/u/1079173"
        },
        {
          "username": "raggi",
          "href": "https://github.com/raggi",
          "avatar": "https://avatars.githubusercontent.com/u/348"
        },
        {
          "username": "jwhited",
          "href": "https://github.com/jwhited",
          "avatar": "https://avatars.githubusercontent.com/u/10344482"
        }
      ]
    },
    {
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2695,
      "added_stars": 1265,
      "builtBy": [
        {
          "username": "kradalby",
          "href": "https://github.com/kradalby",
          "avatar": "https://avatars.githubusercontent.com/u/98431"
        },
        {
          "username": "juanfont",
          "href": "https://github.com/juanfont",
          "avatar": "https://avatars.githubusercontent.com/u/181059"
        },
        {
          "username": "nblock",
          "href": "https://github.com/nblock",
          "avatar": "https://avatars.githubusercontent.com/u/131119"
        }
      ]
    },
    {
      "author": "tinygo-org",
      "repo": "tinygo",
      "avatar": "https://github.com/tinygo-org.png",
      "repo_link": "https://github.com/tinygo-org/tinygo",
      "desc": "Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1161,
      "added_stars": 350,
      "builtBy": [
        {
          "username": "aykevl",
          "href": "https://github.com/aykevl",
          "avatar": "https://avatars.githubusercontent.com/u/729697"
        },
        {
          "username": "deadprogram",
          "href": "https://github.com/deadprogram",
          "avatar": "https://avatars.githubusercontent.com/u/5520"
        },
        {
          "username": "davecheney",
          "href": "https://github.com/davecheney",
          "avatar": "https://avatars.githubusercontent.com/u/7171"
        },
        {
          "username": "dgryski",
          "href": "https://github.com/dgryski",
          "avatar": "https://avatars.githubusercontent.com/u/970862"
        },
        {
          "username": "jakebailey",
          "href": "https://github.com/jakebailey",
          "avatar": "https://avatars.githubusercontent.com/u/5341706"
        }
      ]
    },
    {
      "author": "fluxcd",
      "repo": "flux2",
      "avatar": "https://github.com/fluxcd.png",
      "repo_link": "https://github.com/fluxcd/flux2",
      "desc": "Open and extensible continuous delivery solution for Kubernetes. Powered by GitOps Toolkit.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 850,
      "added_stars": 335,
      "builtBy": [
        {
          "username": "stefanprodan",
          "href": "https://github.com/stefanprodan",
          "avatar": "https://avatars.githubusercontent.com/u/3797675"
        },
        {
          "username": "hiddeco",
          "href": "https://github.com/hiddeco",
          "avatar": "https://avatars.githubusercontent.com/u/10063039"
        },
        {
          "username": "matheuscscp",
          "href": "https://github.com/matheuscscp",
          "avatar": "https://avatars.githubusercontent.com/u/2975506"
        },
        {
          "username": "fluxcdbot",
          "href": "https://github.com/fluxcdbot",
          "avatar": "https://avatars.githubusercontent.com/u/53427796"
        }
      ]
    },
    {
      "author": "netdata",
      "repo": "netdata",
      "avatar": "https://github.com/netdata.png",
      "repo_link": "https://github.com/netdata/netdata",
      "desc": "Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6772,
      "added_stars": 622,
      "builtBy": [
        {
          "username": "ktsaou",
          "href": "https://github.com/ktsaou",
          "avatar": "https://avatars.githubusercontent.com/u/2662304"
        },
        {
          "username": "netdatabot",
          "href": "https://github.com/netdatabot",
          "avatar": "https://avatars.githubusercontent.com/u/43409846"
        },
        {
          "username": "ilyam8",
          "href": "https://github.com/ilyam8",
          "avatar": "https://avatars.githubusercontent.com/u/22274335"
        },
        {
          "username": "stelfrag",
          "href": "https://github.com/stelfrag",
          "avatar": "https://avatars.githubusercontent.com/u/52996999"
        },
        {
          "username": "Ferroin",
          "href": "https://github.com/Ferroin",
          "avatar": "https://avatars.githubusercontent.com/u/905151"
        }
      ]
    },
    {
      "author": "jiwoochris",
      "repo": "artex-global",
      "avatar": "https://github.com/jiwoochris.png",
      "repo_link": "https://github.com/jiwoochris/artex-global",
      "desc": "Global edition of ARTEX — an LLM multi-agent autonomous penetration-testing framework. English default, switchable to Korean/Chinese/Spanish/Japanese. For authorized, defensive and detection use only. (upstream: Autumn-27/ARTEX, AGPL-3.0)",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4728,
      "added_stars": 2913,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Autumn-27",
          "href": "https://github.com/Autumn-27",
          "avatar": "https://avatars.githubusercontent.com/u/53844290"
        },
        {
          "username": "jiwoochris",
          "href": "https://github.com/jiwoochris",
          "avatar": "https://avatars.githubusercontent.com/u/83687471"
        },
        {
          "username": "neouks",
          "href": "https://github.com/neouks",
          "avatar": "https://avatars.githubusercontent.com/u/26845888"
        },
        {
          "username": "RuoJi6",
          "href": "https://github.com/RuoJi6",
          "avatar": "https://avatars.githubusercontent.com/u/79234113"
        }
      ]
    },
    {
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1083,
      "added_stars": 1290,
      "builtBy": [
        {
          "username": "knqyf263",
          "href": "https://github.com/knqyf263",
          "avatar": "https://avatars.githubusercontent.com/u/2253692"
        },
        {
          "username": "DmitriyLewen",
          "href": "https://github.com/DmitriyLewen",
          "avatar": "https://avatars.githubusercontent.com/u/91113035"
        },
        {
          "username": "nikpivkin",
          "href": "https://github.com/nikpivkin",
          "avatar": "https://avatars.githubusercontent.com/u/100182843"
        },
        {
          "username": "simar7",
          "href": "https://github.com/simar7",
          "avatar": "https://avatars.githubusercontent.com/u/1254783"
        }
      ]
    },
    {
      "author": "charmbracelet",
      "repo": "crush",
      "avatar": "https://github.com/charmbracelet.png",
      "repo_link": "https://github.com/charmbracelet/crush",
      "desc": "Glamourous agentic coding for all 💘",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2430,
      "added_stars": 748,
      "builtBy": [
        {
          "username": "kujtimiihoxha",
          "href": "https://github.com/kujtimiihoxha",
          "avatar": "https://avatars.githubusercontent.com/u/14311743"
        },
        {
          "username": "andreynering",
          "href": "https://github.com/andreynering",
          "avatar": "https://avatars.githubusercontent.com/u/7011819"
        },
        {
          "username": "meowgorithm",
          "href": "https://github.com/meowgorithm",
          "avatar": "https://avatars.githubusercontent.com/u/25087"
        },
        {
          "username": "taciturnaxolotl",
          "href": "https://github.com/taciturnaxolotl",
          "avatar": "https://avatars.githubusercontent.com/u/92754843"
        },
        {
          "username": "charmcli",
          "href": "https://github.com/charmcli",
          "avatar": "https://avatars.githubusercontent.com/u/124303983"
        }
      ]
    },
    {
      "author": "syncthing",
      "repo": "syncthing",
      "avatar": "https://github.com/syncthing.png",
      "repo_link": "https://github.com/syncthing/syncthing",
      "desc": "Open Source Continuous File Synchronization",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5684,
      "added_stars": 1641,
      "builtBy": [
        {
          "username": "calmh",
          "href": "https://github.com/calmh",
          "avatar": "https://avatars.githubusercontent.com/u/125426"
        },
        {
          "username": "AudriusButkevicius",
          "href": "https://github.com/AudriusButkevicius",
          "avatar": "https://avatars.githubusercontent.com/u/1144861"
        },
        {
          "username": "imsodin",
          "href": "https://github.com/imsodin",
          "avatar": "https://avatars.githubusercontent.com/u/15955093"
        },
        {
          "username": "st-release",
          "href": "https://github.com/st-release",
          "avatar": "https://avatars.githubusercontent.com/u/14043830"
        },
        {
          "username": "tomasz1986",
          "href": "https://github.com/tomasz1986",
          "avatar": "https://avatars.githubusercontent.com/u/5626656"
        }
      ]
    }
  ]
}
- Fetching feeds...
{
  "source": "github",
  "since": "monthly",
  "language": "python",
  "items": [
    {
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 87 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3629,
      "added_stars": 31430,
      "builtBy": [
        {
          "username": "elementalsouls",
          "href": "https://github.com/elementalsouls",
          "avatar": "https://avatars.githubusercontent.com/u/49252733"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "injectifytest",
          "href": "https://github.com/injectifytest",
          "avatar": "https://avatars.githubusercontent.com/u/66463177"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        }
      ]
    },
    {
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7733,
      "added_stars": 17109,
      "builtBy": [
        {
          "username": "mvanhorn",
          "href": "https://github.com/mvanhorn",
          "avatar": "https://avatars.githubusercontent.com/u/455140"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "tmchow",
          "href": "https://github.com/tmchow",
          "avatar": "https://avatars.githubusercontent.com/u/517103"
        },
        {
          "username": "iliaal",
          "href": "https://github.com/iliaal",
          "avatar": "https://avatars.githubusercontent.com/u/158724"
        }
      ]
    },
    {
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6832,
      "added_stars": 15649,
      "builtBy": [
        {
          "username": "yuh-yang",
          "href": "https://github.com/yuh-yang",
          "avatar": "https://avatars.githubusercontent.com/u/43330997"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "AiMiDi",
          "href": "https://github.com/AiMiDi",
          "avatar": "https://avatars.githubusercontent.com/u/76622021"
        },
        {
          "username": "omerarslan0",
          "href": "https://github.com/omerarslan0",
          "avatar": "https://avatars.githubusercontent.com/u/76780961"
        },
        {
          "username": "hito0512",
          "href": "https://github.com/hito0512",
          "avatar": "https://avatars.githubusercontent.com/u/26110883"
        }
      ]
    },
    {
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10116,
      "added_stars": 6440,
      "builtBy": [
        {
          "username": "p-e-w",
          "href": "https://github.com/p-e-w",
          "avatar": "https://avatars.githubusercontent.com/u/2702526"
        },
        {
          "username": "Vinay-Umrethe",
          "href": "https://github.com/Vinay-Umrethe",
          "avatar": "https://avatars.githubusercontent.com/u/175500353"
        },
        {
          "username": "anrp",
          "href": "https://github.com/anrp",
          "avatar": "https://avatars.githubusercontent.com/u/1325515"
        },
        {
          "username": "spikymoth",
          "href": "https://github.com/spikymoth",
          "avatar": "https://avatars.githubusercontent.com/u/133602907"
        }
      ]
    },
    {
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24485,
      "added_stars": 13113,
      "builtBy": [
        {
          "username": "rlancemartin",
          "href": "https://github.com/rlancemartin",
          "avatar": "https://avatars.githubusercontent.com/u/122662504"
        },
        {
          "username": "klazuka",
          "href": "https://github.com/klazuka",
          "avatar": "https://avatars.githubusercontent.com/u/84525"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cj-ant",
          "href": "https://github.com/cj-ant",
          "avatar": "https://avatars.githubusercontent.com/u/286490957"
        },
        {
          "username": "ericharmeling",
          "href": "https://github.com/ericharmeling",
          "avatar": "https://avatars.githubusercontent.com/u/27286675"
        }
      ]
    },
    {
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10066,
      "added_stars": 11949,
      "builtBy": [
        {
          "username": "jingyaogong",
          "href": "https://github.com/jingyaogong",
          "avatar": "https://avatars.githubusercontent.com/u/62287848"
        },
        {
          "username": "iomgaa-ycz",
          "href": "https://github.com/iomgaa-ycz",
          "avatar": "https://avatars.githubusercontent.com/u/124225682"
        },
        {
          "username": "Linxiushen",
          "href": "https://github.com/Linxiushen",
          "avatar": "https://avatars.githubusercontent.com/u/142557582"
        },
        {
          "username": "VoyagerXvoyagerx",
          "href": "https://github.com/VoyagerXvoyagerx",
          "avatar": "https://avatars.githubusercontent.com/u/67947949"
        },
        {
          "username": "basil-k-aji-dev",
          "href": "https://github.com/basil-k-aji-dev",
          "avatar": "https://avatars.githubusercontent.com/u/70605804"
        }
      ]
    },
    {
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1335,
      "added_stars": 9967,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "kajisho5",
          "href": "https://github.com/kajisho5",
          "avatar": "https://avatars.githubusercontent.com/u/20648875"
        },
        {
          "username": "Ethereal49",
          "href": "https://github.com/Ethereal49",
          "avatar": "https://avatars.githubusercontent.com/u/128294874"
        }
      ]
    },
    {
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7915,
      "added_stars": 5009,
      "builtBy": [
        {
          "username": "danielhanchen",
          "href": "https://github.com/danielhanchen",
          "avatar": "https://avatars.githubusercontent.com/u/23090290"
        },
        {
          "username": "shimmyshimmer",
          "href": "https://github.com/shimmyshimmer",
          "avatar": "https://avatars.githubusercontent.com/u/107991372"
        },
        {
          "username": "NilayYadav",
          "href": "https://github.com/NilayYadav",
          "avatar": "https://avatars.githubusercontent.com/u/118994073"
        },
        {
          "username": "oobabooga",
          "href": "https://github.com/oobabooga",
          "avatar": "https://avatars.githubusercontent.com/u/112222186"
        }
      ]
    },
    {
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2478,
      "added_stars": 2306,
      "builtBy": [
        {
          "username": "jundot",
          "href": "https://github.com/jundot",
          "avatar": "https://avatars.githubusercontent.com/u/64250138"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cfbraun",
          "href": "https://github.com/cfbraun",
          "avatar": "https://avatars.githubusercontent.com/u/6842433"
        },
        {
          "username": "LXD-8",
          "href": "https://github.com/LXD-8",
          "avatar": "https://avatars.githubusercontent.com/u/308763019"
        }
      ]
    },
    {
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2312,
      "added_stars": 5587,
      "builtBy": [
        {
          "username": "ethanplusai",
          "href": "https://github.com/ethanplusai",
          "avatar": "https://avatars.githubusercontent.com/u/249879463"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "gabrielaoimevbore-beep",
          "href": "https://github.com/gabrielaoimevbore-beep",
          "avatar": "https://avatars.githubusercontent.com/u/324858924"
        },
        {
          "username": "thekasyap",
          "href": "https://github.com/thekasyap",
          "avatar": "https://avatars.githubusercontent.com/u/113460291"
        },
        {
          "username": "xiaoheiai4719-collab",
          "href": "https://github.com/xiaoheiai4719-collab",
          "avatar": "https://avatars.githubusercontent.com/u/336808523"
        }
      ]
    },
    {
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2179,
      "added_stars": 1744,
      "builtBy": [
        {
          "username": "dkundel-openai",
          "href": "https://github.com/dkundel-openai",
          "avatar": "https://avatars.githubusercontent.com/u/200841172"
        },
        {
          "username": "gverma-openai",
          "href": "https://github.com/gverma-openai",
          "avatar": "https://avatars.githubusercontent.com/u/235382312"
        },
        {
          "username": "vb-openai",
          "href": "https://github.com/vb-openai",
          "avatar": "https://avatars.githubusercontent.com/u/250380837"
        },
        {
          "username": "ae-openai",
          "href": "https://github.com/ae-openai",
          "avatar": "https://avatars.githubusercontent.com/u/173195103"
        },
        {
          "username": "quuu",
          "href": "https://github.com/quuu",
          "avatar": "https://avatars.githubusercontent.com/u/32676955"
        }
      ]
    },
    {
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6516,
      "added_stars": 11858,
      "builtBy": [
        {
          "username": "blader",
          "href": "https://github.com/blader",
          "avatar": "https://avatars.githubusercontent.com/u/1672"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "mvanhorn",
          "href": "https://github.com/mvanhorn",
          "avatar": "https://avatars.githubusercontent.com/u/455140"
        },
        {
          "username": "Scott-Emberson",
          "href": "https://github.com/Scott-Emberson",
          "avatar": "https://avatars.githubusercontent.com/u/8268155"
        },
        {
          "username": "iglm",
          "href": "https://github.com/iglm",
          "avatar": "https://avatars.githubusercontent.com/u/26327140"
        }
      ]
    },
    {
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2626,
      "added_stars": 2799,
      "builtBy": [
        {
          "username": "bradautomates",
          "href": "https://github.com/bradautomates",
          "avatar": "https://avatars.githubusercontent.com/u/186665980"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17305,
      "added_stars": 14702,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "viettranx",
          "href": "https://github.com/viettranx",
          "avatar": "https://avatars.githubusercontent.com/u/3197896"
        },
        {
          "username": "mrgoonie",
          "href": "https://github.com/mrgoonie",
          "avatar": "https://avatars.githubusercontent.com/u/6857382"
        },
        {
          "username": "clark-cant",
          "href": "https://github.com/clark-cant",
          "avatar": "https://avatars.githubusercontent.com/u/127024890"
        },
        {
          "username": "fivvvvvv",
          "href": "https://github.com/fivvvvvv",
          "avatar": "https://avatars.githubusercontent.com/u/45848842"
        }
      ]
    },
    {
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 476,
      "added_stars": 588,
      "builtBy": [
        {
          "username": "svc-idee-bot",
          "href": "https://github.com/svc-idee-bot",
          "avatar": "https://avatars.githubusercontent.com/u/116660077"
        },
        {
          "username": "actions-user",
          "href": "https://github.com/actions-user",
          "avatar": "https://avatars.githubusercontent.com/u/65916846"
        },
        {
          "username": "hsinghbisht-sfdc",
          "href": "https://github.com/hsinghbisht-sfdc",
          "avatar": "https://avatars.githubusercontent.com/u/235436070"
        },
        {
          "username": "k-j-kim",
          "href": "https://github.com/k-j-kim",
          "avatar": "https://avatars.githubusercontent.com/u/17989954"
        },
        {
          "username": "gbockus-sf",
          "href": "https://github.com/gbockus-sf",
          "avatar": "https://avatars.githubusercontent.com/u/76090802"
        }
      ]
    },
    {
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3720,
      "added_stars": 4995,
      "builtBy": [
        {
          "username": "ahujasid",
          "href": "https://github.com/ahujasid",
          "avatar": "https://avatars.githubusercontent.com/u/11807284"
        },
        {
          "username": "ElgoogUdiab",
          "href": "https://github.com/ElgoogUdiab",
          "avatar": "https://avatars.githubusercontent.com/u/28426666"
        },
        {
          "username": "earthtojake",
          "href": "https://github.com/earthtojake",
          "avatar": "https://avatars.githubusercontent.com/u/10742417"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "siddikisahil47",
          "href": "https://github.com/siddikisahil47",
          "avatar": "https://avatars.githubusercontent.com/u/134954614"
        }
      ]
    },
    {
      "author": "tradermonty",
      "repo": "claude-trading-skills",
      "avatar": "https://github.com/tradermonty.png",
      "repo_link": "https://github.com/tradermonty/claude-trading-skills",
      "desc": "Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1617,
      "added_stars": 4314,
      "builtBy": [
        {
          "username": "tradermonty",
          "href": "https://github.com/tradermonty",
          "avatar": "https://avatars.githubusercontent.com/u/205491838"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "pinewhite",
          "href": "https://github.com/pinewhite",
          "avatar": "https://avatars.githubusercontent.com/u/141511080"
        },
        {
          "username": "charlie-morrison",
          "href": "https://github.com/charlie-morrison",
          "avatar": "https://avatars.githubusercontent.com/u/271589886"
        }
      ]
    },
    {
      "author": "Jakeschincariol",
      "repo": "instagram-agent-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/instagram-agent-skill",
      "desc": "Thirteen Claude skills that run an Instagram account: Reels off 26 scored hook formulas, a viral research skill, a caption linter, and a humanizer. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2172,
      "added_stars": 6734,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Jakeschincariol",
          "href": "https://github.com/Jakeschincariol",
          "avatar": "https://avatars.githubusercontent.com/u/196724947"
        }
      ]
    },
    {
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 62568,
      "added_stars": 10985,
      "builtBy": [
        {
          "username": "teknium1",
          "href": "https://github.com/teknium1",
          "avatar": "https://avatars.githubusercontent.com/u/127238744"
        },
        {
          "username": "kshitijk4poor",
          "href": "https://github.com/kshitijk4poor",
          "avatar": "https://avatars.githubusercontent.com/u/82637225"
        },
        {
          "username": "OutThisLife",
          "href": "https://github.com/OutThisLife",
          "avatar": "https://avatars.githubusercontent.com/u/770929"
        },
        {
          "username": "c2h5oh",
          "href": "https://github.com/c2h5oh",
          "avatar": "https://avatars.githubusercontent.com/u/446070"
        },
        {
          "username": "BearHuddleston",
          "href": "https://github.com/BearHuddleston",
          "avatar": "https://avatars.githubusercontent.com/u/196404565"
        }
      ]
    },
    {
      "author": "yt-dlp",
      "repo": "yt-dlp",
      "avatar": "https://github.com/yt-dlp.png",
      "repo_link": "https://github.com/yt-dlp/yt-dlp",
      "desc": "A feature-rich command-line audio/video downloader",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 19214,
      "added_stars": 8219,
      "builtBy": [
        {
          "username": "dstftw",
          "href": "https://github.com/dstftw",
          "avatar": "https://avatars.githubusercontent.com/u/1908898"
        },
        {
          "username": "phihag",
          "href": "https://github.com/phihag",
          "avatar": "https://avatars.githubusercontent.com/u/779568"
        },
        {
          "username": "pukkandan",
          "href": "https://github.com/pukkandan",
          "avatar": "https://avatars.githubusercontent.com/u/6623388"
        },
        {
          "username": "remitamine",
          "href": "https://github.com/remitamine",
          "avatar": "https://avatars.githubusercontent.com/u/10879694"
        },
        {
          "username": "jaimeMF",
          "href": "https://github.com/jaimeMF",
          "avatar": "https://avatars.githubusercontent.com/u/1239727"
        }
      ]
    }
  ]
}
- Fetching feeds...
{
  "source": "echojs",
  "sort": "latest",
  "items": [
    {
      "title": "Java and JavaScript are similar, actually",
      "url": "https://evanhahn.com/java-and-javascript-are-similar-actually",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-12T22:36:48.000Z"
    },
    {
      "title": "We tested View Transitions and Speculation Rules. Here's why we rolled them back",
      "url": "https://dev.to/subito/we-tested-view-transitions-and-speculation-rules-heres-why-we-rolled-them-back-18lp",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-11T16:35:16.000Z"
    },
    {
      "title": "10 Logic Puzzles Every Developer Should Try",
      "url": "https://frontendcurated.curated.co/issues/4",
      "upvotes": "1",
      "comments": "1",
      "created": "2026-12-10T17:21:57.000Z"
    },
    {
      "title": "Turn the five Platonic solids in 3D, show their duals, read their measurements",
      "url": "https://github.com/evoluteur/platonic-solids",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-08T04:33:31.000Z"
    },
    {
      "title": "Why Node.js and TypeScript Are Great for REST APIs",
      "url": "https://frontendcurated.curated.co/issues/3",
      "upvotes": "2",
      "comments": "1",
      "created": "2026-12-04T00:14:55.000Z"
    },
    {
      "title": "Hidden Form Fields Can Still End Up in Your API Requests",
      "url": "https://reactdevelopment.substack.com/p/hidden-form-fields-can-still-end",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-02T22:13:22.000Z"
    },
    {
      "title": "React Transitions, useDeferredValue and Suspense Explained",
      "url": "https://reactdevelopment.substack.com/p/react-transitions-usedeferredvalue",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-25T19:39:40.000Z"
    },
    {
      "title": "State of JavaScript Survey 2026",
      "url": "https://survey.devographics.com/en-US/survey/state-of-js/2026",
      "upvotes": "2",
      "comments": "0",
      "created": "2026-11-25T19:12:13.000Z"
    },
    {
      "title": "Lightfin: A lightweight, TradingView price chart alternative",
      "url": "https://lightfin.io/",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-25T18:37:39.000Z"
    },
    {
      "title": "Maze-Maker: Square, circle, triangle, hexagon, star and heart mazes with seven algorithms",
      "url": "https://github.com/evoluteur/maze-maker",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-25T04:17:15.000Z"
    }
  ]
}
```

## 3. What Builders Are Shipping/Discussing

**Query:** What are builders shipping and discussing right now?

**Command:**
```bash
node bin/main.js --json devto -s top -c 10 ; node bin/main.js --json lobsters -s newest -c 10 ; node bin/main.js --json news -t 10
```

**Output:**
```text
- Fetching feeds...
{
  "source": "devto",
  "tag": null,
  "sort": "top",
  "items": [
    {
      "title": "How SynthID hides a watermark in AI text (and why it skips code)",
      "description": "A couple of years ago you could catch AI images by counting fingers. Models got better, and people...",
      "url": "https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d",
      "tags": "ai, gemini, machinelearning, python",
      "reactions": 15,
      "comments": 3,
      "reading_time": 7,
      "author": "annthurium"
    },
    {
      "title": "What Happens When 1,000 People Show Up?",
      "description": "Hi friends! 👋   Episode 2 of the CodeNewbie Podcast is out 🎉 and this one answers a question I hear...",
      "url": "https://dev.to/codenewbie/what-happens-when-1000-people-show-up-1a5m",
      "tags": "codenewbie, webperf, podcast, beginners",
      "reactions": 29,
      "comments": 2,
      "reading_time": 5,
      "author": "lolocoding"
    },
    {
      "title": "Does a Second Gemini Agent Improve Travel Disruption Triage?",
      "description": "A 45-minute delay should trigger an alert in my synthetic travel policy. A 44-minute delay should...",
      "url": "https://dev.to/gde/does-a-second-gemini-agent-improve-travel-disruption-triage-72e",
      "tags": "ai, gemini, testing, typescript",
      "reactions": 24,
      "comments": 9,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 91,
      "comments": 17,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "How to generate a parallax game with Gemini Nano Banana and Antigravity",
      "description": "Building a 16-bit parallax game using Gemini Nano Banana 3 SVG layering and Google Antigravity.",
      "url": "https://dev.to/googleai/how-to-generate-a-parallax-game-with-gemini-nano-banana-and-antigravity-5djg",
      "tags": "gemini, antigravity, nanobanana, gamedev",
      "reactions": 11,
      "comments": 1,
      "reading_time": 17,
      "author": "picardparis"
    },
    {
      "title": "No Flights Found, or Did One Search Source Never Answer?",
      "description": "Two flight searches produced the same empty array. In one, both catalogs had answered and found...",
      "url": "https://dev.to/gde/no-flights-found-or-did-one-search-source-never-answer-3ne2",
      "tags": "testing, ai, typescript, webdev",
      "reactions": 29,
      "comments": 35,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "A multicloud control tower for AI agents: Backstage, AGNTCY and auto-discovery",
      "description": "AI agents appear in many places at once. We find them from the root of each cloud, publish them to a federated AGNTCY directory, and govern them from Backstage with Git as the desired state: four planes, one control tower, across Google Cloud and Azure.",
      "url": "https://dev.to/gde/a-multicloud-control-tower-for-ai-agents-backstage-agntcy-and-auto-discovery-12dn",
      "tags": "googlecloud, azure, ai, architecture",
      "reactions": 16,
      "comments": 1,
      "reading_time": 15,
      "author": "migas_moreno"
    },
    {
      "title": "Twenty Runs per Case: Evaluating the Agents of an ADK Research Loop With adk eval",
      "description": "Evalsets for the researcher, judge and content builder of Google's multi-agent codelab, run 20 times per case on google-adk 2.16.1, with every count computed in code and a 95% range on every pass rate.",
      "url": "https://dev.to/gde/twenty-runs-per-case-evaluating-the-agents-of-an-adk-research-loop-with-adk-eval-5eid",
      "tags": "adk, gemini, python, ai",
      "reactions": 24,
      "comments": 15,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Gemini Decision 2 vs Gemini Decision 1: Same Price, Sharper Answers",
      "description": "Gemini Decision 2 replaces Decision 1 on the Gemini Decisions API at the same price. Six benchmark runs per model on 48 labelled support tickets, a 1 to 100 question latency test, new confidence cutoffs, and an ADK agent switched over and tested in the terminal and the web UI.",
      "url": "https://dev.to/gde/gemini-decision-2-vs-gemini-decision-1-same-price-sharper-answers-124j",
      "tags": "gemini, adk, ai, machinelearning",
      "reactions": 30,
      "comments": 4,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "Co-Researching Chemo Neuropathy for My Family with Gemini and Antigravity",
      "description": "Using AI swarms and physics simulation to find practical chemo-care choices    Before my family...",
      "url": "https://dev.to/gde/co-researching-chemo-neuropathy-for-my-family-with-gemini-and-antigravity-24o6",
      "tags": "ai, gemini, antigravity, science",
      "reactions": 16,
      "comments": 7,
      "reading_time": 78,
      "author": "tanaike"
    }
  ]
}
- Fetching feeds...
{
  "source": "lobsters",
  "sort": "newest",
  "tag": null,
  "items": [
    {
      "title": "Making a tiny FPGA + MCU SoM",
      "url": "https://serd.es/2026/12/17/Making-a-tiny-FPGA-MCU-SoM.html",
      "score": 2,
      "comments": 0,
      "tags": [
        "hardware"
      ],
      "id": "dvpzf1"
    },
    {
      "title": "Enforcing causally-ordered message delivery on the sender’s side",
      "url": "https://decomposition.al/blog/2023/01/18/enforcing-causally-ordered-message-delivery-on-the-senders-side/",
      "score": 3,
      "comments": 2,
      "tags": [
        "distributed"
      ],
      "id": "kmf9sr"
    },
    {
      "title": "Expanding proc macros without executing them · Rust Glancer",
      "url": "https://rust-glancer.github.io/blog/expanding-proc-macros-without-executing-them/",
      "score": 2,
      "comments": 0,
      "tags": [
        "rust"
      ],
      "id": "vbsxdt"
    },
    {
      "title": "HyprBSD - FreeBSD with pre-configured Hyprland",
      "url": "https://hyprbsd.org/",
      "score": -2,
      "comments": 0,
      "tags": [
        "freebsd"
      ],
      "id": "z1ftpu"
    },
    {
      "title": "bpath: Span-Independent and Exact Bucket Queues for Bounded Multi-Source Relaxation",
      "url": "https://zenodo.org/records/25328478",
      "score": -1,
      "comments": 0,
      "tags": [
        "c",
        "math",
        "practices"
      ],
      "id": "tsyvek"
    },
    {
      "title": "Renovate celebrates its 10th anniversary",
      "url": "https://www.mend.io/blog/mend-renovate-10th-anniversary/",
      "score": 4,
      "comments": 0,
      "tags": [
        "release"
      ],
      "id": "u1kntt"
    },
    {
      "title": "Go, 256-bit ECC, and Post-Quantum Cryptography",
      "url": "https://go.dev/blog/go-256ecc-pqc",
      "score": 7,
      "comments": 0,
      "tags": [
        "cryptography",
        "go"
      ],
      "id": "svsxo4"
    },
    {
      "title": "5 years and 100Gb of offline web browsing",
      "url": "https://ploum.net/2026-12-17-5years-offpunk.html",
      "score": 12,
      "comments": 0,
      "tags": [
        "browsers",
        "web"
      ],
      "id": "fwhrhu"
    },
    {
      "title": "macOS securityd hands the System keychain master key to any process",
      "url": "https://seriot.ch/security/macos_securityd_system.html",
      "score": 11,
      "comments": 0,
      "tags": [
        "mac",
        "security"
      ],
      "id": "qfliod"
    },
    {
      "title": "Advent of Kludge",
      "url": "https://aoeu.us/advent-of-kludge/",
      "score": 6,
      "comments": 3,
      "tags": [
        "programming",
        "satire",
        "show"
      ],
      "id": "exmgsj"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "so-cal-schemer",
      "descendants": 26,
      "id": 50947153,
      "kids": [
        50947355,
        50947325,
        50947430,
        50947481,
        50947577,
        50947512,
        50947409,
        50947622,
        50947413,
        50947604,
        50947521,
        50947470,
        50947448,
        50947403,
        50947476,
        50947558,
        50947417
      ],
      "score": 95,
      "text": "Previously: <i>Show HN: Meet.hn – Meet the Hacker News community in your city</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=41539125\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=41539125</a> - Sept 2024 (372 comments)",
      "time": 1797569730,
      "title": "The Hacker News community in your city",
      "type": "story",
      "url": "https://meet.hn"
    },
    {
      "by": "terramex",
      "descendants": 317,
      "id": 50940325,
      "kids": [
        50940616,
        50942112,
        50939210,
        50943839,
        50942137,
        50944576,
        50938589,
        50939587,
        50941843,
        50939524,
        50940581,
        50940197,
        50938419,
        50942983,
        50939000,
        50942069,
        50941769,
        50938128,
        50938436,
        50943869,
        50942531,
        50939603,
        50940385,
        50943973,
        50939669,
        50940832,
        50944082,
        50943870,
        50943202,
        50946467,
        50940850,
        50944878,
        50943525,
        50943636,
        50938051,
        50940288,
        50942091,
        50940675,
        50941329,
        50946703,
        50942068,
        50942742,
        50940383,
        50938615,
        50945416,
        50939440,
        50939743,
        50938155,
        50944122,
        50943212,
        50941483,
        50938826,
        50946896,
        50946529,
        50945882,
        50945843,
        50938817,
        50941741,
        50939948,
        50947313,
        50947308,
        50939447,
        50941212,
        50938849,
        50943472,
        50938003,
        50941392
      ],
      "score": 1189,
      "time": 1797532437,
      "title": "Mistral 5 Nano and Flash",
      "type": "story",
      "url": "https://mistral.ai/news/mistral-5/"
    },
    {
      "by": "laurex",
      "descendants": 393,
      "id": 50936183,
      "kids": [
        50937964,
        50936784,
        50945575,
        50940028,
        50939431,
        50936773,
        50937160,
        50938844,
        50942079,
        50937935,
        50946023,
        50938489,
        50942104,
        50939575,
        50947341,
        50940852,
        50946721,
        50940242,
        50936303,
        50937936,
        50940726,
        50938343,
        50941251,
        50942418,
        50943942,
        50937855,
        50945058,
        50936692,
        50938957,
        50937978,
        50936524,
        50936873,
        50936556,
        50936859,
        50936297,
        50947340,
        50940919,
        50939649,
        50947281,
        50937650,
        50946110,
        50941640,
        50943227,
        50937981,
        50943075,
        50945570,
        50943644,
        50938985,
        50947024,
        50946504,
        50938471,
        50937659,
        50937559,
        50943970,
        50941377,
        50940102,
        50945027,
        50939583,
        50936959,
        50939907,
        50940098,
        50939301,
        50944983,
        50938647,
        50938851,
        50942048,
        50947110,
        50946571,
        50937579,
        50943991,
        50937533,
        50942135,
        50936962,
        50937804,
        50938932,
        50936803
      ],
      "score": 1412,
      "text": "See also <a href=\"https:&#x2F;&#x2F;www.michaelgeist.ca&#x2F;2026&#x2F;12&#x2F;lawful-access-vs-cyber-security-how-bill-c-22-creates-the-data-target-the-governments-own-threat-assessment-warns-about&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;www.michaelgeist.ca&#x2F;2026&#x2F;12&#x2F;lawful-access-vs-cyber-s...</a><p>Related ongoing threads:<p><i>Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50927980\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50927980</a><p><i>Windscribe Is Leaving Canada</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50926931\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50926931</a>",
      "time": 1797517492,
      "title": "Bill C-22's passage is a generational mistake",
      "type": "story",
      "url": "https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake"
    },
    {
      "by": "bigwhite",
      "descendants": 4,
      "id": 50947359,
      "kids": [
        50947641,
        50947575
      ],
      "score": 20,
      "time": 1797571804,
      "title": "Open-source ~30 MB Go alternative to OpenAI Skydive",
      "type": "story",
      "url": "https://github.com/web-casa/divemakeup"
    },
    {
      "by": "nreece",
      "descendants": 92,
      "id": 50931799,
      "kids": [
        50946694,
        50946085,
        50946358,
        50947527,
        50945856,
        50946776,
        50945977,
        50947415,
        50947379,
        50931899,
        50946958,
        50947290,
        50945766,
        50946144,
        50946437,
        50945846,
        50945767,
        50946988,
        50946140,
        50935099,
        50946247,
        50946041
      ],
      "score": 201,
      "time": 1797489756,
      "title": "Gmail \"Send as\" for third-party accounts is staying",
      "type": "story",
      "url": "https://support.google.com/mail/answer/17101213?hl=en"
    },
    {
      "by": "wondersky",
      "descendants": 516,
      "id": 50936753,
      "kids": [
        50939556,
        50939179,
        50938889,
        50938193,
        50937059,
        50941982,
        50937508,
        50947468,
        50939514,
        50938023,
        50937293,
        50939068,
        50937486,
        50946093,
        50937029,
        50941235,
        50940697,
        50944032,
        50946813,
        50938653,
        50940684,
        50939515,
        50938148,
        50937466,
        50938399,
        50943173,
        50938209,
        50939909,
        50939239,
        50942805,
        50938621,
        50938211,
        50940394,
        50938311,
        50939562,
        50937316,
        50938884,
        50940603,
        50937686,
        50943273,
        50937388,
        50937694,
        50938532,
        50939551,
        50937784,
        50941444,
        50939077,
        50940649,
        50940231,
        50937473,
        50938135,
        50937565,
        50937209,
        50937186,
        50940037,
        50937521,
        50938096,
        50937396,
        50941474,
        50944257,
        50939244,
        50941285,
        50938543,
        50937755,
        50942712,
        50937410,
        50942039,
        50937794,
        50940054,
        50938534,
        50945613,
        50937528,
        50941422,
        50937649,
        50940176,
        50939577,
        50939465,
        50939092,
        50942613,
        50940426,
        50947284,
        50946090,
        50945714,
        50946732,
        50939927,
        50939600,
        50940180,
        50938718,
        50938780,
        50937634,
        50941742,
        50940367,
        50938248,
        50938854,
        50938923,
        50937920,
        50937518,
        50946554,
        50937988,
        50940687,
        50937318
      ],
      "score": 888,
      "time": 1797519666,
      "title": "Goodbye Electron: Native desktop and web on Rune",
      "type": "story",
      "url": "https://opencode.ai/changelog/v2.6.0"
    },
    {
      "by": "mahmoudimus",
      "descendants": 99,
      "id": 50942394,
      "kids": [
        50946391,
        50944753,
        50943096,
        50945232,
        50943348,
        50942899,
        50943940,
        50944970,
        50942835,
        50944324,
        50943822,
        50944206,
        50943667,
        50943185,
        50942953,
        50943236,
        50947636,
        50943041,
        50943346,
        50943289,
        50942826,
        50946960,
        50944963,
        50943419
      ],
      "score": 331,
      "text": "<a href=\"https:&#x2F;&#x2F;cert.europa.eu&#x2F;publications&#x2F;security-advisories&#x2F;2026-029\" rel=\"nofollow\">https:&#x2F;&#x2F;cert.europa.eu&#x2F;publications&#x2F;security-advisories&#x2F;2026...</a>",
      "time": 1797540295,
      "title": "Keycloak authentication bypass/account takeover vulnerability",
      "type": "story",
      "url": "https://nvd.nist.gov/vuln/detail/cve-2026-127227"
    },
    {
      "by": "bergie",
      "descendants": 493,
      "id": 50924121,
      "kids": [
        50939175,
        50929371,
        50946908,
        50926936,
        50942621,
        50928769,
        50928588,
        50943454,
        50927878,
        50943432,
        50946913,
        50929474,
        50945597,
        50933134,
        50934467,
        50927038,
        50925485,
        50933445,
        50925903,
        50941776,
        50926283,
        50942186,
        50947499,
        50933213,
        50947177,
        50924214,
        50943504,
        50947551,
        50945101,
        50929291,
        50947485,
        50946661,
        50943884,
        50947513,
        50931482,
        50947579,
        50946855,
        50945631,
        50926012,
        50943521,
        50946060,
        50947546,
        50936819,
        50942975,
        50926570,
        50935941,
        50946087,
        50947249,
        50947311,
        50928230,
        50926512,
        50944171,
        50942655,
        50942829,
        50945729,
        50945909,
        50942812,
        50930605,
        50946503,
        50947467,
        50942161,
        50930066,
        50926733,
        50945628,
        50945016,
        50945470,
        50943542,
        50943028,
        50946572,
        50935922,
        50942410,
        50924799,
        50925535,
        50929731,
        50925710,
        50945134,
        50925380,
        50929431,
        50946513,
        50947016,
        50933398,
        50945702,
        50943573,
        50945512,
        50929336,
        50933156,
        50929787,
        50947654,
        50929660,
        50947371,
        50947534,
        50931805,
        50927175,
        50945701,
        50946614,
        50945386,
        50946323,
        50925855,
        50930933,
        50947461,
        50928692,
        50946337,
        50947449,
        50939904,
        50943311,
        50944715,
        50943562,
        50944066,
        50941836,
        50940360,
        50933222,
        50933388,
        50943001,
        50936124,
        50933852,
        50943691,
        50943436,
        50931859,
        50945203,
        50927650,
        50939958,
        50942534,
        50926319,
        50930452,
        50925050,
        50929602,
        50927270,
        50942775,
        50927352,
        50943350,
        50945960,
        50926720,
        50945359,
        50945325,
        50944250,
        50927386,
        50933962,
        50943337,
        50945994,
        50943097,
        50930260,
        50942264,
        50942064,
        50942040,
        50945142,
        50931692,
        50946751,
        50925511,
        50928947,
        50930090,
        50937875,
        50924838,
        50929839,
        50945743,
        50930680,
        50929809,
        50944941,
        50944121,
        50942698,
        50944228,
        50934655,
        50929987,
        50931014,
        50944404,
        50947015,
        50947234,
        50945001,
        50945335,
        50936533,
        50945351,
        50943536,
        50928139,
        50934697
      ],
      "score": 2417,
      "text": "Related: <i>Reflections on xkcd&#x27;s “Internet Friends”</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50931374\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50931374</a>",
      "time": 1797447227,
      "title": "Internet Friends",
      "type": "story",
      "url": "https://xkcd.com/3338/"
    },
    {
      "by": "frozenseven",
      "descendants": 87,
      "id": 50945279,
      "kids": [
        50945669,
        50945848,
        50945428,
        50945573,
        50946005,
        50947007,
        50945485,
        50947182,
        50947222,
        50946629,
        50946643,
        50945562,
        50945605,
        50947076,
        50945534,
        50946502,
        50945972,
        50945563,
        50946543,
        50945800,
        50945686,
        50945664,
        50945579,
        50945540
      ],
      "score": 119,
      "time": 1797554019,
      "title": "Mathocalypse Tracker",
      "type": "story",
      "url": "https://defensesindepth.bio/mathocalypse-tracker/"
    },
    {
      "by": "matt_d",
      "descendants": 11,
      "id": 50946331,
      "kids": [
        50947299,
        50947246,
        50947184
      ],
      "score": 45,
      "time": 1797562429,
      "title": "Formally Verifying Signal's Security at the Machine-Code Level",
      "type": "story",
      "url": "https://arxiv.org/abs/2612.26424"
    }
  ]
}
```

## 4. Practical Coding Topics to Study

**Query:** What practical coding topics should I study next?

**Command:**
```bash
node bin/main.js --json reddit -t programming -s top ; node bin/main.js --json devto -t career -s top -c 10
```

**Output:**
```text
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
- Fetching feeds...
{
  "source": "devto",
  "tag": "career",
  "sort": "top",
  "items": [
    {
      "title": "C++ to CUDA: How to Become a GPU Performance Engineer (With a Triton Kernel Example)",
      "description": "If you've optimised a game engine, an embedded loop or an HPC code path, you already have the rarest...",
      "url": "https://dev.to/sandipmaity/c-to-cuda-how-to-become-a-gpu-performance-engineer-with-a-triton-kernel-example-2hoi",
      "tags": "cpp, cuda, gpu, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "sandipmaity"
    },
    {
      "title": "Building a Free AI Mock Interview Tool That Works in Japanese and English",
      "description": "Interview prep is one of those problems where the technology is easy and the UX is hard. A...",
      "url": "https://dev.to/lijing8lgtm/building-a-free-ai-mock-interview-tool-that-works-in-japanese-and-english-20ga",
      "tags": "ai, javascript, career, webdev",
      "reactions": 0,
      "comments": 1,
      "reading_time": 2,
      "author": "lijing8lgtm"
    },
    {
      "title": "What a front desk taught me about building software for institutes",
      "description": "Most of what I know about building software for institutes, I learned by watching one office use...",
      "url": "https://dev.to/abu_12_21/what-a-front-desk-taught-me-about-building-software-for-institutes-30hh",
      "tags": "webdev, career, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "abu_12_21"
    },
    {
      "title": "We Cut Our Browser-Based ID Photo Tool's Load Time by 70% (Here's the Pipeline)",
      "description": "An ID photo looks simple: crop a face, swap the background, export a JPEG at the right size. But...",
      "url": "https://dev.to/lijing8lgtm/we-cut-our-browser-based-id-photo-tools-load-time-by-70-heres-the-pipeline-4j15",
      "tags": "webdev, javascript, performance, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "lijing8lgtm"
    },
    {
      "title": "Your job ad is a contract you did not mean to sign",
      "description": "A job ad is read as a promise. Salary range, flexibility, growth, the team you will join. Every line...",
      "url": "https://dev.to/osamaqotb/your-job-ad-is-a-contract-you-did-not-mean-to-sign-1ojk",
      "tags": "career, hiring, management",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "osamaqotb"
    },
    {
      "title": "I'm Beating a 79-Year-Old Footballer to My Own Name (Entity SEO Diary, Week 0)",
      "description": "Google my name and you get 50 caps for Northern Ireland. You don't get me. Week 0 of the entity campaign: sameAs consolidation, one byline rule, honest numbers.",
      "url": "https://dev.to/bryanhamiltondev/im-beating-a-79-year-old-footballer-to-my-own-name-entity-seo-diary-week-0-5ahc",
      "tags": "seo, webdev, php, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "bryanhamiltondev"
    },
    {
      "title": "The 4-sentence email I send when a client asks for \"one small tweak\"",
      "description": "You've delivered v1. The client replies: \"Looks great! Quick one — can we also add a separate pricing...",
      "url": "https://dev.to/plainwork_studio/the-4-sentence-email-i-send-when-a-client-asks-for-one-small-tweak-28ng",
      "tags": "freelance, career, productivity, showdev",
      "reactions": 0,
      "comments": 2,
      "reading_time": 5,
      "author": "plainwork_studio"
    },
    {
      "title": "One page, six seconds: the ATS-safe resume structure and the four-part bullet formula",
      "description": "A recruiter opens your file and looks at the top third of the first page. The decision takes a few...",
      "url": "https://dev.to/careernote/one-page-six-seconds-the-ats-safe-resume-structure-and-the-four-part-bullet-formula-ba2",
      "tags": "career, resume, careeradvice, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "careernote"
    },
    {
      "title": "I treated my budget like a config file: take-home first, rent second, rules last",
      "description": "For a long time, I budgeted from the number on the offer letter. It felt tidy, like reading a config...",
      "url": "https://dev.to/livworthy/i-treated-my-budget-like-a-config-file-take-home-first-rent-second-rules-last-ldo",
      "tags": "money, personalfinance, career, beginners",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "livworthy"
    },
    {
      "title": "The offer call lasts four minutes and sets your pay for years: a 4-beat script frame and the 5 buckets of total comp",
      "description": "The offer call lasts about four minutes. The number agreed in it follows you through every raise,...",
      "url": "https://dev.to/careernote/the-offer-call-lasts-four-minutes-and-sets-your-pay-for-years-a-4-beat-script-frame-and-the-5-4khb",
      "tags": "career, productivity, salary, careeradvice",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "careernote"
    }
  ]
}
```

