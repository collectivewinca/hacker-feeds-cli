# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-16 06:23:49 UTC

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
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14778,
      "added_stars": 3337,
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
      "forks": 1207,
      "added_stars": 3996,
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
      "forks": 12032,
      "added_stars": 19879,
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
          "username": "OrcaWin",
          "href": "https://github.com/OrcaWin",
          "avatar": "https://avatars.githubusercontent.com/u/293788423"
        },
        {
          "username": "Jinwoo-H",
          "href": "https://github.com/Jinwoo-H",
          "avatar": "https://avatars.githubusercontent.com/u/73622457"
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
      "forks": 1520,
      "added_stars": 809,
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
      "author": "ArnasDon",
      "repo": "wacrm",
      "avatar": "https://github.com/ArnasDon.png",
      "repo_link": "https://github.com/ArnasDon/wacrm",
      "desc": "Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8034,
      "added_stars": 923,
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
      "author": "bookorbit",
      "repo": "bookorbit",
      "avatar": "https://github.com/bookorbit.png",
      "repo_link": "https://github.com/bookorbit/bookorbit",
      "desc": "BookOrbit: Your Reading Space",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 610,
      "added_stars": 934,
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
      "author": "cursor",
      "repo": "plugins",
      "avatar": "https://github.com/cursor.png",
      "repo_link": "https://github.com/cursor/plugins",
      "desc": "Cursor plugin specification and official plugins",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2946,
      "added_stars": 2753,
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
          "username": "djiang-jq",
          "href": "https://github.com/djiang-jq",
          "avatar": "https://avatars.githubusercontent.com/u/257394719"
        },
        {
          "username": "sahasravellanki1",
          "href": "https://github.com/sahasravellanki1",
          "avatar": "https://avatars.githubusercontent.com/u/356023918"
        },
        {
          "username": "minupalaniappan",
          "href": "https://github.com/minupalaniappan",
          "avatar": "https://avatars.githubusercontent.com/u/2145689"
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
      "forks": 7294,
      "added_stars": 1287,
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
      "author": "genspark-ai",
      "repo": "genoffice",
      "avatar": "https://github.com/genspark-ai.png",
      "repo_link": "https://github.com/genspark-ai/genoffice",
      "desc": "Free, open-source AI Office suite: Docs, Sheets, Slides, PDF, Markdown and HTML editors with a built-in AI agent, plus a `genoffice` CLI and agent skill so Claude Code, Codex and Cursor can create and edit real .docx/.xlsx/.pptx files locally. Bring your own key. macOS, Windows & Linux.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2009,
      "added_stars": 1475,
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
          "username": "Zhangs-11",
          "href": "https://github.com/Zhangs-11",
          "avatar": "https://avatars.githubusercontent.com/u/143140385"
        }
      ]
    },
    {
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1656,
      "added_stars": 2584,
      "builtBy": [
        {
          "username": "AbhinRustagi",
          "href": "https://github.com/AbhinRustagi",
          "avatar": "https://avatars.githubusercontent.com/u/55152006"
        },
        {
          "username": "i-subham23",
          "href": "https://github.com/i-subham23",
          "avatar": "https://avatars.githubusercontent.com/u/173032156"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ankit-thesys",
          "href": "https://github.com/ankit-thesys",
          "avatar": "https://avatars.githubusercontent.com/u/173031316"
        },
        {
          "username": "zahlekhan",
          "href": "https://github.com/zahlekhan",
          "avatar": "https://avatars.githubusercontent.com/u/27266434"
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
      "forks": 21415,
      "added_stars": 1378,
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
      "author": "ruvnet",
      "repo": "ruflo",
      "avatar": "https://github.com/ruvnet.png",
      "repo_link": "https://github.com/ruvnet/ruflo",
      "desc": "🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federation, vector RAG integration, and native Claude Code / Codex / Hermes and many more Integrated",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9942,
      "added_stars": 1177,
      "builtBy": [
        {
          "username": "ruvnet",
          "href": "https://github.com/ruvnet",
          "avatar": "https://avatars.githubusercontent.com/u/2934394"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "proffesor-for-testing",
          "href": "https://github.com/proffesor-for-testing",
          "avatar": "https://avatars.githubusercontent.com/u/214853444"
        }
      ]
    },
    {
      "author": "BytePioneer-AI",
      "repo": "codex-host",
      "avatar": "https://github.com/BytePioneer-AI.png",
      "repo_link": "https://github.com/BytePioneer-AI/codex-host",
      "desc": "Codex-grade GUI for multi-agent coding — seamless cross-harness delegation, multi-agent group chats, and cross-machine agent collaboration. Codex 级简洁体验：跨 Harness 委派 · 多 Agent 群聊 · 跨机器协作。",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 431,
      "added_stars": 300,
      "builtBy": [
        {
          "username": "BytePioneer-AI",
          "href": "https://github.com/BytePioneer-AI",
          "avatar": "https://avatars.githubusercontent.com/u/61337845"
        },
        {
          "username": "iruriQ",
          "href": "https://github.com/iruriQ",
          "avatar": "https://avatars.githubusercontent.com/u/179185417"
        },
        {
          "username": "mouzhi",
          "href": "https://github.com/mouzhi",
          "avatar": "https://avatars.githubusercontent.com/u/5210310"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "gy212",
          "href": "https://github.com/gy212",
          "avatar": "https://avatars.githubusercontent.com/u/159131587"
        }
      ]
    },
    {
      "author": "Marker-Inc-Korea",
      "repo": "AutoRAG",
      "avatar": "https://github.com/Marker-Inc-Korea.png",
      "repo_link": "https://github.com/Marker-Inc-Korea/AutoRAG",
      "desc": "Your Personal Librarian Agent. Ask anything on your computer, organize files, remember important info and files.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 608,
      "added_stars": 561,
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
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6666,
      "added_stars": 1664,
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
      "author": "fluxerapp",
      "repo": "fluxer",
      "avatar": "https://github.com/fluxerapp.png",
      "repo_link": "https://github.com/fluxerapp/fluxer",
      "desc": "A free and open source instant messaging and VoIP chat app built for friends, groups, and communities.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 940,
      "added_stars": 272,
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
      "author": "twobirdsfly",
      "repo": "Hentai-Park",
      "avatar": "https://github.com/twobirdsfly.png",
      "repo_link": "https://github.com/twobirdsfly/Hentai-Park",
      "desc": "跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2066,
      "added_stars": 11968,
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
      "forks": 438,
      "added_stars": 1218,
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
      "author": "arjun988",
      "repo": "blender-skills",
      "avatar": "https://github.com/arjun988.png",
      "repo_link": "https://github.com/arjun988/blender-skills",
      "desc": "94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 685,
      "added_stars": 1688,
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
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10110,
      "added_stars": 9046,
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
      "forks": 15521,
      "added_stars": 39085,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7964,
      "added_stars": 4587,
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
      "forks": 9523,
      "added_stars": 881,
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
      "forks": 15096,
      "added_stars": 1019,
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
      "author": "jiwoochris",
      "repo": "artex-global",
      "avatar": "https://github.com/jiwoochris.png",
      "repo_link": "https://github.com/jiwoochris/artex-global",
      "desc": "Global edition of ARTEX — an LLM multi-agent autonomous penetration-testing framework. English default, switchable to Korean/Chinese/Spanish/Japanese. For authorized, defensive and detection use only. (upstream: Autumn-27/ARTEX, AGPL-3.0)",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4677,
      "added_stars": 3120,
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
      "forks": 7430,
      "added_stars": 7079,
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
      "author": "Tencent",
      "repo": "LoopForge",
      "avatar": "https://github.com/Tencent.png",
      "repo_link": "https://github.com/Tencent/LoopForge",
      "desc": "Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts and human approval gates. Includes Local workflows for coding assistants.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 960,
      "added_stars": 6191,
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
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3662,
      "added_stars": 1986,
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
          "username": "josharian",
          "href": "https://github.com/josharian",
          "avatar": "https://avatars.githubusercontent.com/u/67496"
        },
        {
          "username": "raggi",
          "href": "https://github.com/raggi",
          "avatar": "https://avatars.githubusercontent.com/u/348"
        },
        {
          "username": "andrew-d",
          "href": "https://github.com/andrew-d",
          "avatar": "https://avatars.githubusercontent.com/u/1079173"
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
      "forks": 367,
      "added_stars": 4720,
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
      "author": "agent-substrate",
      "repo": "substrate",
      "avatar": "https://github.com/agent-substrate.png",
      "repo_link": "https://github.com/agent-substrate/substrate",
      "desc": "Agent Substrate: the core system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1035,
      "added_stars": 2335,
      "builtBy": [
        {
          "username": "BenTheElder",
          "href": "https://github.com/BenTheElder",
          "avatar": "https://avatars.githubusercontent.com/u/917931"
        },
        {
          "username": "HavenXia",
          "href": "https://github.com/HavenXia",
          "avatar": "https://avatars.githubusercontent.com/u/55463354"
        },
        {
          "username": "juli4n",
          "href": "https://github.com/juli4n",
          "avatar": "https://avatars.githubusercontent.com/u/680407"
        },
        {
          "username": "thockin",
          "href": "https://github.com/thockin",
          "avatar": "https://avatars.githubusercontent.com/u/5595220"
        },
        {
          "username": "zoez7",
          "href": "https://github.com/zoez7",
          "avatar": "https://avatars.githubusercontent.com/u/35669350"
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
      "forks": 1975,
      "added_stars": 2383,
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
      "author": "alibaba",
      "repo": "open-code-review",
      "avatar": "https://github.com/alibaba.png",
      "repo_link": "https://github.com/alibaba/open-code-review",
      "desc": "Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4706,
      "added_stars": 7990,
      "builtBy": [
        {
          "username": "lizhengfeng101",
          "href": "https://github.com/lizhengfeng101",
          "avatar": "https://avatars.githubusercontent.com/u/254839944"
        },
        {
          "username": "wu21-web",
          "href": "https://github.com/wu21-web",
          "avatar": "https://avatars.githubusercontent.com/u/149216116"
        },
        {
          "username": "chethanuk",
          "href": "https://github.com/chethanuk",
          "avatar": "https://avatars.githubusercontent.com/u/16241795"
        },
        {
          "username": "Qiyuanqiii",
          "href": "https://github.com/Qiyuanqiii",
          "avatar": "https://avatars.githubusercontent.com/u/267806965"
        },
        {
          "username": "stay-foolish-forever",
          "href": "https://github.com/stay-foolish-forever",
          "avatar": "https://avatars.githubusercontent.com/u/61303077"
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
      "forks": 535,
      "added_stars": 2726,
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
      "author": "googleapis",
      "repo": "mcp-toolbox",
      "avatar": "https://github.com/googleapis.png",
      "repo_link": "https://github.com/googleapis/mcp-toolbox",
      "desc": "MCP Toolbox for Databases is an open source MCP server for databases.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1862,
      "added_stars": 426,
      "builtBy": [
        {
          "username": "Yuan325",
          "href": "https://github.com/Yuan325",
          "avatar": "https://avatars.githubusercontent.com/u/45984206"
        },
        {
          "username": "duwenxin99",
          "href": "https://github.com/duwenxin99",
          "avatar": "https://avatars.githubusercontent.com/u/117315983"
        },
        {
          "username": "twishabansal",
          "href": "https://github.com/twishabansal",
          "avatar": "https://avatars.githubusercontent.com/u/58483338"
        },
        {
          "username": "averikitsch",
          "href": "https://github.com/averikitsch",
          "avatar": "https://avatars.githubusercontent.com/u/6519888"
        }
      ]
    },
    {
      "author": "docker",
      "repo": "compose",
      "avatar": "https://github.com/docker.png",
      "repo_link": "https://github.com/docker/compose",
      "desc": "Define and run multi-container applications with Docker",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6011,
      "added_stars": 1707,
      "builtBy": [
        {
          "username": "ndeloof",
          "href": "https://github.com/ndeloof",
          "avatar": "https://avatars.githubusercontent.com/u/132757"
        },
        {
          "username": "glours",
          "href": "https://github.com/glours",
          "avatar": "https://avatars.githubusercontent.com/u/705411"
        },
        {
          "username": "gtardif",
          "href": "https://github.com/gtardif",
          "avatar": "https://avatars.githubusercontent.com/u/437958"
        },
        {
          "username": "rumpl",
          "href": "https://github.com/rumpl",
          "avatar": "https://avatars.githubusercontent.com/u/99933"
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
      "added_stars": 619,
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
      "author": "tailscale",
      "repo": "tailcat",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailcat",
      "desc": "like netcat, but over Tailscale's data plane, without Tailscale's control plane",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 601,
      "added_stars": 2644,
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
      "author": "opensandbox-group",
      "repo": "OpenSandbox",
      "avatar": "https://github.com/opensandbox-group.png",
      "repo_link": "https://github.com/opensandbox-group/OpenSandbox",
      "desc": "Secure, Fast, and Extensible Sandbox runtime for AI agents.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1839,
      "added_stars": 1184,
      "builtBy": [
        {
          "username": "Pangjiping",
          "href": "https://github.com/Pangjiping",
          "avatar": "https://avatars.githubusercontent.com/u/62273713"
        },
        {
          "username": "ninan-nn",
          "href": "https://github.com/ninan-nn",
          "avatar": "https://avatars.githubusercontent.com/u/249928781"
        },
        {
          "username": "hittyt",
          "href": "https://github.com/hittyt",
          "avatar": "https://avatars.githubusercontent.com/u/1870207"
        },
        {
          "username": "hpliStartAgain",
          "href": "https://github.com/hpliStartAgain",
          "avatar": "https://avatars.githubusercontent.com/u/118508408"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "forks": 13870,
      "added_stars": 6225,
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
      "author": "tinygo-org",
      "repo": "tinygo",
      "avatar": "https://github.com/tinygo-org.png",
      "repo_link": "https://github.com/tinygo-org/tinygo",
      "desc": "Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1157,
      "added_stars": 348,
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
      "forks": 3615,
      "added_stars": 33071,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 9939,
      "added_stars": 6804,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7697,
      "added_stars": 17325,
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
      "forks": 6813,
      "added_stars": 15288,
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
      "author": "EL4CTEO",
      "repo": "blender-skills",
      "avatar": "https://github.com/EL4CTEO.png",
      "repo_link": "https://github.com/EL4CTEO/blender-skills",
      "desc": "Professional Blender 5.3 workflows as Agent Skills for Claude Code, Codex, Gemini CLI, Copilot and Cursor: modeling, UVs, PBR, baking, rigging, animation, export and QA.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 578,
      "added_stars": 5051,
      "builtBy": [
        {
          "username": "EL4CTEO",
          "href": "https://github.com/EL4CTEO",
          "avatar": "https://avatars.githubusercontent.com/u/215285446"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sandikodev",
          "href": "https://github.com/sandikodev",
          "avatar": "https://avatars.githubusercontent.com/u/33443311"
        },
        {
          "username": "GamerDubz",
          "href": "https://github.com/GamerDubz",
          "avatar": "https://avatars.githubusercontent.com/u/105694977"
        },
        {
          "username": "1915rising",
          "href": "https://github.com/1915rising",
          "avatar": "https://avatars.githubusercontent.com/u/127124202"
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
      "forks": 10057,
      "added_stars": 12099,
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
      "forks": 24419,
      "added_stars": 13920,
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
      "forks": 1296,
      "added_stars": 11193,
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
      "author": "tradermonty",
      "repo": "claude-trading-skills",
      "avatar": "https://github.com/tradermonty.png",
      "repo_link": "https://github.com/tradermonty/claude-trading-skills",
      "desc": "Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1607,
      "added_stars": 5685,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2261,
      "added_stars": 5930,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2519,
      "added_stars": 2223,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Local UI to run and train LLMs and diffusion models fast. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7949,
      "added_stars": 4858,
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
      "author": "NVIDIA",
      "repo": "SkillEvaluator",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/SkillEvaluator",
      "desc": "Multi-tier framework for evaluating AI agent skills and plugins with quality gates, security scanning, harness compatibility checks, semantic overlap detection, synthetic evaluation dataset generation, and live agent evaluation that measures how skills affect agent behavior. Ships reusable CI templates that bring every check to any repository.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 475,
      "added_stars": 3531,
      "builtBy": [
        {
          "username": "rng1995",
          "href": "https://github.com/rng1995",
          "avatar": "https://avatars.githubusercontent.com/u/32655573"
        },
        {
          "username": "chrisknvidia",
          "href": "https://github.com/chrisknvidia",
          "avatar": "https://avatars.githubusercontent.com/u/256191862"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "YMuskrat",
          "href": "https://github.com/YMuskrat",
          "avatar": "https://avatars.githubusercontent.com/u/101849520"
        },
        {
          "username": "Afloat16",
          "href": "https://github.com/Afloat16",
          "avatar": "https://avatars.githubusercontent.com/u/132809511"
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
      "forks": 6452,
      "added_stars": 11971,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 475,
      "added_stars": 513,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17240,
      "added_stars": 14784,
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
      "forks": 2599,
      "added_stars": 2889,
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
      "forks": 2251,
      "added_stars": 1548,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3669,
      "added_stars": 4852,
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
      "author": "AgriciDaniel",
      "repo": "claude-seo",
      "avatar": "https://github.com/AgriciDaniel.png",
      "repo_link": "https://github.com/AgriciDaniel/claude-seo",
      "desc": "Universal SEO skill for Claude Code. 30 sub-skills + 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, agent readiness (Lighthouse Agentic Browsing, WebMCP, llms.txt), backlinks, local SEO, e-commerce, international SEO, Google APIs, and PDF/HTML/Excel reporting. 8 optional extensions for live SEO data.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 4651,
      "added_stars": 6482,
      "builtBy": [
        {
          "username": "AgriciDaniel",
          "href": "https://github.com/AgriciDaniel",
          "avatar": "https://avatars.githubusercontent.com/u/223140489"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Afloat16",
          "href": "https://github.com/Afloat16",
          "avatar": "https://avatars.githubusercontent.com/u/132809511"
        },
        {
          "username": "Nordalux",
          "href": "https://github.com/Nordalux",
          "avatar": "https://avatars.githubusercontent.com/u/129338099"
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
      "forks": 2133,
      "added_stars": 6908,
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
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 69,
      "comments": 16,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "How Do You Diagnose a Headless Cypress Session That Never Reaches a Test?",
      "description": "Cypress accepted my command to run a broken spec. The command exited with code zero. A moment later...",
      "url": "https://dev.to/gde/how-do-you-diagnose-a-headless-cypress-session-that-never-reaches-a-test-43d3",
      "tags": "cypress, testing, webdev, debugging",
      "reactions": 15,
      "comments": 7,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Help us Develop a Resource List API for Developers!",
      "description": "This is a re-upload since there were issues on dev.to when publishing. To those who are trying to...",
      "url": "https://dev.to/devengers/help-us-develop-a-resource-list-api-for-developers-16hm",
      "tags": "discuss, community, api, opensource",
      "reactions": 75,
      "comments": 22,
      "reading_time": 2,
      "author": "francistrdev"
    },
    {
      "title": "music monday",
      "description": "Let's make our mondays a little more magical with music! 🎶 Sometimes a song can brighten our day,...",
      "url": "https://dev.to/necoz/music-monday-3ifp",
      "tags": "music, neocz",
      "reactions": 64,
      "comments": 39,
      "reading_time": 1,
      "author": "star123"
    },
    {
      "title": "State of Software Development 2026: Should We Still Write Code for Humans?",
      "description": "For most of my career, the most important testing document in a project wasn't a test. It was a...",
      "url": "https://dev.to/gde/state-of-software-development-2026-should-we-still-write-code-for-humans-31n5",
      "tags": "architecture, softwaredevelopment, softwareengineering, testing",
      "reactions": 17,
      "comments": 3,
      "reading_time": 17,
      "author": "kulaone"
    },
    {
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 254,
      "comments": 120,
      "reading_time": 8,
      "author": "hemapriya_kanagala"
    },
    {
      "title": "DungeonVault: Protecting the D&D Oracle with AlloyDB and MCP Toolbox",
      "description": "How to protect a Gemini on Vertex AI assistant against cross-player data leaks by combining AlloyDB for PostgreSQL Parameterized Secure Views and MCP…",
      "url": "https://dev.to/gde/dungeonvault-protecting-the-dd-oracle-with-alloydb-and-mcp-toolbox-474j",
      "tags": "ai, security, postgres, googlecloud",
      "reactions": 17,
      "comments": 5,
      "reading_time": 7,
      "author": "laura_morillo"
    },
    {
      "title": "Prompt Pad: Build an AI Tricorder with Gemma on the Arduino UNO Q",
      "description": "In our first long-form episode of Prompt Pad, @rosendo_pili turns the UNO Q into a tricorder. It runs...",
      "url": "https://blog.mlh.com/prompt-pad-build-an-ai-tricorder-with-gemma-on-the-arduino-uno-q-20md",
      "tags": "arduino, ai, gemma, opensource",
      "reactions": 7,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "Trace One Agent Decision Back to Two Independent Events",
      "description": "A flight changes gates. Separately, a travel policy changes who needs assistance. One decision...",
      "url": "https://dev.to/gde/trace-one-agent-decision-back-to-two-independent-events-2loe",
      "tags": "observability, opentelemetry, typescript, ai",
      "reactions": 26,
      "comments": 21,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "With Thinking On, Gemma 4 E2B Reads Diagrams Like E4B on an 8 GB GPU",
      "description": "With thinking on, Gemma 4 E2B answered 348 of 500 AI2D diagram questions on an 8 GB RTX 3050, against 235 with it off and level with E4B's 346. The 12B gains on charts, 318 against 285, but on diagrams it thought until the limit on 106 questions.",
      "url": "https://dev.to/gde/with-thinking-on-gemma-4-e2b-reads-diagrams-like-e4b-on-an-8-gb-gpu-52c0",
      "tags": "gemma, llm, vision, reasoning",
      "reactions": 22,
      "comments": 9,
      "reading_time": 8,
      "author": "xbill"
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
      "title": "Juggling with combinators",
      "url": "https://www.researchgate.net/publication/254855179_Juggling_with_combinators",
      "score": 1,
      "comments": 0,
      "tags": [
        "compsci",
        "pdf"
      ],
      "id": "bpw5sy"
    },
    {
      "title": "I built an alternative DB ranking",
      "url": "https://brandur.org/fragments/db-rankings",
      "score": 5,
      "comments": 0,
      "tags": [
        "databases",
        "visualization"
      ],
      "id": "8g76cz"
    },
    {
      "title": "TunnelVX - A VM-Based Backdoor That Streams Bytecode From The C2 In Realtime",
      "url": "https://malwaretech.com/2026/12/tunnelvx-when-malware-brings-its-own-programming-language.html",
      "score": 3,
      "comments": 0,
      "tags": [
        "security"
      ],
      "id": "imjpeu"
    },
    {
      "title": "Computing an inverse modulo a power of two",
      "url": "https://www.jeremykun.com/2026/12/15/computing-an-inverse-modulo-a-power-of-two/",
      "score": 2,
      "comments": 1,
      "tags": [
        "math"
      ],
      "id": "cahfpp"
    },
    {
      "title": "The one ring",
      "url": "https://joeyh.name/blog/entry/the_one_ring/",
      "score": 4,
      "comments": 2,
      "tags": [
        "practices"
      ],
      "id": "yqtvak"
    },
    {
      "title": "modus: bare metal lisp for sovereign computing in the infinite zero-day future",
      "url": "https://modus-lisp.github.io/",
      "score": 0,
      "comments": 1,
      "tags": [
        "ai",
        "hardware",
        "lisp",
        "osdev"
      ],
      "id": "nzfy9w"
    },
    {
      "title": "It's Not Wasted Data: Difference in Training Data for Humans vs. AI",
      "url": "https://www.namtao.com/it-s-not-wasted-data",
      "score": 6,
      "comments": 0,
      "tags": [
        "ai",
        "philosophy"
      ],
      "id": "wpcr2x"
    },
    {
      "title": "Open Source, Inc: The World's Largest Company Doesn't Even Exist",
      "url": "https://maevyn.codes/open-source-inc",
      "score": 5,
      "comments": 0,
      "tags": [
        "finance",
        "philosophy"
      ],
      "id": "l8tuyr"
    },
    {
      "title": "Formal Verification in the Age of LLMs: Trust, Scale, and Kraken",
      "url": "https://bughunters.google.com/blog/formal-verification-in-the-age-of-llms",
      "score": -4,
      "comments": 0,
      "tags": [
        "formalmethods",
        "security"
      ],
      "id": "waxxve"
    },
    {
      "title": "Wrangle domain complexity with Foobara (2025)",
      "url": "https://www.youtube.com/watch?v=xu09IkchT_I&t=3602s",
      "score": 1,
      "comments": 0,
      "tags": [
        "ruby",
        "video"
      ],
      "id": "nidsro"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "zdw",
      "descendants": 93,
      "id": 50912948,
      "kids": [
        50913173,
        50913005,
        50914141,
        50914814,
        50914837,
        50914990,
        50914796,
        50914113,
        50914457,
        50914300,
        50913220,
        50915540,
        50913253,
        50913748,
        50914226,
        50913993,
        50914815,
        50913806,
        50913527,
        50914657
      ],
      "score": 473,
      "time": 1797380819,
      "title": "Rtings discovers TV firmware mentioning their name, used to cheat during testing [video]",
      "type": "story",
      "url": "https://www.youtube.com/watch?v=1Lka-hNXP74"
    },
    {
      "by": "edent",
      "descendants": 1038,
      "id": 50906571,
      "kids": [
        50914256,
        50914819,
        50907894,
        50915334,
        50909450,
        50907035,
        50907277,
        50908322,
        50907267,
        50914438,
        50911338,
        50907026,
        50906895,
        50906722,
        50906931,
        50910241,
        50908313,
        50907636,
        50907926,
        50908128,
        50906808,
        50912618,
        50913765,
        50909597,
        50910493,
        50912018,
        50908682,
        50908551,
        50908782,
        50910851,
        50910741,
        50907074,
        50909874,
        50908154,
        50907581,
        50910518,
        50910337,
        50911774,
        50914671,
        50910985,
        50910428,
        50906834,
        50908604,
        50908064,
        50908587,
        50915650,
        50908557,
        50906930,
        50907051,
        50906886,
        50914477,
        50907172,
        50909883,
        50913096,
        50906811,
        50909239,
        50908876,
        50913871,
        50909688,
        50910124,
        50914035,
        50911159,
        50908712,
        50909527,
        50906822,
        50914654,
        50914092,
        50910576,
        50912529,
        50908570,
        50911793,
        50907368,
        50913169,
        50911196,
        50914725,
        50906756,
        50914121,
        50908120,
        50909039,
        50909107,
        50912927,
        50912756,
        50907480,
        50907173,
        50910233,
        50909599,
        50906924,
        50911195,
        50910872,
        50906830,
        50909159,
        50908881,
        50907821,
        50906843,
        50909097,
        50908844,
        50907453,
        50912225,
        50908263,
        50909310,
        50914020,
        50910710,
        50909349,
        50912147,
        50912061,
        50906970,
        50912790,
        50912643,
        50910463,
        50913105,
        50907831,
        50910065,
        50906796,
        50906945,
        50906761
      ],
      "score": 2005,
      "time": 1797350612,
      "title": "Researcher releases iOS zero-day after no response from Apple",
      "type": "story",
      "url": "https://github.com/lostfnm/hotd0g"
    },
    {
      "by": "notfried",
      "descendants": 69,
      "id": 50914441,
      "kids": [
        50915088,
        50915426,
        50915537,
        50915479,
        50915601,
        50915147,
        50914821,
        50915009,
        50915459,
        50915256,
        50914909,
        50914536
      ],
      "score": 112,
      "time": 1797391599,
      "title": "AI attack tools are making margin calls on tech debt",
      "type": "story",
      "url": "https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/"
    },
    {
      "by": "aghuang",
      "descendants": 283,
      "id": 50909348,
      "kids": [
        50909862,
        50910160,
        50909603,
        50910473,
        50915420,
        50915557,
        50915560,
        50912167,
        50909778,
        50910262,
        50910810,
        50909777,
        50913742,
        50914262,
        50910286,
        50909694,
        50913840,
        50911486,
        50909580,
        50911484,
        50909504,
        50912175,
        50913423,
        50909734,
        50910863,
        50909587,
        50913170,
        50910526,
        50911687,
        50911190,
        50912617,
        50912610,
        50910244,
        50912726,
        50914791,
        50914617,
        50912318,
        50912439,
        50911869,
        50910474,
        50911546,
        50910134,
        50914607,
        50914430,
        50911956,
        50910698,
        50912569,
        50912512,
        50909818,
        50911603,
        50913124,
        50910636,
        50910605,
        50910268,
        50913371,
        50910059,
        50910294,
        50914603,
        50914163,
        50914339,
        50911495,
        50912134,
        50909898,
        50910628,
        50909703,
        50909868
      ],
      "score": 745,
      "time": 1797362076,
      "title": "OpenPilot 1.0",
      "type": "story",
      "url": "https://blog.comma.ai/openpilot1.0/"
    },
    {
      "by": "sklargh",
      "descendants": 103,
      "id": 50910525,
      "kids": [
        50910931,
        50913313,
        50911526,
        50910964,
        50910845,
        50910911,
        50912241,
        50910886,
        50911678,
        50910893,
        50911241,
        50911029,
        50910878,
        50912447,
        50914176,
        50911444,
        50912750,
        50912853,
        50911300,
        50911503,
        50912905,
        50910849,
        50910864
      ],
      "score": 361,
      "time": 1797367724,
      "title": "Privacy and Security Notice: Health100 Personal Health Records Privacy Policy",
      "type": "story",
      "url": "https://www.health100.com/phr_privacy_policy"
    },
    {
      "by": "ravenical",
      "descendants": 96,
      "id": 50911482,
      "kids": [
        50913270,
        50914710,
        50914132,
        50913004,
        50914956,
        50913405,
        50913382,
        50914858,
        50912067,
        50913610,
        50912558,
        50911751,
        50911899,
        50912431,
        50913743,
        50914208,
        50914105,
        50914249,
        50912024,
        50914153,
        50912328,
        50912619,
        50914738,
        50912095,
        50912455,
        50912276,
        50913312
      ],
      "score": 332,
      "text": "<a href=\"https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;evaluations&#x2F;artificial-analysis-decision-index\" rel=\"nofollow\">https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;evaluations&#x2F;artificial-analysi...</a>",
      "time": 1797372440,
      "title": "Gemini Decision 2",
      "type": "story",
      "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/"
    },
    {
      "by": "fzliu",
      "descendants": 36,
      "id": 50913660,
      "kids": [
        50915363,
        50914138,
        50914929,
        50915564,
        50914899,
        50914608,
        50915007,
        50914375,
        50914580,
        50914887,
        50914707,
        50915338,
        50915089,
        50914158,
        50914579,
        50914072,
        50914009,
        50914695,
        50914963,
        50914761,
        50915241,
        50914523
      ],
      "score": 92,
      "time": 1797385332,
      "title": "Way faster lossless compression with LLMs",
      "type": "story",
      "url": "https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/"
    },
    {
      "by": "ankitg12",
      "descendants": 4,
      "id": 50900295,
      "kids": [
        50915605,
        50915370,
        50915610
      ],
      "score": 24,
      "time": 1797302899,
      "title": "The 'magical' Shell history: Atuin",
      "type": "story",
      "url": "https://swissmakers.ch/en/shell-history-atuin/"
    },
    {
      "by": "blueSky1989",
      "descendants": 239,
      "id": 50913048,
      "kids": [
        50913590,
        50913494,
        50913362,
        50913885,
        50913482,
        50914037,
        50913480,
        50914046,
        50913709,
        50913340,
        50913940,
        50914043,
        50913757,
        50913602,
        50913679,
        50913654,
        50913528,
        50913435,
        50913677,
        50914025,
        50915086,
        50913404,
        50914548,
        50913942,
        50913516,
        50913558,
        50913573,
        50913859,
        50914267,
        50913702,
        50913712,
        50913932,
        50913902,
        50914002,
        50913576,
        50914352,
        50913996,
        50913964,
        50913644,
        50913551,
        50915197,
        50913731,
        50915200,
        50914777,
        50913179,
        50913968,
        50913518,
        50913439
      ],
      "score": 628,
      "text": "<a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261216004833&#x2F;https:&#x2F;&#x2F;openintelligence.foundation&#x2F;protect-open-models&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261216004833&#x2F;https:&#x2F;&#x2F;openintel...</a>",
      "time": 1797381417,
      "title": "We call upon Congress to protect open source and open-weight A.I.",
      "type": "story",
      "url": "https://openintelligence.foundation/protect-open-models/"
    },
    {
      "by": "vedanshbhartia",
      "descendants": 9,
      "id": 50914594,
      "kids": [
        50915327,
        50915371,
        50914805
      ],
      "score": 25,
      "time": 1797392904,
      "title": "Elliptic Curve Discrete Logarithms in L[1/2] Time",
      "type": "story",
      "url": "https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026"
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

