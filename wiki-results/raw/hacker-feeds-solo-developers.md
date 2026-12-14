# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-14 06:41:21 UTC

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
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1646,
      "added_stars": 4643,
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
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14991,
      "added_stars": 2340,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11662,
      "added_stars": 19830,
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
      "author": "PurpleDoubleD",
      "repo": "locally-uncensored",
      "avatar": "https://github.com/PurpleDoubleD.png",
      "repo_link": "https://github.com/PurpleDoubleD/locally-uncensored",
      "desc": "The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1192,
      "added_stars": 3362,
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
      "author": "Infisical",
      "repo": "infisical",
      "avatar": "https://github.com/Infisical.png",
      "repo_link": "https://github.com/Infisical/infisical",
      "desc": "Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2819,
      "added_stars": 1735,
      "builtBy": [
        {
          "username": "varonix0",
          "href": "https://github.com/varonix0",
          "avatar": "https://avatars.githubusercontent.com/u/62331820"
        },
        {
          "username": "maidul98",
          "href": "https://github.com/maidul98",
          "avatar": "https://avatars.githubusercontent.com/u/9300960"
        },
        {
          "username": "akhilmhdh",
          "href": "https://github.com/akhilmhdh",
          "avatar": "https://avatars.githubusercontent.com/u/31166322"
        },
        {
          "username": "scott-ray-wilson",
          "href": "https://github.com/scott-ray-wilson",
          "avatar": "https://avatars.githubusercontent.com/u/78768277"
        },
        {
          "username": "carlosmonastyrski",
          "href": "https://github.com/carlosmonastyrski",
          "avatar": "https://avatars.githubusercontent.com/u/63930039"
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
      "forks": 9910,
      "added_stars": 1377,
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
      "author": "ahmedkhaleel2004",
      "repo": "gitdiagram",
      "avatar": "https://github.com/ahmedkhaleel2004.png",
      "repo_link": "https://github.com/ahmedkhaleel2004/gitdiagram",
      "desc": "Visualize any GitHub codebase: free interactive architecture diagrams and one-minute explainer videos. Replace 'hub' with 'diagram' in any GitHub URL.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1511,
      "added_stars": 722,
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
      "author": "genspark-ai",
      "repo": "genoffice",
      "avatar": "https://github.com/genspark-ai.png",
      "repo_link": "https://github.com/genspark-ai/genoffice",
      "desc": "Free, open-source AI Office suite: Docs, Sheets, Slides, PDF, Markdown and HTML editors with a built-in AI agent, plus a `genoffice` CLI and agent skill so Claude Code, Codex and Cursor can create and edit real .docx/.xlsx/.pptx files locally. Bring your own key. macOS, Windows & Linux.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1984,
      "added_stars": 1341,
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
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7214,
      "added_stars": 1304,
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
      "author": "garrytan",
      "repo": "gstack",
      "avatar": "https://github.com/garrytan.png",
      "repo_link": "https://github.com/garrytan/gstack",
      "desc": "Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 21375,
      "added_stars": 1267,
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
      "author": "BytePioneer-AI",
      "repo": "codex-host",
      "avatar": "https://github.com/BytePioneer-AI.png",
      "repo_link": "https://github.com/BytePioneer-AI/codex-host",
      "desc": "Codex-grade GUI for multi-agent coding — seamless cross-harness delegation, multi-agent group chats, and cross-machine agent collaboration. Codex 级简洁体验：跨 Harness 委派 · 多 Agent 群聊 · 跨机器协作。",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 424,
      "added_stars": 310,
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
          "username": "gy212",
          "href": "https://github.com/gy212",
          "avatar": "https://avatars.githubusercontent.com/u/159131587"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "forks": 593,
      "added_stars": 795,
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
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1586,
      "added_stars": 217,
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
      "author": "ArnasDon",
      "repo": "wacrm",
      "avatar": "https://github.com/ArnasDon.png",
      "repo_link": "https://github.com/ArnasDon/wacrm",
      "desc": "Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7957,
      "added_stars": 1237,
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
      "author": "fluxerapp",
      "repo": "fluxer",
      "avatar": "https://github.com/fluxerapp.png",
      "repo_link": "https://github.com/fluxerapp/fluxer",
      "desc": "A free and open source instant messaging and VoIP chat app built for friends, groups, and communities.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 939,
      "added_stars": 316,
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
      "forks": 1657,
      "added_stars": 8532,
      "builtBy": [
        {
          "username": "twobirdsfly",
          "href": "https://github.com/twobirdsfly",
          "avatar": "https://avatars.githubusercontent.com/u/96719161"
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
        },
        {
          "username": "rangerTao",
          "href": "https://github.com/rangerTao",
          "avatar": "https://avatars.githubusercontent.com/u/980101"
        }
      ]
    },
    {
      "author": "laravel",
      "repo": "rust",
      "avatar": "https://github.com/laravel.png",
      "repo_link": "https://github.com/laravel/rust",
      "desc": "Laravel Rust is a full-stack web framework for ambitious applications.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 181,
      "added_stars": 705,
      "builtBy": [
        {
          "username": "taylorotwell",
          "href": "https://github.com/taylorotwell",
          "avatar": "https://avatars.githubusercontent.com/u/463230"
        },
        {
          "username": "ampagent",
          "href": "https://github.com/ampagent",
          "avatar": "https://avatars.githubusercontent.com/u/289058786"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "joetannenbaum",
          "href": "https://github.com/joetannenbaum",
          "avatar": "https://avatars.githubusercontent.com/u/2702148"
        },
        {
          "username": "boracomet",
          "href": "https://github.com/boracomet",
          "avatar": "https://avatars.githubusercontent.com/u/61391064"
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
      "forks": 2821,
      "added_stars": 1920,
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
          "username": "minupalaniappan",
          "href": "https://github.com/minupalaniappan",
          "avatar": "https://avatars.githubusercontent.com/u/2145689"
        },
        {
          "username": "sahasravellanki1",
          "href": "https://github.com/sahasravellanki1",
          "avatar": "https://avatars.githubusercontent.com/u/356023918"
        }
      ]
    },
    {
      "author": "iptv-org",
      "repo": "iptv",
      "avatar": "https://github.com/iptv-org.png",
      "repo_link": "https://github.com/iptv-org/iptv",
      "desc": "Collection of publicly available IPTV channels from all over the world",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8751,
      "added_stars": 804,
      "builtBy": [
        {
          "username": "freearhey",
          "href": "https://github.com/freearhey",
          "avatar": "https://avatars.githubusercontent.com/u/7253922"
        },
        {
          "username": "BellezaEmporium",
          "href": "https://github.com/BellezaEmporium",
          "avatar": "https://avatars.githubusercontent.com/u/30985701"
        },
        {
          "username": "Dum4G",
          "href": "https://github.com/Dum4G",
          "avatar": "https://avatars.githubusercontent.com/u/5430116"
        },
        {
          "username": "UltraHDR",
          "href": "https://github.com/UltraHDR",
          "avatar": "https://avatars.githubusercontent.com/u/108294295"
        }
      ]
    },
    {
      "author": "croffasia",
      "repo": "itsaplan",
      "avatar": "https://github.com/croffasia.png",
      "repo_link": "https://github.com/croffasia/itsaplan",
      "desc": "⭐️⭐️⭐️ Open-source, self-hosted alternative to Linear and Plane. Project management and issue tracking where teams and AI agents work side by side to plan and ship products.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 442,
      "added_stars": 450,
      "builtBy": [
        {
          "username": "croffasia",
          "href": "https://github.com/croffasia",
          "avatar": "https://avatars.githubusercontent.com/u/696180"
        },
        {
          "username": "pasqualtroncone",
          "href": "https://github.com/pasqualtroncone",
          "avatar": "https://avatars.githubusercontent.com/u/271477"
        },
        {
          "username": "grootbro",
          "href": "https://github.com/grootbro",
          "avatar": "https://avatars.githubusercontent.com/u/177860649"
        },
        {
          "username": "OthmanAdi",
          "href": "https://github.com/OthmanAdi",
          "avatar": "https://avatars.githubusercontent.com/u/78882424"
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
      "forks": 14826,
      "added_stars": 37476,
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
          "username": "neouks",
          "href": "https://github.com/neouks",
          "avatar": "https://avatars.githubusercontent.com/u/26845888"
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
      "forks": 4622,
      "added_stars": 3228,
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
      "author": "cli",
      "repo": "cli",
      "avatar": "https://github.com/cli.png",
      "repo_link": "https://github.com/cli/cli",
      "desc": "GitHub’s official command line tool",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 9507,
      "added_stars": 870,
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
      "author": "alibaba",
      "repo": "open-code-review",
      "avatar": "https://github.com/alibaba.png",
      "repo_link": "https://github.com/alibaba/open-code-review",
      "desc": "Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4702,
      "added_stars": 9329,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15094,
      "added_stars": 1026,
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
      "author": "JuliusBrussee",
      "repo": "caveman",
      "avatar": "https://github.com/JuliusBrussee.png",
      "repo_link": "https://github.com/JuliusBrussee/caveman",
      "desc": "why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7408,
      "added_stars": 7450,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7921,
      "added_stars": 4488,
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
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3668,
      "added_stars": 1939,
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
      "author": "Tencent",
      "repo": "LoopForge",
      "avatar": "https://github.com/Tencent.png",
      "repo_link": "https://github.com/Tencent/LoopForge",
      "desc": "Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts and human approval gates. Includes Local workflows for coding assistants.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 952,
      "added_stars": 6715,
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
      "author": "google-gemini",
      "repo": "gemini-api-cli",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-api-cli",
      "desc": "An (experimental) CLI for the Gemini API",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 364,
      "added_stars": 4677,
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
      "author": "getarcaneapp",
      "repo": "arcane",
      "avatar": "https://github.com/getarcaneapp.png",
      "repo_link": "https://github.com/getarcaneapp/arcane",
      "desc": "Modern Docker Management, Designed for Everyone",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 532,
      "added_stars": 2734,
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
      "author": "agent-substrate",
      "repo": "substrate",
      "avatar": "https://github.com/agent-substrate.png",
      "repo_link": "https://github.com/agent-substrate/substrate",
      "desc": "Agent Substrate: the core system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1028,
      "added_stars": 2460,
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
      "author": "docker",
      "repo": "compose",
      "avatar": "https://github.com/docker.png",
      "repo_link": "https://github.com/docker/compose",
      "desc": "Define and run multi-container applications with Docker",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6010,
      "added_stars": 1711,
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
      "author": "runkids",
      "repo": "skillshare",
      "avatar": "https://github.com/runkids.png",
      "repo_link": "https://github.com/runkids/skillshare",
      "desc": "📚 Sync skills, agents, MCP, plugins to all AI CLI tools with one command and simplify team sharing.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 306,
      "added_stars": 625,
      "builtBy": [
        {
          "username": "runkids",
          "href": "https://github.com/runkids",
          "avatar": "https://avatars.githubusercontent.com/u/15520254"
        },
        {
          "username": "salmonumbrella",
          "href": "https://github.com/salmonumbrella",
          "avatar": "https://avatars.githubusercontent.com/u/182032677"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "star-nebula",
          "href": "https://github.com/star-nebula",
          "avatar": "https://avatars.githubusercontent.com/u/105629895"
        }
      ]
    },
    {
      "author": "RuoJi6",
      "repo": "ARTEX",
      "avatar": "https://github.com/RuoJi6.png",
      "repo_link": "https://github.com/RuoJi6/ARTEX",
      "desc": "Autumn-27/ARTEX 原始仓库开发者，现继续维护开源版本。Original repo developer of Autumn-27/ARTEX, now continuing the open-source version.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2256,
      "added_stars": 2035,
      "builtBy": [
        {
          "username": "RuoJi6",
          "href": "https://github.com/RuoJi6",
          "avatar": "https://avatars.githubusercontent.com/u/79234113"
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
          "username": "neouks",
          "href": "https://github.com/neouks",
          "avatar": "https://avatars.githubusercontent.com/u/26845888"
        },
        {
          "username": "lucksec",
          "href": "https://github.com/lucksec",
          "avatar": "https://avatars.githubusercontent.com/u/59011386"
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
      "forks": 1829,
      "added_stars": 1179,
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
      "author": "tailscale",
      "repo": "tailcat",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailcat",
      "desc": "like netcat, but over Tailscale's data plane, without Tailscale's control plane",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 600,
      "added_stars": 3214,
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
      "author": "netdata",
      "repo": "netdata",
      "avatar": "https://github.com/netdata.png",
      "repo_link": "https://github.com/netdata/netdata",
      "desc": "Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6770,
      "added_stars": 613,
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
      "author": "goharbor",
      "repo": "harbor",
      "avatar": "https://github.com/goharbor.png",
      "repo_link": "https://github.com/goharbor/harbor",
      "desc": "Harbor is a CNCF graduated open-source container registry to manage container images and other OCI artifacts securely with policies, role-based access control, vulnerability scans and signing.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5494,
      "added_stars": 514,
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
      "author": "avelino",
      "repo": "awesome-go",
      "avatar": "https://github.com/avelino.png",
      "repo_link": "https://github.com/avelino/awesome-go",
      "desc": "A curated list of awesome Go frameworks, libraries and software",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 13883,
      "added_stars": 6215,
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
      "added_stars": 344,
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
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3570,
      "added_stars": 32751,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "elementalsouls",
          "href": "https://github.com/elementalsouls",
          "avatar": "https://avatars.githubusercontent.com/u/49252733"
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
      "forks": 9772,
      "added_stars": 6723,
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
      "forks": 7619,
      "added_stars": 16915,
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
      "forks": 6766,
      "added_stars": 14691,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1266,
      "added_stars": 11037,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24345,
      "added_stars": 14288,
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
      "forks": 10030,
      "added_stars": 11869,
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
          "username": "basil-k-aji-dev",
          "href": "https://github.com/basil-k-aji-dev",
          "avatar": "https://avatars.githubusercontent.com/u/70605804"
        },
        {
          "username": "readlnh",
          "href": "https://github.com/readlnh",
          "avatar": "https://avatars.githubusercontent.com/u/16349082"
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
      "forks": 1593,
      "added_stars": 7007,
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
      "forks": 2202,
      "added_stars": 5659,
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
      "desc": "Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7939,
      "added_stars": 4594,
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
      "forks": 17166,
      "added_stars": 14828,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2519,
      "added_stars": 2127,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2575,
      "added_stars": 2883,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3620,
      "added_stars": 4586,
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
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "siddikisahil47",
          "href": "https://github.com/siddikisahil47",
          "avatar": "https://avatars.githubusercontent.com/u/134954614"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        }
      ]
    },
    {
      "author": "AgriciDaniel",
      "repo": "claude-seo",
      "avatar": "https://github.com/AgriciDaniel.png",
      "repo_link": "https://github.com/AgriciDaniel/claude-seo",
      "desc": "Universal SEO skill for Claude Code. 29 sub-skills + 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, agent readiness (Lighthouse Agentic Browsing, WebMCP, llms.txt), backlinks, local SEO, e-commerce, international SEO, Google APIs, and PDF/HTML/Excel reporting. 11 optional extensions for live SEO data.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 4601,
      "added_stars": 6917,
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
      "author": "PostHog",
      "repo": "posthog",
      "avatar": "https://github.com/PostHog.png",
      "repo_link": "https://github.com/PostHog/posthog",
      "desc": "🦔 PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3808,
      "added_stars": 875,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Gilbert09",
          "href": "https://github.com/Gilbert09",
          "avatar": "https://avatars.githubusercontent.com/u/1459269"
        },
        {
          "username": "pauldambra",
          "href": "https://github.com/pauldambra",
          "avatar": "https://avatars.githubusercontent.com/u/984817"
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
      "forks": 567,
      "added_stars": 457,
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
      "author": "yt-dlp",
      "repo": "yt-dlp",
      "avatar": "https://github.com/yt-dlp.png",
      "repo_link": "https://github.com/yt-dlp/yt-dlp",
      "desc": "A feature-rich command-line audio/video downloader",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 19152,
      "added_stars": 8305,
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
      "author": "NVIDIA",
      "repo": "auto-ontology",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/auto-ontology",
      "desc": "Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1864,
      "added_stars": 7667,
      "builtBy": [
        {
          "username": "DinaLaptii",
          "href": "https://github.com/DinaLaptii",
          "avatar": "https://avatars.githubusercontent.com/u/263323607"
        },
        {
          "username": "yuvalshkolar",
          "href": "https://github.com/yuvalshkolar",
          "avatar": "https://avatars.githubusercontent.com/u/21292702"
        },
        {
          "username": "liavnave",
          "href": "https://github.com/liavnave",
          "avatar": "https://avatars.githubusercontent.com/u/29655923"
        },
        {
          "username": "liofnv",
          "href": "https://github.com/liofnv",
          "avatar": "https://avatars.githubusercontent.com/u/263700388"
        },
        {
          "username": "ftatiana-nv",
          "href": "https://github.com/ftatiana-nv",
          "avatar": "https://avatars.githubusercontent.com/u/263323788"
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
      "upvotes": "1",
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
      "upvotes": "1",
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
      "title": "You don't have to want to be a developer to build something anymore 🛠️",
      "description": "Hi friends!   A few weeks ago, I shared that the podcast I learned to code with is back. That I used...",
      "url": "https://dev.to/codenewbie/you-dont-have-to-want-to-be-a-developer-to-build-something-anymore-10ac",
      "tags": "vibecoding, ai, discuss, beginners",
      "reactions": 52,
      "comments": 15,
      "reading_time": 4,
      "author": "lolocoding"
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
      "title": "Congrats to the Presage SmartSpectra SDK Challenge Winners!",
      "description": "We are excited to announce the winners of the Presage SmartSpectra SDK Challenge!  We asked you to...",
      "url": "https://dev.to/devteam/congrats-to-the-presage-smartspectra-sdk-challenge-winners-563b",
      "tags": "presagechallenge, devchallenge, ai",
      "reactions": 59,
      "comments": 13,
      "reading_time": 5,
      "author": "heyitsjem"
    },
    {
      "title": "Gemma 4 E2B on an Intel Iris Xe Laptop at Every Power Profile",
      "description": "Gemma 4 E2B on the Iris Xe GPU and the CPU of a Core i7-1360P laptop, through llama.cpp, under the low-power, balanced and performance platform profiles, three passes each. The GPU reads prompts of 64 tokens or more 1.81x to 4.01x faster than the CPU; the two generate level at balanced and performance; at low-power the GPU's speed follows the clock it holds.",
      "url": "https://dev.to/gde/gemma-4-e2b-on-an-intel-iris-xe-laptop-at-every-power-profile-1lo2",
      "tags": "gemma, intel, vulkan, llm",
      "reactions": 20,
      "comments": 4,
      "reading_time": 13,
      "author": "xbill"
    },
    {
      "title": "Muse as Brain: Thin-Brain + Home-Hands Architecture and Token Economics",
      "description": "Subtitle: Why keeping your cloud AI assistant thin—and offloading execution to isolated workstation...",
      "url": "https://dev.to/gde/muse-as-brain-thin-brain-home-hands-architecture-and-token-economics-l2e",
      "tags": "ai, agents, google, programming",
      "reactions": 16,
      "comments": 6,
      "reading_time": 6,
      "author": "jimmyliao"
    },
    {
      "title": "Developer tool discovery is happening inside the agent",
      "description": "How is agentic coding changing how developers discover tools?",
      "url": "https://blog.mlh.com/developer-tool-discovery-is-happening-inside-the-agent-1p73",
      "tags": "devrel, ai, marketing",
      "reactions": 38,
      "comments": 2,
      "reading_time": 3,
      "author": "matthewrevell"
    },
    {
      "title": "On an 8 GB GPU, Gemma 4 E2B Keeps Up With the 12B on Charts",
      "description": "Gemma 4 E2B answered as many ChartQA questions as the 12B on an 8 GB RTX 3050, 290 of 500 against 285 at 280 image tokens. Size pays on diagrams, where the 12B leads 408 to 218, and E2B and E4B transcribe speech at 1.6 to 1.8x Whisper's error rate.",
      "url": "https://dev.to/gde/on-an-8-gb-gpu-gemma-4-e2b-keeps-up-with-the-12b-on-charts-3gh4",
      "tags": "gemma, llm, vision, speech",
      "reactions": 18,
      "comments": 5,
      "reading_time": 12,
      "author": "xbill"
    },
    {
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 134,
      "comments": 88,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Nano Banana 3: What Changed? What's New?",
      "description": "Nano Banana 3 bills $0.0336 per 1K image, the same as 2.1, and printed only the requested poster text in 8 of 10 runs against 0 of 10 for Nano Banana 2 and 2 Lite. Of the five models tested, only it accepted transparent PNGs, upscaling, layered SVG and 8K.",
      "url": "https://dev.to/gde/nano-banana-3-what-changed-whats-new-1le8",
      "tags": "gemini, ai, mcp, benchmark",
      "reactions": 28,
      "comments": 2,
      "reading_time": 10,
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
      "title": "goboscript is a text-based programming language that compiles to Scratch",
      "url": "https://aspiz.uk/goboscript/docs/getting-started/basic-examples.html",
      "score": 2,
      "comments": 0,
      "tags": [
        "compilers"
      ],
      "id": "ylj6dt"
    },
    {
      "title": "A Language For Nobody",
      "url": "https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/",
      "score": 3,
      "comments": 0,
      "tags": [
        "ai"
      ],
      "id": "byrvks"
    },
    {
      "title": "Starting WireGuard Interfaces Automatically with Launchd on macOS",
      "url": "https://blog.scottlowe.org/2021/08/04/starting-wireguard-interfaces-automatically-launchd-macos/",
      "score": 3,
      "comments": 0,
      "tags": [
        "mac"
      ],
      "id": "33opn4"
    },
    {
      "title": "Is xsync.Map Still Worth It After Go's sync.Map Rewrite?",
      "url": "https://puzpuzpuz.dev/is-xsync-map-still-worth-it-after-go-s-sync-map-rewrite",
      "score": 6,
      "comments": 0,
      "tags": [
        "go"
      ],
      "id": "cqd9nn"
    },
    {
      "title": "Rust needs to decentralize",
      "url": "https://jyn.dev/rust-needs-to-decentralize/",
      "score": 25,
      "comments": 10,
      "tags": [
        "culture",
        "rust"
      ],
      "id": "y0zb5t"
    },
    {
      "title": "Setting the DHCP DNS server on a Funbox (SoftAtHome) router",
      "url": "https://joshua.hu/setting-dhcp-dns-server-funbox-softathome-router",
      "score": 1,
      "comments": 1,
      "tags": [
        "networking"
      ],
      "id": "igdxqf"
    },
    {
      "title": "Multiple Return Values, Without Boxing",
      "url": "https://jnkr.tech/blog/unboxed-multiple-returns",
      "score": 16,
      "comments": 5,
      "tags": [
        "javascript",
        "performance"
      ],
      "id": "gt11rp"
    },
    {
      "title": "PainterEngine",
      "url": "https://www.painterengine.com/",
      "score": 4,
      "comments": 1,
      "tags": [
        "c",
        "design",
        "graphics"
      ],
      "id": "cl4baz"
    },
    {
      "title": "And now we are Rust",
      "url": "https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089",
      "score": 62,
      "comments": 13,
      "tags": [
        "release",
        "rust"
      ],
      "id": "fo3c2p"
    },
    {
      "title": "MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/12/5",
      "score": 11,
      "comments": 0,
      "tags": [
        "networking",
        "security"
      ],
      "id": "jcu79h"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "randycupertino",
      "descendants": 412,
      "id": 50883914,
      "kids": [
        50884945,
        50886273,
        50884492,
        50884522,
        50884279,
        50884923,
        50886243,
        50885880,
        50884690,
        50886192,
        50883915,
        50886170,
        50886174,
        50886056,
        50885257,
        50886003,
        50885462,
        50885468,
        50885051,
        50886090,
        50885123,
        50884756,
        50885279,
        50885676,
        50884933,
        50885473,
        50884903,
        50885333,
        50884906,
        50884821,
        50885578,
        50885026,
        50884777,
        50885008,
        50885140,
        50884991,
        50884942,
        50885110,
        50884985,
        50885490,
        50884418,
        50885117,
        50884678,
        50884694,
        50885156,
        50884541,
        50884377,
        50884744,
        50886262,
        50886123,
        50884234,
        50886114,
        50884957,
        50884301,
        50885751,
        50884344,
        50885268,
        50884970,
        50885621,
        50884538,
        50884715,
        50885094,
        50885075,
        50886194,
        50884723,
        50885032,
        50884738,
        50884263,
        50884705,
        50885344,
        50884324,
        50884206,
        50885105,
        50886088,
        50884340,
        50884878,
        50884543,
        50884578,
        50885812,
        50884609,
        50884515,
        50884464,
        50884743,
        50884501,
        50886106,
        50885219,
        50885762,
        50884493,
        50886132,
        50884445,
        50885625,
        50884297,
        50884412,
        50884387,
        50884975
      ],
      "score": 357,
      "time": 1797212248,
      "title": "Young viewers are losing interest in AI-made content",
      "type": "story",
      "url": "https://kidscreen.com/2026/05/04/report-young-viewers-are-rapidly-losing-interest-in-ai-made-content/"
    },
    {
      "by": "cyphar",
      "descendants": 79,
      "id": 50883369,
      "kids": [
        50884221,
        50883799,
        50884197,
        50883684,
        50883916,
        50883781,
        50883977,
        50886222,
        50885685,
        50884358,
        50884213,
        50883942,
        50883710,
        50883370,
        50884374,
        50884118,
        50885019,
        50886139,
        50884038,
        50885179,
        50884560,
        50884236,
        50884400
      ],
      "score": 223,
      "time": 1797208281,
      "title": "CVE-2026-146431: Dropbear SSH Timing Leak Allows Extraction of Ecdsa Private Key",
      "type": "story",
      "url": "https://nvd.nist.gov/vuln/detail/cve-2026-146431"
    },
    {
      "by": "lumpa",
      "descendants": 53,
      "id": 50882876,
      "kids": [
        50883218,
        50883172,
        50884330,
        50884784,
        50883988,
        50885384,
        50883755,
        50884482,
        50883531,
        50883300,
        50883486,
        50883497,
        50883493,
        50883453,
        50886144,
        50884408,
        50883139,
        50884141,
        50884120,
        50884359
      ],
      "score": 274,
      "time": 1797204679,
      "title": "I’m leaving Canonical and planning to support open source software in Namibia",
      "type": "story",
      "url": "https://vurt.org/articles/leaving-canonical/"
    },
    {
      "by": "vickyonit",
      "descendants": 11,
      "id": 50885734,
      "kids": [
        50886244,
        50886021,
        50886113,
        50886081,
        50886167,
        50886018,
        50886237,
        50885999,
        50886254,
        50886039,
        50885916
      ],
      "score": 19,
      "time": 1797226462,
      "title": "High Disruption WhatsApp Business API",
      "type": "story",
      "url": "https://metastatus.com/whatsapp-business-api"
    },
    {
      "by": "ADevWithAnIdea",
      "descendants": 208,
      "id": 50880229,
      "kids": [
        50880689,
        50883760,
        50883063,
        50881361,
        50881890,
        50880959,
        50886153,
        50881768,
        50880632,
        50881571,
        50885782,
        50885449,
        50882880,
        50882240,
        50882279,
        50881744,
        50882893,
        50881018,
        50880519,
        50881973,
        50880576,
        50881999,
        50881130,
        50882791,
        50885756,
        50880897,
        50884413,
        50883636,
        50881270,
        50881608,
        50881613
      ],
      "score": 459,
      "time": 1797190798,
      "title": "Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release",
      "type": "story",
      "url": "https://gravitylinux.org/blog/m4-release/"
    },
    {
      "by": "david927",
      "descendants": 750,
      "id": 50880426,
      "kids": [
        50881858,
        50886247,
        50886161,
        50881318,
        50886073,
        50886220,
        50886245,
        50885832,
        50885291,
        50881236,
        50882078,
        50886166,
        50886249,
        50886182,
        50886190,
        50883699,
        50885679,
        50884520,
        50882760,
        50886155,
        50886199,
        50886086,
        50886150,
        50880801,
        50885210,
        50882869,
        50885353,
        50884347,
        50883948,
        50883238,
        50880852,
        50883131,
        50881411,
        50881938,
        50882837,
        50881342,
        50883142,
        50885003,
        50885399,
        50885605,
        50885436,
        50883232,
        50886037,
        50881202,
        50884719,
        50885983,
        50885571,
        50885471,
        50885845,
        50885294,
        50881198,
        50884837,
        50885510,
        50881796,
        50885791,
        50881025,
        50885988,
        50885873,
        50885803,
        50885133,
        50885727,
        50881650,
        50880953,
        50882302,
        50885737,
        50885495,
        50885057,
        50885821,
        50881233,
        50884614,
        50882918,
        50885351,
        50885190,
        50883235,
        50883938,
        50883621,
        50883725,
        50885682,
        50884960,
        50884592,
        50885870,
        50885112,
        50885376,
        50884667,
        50886130,
        50885136,
        50883051,
        50885786,
        50885366,
        50885104,
        50882968,
        50882920,
        50885434,
        50885269,
        50884266,
        50885678,
        50884809,
        50885311,
        50882102,
        50882664,
        50882348,
        50884670,
        50884999,
        50882225,
        50884435,
        50881564,
        50884804,
        50881645,
        50884533,
        50884747,
        50884742,
        50883844,
        50885686,
        50885519,
        50883276,
        50884053,
        50882713,
        50884936,
        50882731,
        50885443,
        50884658,
        50882037,
        50884059,
        50881285,
        50883525,
        50885274,
        50883393,
        50883199,
        50882267,
        50885171,
        50884281,
        50884121,
        50884490,
        50880496,
        50884842,
        50880839,
        50880733,
        50884722,
        50884272,
        50882738,
        50885382,
        50882995,
        50884717,
        50884134,
        50883105,
        50881560,
        50886034,
        50883934,
        50881537,
        50883981,
        50881526,
        50881448,
        50884161,
        50883701,
        50883868,
        50885328,
        50883806,
        50881993,
        50885233,
        50884725,
        50885432,
        50885193,
        50880954,
        50880723,
        50884643,
        50881839,
        50880786,
        50881142,
        50883494,
        50883833,
        50881139,
        50882735,
        50885407,
        50885203,
        50884292,
        50885317,
        50884147,
        50883832,
        50885004,
        50885818,
        50881848,
        50884333,
        50883611,
        50881432,
        50881408,
        50885030,
        50884862,
        50883354,
        50884402,
        50884855,
        50882931,
        50881510,
        50882211,
        50883889,
        50883087,
        50882972,
        50885230,
        50883608,
        50882023,
        50882474,
        50882830,
        50882700,
        50882162,
        50883537,
        50884409,
        50883251,
        50881087,
        50884247,
        50881678,
        50880765,
        50881980,
        50883819,
        50881990,
        50884054,
        50885092,
        50881948,
        50883997,
        50881064,
        50884072,
        50882846,
        50883480,
        50881662,
        50885080,
        50883516,
        50882961,
        50881536,
        50882377,
        50882712,
        50882106,
        50880751,
        50884295,
        50883571,
        50884806,
        50885050,
        50881605,
        50881296,
        50883800,
        50881656,
        50884011,
        50883032,
        50881657,
        50881038,
        50881712,
        50882168,
        50883244,
        50884194,
        50883193,
        50883798,
        50883766,
        50882820,
        50880638,
        50882334,
        50881639,
        50881737,
        50883995,
        50882130,
        50882927,
        50882640,
        50883407,
        50882723,
        50880907,
        50883045,
        50883274,
        50884293,
        50881019,
        50883040,
        50881646,
        50881588,
        50883814,
        50880652,
        50883211,
        50884669,
        50883615,
        50881706,
        50881316,
        50883481,
        50882243,
        50883344,
        50884931,
        50881208,
        50882151,
        50882574,
        50882410,
        50881547,
        50884468,
        50881205,
        50883394,
        50880668,
        50881748,
        50881491,
        50884010,
        50881977,
        50883225,
        50883162,
        50882611,
        50880893,
        50884758,
        50884474,
        50885419,
        50880732,
        50885357,
        50881544,
        50883137,
        50882999,
        50882186,
        50881328,
        50880909,
        50882962,
        50882527,
        50883482,
        50883785,
        50881273,
        50882449,
        50885939,
        50882407,
        50881533,
        50883750,
        50881883,
        50883060,
        50881186,
        50883100,
        50881100,
        50883426,
        50882805,
        50881648,
        50883573,
        50883388,
        50881326,
        50882230,
        50881497,
        50882940,
        50882455,
        50883823,
        50881847,
        50880892,
        50881336,
        50882728,
        50885444,
        50885429,
        50883108,
        50882844,
        50881421,
        50881069,
        50883022,
        50880903,
        50881203,
        50883445,
        50882490,
        50884231,
        50883492,
        50881183,
        50881450,
        50881398,
        50880601,
        50881189,
        50881677,
        50881505,
        50885515,
        50883437,
        50880789,
        50881384,
        50883097,
        50882127,
        50881523,
        50882647,
        50880802,
        50882758,
        50883579,
        50883061,
        50883818,
        50884386,
        50884013,
        50881556,
        50881425,
        50881096,
        50882959,
        50883227,
        50881943,
        50881071,
        50883098,
        50881621,
        50881257,
        50882338,
        50883103,
        50881089,
        50881672,
        50881624,
        50882214,
        50882587,
        50883562,
        50883007,
        50882620,
        50882451,
        50881156,
        50881266,
        50884137,
        50882185,
        50882096,
        50881190,
        50882719,
        50882757,
        50883018,
        50881826,
        50881390,
        50882306,
        50881587,
        50882024,
        50883923,
        50883088,
        50881150,
        50882617,
        50882434,
        50883171,
        50881245,
        50882286,
        50882793,
        50882167,
        50881743,
        50882358,
        50880712,
        50882544,
        50884972,
        50881779,
        50880624,
        50882560,
        50881256,
        50884429,
        50881739,
        50883255,
        50883067,
        50884697,
        50882456,
        50881763,
        50881060,
        50883433,
        50881952,
        50882990,
        50884051,
        50881988,
        50881951,
        50881580,
        50880844,
        50883519,
        50881885,
        50881376,
        50883147,
        50882197,
        50880781,
        50882129,
        50881783,
        50882858,
        50885855,
        50880635,
        50881332,
        50884104,
        50881946,
        50881444,
        50883002,
        50881692,
        50882591,
        50880731,
        50880625,
        50880777,
        50883567,
        50881276,
        50880666,
        50881516,
        50881509,
        50881134,
        50881642,
        50880985,
        50881569,
        50884019,
        50882973,
        50881486,
        50882573,
        50880816,
        50881062,
        50882173,
        50881112,
        50881124,
        50882521,
        50882596,
        50881910,
        50882492,
        50883050,
        50881474,
        50883182,
        50882165,
        50881309,
        50884853,
        50880837,
        50881148,
        50881210,
        50881893,
        50881597,
        50881220,
        50880764,
        50880767,
        50880481,
        50881453,
        50881271,
        50882552,
        50885583,
        50880737,
        50881321,
        50880618,
        50880670,
        50880994,
        50883460,
        50880818,
        50883241,
        50880882,
        50880917,
        50880742,
        50880730,
        50880479,
        50880785,
        50881067,
        50883333,
        50880873,
        50881137,
        50880927,
        50881115,
        50885394,
        50881752,
        50881664,
        50883623,
        50883430,
        50881750,
        50881625,
        50881300,
        50881827,
        50881878,
        50881138,
        50882800,
        50883585,
        50883698,
        50882381,
        50882028,
        50883303,
        50882177,
        50884284,
        50884682,
        50884548,
        50881165,
        50884519,
        50885529,
        50884414,
        50883197,
        50882448,
        50881652,
        50884017,
        50882054,
        50880949,
        50885091,
        50881301,
        50883824,
        50884219,
        50883637,
        50883496,
        50883301,
        50882578,
        50883044,
        50882982,
        50882753,
        50882278,
        50882137,
        50882010,
        50882009,
        50881961,
        50881942,
        50881545,
        50885628,
        50881322,
        50881196,
        50881082,
        50880997,
        50880970,
        50880735,
        50886268,
        50882589,
        50883947,
        50880826,
        50883448,
        50881840,
        50886162,
        50886062,
        50885926,
        50885745,
        50885582,
        50885118,
        50885442,
        50884484,
        50885285,
        50884811,
        50885574,
        50885161,
        50885373,
        50883704,
        50883653,
        50883940,
        50884838,
        50884200,
        50882941,
        50883292,
        50885070,
        50883176,
        50883418,
        50882903,
        50884350,
        50883973,
        50884449,
        50881913,
        50883885,
        50882932,
        50881213,
        50882362,
        50882885,
        50882666,
        50883858,
        50882479,
        50882149,
        50882672,
        50881472,
        50880887,
        50882971,
        50883312,
        50881042,
        50881926,
        50881962,
        50882098,
        50882461,
        50881275,
        50880726,
        50882124,
        50882296,
        50882485,
        50881845,
        50882308,
        50884210,
        50881920,
        50882284,
        50883560,
        50880912,
        50883309,
        50880703,
        50883458,
        50882134,
        50880910,
        50881540,
        50882276,
        50884187,
        50881465,
        50881227,
        50882749,
        50885481,
        50883011,
        50881041,
        50884745,
        50881627,
        50881197,
        50882845,
        50882210,
        50880711,
        50881464,
        50883908,
        50884503,
        50881211,
        50880572,
        50884642,
        50881126,
        50881173
      ],
      "score": 233,
      "text": "What are you working on? What have you been curious about lately?",
      "time": 1797191917,
      "title": "Ask HN: What are you working on? (December 2026)",
      "type": "story"
    },
    {
      "by": "jinqueeny",
      "descendants": 6,
      "id": 50788156,
      "kids": [
        50885892,
        50885689,
        50885825
      ],
      "score": 28,
      "time": 1796593635,
      "title": "Slatedb, Etcd in Rust",
      "type": "story",
      "url": "https://github.com/slatedb/slatedb"
    },
    {
      "by": "tommygamedev",
      "descendants": 18,
      "id": 50854572,
      "kids": [
        50885770,
        50886105,
        50886201,
        50886072,
        50886060,
        50886119,
        50885172,
        50885195,
        50885618,
        50885301,
        50854687,
        50885635,
        50885465,
        50885451,
        50861369
      ],
      "score": 34,
      "text": "The concept of the game is figuring out how to guide lasers to their objectives using mirrors and later other mechanics like beam splitters, portals, linked grids and more.<p>The game has an added element of finding the solution that gets every star, which requires using all pieces on the board, and there’s only one such solution per level.<p>If the introduction levels are too slow for you, you can give the daily puzzles a try. The daily puzzles come with 3 modes:<p>- Standard: a puzzle like the chapter levels, but with all mechanics allowed (excluding linked grids)<p>- Speed: a challenge to see how fast you can solve the puzzle. Only a solution with every star stops the timer. See how you compare to other players that day<p>- Hardcore: the laser device starts out disabled, but other pieces can still be rotated. The positions of the lasers are known, but you don’t know which of the four possible directions they&#x27;re pointing. Only one direction is the correct one and will solve the puzzle with every star. Can you find it?<p>Each chapter takes place in a different world, with its own artwork and music. As you play, you collect runes that will open a portal to the next world, with the goal of returning to your home world.<p>Game development:\nThe levels are created procedurally with a generator and filtered by a set of rules and conditions, the levels are picked by an agent judge panel and then finally reviewed by me before being put into the game. This was honestly the most challenging part. AI doesn’t understand well what “fun” and “challenging” means to a human, and these concepts are also hard to put into concrete metrics that you can measure. It took a lot of playtesting and iterations to get right.<p>I’m still working on improving the game, so any feedback is appreciated!<p>AI disclosure: the code is written with Claude Code, and I’ve used ChatGPT’s image generator for artwork. The sounds are created on Elevenlabs and the music with Google Flow Music.",
      "time": 1797003663,
      "title": "Show HN: A logic puzzle game where you guide lasers with mirrors and portals",
      "type": "story",
      "url": "https://lasergrid.app/?from=rd-hn2"
    },
    {
      "by": "bitrotlab",
      "descendants": 1,
      "id": 50853857,
      "kids": [
        50886204,
        50886211,
        50853858
      ],
      "score": 13,
      "time": 1797000742,
      "title": "An Interactive HDD Simulator",
      "type": "story",
      "url": "https://bitrotlab.com/hdd-simulator/"
    },
    {
      "by": "leephillips",
      "descendants": 139,
      "id": 50839932,
      "kids": [
        50880011,
        50881786,
        50886124,
        50886265,
        50880945,
        50885101,
        50880634,
        50882851,
        50881302,
        50879831,
        50882976,
        50884416,
        50880482,
        50879993,
        50880679,
        50880573,
        50881864,
        50879874,
        50880254
      ],
      "score": 309,
      "time": 1796918076,
      "title": "The SØPHIA Android app can spot undercover cop cars using WiFi and Bluetooth",
      "type": "story",
      "url": "https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth"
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
      "title": "I Got Fired from the Family IT Department",
      "description": "For twenty years, I have been the family IT department.  The job had no title and no salary. It came...",
      "url": "https://dev.to/debashish_ghosal/i-got-fired-from-the-family-it-department-3ih7",
      "tags": "discuss, ai, career, humor",
      "reactions": 5,
      "comments": 0,
      "reading_time": 2,
      "author": "debashish_ghosal"
    },
    {
      "title": "Roast my portfolio: brutal feedback wanted on manthanbhatt.dev",
      "description": "I just finished rebuilding my personal site, manthanbhatt.dev, and I want honest feedback before I...",
      "url": "https://dev.to/manthanbhatt/roast-my-portfolio-brutal-feedback-wanted-on-manthanbhattdev-2ebj",
      "tags": "showdev, webdev, discuss, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 1,
      "author": "manthanbhatt"
    },
    {
      "title": "tailor fit",
      "description": "Two Developers, One AI: Shipping TailorFit with Claude Code   Draft for #23, expanded from...",
      "url": "https://dev.to/yifeicarrots/tailor-fit-3djd",
      "tags": "buildinpublic, career, claude, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "yifeicarrots"
    },
    {
      "title": "I Scored the GitHub Profiles of 147 Famous Developers — Average: 52/100",
      "description": "I built a GitHub profile score calculator and ran it on 147 famous developers — Theo Browne, Jack...",
      "url": "https://dev.to/shashwat1319/i-scored-the-github-profiles-of-147-famous-developers-average-52100-3a8o",
      "tags": "github, showdev, career, webdev",
      "reactions": 1,
      "comments": 2,
      "reading_time": 2,
      "author": "shashwat1319"
    },
    {
      "title": "Why Two-Column PDF Resumes Scramble in Workday (and How to Catch It Client-Side with pdfjs-dist)",
      "description": "A PDF does not store paragraphs, columns, or tables. Inside a compiled PDF content stream, text lives...",
      "url": "https://dev.to/louis_propdev/why-two-column-pdf-resumes-scramble-in-workday-and-how-to-catch-it-client-side-with-pdfjs-dist-1i16",
      "tags": "webdev, typescript, pdf, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "louis_propdev"
    },
    {
      "title": "Nobody checks the manager's references",
      "description": "Nobody checks the manager's references.  Companies will spend three weeks checking a candidate's past...",
      "url": "https://dev.to/osamaqotb/nobody-checks-the-managers-references-15ap",
      "tags": "career, culture, hiring, management",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "osamaqotb"
    },
    {
      "title": "We Built a Job Search That Reads 82,000 Company Careers Pages",
      "description": "OpenRoles lists 1.5 million open jobs taken from employers' own hiring systems, with a resume matcher...",
      "url": "https://dev.to/faheen_ahamed_5702a254152/we-built-a-job-search-that-reads-82000-company-careers-pages-1iog",
      "tags": "jobs, career, remote, webdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "faheen_ahamed_5702a254152"
    },
    {
      "title": "Stop Spam on Your Contact Form: Honeypot, Rate Limits and Cloudflare Turnstile in Node.js",
      "description": "The first \"support ticket\" on my API's contact form looked like a customer, until I read it. The...",
      "url": "https://dev.to/authly/stop-spam-on-your-contact-form-honeypot-rate-limits-and-cloudflare-turnstile-in-nodejs-13m0",
      "tags": "ai, javascript, career, cloud",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "authly"
    },
    {
      "title": "Are Canva Resumes ATS-Friendly? Test Yours First",
      "description": "Are Canva resumes ATS-friendly? Sometimes. Sidebar boxes, icons and skill bars export out of order. See weak vs fixed parsed text and a 5-minute PDF test.",
      "url": "https://dev.to/muhammadalimughal/are-canva-resumes-ats-friendly-test-yours-first-cmg",
      "tags": "career, resume, jobsearch, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "muhammadalimughal"
    },
    {
      "title": "Indian Engineers in Japan: Score Your HSP Points Before You Sign — 70 Means PR in 3 Years, 80 in 1",
      "description": "If you are an Indian software engineer comparing a Japan offer with staying put, the salary is only...",
      "url": "https://dev.to/kyshepard/indian-engineers-in-japan-score-your-hsp-points-before-you-sign-70-means-pr-in-3-years-80-in-1-3k1h",
      "tags": "japan, career, visa, india",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "kyshepard"
    }
  ]
}
```

