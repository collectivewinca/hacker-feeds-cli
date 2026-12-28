# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-28 06:33:25 UTC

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
      "author": "openhackai",
      "repo": "OpenHack",
      "avatar": "https://github.com/openhackai.png",
      "repo_link": "https://github.com/openhackai/OpenHack",
      "desc": "The #1 Open Source Pentest Harness",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 949,
      "added_stars": 3707,
      "builtBy": [
        {
          "username": "ananay",
          "href": "https://github.com/ananay",
          "avatar": "https://avatars.githubusercontent.com/u/5569219"
        },
        {
          "username": "kartikk-k",
          "href": "https://github.com/kartikk-k",
          "avatar": "https://avatars.githubusercontent.com/u/88406357"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "silk-compute",
          "href": "https://github.com/silk-compute",
          "avatar": "https://avatars.githubusercontent.com/u/354512949"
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
      "forks": 929,
      "added_stars": 8024,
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
      "forks": 8121,
      "added_stars": 1863,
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
      "author": "anthropics",
      "repo": "sandbox-runtime",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/sandbox-runtime",
      "desc": "A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 775,
      "added_stars": 1042,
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
      "author": "vitejs",
      "repo": "vite",
      "avatar": "https://github.com/vitejs.png",
      "repo_link": "https://github.com/vitejs/vite",
      "desc": "Next generation frontend tooling. It's fast!",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9352,
      "added_stars": 592,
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
      "forks": 16940,
      "added_stars": 2225,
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
      "author": "vercel-labs",
      "repo": "zerolang",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/zerolang",
      "desc": "The toolchain for agent-written machine code",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 387,
      "added_stars": 275,
      "builtBy": [
        {
          "username": "ctate",
          "href": "https://github.com/ctate",
          "avatar": "https://avatars.githubusercontent.com/u/366502"
        },
        {
          "username": "monstercameron",
          "href": "https://github.com/monstercameron",
          "avatar": "https://avatars.githubusercontent.com/u/2068787"
        },
        {
          "username": "kvnloo",
          "href": "https://github.com/kvnloo",
          "avatar": "https://avatars.githubusercontent.com/u/7121943"
        },
        {
          "username": "saieshshirodkar",
          "href": "https://github.com/saieshshirodkar",
          "avatar": "https://avatars.githubusercontent.com/u/67254078"
        },
        {
          "username": "vincentkoc",
          "href": "https://github.com/vincentkoc",
          "avatar": "https://avatars.githubusercontent.com/u/25068"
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
      "forks": 5289,
      "added_stars": 170,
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
      "author": "Ikaleio",
      "repo": "dubias",
      "avatar": "https://github.com/Ikaleio.png",
      "repo_link": "https://github.com/Ikaleio/dubias",
      "desc": "Model fingerprint detection with a shared Web and Bun CLI reference bank",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 230,
      "added_stars": 2769,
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
      "author": "ant-design",
      "repo": "ant-design",
      "avatar": "https://github.com/ant-design.png",
      "repo_link": "https://github.com/ant-design/ant-design",
      "desc": "An enterprise-class UI design language and React UI library",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 54652,
      "added_stars": 156,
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
      "author": "jitsi",
      "repo": "jitsi-meet",
      "avatar": "https://github.com/jitsi.png",
      "repo_link": "https://github.com/jitsi/jitsi-meet",
      "desc": "Jitsi Meet - Secure, Simple and Scalable Video Conferences that you use as a standalone app or embed in your web application.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8249,
      "added_stars": 74,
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
      "author": "trpc",
      "repo": "trpc",
      "avatar": "https://github.com/trpc.png",
      "repo_link": "https://github.com/trpc/trpc",
      "desc": "🧙‍♀️ Move Fast and Break Nothing. End-to-end typesafe APIs made easy.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1837,
      "added_stars": 140,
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
      "author": "solidjs",
      "repo": "solid",
      "avatar": "https://github.com/solidjs.png",
      "repo_link": "https://github.com/solidjs/solid",
      "desc": "A declarative, efficient, and flexible JavaScript library for building user interfaces.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1279,
      "added_stars": 175,
      "builtBy": [
        {
          "username": "ryansolid",
          "href": "https://github.com/ryansolid",
          "avatar": "https://avatars.githubusercontent.com/u/2768267"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "brenelz",
          "href": "https://github.com/brenelz",
          "avatar": "https://avatars.githubusercontent.com/u/184235"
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
      "forks": 3384,
      "added_stars": 557,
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
      "author": "awslabs",
      "repo": "aidlc-workflows",
      "avatar": "https://github.com/awslabs.png",
      "repo_link": "https://github.com/awslabs/aidlc-workflows",
      "desc": "AI-Driven Life Cycle (AI-DLC) adaptive workflow steering rules for AI coding agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1313,
      "added_stars": 879,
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
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1673,
      "added_stars": 214,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14232,
      "added_stars": 18778,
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
      "author": "socketio",
      "repo": "socket.io",
      "avatar": "https://github.com/socketio.png",
      "repo_link": "https://github.com/socketio/socket.io",
      "desc": "Bidirectional and low-latency communication for every platform",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10199,
      "added_stars": 53,
      "builtBy": [
        {
          "username": "rauchg",
          "href": "https://github.com/rauchg",
          "avatar": "https://avatars.githubusercontent.com/u/13041"
        },
        {
          "username": "darrachequesne",
          "href": "https://github.com/darrachequesne",
          "avatar": "https://avatars.githubusercontent.com/u/13031701"
        },
        {
          "username": "3rd-Eden",
          "href": "https://github.com/3rd-Eden",
          "avatar": "https://avatars.githubusercontent.com/u/28071"
        },
        {
          "username": "nkzawa",
          "href": "https://github.com/nkzawa",
          "avatar": "https://avatars.githubusercontent.com/u/775227"
        },
        {
          "username": "einaros",
          "href": "https://github.com/einaros",
          "avatar": "https://avatars.githubusercontent.com/u/394360"
        }
      ]
    },
    {
      "author": "anthropics",
      "repo": "claude-code-action",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-code-action",
      "desc": "",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2439,
      "added_stars": 777,
      "builtBy": [
        {
          "username": "actions-user",
          "href": "https://github.com/actions-user",
          "avatar": "https://avatars.githubusercontent.com/u/65916846"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ashwin-ant",
          "href": "https://github.com/ashwin-ant",
          "avatar": "https://avatars.githubusercontent.com/u/178951676"
        },
        {
          "username": "mhegazy",
          "href": "https://github.com/mhegazy",
          "avatar": "https://avatars.githubusercontent.com/u/8000722"
        },
        {
          "username": "ltawfik",
          "href": "https://github.com/ltawfik",
          "avatar": "https://avatars.githubusercontent.com/u/11431944"
        }
      ]
    },
    {
      "author": "EKKOLearnAI",
      "repo": "ekko-studio",
      "avatar": "https://github.com/EKKOLearnAI.png",
      "repo_link": "https://github.com/EKKOLearnAI/ekko-studio",
      "desc": "Ekko Studio is a local-first AI workspace for multi-agent chat, coding, and visual workflows, available on desktop and the web.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1509,
      "added_stars": 143,
      "builtBy": [
        {
          "username": "EKKOLearnAI",
          "href": "https://github.com/EKKOLearnAI",
          "avatar": "https://avatars.githubusercontent.com/u/152005280"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "wtj-0527",
          "href": "https://github.com/wtj-0527",
          "avatar": "https://avatars.githubusercontent.com/u/48237066"
        },
        {
          "username": "hanzckernel",
          "href": "https://github.com/hanzckernel",
          "avatar": "https://avatars.githubusercontent.com/u/43314240"
        },
        {
          "username": "codex",
          "href": "https://github.com/codex",
          "avatar": "https://avatars.githubusercontent.com/u/267193182"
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
      "forks": 380,
      "added_stars": 584,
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
      "forks": 19814,
      "added_stars": 31941,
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
          "username": "AdrianSantamariaR",
          "href": "https://github.com/AdrianSantamariaR",
          "avatar": "https://avatars.githubusercontent.com/u/105733537"
        },
        {
          "username": "renaesop",
          "href": "https://github.com/renaesop",
          "avatar": "https://avatars.githubusercontent.com/u/5894477"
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
      "forks": 6443,
      "added_stars": 757,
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
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15131,
      "added_stars": 886,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8144,
      "added_stars": 3991,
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
      "author": "avelino",
      "repo": "awesome-go",
      "avatar": "https://github.com/avelino.png",
      "repo_link": "https://github.com/avelino/awesome-go",
      "desc": "A curated list of awesome Go frameworks, libraries and software",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 13924,
      "added_stars": 6472,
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
      "author": "gofiber",
      "repo": "fiber",
      "avatar": "https://github.com/gofiber.png",
      "repo_link": "https://github.com/gofiber/fiber",
      "desc": "⚡️ Express inspired web framework written in Go",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2228,
      "added_stars": 1073,
      "builtBy": [
        {
          "username": "ReneWerner87",
          "href": "https://github.com/ReneWerner87",
          "avatar": "https://avatars.githubusercontent.com/u/7063188"
        },
        {
          "username": "gaby",
          "href": "https://github.com/gaby",
          "avatar": "https://avatars.githubusercontent.com/u/835733"
        },
        {
          "username": "Fenny",
          "href": "https://github.com/Fenny",
          "avatar": "https://avatars.githubusercontent.com/u/25108519"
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
      "forks": 3771,
      "added_stars": 2392,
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
      "forks": 5729,
      "added_stars": 1696,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1141,
      "added_stars": 1700,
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
      "forks": 548,
      "added_stars": 3553,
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
      "author": "k3s-io",
      "repo": "k3s",
      "avatar": "https://github.com/k3s-io.png",
      "repo_link": "https://github.com/k3s-io/k3s",
      "desc": "Lightweight Kubernetes",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2853,
      "added_stars": 432,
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
      "author": "cli",
      "repo": "cli",
      "avatar": "https://github.com/cli.png",
      "repo_link": "https://github.com/cli/cli",
      "desc": "GitHub’s official command line tool",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 9504,
      "added_stars": 913,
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
      "author": "rancher",
      "repo": "rancher",
      "avatar": "https://github.com/rancher.png",
      "repo_link": "https://github.com/rancher/rancher",
      "desc": "Complete container management platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3277,
      "added_stars": 478,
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
      "author": "istio",
      "repo": "istio",
      "avatar": "https://github.com/istio.png",
      "repo_link": "https://github.com/istio/istio",
      "desc": "Connect, secure, control, and observe services.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8528,
      "added_stars": 154,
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
      "forks": 5962,
      "added_stars": 854,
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
      "author": "fluxcd",
      "repo": "flux2",
      "avatar": "https://github.com/fluxcd.png",
      "repo_link": "https://github.com/fluxcd/flux2",
      "desc": "Open and extensible continuous delivery solution for Kubernetes. Powered by GitOps Toolkit.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 862,
      "added_stars": 368,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19947,
      "added_stars": 4141,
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
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2698,
      "added_stars": 1367,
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
      "forks": 1175,
      "added_stars": 356,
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
      "author": "restic",
      "repo": "restic",
      "avatar": "https://github.com/restic.png",
      "repo_link": "https://github.com/restic/restic",
      "desc": "Fast, secure, efficient backup program",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2078,
      "added_stars": 922,
      "builtBy": [
        {
          "username": "fd0",
          "href": "https://github.com/fd0",
          "avatar": "https://avatars.githubusercontent.com/u/123276"
        },
        {
          "username": "MichaelEischer",
          "href": "https://github.com/MichaelEischer",
          "avatar": "https://avatars.githubusercontent.com/u/9106997"
        },
        {
          "username": "rawtaz",
          "href": "https://github.com/rawtaz",
          "avatar": "https://avatars.githubusercontent.com/u/825204"
        },
        {
          "username": "greatroar",
          "href": "https://github.com/greatroar",
          "avatar": "https://avatars.githubusercontent.com/u/61184462"
        }
      ]
    },
    {
      "author": "hashicorp",
      "repo": "terraform",
      "avatar": "https://github.com/hashicorp.png",
      "repo_link": "https://github.com/hashicorp/terraform",
      "desc": "Terraform enables you to safely and predictably create, change, and improve infrastructure. It is a source-available tool that codifies APIs into declarative configuration files that can be shared amongst team members, treated as code, edited, reviewed, and versioned.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 10608,
      "added_stars": 534,
      "builtBy": [
        {
          "username": "jbardin",
          "href": "https://github.com/jbardin",
          "avatar": "https://avatars.githubusercontent.com/u/35067"
        },
        {
          "username": "mitchellh",
          "href": "https://github.com/mitchellh",
          "avatar": "https://avatars.githubusercontent.com/u/1299"
        },
        {
          "username": "apparentlymart",
          "href": "https://github.com/apparentlymart",
          "avatar": "https://avatars.githubusercontent.com/u/20180"
        },
        {
          "username": "stack72",
          "href": "https://github.com/stack72",
          "avatar": "https://avatars.githubusercontent.com/u/227823"
        },
        {
          "username": "catsby",
          "href": "https://github.com/catsby",
          "avatar": "https://avatars.githubusercontent.com/u/61721"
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
      "forks": 2552,
      "added_stars": 1750,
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
      "author": "gohugoio",
      "repo": "hugo",
      "avatar": "https://github.com/gohugoio.png",
      "repo_link": "https://github.com/gohugoio/hugo",
      "desc": "The world’s fastest framework for building websites.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8496,
      "added_stars": 628,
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
      "author": "etcd-io",
      "repo": "etcd",
      "avatar": "https://github.com/etcd-io.png",
      "repo_link": "https://github.com/etcd-io/etcd",
      "desc": "Distributed reliable key-value store for the most critical data of a distributed system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 10712,
      "added_stars": 301,
      "builtBy": [
        {
          "username": "gyuho",
          "href": "https://github.com/gyuho",
          "avatar": "https://avatars.githubusercontent.com/u/6799218"
        },
        {
          "username": "ahrtr",
          "href": "https://github.com/ahrtr",
          "avatar": "https://avatars.githubusercontent.com/u/30739825"
        },
        {
          "username": "xiang90",
          "href": "https://github.com/xiang90",
          "avatar": "https://avatars.githubusercontent.com/u/4479947"
        },
        {
          "username": "serathius",
          "href": "https://github.com/serathius",
          "avatar": "https://avatars.githubusercontent.com/u/5873433"
        },
        {
          "username": "yichengq",
          "href": "https://github.com/yichengq",
          "avatar": "https://avatars.githubusercontent.com/u/2976232"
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
      "author": "langbot-app",
      "repo": "LangBot",
      "avatar": "https://github.com/langbot-app.png",
      "repo_link": "https://github.com/langbot-app/LangBot",
      "desc": "AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、Knowledge、Plugins / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT Astra), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2597,
      "added_stars": 8307,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11462,
      "added_stars": 6906,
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
      "author": "google-gemini",
      "repo": "gemini-skills",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-skills",
      "desc": "Skills for the Gemini API, SDK and model/agent interactions",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 831,
      "added_stars": 3641,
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
      "forks": 7842,
      "added_stars": 12262,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8032,
      "added_stars": 5318,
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
      "forks": 2555,
      "added_stars": 2458,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "4,009+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7955,
      "added_stars": 5057,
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
      "author": "Wan-Video",
      "repo": "Wan2.2",
      "avatar": "https://github.com/Wan-Video.png",
      "repo_link": "https://github.com/Wan-Video/Wan2.2",
      "desc": "Wan: Open and Advanced Large-Scale Video Generative Models",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3044,
      "added_stars": 2057,
      "builtBy": [
        {
          "username": "WanX-Video-1",
          "href": "https://github.com/WanX-Video-1",
          "avatar": "https://avatars.githubusercontent.com/u/199940953"
        },
        {
          "username": "Steven-SWZhang",
          "href": "https://github.com/Steven-SWZhang",
          "avatar": "https://avatars.githubusercontent.com/u/134917139"
        },
        {
          "username": "kelseyee",
          "href": "https://github.com/kelseyee",
          "avatar": "https://avatars.githubusercontent.com/u/182334647"
        },
        {
          "username": "suruoxi",
          "href": "https://github.com/suruoxi",
          "avatar": "https://avatars.githubusercontent.com/u/7591860"
        },
        {
          "username": "helloyongyang",
          "href": "https://github.com/helloyongyang",
          "avatar": "https://avatars.githubusercontent.com/u/37302878"
        }
      ]
    },
    {
      "author": "zhouxiaoka",
      "repo": "autoclip",
      "avatar": "https://github.com/zhouxiaoka.png",
      "repo_link": "https://github.com/zhouxiaoka/autoclip",
      "desc": "AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3119,
      "added_stars": 8136,
      "builtBy": [
        {
          "username": "zhouxiaoka",
          "href": "https://github.com/zhouxiaoka",
          "avatar": "https://avatars.githubusercontent.com/u/78066887"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "codex",
          "href": "https://github.com/codex",
          "avatar": "https://avatars.githubusercontent.com/u/267193182"
        },
        {
          "username": "gyk321",
          "href": "https://github.com/gyk321",
          "avatar": "https://avatars.githubusercontent.com/u/53405910"
        }
      ]
    },
    {
      "author": "commaai",
      "repo": "openpilot",
      "avatar": "https://github.com/commaai.png",
      "repo_link": "https://github.com/commaai/openpilot",
      "desc": "openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11739,
      "added_stars": 2723,
      "builtBy": [
        {
          "username": "adeebshihadeh",
          "href": "https://github.com/adeebshihadeh",
          "avatar": "https://avatars.githubusercontent.com/u/8762862"
        },
        {
          "username": "sshane",
          "href": "https://github.com/sshane",
          "avatar": "https://avatars.githubusercontent.com/u/25857203"
        },
        {
          "username": "deanlee",
          "href": "https://github.com/deanlee",
          "avatar": "https://avatars.githubusercontent.com/u/27770"
        },
        {
          "username": "pd0wm",
          "href": "https://github.com/pd0wm",
          "avatar": "https://avatars.githubusercontent.com/u/1314752"
        },
        {
          "username": "haraschax",
          "href": "https://github.com/haraschax",
          "avatar": "https://avatars.githubusercontent.com/u/6804392"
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
      "forks": 24836,
      "added_stars": 11991,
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
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3560,
      "added_stars": 15926,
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
      "author": "KKKKhazix",
      "repo": "khazix-skills",
      "avatar": "https://github.com/KKKKhazix.png",
      "repo_link": "https://github.com/KKKKhazix/khazix-skills",
      "desc": "数字生命卡兹克开源的 AI Skills 合集 | agent-cast（多模型协作）、leader、storage-analyzer、aihot、neat-freak、hv-analysis、khazix-writer — Claude Code, Codex & 40+ agents",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2552,
      "added_stars": 2312,
      "builtBy": [
        {
          "username": "KKKKhazix",
          "href": "https://github.com/KKKKhazix",
          "avatar": "https://avatars.githubusercontent.com/u/239590580"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "0xbillw",
          "href": "https://github.com/0xbillw",
          "avatar": "https://avatars.githubusercontent.com/u/1937193"
        },
        {
          "username": "TZPlus",
          "href": "https://github.com/TZPlus",
          "avatar": "https://avatars.githubusercontent.com/u/18331798"
        },
        {
          "username": "GGjobs",
          "href": "https://github.com/GGjobs",
          "avatar": "https://avatars.githubusercontent.com/u/237055936"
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
      "forks": 3970,
      "added_stars": 5997,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 63616,
      "added_stars": 11407,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6954,
      "added_stars": 5355,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2563,
      "added_stars": 5513,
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
      "author": "Thysrael",
      "repo": "Horizon",
      "avatar": "https://github.com/Thysrael.png",
      "repo_link": "https://github.com/Thysrael/Horizon",
      "desc": "📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2881,
      "added_stars": 5619,
      "builtBy": [
        {
          "username": "Thysrael",
          "href": "https://github.com/Thysrael",
          "avatar": "https://avatars.githubusercontent.com/u/72613958"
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
          "username": "SanderYaz",
          "href": "https://github.com/SanderYaz",
          "avatar": "https://avatars.githubusercontent.com/u/23101420"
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
      "forks": 2753,
      "added_stars": 2622,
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
      "author": "MervinPraison",
      "repo": "PraisonAI",
      "avatar": "https://github.com/MervinPraison.png",
      "repo_link": "https://github.com/MervinPraison/PraisonAI",
      "desc": "Open-source Python framework for AI agent teams. Run them in Telegram, Discord, Slack or WhatsApp, on a schedule with spend caps, or fully offline on your own computer.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1770,
      "added_stars": 1280,
      "builtBy": [
        {
          "username": "MervinPraison",
          "href": "https://github.com/MervinPraison",
          "avatar": "https://avatars.githubusercontent.com/u/454862"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "reactions": 208,
      "comments": 46,
      "reading_time": 1,
      "author": "ben"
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
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 67,
      "comments": 115,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 258,
      "comments": 129,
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
      "title": "Auditing encrypted VPC traffic with VPC Flow Logs encryption_details and jq",
      "description": "Control-plane checks - like auditing Private Google Access settings, firewall rules, or Cloud NAT...",
      "url": "https://dev.to/googlecloud/auditing-encrypted-vpc-traffic-with-vpc-flow-logs-encryptiondetails-and-jq-5flm",
      "tags": "googlecloud, networking, security, observability",
      "reactions": 10,
      "comments": 4,
      "reading_time": 7,
      "author": "zachs"
    },
    {
      "title": "Before Blaming a Docker Sandbox Policy, Count the Requests That Arrived",
      "description": "The client reported that it could not reach the receipt service. The service's counter stayed at one....",
      "url": "https://dev.to/gde/before-blaming-a-docker-sandbox-policy-count-the-requests-that-arrived-1n62",
      "tags": "containers, docker, devops, testing",
      "reactions": 23,
      "comments": 19,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Co-Researching Chemo Neuropathy for My Family with Gemini and Antigravity",
      "description": "Using AI swarms and physics simulation to find practical chemo-care choices    Before my family...",
      "url": "https://dev.to/gde/co-researching-chemo-neuropathy-for-my-family-with-gemini-and-antigravity-24o6",
      "tags": "ai, gemini, antigravity, science",
      "reactions": 16,
      "comments": 9,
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
      "title": "FM Radio Cartridge for Game Boy",
      "url": "https://epbarger.github.io/electronics/2026/08/25/game-boy-fm-radio-cartridge.html",
      "score": 1,
      "comments": 0,
      "tags": [
        "hardware"
      ],
      "id": "e4vojc"
    },
    {
      "title": "30 years on Linux, and where I'm going from there",
      "url": "https://chronicles.mad-scientist.club/tales/xxx/",
      "score": 3,
      "comments": 1,
      "tags": [
        "linux",
        "netbsd"
      ],
      "id": "fuaovk"
    },
    {
      "title": "Pulling Up the Ladder, Locking Down the Future",
      "url": "https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/",
      "score": 0,
      "comments": 0,
      "tags": [
        "ai",
        "culture",
        "law",
        "philosophy",
        "privacy"
      ],
      "id": "agmk58"
    },
    {
      "title": "cargo-portable: Cross-compile portable Rust binaries without Docker, gcc, or preinstalled cross-compiler sysroot",
      "url": "https://cargo-portable.netlify.app/",
      "score": 1,
      "comments": 0,
      "tags": [
        "rust"
      ],
      "id": "pcfvnq"
    },
    {
      "title": "Vistara: Making CXL Real",
      "url": "https://assets.kad8.com/vistara_camera_ready.pdf",
      "score": 2,
      "comments": 0,
      "tags": [
        "hardware",
        "pdf"
      ],
      "id": "5zcxj3"
    },
    {
      "title": "Dither Programming Language",
      "url": "https://dither-lang.netlify.app/",
      "score": 21,
      "comments": 2,
      "tags": [
        "art",
        "plt"
      ],
      "id": "8skmvv"
    },
    {
      "title": "Multimedia patents: MPEG-1, MPEG-2 and MPEG-4 Visual",
      "url": "https://jbkempf.com/blog/2026/multimedia-patents-mpeg-1-2-4/",
      "score": 13,
      "comments": 0,
      "tags": [
        "historical",
        "law"
      ],
      "id": "0cdj7u"
    },
    {
      "title": "ARMing Java: digging into an obscure hardware JVM",
      "url": "https://fractalfir.github.io/generated_html/jazelle.html",
      "score": 23,
      "comments": 2,
      "tags": [
        "hardware",
        "java"
      ],
      "id": "vbndef"
    },
    {
      "title": "Spooky False Sharing at a Distance",
      "url": "https://orlp.net/blog/spooky-false-sharing/",
      "score": 10,
      "comments": 3,
      "tags": [
        "mac",
        "performance"
      ],
      "id": "nqpiju"
    },
    {
      "title": "JSON Huang: an algorithm for parsing JSON on GPUs. Maps, monoids, and prefix scans",
      "url": "https://chunkofcoal.com/posts/gpu-json/",
      "score": 18,
      "comments": 1,
      "tags": [
        "graphics",
        "rust"
      ],
      "id": "jrqr4r"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "pavel_lishin",
      "descendants": 29,
      "id": 51081074,
      "kids": [
        51081662,
        51082677,
        51081880,
        51082765,
        51082004,
        51082771,
        51081990,
        51082547,
        51082617,
        51081887,
        51081653,
        51082714,
        51082084,
        51082545,
        51082157,
        51082311,
        51082266,
        51082105,
        51082569,
        51081947,
        51082197
      ],
      "score": 158,
      "time": 1798426746,
      "title": "Writing Leads to Thinking",
      "type": "story",
      "url": "https://www.historians.org/perspectives-article/how-writing-leads-to-thinking-february-2010/"
    },
    {
      "by": "cwaffles",
      "descendants": 194,
      "id": 51080048,
      "kids": [
        51080388,
        51082111,
        51080135,
        51080725,
        51082582,
        51080484,
        51082123,
        51082185,
        51082291,
        51082425,
        51080328,
        51080480,
        51081542,
        51080251,
        51080267,
        51080982,
        51080620,
        51081916,
        51080498,
        51082297,
        51080897,
        51080529,
        51082687,
        51082616,
        51080602,
        51082420,
        51081643,
        51082075,
        51080313,
        51081882,
        51082177,
        51080784,
        51081612,
        51081739,
        51081505,
        51080721,
        51080248,
        51081767,
        51080951,
        51081078,
        51081989,
        51080304
      ],
      "score": 360,
      "time": 1798419404,
      "title": "M4 Max on Linux: up to 2.8× the battery life",
      "type": "story",
      "url": "https://axxzywastaken.github.io/aurora-feed/"
    },
    {
      "by": "ircompute",
      "descendants": 2,
      "id": 51081476,
      "kids": [
        51082508,
        51082099,
        51082141
      ],
      "score": 46,
      "time": 1798429535,
      "title": "University of Arizona Systems Down After Cybersecurity Incident",
      "type": "story",
      "url": "https://it.arizona.edu/incident"
    },
    {
      "by": "joshstrange",
      "descendants": 582,
      "id": 51074546,
      "kids": [
        51076087,
        51078685,
        51077183,
        51076027,
        51074660,
        51076155,
        51076629,
        51078834,
        51076701,
        51076829,
        51081515,
        51078780,
        51077569,
        51079427,
        51080958,
        51077258,
        51079460,
        51078602,
        51076831,
        51080160,
        51079782,
        51079063,
        51077051,
        51076134,
        51078640,
        51078628,
        51077371,
        51081638,
        51079195,
        51077277,
        51079854,
        51077216,
        51076022,
        51077128,
        51076530,
        51078692,
        51082709,
        51082270,
        51077514,
        51079859,
        51079817,
        51076072,
        51082040,
        51076115,
        51075949,
        51078458,
        51082022,
        51080801,
        51076850,
        51079210,
        51080470,
        51080527,
        51077553,
        51076235,
        51077594,
        51077340,
        51076459,
        51079814,
        51077147,
        51078958,
        51076248,
        51077019,
        51081073,
        51079607,
        51079807,
        51078661,
        51080628,
        51075721,
        51080483,
        51081261,
        51081690,
        51079236,
        51077821,
        51077360,
        51077418,
        51080015,
        51079705,
        51080993,
        51075798,
        51076696,
        51076297
      ],
      "score": 1320,
      "time": 1798383758,
      "title": "Pulling up the ladder, locking down the future",
      "type": "story",
      "url": "https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/"
    },
    {
      "by": "stefan_",
      "descendants": 230,
      "id": 51080837,
      "kids": [
        51081269,
        51081410,
        51081369,
        51082789,
        51081252,
        51081565,
        51081263,
        51081133,
        51081483,
        51081716,
        51082767,
        51081667,
        51082722,
        51081799,
        51082571,
        51081091,
        51081285,
        51082042,
        51081016,
        51082190,
        51081642,
        51081257,
        51081300,
        51081072,
        51082076,
        51081498,
        51081283,
        51082389,
        51082065,
        51081070,
        51081926,
        51082445,
        51081649,
        51081186,
        51082274,
        51082088,
        51082455,
        51081983,
        51082358,
        51081696,
        51082151,
        51081318,
        51081548,
        51081319,
        51081170,
        51082338,
        51081425,
        51082096,
        51082037,
        51081853,
        51082003,
        51081674,
        51082584,
        51081352,
        51081168
      ],
      "score": 838,
      "time": 1798425135,
      "title": "Anthropic engineer confirms putting a trojan in Claude Desktop",
      "type": "story",
      "url": "https://twitter.com/addyosmani/status/2137276318526148657"
    },
    {
      "by": "geerlingguy",
      "descendants": 47,
      "id": 51079983,
      "kids": [
        51081481,
        51080541,
        51080648,
        51080374,
        51081817,
        51081147,
        51081337,
        51081684,
        51081065,
        51080420,
        51082567,
        51080460,
        51081764,
        51080866,
        51080317,
        51080418,
        51080895
      ],
      "score": 118,
      "time": 1798418803,
      "title": "Ansible Galaxy down over 24 hours, no ETA for recovery",
      "type": "story",
      "url": "https://status.ansible.community"
    },
    {
      "by": "cookiengineer",
      "descendants": 162,
      "id": 51080177,
      "kids": [
        51082785,
        51082426,
        51082719,
        51082517,
        51082711,
        51082536,
        51082245,
        51082723,
        51082653,
        51082585,
        51082679,
        51082739,
        51082680,
        51082349,
        51082781,
        51082685,
        51082329,
        51082638,
        51082580,
        51082614,
        51082192,
        51082715,
        51082488,
        51082348,
        51080454,
        51080702,
        51082391,
        51080606,
        51082577,
        51082596,
        51082343,
        51080504,
        51082560,
        51082146,
        51082484,
        51082500,
        51082533,
        51082223,
        51082535,
        51082154,
        51082244,
        51082471,
        51082388,
        51080717,
        51082482,
        51082319,
        51082252,
        51080641,
        51080651,
        51082507,
        51082277,
        51082460,
        51082307,
        51082512,
        51082326,
        51081523,
        51082434,
        51082626,
        51082493,
        51082466,
        51080773,
        51082749,
        51080701,
        51081312,
        51082248,
        51080537,
        51080680,
        51080494,
        51082497,
        51080380,
        51080571,
        51081295,
        51082453,
        51080623,
        51081995,
        51082707,
        51080941,
        51081655,
        51082160,
        51080438,
        51080587,
        51080526,
        51080610,
        51080553,
        51082430,
        51080244,
        51080505,
        51080369,
        51080440,
        51080616,
        51080570,
        51080574,
        51080640,
        51080890,
        51080686,
        51080367,
        51080495,
        51080642,
        51080344,
        51080468,
        51080301,
        51080791,
        51080557,
        51080779,
        51080604,
        51080493,
        51080296,
        51080295,
        51080479,
        51080973,
        51080637,
        51080474,
        51082407,
        51080672,
        51080263,
        51082489,
        51080371,
        51080563,
        51080577,
        51080332,
        51080832,
        51080507,
        51082193,
        51080699,
        51080336,
        51080903,
        51080485,
        51080310,
        51080592,
        51081075,
        51080928,
        51080515,
        51080324,
        51082656,
        51082676,
        51082446,
        51082410,
        51082330,
        51082205,
        51082442,
        51080819,
        51080678,
        51080635,
        51080673,
        51080503,
        51080654,
        51080605,
        51080318,
        51080308,
        51081220,
        51082296,
        51080455,
        51080489,
        51081208,
        51080311
      ],
      "score": 75,
      "text": "I&#x27;ve started working on my Commander Keen FPS puzzle quake like platformer remake, and it&#x27;s tons of fun to work on!<p>Still early stage, lots of bugs included, but that&#x27;s what we&#x27;re building things like this for, right?<p>Video: <a href=\"https:&#x2F;&#x2F;www.youtube.com&#x2F;watch?v=cS_yhG3PGwI\" rel=\"nofollow\">https:&#x2F;&#x2F;www.youtube.com&#x2F;watch?v=cS_yhG3PGwI</a><p>PS: Also, belated Merry Christmas everyone!",
      "time": 1798420496,
      "title": "Ask HN: What are you building in your Christmas holidays?",
      "type": "story"
    },
    {
      "by": "andsoitis",
      "descendants": 56,
      "id": 51079804,
      "kids": [
        51081080,
        51082294,
        51080692,
        51082233,
        51082200,
        51081462,
        51081564,
        51081063,
        51080580,
        51081362,
        51082106,
        51080722,
        51082649,
        51081540,
        51081691,
        51082203,
        51081895,
        51080974,
        51080799,
        51080793
      ],
      "score": 92,
      "time": 1798417176,
      "title": "AI in 2050: Three obsessions and a utopia",
      "type": "story",
      "url": "https://royalsociety.org/opinions/2026/12/ai-in-2050-three-obsessions-and-a-utopia/"
    },
    {
      "by": "kakedadaba",
      "descendants": 33,
      "id": 51080492,
      "kids": [
        51081754,
        51081771,
        51082700,
        51081459,
        51081039,
        51081058
      ],
      "score": 70,
      "time": 1798422556,
      "title": "Researchers use RH lean formalization to leap frog Qwens's math abilities",
      "type": "story",
      "url": "https://arxiv.org/abs/2612.32252"
    },
    {
      "by": "matthewmatthew",
      "descendants": 95,
      "id": 51075712,
      "kids": [
        51077144,
        51077113,
        51076317,
        51078625,
        51076909,
        51076204,
        51076138,
        51080726,
        51076177,
        51079209,
        51079879,
        51077237,
        51077610,
        51079166,
        51078060,
        51082469,
        51078735,
        51076751,
        51076892,
        51077977,
        51076427,
        51078889,
        51078896,
        51076763,
        51078113,
        51082550,
        51078588,
        51077015,
        51077405,
        51077501,
        51078832,
        51076733,
        51078016,
        51077639,
        51076149,
        51078389,
        51076713,
        51076922,
        51082049,
        51078595,
        51076699,
        51078213,
        51077337,
        51076795,
        51077254,
        51077342,
        51076667,
        51076832,
        51076103
      ],
      "score": 534,
      "time": 1798390260,
      "title": "JSON Huang: an algorithm for parsing JSON on GPUs",
      "type": "story",
      "url": "http://chunkofcoal.com/posts/gpu-json/"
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
      "title": "Work with Purpose",
      "description": "Of all the things I thought I'd see folks vibe code, an OKR tracking app I used to work on wasn't one...",
      "url": "https://dev.to/deeheber/work-with-purpose-54nk",
      "tags": "ai, career, opinion",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "deeheber"
    },
    {
      "title": "10 Things I Learned as a Coding Bootcamp Grad",
      "description": "A Hack Reactor graduate’s lessons from changing careers through a coding bootcamp: the pace, the pressure, imposter syndrome, and why graduating is only the start.",
      "url": "https://dev.to/codingbootcampguides/10-things-i-learned-as-a-coding-bootcamp-grad-373d",
      "tags": "career, beginners, webdev, codenewbie",
      "reactions": 0,
      "comments": 1,
      "reading_time": 12,
      "author": "codingbootcampguides"
    },
    {
      "title": "SDE2 Frontend Interview Questions: What to Actually Prepare in 2027",
      "description": "Most frontend interview preparation fails for one simple reason: people prepare topics, not...",
      "url": "https://dev.to/rishsri/sde2-frontend-interview-questions-what-to-actually-prepare-in-2027-58b5",
      "tags": "career, frontend, interview, softwareengineering",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "rishsri"
    },
    {
      "title": "I Coded for 6 Years on 4GB RAM. Now I'm Building From My Phone.",
      "description": "For six years, my whole coding setup fit inside 4GB of RAM — and I still shipped.  I'm Pawan Kumar...",
      "url": "https://dev.to/its2pawan/i-coded-for-6-years-on-4gb-ram-now-im-building-from-my-phone-11g5",
      "tags": "career, opensource, programming, webdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "its2pawan"
    },
    {
      "title": "Five lines that cost you the candidate you wanted",
      "description": "I have read a few thousand job adverts. The same five lines appear in almost all of them, and each...",
      "url": "https://dev.to/osamaqotb/five-lines-that-cost-you-the-candidate-you-wanted-3naa",
      "tags": "hiring, career, management, jobs",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "osamaqotb"
    },
    {
      "title": "Linux 7.4's Record Merge Window and AI Bug Fixes — Explained for Students",
      "description": "The Linux 7.4 kernel took in a record 19,671 commits in its two-week merge window in November 2026, and Linus Torvalds linked much of the jump to AI-found bug fixes. For students, it is a live lesson in how open-source software is built, reviewed and",
      "url": "https://dev.to/skills101india/linux-74s-record-merge-window-and-ai-bug-fixes-explained-for-students-32cc",
      "tags": "career, beginners, programming, interview",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "skills101india"
    },
    {
      "title": "11 drafts and 1 offline PC: my daily posting schedule runs on a machine being awake",
      "description": "I have a daily posting habit that works perfectly on paper. One post a day, text only, written from...",
      "url": "https://dev.to/krish_verma_77e28d3fd63ca/11-drafts-and-1-offline-pc-my-daily-posting-schedule-runs-on-a-machine-being-awake-5hfp",
      "tags": "career, productivity, discuss",
      "reactions": 0,
      "comments": 2,
      "reading_time": 3,
      "author": "krish_verma_77e28d3fd63ca"
    },
    {
      "title": "We checked 78 public PDFs on UK recruitment sites: all 78 carried hidden metadata",
      "description": "When a recruitment agency publishes a terms of business, a timesheet or a candidate handbook as a...",
      "url": "https://dev.to/redactlocal/we-checked-78-public-pdfs-on-uk-recruitment-sites-all-78-carried-hidden-metadata-26e6",
      "tags": "privacy, security, career, data",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "redactlocal"
    },
    {
      "title": "OpenAI Research Scientist Interview Process",
      "description": "OpenAI judges Research Scientist candidates mostly on code they write themselves, scored part by part.",
      "url": "https://dev.to/kevin2023code/openai-research-scientist-interview-process-2ia0",
      "tags": "interview, career, softwareengineering, hiring",
      "reactions": 0,
      "comments": 0,
      "reading_time": 13,
      "author": "kevin2023code"
    },
    {
      "title": "Databricks Interview Process & Questions (2026)",
      "description": "The Databricks interview process, based on 112 candidate reports from interview months 2025-01 to 2026-09, runs from a recruiter call to one or...",
      "url": "https://dev.to/kevin2023code/databricks-interview-process-questions-2026-3jhj",
      "tags": "interview, career, softwareengineering, hiring",
      "reactions": 0,
      "comments": 0,
      "reading_time": 17,
      "author": "kevin2023code"
    }
  ]
}
```

