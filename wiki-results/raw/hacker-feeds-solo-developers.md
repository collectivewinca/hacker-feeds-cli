# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-25 06:25:45 UTC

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
      "forks": 780,
      "added_stars": 9476,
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
      "forks": 8075,
      "added_stars": 2210,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 13753,
      "added_stars": 19389,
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
      "forks": 9336,
      "added_stars": 576,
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
      "author": "CodebuffAI",
      "repo": "freebuff",
      "avatar": "https://github.com/CodebuffAI.png",
      "repo_link": "https://github.com/CodebuffAI/freebuff",
      "desc": "Free unlimited AI coding agent for desktop, terminal (CLI), browser, and full-stack app deployment — plus Buffy personal AI assistant. Used by 1M+ developers.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1662,
      "added_stars": 330,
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
      "author": "ant-design",
      "repo": "ant-design",
      "avatar": "https://github.com/ant-design.png",
      "repo_link": "https://github.com/ant-design/ant-design",
      "desc": "An enterprise-class UI design language and React UI library",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 54612,
      "added_stars": 145,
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
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1662,
      "added_stars": 207,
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
      "forks": 1831,
      "added_stars": 153,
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
      "author": "RocketChat",
      "repo": "Rocket.Chat",
      "avatar": "https://github.com/RocketChat.png",
      "repo_link": "https://github.com/RocketChat/Rocket.Chat",
      "desc": "Open-source, secure collaboration for defense and government.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14368,
      "added_stars": 174,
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
      "author": "bookorbit",
      "repo": "bookorbit",
      "avatar": "https://github.com/bookorbit.png",
      "repo_link": "https://github.com/bookorbit/bookorbit",
      "desc": "BookOrbit: Your Reading Space",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 682,
      "added_stars": 685,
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
      "author": "awslabs",
      "repo": "aidlc-workflows",
      "avatar": "https://github.com/awslabs.png",
      "repo_link": "https://github.com/awslabs/aidlc-workflows",
      "desc": "AI-Driven Life Cycle (AI-DLC) adaptive workflow steering rules for AI coding agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1283,
      "added_stars": 659,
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
      "author": "earendil-works",
      "repo": "pi",
      "avatar": "https://github.com/earendil-works.png",
      "repo_link": "https://github.com/earendil-works/pi",
      "desc": "AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 16827,
      "added_stars": 1825,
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
      "author": "CherryHQ",
      "repo": "cherry-studio",
      "avatar": "https://github.com/CherryHQ.png",
      "repo_link": "https://github.com/CherryHQ/cherry-studio",
      "desc": "Open-source AI workspace for multi-model chat and workflow automation. Build AI agents with Skills, MCP, and computer use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5448,
      "added_stars": 332,
      "builtBy": [
        {
          "username": "kangfenmao",
          "href": "https://github.com/kangfenmao",
          "avatar": "https://avatars.githubusercontent.com/u/8253512"
        },
        {
          "username": "DeJeune",
          "href": "https://github.com/DeJeune",
          "avatar": "https://avatars.githubusercontent.com/u/67425183"
        },
        {
          "username": "0xfullex",
          "href": "https://github.com/0xfullex",
          "avatar": "https://avatars.githubusercontent.com/u/106392080"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "EurFelux",
          "href": "https://github.com/EurFelux",
          "avatar": "https://avatars.githubusercontent.com/u/59059173"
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
      "added_stars": 72,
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
      "author": "pascalorg",
      "repo": "editor",
      "avatar": "https://github.com/pascalorg.png",
      "repo_link": "https://github.com/pascalorg/editor",
      "desc": "Open-source 3D architecture software for AECO, scan-to-BIM. Agent-friendly, browser-first, MCP, CLI.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3368,
      "added_stars": 584,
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
      "author": "elder-plinius",
      "repo": "T3MP3ST",
      "avatar": "https://github.com/elder-plinius.png",
      "repo_link": "https://github.com/elder-plinius/T3MP3ST",
      "desc": "autonomous red teaming platform; multi-agent offensive-security meta-harness",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1655,
      "added_stars": 227,
      "builtBy": [
        {
          "username": "jmagly",
          "href": "https://github.com/jmagly",
          "avatar": "https://avatars.githubusercontent.com/u/1159087"
        },
        {
          "username": "elder-plinius",
          "href": "https://github.com/elder-plinius",
          "avatar": "https://avatars.githubusercontent.com/u/133052465"
        },
        {
          "username": "codex",
          "href": "https://github.com/codex",
          "avatar": "https://avatars.githubusercontent.com/u/267193182"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "lyubomir-bozhinov",
          "href": "https://github.com/lyubomir-bozhinov",
          "avatar": "https://avatars.githubusercontent.com/u/12250247"
        }
      ]
    },
    {
      "author": "l0ng-ai",
      "repo": "openidea",
      "avatar": "https://github.com/l0ng-ai.png",
      "repo_link": "https://github.com/l0ng-ai/openidea",
      "desc": "The IDE you know, rebuilt in Rust. IntelliJ IDEA–style keymap, tool windows and search-everywhere in a fast native app: editor, code insight, debugger, Git, terminal, database and HTTP clients for 60+ languages.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1696,
      "added_stars": 1745,
      "builtBy": [
        {
          "username": "l0ng-ai",
          "href": "https://github.com/l0ng-ai",
          "avatar": "https://avatars.githubusercontent.com/u/24760907"
        },
        {
          "username": "mansur-akhmadi",
          "href": "https://github.com/mansur-akhmadi",
          "avatar": "https://avatars.githubusercontent.com/u/10739460"
        },
        {
          "username": "wildcatDownstairs",
          "href": "https://github.com/wildcatDownstairs",
          "avatar": "https://avatars.githubusercontent.com/u/26499420"
        },
        {
          "username": "audichuang",
          "href": "https://github.com/audichuang",
          "avatar": "https://avatars.githubusercontent.com/u/72485427"
        },
        {
          "username": "dengliu",
          "href": "https://github.com/dengliu",
          "avatar": "https://avatars.githubusercontent.com/u/5108773"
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
      "forks": 1545,
      "added_stars": 139,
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
      "forks": 5275,
      "added_stars": 156,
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
      "author": "medusajs",
      "repo": "medusa",
      "avatar": "https://github.com/medusajs.png",
      "repo_link": "https://github.com/medusajs/medusa",
      "desc": "The world's most flexible commerce platform for agents and developers",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5676,
      "added_stars": 149,
      "builtBy": [
        {
          "username": "shahednasser",
          "href": "https://github.com/shahednasser",
          "avatar": "https://avatars.githubusercontent.com/u/27354907"
        },
        {
          "username": "olivermrbl",
          "href": "https://github.com/olivermrbl",
          "avatar": "https://avatars.githubusercontent.com/u/59018053"
        },
        {
          "username": "srindom",
          "href": "https://github.com/srindom",
          "avatar": "https://avatars.githubusercontent.com/u/7554214"
        },
        {
          "username": "adrien2p",
          "href": "https://github.com/adrien2p",
          "avatar": "https://avatars.githubusercontent.com/u/25098370"
        }
      ]
    },
    {
      "author": "directus",
      "repo": "directus",
      "avatar": "https://github.com/directus.png",
      "repo_link": "https://github.com/directus/directus",
      "desc": "The flexible backend for all your projects 🐰 Turn your DB into a headless CMS, admin panels, or apps with a custom UI, instant APIs, auth & more.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5017,
      "added_stars": 426,
      "builtBy": [
        {
          "username": "rijkvanzanten",
          "href": "https://github.com/rijkvanzanten",
          "avatar": "https://avatars.githubusercontent.com/u/9141017"
        },
        {
          "username": "paescuj",
          "href": "https://github.com/paescuj",
          "avatar": "https://avatars.githubusercontent.com/u/5363448"
        },
        {
          "username": "Nitwel",
          "href": "https://github.com/Nitwel",
          "avatar": "https://avatars.githubusercontent.com/u/22577866"
        },
        {
          "username": "licitdev",
          "href": "https://github.com/licitdev",
          "avatar": "https://avatars.githubusercontent.com/u/26413686"
        },
        {
          "username": "br41nslug",
          "href": "https://github.com/br41nslug",
          "avatar": "https://avatars.githubusercontent.com/u/9389634"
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
      "forks": 18709,
      "added_stars": 33170,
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
          "username": "Coff0xc",
          "href": "https://github.com/Coff0xc",
          "avatar": "https://avatars.githubusercontent.com/u/184964491"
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
      "forks": 15121,
      "added_stars": 976,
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
      "forks": 9491,
      "added_stars": 933,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8113,
      "added_stars": 4160,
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
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3745,
      "added_stars": 2338,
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
      "author": "traefik",
      "repo": "traefik",
      "avatar": "https://github.com/traefik.png",
      "repo_link": "https://github.com/traefik/traefik",
      "desc": "The Cloud Native Application Proxy",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6422,
      "added_stars": 787,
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
      "author": "google-gemini",
      "repo": "gemini-api-cli",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-api-cli",
      "desc": "An (experimental) CLI for the Gemini API",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 418,
      "added_stars": 3631,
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
      "author": "syncthing",
      "repo": "syncthing",
      "avatar": "https://github.com/syncthing.png",
      "repo_link": "https://github.com/syncthing/syncthing",
      "desc": "Open Source Continuous File Synchronization",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5722,
      "added_stars": 1684,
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
      "author": "gofiber",
      "repo": "fiber",
      "avatar": "https://github.com/gofiber.png",
      "repo_link": "https://github.com/gofiber/fiber",
      "desc": "⚡️ Express inspired web framework written in Go",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2206,
      "added_stars": 1064,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1129,
      "added_stars": 1749,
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
      "author": "k3s-io",
      "repo": "k3s",
      "avatar": "https://github.com/k3s-io.png",
      "repo_link": "https://github.com/k3s-io/k3s",
      "desc": "Lightweight Kubernetes",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2838,
      "added_stars": 436,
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
      "forks": 13908,
      "added_stars": 6371,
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
      "forks": 2176,
      "added_stars": 237,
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
      "author": "t8y2",
      "repo": "motty",
      "avatar": "https://github.com/t8y2.png",
      "repo_link": "https://github.com/t8y2/motty",
      "desc": "SSH, SFTP, port forwarding, VNC/RDP, AI assistant and MCP in one native window — Go desktop app on Viva, no webview. Also runs in a browser via Docker.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 523,
      "added_stars": 3728,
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
      "author": "gohugoio",
      "repo": "hugo",
      "avatar": "https://github.com/gohugoio.png",
      "repo_link": "https://github.com/gohugoio/hugo",
      "desc": "The world’s fastest framework for building websites.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8498,
      "added_stars": 608,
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
      "author": "rancher",
      "repo": "rancher",
      "avatar": "https://github.com/rancher.png",
      "repo_link": "https://github.com/rancher/rancher",
      "desc": "Complete container management platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3273,
      "added_stars": 470,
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
      "added_stars": 367,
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
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2694,
      "added_stars": 1376,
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
      "author": "rclone",
      "repo": "rclone",
      "avatar": "https://github.com/rclone.png",
      "repo_link": "https://github.com/rclone/rclone",
      "desc": "\"rsync for cloud storage\" - Google Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Wasabi, Google Cloud Storage, Azure Blob, Azure Files, Yandex Files",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5938,
      "added_stars": 869,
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
      "author": "grafana",
      "repo": "loki",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/loki",
      "desc": "Like Prometheus, but for logs.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4264,
      "added_stars": 576,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19874,
      "added_stars": 4134,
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
      "author": "jaegertracing",
      "repo": "jaeger",
      "avatar": "https://github.com/jaegertracing.png",
      "repo_link": "https://github.com/jaegertracing/jaeger",
      "desc": "CNCF Jaeger, a Distributed Tracing Platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3406,
      "added_stars": 199,
      "builtBy": [
        {
          "username": "yurishkuro",
          "href": "https://github.com/yurishkuro",
          "avatar": "https://avatars.githubusercontent.com/u/3523016"
        },
        {
          "username": "renovate-bot",
          "href": "https://github.com/renovate-bot",
          "avatar": "https://avatars.githubusercontent.com/u/25180681"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ysh-bot",
          "href": "https://github.com/ysh-bot",
          "avatar": "https://avatars.githubusercontent.com/u/262046922"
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
      "forks": 5527,
      "added_stars": 543,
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
      "author": "istio",
      "repo": "istio",
      "avatar": "https://github.com/istio.png",
      "repo_link": "https://github.com/istio/istio",
      "desc": "Connect, secure, control, and observe services.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8520,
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
      "forks": 11349,
      "added_stars": 7115,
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
      "forks": 2546,
      "added_stars": 7830,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7780,
      "added_stars": 13821,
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
      "author": "google-gemini",
      "repo": "gemini-skills",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-skills",
      "desc": "Skills for the Gemini API, SDK and model/agent interactions",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 799,
      "added_stars": 3352,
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
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3533,
      "added_stars": 20419,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24714,
      "added_stars": 12436,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7992,
      "added_stars": 5215,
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
      "forks": 2535,
      "added_stars": 2411,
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
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6836,
      "added_stars": 11688,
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
      "forks": 1421,
      "added_stars": 8248,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "3,946+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7862,
      "added_stars": 4757,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2214,
      "added_stars": 1804,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2712,
      "added_stars": 2675,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2484,
      "added_stars": 5462,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 63314,
      "added_stars": 11467,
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
      "forks": 6850,
      "added_stars": 4725,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10019,
      "added_stars": 8126,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3906,
      "added_stars": 5621,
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
      "author": "google",
      "repo": "skills",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/skills",
      "desc": "Agent Skills for Google products and technologies",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2276,
      "added_stars": 2733,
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
      "reactions": 187,
      "comments": 43,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 107,
      "comments": 67,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "What the Hack? Students on What They Really Learn at Hackathons",
      "description": "What do you actually get out of a hackathon? Students answer that question best.  This fall, Darin...",
      "url": "https://blog.mlh.com/what-the-hack-students-on-what-they-really-learn-at-hackathons-21ka",
      "tags": "hackathon, career",
      "reactions": 14,
      "comments": 2,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 67,
      "comments": 110,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 258,
      "comments": 123,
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
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-g57",
      "tags": "top7, discuss",
      "reactions": 79,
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
      "title": "IRC docs and links",
      "url": "https://ircdocs.horse/",
      "score": 2,
      "comments": 0,
      "tags": [
        "networking"
      ],
      "id": "zkkjzg"
    },
    {
      "title": "Writing an ASan Runtime in Zig #0",
      "url": "https://dzfrias.dev/blog/asan-zig-0/",
      "score": 1,
      "comments": 0,
      "tags": [
        "zig"
      ],
      "id": "qfsoht"
    },
    {
      "title": "Scheme Index (R7RS large + SRFIs)",
      "url": "https://scheme-index.aartaka.me/r7rs_all.html",
      "score": 5,
      "comments": 1,
      "tags": [
        "api",
        "lisp"
      ],
      "id": "rov17e"
    },
    {
      "title": "Anacron was backdoored, what now",
      "url": "https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/",
      "score": 7,
      "comments": 0,
      "tags": [
        "practices",
        "security"
      ],
      "id": "gblpaf"
    },
    {
      "title": "New \"Tokamak\" Visual Style Shown For KDE Plasma - Phoronix",
      "url": "https://www.phoronix.com/news/KDE-Tokamak-Design-Style",
      "score": 6,
      "comments": 2,
      "tags": [
        "design",
        "linux"
      ],
      "id": "7vpva4"
    },
    {
      "title": "New Floating Point Parsing/Formatting Implementation",
      "url": "https://ziglang.org/devlog/2026/?2026-12-24#2026-12-24",
      "score": 5,
      "comments": 0,
      "tags": [
        "zig"
      ],
      "id": "qigwbm"
    },
    {
      "title": "Roc is sans-io",
      "url": "https://arjunbajaj.com/roc-is-sans-io/",
      "score": 21,
      "comments": 1,
      "tags": [
        "programming"
      ],
      "id": "dwk7u1"
    },
    {
      "title": "The day mathematics changed: the AI crisis - Alain Goriely",
      "url": "https://www.youtube.com/watch?v=gnOr9TbViPk",
      "score": 1,
      "comments": 0,
      "tags": [
        "math",
        "video"
      ],
      "id": "lawhyh"
    },
    {
      "title": "I Got an E-Ink Keychain Thing",
      "url": "https://abhi.now/blog/an-eink-keychain-thing/",
      "score": 27,
      "comments": 1,
      "tags": [
        "hardware"
      ],
      "id": "tb7z1m"
    },
    {
      "title": "What if I told you Matrix can be 100% metadata private?",
      "url": "https://matrix.org/blog/2026/12/24/metadata-private-matrix/",
      "score": 2,
      "comments": 0,
      "tags": [
        "distributed"
      ],
      "id": "aawbfo"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "jorispeeters",
      "descendants": 466,
      "id": 51027595,
      "kids": [
        51042896,
        51046681,
        51044216,
        51042473,
        51043054,
        51042588,
        51041000,
        51043163,
        51046460,
        51042985,
        51041761,
        51043685,
        51041114,
        51041720,
        51042171,
        51042061,
        51040953,
        51042266,
        51041693,
        51042372,
        51042132,
        51044144,
        51042723,
        51046348,
        51043959,
        51045449,
        51042189,
        51042843,
        51045240,
        51041583,
        51045829,
        51042745,
        51042529,
        51044758,
        51044996,
        51043136,
        51043842,
        51045025,
        51041020,
        51042096,
        51044515,
        51044822,
        51042870,
        51044694,
        51041496,
        51041803,
        51044792,
        51041495,
        51041532,
        51041574,
        51041572,
        51046099,
        51042052,
        51046561,
        51046207,
        51045290,
        51041241,
        51042365,
        51041703,
        51044221,
        51043503,
        51042161,
        51041892,
        51041292
      ],
      "score": 1347,
      "time": 1798053465,
      "title": "Open-source AI backers are organizing for a Washington fight",
      "type": "story",
      "url": "https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight"
    },
    {
      "by": "nithinbekal",
      "descendants": 18,
      "id": 51045612,
      "kids": [
        51046181,
        51046495,
        51046411,
        51046016,
        51046098,
        51046523,
        51046102
      ],
      "score": 94,
      "time": 1798167534,
      "title": "What's New in Ruby 4.1",
      "type": "story",
      "url": "https://nithinbekal.com/posts/ruby-4-1/"
    },
    {
      "by": "abalashov",
      "descendants": 130,
      "id": 50991550,
      "kids": [
        51043672,
        51044375,
        51045029,
        51044320,
        51045851,
        51042928,
        51046474,
        51042819,
        51046416,
        51042103,
        51041820,
        51046357,
        51045603,
        51044449,
        51046541,
        51044997,
        51045221,
        51041792,
        51042043,
        51043003,
        51043495,
        51044182,
        51042498,
        51043898,
        51044426,
        51041663,
        51044728,
        51044094,
        51042615,
        51043214,
        51045815,
        51042090,
        51044560,
        51045051,
        51042349,
        51045255,
        51046024,
        51045708,
        51045684,
        51008128,
        50991565,
        51042210,
        51042836,
        51046307,
        51043108,
        51041716,
        50991860,
        51042499,
        51045347,
        51042810,
        51044277,
        51044032,
        51042153,
        51041928
      ],
      "score": 908,
      "text": "Author here. This is a tidied-up GiST of a comment thread on another article: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50990354\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50990354</a><p>I apologise for the appearance of self-promotion. I chose a GiST rather than to link back to a company or personal blog to avoid the appearance of advancing one&#x27;s &quot;brand&quot;. I&#x27;m just trying to get the word out for folks who have heard of open models but haven&#x27;t taken the leap, and, with the Anthropic news of late, it seemed a good a time as any for this write-up.<p>Suggestions for improvements or clarifications welcome and encouraged.",
      "time": 1797865191,
      "title": "Getting Started with Open Models",
      "type": "story",
      "url": "https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0"
    },
    {
      "by": "pr337h4m",
      "descendants": 17,
      "id": 51046440,
      "kids": [
        51046652,
        51046688,
        51046643,
        51046618,
        51046606,
        51046673,
        51046698,
        51046630,
        51046641,
        51046581,
        51046636,
        51046694,
        51046631,
        51046642
      ],
      "score": 87,
      "time": 1798176878,
      "title": "Opus had silently removed full protein sequences from our mutation SFT data",
      "type": "story",
      "url": "https://twitter.com/wufang40615703/status/2136311263143874671"
    },
    {
      "by": "amlweems",
      "descendants": 123,
      "id": 51041924,
      "kids": [
        51043078,
        51046458,
        51043551,
        51044874,
        51043686,
        51044407,
        51046076,
        51043283,
        51044088,
        51043093,
        51044284,
        51042960,
        51043640,
        51043555,
        51046010,
        51046179,
        51045445,
        51043983,
        51044424,
        51046223,
        51044964,
        51042676,
        51045147,
        51043437
      ],
      "score": 457,
      "time": 1798141685,
      "title": "Backdoor in upstream anacron since Dec 2025",
      "type": "story",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/24/12"
    },
    {
      "by": "deepspace",
      "descendants": 34,
      "id": 51045551,
      "kids": [
        51045964,
        51045918,
        51045552,
        51046354,
        51045972,
        51045988,
        51045738,
        51046519,
        51045819
      ],
      "score": 67,
      "time": 1798166967,
      "title": "Zerotier Data Security Incident",
      "type": "story",
      "url": "https://status.zerotier.com/posts/details/PEAUZTB"
    },
    {
      "by": "tech234a",
      "descendants": 71,
      "id": 51043148,
      "kids": [
        51046278,
        51044037,
        51044223,
        51044784,
        51044415,
        51045584,
        51044302,
        51044986,
        51044301
      ],
      "score": 238,
      "time": 1798148551,
      "title": "A full 0-click AirDrop chain from a TLS bug",
      "type": "story",
      "url": "https://calif.io/research/airdrop"
    },
    {
      "by": "Bluestein",
      "descendants": 361,
      "id": 51039205,
      "kids": [
        51043404,
        51039762,
        51039960,
        51039969,
        51040753,
        51045369,
        51046086,
        51045834,
        51039861,
        51046444,
        51039525,
        51046371,
        51039487,
        51045756,
        51040537,
        51046527,
        51044607,
        51039806,
        51045789,
        51040339,
        51045656,
        51043745,
        51045396,
        51046286,
        51045487,
        51046180,
        51046469,
        51043496,
        51046402,
        51045826,
        51040685,
        51040352,
        51046404,
        51039497,
        51042597,
        51040501,
        51045594,
        51040748,
        51045794,
        51045592,
        51045967,
        51045443,
        51046177,
        51046358,
        51042977,
        51039809,
        51039654,
        51039512,
        51045745,
        51040927,
        51041398,
        51042848,
        51043663,
        51040835,
        51040824,
        51041232,
        51045760,
        51046293,
        51046103,
        51043485,
        51044617,
        51040719,
        51039957,
        51046236,
        51046499,
        51045488,
        51046324,
        51039760,
        51045482,
        51040508,
        51045410,
        51043831,
        51043581,
        51041046,
        51039304,
        51043623,
        51043766,
        51045633,
        51045529,
        51040096,
        51042541,
        51044954,
        51044173,
        51041492,
        51040842,
        51045450,
        51039708,
        51043671,
        51040990,
        51039772,
        51041374,
        51045523,
        51043327,
        51045691,
        51044919,
        51043279,
        51045287,
        51042168,
        51040651,
        51039671,
        51043466,
        51045277,
        51043048,
        51045491,
        51039828,
        51042783,
        51043698,
        51042449,
        51041632,
        51039675,
        51040079,
        51039580,
        51044974,
        51041561,
        51043732,
        51040657,
        51039649,
        51040818,
        51039464,
        51041136,
        51040197,
        51040387,
        51040852,
        51039915,
        51039918,
        51039916,
        51042242,
        51043537,
        51040821,
        51040347,
        51040552,
        51040345,
        51040030,
        51040026,
        51040190,
        51041299,
        51039481,
        51039938,
        51041711,
        51043772,
        51040739,
        51041163,
        51041160,
        51040493,
        51040828,
        51040624,
        51041570,
        51039711,
        51044791,
        51040186,
        51045771,
        51039713,
        51042461,
        51041774,
        51044305,
        51044270,
        51044258,
        51043249,
        51040663,
        51039932,
        51040701,
        51040804,
        51042401,
        51045892,
        51039968,
        51041043,
        51040839,
        51040883,
        51040522,
        51040674,
        51043621,
        51039636,
        51043797,
        51046136,
        51040323,
        51040643,
        51043765,
        51039565,
        51040691,
        51039457,
        51043997
      ],
      "score": 1160,
      "text": "<p><pre><code>  Virtual UM66T -- melody ROM dump (reconstruction)\n  Source: Ken Shirriff, &#x27;Reverse-engineering a tiny 1980s chip that plays Christmas tunes&#x27;\n  Word = 6 bits: 4-bit pitch code + 2-bit duration (00=8th, 01=quarter, 10=half)\n\n  w00: 000100  START&#x2F;loop code             \n  w01: 011100  E5  eighth                  Jingle Bells\n  w02: 011100  E5  eighth                  \n  w03: 011101  E5  quarter                 \n  w04: 011100  E5  eighth                  \n  w05: 011100  E5  eighth                  \n  w06: 011101  E5  quarter                 \n  w07: 011100  E5  eighth                  \n  w08: 100100  G5  eighth                  \n  w09: 010100  C5  eighth                  \n  w10: 011000  D5  eighth                  \n  w11: 011110  E5  half                    \n  w12: 100000  F5  eighth                  \n  w13: 100000  F5  eighth                  \n  w14: 100000  F5  eighth                  \n  w15: 100001  F5  quarter                 \n  w16: 100000  F5  eighth                  \n  w17: 011100  E5  eighth                  \n  w18: 011101  E5  quarter                 \n  w19: 011100  E5  eighth                  \n  w20: 011000  D5  eighth                  \n  w21: 011001  D5  quarter                 \n  w22: 011100  E5  eighth                  \n  w23: 011001  D5  quarter                 \n  w24: 100110  G5  half                    \n\n  w25: 001000  G4  eighth                  Santa Claus Is Coming to Town\n  w26: 001000  G4  eighth                  \n  w27: 011100  E5  eighth                  \n  w28: 100000  F5  eighth                  \n  w29: 100101  G5  quarter                 \n  w30: 001100  A4  eighth                  \n  w31: 001100  A4  eighth                  \n  w32: 100000  F5  eighth                  \n  w33: 100100  G5  eighth                  \n  w34: 101001  A5  quarter                 \n  w35: 010000  B4  eighth                  \n  w36: 010000  B4  eighth                  \n  w37: 100100  G5  eighth                  \n  w38: 101000  A5  eighth                  \n  w39: 101101  B5  quarter                 \n  w40: 110010  C6  half                    \n\n  w41: 010101  C5  quarter                 We Wish You a Merry Christmas\n  w42: 100000  F5  eighth                  \n  w43: 100000  F5  eighth                  \n  w44: 100100  G5  eighth                  \n  w45: 100000  F5  eighth                  \n  w46: 011100  E5  eighth                  \n  w47: 011001  D5  quarter                 \n  w48: 011001  D5  quarter                 \n  w49: 010101  C5  quarter                 \n  w50: 100000  F5  eighth                  \n  w51: 100000  F5  eighth                  \n  w52: 100100  G5  eighth                  \n  w53: 100000  F5  eighth                  \n  w54: 011100  E5  eighth                  \n  w55: 011101  E5  quarter                 \n  w56: 011101  E5  quarter                 \n  w57: 100100  G5  eighth                  \n  w58: 100100  G5  eighth                  \n  w59: 101000  A5  eighth                  \n  w60: 100100  G5  eighth                  \n  w61: 100000  F5  eighth                  \n  w62: 011110  E5  half                    \n  w63: 000100  START&#x2F;loop code             (loop back)\n\n  Scale ROM (reconstructed; N = LFSR shifts, f = 32768&#x2F;N):\n    code  note     start    N    f_out  cents off\n  000010    G4 1001010   84   390.1      -8.4\n  000011    A4 0000101   74   442.8     +11.0\n  000100    B4 0100011   66   496.5      +9.1\n  000101    C5 0100100   63   520.1     -10.4\n  000110    D5 0110110   56   585.1      -6.5\n  000111    E5 1011010   50   655.4     -10.3\n  001000    F5 1111011   47   697.2      -3.1\n  001001    G5 0011011   42   780.2      -8.4\n  001010    A5 1011000   37   885.6     +11.0\n  001011    B5 0100101   33   993.0      +9.1\n  001100    C6 1101001   31  1057.0     +17.3</code></pre>",
      "time": 1798127906,
      "title": "Tell HN: Merry Christmas",
      "type": "story"
    },
    {
      "by": "trollied",
      "descendants": 214,
      "id": 51039008,
      "kids": [
        51042767,
        51045774,
        51041116,
        51040549,
        51039579,
        51039211,
        51039251,
        51042177,
        51039269,
        51039895,
        51042309,
        51039358,
        51040512,
        51039555,
        51042934,
        51039524,
        51039998,
        51040194,
        51042456,
        51040294,
        51042536,
        51039879,
        51041276,
        51039418,
        51039354,
        51040206,
        51040609,
        51040440,
        51039677,
        51041891,
        51039850,
        51039782,
        51046549,
        51046022,
        51040899,
        51041978,
        51040317,
        51040311,
        51041748,
        51042306,
        51039830,
        51040413
      ],
      "score": 472,
      "time": 1798126971,
      "title": "An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs",
      "type": "story",
      "url": "https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/"
    },
    {
      "by": "jacquesm",
      "descendants": 1058,
      "id": 51036098,
      "kids": [
        51036979,
        51046693,
        51037511,
        51037319,
        51036581,
        51037453,
        51037415,
        51036204,
        51036259,
        51037923,
        51038558,
        51044309,
        51037352,
        51036212,
        51039288,
        51038545,
        51038653,
        51037217,
        51036199,
        51037299,
        51036674,
        51037266,
        51038904,
        51036754,
        51036667,
        51039502,
        51036616,
        51044899,
        51037274,
        51036540,
        51039032,
        51039014,
        51037494,
        51038135,
        51044892,
        51038867,
        51036217,
        51040711,
        51037582,
        51037993,
        51037629,
        51037819,
        51038315,
        51041623,
        51038204,
        51036894,
        51036525,
        51037184,
        51037537,
        51036641,
        51037503,
        51037076,
        51037351,
        51039680,
        51038220,
        51036137,
        51037258,
        51039424,
        51040713,
        51037254,
        51036456,
        51036385,
        51037223,
        51038645,
        51039325,
        51037077,
        51039953,
        51036997,
        51036940,
        51039272,
        51039517,
        51036970,
        51046537,
        51037054,
        51036926,
        51036905,
        51036807,
        51038247,
        51044820,
        51044080,
        51038136,
        51037084,
        51038476,
        51037798,
        51036850,
        51036595,
        51045304,
        51036907,
        51036494,
        51037135,
        51036698,
        51036706,
        51038207,
        51045165,
        51046343,
        51037686,
        51036502,
        51038103,
        51038767,
        51043606,
        51044073,
        51038354,
        51039185,
        51037849,
        51036265,
        51040146,
        51038395,
        51037864,
        51037753,
        51036608,
        51038913,
        51040114,
        51037713,
        51041352,
        51038856,
        51038948,
        51038937,
        51038967,
        51039176,
        51045560,
        51036729,
        51039116,
        51040263,
        51036523,
        51040237,
        51038365,
        51043926,
        51040040,
        51038875,
        51038601,
        51045504,
        51038714,
        51037058,
        51038595,
        51041525,
        51040312,
        51036721,
        51037164,
        51039586,
        51038484,
        51037228,
        51039442,
        51039373,
        51039679,
        51043923,
        51038099,
        51046009,
        51038084,
        51037375,
        51037282,
        51037232,
        51037039,
        51037038,
        51037256,
        51037348,
        51036652,
        51036669,
        51039576,
        51041599,
        51039819,
        51037780,
        51036921,
        51044464,
        51037790,
        51039334,
        51036737,
        51039589,
        51041253,
        51041535,
        51037178,
        51040266,
        51037827,
        51037091,
        51037647,
        51036604,
        51036715
      ],
      "score": 763,
      "text": "<a href=\"https:&#x2F;&#x2F;www.thefirewall.eu&#x2F;en&#x2F;articles&#x2F;offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct\" rel=\"nofollow\">https:&#x2F;&#x2F;www.thefirewall.eu&#x2F;en&#x2F;articles&#x2F;offlimits-en-the-fire...</a>",
      "time": 1798111402,
      "title": "Dutch court orders Meta to halt sales of smart glasses in the Netherlands",
      "type": "story",
      "url": "https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/"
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
Request error: Request failed with status code 404
✖ Request failed. Check network/API settings and try again.
- Fetching feeds...
{
  "source": "devto",
  "tag": "career",
  "sort": "top",
  "items": [
    {
      "title": "The worst advice juniors get is \"just build something\"",
      "description": "Every thread about getting into tech ends the same way. Build something. Put it on GitHub. Employers...",
      "url": "https://dev.to/maame-codes/the-worst-advice-juniors-get-is-just-build-something-465m",
      "tags": "discuss, beginners, career",
      "reactions": 151,
      "comments": 136,
      "reading_time": 2,
      "author": "maame-codes"
    },
    {
      "title": "Fast Food Exists. We Still Learn to Cook. So Why Does AI Make Us Afraid to Learn Anything?",
      "description": "Before learning anything new, I now find myself asking: will AI automate this in 5 years? That question is quietly killing the joy of learning for its own sake.",
      "url": "https://dev.to/josaphatstar/fast-food-exists-we-still-learn-to-cook-so-why-does-ai-make-us-afraid-to-learn-anything-12e8",
      "tags": "ai, discuss, learning, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "josaphatstar"
    },
    {
      "title": "The Course Correction Playbook: Rescuing Stalled AI Initiatives Before the Board Pulls the Plug",
      "description": "The MIT number says 95% of enterprise AI pilots produce zero P&L impact, and Gartner expects 40% of agentic projects canceled by 2027. The stall isn't a verdict — it's information. The four-phase rescue, from the brutal audit to the board dashboard.",
      "url": "https://dev.to/debashish_ghosal/the-course-correction-playbook-rescuing-stalled-ai-initiatives-before-the-board-pulls-the-plug-led",
      "tags": "discuss, ai, career, productivity",
      "reactions": 13,
      "comments": 0,
      "reading_time": 8,
      "author": "debashish_ghosal"
    },
    {
      "title": "Grokking the Behavioral Interview Review",
      "description": "What Educative’s free behavioral interview course teaches, what I found inside, and who it’s for.",
      "url": "https://dev.to/codingbootcampguides/grokking-the-behavioral-interview-review-2egl",
      "tags": "career, interview, softskills, beginners",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "codingbootcampguides"
    },
    {
      "title": "How to find a team for a hackathon when you're on your own",
      "description": "Registered for a hackathon alone? Ask in the event's own team channel first, then its Discord or...",
      "url": "https://dev.to/harshthesas3/how-to-find-a-team-for-a-hackathon-when-youre-on-your-own-p3n",
      "tags": "hackathon, beginners, career, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "harshthesas3"
    },
    {
      "title": "An LLM shouldn't grade your code just by reading it",
      "description": "I'm building an open-source mock interviewer for coding and system design rounds. You write code in...",
      "url": "https://dev.to/32bitengineer/an-llm-shouldnt-grade-your-code-just-by-reading-it-3i14",
      "tags": "opensource, ai, python, career",
      "reactions": 0,
      "comments": 1,
      "reading_time": 3,
      "author": "32bitengineer"
    },
    {
      "title": "Onboarding is the only project every company runs once and never reviews",
      "description": "Every process in a company has an owner. Hiring has a recruiter. Performance has a manager. Payroll...",
      "url": "https://dev.to/osamaqotb/onboarding-is-the-only-project-every-company-runs-once-and-never-reviews-13p1",
      "tags": "career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "osamaqotb"
    },
    {
      "title": "How we built candidate search without a matching algorithm",
      "description": "Nearly every hiring product now promises to match candidates to jobs. You post a role, a model reads...",
      "url": "https://dev.to/hanzo-zm/how-we-built-candidate-search-without-a-matching-algorithm-342h",
      "tags": "hiring, postgres, rails, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "hanzo-zm"
    },
    {
      "title": "Your Job Search Is a State Machine. So Why Are You Tracking It in Your Head?",
      "description": "Developers wouldn't build an application that forgets the state of its transactions every time the...",
      "url": "https://dev.to/jobalchemy/your-job-search-is-a-state-machine-so-why-are-you-tracking-it-in-your-head-516o",
      "tags": "ai, jobalchemy, career, hiring",
      "reactions": 1,
      "comments": 0,
      "reading_time": 4,
      "author": "jobalchemy"
    },
    {
      "title": "I built a 3cm coach that hints before it answers: mock interview practice, hint first",
      "description": "When I practice DSA problems, I keep falling into the same trap: I get stuck, peek at the solution,...",
      "url": "https://dev.to/aibaoliaotian/i-built-a-3cm-coach-that-hints-before-it-answers-mock-interview-practice-hint-first-4c6a",
      "tags": "codinginterview, dsa, programming, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 1,
      "author": "aibaoliaotian"
    }
  ]
}
```

