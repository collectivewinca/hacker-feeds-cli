# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-17 06:24:18 UTC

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
      "forks": 1920,
      "added_stars": 12710,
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
          "username": "1395490241lhj-code",
          "href": "https://github.com/1395490241lhj-code",
          "avatar": "https://avatars.githubusercontent.com/u/241889220"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "wym572",
          "href": "https://github.com/wym572",
          "avatar": "https://avatars.githubusercontent.com/u/3462704"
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
      "forks": 439,
      "added_stars": 1071,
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
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14604,
      "added_stars": 3507,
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
      "author": "PurpleDoubleD",
      "repo": "locally-uncensored",
      "avatar": "https://github.com/PurpleDoubleD.png",
      "repo_link": "https://github.com/PurpleDoubleD/locally-uncensored",
      "desc": "The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1239,
      "added_stars": 3813,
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
      "forks": 12237,
      "added_stars": 19863,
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
      "forks": 8063,
      "added_stars": 906,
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
      "author": "cursor",
      "repo": "plugins",
      "avatar": "https://github.com/cursor.png",
      "repo_link": "https://github.com/cursor/plugins",
      "desc": "Cursor plugin specification and official plugins",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2948,
      "added_stars": 2878,
      "builtBy": [
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "poteto",
          "href": "https://github.com/poteto",
          "avatar": "https://avatars.githubusercontent.com/u/1390709"
        },
        {
          "username": "sahasravellanki1",
          "href": "https://github.com/sahasravellanki1",
          "avatar": "https://avatars.githubusercontent.com/u/356023918"
        },
        {
          "username": "djiang-jq",
          "href": "https://github.com/djiang-jq",
          "avatar": "https://avatars.githubusercontent.com/u/257394719"
        },
        {
          "username": "minupalaniappan",
          "href": "https://github.com/minupalaniappan",
          "avatar": "https://avatars.githubusercontent.com/u/2145689"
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
      "forks": 616,
      "added_stars": 821,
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
      "author": "genspark-ai",
      "repo": "genoffice",
      "avatar": "https://github.com/genspark-ai.png",
      "repo_link": "https://github.com/genspark-ai/genoffice",
      "desc": "Free, open-source AI Office suite: Docs, Sheets, Slides, PDF, Markdown and HTML editors with a built-in AI agent, plus a `genoffice` CLI and agent skill so Claude Code, Codex and Cursor can create and edit real .docx/.xlsx/.pptx files locally. Bring your own key. macOS, Windows & Linux.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2023,
      "added_stars": 1361,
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
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6432,
      "added_stars": 1798,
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
      "author": "garrytan",
      "repo": "gstack",
      "avatar": "https://github.com/garrytan.png",
      "repo_link": "https://github.com/garrytan/gstack",
      "desc": "Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 21440,
      "added_stars": 1437,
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
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7312,
      "added_stars": 1165,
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
      "author": "Marker-Inc-Korea",
      "repo": "AutoRAG",
      "avatar": "https://github.com/Marker-Inc-Korea.png",
      "repo_link": "https://github.com/Marker-Inc-Korea/AutoRAG",
      "desc": "Open-source (Apache-2.0) local-first, no-Docker Personal Librarian agent, CLI & MCP server for local semantic file search across PDFs, Office docs, email, chats, and coding sessions. Powers Dazzi (Mac & Windows)",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 575,
      "added_stars": 536,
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
      "author": "arjun988",
      "repo": "blender-skills",
      "avatar": "https://github.com/arjun988.png",
      "repo_link": "https://github.com/arjun988/blender-skills",
      "desc": "94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 699,
      "added_stars": 1808,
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
      "forks": 83233,
      "added_stars": 798,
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
    },
    {
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1600,
      "added_stars": 135,
      "builtBy": [
        {
          "username": "yusukebe",
          "href": "https://github.com/yusukebe",
          "avatar": "https://avatars.githubusercontent.com/u/10682"
        },
        {
          "username": "usualoma",
          "href": "https://github.com/usualoma",
          "avatar": "https://avatars.githubusercontent.com/u/30598"
        },
        {
          "username": "EdamAme-x",
          "href": "https://github.com/EdamAme-x",
          "avatar": "https://avatars.githubusercontent.com/u/121654029"
        },
        {
          "username": "watany-dev",
          "href": "https://github.com/watany-dev",
          "avatar": "https://avatars.githubusercontent.com/u/76135106"
        }
      ]
    },
    {
      "author": "fluxerapp",
      "repo": "fluxer",
      "avatar": "https://github.com/fluxerapp.png",
      "repo_link": "https://github.com/fluxerapp/fluxer",
      "desc": "A free and open source instant messaging and VoIP chat app built for friends, groups, and communities.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 942,
      "added_stars": 238,
      "builtBy": [
        {
          "username": "hampus-fluxer",
          "href": "https://github.com/hampus-fluxer",
          "avatar": "https://avatars.githubusercontent.com/u/241303489"
        },
        {
          "username": "Jiralite",
          "href": "https://github.com/Jiralite",
          "avatar": "https://avatars.githubusercontent.com/u/33201955"
        },
        {
          "username": "omstr",
          "href": "https://github.com/omstr",
          "avatar": "https://avatars.githubusercontent.com/u/45833537"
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
      "forks": 10157,
      "added_stars": 10291,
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
      "author": "ahmedkhaleel2004",
      "repo": "gitdiagram",
      "avatar": "https://github.com/ahmedkhaleel2004.png",
      "repo_link": "https://github.com/ahmedkhaleel2004/gitdiagram",
      "desc": "Visualize any GitHub codebase: free interactive architecture diagrams and one-minute explainer videos. Replace 'hub' with 'diagram' in any GitHub URL.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1528,
      "added_stars": 679,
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
      "author": "netease-youdao",
      "repo": "LobsterAI",
      "avatar": "https://github.com/netease-youdao.png",
      "repo_link": "https://github.com/netease-youdao/LobsterAI",
      "desc": "Open-source, local-first desktop AI agent powered by DeepSeek Harness (DSH) — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom, Feishu, DingTalk, QQ, Telegram & Discord.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1072,
      "added_stars": 504,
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
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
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
      "forks": 15910,
      "added_stars": 39545,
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
      "forks": 971,
      "added_stars": 5349,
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
      "forks": 7988,
      "added_stars": 4558,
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
      "author": "cli",
      "repo": "cli",
      "avatar": "https://github.com/cli.png",
      "repo_link": "https://github.com/cli/cli",
      "desc": "GitHub’s official command line tool",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 9530,
      "added_stars": 886,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15090,
      "added_stars": 1003,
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
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3668,
      "added_stars": 2042,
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
      "author": "jiwoochris",
      "repo": "artex-global",
      "avatar": "https://github.com/jiwoochris.png",
      "repo_link": "https://github.com/jiwoochris/artex-global",
      "desc": "Global edition of ARTEX — an LLM multi-agent autonomous penetration-testing framework. English default, switchable to Korean/Chinese/Spanish/Japanese. For authorized, defensive and detection use only. (upstream: Autumn-27/ARTEX, AGPL-3.0)",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4700,
      "added_stars": 3010,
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
      "author": "JuliusBrussee",
      "repo": "caveman",
      "avatar": "https://github.com/JuliusBrussee.png",
      "repo_link": "https://github.com/JuliusBrussee/caveman",
      "desc": "why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7446,
      "added_stars": 6936,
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
      "forks": 369,
      "added_stars": 4737,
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
          "username": "2ynn",
          "href": "https://github.com/2ynn",
          "avatar": "https://avatars.githubusercontent.com/u/41802320"
        },
        {
          "username": "amirh",
          "href": "https://github.com/amirh",
          "avatar": "https://avatars.githubusercontent.com/u/1024117"
        }
      ]
    },
    {
      "author": "traefik",
      "repo": "traefik",
      "avatar": "https://github.com/traefik.png",
      "repo_link": "https://github.com/traefik/traefik",
      "desc": "The Cloud Native Application Proxy",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6375,
      "added_stars": 714,
      "builtBy": [
        {
          "username": "ldez",
          "href": "https://github.com/ldez",
          "avatar": "https://avatars.githubusercontent.com/u/5674651"
        },
        {
          "username": "emilevauge",
          "href": "https://github.com/emilevauge",
          "avatar": "https://avatars.githubusercontent.com/u/6207234"
        },
        {
          "username": "rtribotte",
          "href": "https://github.com/rtribotte",
          "avatar": "https://avatars.githubusercontent.com/u/13045437"
        },
        {
          "username": "kevinpollet",
          "href": "https://github.com/kevinpollet",
          "avatar": "https://avatars.githubusercontent.com/u/299142"
        },
        {
          "username": "mmatur",
          "href": "https://github.com/mmatur",
          "avatar": "https://avatars.githubusercontent.com/u/1776972"
        }
      ]
    },
    {
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19657,
      "added_stars": 4201,
      "builtBy": [
        {
          "username": "mxyng",
          "href": "https://github.com/mxyng",
          "avatar": "https://avatars.githubusercontent.com/u/2372640"
        },
        {
          "username": "dhiltgen",
          "href": "https://github.com/dhiltgen",
          "avatar": "https://avatars.githubusercontent.com/u/4033016"
        },
        {
          "username": "jmorganca",
          "href": "https://github.com/jmorganca",
          "avatar": "https://avatars.githubusercontent.com/u/251292"
        },
        {
          "username": "BruceMacD",
          "href": "https://github.com/BruceMacD",
          "avatar": "https://avatars.githubusercontent.com/u/5853428"
        },
        {
          "username": "jessegross",
          "href": "https://github.com/jessegross",
          "avatar": "https://avatars.githubusercontent.com/u/6468499"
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
      "forks": 600,
      "added_stars": 2588,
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
      "author": "avelino",
      "repo": "awesome-go",
      "avatar": "https://github.com/avelino.png",
      "repo_link": "https://github.com/avelino/awesome-go",
      "desc": "A curated list of awesome Go frameworks, libraries and software",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 13862,
      "added_stars": 6231,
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
      "forks": 5499,
      "added_stars": 535,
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
      "author": "tinygo-org",
      "repo": "tinygo",
      "avatar": "https://github.com/tinygo-org.png",
      "repo_link": "https://github.com/tinygo-org/tinygo",
      "desc": "Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1159,
      "added_stars": 347,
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
      "author": "netdata",
      "repo": "netdata",
      "avatar": "https://github.com/netdata.png",
      "repo_link": "https://github.com/netdata/netdata",
      "desc": "Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6771,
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
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2691,
      "added_stars": 1255,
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
      "author": "getarcaneapp",
      "repo": "arcane",
      "avatar": "https://github.com/getarcaneapp.png",
      "repo_link": "https://github.com/getarcaneapp/arcane",
      "desc": "Modern Docker Management, Designed for Everyone",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 538,
      "added_stars": 2601,
      "builtBy": [
        {
          "username": "kmendell",
          "href": "https://github.com/kmendell",
          "avatar": "https://avatars.githubusercontent.com/u/25576967"
        },
        {
          "username": "getarcaneappbot",
          "href": "https://github.com/getarcaneappbot",
          "avatar": "https://avatars.githubusercontent.com/u/242722930"
        },
        {
          "username": "cabaucom376",
          "href": "https://github.com/cabaucom376",
          "avatar": "https://avatars.githubusercontent.com/u/104145051"
        },
        {
          "username": "neurekadev",
          "href": "https://github.com/neurekadev",
          "avatar": "https://avatars.githubusercontent.com/u/168928571"
        }
      ]
    },
    {
      "author": "moby",
      "repo": "moby",
      "avatar": "https://github.com/moby.png",
      "repo_link": "https://github.com/moby/moby",
      "desc": "The Moby Project - a collaborative project for the container ecosystem to assemble container-based systems",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19278,
      "added_stars": 240,
      "builtBy": [
        {
          "username": "thaJeztah",
          "href": "https://github.com/thaJeztah",
          "avatar": "https://avatars.githubusercontent.com/u/1804568"
        },
        {
          "username": "vvoland",
          "href": "https://github.com/vvoland",
          "avatar": "https://avatars.githubusercontent.com/u/5046555"
        },
        {
          "username": "cpuguy83",
          "href": "https://github.com/cpuguy83",
          "avatar": "https://avatars.githubusercontent.com/u/799078"
        },
        {
          "username": "crosbymichael",
          "href": "https://github.com/crosbymichael",
          "avatar": "https://avatars.githubusercontent.com/u/749551"
        },
        {
          "username": "vdemeester",
          "href": "https://github.com/vdemeester",
          "avatar": "https://avatars.githubusercontent.com/u/6508"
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
      "forks": 2429,
      "added_stars": 749,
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
      "forks": 3621,
      "added_stars": 32234,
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
      "forks": 7702,
      "added_stars": 17534,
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
      "forks": 6812,
      "added_stars": 15566,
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
      "forks": 10014,
      "added_stars": 6845,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10054,
      "added_stars": 12011,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24451,
      "added_stars": 13539,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1318,
      "added_stars": 11066,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2290,
      "added_stars": 5924,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7903,
      "added_stars": 4979,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17280,
      "added_stars": 14748,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2616,
      "added_stars": 2851,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2175,
      "added_stars": 1695,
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
      "forks": 6489,
      "added_stars": 11927,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2479,
      "added_stars": 2276,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 471,
      "added_stars": 548,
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
      "forks": 3691,
      "added_stars": 4941,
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
      "forks": 1610,
      "added_stars": 5004,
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
      "forks": 2156,
      "added_stars": 6831,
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
      "author": "yt-dlp",
      "repo": "yt-dlp",
      "avatar": "https://github.com/yt-dlp.png",
      "repo_link": "https://github.com/yt-dlp/yt-dlp",
      "desc": "A feature-rich command-line audio/video downloader",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 19187,
      "added_stars": 8285,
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
    },
    {
      "author": "microsoft",
      "repo": "markitdown",
      "avatar": "https://github.com/microsoft.png",
      "repo_link": "https://github.com/microsoft/markitdown",
      "desc": "Python tool for converting files and office documents to Markdown.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 15519,
      "added_stars": 7097,
      "builtBy": [
        {
          "username": "afourney",
          "href": "https://github.com/afourney",
          "avatar": "https://avatars.githubusercontent.com/u/4017093"
        },
        {
          "username": "gagb",
          "href": "https://github.com/gagb",
          "avatar": "https://avatars.githubusercontent.com/u/13227607"
        },
        {
          "username": "sugatoray",
          "href": "https://github.com/sugatoray",
          "avatar": "https://avatars.githubusercontent.com/u/10201242"
        },
        {
          "username": "PetrAPConsulting",
          "href": "https://github.com/PetrAPConsulting",
          "avatar": "https://avatars.githubusercontent.com/u/173082609"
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
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 90,
      "comments": 16,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Exploring Decision Models, Part 2: Testing Gemini Decision 2",
      "description": "Google's new Gemini Decision 2 is faster on small to medium tasks and unlocks new use cases that failed on Decision 1.",
      "url": "https://dev.to/googleai/exploring-decision-models-part-2-testing-gemini-decision-2-j47",
      "tags": "ai, googlecloud, gemini, agents",
      "reactions": 20,
      "comments": 2,
      "reading_time": 4,
      "author": "patrickjohnkelly"
    },
    {
      "title": "Join the OpenClaw Challenge: Round 2! $5,000 in Requesty Credits and an NVIDIA DGX Spark up for grabs!",
      "description": "We're excited to announce our newest challenge with OpenClaw!  Running through December 23, the...",
      "url": "https://dev.to/devteam/join-the-openclaw-challenge-round-2-5000-in-requesty-credits-and-an-nvidia-dgx-spark-up-for-4o2c",
      "tags": "devchallenge, openclawchallenge, ai, openclaw",
      "reactions": 70,
      "comments": 1,
      "reading_time": 7,
      "author": "heyitsjem"
    },
    {
      "title": "Twenty Runs per Case: Evaluating the Agents of an ADK Research Loop With adk eval",
      "description": "Evalsets for the researcher, judge and content builder of Google's multi-agent codelab, run 20 times per case on google-adk 2.16.1, with every count computed in code and a 95% range on every pass rate.",
      "url": "https://dev.to/gde/twenty-runs-per-case-evaluating-the-agents-of-an-adk-research-loop-with-adk-eval-5eid",
      "tags": "adk, gemini, python, ai",
      "reactions": 19,
      "comments": 11,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Welcome Thread - v406",
      "description": "Leave a comment below to introduce yourself! You can talk about what brought you here, what you're...",
      "url": "https://dev.to/devteam/welcome-thread-v406-4a3b",
      "tags": "welcome",
      "reactions": 32,
      "comments": 45,
      "reading_time": 1,
      "author": "sloan"
    },
    {
      "title": "No Flights Found, or Did One Search Source Never Answer?",
      "description": "Two flight searches produced the same empty array. In one, both catalogs had answered and found...",
      "url": "https://dev.to/gde/no-flights-found-or-did-one-search-source-never-answer-3ne2",
      "tags": "testing, ai, typescript, webdev",
      "reactions": 24,
      "comments": 8,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Co-Researching Chemo Neuropathy for My Family with Gemini and Antigravity",
      "description": "Using AI swarms and physics simulation to find practical chemo-care choices    Before my family...",
      "url": "https://dev.to/gde/co-researching-chemo-neuropathy-for-my-family-with-gemini-and-antigravity-24o6",
      "tags": "ai, gemini, antigravity, science",
      "reactions": 16,
      "comments": 6,
      "reading_time": 78,
      "author": "tanaike"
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
      "title": "How Do You Diagnose a Headless Cypress Session That Never Reaches a Test?",
      "description": "Cypress accepted my command to run a broken spec. The command exited with code zero. A moment later...",
      "url": "https://dev.to/gde/how-do-you-diagnose-a-headless-cypress-session-that-never-reaches-a-test-43d3",
      "tags": "cypress, testing, webdev, debugging",
      "reactions": 22,
      "comments": 9,
      "reading_time": 3,
      "author": "raju_dandigam"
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
      "title": "RIP, Kovacs",
      "url": "https://aphyr.com/posts/432-rip-kovacs",
      "score": 1,
      "comments": 0,
      "tags": [
        "culture",
        "linux"
      ],
      "id": "ofn27w"
    },
    {
      "title": "Exploring CPU Caches",
      "url": "https://david.alvarezrosa.com/posts/exploring-cpu-caches/",
      "score": 1,
      "comments": 0,
      "tags": [
        "performance"
      ],
      "id": "z7biov"
    },
    {
      "title": "The end of Anna's Archive",
      "url": "https://annas-archive.gl/",
      "score": 21,
      "comments": 1,
      "tags": [
        "culture"
      ],
      "id": "mpr6jg"
    },
    {
      "title": "MiroTalk LK: self-hosted video meetings on LiveKit, in TypeScript with no build step",
      "url": "https://dev.to/miroslavpejic85/i-open-sourced-mirotalk-lk-self-hosted-video-meetings-on-livekit-in-strict-typescript-with-no-jm1",
      "score": -1,
      "comments": 0,
      "tags": [
        "show",
        "web"
      ],
      "id": "uouzyx"
    },
    {
      "title": "Upcoming Critical PHP Security Release",
      "url": "https://www.php.net/archive/2026.php#2026-12-16-1",
      "score": 3,
      "comments": 1,
      "tags": [
        "php",
        "security"
      ],
      "id": "ir1lv5"
    },
    {
      "title": "MariaDB Post-Auth RCE",
      "url": "https://brosu.dev/posts/mariadb-postauth-rce/",
      "score": 3,
      "comments": 0,
      "tags": [
        "databases",
        "security"
      ],
      "id": "j1j1k4"
    },
    {
      "title": "CVE-2026-145930 \"Dirty Wrap\": Linux privilege escalation on every kernel from v4.20 (2018) to v7.4-rc6",
      "url": "https://seclists.org/oss-sec/2026/q4/1214",
      "score": 15,
      "comments": 0,
      "tags": [
        "linux",
        "security"
      ],
      "id": "vimp76"
    },
    {
      "title": "X.Org Server 26.1 Released (First Major In Five Years)",
      "url": "https://www.phoronix.com/news/X.Org-Server-26.1",
      "score": 18,
      "comments": 0,
      "tags": [
        "linux"
      ],
      "id": "magmwz"
    },
    {
      "title": "Faster Program Loading on Linux",
      "url": "https://arxiv.org/abs/2612.23814",
      "score": 10,
      "comments": 1,
      "tags": [
        "linux",
        "performance"
      ],
      "id": "csoobw"
    },
    {
      "title": "Feed readers have design issues",
      "url": "https://dynomight.net/feed-readers/",
      "score": 27,
      "comments": 14,
      "tags": [
        "design"
      ],
      "id": "0tev1o"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "slopinthebag",
      "descendants": 422,
      "id": 50927980,
      "kids": [
        50929229,
        50929681,
        50929103,
        50929598,
        50928831,
        50928892,
        50929088,
        50928578,
        50928187,
        50929328,
        50929914,
        50928165,
        50930497,
        50931013,
        50930194,
        50929194,
        50928973,
        50929949,
        50930451,
        50929881,
        50928163,
        50929540,
        50929039,
        50930638,
        50929874,
        50930699,
        50929140,
        50930462,
        50930062,
        50929926,
        50929725,
        50929837,
        50928026,
        50929618,
        50930498,
        50930111,
        50928918,
        50930812,
        50930468,
        50930029,
        50930803,
        50928773,
        50929127,
        50930788,
        50931243,
        50931060,
        50929566,
        50931242,
        50929007,
        50929799,
        50929884,
        50930633,
        50930491,
        50930535,
        50929982,
        50930144,
        50928566,
        50928650,
        50929141,
        50929461,
        50928893,
        50931134,
        50930830,
        50929581,
        50928924,
        50929916,
        50930721,
        50931084,
        50930687,
        50930906,
        50928115,
        50929059,
        50929785,
        50928912,
        50929958,
        50929239,
        50930912,
        50930715,
        50929285,
        50929332,
        50928798,
        50930148,
        50928750,
        50928934,
        50928774
      ],
      "score": 1046,
      "text": "According to the Canadian Civil Liberties Association, the bill lets the government order any digital service–your messaging apps, smart home devices, your laptop or your phone–to build surveillance tools into their products without judicial authorization, and companies could be forced to track every single person’s location, who they interacted with, and what apps they use, and keep it all for up to 6 months. No judicial authorization is required, and these obligations can be imposed in secret.<p>This comes on the same day the government advises citizens to keep cash and supplies on hand in case AI-driven cyberattacks infiltrate and take out critical businesses and infrastructure. As a response, Canadian VPN provider Windscribe announced they are not complying and pulling out of Canada.<p>The bill was opposed by all opposing parties in Canada’s legislature.<p><a href=\"https:&#x2F;&#x2F;ccla.org&#x2F;take-action&#x2F;civil-liberties-alerts&#x2F;bill-c-22-lawful-access-threatens-your-privacy-and-security&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;ccla.org&#x2F;take-action&#x2F;civil-liberties-alerts&#x2F;bill-c-2...</a><p><a href=\"https:&#x2F;&#x2F;windscribe.com&#x2F;blog&#x2F;windscribe-is-leaving-canada&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;windscribe.com&#x2F;blog&#x2F;windscribe-is-leaving-canada&#x2F;</a>",
      "time": 1797464686,
      "title": "Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving",
      "type": "story"
    },
    {
      "by": "jarboot",
      "descendants": 683,
      "id": 50924202,
      "kids": [
        50924751,
        50926728,
        50925357,
        50927239,
        50927425,
        50924530,
        50927619,
        50924886,
        50931439,
        50924648,
        50931284,
        50924241,
        50924585,
        50925212,
        50926755,
        50928671,
        50925335,
        50925076,
        50924786,
        50924907,
        50926845,
        50925927,
        50924708,
        50924877,
        50926004,
        50924651,
        50924826,
        50924793,
        50925962,
        50926672,
        50925550,
        50927178,
        50928846,
        50925508,
        50925574,
        50928125,
        50930527,
        50929521,
        50925960,
        50925312,
        50928197,
        50925030,
        50924680,
        50925482,
        50929846,
        50930372,
        50926726,
        50929608,
        50931459,
        50927633,
        50929154,
        50924754,
        50925881,
        50925018,
        50929753,
        50924777,
        50929671,
        50926660,
        50925240,
        50926503,
        50925669,
        50925271,
        50928381,
        50925274,
        50926338,
        50924734,
        50924688,
        50928003,
        50925077,
        50924810,
        50927078,
        50927774,
        50929857,
        50929899,
        50929454,
        50925307,
        50925148,
        50925359,
        50925523,
        50924681,
        50929153,
        50926494,
        50929959,
        50924711,
        50927527,
        50926202,
        50927289,
        50926601,
        50926776,
        50925235,
        50924744,
        50927827,
        50928529,
        50925601,
        50927340,
        50924789,
        50925492,
        50926069,
        50931465,
        50931348,
        50928134,
        50925197,
        50924841,
        50925070,
        50925242,
        50925978,
        50924704,
        50925100,
        50925910,
        50925075,
        50926046,
        50926685,
        50925582,
        50927278,
        50927384,
        50930964,
        50929243,
        50927932,
        50927973,
        50927677,
        50927842,
        50925232,
        50924732,
        50926185,
        50925899,
        50927228,
        50926598,
        50927895,
        50925922,
        50925920,
        50929661,
        50925759,
        50925594,
        50928069,
        50925324,
        50927149,
        50927079,
        50926270,
        50928053,
        50927398,
        50925348,
        50925308,
        50925772,
        50925807,
        50924893,
        50927495,
        50924845,
        50928793,
        50926808,
        50926862,
        50925181,
        50924775,
        50928959,
        50927542,
        50928910,
        50925578,
        50927476,
        50926920,
        50926696,
        50927804,
        50926120,
        50925705,
        50925226,
        50924962,
        50925246,
        50926534,
        50925961,
        50925277,
        50926275,
        50924863,
        50928323,
        50927310,
        50927675,
        50925615,
        50924203,
        50927380,
        50928611,
        50924766,
        50926005,
        50925939,
        50927906,
        50925267,
        50924707,
        50925453,
        50925173,
        50924935,
        50925361,
        50924950,
        50925345,
        50924512
      ],
      "score": 2786,
      "time": 1797447520,
      "title": "The end of Anna's Archive",
      "type": "story",
      "url": "https://annas-archive.gl/"
    },
    {
      "by": "sega_sai",
      "descendants": 86,
      "id": 50930674,
      "kids": [
        50931458,
        50931507,
        50931527,
        50931229,
        50931473,
        50931125,
        50931143,
        50931094,
        50931205,
        50931364,
        50931478,
        50931309,
        50931181,
        50931575,
        50931258,
        50931263,
        50931549,
        50931396,
        50931166,
        50931470,
        50931444,
        50931521,
        50931103,
        50931306,
        50931165,
        50931107
      ],
      "score": 132,
      "time": 1797481249,
      "title": "Condemn Alpöge and Anthropic's anti-scientific behavior",
      "type": "story",
      "url": "https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/"
    },
    {
      "by": "todsacerdoti",
      "descendants": 269,
      "id": 50925154,
      "kids": [
        50931562,
        50927381,
        50925819,
        50931539,
        50930819,
        50926673,
        50927630,
        50925917,
        50926777,
        50930611,
        50927039,
        50927488,
        50930967,
        50927509,
        50926981,
        50926531,
        50926751,
        50927312,
        50928318,
        50928198,
        50926789,
        50926973,
        50931580,
        50925924,
        50930879,
        50927477,
        50930867,
        50927905,
        50926646,
        50925736,
        50926840,
        50927404,
        50930920,
        50926546,
        50928490,
        50927002,
        50929396,
        50927594,
        50925497,
        50929638,
        50926200,
        50927040,
        50925911,
        50925901
      ],
      "score": 953,
      "time": 1797451105,
      "title": "Own Your Phone",
      "type": "story",
      "url": "https://www.ownyourphone.org/"
    },
    {
      "by": "MarcScott",
      "descendants": 100,
      "id": 50928210,
      "kids": [
        50929675,
        50929415,
        50930261,
        50929054,
        50929743,
        50930145,
        50928974,
        50931583,
        50930291,
        50930425,
        50930206,
        50931419,
        50930157,
        50929147,
        50929653,
        50929489,
        50931100,
        50929481,
        50930005,
        50930397,
        50930044,
        50930220,
        50928923
      ],
      "score": 287,
      "text": "<a href=\"https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap\" rel=\"nofollow\">https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap</a>",
      "time": 1797465872,
      "title": "Linux privilege escalation on every kernel from v4.20",
      "type": "story",
      "url": "https://seclists.org/oss-sec/2026/q4/1214"
    },
    {
      "by": "sdko",
      "descendants": 37,
      "id": 50926931,
      "kids": [
        50931317,
        50931505,
        50929709,
        50930016,
        50930257,
        50931387,
        50929983,
        50927691,
        50927492,
        50930343
      ],
      "score": 279,
      "time": 1797458748,
      "title": "Windscribe Is Leaving Canada",
      "type": "story",
      "url": "https://windscribe.com/blog/windscribe-is-leaving-canada/"
    },
    {
      "by": "kev009",
      "descendants": 1,
      "id": 50900902,
      "kids": [
        50931535
      ],
      "score": 22,
      "time": 1797308448,
      "title": "FreeBSD 15.2 Release",
      "type": "story",
      "url": "https://www.freebsd.org/releases/15.2R/relnotes/"
    },
    {
      "by": "wondersky",
      "descendants": 17,
      "id": 50928992,
      "kids": [
        50929906,
        50929561,
        50929825,
        50930197,
        50930503,
        50929603,
        50930496,
        50929861,
        50929654,
        50929503,
        50929647
      ],
      "score": 121,
      "time": 1797469928,
      "title": "PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'",
      "type": "story",
      "url": "https://www.pgbouncer.org/changelog.html#pgbouncer-126x"
    },
    {
      "by": "MrFinch",
      "descendants": 117,
      "id": 50924548,
      "kids": [
        50926242,
        50926880,
        50926284,
        50926775,
        50925585,
        50928493,
        50925723,
        50930622,
        50928179,
        50929574,
        50927536,
        50926827,
        50925337,
        50925198,
        50929050,
        50929972,
        50929974,
        50925664,
        50930513,
        50925788,
        50925533,
        50925633,
        50926619
      ],
      "score": 405,
      "time": 1797448780,
      "title": "Tapping Don't Allow did not stop an app from accessing camera in iOS",
      "type": "story",
      "url": "https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/"
    },
    {
      "by": "pmandelstein",
      "descendants": 49,
      "id": 50927560,
      "kids": [
        50931605,
        50928824,
        50931567,
        50930663,
        50931531,
        50931410,
        50928133,
        50930207,
        50929080,
        50930158,
        50928430,
        50929737,
        50930057,
        50928470,
        50928514,
        50928640,
        50929087,
        50927936,
        50929300,
        50929629,
        50927931,
        50928914,
        50930049,
        50929475,
        50928864,
        50929541,
        50929086,
        50928670,
        50929529,
        50928916,
        50930178,
        50927561,
        50930214,
        50930528,
        50928533,
        50930004,
        50930558,
        50928709
      ],
      "score": 228,
      "text": "Hi HN. I&#x27;m 80. Over a long life I&#x27;ve been a tailor, co-founded The Farm community in Tennessee and The Book Publishing Company, and spent six decades practicing Zen in Suzuki Roshi&#x27;s lineage. I&#x27;m not a programmer. I built this over a few months on my iPad, by talking it through with Claude.<p>The idea is simple: bring a real question, choose up to ten voices from 79 (the Buddha, Jesus, Marcus Aurelius, Hannah Arendt, Freud, Mary Oliver, a hospice nurse, your grandmother…) or add your own favorite, and they answer together, nodding to or gently differing with each other. You can ask a follow-up, have one voice &quot;tell me more,&quot; or sum up the table: where the voices agree, where they differ, and one thing to carry with you.<p>The replies are imagined by AI from each person&#x27;s real teachings and way of speaking. They&#x27;re not quotes, and the site says so. I think of it as an invitation to go and read the real words.<p>Under the hood it&#x27;s one HTML page on GitHub Pages, with a small Cloudflare Worker that calls Claude. There are no accounts, no ads and nothing stored. It&#x27;s free; I cover the AI costs as a gift.<p>The few people I&#x27;ve shown it to have found it fun, and sometimes moving. I&#x27;d love to hear what you&#x27;d ask it, who&#x27;s missing from the table, and where it falls short.",
      "time": 1797462145,
      "title": "Show HN: I'm 80 and built a wisdom playground with AI",
      "type": "story",
      "url": "https://wisdomtable.ai/"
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
      "title": "Why Passing the AZ-104 (Microsoft Azure Administrator) Requires Thinking Like an Architect, Not Just Memorizing Docs",
      "description": "Most people approach cloud certifications the exact same way they studied for college exams: read the...",
      "url": "https://dev.to/edna_baker_269286c33ecb2f/why-passing-the-az-104-microsoft-azure-administrator-requires-thinking-like-an-architect-not-50n2",
      "tags": "azure, cloud, devops, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "edna_baker_269286c33ecb2f"
    },
    {
      "title": "My Search History Knows When I Stopped Pretending",
      "description": "I cleared my search history every Friday for two years. Not the whole thing. Just the parts that...",
      "url": "https://dev.to/aheadkit/my-search-history-knows-when-i-stopped-pretending-5657",
      "tags": "discuss, career, beginners, programming",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "aheadkit"
    },
    {
      "title": "How AI and Data Analytics Are Used in Student Career Readiness Assessments",
      "description": "Preparing students for professional careers involves more than academic qualifications. Employers...",
      "url": "https://dev.to/irudose_9ba2d19bcf14b24e8/how-ai-and-data-analytics-are-used-in-student-career-readiness-assessments-53ge",
      "tags": "ai, machinelearning, education, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "irudose_9ba2d19bcf14b24e8"
    },
    {
      "title": "CMRP: The SMRP Maintenance and Reliability Exam, Its 110 Questions, and How to Pass It",
      "description": "The CMRP is SMRPCO's Certified Maintenance &amp; Reliability Professional exam: 110 multiple-choice...",
      "url": "https://dev.to/study4pass/cmrp-the-smrp-maintenance-and-reliability-exam-its-110-questions-and-how-to-pass-it-l81",
      "tags": "maintenance, reliability, certification, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "study4pass"
    },
    {
      "title": "DPDP Consent Managers Are Live — What Developers Must Learn Before May 2027",
      "description": "India's consent manager registration under the DPDP Act started on 13 November 2026, and MeitY opened the dpbi.gov.in portal. Full data protection duties for companies start on 13 May 2027, so developers who understand consent, data minimisation and ",
      "url": "https://dev.to/skills101india/dpdp-consent-managers-are-live-what-developers-must-learn-before-may-2027-5ac4",
      "tags": "career, beginners, programming, interview",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "skills101india"
    },
    {
      "title": "Global Remote Engineering Payroll Math (2026): 42-Country Loaded Multipliers, 13th/14th-Month Pay & EOR vs. Local Entity Break-Even",
      "description": "Engineering payroll budgets often miss 25%–51% in statutory employer taxes, mandatory 13th/14th-month pay, and FX spreads. Here is the 42-country 2026 benchmark dataset and break-even model.",
      "url": "https://dev.to/usoftglobal/global-remote-engineering-payroll-math-2026-42-country-loaded-multipliers-13th14th-month-pay--51d1",
      "tags": "engineering, management, typescript, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "usoftglobal"
    },
    {
      "title": "How to reduce time to hire: find the slow stage, then fix it",
      "description": "How to reduce time to hire by measuring each stage, fixing the slowest one, and keeping interviews structured, with benchmarks from Employ and research on structured interviews.",
      "url": "https://dev.to/infyva/how-to-reduce-time-to-hire-find-the-slow-stage-then-fix-it-3dh",
      "tags": "hiring, career, management, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "infyva"
    },
    {
      "title": "Colorado's AI hiring rules take effect January 1, 2027: what employers should prepare",
      "description": "Colorado's automated decision-making rules take effect January 1, 2027. What SB26-189 and the final rules require of employers using AI in hiring, with a preparation checklist.",
      "url": "https://dev.to/infyva/colorados-ai-hiring-rules-take-effect-january-1-2027-what-employers-should-prepare-354",
      "tags": "hiring, ai, management, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "infyva"
    },
    {
      "title": "I had to wait my turn to move the cursor",
      "description": "From waiting for my turn on a family laptop in Renala Khurd to learning how to code on YouTube.",
      "url": "https://dev.to/waleedsworld/i-had-to-wait-my-turn-to-move-the-cursor-38no",
      "tags": "beginners, learning, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "waleedsworld"
    },
    {
      "title": "My friends said I’d unlocked an aimbot",
      "description": "I went to Google Cloud Next Extended Lahore with a lot of questions. My friends went home with a theory about the goody bags.",
      "url": "https://dev.to/waleedsworld/my-friends-said-id-unlocked-an-aimbot-1abg",
      "tags": "community, learning, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "waleedsworld"
    }
  ]
}
```

