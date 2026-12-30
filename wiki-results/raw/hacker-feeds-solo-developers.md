# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-30 06:25:26 UTC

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
      "forks": 1020,
      "added_stars": 5743,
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
      "author": "anthropics",
      "repo": "sandbox-runtime",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/sandbox-runtime",
      "desc": "A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 782,
      "added_stars": 1075,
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
      "author": "openhackai",
      "repo": "OpenHack",
      "avatar": "https://github.com/openhackai.png",
      "repo_link": "https://github.com/openhackai/OpenHack",
      "desc": "The #1 Open Source Pentest Harness",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 989,
      "added_stars": 1899,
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
      "author": "anhao",
      "repo": "ai-pose-gallery-zh",
      "avatar": "https://github.com/anhao.png",
      "repo_link": "https://github.com/anhao/ai-pose-gallery-zh",
      "desc": "Open-source AI Character Reference Workbench & ComfyUI Plugin — 4-in-1 gallery with 1,000 Original Character Sheets (3-view + outfit breakdown), Pose (Depth), Costume & Portrait + GPT Image, Gemini, Qwen, Doubao, PixAI & ComfyUI Studio (中文 / EN / ไทย)",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3358,
      "added_stars": 2195,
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
      "author": "immich-app",
      "repo": "immich",
      "avatar": "https://github.com/immich-app.png",
      "repo_link": "https://github.com/immich-app/immich",
      "desc": "High performance self-hosted photo and video management solution.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8139,
      "added_stars": 1230,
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
      "author": "earendil-works",
      "repo": "pi",
      "avatar": "https://github.com/earendil-works.png",
      "repo_link": "https://github.com/earendil-works/pi",
      "desc": "AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 17022,
      "added_stars": 2224,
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
      "author": "anthropics",
      "repo": "claude-code-action",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-code-action",
      "desc": "",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2449,
      "added_stars": 913,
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
      "author": "ant-design",
      "repo": "ant-design",
      "avatar": "https://github.com/ant-design.png",
      "repo_link": "https://github.com/ant-design/ant-design",
      "desc": "An enterprise-class UI design language and React UI library",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 54651,
      "added_stars": 141,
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
      "author": "awslabs",
      "repo": "aidlc-workflows",
      "avatar": "https://github.com/awslabs.png",
      "repo_link": "https://github.com/awslabs/aidlc-workflows",
      "desc": "AI-Driven Life Cycle (AI-DLC) adaptive workflow steering rules for AI coding agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1323,
      "added_stars": 889,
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
      "author": "pixijs",
      "repo": "pixijs",
      "avatar": "https://github.com/pixijs.png",
      "repo_link": "https://github.com/pixijs/pixijs",
      "desc": "The HTML5 Creation Engine: Create beautiful games, apps and interactive digital content with the fastest WebGPU/WebGL engine.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5296,
      "added_stars": 147,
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
      "author": "solidjs",
      "repo": "solid",
      "avatar": "https://github.com/solidjs.png",
      "repo_link": "https://github.com/solidjs/solid",
      "desc": "A declarative, efficient, and flexible JavaScript library for building user interfaces.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1278,
      "added_stars": 148,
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
      "forks": 3394,
      "added_stars": 412,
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
      "author": "nestjs",
      "repo": "nest",
      "avatar": "https://github.com/nestjs.png",
      "repo_link": "https://github.com/nestjs/nest",
      "desc": "A progressive TypeScript framework for Node.js backends: from a small API in one file to efficient, scalable, enterprise-grade systems 🚀",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8623,
      "added_stars": 221,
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
      "author": "jitsi",
      "repo": "jitsi-meet",
      "avatar": "https://github.com/jitsi.png",
      "repo_link": "https://github.com/jitsi/jitsi-meet",
      "desc": "Jitsi Meet - Secure, Simple and Scalable Video Conferences that you use as a standalone app or embed in your web application.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8250,
      "added_stars": 56,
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
      "author": "Ikaleio",
      "repo": "dubias",
      "avatar": "https://github.com/Ikaleio.png",
      "repo_link": "https://github.com/Ikaleio/dubias",
      "desc": "Model fingerprint detection with a shared Web and Bun CLI reference bank",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 242,
      "added_stars": 2001,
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
      "author": "ionic-team",
      "repo": "ionic-framework",
      "avatar": "https://github.com/ionic-team.png",
      "repo_link": "https://github.com/ionic-team/ionic-framework",
      "desc": "A powerful cross-platform UI toolkit for building native-quality iOS, Android, and Progressive Web Apps with HTML, CSS, and JavaScript.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 13300,
      "added_stars": 43,
      "builtBy": [
        {
          "username": "brandyscarney",
          "href": "https://github.com/brandyscarney",
          "avatar": "https://avatars.githubusercontent.com/u/6577830"
        },
        {
          "username": "liamdebeasi",
          "href": "https://github.com/liamdebeasi",
          "avatar": "https://avatars.githubusercontent.com/u/2721089"
        },
        {
          "username": "adamdbradley",
          "href": "https://github.com/adamdbradley",
          "avatar": "https://avatars.githubusercontent.com/u/452425"
        },
        {
          "username": "manucorporat",
          "href": "https://github.com/manucorporat",
          "avatar": "https://avatars.githubusercontent.com/u/127379"
        },
        {
          "username": "Ionitron",
          "href": "https://github.com/Ionitron",
          "avatar": "https://avatars.githubusercontent.com/u/6591344"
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
      "forks": 1485,
      "added_stars": 1025,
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
    },
    {
      "author": "chakra-ui",
      "repo": "chakra-ui",
      "avatar": "https://github.com/chakra-ui.png",
      "repo_link": "https://github.com/chakra-ui/chakra-ui",
      "desc": "Chakra UI is a component system for building SaaS products with speed ⚡️",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3682,
      "added_stars": 27,
      "builtBy": [
        {
          "username": "segunadebayo",
          "href": "https://github.com/segunadebayo",
          "avatar": "https://avatars.githubusercontent.com/u/6916170"
        },
        {
          "username": "with-heart",
          "href": "https://github.com/with-heart",
          "avatar": "https://avatars.githubusercontent.com/u/1954752"
        },
        {
          "username": "TimKolberger",
          "href": "https://github.com/TimKolberger",
          "avatar": "https://avatars.githubusercontent.com/u/16899513"
        },
        {
          "username": "ljosberinn",
          "href": "https://github.com/ljosberinn",
          "avatar": "https://avatars.githubusercontent.com/u/29307652"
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
      "forks": 14640,
      "added_stars": 18635,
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
      "forks": 1669,
      "added_stars": 166,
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
      "author": "nocodb",
      "repo": "nocodb",
      "avatar": "https://github.com/nocodb.png",
      "repo_link": "https://github.com/nocodb/nocodb",
      "desc": "🔥 🔥 🔥 A Free & Self-hostable Airtable Alternative",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5190,
      "added_stars": 84,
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
      "forks": 21040,
      "added_stars": 32580,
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
      "author": "traefik",
      "repo": "traefik",
      "avatar": "https://github.com/traefik.png",
      "repo_link": "https://github.com/traefik/traefik",
      "desc": "The Cloud Native Application Proxy",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6446,
      "added_stars": 733,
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
      "forks": 13921,
      "added_stars": 6567,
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
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3797,
      "added_stars": 2463,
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
      "forks": 2229,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15137,
      "added_stars": 795,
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
      "forks": 8190,
      "added_stars": 4127,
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
      "forks": 5731,
      "added_stars": 1676,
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
      "forks": 2848,
      "added_stars": 439,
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
      "author": "RuoJi6",
      "repo": "ARTEX",
      "avatar": "https://github.com/RuoJi6.png",
      "repo_link": "https://github.com/RuoJi6/ARTEX",
      "desc": "Autumn-27/ARTEX 原始仓库开发者，现继续维护开源版本。Original repo developer of Autumn-27/ARTEX, now continuing the open-source version.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2638,
      "added_stars": 1834,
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
      "author": "rancher",
      "repo": "rancher",
      "avatar": "https://github.com/rancher.png",
      "repo_link": "https://github.com/rancher/rancher",
      "desc": "Complete container management platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3271,
      "added_stars": 476,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1150,
      "added_stars": 1701,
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
      "author": "rclone",
      "repo": "rclone",
      "avatar": "https://github.com/rclone.png",
      "repo_link": "https://github.com/rclone/rclone",
      "desc": "\"rsync for cloud storage\" - Google Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Wasabi, Google Cloud Storage, Azure Blob, Azure Files, Yandex Files",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5975,
      "added_stars": 858,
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
      "author": "GopeedLab",
      "repo": "gopeed",
      "avatar": "https://github.com/GopeedLab.png",
      "repo_link": "https://github.com/GopeedLab/gopeed",
      "desc": "A fast, modern download manager for HTTP, BitTorrent, Magnet, HlS(m3u8), FTP and ed2k. Cross-platform, built with Golang and Flutter.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2010,
      "added_stars": 2621,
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
      "author": "istio",
      "repo": "istio",
      "avatar": "https://github.com/istio.png",
      "repo_link": "https://github.com/istio/istio",
      "desc": "Connect, secure, control, and observe services.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8523,
      "added_stars": 155,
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
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2703,
      "added_stars": 1402,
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
      "author": "restic",
      "repo": "restic",
      "avatar": "https://github.com/restic.png",
      "repo_link": "https://github.com/restic/restic",
      "desc": "Fast, secure, efficient backup program",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2083,
      "added_stars": 950,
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
      "added_stars": 680,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 20012,
      "added_stars": 4139,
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
      "author": "infiniflow",
      "repo": "ragflow",
      "avatar": "https://github.com/infiniflow.png",
      "repo_link": "https://github.com/infiniflow/ragflow",
      "desc": "RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 11875,
      "added_stars": 1815,
      "builtBy": [
        {
          "username": "cike8899",
          "href": "https://github.com/cike8899",
          "avatar": "https://avatars.githubusercontent.com/u/8089971"
        },
        {
          "username": "KevinHuSh",
          "href": "https://github.com/KevinHuSh",
          "avatar": "https://avatars.githubusercontent.com/u/12318111"
        },
        {
          "username": "JinHai-CN",
          "href": "https://github.com/JinHai-CN",
          "avatar": "https://avatars.githubusercontent.com/u/33142505"
        },
        {
          "username": "chanx88",
          "href": "https://github.com/chanx88",
          "avatar": "https://avatars.githubusercontent.com/u/20180003"
        },
        {
          "username": "wangq8",
          "href": "https://github.com/wangq8",
          "avatar": "https://avatars.githubusercontent.com/u/15903574"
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
      "added_stars": 905,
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
      "author": "fluxcd",
      "repo": "flux2",
      "avatar": "https://github.com/fluxcd.png",
      "repo_link": "https://github.com/fluxcd/flux2",
      "desc": "Open and extensible continuous delivery solution for Kubernetes. Powered by GitOps Toolkit.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 861,
      "added_stars": 362,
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
      "author": "gohugoio",
      "repo": "hugo",
      "avatar": "https://github.com/gohugoio.png",
      "repo_link": "https://github.com/gohugoio/hugo",
      "desc": "The world’s fastest framework for building websites.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8497,
      "added_stars": 634,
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
      "author": "prometheus",
      "repo": "prometheus",
      "avatar": "https://github.com/prometheus.png",
      "repo_link": "https://github.com/prometheus/prometheus",
      "desc": "The Prometheus monitoring system and time series database.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 11235,
      "added_stars": 1032,
      "builtBy": [
        {
          "username": "fabxc",
          "href": "https://github.com/fabxc",
          "avatar": "https://avatars.githubusercontent.com/u/4948210"
        },
        {
          "username": "juliusv",
          "href": "https://github.com/juliusv",
          "avatar": "https://avatars.githubusercontent.com/u/538008"
        },
        {
          "username": "beorn7",
          "href": "https://github.com/beorn7",
          "avatar": "https://avatars.githubusercontent.com/u/5609886"
        },
        {
          "username": "bboreham",
          "href": "https://github.com/bboreham",
          "avatar": "https://avatars.githubusercontent.com/u/8125524"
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
      "forks": 5424,
      "added_stars": 22629,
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
      "forks": 2630,
      "added_stars": 8715,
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
      "forks": 845,
      "added_stars": 3807,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11608,
      "added_stars": 6697,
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
      "author": "Thysrael",
      "repo": "Horizon",
      "avatar": "https://github.com/Thysrael.png",
      "repo_link": "https://github.com/Thysrael/Horizon",
      "desc": "📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3109,
      "added_stars": 8209,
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
      "author": "EL4CTEO",
      "repo": "blender-skills",
      "avatar": "https://github.com/EL4CTEO.png",
      "repo_link": "https://github.com/EL4CTEO/blender-skills",
      "desc": "Professional Blender 5.3 workflows as Agent Skills for Claude Code, Codex, Gemini CLI, Copilot and Cursor: modeling, UVs, PBR, baking, rigging, animation, export and QA.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 710,
      "added_stars": 5077,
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
          "username": "tannn86",
          "href": "https://github.com/tannn86",
          "avatar": "https://avatars.githubusercontent.com/u/164230068"
        },
        {
          "username": "GamerDubz",
          "href": "https://github.com/GamerDubz",
          "avatar": "https://avatars.githubusercontent.com/u/105694977"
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
      "forks": 3091,
      "added_stars": 2449,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8059,
      "added_stars": 5468,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7894,
      "added_stars": 11848,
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
      "author": "0x0funky",
      "repo": "agent-sprite-forge",
      "avatar": "https://github.com/0x0funky.png",
      "repo_link": "https://github.com/0x0funky/agent-sprite-forge",
      "desc": "Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1108,
      "added_stars": 6077,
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
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "AUMANSH",
          "href": "https://github.com/AUMANSH",
          "avatar": "https://avatars.githubusercontent.com/u/111489906"
        },
        {
          "username": "KaustubhRai-89",
          "href": "https://github.com/KaustubhRai-89",
          "avatar": "https://avatars.githubusercontent.com/u/141454284"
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
      "forks": 18205,
      "added_stars": 20433,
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
          "username": "ryrk1020",
          "href": "https://github.com/ryrk1020",
          "avatar": "https://avatars.githubusercontent.com/u/99131573"
        }
      ]
    },
    {
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "4,039+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8019,
      "added_stars": 5532,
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
      "forks": 2576,
      "added_stars": 2562,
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
      "author": "commaai",
      "repo": "openpilot",
      "avatar": "https://github.com/commaai.png",
      "repo_link": "https://github.com/commaai/openpilot",
      "desc": "openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11748,
      "added_stars": 2789,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6999,
      "added_stars": 5712,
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
      "forks": 24911,
      "added_stars": 11869,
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
      "forks": 63861,
      "added_stars": 11647,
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
          "username": "c2h5oh",
          "href": "https://github.com/c2h5oh",
          "avatar": "https://avatars.githubusercontent.com/u/446070"
        },
        {
          "username": "OutThisLife",
          "href": "https://github.com/OutThisLife",
          "avatar": "https://avatars.githubusercontent.com/u/770929"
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
      "forks": 2619,
      "added_stars": 5642,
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
      "forks": 2774,
      "added_stars": 2585,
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
      "forks": 484,
      "added_stars": 618,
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
      "author": "MervinPraison",
      "repo": "PraisonAI",
      "avatar": "https://github.com/MervinPraison.png",
      "repo_link": "https://github.com/MervinPraison/PraisonAI",
      "desc": "Open-source Python framework for AI agent teams. Run them in Telegram, Discord, Slack or WhatsApp, on a schedule with spend caps, or fully offline on your own computer.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1778,
      "added_stars": 922,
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
      "forks": 3161,
      "added_stars": 7311,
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
          "username": "SadeeshaJayaweera",
          "href": "https://github.com/SadeeshaJayaweera",
          "avatar": "https://avatars.githubusercontent.com/u/132116738"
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
      "reactions": 38,
      "comments": 29,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "An Open-Source Rust GPU Driver in Early Alpha Runs Gemma 4 Within 5% of NVIDIA's",
      "description": "nvdriver is an MIT-licensed Rust kernel driver for NVIDIA GPUs. In early alpha it serves Gemma 4 E2B on a 4 GB laptop GPU at 96% of the speed of NVIDIA's production driver.",
      "url": "https://dev.to/gde/an-open-source-rust-gpu-driver-in-early-alpha-runs-gemma-4-within-5-of-nvidias-2e74",
      "tags": "gemma, nvidia, rust, llamacpp",
      "reactions": 14,
      "comments": 7,
      "reading_time": 6,
      "author": "xbill"
    },
    {
      "title": "Why Does MLflow Return Empty Spans? A TypeScript Reproduction",
      "description": "Five traces came back from MLflow. Every one had a request ID. Every one also had an empty data.spans...",
      "url": "https://dev.to/gde/why-does-mlflow-return-empty-spans-a-typescript-reproduction-32mj",
      "tags": "typescript, mlflow, debugging, webdev",
      "reactions": 13,
      "comments": 2,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "I Evolved Prompts on Google Cloud, and a Single Reflection Did Just as Well",
      "description": "I spent about $60 testing evolutionary algorithms on Gemini prompts (in both English and Portuguese)....",
      "url": "https://dev.to/gde/i-evolved-prompts-on-google-cloud-and-a-single-reflection-did-just-as-well-3mb5",
      "tags": "ai, googlecloud, gemini, tutorial",
      "reactions": 27,
      "comments": 19,
      "reading_time": 11,
      "author": "marcelinoicaro"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-2h45",
      "tags": "top7, discuss",
      "reactions": 56,
      "comments": 11,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Hands-Free Voice Commands & Live NPC Chat in a 3D Browser RPG with Local WebAI (Gemma 4 WebGPU)",
      "description": "Note What you'll learn: How to build Hands-Free Voice Commands and Live In-Character NPC Chat using...",
      "url": "https://dev.to/gde/hands-free-voice-commands-live-npc-chat-in-a-3d-browser-rpg-with-local-webai-gemma-4-webgpu-4eij",
      "tags": "gemma, webgpu, ai, javascript",
      "reactions": 12,
      "comments": 1,
      "reading_time": 16,
      "author": "cyruswong"
    },
    {
      "title": "From AWS to Google Cloud: How MCP and Agentic AI Can Transform Cloud Migration",
      "description": "Cloud migration is no longer just about moving virtual machines, databases, storage, and...",
      "url": "https://dev.to/gde/from-aws-to-google-cloud-how-mcp-and-agentic-ai-can-transform-cloud-migration-4mjc",
      "tags": "cloud, googlecloud, ai, aiops",
      "reactions": 16,
      "comments": 1,
      "reading_time": 7,
      "author": "saurabhmi"
    },
    {
      "title": "Ditch cAdvisor & node_exporter: OpenTelemetry, Container Network Analysis & Resident SSH TUI in Dockeretior v1.6",
      "description": "Replace cAdvisor and node_exporter with one static Go binary: headless OpenTelemetry/Prometheus metrics on :8080, pure-Go /proc container network analysis, transparent SSH overlay, and built-in Notepad.",
      "url": "https://dev.to/gde/ditch-cadvisor-nodeexporter-opentelemetry-container-network-analysis-resident-ssh-tui-in-3h38",
      "tags": "docker, opentelemetry, prometheus, builtwithantigravity",
      "reactions": 15,
      "comments": 1,
      "reading_time": 7,
      "author": "marioezquerro"
    },
    {
      "title": "I'm going on parental leave",
      "description": "I'll be offline for a couple of months starting any day now. The rest of the team will be picking up...",
      "url": "https://dev.to/ben/im-going-on-parental-leave-41kg",
      "tags": "devjournal, news, watercooler, sideprojects",
      "reactions": 211,
      "comments": 46,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "AI made Internet more accessible",
      "description": "Google AI Overview has been around for a while already. Most of the users read the AI summary at the...",
      "url": "https://dev.to/gdg/ai-made-internet-more-accessible-5dcd",
      "tags": "webdev, a11y, agents, webmcp",
      "reactions": 8,
      "comments": 5,
      "reading_time": 6,
      "author": "mraceituno"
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
      "title": "What are Capability-Based Systems? (2016)",
      "url": "https://www2.seas.gwu.edu/~parmer/posts/2016-10-31-capability-based-systems.html",
      "score": 1,
      "comments": 0,
      "tags": [
        "compsci",
        "osdev"
      ],
      "id": "y741d8"
    },
    {
      "title": "Picotron v0.3.0 e released",
      "url": "https://www.lexaloffle.com/dl/docs/picotron_changelog.txt",
      "score": 1,
      "comments": 0,
      "tags": [
        "lua",
        "release"
      ],
      "id": "775oww"
    },
    {
      "title": "String operations are evil (2025)",
      "url": "https://boppreh.com/strings",
      "score": 4,
      "comments": 1,
      "tags": [
        "programming"
      ],
      "id": "jyoe2x"
    },
    {
      "title": "Multimedia patents: Dolby Audio. AC-3, E-AC-3, MLP and TrueHD",
      "url": "https://jbkempf.com/blog/2026/multimedia-patents-dolby/",
      "score": 1,
      "comments": 0,
      "tags": [
        "historical",
        "law"
      ],
      "id": "n6ozqc"
    },
    {
      "title": "File descriptors with strings attached",
      "url": "https://lwn.net/SubscriberLink/1114754/fc455c25ce466a37/",
      "score": 5,
      "comments": 0,
      "tags": [
        "programming",
        "security",
        "unix"
      ],
      "id": "e7iwsj"
    },
    {
      "title": "Latch",
      "url": "https://latch.starlightnet.work/",
      "score": 3,
      "comments": 0,
      "tags": [
        "web"
      ],
      "id": "m1g6ps"
    },
    {
      "title": "I'm Leaving GitHub, Personally",
      "url": "https://matthewsanabria.com/posts/leaving-github-personally/",
      "score": 6,
      "comments": 1,
      "tags": [
        "vcs"
      ],
      "id": "yyyevd"
    },
    {
      "title": "One Year of Contributing to C3",
      "url": "https://manulinares.github.io/blog/a-year-of-c3/",
      "score": 1,
      "comments": 0,
      "tags": [
        "programming"
      ],
      "id": "zunzoe"
    },
    {
      "title": "Honeycomb Incident – Nov 25, 2026",
      "url": "https://surfingcomplexity.blog/2026/12/27/honeycomb-incident-nov-25-2026/",
      "score": 1,
      "comments": 0,
      "tags": [
        "go"
      ],
      "id": "z0ros3"
    },
    {
      "title": "Modem Citizens: Unleashing Qualcomm's Hidden RF Capabilities",
      "url": "https://media.ccc.de/v/40c3-3915-modem-citizens-unleashing-qualcomm-s-hidden-rf-capabilities",
      "score": 4,
      "comments": 1,
      "tags": [
        "hardware",
        "reversing",
        "video"
      ],
      "id": "ybhsup"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "MrFinch",
      "descendants": 394,
      "id": 51109070,
      "kids": [
        51109974,
        51110447,
        51109728,
        51110078,
        51115141,
        51110688,
        51112812,
        51114310,
        51109638,
        51114966,
        51114216,
        51111929,
        51112473,
        51111679,
        51112730,
        51110982,
        51110660,
        51110528,
        51114911,
        51113169,
        51110964,
        51111114,
        51112429,
        51113560,
        51109631,
        51109723,
        51109847,
        51114423,
        51110150,
        51114556,
        51110613,
        51113704,
        51109975,
        51110813,
        51109794,
        51110921,
        51114279,
        51111489,
        51110761,
        51111453,
        51113861,
        51112443,
        51112217,
        51111573,
        51110715,
        51111065,
        51110186,
        51109585
      ],
      "score": 961,
      "time": 1798574490,
      "title": "A 26-year-old glibc bug that gives you root without a password",
      "type": "story",
      "url": "https://wakefield.co/research/glibc-local-privilege-escalation"
    },
    {
      "by": "ex-aws-dude",
      "descendants": 337,
      "id": 51109767,
      "kids": [
        51111328,
        51111717,
        51110135,
        51110620,
        51115066,
        51110783,
        51110231,
        51114974,
        51114521,
        51111964,
        51110960,
        51115034,
        51115065,
        51110736,
        51110990,
        51110852,
        51112263,
        51110630,
        51115053,
        51111384,
        51112397,
        51111030,
        51110805,
        51110763,
        51110743,
        51114482,
        51112204,
        51112213,
        51114286,
        51110711,
        51114382,
        51111696,
        51111981,
        51113895,
        51111432,
        51112414,
        51111650,
        51114659,
        51112488,
        51112765,
        51112524,
        51113587,
        51112861,
        51111322,
        51110978,
        51114050,
        51112756,
        51112906,
        51110820,
        51112099,
        51110981,
        51114453,
        51111839,
        51111623,
        51114540,
        51111027,
        51111958,
        51114252,
        51110821,
        51114676,
        51114214,
        51114164,
        51114431,
        51114800,
        51113484,
        51110261,
        51114182,
        51113638,
        51110727,
        51113840,
        51113889,
        51112345,
        51113848,
        51110101,
        51112096,
        51112252,
        51111716,
        51113194,
        51114626,
        51112771,
        51111961,
        51112758,
        51114692,
        51112961,
        51113929,
        51112106,
        51113531,
        51113691,
        51111833,
        51111377,
        51112208,
        51114221,
        51111654,
        51112432,
        51110808,
        51111214,
        51112438,
        51110755,
        51110679,
        51111070,
        51114217,
        51114203,
        51112625,
        51113090,
        51110979,
        51111336,
        51113910,
        51112389,
        51111193,
        51111011,
        51110903,
        51113344,
        51111435,
        51110700,
        51111237,
        51110113,
        51109977,
        51110828,
        51113364,
        51114218,
        51111217,
        51113922,
        51111121,
        51112854,
        51113508,
        51113687,
        51110929,
        51114565,
        51111449,
        51111551,
        51111486,
        51111670,
        51113420,
        51111434,
        51111644,
        51114377,
        51110510,
        51114305,
        51110569,
        51110902,
        51112005,
        51111971,
        51112251,
        51112986,
        51113266,
        51113117,
        51112095,
        51111167,
        51111952,
        51111129,
        51111586,
        51111014,
        51113599,
        51110562,
        51110638,
        51112499,
        51110659,
        51113120,
        51112984,
        51111886,
        51112699,
        51112637,
        51113682,
        51111283,
        51112266,
        51112818,
        51111084,
        51111038,
        51111013,
        51111558,
        51112624,
        51111801,
        51114740,
        51114803,
        51114759,
        51112952,
        51113744,
        51111438,
        51112191,
        51111119,
        51113851,
        51111467,
        51114016,
        51112632,
        51111426,
        51110848,
        51110870
      ],
      "score": 462,
      "text": "For example one I came across that I found really great is called The Machinery of Life<p>It basically explains how proteins are made and lots of different cellular machinery&#x2F;processes in about 150 pages with a bunch of visualizations<p>Any other books like this where it’s information dense but short and not just a textbook?<p>To put it like karpathy, a high “eurekas per second”",
      "time": 1798577458,
      "title": "Ask HN: Best short but information dense books?",
      "type": "story"
    },
    {
      "by": "LelouBil",
      "descendants": 14,
      "id": 51114179,
      "kids": [
        51114919,
        51114914,
        51114892,
        51114723,
        51114441,
        51114499,
        51114880,
        51114408,
        51114465,
        51114704,
        51114606
      ],
      "score": 69,
      "time": 1798603271,
      "title": "France's National Assembly website defaced",
      "type": "story",
      "url": "https://www.assemblee-nationale.fr/"
    },
    {
      "by": "notfried",
      "descendants": 19,
      "id": 51111927,
      "kids": [
        51112989,
        51112581,
        51112862,
        51112935,
        51112689,
        51113821,
        51113305,
        51114612,
        51112691,
        51114283
      ],
      "score": 225,
      "time": 1798587218,
      "title": "Happy 17th Birthday to Krebsonsecurity.com",
      "type": "story",
      "url": "https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/"
    },
    {
      "by": "plurby",
      "descendants": 274,
      "id": 51106419,
      "kids": [
        51108127,
        51107767,
        51115046,
        51107509,
        51110355,
        51115059,
        51115063,
        51107115,
        51107591,
        51110619,
        51107514,
        51114804,
        51107120,
        51110588,
        51109625,
        51107026,
        51111118,
        51107980,
        51108934,
        51106739,
        51107372,
        51108902,
        51108946,
        51108561,
        51107982,
        51107062,
        51107567,
        51107358,
        51114542,
        51109027,
        51108769,
        51107141,
        51111976,
        51109628,
        51108613,
        51110214,
        51107503,
        51108904,
        51107820,
        51108843,
        51109482,
        51106883,
        51109946,
        51107200,
        51108927,
        51109459,
        51106968,
        51110250,
        51108359,
        51109099
      ],
      "score": 652,
      "time": 1798563377,
      "title": "Europe's Electricity, Live",
      "type": "story",
      "url": "https://380kv.eu/"
    },
    {
      "by": "giuliomagnifico",
      "descendants": 33,
      "id": 51106581,
      "kids": [
        51115171,
        51111012,
        51110545,
        51114101,
        51111459,
        51111946,
        51112013,
        51112738,
        51111804,
        51115178,
        51111282,
        51111813
      ],
      "score": 258,
      "time": 1798563992,
      "title": "Japan engineer behind QR code drew inspiration from Go board games with father",
      "type": "story",
      "url": "https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c"
    },
    {
      "by": "theanonymousone",
      "descendants": 105,
      "id": 51105149,
      "kids": [
        51115019,
        51113065,
        51111504,
        51114842,
        51113219,
        51112375,
        51113293,
        51113225,
        51114429,
        51113346,
        51113740,
        51114467,
        51114239,
        51112162,
        51112999,
        51113919,
        51112997,
        51112304,
        51112850,
        51111497,
        51112692,
        51115076,
        51112623,
        51112300,
        51112565,
        51112641,
        51112602,
        51113727,
        51113187,
        51108639,
        51114256,
        51112569,
        51111092,
        51113697,
        51106077,
        51114223,
        51114805,
        51112919,
        51111044,
        51111726,
        51113707,
        51112724,
        51113943,
        51113127,
        51113106,
        51112775,
        51113207,
        51113843,
        51114281,
        51113742,
        51113198,
        51114244,
        51113063,
        51113309,
        51113058,
        51113610,
        51113380
      ],
      "score": 209,
      "time": 1798558436,
      "title": "The next wave of software innovation will come from removing layers",
      "type": "story",
      "url": "https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers"
    },
    {
      "by": "agusnicco",
      "descendants": 33,
      "id": 51109304,
      "kids": [
        51112463,
        51109623,
        51109588,
        51109589,
        51109393,
        51111840,
        51111863,
        51113057,
        51110014,
        51109534,
        51111656,
        51113493,
        51114837,
        51111597,
        51112371,
        51110043
      ],
      "score": 209,
      "time": 1798575467,
      "title": "ConfusedTCP: Linux remote kernel memory corruption on default configuration",
      "type": "story",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/29/9"
    },
    {
      "by": "chungusman",
      "descendants": 320,
      "id": 51110905,
      "kids": [
        51111737,
        51113330,
        51115152,
        51112067,
        51111836,
        51112008,
        51112657,
        51112317,
        51114888,
        51112101,
        51113271,
        51112630,
        51112721,
        51114958,
        51111541,
        51111936,
        51112819,
        51114983,
        51112910,
        51114393,
        51114823,
        51112427,
        51111954,
        51112080,
        51114475,
        51112321,
        51112719,
        51114106,
        51111552,
        51113678,
        51112403,
        51111632,
        51112678,
        51113019,
        51112380,
        51113602,
        51113045,
        51112173,
        51114730,
        51112021,
        51112597,
        51112662,
        51113053,
        51112362,
        51112898,
        51112477,
        51111824,
        51111764,
        51114936,
        51112270,
        51112934,
        51111784,
        51111982,
        51112450,
        51113818,
        51112249,
        51111845,
        51111550,
        51112214,
        51112626,
        51113504,
        51112098,
        51114284,
        51114031,
        51111810,
        51111570,
        51114503,
        51113532,
        51114909,
        51111643,
        51113168,
        51111893,
        51111823,
        51111828,
        51111860,
        51112060,
        51115020,
        51112440,
        51113284,
        51113804,
        51112226,
        51111821,
        51114550,
        51114537,
        51114471,
        51114464,
        51111748,
        51111326,
        51113464,
        51114349,
        51112319,
        51112605,
        51114159,
        51112677,
        51112034,
        51112847,
        51111635,
        51112860,
        51113384,
        51113244,
        51112068,
        51113160,
        51112789,
        51112643,
        51112431,
        51112416,
        51112237,
        51112037,
        51111912,
        51112620,
        51112718,
        51112119,
        51110906,
        51113544,
        51113147,
        51111991,
        51111513,
        51111633,
        51111439,
        51113116,
        51112077,
        51113140,
        51115025,
        51112770,
        51112563,
        51111579,
        51111397,
        51112552
      ],
      "score": 455,
      "time": 1798582148,
      "title": "Why is everyone making the same game?",
      "type": "story",
      "url": "https://hkattelu.com/blog/why-is-everyone-making-the-same-game/"
    },
    {
      "by": "titusblair",
      "descendants": 23,
      "id": 51098506,
      "kids": [
        51111242,
        51114342,
        51111851,
        51113726,
        51113368,
        51111544,
        51098608,
        51111630,
        51111807,
        51114225,
        51113056,
        51114097
      ],
      "score": 125,
      "time": 1798515419,
      "title": "A £6 radar motion sensor that detects people through a closed door",
      "type": "story",
      "url": "https://shkspr.mobi/blog/2026/12/feeling-the-motion-a-4-in-1-zigbee-sensor-_tze284_gnpflcoq-ts0601/"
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
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 38,
      "comments": 29,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "DEV.to feels human, while LinkedIn feels like a robot town.",
      "description": "Yet, I am pretty sure DEV.to has far more bots (at least, you come across bots more often).  I was...",
      "url": "https://dev.to/thethirdcup/devto-feels-human-while-linkedin-feels-like-a-robot-town-2675",
      "tags": "discuss, career, networking, writing",
      "reactions": 141,
      "comments": 134,
      "reading_time": 2,
      "author": "effessdev"
    },
    {
      "title": "What Does a Data Engineer Actually Do? A Practical Roadmap for Freshers in 2027",
      "description": "If you are a fresher looking to start your career in Data Engineering, you have probably come across...",
      "url": "https://dev.to/cracktheconcept/what-does-a-data-engineer-actually-do-a-practical-roadmap-for-freshers-in-2027-17nl",
      "tags": "sql, dataengineering, python, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "angad_gupta"
    },
    {
      "title": "How I Learned English as a Programmer: Four Years with a Dictionary",
      "description": "Computer engineers use English at work all the time, so it is natural to want to get better at it. I...",
      "url": "https://dev.to/yuandatabase/how-i-learned-english-as-a-programmer-four-years-with-a-dictionary-3igl",
      "tags": "career, learning, programming",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "yuandatabase"
    },
    {
      "title": "Try four IT fields on one login log, in plain Python",
      "description": "\"Should I learn analytics, security, data science or machine learning?\" is hard to answer from job...",
      "url": "https://dev.to/skilliteducation/try-four-it-fields-on-one-login-log-in-plain-python-g71",
      "tags": "python, beginners, career, datascience",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "skilliteducation"
    },
    {
      "title": "\"Who tested this?!\" I shouted, alone, at my own website",
      "description": "Testing is my job, and my own website could not find my resume. A small bug, a small trick and 321 checks.",
      "url": "https://dev.to/sbordovskyi/who-tested-this-i-shouted-alone-at-my-own-website-kcd",
      "tags": "webdev, career, testing, beginners",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "sbordovskyi"
    },
    {
      "title": "Data Analyst Tools 2027: Your Numbers Have Bugs Too",
      "description": "Why does a wrong number never throw an error?  When your code breaks, it usually has the decency to...",
      "url": "https://dev.to/job_universe_c2a4e4d1146a/data-analyst-tools-2027-your-numbers-have-bugs-too-kn6",
      "tags": "productivity, beginners, career, database",
      "reactions": 0,
      "comments": 0,
      "reading_time": 12,
      "author": "job_universe_c2a4e4d1146a"
    },
    {
      "title": "Feeling lost after leaving EdTech (When you still love teaching and tech and finding your groove again)",
      "description": "Nobody really prepares you for the quiet after leaving STEM teaching.  When you’re teaching—whether...",
      "url": "https://dev.to/jackiemac/feeling-lost-after-leaving-edtech-when-you-still-love-teaching-and-tech-and-finding-your-groove-5hnl",
      "tags": "career, education, learning",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "jackiemac"
    },
    {
      "title": "Four of the seven only looked done",
      "description": "Seven finished specs, all merged, all waiting for me to sign them off. I asked for one check first.",
      "url": "https://dev.to/phpboyscout/four-of-the-seven-only-looked-done-2lci",
      "tags": "ai, career, agents, process",
      "reactions": 1,
      "comments": 0,
      "reading_time": 4,
      "author": "phpboyscout"
    },
    {
      "title": "PDF or Word for your resume?",
      "description": "Send the PDF. It is the format that keeps the layout you designed and the text a parser can read, and...",
      "url": "https://dev.to/templuno/pdf-or-word-for-your-resume-3dgc",
      "tags": "resume, career, ats, jobsearch",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "templuno"
    }
  ]
}
```

