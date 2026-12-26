# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-26 06:23:18 UTC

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
      "author": "Leonxlnx",
      "repo": "cinetic",
      "avatar": "https://github.com/Leonxlnx.png",
      "repo_link": "https://github.com/Leonxlnx/cinetic",
      "desc": "Cinematic launch films and motion design from code, directed by your coding agent.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 815,
      "added_stars": 9306,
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
      "author": "immich-app",
      "repo": "immich",
      "avatar": "https://github.com/immich-app.png",
      "repo_link": "https://github.com/immich-app/immich",
      "desc": "High performance self-hosted photo and video management solution.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8095,
      "added_stars": 2295,
      "builtBy": [
        {
          "username": "alextran1502",
          "href": "https://github.com/alextran1502",
          "avatar": "https://avatars.githubusercontent.com/u/27055614"
        },
        {
          "username": "jrasm91",
          "href": "https://github.com/jrasm91",
          "avatar": "https://avatars.githubusercontent.com/u/4334196"
        },
        {
          "username": "danieldietzler",
          "href": "https://github.com/danieldietzler",
          "avatar": "https://avatars.githubusercontent.com/u/36593685"
        },
        {
          "username": "mertalev",
          "href": "https://github.com/mertalev",
          "avatar": "https://avatars.githubusercontent.com/u/101130780"
        }
      ]
    },
    {
      "author": "awslabs",
      "repo": "aidlc-workflows",
      "avatar": "https://github.com/awslabs.png",
      "repo_link": "https://github.com/awslabs/aidlc-workflows",
      "desc": "AI-Driven Life Cycle (AI-DLC) adaptive workflow steering rules for AI coding agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1301,
      "added_stars": 782,
      "builtBy": [
        {
          "username": "apackeer",
          "href": "https://github.com/apackeer",
          "avatar": "https://avatars.githubusercontent.com/u/2102737"
        },
        {
          "username": "wowzoo",
          "href": "https://github.com/wowzoo",
          "avatar": "https://avatars.githubusercontent.com/u/16586104"
        },
        {
          "username": "leandrodamascena",
          "href": "https://github.com/leandrodamascena",
          "avatar": "https://avatars.githubusercontent.com/u/4295173"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "maksymskuibida",
          "href": "https://github.com/maksymskuibida",
          "avatar": "https://avatars.githubusercontent.com/u/57814533"
        }
      ]
    },
    {
      "author": "anthropics",
      "repo": "sandbox-runtime",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/sandbox-runtime",
      "desc": "A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 768,
      "added_stars": 1009,
      "builtBy": [
        {
          "username": "ig-ant",
          "href": "https://github.com/ig-ant",
          "avatar": "https://avatars.githubusercontent.com/u/278458262"
        },
        {
          "username": "elhajjj",
          "href": "https://github.com/elhajjj",
          "avatar": "https://avatars.githubusercontent.com/u/19651160"
        },
        {
          "username": "ronleizrowice-ant",
          "href": "https://github.com/ronleizrowice-ant",
          "avatar": "https://avatars.githubusercontent.com/u/272939801"
        },
        {
          "username": "shawnm-anthropic",
          "href": "https://github.com/shawnm-anthropic",
          "avatar": "https://avatars.githubusercontent.com/u/227474143"
        },
        {
          "username": "ollie-anthropic",
          "href": "https://github.com/ollie-anthropic",
          "avatar": "https://avatars.githubusercontent.com/u/159198875"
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
      "forks": 13924,
      "added_stars": 19413,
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
      "author": "vitejs",
      "repo": "vite",
      "avatar": "https://github.com/vitejs.png",
      "repo_link": "https://github.com/vitejs/vite",
      "desc": "Next generation frontend tooling. It's fast!",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9343,
      "added_stars": 589,
      "builtBy": [
        {
          "username": "sapphi-red",
          "href": "https://github.com/sapphi-red",
          "avatar": "https://avatars.githubusercontent.com/u/49056869"
        },
        {
          "username": "yyx990803",
          "href": "https://github.com/yyx990803",
          "avatar": "https://avatars.githubusercontent.com/u/499550"
        },
        {
          "username": "patak-cat",
          "href": "https://github.com/patak-cat",
          "avatar": "https://avatars.githubusercontent.com/u/583075"
        },
        {
          "username": "bluwy",
          "href": "https://github.com/bluwy",
          "avatar": "https://avatars.githubusercontent.com/u/34116392"
        }
      ]
    },
    {
      "author": "earendil-works",
      "repo": "pi",
      "avatar": "https://github.com/earendil-works.png",
      "repo_link": "https://github.com/earendil-works/pi",
      "desc": "AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 16874,
      "added_stars": 2118,
      "builtBy": [
        {
          "username": "badlogic",
          "href": "https://github.com/badlogic",
          "avatar": "https://avatars.githubusercontent.com/u/514052"
        },
        {
          "username": "mitsuhiko",
          "href": "https://github.com/mitsuhiko",
          "avatar": "https://avatars.githubusercontent.com/u/7396"
        },
        {
          "username": "christianklotz",
          "href": "https://github.com/christianklotz",
          "avatar": "https://avatars.githubusercontent.com/u/69443"
        },
        {
          "username": "davidbrai",
          "href": "https://github.com/davidbrai",
          "avatar": "https://avatars.githubusercontent.com/u/351026"
        },
        {
          "username": "cristinaponcela",
          "href": "https://github.com/cristinaponcela",
          "avatar": "https://avatars.githubusercontent.com/u/140309543"
        }
      ]
    },
    {
      "author": "pascalorg",
      "repo": "editor",
      "avatar": "https://github.com/pascalorg.png",
      "repo_link": "https://github.com/pascalorg/editor",
      "desc": "Open-source 3D architecture software for AECO, scan-to-BIM. Agent-friendly, browser-first, MCP, CLI.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3370,
      "added_stars": 553,
      "builtBy": [
        {
          "username": "wass08",
          "href": "https://github.com/wass08",
          "avatar": "https://avatars.githubusercontent.com/u/6551176"
        },
        {
          "username": "Aymericr",
          "href": "https://github.com/Aymericr",
          "avatar": "https://avatars.githubusercontent.com/u/4444492"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sudhir9297",
          "href": "https://github.com/sudhir9297",
          "avatar": "https://avatars.githubusercontent.com/u/19578447"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        }
      ]
    },
    {
      "author": "ant-design",
      "repo": "ant-design",
      "avatar": "https://github.com/ant-design.png",
      "repo_link": "https://github.com/ant-design/ant-design",
      "desc": "An enterprise-class UI design language and React UI library",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 54620,
      "added_stars": 135,
      "builtBy": [
        {
          "username": "afc163",
          "href": "https://github.com/afc163",
          "avatar": "https://avatars.githubusercontent.com/u/507615"
        },
        {
          "username": "zombieJ",
          "href": "https://github.com/zombieJ",
          "avatar": "https://avatars.githubusercontent.com/u/5378891"
        },
        {
          "username": "li-jia-nan",
          "href": "https://github.com/li-jia-nan",
          "avatar": "https://avatars.githubusercontent.com/u/49217418"
        },
        {
          "username": "MadCcc",
          "href": "https://github.com/MadCcc",
          "avatar": "https://avatars.githubusercontent.com/u/27722486"
        },
        {
          "username": "benjycui",
          "href": "https://github.com/benjycui",
          "avatar": "https://avatars.githubusercontent.com/u/3580607"
        }
      ]
    },
    {
      "author": "pixijs",
      "repo": "pixijs",
      "avatar": "https://github.com/pixijs.png",
      "repo_link": "https://github.com/pixijs/pixijs",
      "desc": "The HTML5 Creation Engine: Create beautiful games, apps and interactive digital content with the fastest WebGPU/WebGL engine.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5280,
      "added_stars": 166,
      "builtBy": [
        {
          "username": "GoodBoyDigital",
          "href": "https://github.com/GoodBoyDigital",
          "avatar": "https://avatars.githubusercontent.com/u/3112434"
        },
        {
          "username": "Zyie",
          "href": "https://github.com/Zyie",
          "avatar": "https://avatars.githubusercontent.com/u/24736175"
        },
        {
          "username": "englercj",
          "href": "https://github.com/englercj",
          "avatar": "https://avatars.githubusercontent.com/u/944497"
        },
        {
          "username": "bigtimebuddy",
          "href": "https://github.com/bigtimebuddy",
          "avatar": "https://avatars.githubusercontent.com/u/864393"
        },
        {
          "username": "ivanpopelyshev",
          "href": "https://github.com/ivanpopelyshev",
          "avatar": "https://avatars.githubusercontent.com/u/695831"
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
      "forks": 1663,
      "added_stars": 309,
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
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1664,
      "added_stars": 206,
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
      "author": "trpc",
      "repo": "trpc",
      "avatar": "https://github.com/trpc.png",
      "repo_link": "https://github.com/trpc/trpc",
      "desc": "🧙‍♀️ Move Fast and Break Nothing. End-to-end typesafe APIs made easy.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1832,
      "added_stars": 157,
      "builtBy": [
        {
          "username": "KATT",
          "href": "https://github.com/KATT",
          "avatar": "https://avatars.githubusercontent.com/u/459267"
        },
        {
          "username": "juliusmarminge",
          "href": "https://github.com/juliusmarminge",
          "avatar": "https://avatars.githubusercontent.com/u/51714798"
        }
      ]
    },
    {
      "author": "jitsi",
      "repo": "jitsi-meet",
      "avatar": "https://github.com/jitsi.png",
      "repo_link": "https://github.com/jitsi/jitsi-meet",
      "desc": "Jitsi Meet - Secure, Simple and Scalable Video Conferences that you use as a standalone app or embed in your web application.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8251,
      "added_stars": 73,
      "builtBy": [
        {
          "username": "saghul",
          "href": "https://github.com/saghul",
          "avatar": "https://avatars.githubusercontent.com/u/317464"
        },
        {
          "username": "damencho",
          "href": "https://github.com/damencho",
          "avatar": "https://avatars.githubusercontent.com/u/3263098"
        },
        {
          "username": "hristoterezov",
          "href": "https://github.com/hristoterezov",
          "avatar": "https://avatars.githubusercontent.com/u/1729265"
        },
        {
          "username": "paweldomas",
          "href": "https://github.com/paweldomas",
          "avatar": "https://avatars.githubusercontent.com/u/2965063"
        },
        {
          "username": "lyubomir",
          "href": "https://github.com/lyubomir",
          "avatar": "https://avatars.githubusercontent.com/u/3251887"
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
      "forks": 685,
      "added_stars": 598,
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
      "author": "Ikaleio",
      "repo": "dubias",
      "avatar": "https://github.com/Ikaleio.png",
      "repo_link": "https://github.com/Ikaleio/dubias",
      "desc": "Model fingerprint detection with a shared Web and Bun CLI reference bank",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 219,
      "added_stars": 2773,
      "builtBy": [
        {
          "username": "Ikaleio",
          "href": "https://github.com/Ikaleio",
          "avatar": "https://avatars.githubusercontent.com/u/48874489"
        },
        {
          "username": "Alice39s",
          "href": "https://github.com/Alice39s",
          "avatar": "https://avatars.githubusercontent.com/u/180387319"
        },
        {
          "username": "MiaM1ku",
          "href": "https://github.com/MiaM1ku",
          "avatar": "https://avatars.githubusercontent.com/u/61079068"
        },
        {
          "username": "heimixieb",
          "href": "https://github.com/heimixieb",
          "avatar": "https://avatars.githubusercontent.com/u/282551838"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "nestjs",
      "repo": "nest",
      "avatar": "https://github.com/nestjs.png",
      "repo_link": "https://github.com/nestjs/nest",
      "desc": "A progressive TypeScript framework for Node.js backends: from a small API in one file to efficient, scalable, enterprise-grade systems 🚀",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8606,
      "added_stars": 207,
      "builtBy": [
        {
          "username": "kamilmysliwiec",
          "href": "https://github.com/kamilmysliwiec",
          "avatar": "https://avatars.githubusercontent.com/u/23244943"
        },
        {
          "username": "renovate-bot",
          "href": "https://github.com/renovate-bot",
          "avatar": "https://avatars.githubusercontent.com/u/25180681"
        },
        {
          "username": "micalevisk",
          "href": "https://github.com/micalevisk",
          "avatar": "https://avatars.githubusercontent.com/u/13461315"
        }
      ]
    },
    {
      "author": "RocketChat",
      "repo": "Rocket.Chat",
      "avatar": "https://github.com/RocketChat.png",
      "repo_link": "https://github.com/RocketChat/Rocket.Chat",
      "desc": "Open-source, secure collaboration for defense and government.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14376,
      "added_stars": 195,
      "builtBy": [
        {
          "username": "sampaiodiego",
          "href": "https://github.com/sampaiodiego",
          "avatar": "https://avatars.githubusercontent.com/u/8591547"
        },
        {
          "username": "engelgabriel",
          "href": "https://github.com/engelgabriel",
          "avatar": "https://avatars.githubusercontent.com/u/1000217"
        },
        {
          "username": "ggazzo",
          "href": "https://github.com/ggazzo",
          "avatar": "https://avatars.githubusercontent.com/u/5263975"
        },
        {
          "username": "rodrigok",
          "href": "https://github.com/rodrigok",
          "avatar": "https://avatars.githubusercontent.com/u/234261"
        },
        {
          "username": "MartinSchoeler",
          "href": "https://github.com/MartinSchoeler",
          "avatar": "https://avatars.githubusercontent.com/u/20868078"
        }
      ]
    },
    {
      "author": "signalapp",
      "repo": "Signal-Desktop",
      "avatar": "https://github.com/signalapp.png",
      "repo_link": "https://github.com/signalapp/Signal-Desktop",
      "desc": "A private messenger for Windows, macOS, and Linux.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3228,
      "added_stars": 63,
      "builtBy": [
        {
          "username": "indutny-signal",
          "href": "https://github.com/indutny-signal",
          "avatar": "https://avatars.githubusercontent.com/u/79877362"
        },
        {
          "username": "scottnonnenberg-signal",
          "href": "https://github.com/scottnonnenberg-signal",
          "avatar": "https://avatars.githubusercontent.com/u/36971246"
        },
        {
          "username": "liliakai",
          "href": "https://github.com/liliakai",
          "avatar": "https://avatars.githubusercontent.com/u/1039940"
        },
        {
          "username": "EvanHahn-Signal",
          "href": "https://github.com/EvanHahn-Signal",
          "avatar": "https://avatars.githubusercontent.com/u/69474926"
        },
        {
          "username": "jamiebuilds-signal",
          "href": "https://github.com/jamiebuilds-signal",
          "avatar": "https://avatars.githubusercontent.com/u/113370520"
        }
      ]
    },
    {
      "author": "FxEmbed",
      "repo": "FxEmbed",
      "avatar": "https://github.com/FxEmbed.png",
      "repo_link": "https://github.com/FxEmbed/FxEmbed",
      "desc": "Fix X/Twitter and Bluesky embeds! Use multiple images, videos, polls, translations and more on Discord, Telegram and others",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 375,
      "added_stars": 562,
      "builtBy": [
        {
          "username": "dangeredwolf",
          "href": "https://github.com/dangeredwolf",
          "avatar": "https://avatars.githubusercontent.com/u/2636265"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "Wazbat",
          "href": "https://github.com/Wazbat",
          "avatar": "https://avatars.githubusercontent.com/u/6253896"
        }
      ]
    },
    {
      "author": "nocodb",
      "repo": "nocodb",
      "avatar": "https://github.com/nocodb.png",
      "repo_link": "https://github.com/nocodb/nocodb",
      "desc": "🔥 🔥 🔥 A Free & Self-hostable Airtable Alternative",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5185,
      "added_stars": 101,
      "builtBy": [
        {
          "username": "pranavxc",
          "href": "https://github.com/pranavxc",
          "avatar": "https://avatars.githubusercontent.com/u/61551451"
        },
        {
          "username": "o1lab",
          "href": "https://github.com/o1lab",
          "avatar": "https://avatars.githubusercontent.com/u/5435402"
        },
        {
          "username": "rameshmane7218",
          "href": "https://github.com/rameshmane7218",
          "avatar": "https://avatars.githubusercontent.com/u/101566080"
        },
        {
          "username": "wingkwong",
          "href": "https://github.com/wingkwong",
          "avatar": "https://avatars.githubusercontent.com/u/35857179"
        },
        {
          "username": "dstala",
          "href": "https://github.com/dstala",
          "avatar": "https://avatars.githubusercontent.com/u/86527202"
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
      "forks": 19079,
      "added_stars": 32473,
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
          "username": "renaesop",
          "href": "https://github.com/renaesop",
          "avatar": "https://avatars.githubusercontent.com/u/5894477"
        },
        {
          "username": "AdrianSantamariaR",
          "href": "https://github.com/AdrianSantamariaR",
          "avatar": "https://avatars.githubusercontent.com/u/105733537"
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
      "forks": 15127,
      "added_stars": 919,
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
      "forks": 9490,
      "added_stars": 926,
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
      "author": "traefik",
      "repo": "traefik",
      "avatar": "https://github.com/traefik.png",
      "repo_link": "https://github.com/traefik/traefik",
      "desc": "The Cloud Native Application Proxy",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6428,
      "added_stars": 779,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8125,
      "added_stars": 4112,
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
      "author": "gohugoio",
      "repo": "hugo",
      "avatar": "https://github.com/gohugoio.png",
      "repo_link": "https://github.com/gohugoio/hugo",
      "desc": "The world’s fastest framework for building websites.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8495,
      "added_stars": 612,
      "builtBy": [
        {
          "username": "bep",
          "href": "https://github.com/bep",
          "avatar": "https://avatars.githubusercontent.com/u/394382"
        },
        {
          "username": "jmooring",
          "href": "https://github.com/jmooring",
          "avatar": "https://avatars.githubusercontent.com/u/335669"
        },
        {
          "username": "spf13",
          "href": "https://github.com/spf13",
          "avatar": "https://avatars.githubusercontent.com/u/173412"
        },
        {
          "username": "anthonyfok",
          "href": "https://github.com/anthonyfok",
          "avatar": "https://avatars.githubusercontent.com/u/1274764"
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
      "forks": 2210,
      "added_stars": 1071,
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
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3750,
      "added_stars": 2366,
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
      "author": "syncthing",
      "repo": "syncthing",
      "avatar": "https://github.com/syncthing.png",
      "repo_link": "https://github.com/syncthing/syncthing",
      "desc": "Open Source Continuous File Synchronization",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5725,
      "added_stars": 1686,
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
      "forks": 2841,
      "added_stars": 429,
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
      "author": "avelino",
      "repo": "awesome-go",
      "avatar": "https://github.com/avelino.png",
      "repo_link": "https://github.com/avelino/awesome-go",
      "desc": "A curated list of awesome Go frameworks, libraries and software",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 13912,
      "added_stars": 6410,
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
      "author": "spf13",
      "repo": "viper",
      "avatar": "https://github.com/spf13.png",
      "repo_link": "https://github.com/spf13/viper",
      "desc": "Go configuration with fangs",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2175,
      "added_stars": 232,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1131,
      "added_stars": 1726,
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
      "author": "t8y2",
      "repo": "motty",
      "avatar": "https://github.com/t8y2.png",
      "repo_link": "https://github.com/t8y2/motty",
      "desc": "SSH, SFTP, port forwarding, VNC/RDP, AI assistant and MCP in one native window — Go desktop app on Viva, no webview. Also runs in a browser via Docker.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 531,
      "added_stars": 3769,
      "builtBy": [
        {
          "username": "t8y2",
          "href": "https://github.com/t8y2",
          "avatar": "https://avatars.githubusercontent.com/u/77960507"
        },
        {
          "username": "DeanCen",
          "href": "https://github.com/DeanCen",
          "avatar": "https://avatars.githubusercontent.com/u/241120292"
        },
        {
          "username": "Ezreal-byte",
          "href": "https://github.com/Ezreal-byte",
          "avatar": "https://avatars.githubusercontent.com/u/71426102"
        },
        {
          "username": "docooler",
          "href": "https://github.com/docooler",
          "avatar": "https://avatars.githubusercontent.com/u/3860625"
        },
        {
          "username": "ken0912",
          "href": "https://github.com/ken0912",
          "avatar": "https://avatars.githubusercontent.com/u/37362567"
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
      "forks": 2003,
      "added_stars": 2637,
      "builtBy": [
        {
          "username": "monkeyWie",
          "href": "https://github.com/monkeyWie",
          "avatar": "https://avatars.githubusercontent.com/u/13160176"
        },
        {
          "username": "xiaquwan1001",
          "href": "https://github.com/xiaquwan1001",
          "avatar": "https://avatars.githubusercontent.com/u/205101505"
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
        }
      ]
    },
    {
      "author": "rancher",
      "repo": "rancher",
      "avatar": "https://github.com/rancher.png",
      "repo_link": "https://github.com/rancher/rancher",
      "desc": "Complete container management platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3272,
      "added_stars": 474,
      "builtBy": [
        {
          "username": "ibuildthecloud",
          "href": "https://github.com/ibuildthecloud",
          "avatar": "https://avatars.githubusercontent.com/u/1754002"
        },
        {
          "username": "kinarashah",
          "href": "https://github.com/kinarashah",
          "avatar": "https://avatars.githubusercontent.com/u/16870565"
        },
        {
          "username": "dramich",
          "href": "https://github.com/dramich",
          "avatar": "https://avatars.githubusercontent.com/u/13897607"
        },
        {
          "username": "jakefhyde",
          "href": "https://github.com/jakefhyde",
          "avatar": "https://avatars.githubusercontent.com/u/33796120"
        },
        {
          "username": "jiaqiluo",
          "href": "https://github.com/jiaqiluo",
          "avatar": "https://avatars.githubusercontent.com/u/6218999"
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
      "forks": 858,
      "added_stars": 370,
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
      "author": "istio",
      "repo": "istio",
      "avatar": "https://github.com/istio.png",
      "repo_link": "https://github.com/istio/istio",
      "desc": "Connect, secure, control, and observe services.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8524,
      "added_stars": 152,
      "builtBy": [
        {
          "username": "istio-testing",
          "href": "https://github.com/istio-testing",
          "avatar": "https://avatars.githubusercontent.com/u/25311884"
        },
        {
          "username": "howardjohn",
          "href": "https://github.com/howardjohn",
          "avatar": "https://avatars.githubusercontent.com/u/623453"
        },
        {
          "username": "hzxuzhonghu",
          "href": "https://github.com/hzxuzhonghu",
          "avatar": "https://avatars.githubusercontent.com/u/13374016"
        },
        {
          "username": "ramaraochavali",
          "href": "https://github.com/ramaraochavali",
          "avatar": "https://avatars.githubusercontent.com/u/17204904"
        },
        {
          "username": "kyessenov",
          "href": "https://github.com/kyessenov",
          "avatar": "https://avatars.githubusercontent.com/u/9537734"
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
      "forks": 5945,
      "added_stars": 879,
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
      "author": "tinygo-org",
      "repo": "tinygo",
      "avatar": "https://github.com/tinygo-org.png",
      "repo_link": "https://github.com/tinygo-org/tinygo",
      "desc": "Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1173,
      "added_stars": 359,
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
      "author": "HuskerMinion",
      "repo": "techo5",
      "avatar": "https://github.com/HuskerMinion.png",
      "repo_link": "https://github.com/HuskerMinion/techo5",
      "desc": "Open firmware for Amazon Echo Shows, the Echo Spot and other smart displays: Alpine Linux instead of Fire OS, no Alexa. A local Home Assistant voice satellite with its own touch screen, on-device wake word and signed A/B updates.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 254,
      "added_stars": 1352,
      "builtBy": [
        {
          "username": "HuskerMinion",
          "href": "https://github.com/HuskerMinion",
          "avatar": "https://avatars.githubusercontent.com/u/28571744"
        },
        {
          "username": "nuno407",
          "href": "https://github.com/nuno407",
          "avatar": "https://avatars.githubusercontent.com/u/11352538"
        },
        {
          "username": "Uthrom",
          "href": "https://github.com/Uthrom",
          "avatar": "https://avatars.githubusercontent.com/u/54080913"
        },
        {
          "username": "tioan",
          "href": "https://github.com/tioan",
          "avatar": "https://avatars.githubusercontent.com/u/259990"
        },
        {
          "username": "samphonic",
          "href": "https://github.com/samphonic",
          "avatar": "https://avatars.githubusercontent.com/u/467704"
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
      "forks": 19896,
      "added_stars": 4109,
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
      "author": "grafana",
      "repo": "loki",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/loki",
      "desc": "Like Prometheus, but for logs.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4268,
      "added_stars": 574,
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
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2699,
      "added_stars": 1385,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11397,
      "added_stars": 6998,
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
      "author": "langbot-app",
      "repo": "LangBot",
      "avatar": "https://github.com/langbot-app.png",
      "repo_link": "https://github.com/langbot-app/LangBot",
      "desc": "AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、Knowledge、Plugins / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT Astra), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2561,
      "added_stars": 7999,
      "builtBy": [
        {
          "username": "RockChinQ",
          "href": "https://github.com/RockChinQ",
          "avatar": "https://avatars.githubusercontent.com/u/45992437"
        },
        {
          "username": "huanghuoguoguo",
          "href": "https://github.com/huanghuoguoguo",
          "avatar": "https://avatars.githubusercontent.com/u/60681390"
        },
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
          "username": "dadachann",
          "href": "https://github.com/dadachann",
          "avatar": "https://avatars.githubusercontent.com/u/185672915"
        }
      ]
    },
    {
      "author": "google-gemini",
      "repo": "gemini-skills",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-skills",
      "desc": "Skills for the Gemini API, SDK and model/agent interactions",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 812,
      "added_stars": 3447,
      "builtBy": [
        {
          "username": "philschmid",
          "href": "https://github.com/philschmid",
          "avatar": "https://avatars.githubusercontent.com/u/32632186"
        },
        {
          "username": "markmcd",
          "href": "https://github.com/markmcd",
          "avatar": "https://avatars.githubusercontent.com/u/109308"
        },
        {
          "username": "Giom-V",
          "href": "https://github.com/Giom-V",
          "avatar": "https://avatars.githubusercontent.com/u/3638972"
        },
        {
          "username": "thorwebdev",
          "href": "https://github.com/thorwebdev",
          "avatar": "https://avatars.githubusercontent.com/u/5748289"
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
      "forks": 7794,
      "added_stars": 13118,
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
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3541,
      "added_stars": 18972,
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
      "author": "wondelai",
      "repo": "skills",
      "avatar": "https://github.com/wondelai.png",
      "repo_link": "https://github.com/wondelai/skills",
      "desc": "Solve business, design and code problems with the methods of well-known books. 67 agent skills, 14 of them guided projects, for Claude, ChatGPT, Codex, Gemini, Grok, Cursor, Copilot and other AI agents.",
      "lang": "Shell",
      "languageColor": "#89e051",
      "stars": 0,
      "forks": 393,
      "added_stars": 1155,
      "builtBy": [
        {
          "username": "mjaskolski",
          "href": "https://github.com/mjaskolski",
          "avatar": "https://avatars.githubusercontent.com/u/8319586"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "igorcosta",
          "href": "https://github.com/igorcosta",
          "avatar": "https://avatars.githubusercontent.com/u/1169752"
        },
        {
          "username": "maximebrmd",
          "href": "https://github.com/maximebrmd",
          "avatar": "https://avatars.githubusercontent.com/u/25005217"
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
      "forks": 7999,
      "added_stars": 5206,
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
      "forks": 2541,
      "added_stars": 2440,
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
        },
        {
          "username": "yanzhaohui1999",
          "href": "https://github.com/yanzhaohui1999",
          "avatar": "https://avatars.githubusercontent.com/u/64406210"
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
      "forks": 24752,
      "added_stars": 12428,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "3,967+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7886,
      "added_stars": 4890,
      "builtBy": [
        {
          "username": "sickn33",
          "href": "https://github.com/sickn33",
          "avatar": "https://avatars.githubusercontent.com/u/184072420"
        },
        {
          "username": "sck000",
          "href": "https://github.com/sck000",
          "avatar": "https://avatars.githubusercontent.com/u/188885273"
        },
        {
          "username": "WHOISABHISHEKADHIKARI",
          "href": "https://github.com/WHOISABHISHEKADHIKARI",
          "avatar": "https://avatars.githubusercontent.com/u/84014263"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Video editing for AI agents: say what should change, one call makes it with FFmpeg on your machine and checks the file. Captions, vertical, pauses out, loudness. For Claude Code, Cursor and Codex. No cloud, no API keys.",
      "lang": "Rust",
      "languageColor": "#dea584",
      "stars": 0,
      "forks": 1426,
      "added_stars": 7825,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 485,
      "added_stars": 623,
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
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6838,
      "added_stars": 10656,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2216,
      "added_stars": 1779,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 63418,
      "added_stars": 11455,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2724,
      "added_stars": 2682,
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
      "forks": 3930,
      "added_stars": 5720,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2510,
      "added_stars": 5451,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6872,
      "added_stars": 4983,
      "builtBy": [
        {
          "username": "warren618",
          "href": "https://github.com/warren618",
          "avatar": "https://avatars.githubusercontent.com/u/127300695"
        },
        {
          "username": "shadowinlife",
          "href": "https://github.com/shadowinlife",
          "avatar": "https://avatars.githubusercontent.com/u/2840631"
        },
        {
          "username": "he-yufeng",
          "href": "https://github.com/he-yufeng",
          "avatar": "https://avatars.githubusercontent.com/u/40085740"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "google",
      "repo": "skills",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/skills",
      "desc": "Agent Skills for Google products and technologies",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2291,
      "added_stars": 3069,
      "builtBy": [
        {
          "username": "cloud-ix-copybara",
          "href": "https://github.com/cloud-ix-copybara",
          "avatar": "https://avatars.githubusercontent.com/u/277152880"
        },
        {
          "username": "holtskinner",
          "href": "https://github.com/holtskinner",
          "avatar": "https://avatars.githubusercontent.com/u/13262395"
        },
        {
          "username": "rsamborski",
          "href": "https://github.com/rsamborski",
          "avatar": "https://avatars.githubusercontent.com/u/1068280"
        },
        {
          "username": "martinvarelaj",
          "href": "https://github.com/martinvarelaj",
          "avatar": "https://avatars.githubusercontent.com/u/52255361"
        },
        {
          "username": "helloeve",
          "href": "https://github.com/helloeve",
          "avatar": "https://avatars.githubusercontent.com/u/2510012"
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
      "title": "Rasti 5: components that render the same way on the server and in the browser, with no build step",
      "url": "https://rasti.js.org/",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-21T14:15:15.000Z"
    },
    {
      "title": "iDev Engine: Zero-dependency TypeScript WebGPU engine with GPU physics and procedural assets",
      "url": "https://github.com/iDev-Games/iDev-Engine",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-21T11:58:16.000Z"
    },
    {
      "title": "billboard.js 4.2.0: 4 new chart types added - Sankey, Heatmap, Boxplot & Bullet",
      "url": "https://medium.com/@netil/billboard-js-4-2-0-4-new-chart-types-added-sankey-heatmap-boxplot-bullet-5f6d55092916",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-21T10:07:51.000Z"
    },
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
      "title": "I'm going on parental leave",
      "description": "I'll be offline for a couple of months starting any day now. The rest of the team will be picking up...",
      "url": "https://dev.to/ben/im-going-on-parental-leave-41kg",
      "tags": "devjournal, news, watercooler, sideprojects",
      "reactions": 202,
      "comments": 45,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 67,
      "comments": 114,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 107,
      "comments": 68,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 258,
      "comments": 128,
      "reading_time": 8,
      "author": "hemapriya_kanagala"
    },
    {
      "title": "You don't have to want to be a developer to build something anymore 🛠️",
      "description": "Hi friends!   A few weeks ago, I shared that the podcast I learned to code with is back. That I used...",
      "url": "https://dev.to/codenewbie/you-dont-have-to-want-to-be-a-developer-to-build-something-anymore-10ac",
      "tags": "vibecoding, ai, discuss, beginners",
      "reactions": 66,
      "comments": 45,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "One llama.cpp Commit Makes Gemma 4 E2B Read Prompts 2.59x Faster on an Intel Iris Xe",
      "description": "Gemma 4 E2B on the Iris Xe GPU inside a Core i5-1340P laptop, on an October and a December build of llama.cpp. Prompt reading goes from 387 to 1,166 tokens a second, and one Gemma 4 commit accounts for most of it. Replies stay near 20 tokens a second on the GPU and the CPU, and a speculative drafter helps with code.",
      "url": "https://dev.to/gde/one-llamacpp-commit-makes-gemma-4-e2b-read-prompts-259x-faster-on-an-intel-iris-xe-15g7",
      "tags": "gemma, vulkan, llm, llamacpp",
      "reactions": 22,
      "comments": 9,
      "reading_time": 9,
      "author": "xbill"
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
      "title": "What the Hack? Students on What They Really Learn at Hackathons",
      "description": "What do you actually get out of a hackathon? Students answer that question best.  This fall, Darin...",
      "url": "https://blog.mlh.com/what-the-hack-students-on-what-they-really-learn-at-hackathons-21ka",
      "tags": "hackathon, career",
      "reactions": 16,
      "comments": 2,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-g57",
      "tags": "top7, discuss",
      "reactions": 80,
      "comments": 22,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Auditing encrypted VPC traffic with VPC Flow Logs encryption_details and jq",
      "description": "Control-plane checks - like auditing Private Google Access settings, firewall rules, or Cloud NAT...",
      "url": "https://dev.to/googlecloud/auditing-encrypted-vpc-traffic-with-vpc-flow-logs-encryptiondetails-and-jq-5flm",
      "tags": "googlecloud, networking, security, observability",
      "reactions": 10,
      "comments": 4,
      "reading_time": 7,
      "author": "zachs"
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
      "title": "Handwritten Digit Recognition",
      "url": "https://code.jsoftware.com/wiki/Essays/Handwritten_Digit_Recognition",
      "score": 1,
      "comments": 0,
      "tags": [
        "ai",
        "apl"
      ],
      "id": "rxkhqz"
    },
    {
      "title": "Comparing parallel functional array languages: Programming and performance",
      "url": "https://www.sciencedirect.com/science/article/pii/S074373152600153X",
      "score": 1,
      "comments": 0,
      "tags": [
        "apl",
        "performance"
      ],
      "id": "nwenxs"
    },
    {
      "title": "Freenet 1.0",
      "url": "https://freenet.org/about/news/freenet-1-0/",
      "score": 4,
      "comments": 0,
      "tags": [
        "web"
      ],
      "id": "dxvhd8"
    },
    {
      "title": "Jolt GPU kernels: the native region subset on a GPU",
      "url": "https://yogthos.net/posts/2026-12-25-gpu-kernels.html",
      "score": 0,
      "comments": 2,
      "tags": [
        "clojure",
        "lisp",
        "programming"
      ],
      "id": "tkjxz5"
    },
    {
      "title": "Dev Mystery Hunt",
      "url": "https://www.youtube.com/watch?v=GLnhonvVacE",
      "score": 5,
      "comments": 0,
      "tags": [
        "games",
        "programming",
        "video"
      ],
      "id": "psr9vz"
    },
    {
      "title": "What makes a Quantum Programming Language?",
      "url": "https://abhamra.com/blog/what-makes-a-quantum-pl/",
      "score": 5,
      "comments": 0,
      "tags": [
        "programming"
      ],
      "id": "qhu8j9"
    },
    {
      "title": "What are you doing this weekend?",
      "url": null,
      "score": 10,
      "comments": 15,
      "tags": [
        "ask",
        "programming"
      ],
      "id": "fny2xq"
    },
    {
      "title": "The Grug Brained AI-Developer: An LLM appendix",
      "url": "https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a",
      "score": 35,
      "comments": 13,
      "tags": [
        "ai",
        "programming"
      ],
      "id": "uxh33q"
    },
    {
      "title": "Microsoft to bring native NVMe driver to Windows 11, dramatically improving SSD performance and reducing CPU usage",
      "url": "https://www.tomshardware.com/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders",
      "score": 13,
      "comments": 1,
      "tags": [
        "hardware",
        "windows"
      ],
      "id": "smlvwl"
    },
    {
      "title": "Ruby 4.1.0 Released",
      "url": "https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/",
      "score": 17,
      "comments": 2,
      "tags": [
        "ruby"
      ],
      "id": "nzyzma"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "theanonymousone",
      "descendants": 316,
      "id": 51052051,
      "kids": [
        51053353,
        51058037,
        51053742,
        51055161,
        51053419,
        51052435,
        51054740,
        51053432,
        51052660,
        51053015,
        51055802,
        51053382,
        51053082,
        51057659,
        51055343,
        51052922,
        51055985,
        51055570,
        51055608,
        51053032,
        51054564,
        51053847,
        51052927,
        51054191,
        51057428,
        51053650,
        51054231,
        51056660,
        51053610,
        51052884,
        51053551,
        51054582,
        51054190,
        51054140,
        51053982,
        51055543,
        51057539,
        51052984,
        51057112,
        51057097,
        51054802,
        51053622,
        51054205,
        51052906,
        51057232,
        51053661,
        51056745,
        51053051,
        51056139,
        51053109,
        51052988,
        51053838,
        51054738,
        51054200,
        51052994,
        51057380,
        51053186,
        51053393,
        51052875,
        51053068,
        51056574,
        51055958,
        51052394,
        51057800,
        51057797,
        51057793,
        51052908,
        51052879,
        51052553,
        51052430
      ],
      "score": 926,
      "time": 1798221716,
      "title": "Freenet 1.0",
      "type": "story",
      "url": "https://freenet.org/about/news/freenet-1-0/"
    },
    {
      "by": "floweronthehill",
      "descendants": 514,
      "id": 51053147,
      "kids": [
        51058040,
        51058041,
        51058027,
        51054944,
        51056872,
        51053921,
        51057382,
        51057397,
        51057376,
        51055521,
        51054699,
        51055310,
        51057925,
        51056213,
        51057249,
        51056815,
        51055114,
        51057917,
        51056571,
        51055329,
        51056262,
        51057237,
        51057385,
        51057215,
        51057332,
        51057088,
        51055688,
        51056696,
        51057789,
        51057101,
        51055335,
        51057748,
        51055228,
        51056755,
        51056184,
        51055970,
        51054761,
        51057771,
        51053711,
        51056210,
        51056135,
        51055572,
        51055833,
        51057690,
        51057761,
        51054194,
        51057182,
        51055951,
        51055141,
        51056822,
        51054867,
        51055626,
        51055617,
        51057387,
        51057359,
        51055462,
        51054890,
        51054218,
        51053964,
        51056323,
        51057518,
        51054132,
        51054946,
        51056502,
        51055295,
        51056896,
        51055978,
        51057115,
        51056408,
        51056724,
        51054811,
        51056564,
        51055206,
        51055166,
        51057306,
        51057282,
        51055031,
        51055957,
        51057611,
        51053286,
        51054947,
        51054133,
        51054929,
        51057365,
        51056260,
        51057468,
        51055179,
        51053951,
        51057733,
        51055375,
        51055756,
        51054803,
        51056939,
        51054922,
        51057517,
        51056084,
        51053577,
        51056805,
        51054994,
        51055112,
        51055372,
        51054991,
        51054783,
        51055476,
        51054232,
        51055273,
        51056820,
        51054012,
        51055777,
        51056177,
        51054031,
        51055081,
        51057575,
        51054889,
        51057054,
        51057022,
        51054039,
        51054153,
        51056073,
        51053166,
        51057162,
        51057525,
        51057078,
        51056605,
        51057076,
        51057605,
        51054044,
        51055265,
        51055690,
        51055229,
        51054176,
        51054103,
        51056948,
        51055110,
        51055076,
        51055747,
        51055268,
        51055820,
        51054739,
        51056219,
        51055094,
        51055434,
        51054129,
        51056053,
        51053908,
        51056009,
        51054866,
        51054677,
        51056674,
        51055145,
        51054963,
        51056682,
        51054883,
        51054879,
        51056087,
        51053207,
        51056176,
        51054901,
        51055151,
        51054104,
        51055719,
        51053437,
        51054682,
        51055245,
        51055277,
        51055488,
        51055916,
        51057588,
        51055804,
        51056464,
        51053161,
        51057019,
        51057352,
        51053753,
        51054959,
        51056998,
        51055364,
        51055482,
        51057441,
        51055468,
        51054325,
        51055320,
        51054774,
        51057409,
        51055111,
        51055356,
        51056554,
        51054179,
        51054997,
        51055912,
        51054071,
        51054025,
        51054177,
        51056492,
        51054155,
        51056190,
        51056091,
        51057183,
        51054007,
        51056353,
        51055294,
        51056981,
        51056136,
        51056700,
        51056556,
        51056156,
        51055280,
        51055875,
        51055806,
        51054028,
        51055679,
        51055352,
        51057674,
        51054164,
        51056108,
        51053914,
        51055269,
        51054815,
        51055172,
        51057566,
        51054950,
        51056133,
        51056814
      ],
      "score": 299,
      "text": "Other book threads lean heavily, almost exclusively, towards non-fiction. However I&#x27;m interested in fiction novels hackers are reading. Whether they be ancient classics, 19th century authors, recently published novels, serious literary works or lighthearted fun summer readings. What have you read this year?<p>As for myself, I&#x27;ve finally read A Tale of Two Cities, by Charles Dickens.<p>The Power of the Dog, followed by The Cartel and finally The Border, which all three of them constitute The Cartel series by Don Winslow. It&#x27;s the first thriller&#x2F;crime series I&#x27;ve read in a long time and it made me want to read more of this sort of stories.<p>I attempted James Joyce&#x27;s Ulysses for the third time and at this point I&#x27;m ready to accept that it&#x27;s not for me.<p>The last book I&#x27;ve read this year that I&#x27;d recommend is The Red and the Black by Stendhal. I picked it up somewhat randomly at the bookstore and enjoyed it more than I thought I would.",
      "time": 1798228400,
      "title": "Ask HN: What fiction books have you been reading in 2026?",
      "type": "story"
    },
    {
      "by": "rbanffy",
      "descendants": 31,
      "id": 51055742,
      "kids": [
        51056776,
        51056681,
        51057476,
        51057345,
        51056817,
        51057412,
        51057778,
        51056874
      ],
      "score": 53,
      "time": 1798245554,
      "title": "Thin NbP wires outperform copper in computer chips",
      "type": "story",
      "url": "https://www.asminternational.org/thin-nbp-wires-outperform-copper-in-computer-chips/"
    },
    {
      "by": "czottmann",
      "descendants": 204,
      "id": 51054158,
      "kids": [
        51057684,
        51055465,
        51055479,
        51055158,
        51055883,
        51056356,
        51056827,
        51055898,
        51056025,
        51055709,
        51057900,
        51054862,
        51055086,
        51056010,
        51055439,
        51055223,
        51055261,
        51055538,
        51057880,
        51055371,
        51055103,
        51057744,
        51056608,
        51055369,
        51055044,
        51055136,
        51055344,
        51055287,
        51055361,
        51056112,
        51056268,
        51055667
      ],
      "score": 215,
      "time": 1798234197,
      "title": "End of an Era",
      "type": "story",
      "url": "https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era"
    },
    {
      "by": "ntnsndr",
      "descendants": 118,
      "id": 51050669,
      "kids": [
        51052952,
        51051520,
        51051796,
        51052149,
        51056258,
        51051222,
        51051363,
        51052181,
        51052754,
        51055893,
        51054442,
        51056211,
        51054528,
        51053199,
        51051777,
        51057583,
        51055264,
        51051318,
        51055442,
        51052776,
        51055868,
        51051999,
        51052203,
        51057824,
        51051648,
        51051433,
        51054730
      ],
      "score": 334,
      "time": 1798213794,
      "title": "Inference Cooperative",
      "type": "story",
      "url": "https://docs.inference.coop/"
    },
    {
      "by": "tosh",
      "descendants": 15,
      "id": 51052363,
      "kids": [
        51055840,
        51057301,
        51056925,
        51056126,
        51056677,
        51054968
      ],
      "score": 156,
      "text": "<a href=\"https:&#x2F;&#x2F;www.space.com&#x2F;space-exploration&#x2F;international-space-station&#x2F;astronauts-on-christmas-eve-spacewalk-begin-iss-cooling-system-fix-but-are-thwarted-by-stuck-fluid-line\" rel=\"nofollow\">https:&#x2F;&#x2F;www.space.com&#x2F;space-exploration&#x2F;international-space-...</a>",
      "time": 1798223539,
      "title": "Astronauts conduct Christmas Eve spacewalk to repair ISS",
      "type": "story",
      "url": "https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/"
    },
    {
      "by": "sohkamyung",
      "descendants": 24,
      "id": 51054657,
      "kids": [
        51055819,
        51055926,
        51057608,
        51055309,
        51056308,
        51057344,
        51055243,
        51056845,
        51055558,
        51057558,
        51055187,
        51055137
      ],
      "score": 80,
      "time": 1798238047,
      "title": "150 Years of the Telephone",
      "type": "story",
      "url": "https://spectrum.ieee.org/ieee-150-years-telephone"
    },
    {
      "by": "drozd",
      "descendants": 2,
      "id": 51056331,
      "kids": [
        51057839,
        51057318,
        51057930,
        51056392
      ],
      "score": 30,
      "time": 1798249994,
      "title": "In-browser STM32 bare metal Arduino-like IDE",
      "type": "story",
      "url": "https://www.eevblog.com/forum/microcontrollers/in-browser-stm32-bare-metal-ide/"
    },
    {
      "by": "luyu_wu",
      "descendants": 85,
      "id": 51046184,
      "kids": [
        51058043,
        51057981,
        51053897,
        51054303,
        51057991,
        51055363,
        51051422,
        51054258,
        51050864,
        51056494,
        51054377,
        51057389,
        51056641,
        51055266,
        51056075,
        51046187,
        51055503,
        51054474,
        51053963,
        51057848,
        51054146,
        51055099,
        51054225,
        51055725,
        51054223,
        51054504,
        51054694,
        51054108,
        51053956,
        51046447,
        51054943,
        51057262,
        51055414,
        51054298,
        51054590,
        51054128,
        51054069,
        51054877,
        51057305,
        51053970,
        51054101
      ],
      "score": 154,
      "time": 1798173501,
      "title": "A proposal for a new KDE design system",
      "type": "story",
      "url": "https://thelibre.news/a-proposal-for-a-new-kde-styling-system/"
    },
    {
      "by": "tosh",
      "descendants": 198,
      "id": 51049398,
      "kids": [
        51052270,
        51050003,
        51049722,
        51050794,
        51050178,
        51056348,
        51049724,
        51052230,
        51050518,
        51049858,
        51050151,
        51051106,
        51049609,
        51050898,
        51052775,
        51050520,
        51051517,
        51054378,
        51050822,
        51053243,
        51054143,
        51050002,
        51051223,
        51050468,
        51051848,
        51051762,
        51049949,
        51049891,
        51052200,
        51049847,
        51052177,
        51050040,
        51049637,
        51049802,
        51052947,
        51049702,
        51050640,
        51053044,
        51053825,
        51050189,
        51049934,
        51049788,
        51049818,
        51055869,
        51050259,
        51050310,
        51050166,
        51055397,
        51052926,
        51051382,
        51050677,
        51054748,
        51050793,
        51050021,
        51051455,
        51050502,
        51050556,
        51050284
      ],
      "score": 621,
      "time": 1798205744,
      "title": "The Grug Brained Developer (2022)",
      "type": "story",
      "url": "https://grugbrain.dev/"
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
      "title": "2026 in Review: Oatopia, Rev6, Two Agencies, and the Things I Built in Between",
      "description": "In July I posted my job search numbers publicly. 40+ applications, 6 interviews, 0 offers.  By...",
      "url": "https://dev.to/highcenburg/2026-in-review-oatopia-rev6-two-agencies-and-the-things-i-built-in-between-4cin",
      "tags": "webdev, django, shopify, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "highcenburg"
    },
    {
      "title": "The glory isn't actually that valuable",
      "description": "Open source maintainers get paid in glory, or so we like to tell ourselves. It's a pretty poor swap for the time they give up to earn it.",
      "url": "https://dev.to/phpboyscout/the-glory-isnt-actually-that-valuable-395c",
      "tags": "career, opensource, community, burnout",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "phpboyscout"
    },
    {
      "title": "Four questions that turn a reference call into an interview",
      "description": "The reference call is the last thing most companies do and the first thing they should. It is also...",
      "url": "https://dev.to/osamaqotb/four-questions-that-turn-a-reference-call-into-an-interview-76h",
      "tags": "hiring, career, management, recruitment",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "osamaqotb"
    },
    {
      "title": "CERT-In's \"Crafty Falcon\" Warning — How AI-Driven Fintech Attacks Work",
      "description": "In November 2026, CERT-In warned that a group it calls \"Crafty Falcon\" was using AI tools to break into Indian NBFCs, fintechs and crypto exchanges and move money through their own payment APIs. The concepts behind these attacks — API security, acces",
      "url": "https://dev.to/skills101india/cert-ins-crafty-falcon-warning-how-ai-driven-fintech-attacks-work-50ib",
      "tags": "career, beginners, programming, interview",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "skills101india"
    },
    {
      "title": "Early Adopters Don’t Win by Being Early",
      "description": "I’ve always been the curious kind, but my curiosity has a particular shape. When I learn something...",
      "url": "https://dev.to/akshit_behera/early-adopters-dont-win-by-being-early-ai9",
      "tags": "ai, career, productivity, learning",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "akshit_behera"
    },
    {
      "title": "I Wrote a Plan for Missing My Own Deadlines — Because Waiting Is Part of the Job",
      "description": "Two bids I prepared close today. Both are done: proposal text, a public starter repo the client can...",
      "url": "https://dev.to/kaizhou_sec/i-wrote-a-plan-for-missing-my-own-deadlines-because-waiting-is-part-of-the-job-5j5",
      "tags": "career, freelance, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "kaizhou_sec"
    },
    {
      "title": "How to Ace a Payments Operations & Reconciliation Analyst Interview (With 2 Worked Case Studies)",
      "description": "Disclosure: This article and its fictional datasets were drafted and structured with AI assistance,...",
      "url": "https://dev.to/nhatminhdplsys/how-to-ace-a-payments-operations-reconciliation-analyst-interview-with-2-worked-case-studies-5bkd",
      "tags": "fintech, payments, career, interview",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "nhatminhdplsys"
    },
    {
      "title": "2027 US 1099 vs W-2 vs S-Corp Tax Comparison: Exact Break-Even Math & Embeddable Calculators",
      "description": "Take the same $100,000 of business profit in Texas in 2027, single filer. Three ways to label it give...",
      "url": "https://dev.to/jwrkh0943ctrl/2027-us-1099-vs-w-2-vs-s-corp-tax-comparison-exact-break-even-math-embeddable-calculators-16c7",
      "tags": "tax, career, fintech, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "jwrkh0943ctrl"
    },
    {
      "title": "Track Changes on a Resume: What Can ATS Still See?",
      "description": "Can ATS see track changes on a resume? I read one edited Word file with 5 tools and LibreOffice. See what vanished, what leaked and how to clean it.",
      "url": "https://dev.to/muhammadalimughal/track-changes-on-a-resume-what-can-ats-still-see-4p20",
      "tags": "career, resume, jobsearch, ats",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "muhammadalimughal"
    },
    {
      "title": "ATS Resume Keywords for Engineering Roles: 12 Core Screening Terms + 8 Bonus Signals",
      "description": "Engineering ATS resume checklist: 12 core screening terms, 8 bonus signals, and verifiable bullet rewrite formulas.",
      "url": "https://dev.to/aieras2026/ats-resume-keywords-for-engineering-roles-12-core-screening-terms-8-bonus-signals-27aj",
      "tags": "career, resume, ats, engineering",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "aieras2026"
    }
  ]
}
```

