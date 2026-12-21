# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-21 06:31:31 UTC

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
      "forks": 2192,
      "added_stars": 10070,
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
          "username": "sucipnoto5-bit",
          "href": "https://github.com/sucipnoto5-bit",
          "avatar": "https://avatars.githubusercontent.com/u/266496692"
        },
        {
          "username": "wym572",
          "href": "https://github.com/wym572",
          "avatar": "https://avatars.githubusercontent.com/u/3462704"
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
      "forks": 486,
      "added_stars": 4287,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 12961,
      "added_stars": 19558,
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
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14674,
      "added_stars": 1992,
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
      "author": "bookorbit",
      "repo": "bookorbit",
      "avatar": "https://github.com/bookorbit.png",
      "repo_link": "https://github.com/bookorbit/bookorbit",
      "desc": "BookOrbit: Your Reading Space",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 661,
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
      "author": "yikart",
      "repo": "AiToEarn",
      "avatar": "https://github.com/yikart.png",
      "repo_link": "https://github.com/yikart/AiToEarn",
      "desc": "Let's use AI to Earn!",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5243,
      "added_stars": 1518,
      "builtBy": [
        {
          "username": "niuwenzheng",
          "href": "https://github.com/niuwenzheng",
          "avatar": "https://avatars.githubusercontent.com/u/30893307"
        },
        {
          "username": "gaozhenqiang",
          "href": "https://github.com/gaozhenqiang",
          "avatar": "https://avatars.githubusercontent.com/u/88360790"
        },
        {
          "username": "Yuuki-Sakura",
          "href": "https://github.com/Yuuki-Sakura",
          "avatar": "https://avatars.githubusercontent.com/u/54829481"
        },
        {
          "username": "whh2333",
          "href": "https://github.com/whh2333",
          "avatar": "https://avatars.githubusercontent.com/u/70197018"
        },
        {
          "username": "gao1234-prog",
          "href": "https://github.com/gao1234-prog",
          "avatar": "https://avatars.githubusercontent.com/u/208151450"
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
      "forks": 6467,
      "added_stars": 1771,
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
      "author": "monid-ai",
      "repo": "monid",
      "avatar": "https://github.com/monid-ai.png",
      "repo_link": "https://github.com/monid-ai/monid",
      "desc": "Monid - OpenRouter for agent tools. Join our community at https://discord.gg/rQzztcgJV8",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 828,
      "added_stars": 493,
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
      "author": "garrytan",
      "repo": "gstack",
      "avatar": "https://github.com/garrytan.png",
      "repo_link": "https://github.com/garrytan/gstack",
      "desc": "Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 21483,
      "added_stars": 1357,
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
      "author": "netease-youdao",
      "repo": "LobsterAI",
      "avatar": "https://github.com/netease-youdao.png",
      "repo_link": "https://github.com/netease-youdao/LobsterAI",
      "desc": "Open-source, local-first desktop AI agent powered by DeepSeek Harness (DSH) — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom, Feishu, DingTalk, QQ, Telegram & Discord.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1075,
      "added_stars": 152,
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
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10402,
      "added_stars": 9437,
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
      "author": "davidondrej",
      "repo": "cloudroom",
      "avatar": "https://github.com/davidondrej.png",
      "repo_link": "https://github.com/davidondrej/cloudroom",
      "desc": "Cloud agents for any harness. Claude Code, Codex, Pi, and OpenCode run in isolated sandboxes, and live sessions move between your Mac and the cloud.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 429,
      "added_stars": 358,
      "builtBy": [
        {
          "username": "davidondrej",
          "href": "https://github.com/davidondrej",
          "avatar": "https://avatars.githubusercontent.com/u/131768515"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "carrdylan52",
          "href": "https://github.com/carrdylan52",
          "avatar": "https://avatars.githubusercontent.com/u/17089587"
        },
        {
          "username": "jparker2006",
          "href": "https://github.com/jparker2006",
          "avatar": "https://avatars.githubusercontent.com/u/85816763"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "CodebuffAI",
      "repo": "freebuff",
      "avatar": "https://github.com/CodebuffAI.png",
      "repo_link": "https://github.com/CodebuffAI/freebuff",
      "desc": "Free unlimited AI coding agent for desktop, terminal (CLI), browser, and full-stack app deployment — plus Buffy personal AI assistant. Used by 1M+ developers.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1643,
      "added_stars": 294,
      "builtBy": [
        {
          "username": "jahooma",
          "href": "https://github.com/jahooma",
          "avatar": "https://avatars.githubusercontent.com/u/1593821"
        },
        {
          "username": "brandonkachen",
          "href": "https://github.com/brandonkachen",
          "avatar": "https://avatars.githubusercontent.com/u/9735006"
        },
        {
          "username": "charleslien",
          "href": "https://github.com/charleslien",
          "avatar": "https://avatars.githubusercontent.com/u/26100741"
        },
        {
          "username": "venkr",
          "href": "https://github.com/venkr",
          "avatar": "https://avatars.githubusercontent.com/u/21302375"
        }
      ]
    },
    {
      "author": "spin311",
      "repo": "epic-free-games-claim",
      "avatar": "https://github.com/spin311.png",
      "repo_link": "https://github.com/spin311/epic-free-games-claim",
      "desc": "Browser extension that automatically claims free games from the Epic Games Store, Steam, GOG, IndieGala and Prime Gaming. Chrome & Firefox. Free and open source (GPL-3.0).",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 117,
      "added_stars": 841,
      "builtBy": [
        {
          "username": "spin311",
          "href": "https://github.com/spin311",
          "avatar": "https://avatars.githubusercontent.com/u/79504899"
        },
        {
          "username": "jakedev796",
          "href": "https://github.com/jakedev796",
          "avatar": "https://avatars.githubusercontent.com/u/178037121"
        },
        {
          "username": "eg-program-01",
          "href": "https://github.com/eg-program-01",
          "avatar": "https://avatars.githubusercontent.com/u/369305262"
        },
        {
          "username": "flaviomartil",
          "href": "https://github.com/flaviomartil",
          "avatar": "https://avatars.githubusercontent.com/u/60192455"
        },
        {
          "username": "ValenArb",
          "href": "https://github.com/ValenArb",
          "avatar": "https://avatars.githubusercontent.com/u/72178696"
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
      "forks": 742,
      "added_stars": 1412,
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
      "author": "konvajs",
      "repo": "konva",
      "avatar": "https://github.com/konvajs.png",
      "repo_link": "https://github.com/konvajs/konva",
      "desc": "Konva.js is an HTML5 Canvas JavaScript framework for interactive graphics, design editors, whiteboards, and diagrams. Scene graph with events, drag and drop, transforms, animations, and export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1139,
      "added_stars": 301,
      "builtBy": [
        {
          "username": "lavrton",
          "href": "https://github.com/lavrton",
          "avatar": "https://avatars.githubusercontent.com/u/1443320"
        },
        {
          "username": "ericdrowell",
          "href": "https://github.com/ericdrowell",
          "avatar": "https://avatars.githubusercontent.com/u/1498774"
        },
        {
          "username": "ippo615",
          "href": "https://github.com/ippo615",
          "avatar": "https://avatars.githubusercontent.com/u/3254210"
        },
        {
          "username": "jfollas",
          "href": "https://github.com/jfollas",
          "avatar": "https://avatars.githubusercontent.com/u/1516231"
        },
        {
          "username": "VladimirTechMan",
          "href": "https://github.com/VladimirTechMan",
          "avatar": "https://avatars.githubusercontent.com/u/1228301"
        }
      ]
    },
    {
      "author": "cloudflare",
      "repo": "cloudflare-os",
      "avatar": "https://github.com/cloudflare.png",
      "repo_link": "https://github.com/cloudflare/cloudflare-os",
      "desc": "Agent workspace built on Cloudflare Workers for creating documents, building apps, and running agents with your company’s context and systems.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1534,
      "added_stars": 170,
      "builtBy": [
        {
          "username": "kentonv",
          "href": "https://github.com/kentonv",
          "avatar": "https://avatars.githubusercontent.com/u/4001805"
        },
        {
          "username": "ndisidore",
          "href": "https://github.com/ndisidore",
          "avatar": "https://avatars.githubusercontent.com/u/1103087"
        },
        {
          "username": "Maximo-Guk",
          "href": "https://github.com/Maximo-Guk",
          "avatar": "https://avatars.githubusercontent.com/u/62088388"
        },
        {
          "username": "jonesphillip",
          "href": "https://github.com/jonesphillip",
          "avatar": "https://avatars.githubusercontent.com/u/7978631"
        },
        {
          "username": "maxwellpeterson",
          "href": "https://github.com/maxwellpeterson",
          "avatar": "https://avatars.githubusercontent.com/u/64494795"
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
      "forks": 17309,
      "added_stars": 34850,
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
      "forks": 8035,
      "added_stars": 4351,
      "builtBy": [
        {
          "username": "multica-agent",
          "href": "https://github.com/multica-agent",
          "avatar": "https://avatars.githubusercontent.com/u/280515704"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Bohan-J",
          "href": "https://github.com/Bohan-J",
          "avatar": "https://avatars.githubusercontent.com/u/52446949"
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
      "forks": 15108,
      "added_stars": 973,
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
      "forks": 9537,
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
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3718,
      "added_stars": 2160,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1106,
      "added_stars": 1737,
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
      "author": "gofiber",
      "repo": "fiber",
      "avatar": "https://github.com/gofiber.png",
      "repo_link": "https://github.com/gofiber/fiber",
      "desc": "⚡️ Express inspired web framework written in Go",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2258,
      "added_stars": 1012,
      "builtBy": [
        {
          "username": "ReneWerner87",
          "href": "https://github.com/ReneWerner87",
          "avatar": "https://avatars.githubusercontent.com/u/7063188"
        },
        {
          "username": "Fenny",
          "href": "https://github.com/Fenny",
          "avatar": "https://avatars.githubusercontent.com/u/25108519"
        },
        {
          "username": "gaby",
          "href": "https://github.com/gaby",
          "avatar": "https://avatars.githubusercontent.com/u/835733"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "forks": 400,
      "added_stars": 5023,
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
      "author": "RuoJi6",
      "repo": "ARTEX",
      "avatar": "https://github.com/RuoJi6.png",
      "repo_link": "https://github.com/RuoJi6/ARTEX",
      "desc": "Autumn-27/ARTEX 原始仓库开发者，现继续维护开源版本。Original repo developer of Autumn-27/ARTEX, now continuing the open-source version.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2393,
      "added_stars": 1828,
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
          "username": "black-hak",
          "href": "https://github.com/black-hak",
          "avatar": "https://avatars.githubusercontent.com/u/248512206"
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
      "forks": 6388,
      "added_stars": 722,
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
      "author": "grafana",
      "repo": "loki",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/loki",
      "desc": "Like Prometheus, but for logs.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4259,
      "added_stars": 565,
      "builtBy": [
        {
          "username": "JStickler",
          "href": "https://github.com/JStickler",
          "avatar": "https://avatars.githubusercontent.com/u/4106682"
        },
        {
          "username": "chaudum",
          "href": "https://github.com/chaudum",
          "avatar": "https://avatars.githubusercontent.com/u/281260"
        },
        {
          "username": "cyriltovena",
          "href": "https://github.com/cyriltovena",
          "avatar": "https://avatars.githubusercontent.com/u/1053421"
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
      "forks": 7504,
      "added_stars": 6667,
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
      "author": "spf13",
      "repo": "viper",
      "avatar": "https://github.com/spf13.png",
      "repo_link": "https://github.com/spf13/viper",
      "desc": "Go configuration with fangs",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2243,
      "added_stars": 230,
      "builtBy": [
        {
          "username": "sagikazarmark",
          "href": "https://github.com/sagikazarmark",
          "avatar": "https://avatars.githubusercontent.com/u/1226384"
        },
        {
          "username": "spf13",
          "href": "https://github.com/spf13",
          "avatar": "https://avatars.githubusercontent.com/u/173412"
        },
        {
          "username": "bep",
          "href": "https://github.com/bep",
          "avatar": "https://avatars.githubusercontent.com/u/394382"
        },
        {
          "username": "spacez320",
          "href": "https://github.com/spacez320",
          "avatar": "https://avatars.githubusercontent.com/u/805695"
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
      "forks": 13878,
      "added_stars": 6302,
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
      "author": "k3s-io",
      "repo": "k3s",
      "avatar": "https://github.com/k3s-io.png",
      "repo_link": "https://github.com/k3s-io/k3s",
      "desc": "Lightweight Kubernetes",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2817,
      "added_stars": 424,
      "builtBy": [
        {
          "username": "brandond",
          "href": "https://github.com/brandond",
          "avatar": "https://avatars.githubusercontent.com/u/370103"
        },
        {
          "username": "erikwilson",
          "href": "https://github.com/erikwilson",
          "avatar": "https://avatars.githubusercontent.com/u/1999874"
        },
        {
          "username": "dereknola",
          "href": "https://github.com/dereknola",
          "avatar": "https://avatars.githubusercontent.com/u/11727736"
        },
        {
          "username": "ibuildthecloud",
          "href": "https://github.com/ibuildthecloud",
          "avatar": "https://avatars.githubusercontent.com/u/1754002"
        },
        {
          "username": "manuelbuil",
          "href": "https://github.com/manuelbuil",
          "avatar": "https://avatars.githubusercontent.com/u/16151814"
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
      "forks": 5510,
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
      "author": "tailscale",
      "repo": "tailcat",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailcat",
      "desc": "like netcat, but over Tailscale's data plane, without Tailscale's control plane",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 602,
      "added_stars": 2522,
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
      "author": "tinygo-org",
      "repo": "tinygo",
      "avatar": "https://github.com/tinygo-org.png",
      "repo_link": "https://github.com/tinygo-org/tinygo",
      "desc": "Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1165,
      "added_stars": 353,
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
      "author": "rclone",
      "repo": "rclone",
      "avatar": "https://github.com/rclone.png",
      "repo_link": "https://github.com/rclone/rclone",
      "desc": "\"rsync for cloud storage\" - Google Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Wasabi, Google Cloud Storage, Azure Blob, Azure Files, Yandex Files",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5899,
      "added_stars": 862,
      "builtBy": [
        {
          "username": "ncw",
          "href": "https://github.com/ncw",
          "avatar": "https://avatars.githubusercontent.com/u/536803"
        },
        {
          "username": "albertony",
          "href": "https://github.com/albertony",
          "avatar": "https://avatars.githubusercontent.com/u/12441419"
        },
        {
          "username": "nielash",
          "href": "https://github.com/nielash",
          "avatar": "https://avatars.githubusercontent.com/u/31582349"
        },
        {
          "username": "ivandeex",
          "href": "https://github.com/ivandeex",
          "avatar": "https://avatars.githubusercontent.com/u/9028053"
        },
        {
          "username": "B4dM4n",
          "href": "https://github.com/B4dM4n",
          "avatar": "https://avatars.githubusercontent.com/u/448169"
        }
      ]
    },
    {
      "author": "SagerNet",
      "repo": "sing-box",
      "avatar": "https://github.com/SagerNet.png",
      "repo_link": "https://github.com/SagerNet/sing-box",
      "desc": "The universal proxy platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5127,
      "added_stars": 1148,
      "builtBy": [
        {
          "username": "nekohasekai",
          "href": "https://github.com/nekohasekai",
          "avatar": "https://avatars.githubusercontent.com/u/56506714"
        },
        {
          "username": "Mahdi-zarei",
          "href": "https://github.com/Mahdi-zarei",
          "avatar": "https://avatars.githubusercontent.com/u/80265960"
        },
        {
          "username": "macronut",
          "href": "https://github.com/macronut",
          "avatar": "https://avatars.githubusercontent.com/u/4027187"
        },
        {
          "username": "flyzstu",
          "href": "https://github.com/flyzstu",
          "avatar": "https://avatars.githubusercontent.com/u/94161727"
        },
        {
          "username": "NagaseMinato",
          "href": "https://github.com/NagaseMinato",
          "avatar": "https://avatars.githubusercontent.com/u/80738880"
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
      "forks": 2702,
      "added_stars": 1270,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19757,
      "added_stars": 4075,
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
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3671,
      "added_stars": 26947,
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
      "forks": 7827,
      "added_stars": 15273,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10870,
      "added_stars": 6220,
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
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6885,
      "added_stars": 14224,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24616,
      "added_stars": 12753,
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
      "forks": 1383,
      "added_stars": 9511,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10092,
      "added_stars": 10441,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2503,
      "added_stars": 2360,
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
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7947,
      "added_stars": 5179,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2195,
      "added_stars": 1809,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2382,
      "added_stars": 5283,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 482,
      "added_stars": 619,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 62861,
      "added_stars": 11175,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17408,
      "added_stars": 14474,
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
      "forks": 2669,
      "added_stars": 2707,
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
      "forks": 3799,
      "added_stars": 5266,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6623,
      "added_stars": 11521,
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
      "author": "ayghri",
      "repo": "i-have-adhd",
      "avatar": "https://github.com/ayghri.png",
      "repo_link": "https://github.com/ayghri/i-have-adhd",
      "desc": "A skill to stop your coding agent from burying the answer. ADHD-friendly output.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3975,
      "added_stars": 5675,
      "builtBy": [
        {
          "username": "ayghri",
          "href": "https://github.com/ayghri",
          "avatar": "https://avatars.githubusercontent.com/u/32200675"
        },
        {
          "username": "thejesh23",
          "href": "https://github.com/thejesh23",
          "avatar": "https://avatars.githubusercontent.com/u/35212698"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "SillyDark",
          "href": "https://github.com/SillyDark",
          "avatar": "https://avatars.githubusercontent.com/u/116559191"
        },
        {
          "username": "commie70",
          "href": "https://github.com/commie70",
          "avatar": "https://avatars.githubusercontent.com/u/57289446"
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
      "forks": 19273,
      "added_stars": 8244,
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
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 92,
      "comments": 53,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Benchmarking Gemini Decision 2 vs. Decision 1",
      "description": "Speed, confidence calibration, and a surprise latency crossover from 1 to 1,000...",
      "url": "https://dev.to/gde/benchmarking-gemini-decision-2-vs-decision-1-1eni",
      "tags": "gemini, googlecloud, googleappsscript, python",
      "reactions": 16,
      "comments": 6,
      "reading_time": 11,
      "author": "tanaike"
    },
    {
      "title": "How SynthID hides a watermark in AI text (and why it skips code)",
      "description": "A couple of years ago you could catch AI images by counting fingers. Models got better, and people...",
      "url": "https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d",
      "tags": "ai, gemini, machinelearning, python",
      "reactions": 44,
      "comments": 16,
      "reading_time": 7,
      "author": "annthurium"
    },
    {
      "title": "The ADK Hello World on a Cloud TPU VM, Next to Gemma 4",
      "description": "The ADK 2.x hello world agent runs on the host CPU of a Cloud TPU v5e-1 and calls Gemma 4 E2B on vLLM at 127.0.0.1. Scored by code over 200 sessions, it answers right 200 times in 200, at 1.27 seconds per question.",
      "url": "https://dev.to/gde/the-adk-hello-world-on-a-cloud-tpu-vm-next-to-gemma-4-5b9b",
      "tags": "gemma, adk, tpu, vllm",
      "reactions": 17,
      "comments": 1,
      "reading_time": 9,
      "author": "xbill"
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
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 103,
      "comments": 17,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Gemini 4 Helium Against Neon, Hydrogen, Carbon, Argon, Flash and Gemma: Same Scores, Smallest Bill",
      "description": "Gemini 4 Helium through the Gemini API on GSM8K, BFCL and all 30 AIME 2025 problems, beside the seven Gemini and Gemma models measured before. It scores level with every Gemini 4 model, costs a quarter of Neon on short problems and a third on hard ones, and answers hard problems faster than Neon on every one.",
      "url": "https://dev.to/gde/gemini-4-helium-against-neon-hydrogen-carbon-argon-flash-and-gemma-same-scores-smallest-bill-2o8l",
      "tags": "gemini, gemma, benchmark, ai",
      "reactions": 21,
      "comments": 2,
      "reading_time": 8,
      "author": "xbill"
    },
    {
      "title": "Agents CLI 2.0 alpha: CLI for coding agents, Command Center for humans",
      "description": "Your coding agent drives Agents CLI in the terminal. Agent Command Center in 2.0 alpha shows you the same runs, traces, and evals, so you control the loop.",
      "url": "https://dev.to/googlecloud/agents-cli-20-alpha-cli-for-coding-agents-command-center-for-humans-1maf",
      "tags": "agents, ai, cli, opensource",
      "reactions": 9,
      "comments": 2,
      "reading_time": 9,
      "author": "eliasecchi"
    },
    {
      "title": "Postgres Is Healthy. Can My Agent Use Its Database Yet?",
      "description": "PostgreSQL said it was accepting connections. My first query immediately failed with relation...",
      "url": "https://dev.to/gde/postgres-is-healthy-can-my-agent-use-its-database-yet-3133",
      "tags": "testing, docker, postgres, devops",
      "reactions": 27,
      "comments": 25,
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
      "title": "Pattern Matching for C++29",
      "url": "https://mpark.github.io/programming/2026/11/30/pattern-matching-for-cpp29/",
      "score": 3,
      "comments": 0,
      "tags": [
        "c++"
      ],
      "id": "v42p9p"
    },
    {
      "title": "The Invisible Prison",
      "url": "https://www.youtube.com/watch?v=8v0lqe8j58Y",
      "score": 2,
      "comments": 0,
      "tags": [
        "art",
        "video"
      ],
      "id": "kwsiyu"
    },
    {
      "title": "Unexpected goal drift during use of an internal model outside its approved safety case",
      "url": "https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/",
      "score": 0,
      "comments": 0,
      "tags": [
        "ai"
      ],
      "id": "zorod5"
    },
    {
      "title": "We're probably looking at the end of running \"stable versions\"",
      "url": "https://utcc.utoronto.ca/~cks/space/blog/sysadmin/StableVersionsLikelyNoMore",
      "score": 4,
      "comments": 4,
      "tags": [
        "culture",
        "programming",
        "security"
      ],
      "id": "y0iwmd"
    },
    {
      "title": "yubikey-agent, Now with Post-Quantum SSH Keys",
      "url": "https://words.filippo.io/yubikey-agent-pqc/",
      "score": 13,
      "comments": 0,
      "tags": [
        "release",
        "security"
      ],
      "id": "l1bhmq"
    },
    {
      "title": "How I made a custom game engine and released my first indie game",
      "url": "https://www.youtube.com/watch?v=vgLJN18-FWI",
      "score": 5,
      "comments": 0,
      "tags": [
        "c++",
        "games",
        "graphics",
        "video"
      ],
      "id": "jwv7eq"
    },
    {
      "title": "We have protobuf at home",
      "url": "https://linkdd.github.io/blog/posts/2026-12-20-we-have-protobuf-at-home/",
      "score": 24,
      "comments": 3,
      "tags": [
        "c",
        "programming"
      ],
      "id": "ahbqfs"
    },
    {
      "title": "A 17 year old macOS bug",
      "url": "https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug",
      "score": 20,
      "comments": 1,
      "tags": [
        "c",
        "osdev"
      ],
      "id": "prxzq7"
    },
    {
      "title": "Oxygen Labs Project Experimenting With New KDE Styling Concepts",
      "url": "https://www.phoronix.com/news/KDE-Oxygen-Labs-Styling",
      "score": 6,
      "comments": 8,
      "tags": [
        "design",
        "linux"
      ],
      "id": "k8cwwf"
    },
    {
      "title": "Postmortem on Compiler Explorer hacks 2026-12-17 through 2026-12-19",
      "url": "https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593",
      "score": 41,
      "comments": 4,
      "tags": [
        "security"
      ],
      "id": "bqr7fk"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "v_e_r_n_e",
      "descendants": 480,
      "id": 50983207,
      "kids": [
        50984833,
        50984603,
        50984716,
        50984855,
        50984625,
        50985789,
        50985708,
        50986449,
        50986162,
        50984467,
        50984989,
        50984622,
        50985754,
        50984640,
        50985767,
        50985208,
        50985555,
        50985874,
        50985902,
        50984971,
        50985373,
        50985543,
        50985696,
        50985139,
        50985999,
        50984828,
        50984895,
        50984990,
        50984604,
        50985561,
        50985109,
        50984983,
        50984408,
        50986617,
        50985917,
        50985237,
        50986199,
        50986201,
        50984240,
        50984318,
        50984460,
        50983482,
        50984432,
        50986299,
        50984925,
        50985864,
        50986252,
        50986153,
        50985060,
        50984916,
        50986406,
        50986286,
        50986359,
        50986214,
        50985523,
        50986353,
        50984824,
        50986593,
        50984835,
        50984954,
        50985785,
        50986457,
        50985264,
        50985460,
        50984512,
        50986218,
        50985014,
        50985718,
        50984776,
        50985776,
        50986110,
        50985951,
        50985494,
        50986200,
        50984412,
        50986282,
        50984762,
        50984766,
        50984908,
        50985504,
        50984574,
        50984165
      ],
      "score": 1004,
      "time": 1797810636,
      "title": "Goodbye, Anthropic",
      "type": "story",
      "url": "https://verne.sh/goodbye-anthropic/"
    },
    {
      "by": "zanek",
      "descendants": 160,
      "id": 50983657,
      "kids": [
        50986553,
        50985071,
        50986241,
        50983886,
        50985045,
        50983829,
        50985160,
        50984757,
        50985879,
        50985676,
        50984977,
        50984926,
        50984994,
        50984455,
        50985101,
        50985681,
        50984282,
        50984808,
        50986445,
        50985980,
        50984325,
        50985564,
        50984903,
        50985117,
        50984518,
        50985215,
        50983730,
        50986192,
        50986160,
        50986048,
        50985602,
        50984453,
        50986096,
        50984988,
        50985553
      ],
      "score": 480,
      "time": 1797813677,
      "title": "Anthropic's Endgame: AI Guardrails Enforced by Law, Verified by Cryptography",
      "type": "story",
      "url": "https://danclark.org/blog/anthropic-verified-ai-guardrails"
    },
    {
      "by": "nreece",
      "descendants": 87,
      "id": 50984235,
      "kids": [
        50986611,
        50985261,
        50985866,
        50985291,
        50984811,
        50985409,
        50985539,
        50985596,
        50986319,
        50984887,
        50985000,
        50985383,
        50985801,
        50985583,
        50986368,
        50986607,
        50986472,
        50986251,
        50985984,
        50985365,
        50984933,
        50985037,
        50984866,
        50986545,
        50986269,
        50986469,
        50985073,
        50985786,
        50984883,
        50985061,
        50985573,
        50984804,
        50985560,
        50984897,
        50986167,
        50984799,
        50985897,
        50985841,
        50984815,
        50985576,
        50985151,
        50984446,
        50985657,
        50985833
      ],
      "score": 190,
      "time": 1797818311,
      "title": "EY study: 58% employees say checking the output of AI agents takes more effort",
      "type": "story",
      "url": "https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned"
    },
    {
      "by": "sdko",
      "descendants": 174,
      "id": 50980867,
      "kids": [
        50983394,
        50984401,
        50983200,
        50980927,
        50983133,
        50983739,
        50983125,
        50984575,
        50985660,
        50984500,
        50983290,
        50983916,
        50982980,
        50984285,
        50983105,
        50981621,
        50986068,
        50982345,
        50981007,
        50983156,
        50984690,
        50982536,
        50984289,
        50983167,
        50985094,
        50982278,
        50981472,
        50983735,
        50982929,
        50983094,
        50982194
      ],
      "score": 629,
      "time": 1797796325,
      "title": "I got a live feed of everyone's Gemini chat titles",
      "type": "story",
      "url": "https://paul.koeck.dev/writeups/gemini-chat-titles"
    },
    {
      "by": "tomclancy",
      "descendants": 53,
      "id": 50983461,
      "kids": [
        50984473,
        50983936,
        50983873,
        50986207,
        50985751,
        50983818,
        50984583,
        50984429,
        50983926,
        50985877,
        50984142
      ],
      "score": 128,
      "time": 1797812536,
      "title": "Japan's smartphone act at one year: app fees fall, 4% switched browser or search",
      "type": "story",
      "url": "https://tokyobrief.com/articles/japan-smartphone-act-one-year-app-fees-choice-screens"
    },
    {
      "by": "pcvarmint",
      "descendants": 67,
      "id": 50984048,
      "kids": [
        50986181,
        50984534,
        50984684,
        50985072,
        50984230,
        50985136,
        50984537,
        50985364,
        50986512,
        50985098,
        50985153,
        50985379,
        50984278,
        50984620,
        50986548,
        50985570
      ],
      "score": 361,
      "time": 1797816652,
      "title": "Anthropic to block Claude from being used to pretrain new AI models",
      "type": "story",
      "url": "https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html"
    },
    {
      "by": "csomar",
      "descendants": 1061,
      "id": 50977627,
      "kids": [
        50979500,
        50983335,
        50981564,
        50980813,
        50980227,
        50986237,
        50981229,
        50983180,
        50981157,
        50980753,
        50980244,
        50978531,
        50980194,
        50980637,
        50978980,
        50980839,
        50980446,
        50982204,
        50980682,
        50979260,
        50985710,
        50981613,
        50982229,
        50986263,
        50981734,
        50985179,
        50983103,
        50980306,
        50981784,
        50978476,
        50985436,
        50986317,
        50983910,
        50980255,
        50982614,
        50983539,
        50982419,
        50983109,
        50981939,
        50983862,
        50981645,
        50982525,
        50985137,
        50981251,
        50983570,
        50978760,
        50978965,
        50980953,
        50984098,
        50981208,
        50985466,
        50984049,
        50982970,
        50983995,
        50981464,
        50981606,
        50983142,
        50984470,
        50982947,
        50982605,
        50980321,
        50985582,
        50982524,
        50981525,
        50983429,
        50986044,
        50984053,
        50981025,
        50982032,
        50982143,
        50977878,
        50982183,
        50982011,
        50984043,
        50980359,
        50981981,
        50980404,
        50985777,
        50984914,
        50986213,
        50980580,
        50983336,
        50981029,
        50981946,
        50981732,
        50980584,
        50986032,
        50981819,
        50984135,
        50985441,
        50981582,
        50983300,
        50979065,
        50985016,
        50978715,
        50982139,
        50980373,
        50981867,
        50981263,
        50983892,
        50978947,
        50983643,
        50980810,
        50982642,
        50981287,
        50981006,
        50980533,
        50984047,
        50980972,
        50977860,
        50980538,
        50983780,
        50981959,
        50980335,
        50980951,
        50977857,
        50984671,
        50983981,
        50981118,
        50983835,
        50979000,
        50983627,
        50979047,
        50980719,
        50978546,
        50984273,
        50978370,
        50982070,
        50986247,
        50982518,
        50981399,
        50978059,
        50981532,
        50981591,
        50983079,
        50980954,
        50981102,
        50983560,
        50983187,
        50981234,
        50983351,
        50980544,
        50981869,
        50978920,
        50980432,
        50983869,
        50980899,
        50983382,
        50983071,
        50982852,
        50980390,
        50983005,
        50980840,
        50981064,
        50979037,
        50982808,
        50978660,
        50985717,
        50980338,
        50981271,
        50984395,
        50983299,
        50985217,
        50977675,
        50978755,
        50981210,
        50982393,
        50977869,
        50980757,
        50977909,
        50981095,
        50982895,
        50980770,
        50980558,
        50980466,
        50981129,
        50984647,
        50980402,
        50981221,
        50983568,
        50981736,
        50984069,
        50981325,
        50983143,
        50980778,
        50978966,
        50981081,
        50983134,
        50980396,
        50983783,
        50980285,
        50985839,
        50982477,
        50981132,
        50978749,
        50978429,
        50982367,
        50980502,
        50980570,
        50982772,
        50984599,
        50982678,
        50978905,
        50981510,
        50981443,
        50980336,
        50980625,
        50986598,
        50986565,
        50986148,
        50984397,
        50978698,
        50986491,
        50982447,
        50984051,
        50980771,
        50982972,
        50981047,
        50986401,
        50980735,
        50982277,
        50984755,
        50983292,
        50981214,
        50986458,
        50983055,
        50983546,
        50981762,
        50983484,
        50981797,
        50982009,
        50985816,
        50980868,
        50979208,
        50981596,
        50981357,
        50981111,
        50981594,
        50981492,
        50980775,
        50980522,
        50980138,
        50982239,
        50981634,
        50980644,
        50980960,
        50982949,
        50979045,
        50980994,
        50981563,
        50981722,
        50981832,
        50981182,
        50978936,
        50982074,
        50984999,
        50982388,
        50981964,
        50981318,
        50981356,
        50978699,
        50984288,
        50984105,
        50982127,
        50984468,
        50981008,
        50980952,
        50980330,
        50982853,
        50980749,
        50984046,
        50979021,
        50982689,
        50982237,
        50979502,
        50978834,
        50984447,
        50983554,
        50983921,
        50983281,
        50983536,
        50983396,
        50984016,
        50981705,
        50982396,
        50981701,
        50980594,
        50983788,
        50985463,
        50982620,
        50980634,
        50981573,
        50981175,
        50980430,
        50980870,
        50983453,
        50980745,
        50980766,
        50980470,
        50981331,
        50981763,
        50980642,
        50982034,
        50981662,
        50981349,
        50980692,
        50981238,
        50984371,
        50984309,
        50984198,
        50981066,
        50980457,
        50981201,
        50980805,
        50983975,
        50980943,
        50983211,
        50980900,
        50981880,
        50980384,
        50981524,
        50978740,
        50980326,
        50981018,
        50977897,
        50978993,
        50978836,
        50982297,
        50980315,
        50978519,
        50983033,
        50983825,
        50980427,
        50982864,
        50980919,
        50981814,
        50981638,
        50981253,
        50980607,
        50982262,
        50982241,
        50981826,
        50981738,
        50981677,
        50981475,
        50981368,
        50981252,
        50981149,
        50981088,
        50983967,
        50982803,
        50980869,
        50980786,
        50981110,
        50980553,
        50980546,
        50980334,
        50981952,
        50979609,
        50978831,
        50978819,
        50978690,
        50978411,
        50978754,
        50982392,
        50980295,
        50980152,
        50980750,
        50980380,
        50984919,
        50981916,
        50977850,
        50981539,
        50978942,
        50983615,
        50980859,
        50981420,
        50981823,
        50980542,
        50978471,
        50980736,
        50979126,
        50982606,
        50980715,
        50981822,
        50980458,
        50978354,
        50984890,
        50982883,
        50978794,
        50986093,
        50980695,
        50986210,
        50982658,
        50981541,
        50985961,
        50978848,
        50980986,
        50981686,
        50981059,
        50982391,
        50979090,
        50980772,
        50982223,
        50980590,
        50983078,
        50977988,
        50984253,
        50980474,
        50981393,
        50977884,
        50983225,
        50982230,
        50978954
      ],
      "score": 482,
      "text": "- Use lists instead of long paragraphs. - One prediction per list item.\nHistorical:<p>2026: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=46297348\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=46297348</a><p>2025: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=42490343\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=42490343</a><p>2024: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=38777115\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=38777115</a><p>2023: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=34125628\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=34125628</a><p>2022: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=29746236\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=29746236</a><p>2021: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=25594068\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=25594068</a><p>2020: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=21802596\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=21802596</a><p>2019: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=18753859\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=18753859</a><p>2018: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=16007988\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=16007988</a><p>2017: none?<p>2016: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=10809767\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=10809767</a><p>2015: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=8822723\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=8822723</a><p>2014: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=6994370\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=6994370</a><p>2013: none?<p>2012: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=3395201\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=3395201</a><p>2011: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=1970023\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=1970023</a><p>2010: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=1025681\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=1025681</a>",
      "time": 1797779161,
      "title": "Ask HN: What are your predictions for 2027?",
      "type": "story"
    },
    {
      "by": "gjuggler",
      "descendants": 0,
      "id": 50951571,
      "score": 44,
      "time": 1797602438,
      "title": "The rise and fall of hallucinated citations",
      "type": "story",
      "url": "https://paperpile.com/blog/rise-and-fall-hallucinations/"
    },
    {
      "by": "ModelForge",
      "descendants": 49,
      "id": 50952276,
      "kids": [
        50982827,
        50980314,
        50981312,
        50980691,
        50980604,
        50980333,
        50981039,
        50981726,
        50984434,
        50981240,
        50984378,
        50986477,
        50986531,
        50983979,
        50980677,
        50980784,
        50980622
      ],
      "score": 408,
      "time": 1797605484,
      "title": "Mistral 5 Architecture Notes",
      "type": "story",
      "url": "https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html"
    },
    {
      "by": "fzumstein",
      "descendants": 12,
      "id": 50950956,
      "kids": [
        50984730,
        50986599,
        50985870,
        50985043,
        50985336,
        50984579,
        50984862,
        50985159
      ],
      "score": 43,
      "time": 1797599381,
      "title": "It took me 13 years to build a successor to Excel VBA",
      "type": "story",
      "url": "https://www.xlwings.org/blog/it-took-me-13-years-to-build-a-vba-successor"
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
      "title": "5 tools that helped me stop reaching for my phone between builds",
      "description": "You know the moment. You hit run, the build takes 40 seconds, and your hand is already on your phone....",
      "url": "https://dev.to/james_anderson_h/5-tools-that-helped-me-stop-reaching-for-my-phone-between-builds-fal",
      "tags": "productivity, mentalhealth, career, discuss",
      "reactions": 28,
      "comments": 16,
      "reading_time": 3,
      "author": "james_anderson_h"
    },
    {
      "title": "A fake coding test got into 1Password. Here's how I open a stranger's repo now.",
      "description": "1Password traced its November breach to a fake recruiter's coding test. Here's my checklist for opening a repo from someone I don't know yet, and...",
      "url": "https://dev.to/manthanbhatt/a-fake-coding-test-got-into-1password-heres-how-i-open-a-strangers-repo-now-2731",
      "tags": "security, github, career, webdev",
      "reactions": 3,
      "comments": 7,
      "reading_time": 5,
      "author": "manthanbhatt"
    },
    {
      "title": "Software Craftsmanship Is Not Dead",
      "description": "AI writes the code now. Your job is to run the art school, which means setting the style, judging the work, and never putting down the brush.",
      "url": "https://dev.to/iggredible/software-craftsmanship-is-not-dead-12og",
      "tags": "ai, programming, softwareengineering, career",
      "reactions": 2,
      "comments": 0,
      "reading_time": 6,
      "author": "iggredible"
    },
    {
      "title": "Why 90% of Side Projects Die in localhost:3000 (And How to Actually Ship)",
      "description": "Every developer has a graveyard.  Not a real one—a folder on your hard drive called projects or dev....",
      "url": "https://dev.to/necoz/why-90-of-side-projects-die-in-localhost3000-and-how-to-actually-ship-5b4h",
      "tags": "productivity, programming, tutorial, career",
      "reactions": 52,
      "comments": 35,
      "reading_time": 2,
      "author": "pratyush_ranjan_roul"
    },
    {
      "title": "Sorry to be that guy, but Software Engineering Is on Its Last Legs 😢",
      "description": "I didn't want to write this. I build software for a living.  But I can't unsee what I'm seeing.      ...",
      "url": "https://dev.to/0shuvo0/sorry-to-be-that-guy-but-software-engineering-is-on-its-last-legs-4o16",
      "tags": "ai, career, discuss, webdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "0shuvo0"
    },
    {
      "title": "Congratulations on inverting a binary tree on a whiteboard in 12 minutes. Now can you center a div or explain why prod is on fire?",
      "description": "Congratulations on inverting a binary tree on a whiteboard in 12 minutes. Now can you center a div or...",
      "url": "https://dev.to/rizwan2p0/congratulations-on-inverting-a-binary-tree-on-a-whiteboard-in-12-minutes-now-can-you-center-a-div-15l0",
      "tags": "career, programming, webdev, discuss",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "rizwan2p0"
    },
    {
      "title": "Building a jobs board people can trust: lessons from a small Gulf jobs site",
      "description": "I teach in a government primary school in Yazman, Pakistan, and I build small websites in the...",
      "url": "https://dev.to/rehman_ahmadchaudhry_007/building-a-jobs-board-people-can-trust-lessons-from-a-small-gulf-jobs-site-5fcc",
      "tags": "career, webdev, beginners, discuss",
      "reactions": 0,
      "comments": 2,
      "reading_time": 2,
      "author": "rehman_ahmadchaudhry_007"
    },
    {
      "title": "AI freelancers earn 34% more per hour. Simple AI work earns 28% less.",
      "description": "Upwork's Future Workforce Index 2026 contains two numbers that seem to contradict each...",
      "url": "https://dev.to/phuongto/ai-freelancers-earn-34-more-per-hour-simple-ai-work-earns-28-less-5ekm",
      "tags": "freelance, ai, career, discuss",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "phuongto"
    },
    {
      "title": "You aren't a \"10x Senior Engineer.\" You're just a middleman between a prompt box and a production outage.",
      "description": "You aren't a \"10x Senior Engineer.\" You're just a middleman between a prompt box and a production...",
      "url": "https://dev.to/rizwan2p0/you-arent-a-10x-senior-engineer-youre-just-a-middleman-between-a-prompt-box-and-a-production-1bgj",
      "tags": "ai, programming, career, discuss",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "rizwan2p0"
    },
    {
      "title": "A vacant role costs more than the salary you think you are saving",
      "description": "The number a hiring manager watches is the salary. The number that decides the year is the...",
      "url": "https://dev.to/osamaqotb/a-vacant-role-costs-more-than-the-salary-you-think-you-are-saving-4nf9",
      "tags": "hiring, recruiting, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "osamaqotb"
    }
  ]
}
```

