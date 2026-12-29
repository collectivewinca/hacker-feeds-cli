# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-29 06:25:36 UTC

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
      "forks": 969,
      "added_stars": 6968,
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
      "author": "openhackai",
      "repo": "OpenHack",
      "avatar": "https://github.com/openhackai.png",
      "repo_link": "https://github.com/openhackai/OpenHack",
      "desc": "The #1 Open Source Pentest Harness",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 979,
      "added_stars": 2828,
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
          "username": "4evour",
          "href": "https://github.com/4evour",
          "avatar": "https://avatars.githubusercontent.com/u/167200760"
        },
        {
          "username": "silk-compute",
          "href": "https://github.com/silk-compute",
          "avatar": "https://avatars.githubusercontent.com/u/354512949"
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
      "forks": 8134,
      "added_stars": 1305,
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
      "author": "vitejs",
      "repo": "vite",
      "avatar": "https://github.com/vitejs.png",
      "repo_link": "https://github.com/vitejs/vite",
      "desc": "Next generation frontend tooling. It's fast!",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9356,
      "added_stars": 582,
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
      "forks": 16978,
      "added_stars": 2323,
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
      "author": "ant-design",
      "repo": "ant-design",
      "avatar": "https://github.com/ant-design.png",
      "repo_link": "https://github.com/ant-design/ant-design",
      "desc": "An enterprise-class UI design language and React UI library",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 54651,
      "added_stars": 163,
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
      "forks": 5292,
      "added_stars": 167,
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
      "forks": 236,
      "added_stars": 2263,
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
      "author": "pascalorg",
      "repo": "editor",
      "avatar": "https://github.com/pascalorg.png",
      "repo_link": "https://github.com/pascalorg/editor",
      "desc": "Open-source 3D architecture software for AECO, scan-to-BIM. Agent-friendly, browser-first, MCP, CLI.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3392,
      "added_stars": 450,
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
      "forks": 1318,
      "added_stars": 931,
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
      "author": "solidjs",
      "repo": "solid",
      "avatar": "https://github.com/solidjs.png",
      "repo_link": "https://github.com/solidjs/solid",
      "desc": "A declarative, efficient, and flexible JavaScript library for building user interfaces.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1283,
      "added_stars": 173,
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
      "author": "anhao",
      "repo": "ai-pose-gallery-zh",
      "avatar": "https://github.com/anhao.png",
      "repo_link": "https://github.com/anhao/ai-pose-gallery-zh",
      "desc": "Open-source AI Character Reference Workbench & ComfyUI Plugin — 4-in-1 gallery with 1,000 Original Character Sheets (3-view + outfit breakdown), Pose (Depth), Costume & Portrait + GPT Image, Gemini, Qwen, Doubao, PixAI & ComfyUI Studio (中文 / EN / ไทย)",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3272,
      "added_stars": 1791,
      "builtBy": [
        {
          "username": "anhao",
          "href": "https://github.com/anhao",
          "avatar": "https://avatars.githubusercontent.com/u/9844218"
        },
        {
          "username": "H-Bole",
          "href": "https://github.com/H-Bole",
          "avatar": "https://avatars.githubusercontent.com/u/102267145"
        },
        {
          "username": "hamr-hub",
          "href": "https://github.com/hamr-hub",
          "avatar": "https://avatars.githubusercontent.com/u/120086134"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "woaibiancheng111",
          "href": "https://github.com/woaibiancheng111",
          "avatar": "https://avatars.githubusercontent.com/u/145816002"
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
      "forks": 14395,
      "added_stars": 18464,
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
          "username": "AmoabaKelvin",
          "href": "https://github.com/AmoabaKelvin",
          "avatar": "https://avatars.githubusercontent.com/u/97001695"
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
      "forks": 1671,
      "added_stars": 216,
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
      "author": "nestjs",
      "repo": "nest",
      "avatar": "https://github.com/nestjs.png",
      "repo_link": "https://github.com/nestjs/nest",
      "desc": "A progressive TypeScript framework for Node.js backends: from a small API in one file to efficient, scalable, enterprise-grade systems 🚀",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8620,
      "added_stars": 239,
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
      "author": "trpc",
      "repo": "trpc",
      "avatar": "https://github.com/trpc.png",
      "repo_link": "https://github.com/trpc/trpc",
      "desc": "🧙‍♀️ Move Fast and Break Nothing. End-to-end typesafe APIs made easy.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1837,
      "added_stars": 136,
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
      "author": "anthropics",
      "repo": "sandbox-runtime",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/sandbox-runtime",
      "desc": "A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 778,
      "added_stars": 1054,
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
      "author": "jitsi",
      "repo": "jitsi-meet",
      "avatar": "https://github.com/jitsi.png",
      "repo_link": "https://github.com/jitsi/jitsi-meet",
      "desc": "Jitsi Meet - Secure, Simple and Scalable Video Conferences that you use as a standalone app or embed in your web application.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8253,
      "added_stars": 75,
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
      "author": "anthropics",
      "repo": "claude-code-action",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-code-action",
      "desc": "",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2444,
      "added_stars": 883,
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
      "author": "agegr",
      "repo": "pi-web",
      "avatar": "https://github.com/agegr.png",
      "repo_link": "https://github.com/agegr/pi-web",
      "desc": "Web UI for the pi coding agent",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1472,
      "added_stars": 950,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "agegr",
          "href": "https://github.com/agegr",
          "avatar": "https://avatars.githubusercontent.com/u/12794925"
        },
        {
          "username": "shani-singh1",
          "href": "https://github.com/shani-singh1",
          "avatar": "https://avatars.githubusercontent.com/u/190373053"
        },
        {
          "username": "Zhangs-11",
          "href": "https://github.com/Zhangs-11",
          "avatar": "https://avatars.githubusercontent.com/u/143140385"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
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
      "forks": 20351,
      "added_stars": 32080,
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
      "forks": 6447,
      "added_stars": 743,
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
      "author": "avelino",
      "repo": "awesome-go",
      "avatar": "https://github.com/avelino.png",
      "repo_link": "https://github.com/avelino/awesome-go",
      "desc": "A curated list of awesome Go frameworks, libraries and software",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 13925,
      "added_stars": 6514,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15132,
      "added_stars": 871,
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
      "forks": 3786,
      "added_stars": 2422,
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
      "author": "gofiber",
      "repo": "fiber",
      "avatar": "https://github.com/gofiber.png",
      "repo_link": "https://github.com/gofiber/fiber",
      "desc": "⚡️ Express inspired web framework written in Go",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2231,
      "added_stars": 1074,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8168,
      "added_stars": 4053,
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
      "author": "syncthing",
      "repo": "syncthing",
      "avatar": "https://github.com/syncthing.png",
      "repo_link": "https://github.com/syncthing/syncthing",
      "desc": "Open Source Continuous File Synchronization",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5734,
      "added_stars": 1692,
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
      "forks": 2853,
      "added_stars": 444,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1144,
      "added_stars": 1696,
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
      "author": "GopeedLab",
      "repo": "gopeed",
      "avatar": "https://github.com/GopeedLab.png",
      "repo_link": "https://github.com/GopeedLab/gopeed",
      "desc": "A fast, modern download manager for HTTP, BitTorrent, Magnet, HlS(m3u8), FTP and ed2k. Cross-platform, built with Golang and Flutter.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2008,
      "added_stars": 2629,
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
      "author": "rclone",
      "repo": "rclone",
      "avatar": "https://github.com/rclone.png",
      "repo_link": "https://github.com/rclone/rclone",
      "desc": "\"rsync for cloud storage\" - Google Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Wasabi, Google Cloud Storage, Azure Blob, Azure Files, Yandex Files",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5969,
      "added_stars": 859,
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
      "author": "rancher",
      "repo": "rancher",
      "avatar": "https://github.com/rancher.png",
      "repo_link": "https://github.com/rancher/rancher",
      "desc": "Complete container management platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3277,
      "added_stars": 480,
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
      "forks": 8532,
      "added_stars": 151,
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
      "author": "t8y2",
      "repo": "motty",
      "avatar": "https://github.com/t8y2.png",
      "repo_link": "https://github.com/t8y2/motty",
      "desc": "SSH, SFTP, port forwarding, VNC/RDP, AI assistant and MCP in one native window — Go desktop app on Viva, no webview. Also runs in a browser via Docker.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 563,
      "added_stars": 3497,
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
      "author": "RuoJi6",
      "repo": "ARTEX",
      "avatar": "https://github.com/RuoJi6.png",
      "repo_link": "https://github.com/RuoJi6/ARTEX",
      "desc": "Autumn-27/ARTEX 原始仓库开发者，现继续维护开源版本。Original repo developer of Autumn-27/ARTEX, now continuing the open-source version.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2590,
      "added_stars": 1789,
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
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2704,
      "added_stars": 1399,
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
      "author": "fluxcd",
      "repo": "flux2",
      "avatar": "https://github.com/fluxcd.png",
      "repo_link": "https://github.com/fluxcd/flux2",
      "desc": "Open and extensible continuous delivery solution for Kubernetes. Powered by GitOps Toolkit.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 864,
      "added_stars": 365,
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
      "author": "cli",
      "repo": "cli",
      "avatar": "https://github.com/cli.png",
      "repo_link": "https://github.com/cli/cli",
      "desc": "GitHub’s official command line tool",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 9509,
      "added_stars": 904,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19977,
      "added_stars": 4122,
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
      "author": "restic",
      "repo": "restic",
      "avatar": "https://github.com/restic.png",
      "repo_link": "https://github.com/restic/restic",
      "desc": "Fast, secure, efficient backup program",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2081,
      "added_stars": 936,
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
      "author": "navidrome",
      "repo": "navidrome",
      "avatar": "https://github.com/navidrome.png",
      "repo_link": "https://github.com/navidrome/navidrome",
      "desc": "🎧 Your Personal Streaming Service",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1934,
      "added_stars": 701,
      "builtBy": [
        {
          "username": "deluan",
          "href": "https://github.com/deluan",
          "avatar": "https://avatars.githubusercontent.com/u/331353"
        },
        {
          "username": "kgarner7",
          "href": "https://github.com/kgarner7",
          "avatar": "https://avatars.githubusercontent.com/u/17521368"
        },
        {
          "username": "caiocotts",
          "href": "https://github.com/caiocotts",
          "avatar": "https://avatars.githubusercontent.com/u/31974888"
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
      "added_stars": 635,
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
      "author": "pocket-id",
      "repo": "pocket-id",
      "avatar": "https://github.com/pocket-id.png",
      "repo_link": "https://github.com/pocket-id/pocket-id",
      "desc": "The most user-friendly OpenID Connect Certified™ and OAuth 2.0 provider that lets users sign in to your applications with passkeys.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 397,
      "added_stars": 820,
      "builtBy": [
        {
          "username": "stonith404",
          "href": "https://github.com/stonith404",
          "avatar": "https://avatars.githubusercontent.com/u/58886915"
        },
        {
          "username": "ItalyPaleAle",
          "href": "https://github.com/ItalyPaleAle",
          "avatar": "https://avatars.githubusercontent.com/u/43508"
        },
        {
          "username": "kmendell",
          "href": "https://github.com/kmendell",
          "avatar": "https://avatars.githubusercontent.com/u/25576967"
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
      "author": "BitterSecurity",
      "repo": "Decepticon",
      "avatar": "https://github.com/BitterSecurity.png",
      "repo_link": "https://github.com/BitterSecurity/Decepticon",
      "desc": "Autonomous Hacking Agent for Red Team",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 5050,
      "added_stars": 20027,
      "builtBy": [
        {
          "username": "PurpleCHOIms",
          "href": "https://github.com/PurpleCHOIms",
          "avatar": "https://avatars.githubusercontent.com/u/31537001"
        },
        {
          "username": "NetVar1337",
          "href": "https://github.com/NetVar1337",
          "avatar": "https://avatars.githubusercontent.com/u/89574102"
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
      "forks": 2616,
      "added_stars": 8515,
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
      "forks": 11536,
      "added_stars": 6892,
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
      "forks": 837,
      "added_stars": 3743,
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
      "forks": 7862,
      "added_stars": 12086,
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
      "forks": 8037,
      "added_stars": 5373,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "4,028+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7984,
      "added_stars": 5319,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2564,
      "added_stars": 2503,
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
      "author": "Wan-Video",
      "repo": "Wan2.2",
      "avatar": "https://github.com/Wan-Video.png",
      "repo_link": "https://github.com/Wan-Video/Wan2.2",
      "desc": "Wan: Open and Advanced Large-Scale Video Generative Models",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3069,
      "added_stars": 2261,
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
      "author": "Thysrael",
      "repo": "Horizon",
      "avatar": "https://github.com/Thysrael.png",
      "repo_link": "https://github.com/Thysrael/Horizon",
      "desc": "📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2990,
      "added_stars": 7322,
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
          "username": "AdithyanandanArun",
          "href": "https://github.com/AdithyanandanArun",
          "avatar": "https://avatars.githubusercontent.com/u/224833376"
        },
        {
          "username": "arjunbattula17",
          "href": "https://github.com/arjunbattula17",
          "avatar": "https://avatars.githubusercontent.com/u/294200613"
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
      "forks": 11742,
      "added_stars": 2752,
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
      "author": "KKKKhazix",
      "repo": "khazix-skills",
      "avatar": "https://github.com/KKKKhazix.png",
      "repo_link": "https://github.com/KKKKhazix/khazix-skills",
      "desc": "数字生命卡兹克开源的 AI Skills 合集 | agent-cast（多模型协作）、leader、storage-analyzer、aihot、neat-freak、hv-analysis、khazix-writer — Claude Code, Codex & 40+ agents",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2559,
      "added_stars": 2351,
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
      "author": "0x0funky",
      "repo": "agent-sprite-forge",
      "avatar": "https://github.com/0x0funky.png",
      "repo_link": "https://github.com/0x0funky/agent-sprite-forge",
      "desc": "Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 954,
      "added_stars": 4310,
      "builtBy": [
        {
          "username": "0x0funky",
          "href": "https://github.com/0x0funky",
          "avatar": "https://avatars.githubusercontent.com/u/148287731"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "forks": 3141,
      "added_stars": 7730,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6983,
      "added_stars": 5578,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24865,
      "added_stars": 11849,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 63732,
      "added_stars": 11478,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2594,
      "added_stars": 5581,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2767,
      "added_stars": 2584,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 485,
      "added_stars": 614,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2229,
      "added_stars": 1802,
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
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 19,
      "comments": 13,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Inside Google Antigravity's Google Cloud Plugin: 17 Official Skills That Turn AI Coding Agents into Safe Cloud Engineers",
      "description": "A deep engineering breakdown of all 17 skills inside Google Antigravity's Google Cloud plugin: Starter Tier onboarding, independent Firestore rules auditing, PostgreSQL, Maps, Workspace, and Cloud Run deployment.",
      "url": "https://dev.to/gde/inside-google-antigravitys-google-cloud-plugin-17-official-skills-that-turn-ai-coding-agents-into-gpm",
      "tags": "googlecloud, firebase, ai, antigravity",
      "reactions": 16,
      "comments": 8,
      "reading_time": 9,
      "author": "robinamirbahar"
    },
    {
      "title": "AI made Internet more accessible",
      "description": "Google AI Overview has been around for a while already. Most of the users read the AI summary at the...",
      "url": "https://dev.to/gdg/ai-made-internet-more-accessible-5dcd",
      "tags": "webdev, a11y, agents, webmcp",
      "reactions": 6,
      "comments": 0,
      "reading_time": 6,
      "author": "mraceituno"
    },
    {
      "title": "I'm going on parental leave",
      "description": "I'll be offline for a couple of months starting any day now. The rest of the team will be picking up...",
      "url": "https://dev.to/ben/im-going-on-parental-leave-41kg",
      "tags": "devjournal, news, watercooler, sideprojects",
      "reactions": 209,
      "comments": 46,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "What was your win this week!?",
      "description": "👋👋👋👋 For some of you this is a holiday week, and for plenty of others it's a regular work week....",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-550e",
      "tags": "weeklyretro",
      "reactions": 76,
      "comments": 45,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Why You Still Need to Understand Angular SSR in the Age of AI Agents",
      "description": "Let’s be honest: AI agents have gotten really good at writing code. Give an agent a prompt, and it...",
      "url": "https://dev.to/gde/why-you-still-need-to-understand-angular-ssr-in-the-age-of-ai-agents-479p",
      "tags": "angular, webdev, ssr, ai",
      "reactions": 16,
      "comments": 2,
      "reading_time": 6,
      "author": "wayne_gakuo"
    },
    {
      "title": "We're Using StoreString on the Wire Here",
      "description": "Why a sandbox-safe Smalltalk-80 #storeString subset with !-delimited chunk framing beats JSON for human-readable, crash-safe agent checkpoints and wire logs.",
      "url": "https://dev.to/gde/were-using-storestring-on-the-wire-here-1051",
      "tags": "smalltalk, ai, programming, opensource",
      "reactions": 20,
      "comments": 41,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "Your WebMCP Tool List Is Empty. Is It Too Early to Look?",
      "description": "Open a palette editor. Its sliders work. Ask for the page's tools a moment later and you find two:...",
      "url": "https://dev.to/gde/your-webmcp-tool-list-is-empty-is-it-too-early-to-look-n2h",
      "tags": "webdev, javascript, ai, testing",
      "reactions": 20,
      "comments": 14,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "How Many Times Should an AI Agent Loop? Run Two Rounds and Stop",
      "description": "A research agent and a critic can go round all day. Counting facts over 60 courses with Gemma 4 E2B on a laptop CPU, the second round adds something and the third almost nothing. What to set, what it costs in time, and what to check in the result.",
      "url": "https://dev.to/gde/how-many-times-should-an-ai-agent-loop-run-two-rounds-and-stop-5bb4",
      "tags": "gemma, adk, ai, agents",
      "reactions": 24,
      "comments": 35,
      "reading_time": 7,
      "author": "xbill"
    },
    {
      "title": "My Browser Tool Accepted 0%. The Preview Stayed at 75%.",
      "description": "Set a swatch preview to 60% opacity and it changes. Set it to 1% and it changes. Set it to 0% and the...",
      "url": "https://dev.to/gde/my-browser-tool-accepted-0-the-preview-stayed-at-75-4eil",
      "tags": "javascript, webdev, testing, ai",
      "reactions": 20,
      "comments": 22,
      "reading_time": 4,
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
      "title": "HTML Cheat Sheet",
      "url": "https://syntaxsimplified.com/cheatsheet/HTML/hypertext_markup_language.html",
      "score": 2,
      "comments": 0,
      "tags": [
        "web"
      ],
      "id": "jqfali"
    },
    {
      "title": "The recovery of the Morris Worm's original source code, after 38 years",
      "url": "https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm",
      "score": 7,
      "comments": 1,
      "tags": [
        "historical",
        "networking",
        "security"
      ],
      "id": "gjg1w9"
    },
    {
      "title": "Using Merkle trees as a final line of defense (and a challenge!)",
      "url": "https://blog.magnolia-ca.eu/signer/",
      "score": 5,
      "comments": 0,
      "tags": [
        "merkle-trees",
        "security"
      ],
      "id": "qr10vj"
    },
    {
      "title": "Effective ML Revisited (2011)",
      "url": "https://blog.janestreet.com/effective-ml-revisited/",
      "score": 1,
      "comments": 0,
      "tags": [
        "ml"
      ],
      "id": "rpiohy"
    },
    {
      "title": "Linux man-pages are no longer maintained due to lack of funding",
      "url": "https://lwn.net/ml/all/ay2sbs7hA4yy04_x%40devuan/",
      "score": 46,
      "comments": 7,
      "tags": [
        "linux"
      ],
      "id": "my0gqz"
    },
    {
      "title": "ReFlex: Verifying Real-World Distributed Systems in Rust through Refinement",
      "url": "https://arxiv.org/abs/2612.17672",
      "score": 3,
      "comments": 0,
      "tags": [
        "distributed",
        "formalmethods",
        "rust"
      ],
      "id": "046wo4"
    },
    {
      "title": "From Sequential to Parallel Maximum Subarray Sum 2: Electric Boogaloo",
      "url": "https://liljedue.dk/blog/maximum-subarray-sum-2/",
      "score": 4,
      "comments": 0,
      "tags": [
        "programming"
      ],
      "id": "ispedv"
    },
    {
      "title": "SQLite with synchronous=NORMAL, without losing data",
      "url": "https://obeli.sk/blog/group-fsync/",
      "score": -3,
      "comments": 2,
      "tags": [
        "databases"
      ],
      "id": "lr4qz1"
    },
    {
      "title": "Why you can't just run a newer OS on your phone (or: Device trees considered harmful)",
      "url": "https://sporks.space/2026/12/28/why-you-cant-just-run-a-newer-os-on-your-phone-or-device-trees-considered-harmful/",
      "score": 39,
      "comments": 9,
      "tags": [
        "hardware",
        "osdev"
      ],
      "id": "fltubv"
    },
    {
      "title": "40c3 lobste.rs meetup",
      "url": "https://events.ccc.de/congress/2026/hub/en/event/lobsters-meetup/",
      "score": 31,
      "comments": 0,
      "tags": [
        "event"
      ],
      "id": "m9biid"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "matthieu_bl",
      "descendants": 229,
      "id": 51097445,
      "kids": [
        51098049,
        51099370,
        51098979,
        51097960,
        51098545,
        51098324,
        51099754,
        51098111,
        51098127,
        51098160,
        51098585,
        51098555,
        51099012,
        51097832,
        51098527,
        51098020,
        51099170,
        51099346,
        51098100,
        51099103,
        51099021,
        51097983,
        51098997,
        51097988,
        51099389,
        51098393,
        51097812,
        51098043,
        51099090,
        51099044,
        51097959,
        51099695,
        51097991,
        51099093,
        51097978,
        51097923,
        51097896,
        51099822,
        51099659,
        51099752,
        51099744,
        51097802,
        51097810,
        51098162,
        51099729,
        51097901,
        51099489,
        51099101,
        51099684,
        51097971,
        51099136,
        51099602,
        51099527,
        51098597,
        51099072,
        51098035,
        51099062,
        51099583,
        51098727,
        51097966,
        51098191,
        51099284,
        51098040,
        51098061,
        51097934,
        51098184,
        51098090,
        51099070,
        51099657,
        51097851,
        51098716,
        51098374,
        51097912,
        51099094,
        51099087,
        51099026,
        51099001,
        51099449,
        51098280,
        51098530,
        51098451,
        51097967,
        51097772,
        51098706,
        51098645,
        51098594,
        51098084,
        51098011
      ],
      "score": 334,
      "time": 1798507133,
      "title": "Removing a fraud prevention test from Claude",
      "type": "story",
      "url": "https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude"
    },
    {
      "by": "frostbyte64",
      "descendants": 4,
      "id": 51099356,
      "kids": [
        51099586,
        51099686,
        51099515,
        51099750,
        51099723,
        51099705
      ],
      "score": 32,
      "time": 1798522092,
      "title": "rm -rf /usr (2011)",
      "type": "story",
      "url": "https://github.com/MrMEEE/bumblebee-Old-and-abbandoned/issues/123"
    },
    {
      "by": "jaypatelani",
      "descendants": 13,
      "id": 51071582,
      "kids": [
        51099568,
        51099534,
        51099251,
        51099342,
        51099431,
        51099396
      ],
      "score": 45,
      "time": 1798358550,
      "title": "NetBSD: The operating system that refuses to retire",
      "type": "story",
      "url": "https://yespress.io/netbsd"
    },
    {
      "by": "jxmorris12",
      "descendants": 61,
      "id": 51097400,
      "kids": [
        51099823,
        51098871,
        51098838,
        51099112,
        51098870,
        51098828,
        51098360,
        51098578,
        51099530,
        51099425,
        51098484,
        51098232,
        51098470,
        51099278,
        51099167,
        51097973,
        51098322,
        51098247,
        51098770,
        51098842,
        51098456,
        51098511,
        51099042,
        51098750,
        51098336
      ],
      "score": 142,
      "time": 1798506830,
      "title": "Humane",
      "type": "story",
      "url": "https://www.yanirnulman.com/humane"
    },
    {
      "by": "_doctor_love",
      "descendants": 132,
      "id": 51090336,
      "kids": [
        51091623,
        51095551,
        51091319,
        51090743,
        51093426,
        51099416,
        51090492,
        51090835,
        51098570,
        51098844,
        51091423,
        51091575,
        51098762,
        51092947,
        51091970,
        51091236,
        51092070,
        51098860,
        51091189,
        51098618,
        51092159,
        51093771,
        51090783,
        51099254,
        51098584,
        51098198,
        51094271,
        51091176,
        51091042,
        51091315,
        51091322,
        51099262,
        51097839,
        51091489,
        51094363,
        51094594,
        51095102,
        51092934,
        51098751,
        51090640,
        51092695,
        51091824,
        51092269,
        51091282,
        51091396,
        51090924
      ],
      "score": 764,
      "time": 1798476769,
      "title": "Claymation with Three.js",
      "type": "story",
      "url": "https://github.com/fournarin/claymation"
    },
    {
      "by": "mmh0000",
      "descendants": 53,
      "id": 51097527,
      "kids": [
        51098994,
        51099371,
        51099118,
        51098732,
        51099091,
        51098335,
        51098486,
        51098583,
        51098670,
        51098865,
        51098315,
        51098512
      ],
      "score": 103,
      "time": 1798507804,
      "title": "OpenRouter for Uncensored Models",
      "type": "story",
      "url": "https://openuncensored.com"
    },
    {
      "by": "airhangerf15",
      "descendants": 233,
      "id": 51093131,
      "kids": [
        51094456,
        51099393,
        51094810,
        51095520,
        51099319,
        51096661,
        51095405,
        51096966,
        51098691,
        51095169,
        51096435,
        51096320,
        51095840,
        51093291,
        51095387,
        51096305,
        51096182,
        51093528,
        51097203,
        51099521,
        51095877,
        51097575,
        51095345,
        51094376,
        51094692,
        51095736,
        51096679,
        51095901,
        51095424,
        51095215,
        51096427
      ],
      "score": 460,
      "time": 1798487519,
      "title": "The Mind of a DeepSeek Engineer",
      "type": "story",
      "url": "https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer"
    },
    {
      "by": "ChrisArchitect",
      "descendants": 120,
      "id": 51092981,
      "kids": [
        51093192,
        51099813,
        51095012,
        51097039,
        51095756,
        51094787,
        51094254,
        51097285,
        51095537,
        51098523,
        51095775,
        51093145,
        51094142,
        51099483,
        51094610,
        51093887,
        51095887,
        51098248,
        51093654,
        51094740,
        51094631,
        51093325,
        51097844,
        51099019,
        51096820,
        51096984,
        51096942,
        51093971,
        51096456,
        51096897,
        51093398
      ],
      "score": 393,
      "time": 1798486772,
      "title": "What will enter the public domain in 2027?",
      "type": "story",
      "url": "https://publicdomainreview.org/features/entering-the-public-domain/2027/"
    },
    {
      "by": "geerlingguy",
      "descendants": 137,
      "id": 51090466,
      "kids": [
        51091210,
        51091732,
        51099812,
        51093045,
        51092100,
        51091163,
        51095909,
        51092657,
        51097434,
        51092856,
        51093615,
        51097100,
        51096513,
        51095536,
        51094756,
        51098677,
        51099740,
        51098826,
        51091720,
        51098207,
        51092903,
        51095739,
        51092233,
        51092827,
        51098801,
        51098129,
        51097054,
        51092962,
        51093518,
        51094489,
        51091726,
        51098102,
        51093381,
        51091871,
        51097388,
        51092673
      ],
      "score": 523,
      "time": 1798477254,
      "title": "Major breach of Ansible's official registry",
      "type": "story",
      "url": "https://lava.security/blog/ansible-galaxy-compromise"
    },
    {
      "by": "WaluigiBSOD",
      "descendants": 34,
      "id": 51095312,
      "kids": [
        51098118,
        51096981,
        51097223,
        51096750,
        51099068,
        51096799,
        51098337,
        51097803,
        51098058,
        51096755,
        51096208,
        51096253,
        51098138
      ],
      "score": 179,
      "time": 1798496002,
      "title": "The recovery of the Morris Worm's original source code, after 38 years",
      "type": "story",
      "url": "https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm"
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
      "title": "DEV.to feels human, while LinkedIn feels like a robot town.",
      "description": "Yet, I am pretty sure DEV.to has far more bots (at least, you come across bots more often).  I was...",
      "url": "https://dev.to/thethirdcup/devto-feels-human-while-linkedin-feels-like-a-robot-town-2675",
      "tags": "discuss, career, networking, writing",
      "reactions": 118,
      "comments": 113,
      "reading_time": 2,
      "author": "effessdev"
    },
    {
      "title": "The Third Cup: Uneventful Days",
      "description": "Christmas was over. One of the paper snowflakes on the glass by the door had started to peel. I...",
      "url": "https://dev.to/thethirdcup/the-third-cup-uneventful-days-4fac",
      "tags": "discuss, career, testing, programming",
      "reactions": 72,
      "comments": 29,
      "reading_time": 6,
      "author": "xulingfeng"
    },
    {
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 19,
      "comments": 13,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "5 ways to get ready for a developer job hunt (before you need one)",
      "description": "The worst day to update your resume is the day you need it. You open a file from three years ago, and...",
      "url": "https://dev.to/james_anderson_h/5-ways-to-get-ready-for-a-developer-job-hunt-before-you-need-one-2h8h",
      "tags": "career, webdev, productivity, ai",
      "reactions": 1,
      "comments": 0,
      "reading_time": 3,
      "author": "james_anderson_h"
    },
    {
      "title": "5 ways to take care of your back at a desk job (without buying a new chair)",
      "description": "You sit down to fix one small bug. Three hours later the bug is still there, your shoulders are up...",
      "url": "https://dev.to/james_anderson_h/5-ways-to-take-care-of-your-back-at-a-desk-job-without-buying-a-new-chair-530n",
      "tags": "career, productivity, discuss, webdev",
      "reactions": 1,
      "comments": 0,
      "reading_time": 3,
      "author": "james_anderson_h"
    },
    {
      "title": "The job advert is the only spec nobody reviews",
      "description": "I have spent 17 years in recruitment, with more than 360 companies and clients in 36 countries. In...",
      "url": "https://dev.to/osamaqotb/the-job-advert-is-the-only-spec-nobody-reviews-3di3",
      "tags": "hiring, career, management, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "osamaqotb"
    },
    {
      "title": "The Middle Management Resistance: Why EMs Are Quietly Sabotaging AI Adoption",
      "description": "The Middle Management Resistance: Why EMs Are Quietly Sabotaging AI Adoption    TLDR: Nobody...",
      "url": "https://dev.to/debashish_ghosal/the-middle-management-resistance-why-ems-are-quietly-sabotaging-ai-adoption-kif",
      "tags": "discuss, ai, career, leadership",
      "reactions": 13,
      "comments": 0,
      "reading_time": 5,
      "author": "debashish_ghosal"
    },
    {
      "title": "Rippling AI-Assisted Coding Interview: How to Handle Future-Dated and Back-Dated Employee Changes",
      "description": "An interviewer asks you to update an employee's salary. That's a one-line change until the raise...",
      "url": "https://dev.to/sahil_30/rippling-ai-assisted-coding-interview-how-to-handle-future-dated-and-back-dated-employee-changes-1cg",
      "tags": "interview, career, python, programming",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "sahil_30"
    },
    {
      "title": "Avadhesh Singh: three wins in 2026 and what they taught me as a student founder",
      "description": "I’m Avadhesh Singh, a B.Tech Computer Science student at JIET Jodhpur and founder of Oracticle. 2026...",
      "url": "https://dev.to/avadhesh_singh/avadhesh-singh-three-wins-in-2026-and-what-they-taught-me-as-a-student-founder-33n",
      "tags": "career, startup, hackathon, buildinpublic",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "avadhesh_singh"
    },
    {
      "title": "A Developer's Mock Interview Rubric: Score the Answer, Not Just the Code",
      "description": "Many developers practice interviews by collecting questions, answering them once, and moving on. That...",
      "url": "https://dev.to/muhammadjunaid/a-developers-mock-interview-rubric-score-the-answer-not-just-the-code-2k9j",
      "tags": "ai, career, interview",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "muhammadjunaid"
    }
  ]
}
```

