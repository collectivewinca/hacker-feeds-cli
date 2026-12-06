# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-06 06:24:41 UTC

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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10237,
      "added_stars": 14537,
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
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1929,
      "added_stars": 2930,
      "builtBy": [
        {
          "username": "JLXIA",
          "href": "https://github.com/JLXIA",
          "avatar": "https://avatars.githubusercontent.com/u/43076783"
        },
        {
          "username": "davideast",
          "href": "https://github.com/davideast",
          "avatar": "https://avatars.githubusercontent.com/u/4570265"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "Emp1500",
          "href": "https://github.com/Emp1500",
          "avatar": "https://avatars.githubusercontent.com/u/201552351"
        },
        {
          "username": "dalmaer",
          "href": "https://github.com/dalmaer",
          "avatar": "https://avatars.githubusercontent.com/u/4770"
        }
      ]
    },
    {
      "author": "yc-software",
      "repo": "qm",
      "avatar": "https://github.com/yc-software.png",
      "repo_link": "https://github.com/yc-software/qm",
      "desc": "Multiplayer agent harness for teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2029,
      "added_stars": 530,
      "builtBy": [
        {
          "username": "ReganBell",
          "href": "https://github.com/ReganBell",
          "avatar": "https://avatars.githubusercontent.com/u/5395217"
        },
        {
          "username": "16francej",
          "href": "https://github.com/16francej",
          "avatar": "https://avatars.githubusercontent.com/u/12610835"
        },
        {
          "username": "garrytan",
          "href": "https://github.com/garrytan",
          "avatar": "https://avatars.githubusercontent.com/u/19957"
        },
        {
          "username": "evebouf",
          "href": "https://github.com/evebouf",
          "avatar": "https://avatars.githubusercontent.com/u/103564765"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "forks": 2764,
      "added_stars": 1728,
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
          "username": "ericzakariasson",
          "href": "https://github.com/ericzakariasson",
          "avatar": "https://avatars.githubusercontent.com/u/25622412"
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
      "forks": 1350,
      "added_stars": 2111,
      "builtBy": [
        {
          "username": "i-subham23",
          "href": "https://github.com/i-subham23",
          "avatar": "https://avatars.githubusercontent.com/u/173032156"
        },
        {
          "username": "AbhinRustagi",
          "href": "https://github.com/AbhinRustagi",
          "avatar": "https://avatars.githubusercontent.com/u/55152006"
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
      "author": "toeverything",
      "repo": "AFFiNE",
      "avatar": "https://github.com/toeverything.png",
      "repo_link": "https://github.com/toeverything/AFFiNE",
      "desc": "There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6236,
      "added_stars": 2797,
      "builtBy": [
        {
          "username": "darkskygit",
          "href": "https://github.com/darkskygit",
          "avatar": "https://avatars.githubusercontent.com/u/25152247"
        },
        {
          "username": "pengx17",
          "href": "https://github.com/pengx17",
          "avatar": "https://avatars.githubusercontent.com/u/584378"
        },
        {
          "username": "JimmFly",
          "href": "https://github.com/JimmFly",
          "avatar": "https://avatars.githubusercontent.com/u/102217452"
        },
        {
          "username": "EYHN",
          "href": "https://github.com/EYHN",
          "avatar": "https://avatars.githubusercontent.com/u/13579374"
        }
      ]
    },
    {
      "author": "n8n-io",
      "repo": "nod",
      "avatar": "https://github.com/n8n-io.png",
      "repo_link": "https://github.com/n8n-io/nod",
      "desc": "Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1002,
      "added_stars": 2161,
      "builtBy": [
        {
          "username": "aalises",
          "href": "https://github.com/aalises",
          "avatar": "https://avatars.githubusercontent.com/u/11021461"
        },
        {
          "username": "frstavares",
          "href": "https://github.com/frstavares",
          "avatar": "https://avatars.githubusercontent.com/u/16818300"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "riqwan",
          "href": "https://github.com/riqwan",
          "avatar": "https://avatars.githubusercontent.com/u/5105988"
        },
        {
          "username": "johancutych",
          "href": "https://github.com/johancutych",
          "avatar": "https://avatars.githubusercontent.com/u/5963309"
        }
      ]
    },
    {
      "author": "hieunc229",
      "repo": "mailflare",
      "avatar": "https://github.com/hieunc229.png",
      "repo_link": "https://github.com/hieunc229/mailflare",
      "desc": "Email and Workspace, open-source for Professionals and Teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1594,
      "added_stars": 894,
      "builtBy": [
        {
          "username": "hieunc229",
          "href": "https://github.com/hieunc229",
          "avatar": "https://avatars.githubusercontent.com/u/8464869"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "bobmcdonald0",
          "href": "https://github.com/bobmcdonald0",
          "avatar": "https://avatars.githubusercontent.com/u/266144304"
        },
        {
          "username": "ssthormess",
          "href": "https://github.com/ssthormess",
          "avatar": "https://avatars.githubusercontent.com/u/3892608"
        },
        {
          "username": "cankirca",
          "href": "https://github.com/cankirca",
          "avatar": "https://avatars.githubusercontent.com/u/9063990"
        }
      ]
    },
    {
      "author": "danielmiessler",
      "repo": "LifeOS",
      "avatar": "https://github.com/danielmiessler.png",
      "repo_link": "https://github.com/danielmiessler/LifeOS",
      "desc": "⛰️ LifeOS — The AI-powered Life Operating System that helps you hill climb to wherever you're going.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2598,
      "added_stars": 408,
      "builtBy": [
        {
          "username": "danielmiessler",
          "href": "https://github.com/danielmiessler",
          "avatar": "https://avatars.githubusercontent.com/u/50654"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "christauff",
          "href": "https://github.com/christauff",
          "avatar": "https://avatars.githubusercontent.com/u/1050379"
        },
        {
          "username": "kaimagnus",
          "href": "https://github.com/kaimagnus",
          "avatar": "https://avatars.githubusercontent.com/u/260860065"
        },
        {
          "username": "ksylvan",
          "href": "https://github.com/ksylvan",
          "avatar": "https://avatars.githubusercontent.com/u/1226059"
        }
      ]
    },
    {
      "author": "WhiteTowerAI",
      "repo": "ohmygame",
      "avatar": "https://github.com/WhiteTowerAI.png",
      "repo_link": "https://github.com/WhiteTowerAI/ohmygame",
      "desc": "The open-source studio for making games with AI. Your own one-person game studio. Everything you need to make games with AI, in one app. Game canvas. Bring your own key.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 634,
      "added_stars": 1590,
      "builtBy": [
        {
          "username": "dogxii",
          "href": "https://github.com/dogxii",
          "avatar": "https://avatars.githubusercontent.com/u/106546046"
        },
        {
          "username": "dihuangdh",
          "href": "https://github.com/dihuangdh",
          "avatar": "https://avatars.githubusercontent.com/u/57213566"
        },
        {
          "username": "xinyang6879",
          "href": "https://github.com/xinyang6879",
          "avatar": "https://avatars.githubusercontent.com/u/226252692"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "82228",
          "href": "https://github.com/82228",
          "avatar": "https://avatars.githubusercontent.com/u/178460854"
        }
      ]
    },
    {
      "author": "opengeos",
      "repo": "GeoLibre",
      "avatar": "https://github.com/opengeos.png",
      "repo_link": "https://github.com/opengeos/GeoLibre",
      "desc": "A lightweight, cloud-native GIS platform for visualizing, exploring, and analyzing geospatial data. It runs in the web browser, on the desktop, on mobile, and inside Jupyter notebooks.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1057,
      "added_stars": 313,
      "builtBy": [
        {
          "username": "giswqs",
          "href": "https://github.com/giswqs",
          "avatar": "https://avatars.githubusercontent.com/u/5016453"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "deniial00",
          "href": "https://github.com/deniial00",
          "avatar": "https://avatars.githubusercontent.com/u/67418167"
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
      "forks": 909,
      "added_stars": 265,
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
      "author": "trpc",
      "repo": "trpc",
      "avatar": "https://github.com/trpc.png",
      "repo_link": "https://github.com/trpc/trpc",
      "desc": "🧙‍♀️ Move Fast and Break Nothing. End-to-end typesafe APIs made easy.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1770,
      "added_stars": 176,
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
      "author": "prisma",
      "repo": "orm",
      "avatar": "https://github.com/prisma.png",
      "repo_link": "https://github.com/prisma/orm",
      "desc": "The Prisma ORM: write your application in TypeScript with human-readable queries instead of SQL. Host your database on Prisma Postgres and your app on Prisma Compute.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2662,
      "added_stars": 103,
      "builtBy": [
        {
          "username": "timsuchanek",
          "href": "https://github.com/timsuchanek",
          "avatar": "https://avatars.githubusercontent.com/u/1094804"
        },
        {
          "username": "prisma-bot",
          "href": "https://github.com/prisma-bot",
          "avatar": "https://avatars.githubusercontent.com/u/52275815"
        },
        {
          "username": "Jolg42",
          "href": "https://github.com/Jolg42",
          "avatar": "https://avatars.githubusercontent.com/u/1328733"
        },
        {
          "username": "nikolasburk",
          "href": "https://github.com/nikolasburk",
          "avatar": "https://avatars.githubusercontent.com/u/4058327"
        }
      ]
    },
    {
      "author": "firecrawl",
      "repo": "firecrawl",
      "avatar": "https://github.com/firecrawl.png",
      "repo_link": "https://github.com/firecrawl/firecrawl",
      "desc": "Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11648,
      "added_stars": 5254,
      "builtBy": [
        {
          "username": "nickscamara",
          "href": "https://github.com/nickscamara",
          "avatar": "https://avatars.githubusercontent.com/u/20311743"
        },
        {
          "username": "mogery",
          "href": "https://github.com/mogery",
          "avatar": "https://avatars.githubusercontent.com/u/66118807"
        },
        {
          "username": "rafaelsideguide",
          "href": "https://github.com/rafaelsideguide",
          "avatar": "https://avatars.githubusercontent.com/u/150964962"
        },
        {
          "username": "abimaelmartell",
          "href": "https://github.com/abimaelmartell",
          "avatar": "https://avatars.githubusercontent.com/u/1450169"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "alexgreensh",
      "repo": "anidoodle",
      "avatar": "https://github.com/alexgreensh.png",
      "repo_link": "https://github.com/alexgreensh/anidoodle",
      "desc": "Art and animation, written as code. Illustrations, loops, interactive web art, launch-videos and scored films in dozens of styles, identical on every render.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 249,
      "added_stars": 638,
      "builtBy": [
        {
          "username": "alexgreensh",
          "href": "https://github.com/alexgreensh",
          "avatar": "https://avatars.githubusercontent.com/u/210140430"
        },
        {
          "username": "giovani-junior-dev",
          "href": "https://github.com/giovani-junior-dev",
          "avatar": "https://avatars.githubusercontent.com/u/46033923"
        },
        {
          "username": "kuishou68",
          "href": "https://github.com/kuishou68",
          "avatar": "https://avatars.githubusercontent.com/u/54054995"
        },
        {
          "username": "alexgr-agent",
          "href": "https://github.com/alexgr-agent",
          "avatar": "https://avatars.githubusercontent.com/u/327019954"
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
      "forks": 567,
      "added_stars": 476,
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
      "author": "Infisical",
      "repo": "infisical",
      "avatar": "https://github.com/Infisical.png",
      "repo_link": "https://github.com/Infisical/infisical",
      "desc": "Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2731,
      "added_stars": 738,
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
          "username": "sheensantoscapadngan",
          "href": "https://github.com/sheensantoscapadngan",
          "avatar": "https://avatars.githubusercontent.com/u/65645666"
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
      "author": "jiwoochris",
      "repo": "artex-global",
      "avatar": "https://github.com/jiwoochris.png",
      "repo_link": "https://github.com/jiwoochris/artex-global",
      "desc": "Global edition of ARTEX — an LLM multi-agent autonomous penetration-testing framework. English default, switchable to Korean/Chinese/Spanish/Japanese. For authorized, defensive and detection use only. (upstream: Autumn-27/ARTEX, AGPL-3.0)",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4405,
      "added_stars": 3274,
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
      "forks": 9520,
      "added_stars": 788,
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
      "author": "opensandbox-group",
      "repo": "OpenSandbox",
      "avatar": "https://github.com/opensandbox-group.png",
      "repo_link": "https://github.com/opensandbox-group/OpenSandbox",
      "desc": "Secure, Fast, and Extensible Sandbox runtime for AI agents.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1782,
      "added_stars": 1764,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15084,
      "added_stars": 1037,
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
      "author": "yetone",
      "repo": "magpie",
      "avatar": "https://github.com/yetone.png",
      "repo_link": "https://github.com/yetone/magpie",
      "desc": "Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… When one runs out, the next takes over.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4259,
      "added_stars": 16153,
      "builtBy": [
        {
          "username": "yetone",
          "href": "https://github.com/yetone",
          "avatar": "https://avatars.githubusercontent.com/u/1206493"
        },
        {
          "username": "qq01-hub",
          "href": "https://github.com/qq01-hub",
          "avatar": "https://avatars.githubusercontent.com/u/86464031"
        },
        {
          "username": "ggbdpq",
          "href": "https://github.com/ggbdpq",
          "avatar": "https://avatars.githubusercontent.com/u/67929842"
        },
        {
          "username": "yinwu01",
          "href": "https://github.com/yinwu01",
          "avatar": "https://avatars.githubusercontent.com/u/71250493"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "forks": 7339,
      "added_stars": 7934,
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
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3649,
      "added_stars": 1758,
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
      "author": "agent-substrate",
      "repo": "substrate",
      "avatar": "https://github.com/agent-substrate.png",
      "repo_link": "https://github.com/agent-substrate/substrate",
      "desc": "Agent Substrate: the core system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 990,
      "added_stars": 2751,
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
      "author": "google-gemini",
      "repo": "gemini-api-cli",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-api-cli",
      "desc": "An (experimental) CLI for the Gemini API",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 346,
      "added_stars": 4533,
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
      "forks": 6344,
      "added_stars": 639,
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
      "author": "docker",
      "repo": "compose",
      "avatar": "https://github.com/docker.png",
      "repo_link": "https://github.com/docker/compose",
      "desc": "Define and run multi-container applications with Docker",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6080,
      "added_stars": 1792,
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
      "author": "getarcaneapp",
      "repo": "arcane",
      "avatar": "https://github.com/getarcaneapp.png",
      "repo_link": "https://github.com/getarcaneapp/arcane",
      "desc": "Modern Docker Management, Designed for Everyone",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 568,
      "added_stars": 2718,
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
          "username": "GiulioSavini",
          "href": "https://github.com/GiulioSavini",
          "avatar": "https://avatars.githubusercontent.com/u/180265839"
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
      "forks": 578,
      "added_stars": 3385,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19429,
      "added_stars": 4187,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "Shared task board where people and AI coding agents work as teammates. Source-available, self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7800,
      "added_stars": 4449,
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
      "author": "gitleaks",
      "repo": "gitleaks",
      "avatar": "https://github.com/gitleaks.png",
      "repo_link": "https://github.com/gitleaks/gitleaks",
      "desc": "Find secrets with Gitleaks 🔑",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2451,
      "added_stars": 928,
      "builtBy": [
        {
          "username": "zricethezav",
          "href": "https://github.com/zricethezav",
          "avatar": "https://avatars.githubusercontent.com/u/15034943"
        },
        {
          "username": "rgmz",
          "href": "https://github.com/rgmz",
          "avatar": "https://avatars.githubusercontent.com/u/32133502"
        },
        {
          "username": "w0rmr1d3r",
          "href": "https://github.com/w0rmr1d3r",
          "avatar": "https://avatars.githubusercontent.com/u/20722014"
        },
        {
          "username": "bryanbeverly",
          "href": "https://github.com/bryanbeverly",
          "avatar": "https://avatars.githubusercontent.com/u/1050885"
        },
        {
          "username": "petegallagher",
          "href": "https://github.com/petegallagher",
          "avatar": "https://avatars.githubusercontent.com/u/688331"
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
      "forks": 6756,
      "added_stars": 611,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1001,
      "added_stars": 1091,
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
      "author": "dsx-ai-factory",
      "repo": "nvke",
      "avatar": "https://github.com/dsx-ai-factory.png",
      "repo_link": "https://github.com/dsx-ai-factory/nvke",
      "desc": "NVIDIA Kubernetes Engine (NVKE). A management plane for GPU Kubernetes on bare metal.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 188,
      "added_stars": 1202,
      "builtBy": [
        {
          "username": "dims",
          "href": "https://github.com/dims",
          "avatar": "https://avatars.githubusercontent.com/u/23304"
        },
        {
          "username": "TerryHowe",
          "href": "https://github.com/TerryHowe",
          "avatar": "https://avatars.githubusercontent.com/u/104113"
        },
        {
          "username": "danbudris",
          "href": "https://github.com/danbudris",
          "avatar": "https://avatars.githubusercontent.com/u/11739241"
        },
        {
          "username": "lia-campbell",
          "href": "https://github.com/lia-campbell",
          "avatar": "https://avatars.githubusercontent.com/u/200289150"
        },
        {
          "username": "jedimt",
          "href": "https://github.com/jedimt",
          "avatar": "https://avatars.githubusercontent.com/u/10234760"
        }
      ]
    },
    {
      "author": "trufflesecurity",
      "repo": "trufflehog",
      "avatar": "https://github.com/trufflesecurity.png",
      "repo_link": "https://github.com/trufflesecurity/trufflehog",
      "desc": "Find, verify, and analyze leaked credentials",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2840,
      "added_stars": 1052,
      "builtBy": [
        {
          "username": "lonmarsDev",
          "href": "https://github.com/lonmarsDev",
          "avatar": "https://avatars.githubusercontent.com/u/28698778"
        },
        {
          "username": "roxanne-tampus",
          "href": "https://github.com/roxanne-tampus",
          "avatar": "https://avatars.githubusercontent.com/u/51393035"
        },
        {
          "username": "ahrav",
          "href": "https://github.com/ahrav",
          "avatar": "https://avatars.githubusercontent.com/u/21311841"
        },
        {
          "username": "dustin-decker",
          "href": "https://github.com/dustin-decker",
          "avatar": "https://avatars.githubusercontent.com/u/6031416"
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24017,
      "added_stars": 17641,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7540,
      "added_stars": 14560,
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
      "forks": 6731,
      "added_stars": 13168,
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
      "forks": 8781,
      "added_stars": 6332,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1132,
      "added_stars": 9887,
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
      "author": "sherlock-project",
      "repo": "sherlock",
      "avatar": "https://github.com/sherlock-project.png",
      "repo_link": "https://github.com/sherlock-project/sherlock",
      "desc": "Hunt down social media accounts by username across social networks",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 13763,
      "added_stars": 25862,
      "builtBy": [
        {
          "username": "sdushantha",
          "href": "https://github.com/sdushantha",
          "avatar": "https://avatars.githubusercontent.com/u/27065646"
        },
        {
          "username": "hoadlck",
          "href": "https://github.com/hoadlck",
          "avatar": "https://avatars.githubusercontent.com/u/1666888"
        },
        {
          "username": "ppfeister",
          "href": "https://github.com/ppfeister",
          "avatar": "https://avatars.githubusercontent.com/u/33327613"
        },
        {
          "username": "TheYahya",
          "href": "https://github.com/TheYahya",
          "avatar": "https://avatars.githubusercontent.com/u/15307244"
        },
        {
          "username": "Czechball",
          "href": "https://github.com/Czechball",
          "avatar": "https://avatars.githubusercontent.com/u/13371865"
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
      "forks": 1549,
      "added_stars": 6238,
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
          "username": "Max-Reisinger",
          "href": "https://github.com/Max-Reisinger",
          "avatar": "https://avatars.githubusercontent.com/u/84220930"
        }
      ]
    },
    {
      "author": "google",
      "repo": "elephant-goldfish-model",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/elephant-goldfish-model",
      "desc": "Open-source plugin for designing and reviewing software with agents",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1878,
      "added_stars": 13183,
      "builtBy": [
        {
          "username": "n3wth",
          "href": "https://github.com/n3wth",
          "avatar": "https://avatars.githubusercontent.com/u/5912894"
        },
        {
          "username": "briansuchy",
          "href": "https://github.com/briansuchy",
          "avatar": "https://avatars.githubusercontent.com/u/329134269"
        },
        {
          "username": "eewing314",
          "href": "https://github.com/eewing314",
          "avatar": "https://avatars.githubusercontent.com/u/22433831"
        },
        {
          "username": "briansuchy-goog",
          "href": "https://github.com/briansuchy-goog",
          "avatar": "https://avatars.githubusercontent.com/u/270992383"
        }
      ]
    },
    {
      "author": "ZhuLinsen",
      "repo": "daily_stock_analysis",
      "avatar": "https://github.com/ZhuLinsen.png",
      "repo_link": "https://github.com/ZhuLinsen/daily_stock_analysis",
      "desc": "LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。 LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 59549,
      "added_stars": 8847,
      "builtBy": [
        {
          "username": "ZhuLinsen",
          "href": "https://github.com/ZhuLinsen",
          "avatar": "https://avatars.githubusercontent.com/u/42829555"
        },
        {
          "username": "massif-01",
          "href": "https://github.com/massif-01",
          "avatar": "https://avatars.githubusercontent.com/u/176381099"
        },
        {
          "username": "freesme",
          "href": "https://github.com/freesme",
          "avatar": "https://avatars.githubusercontent.com/u/56824280"
        },
        {
          "username": "Activer007",
          "href": "https://github.com/Activer007",
          "avatar": "https://avatars.githubusercontent.com/u/30621586"
        },
        {
          "username": "birdxs",
          "href": "https://github.com/birdxs",
          "avatar": "https://avatars.githubusercontent.com/u/36181736"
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
      "forks": 1769,
      "added_stars": 13148,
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
      "forks": 16794,
      "added_stars": 14215,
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
          "username": "ia-abatista",
          "href": "https://github.com/ia-abatista",
          "avatar": "https://avatars.githubusercontent.com/u/231322256"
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
      "forks": 10062,
      "added_stars": 11039,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6112,
      "added_stars": 12419,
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
          "username": "warp-agent",
          "href": "https://github.com/warp-agent",
          "avatar": "https://avatars.githubusercontent.com/u/243858445"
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
      "forks": 1906,
      "added_stars": 7299,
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
      "author": "anthropics",
      "repo": "claude-quickstarts",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-quickstarts",
      "desc": "A collection of projects designed to help developers quickly get started with building deployable applications using the Claude API",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3634,
      "added_stars": 3033,
      "builtBy": [
        {
          "username": "cj-ant",
          "href": "https://github.com/cj-ant",
          "avatar": "https://avatars.githubusercontent.com/u/286490957"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "x5a",
          "href": "https://github.com/x5a",
          "avatar": "https://avatars.githubusercontent.com/u/4421754"
        },
        {
          "username": "alexalbertt",
          "href": "https://github.com/alexalbertt",
          "avatar": "https://avatars.githubusercontent.com/u/34638987"
        },
        {
          "username": "zealoushacker",
          "href": "https://github.com/zealoushacker",
          "avatar": "https://avatars.githubusercontent.com/u/346275"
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
      "forks": 2491,
      "added_stars": 2965,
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
      "forks": 3455,
      "added_stars": 4122,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1812,
      "added_stars": 4073,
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
      "author": "PostHog",
      "repo": "posthog",
      "avatar": "https://github.com/PostHog.png",
      "repo_link": "https://github.com/PostHog/posthog",
      "desc": "🦔 PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3780,
      "added_stars": 818,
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
    }
  ]
}
- Fetching feeds...
{
  "source": "echojs",
  "sort": "latest",
  "items": [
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
    },
    {
      "title": "Auto Agent Protocol (MCP, A2A, PAP are under the hood)",
      "url": "https://github.com/auto-agent-protocol/auto-agent-protocol",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-19T11:02:05.000Z"
    },
    {
      "title": "From Singletons to Dependency Injection in React",
      "url": "https://reactdevelopment.substack.com/p/from-singletons-to-dependency-injection",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-18T08:27:40.000Z"
    },
    {
      "title": "JavaScript Geometry Orthogonalize library",
      "url": "https://github.com/stefanocudini/orthogonalize-js",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-17T11:04:36.000Z"
    },
    {
      "title": "Sometimes three boring statements beats one clever expression",
      "url": "https://allthingssmitty.com/2026/11/16/sometimes-three-boring-statements-beat-one-clever-expression/",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-16T14:10:45.000Z"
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
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 99,
      "comments": 60,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Her AI Studio's year-end fundraiser is live, and we'd love your help!",
      "description": "Back in June, @jenlooper announced a new nonprofit called Her AI Studio. I left a comment saying I'd...",
      "url": "https://dev.to/heraistudio/her-ai-studios-year-end-fundraiser-is-live-and-wed-love-your-help-25ha",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 73,
      "comments": 4,
      "reading_time": 2,
      "author": "jess"
    },
    {
      "title": "Congrats to November's MLH x DEV Writing Challenge Winner!",
      "description": "November's MLH x DEV Writing Challenge is a wrap! This is our way of celebrating MLH hackers who take...",
      "url": "https://dev.to/devteam/congrats-to-novembers-mlh-x-dev-writing-challenge-winner-293e",
      "tags": "devchallenge, mlhacks, hackathon",
      "reactions": 67,
      "comments": 7,
      "reading_time": 1,
      "author": "heyitsjem"
    },
    {
      "title": "Has an AI Agent Ever Deleted Your Data? Tell Us What Happened",
      "description": "Hi friends! 👋  Raise your hand if an AI agent has ever done something to your data that made your...",
      "url": "https://dev.to/codenewbie/has-an-ai-agent-ever-deleted-your-data-tell-us-what-happened-4j9a",
      "tags": "codenewbie, ai, beginners, database",
      "reactions": 23,
      "comments": 9,
      "reading_time": 3,
      "author": "lolocoding"
    },
    {
      "title": "Gemma 4 E2B on an Intel Iris Xe Laptop: Vulkan, SYCL, OpenVINO or the CPU?",
      "description": "llama.cpp has three ways onto an Intel integrated GPU: Vulkan, SYCL and OpenVINO. On a Core i5-1335U laptop with 8 GiB of RAM, Vulkan and OpenVINO read prompts at about 360 tokens a second and generate at about 20.7, SYCL trails both. Serve on Vulkan: across three 13th-generation laptops the GPU reads prompts 3.66x to 5.22x faster than the CPU and generates at 0.77x to 1.18x the CPU's speed.",
      "url": "https://dev.to/gde/gemma-4-e2b-on-an-intel-iris-xe-laptop-vulkan-sycl-openvino-or-the-cpu-437f",
      "tags": "gemma, intel, vulkan, llm",
      "reactions": 19,
      "comments": 0,
      "reading_time": 15,
      "author": "xbill"
    },
    {
      "title": "Building AI Better and Building Better AI, One Cyberdeck at a Time",
      "description": "Hello, all! Been a while. There's a reason for that...I've been busy standing up a nonprofit! And...",
      "url": "https://dev.to/heraistudio/building-ai-better-and-building-better-ai-one-cyberdeck-at-a-time-1pnc",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 19,
      "comments": 1,
      "reading_time": 4,
      "author": "jenlooper"
    },
    {
      "title": "Take the DEV and MLH Developer Census for a chance to win a laptop 💻 🎊",
      "description": "We're bringing DEV and Major League Hacking (MLH) together for the Developer Census, and we're...",
      "url": "https://blog.mlh.com/take-the-dev-and-mlh-developer-census-for-a-chance-to-win-a-laptop-53k0",
      "tags": "discuss, data",
      "reactions": 17,
      "comments": 1,
      "reading_time": 3,
      "author": "matthewrevell"
    },
    {
      "title": "Run Any PyTorch LLM Natively on Google TPUs: A Zero-to-Hero Guide to TorchTPU (Part 1)",
      "description": "Run standard PyTorch and HuggingFace LLMs directly on Google Cloud TPUs using TorchTPU (torch.device('tpu')) with zero JAX wrappers. Includes execution mode benchmarks, MXU precision parity, bounded dynamism, and 36x faster StaticCache decoding on Colab TPU.",
      "url": "https://dev.to/gde/run-any-pytorch-llm-natively-on-google-tpus-a-zero-to-hero-guide-to-torchtpu-part-1-3hj7",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 10,
      "comments": 0,
      "reading_time": 10,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "Pre-Train Transformers & Fine-Tune HuggingFace LLMs with LoRA on Native PyTorch TPUs (Part 2)",
      "description": "Pre-train a modern Causal Transformer from scratch with activation checkpointing, 10.2x lower HBM chunked cross-entropy, and SingleTraceTrainer (AdamW & Muon), then fine-tune Qwen3-0.6B with native PyTorch PEFT LoRA at 20,511 tok/s on Colab TPU.",
      "url": "https://dev.to/gde/pre-train-transformers-fine-tune-huggingface-llms-with-lora-on-native-pytorch-tpus-part-2-16fj",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 10,
      "comments": 0,
      "reading_time": 8,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "Post-Training Alignment (DPO) & Live Online GRPO Reinforcement Learning on TPUs with TorchTPU (Part 3)",
      "description": "Run static-shape compiled Direct Preference Optimization (DPO) and live online Group Relative Policy Optimization (GRPO) RL on a single 16 GiB Colab TPU (0.0% -> 96.9% math accuracy, 0 recompiles), plus Disaggregated TPU Pod RL with VeRL + vllm-torchtpu + TorchTitan.",
      "url": "https://dev.to/gde/post-training-alignment-dpo-live-online-grpo-reinforcement-learning-on-tpus-with-torchtpu-part-p27",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 9,
      "comments": 0,
      "reading_time": 7,
      "author": "ahmed_elnaggar"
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
      "title": "Aseprite Model Maker 3D",
      "url": "https://puszke.itch.io/asepritemodelmaker",
      "score": 1,
      "comments": 0,
      "tags": [
        "art",
        "games"
      ],
      "id": "lzzjns"
    },
    {
      "title": "Pico, the world's fastest JavaScript signals library",
      "url": "https://isograph.dev/blog/2026/12/03/building-the-worlds-fastest-signals-library/",
      "score": -1,
      "comments": 0,
      "tags": [
        "javascript"
      ],
      "id": "bi555h"
    },
    {
      "title": "Why we fail to build software",
      "url": "https://www.youtube.com/watch?v=vwCx2FraWYg",
      "score": 1,
      "comments": 0,
      "tags": [
        "practices",
        "video"
      ],
      "id": "q13ncs"
    },
    {
      "title": "NixOS deployment tool Colmena 0.6.0 released",
      "url": "https://discourse.nixos.org/t/colmena-0-6-0-released/81681",
      "score": 6,
      "comments": 2,
      "tags": [
        "devops",
        "nix"
      ],
      "id": "z7o2fl"
    },
    {
      "title": "Minisign 2 is here",
      "url": "https://00f.net/2026/12/04/minisign2/",
      "score": 35,
      "comments": 6,
      "tags": [
        "cryptography"
      ],
      "id": "iczq80"
    },
    {
      "title": "addEventListener discards duplicates",
      "url": "https://devblogs.microsoft.com/oldnewthing/20261204-32/?p=112926/",
      "score": 12,
      "comments": 3,
      "tags": [
        "javascript",
        "web"
      ],
      "id": "oxoqmc"
    },
    {
      "title": "Joint statement from Anthropic and OpenAI on recent advances in cryptography",
      "url": "https://www.anthropic.com/news/joint-statement-cryptography",
      "score": 2,
      "comments": 3,
      "tags": [
        "cryptography"
      ],
      "id": "nnchwg"
    },
    {
      "title": "Metronomes in JavaScript (2019)",
      "url": "https://meowni.ca/posts/metronomes/",
      "score": 6,
      "comments": 2,
      "tags": [
        "javascript",
        "web"
      ],
      "id": "kywhgy"
    },
    {
      "title": "Cryptography changes in OpenSSH",
      "url": "https://undeadly.org/cgi?action=article&sid=20261205121940",
      "score": 5,
      "comments": 0,
      "tags": [
        "cryptography",
        "security"
      ],
      "id": "mcukgc"
    },
    {
      "title": "Capitulation Address: Realise Software for Social Need",
      "url": "https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html",
      "score": 9,
      "comments": 0,
      "tags": [
        "culture"
      ],
      "id": "0ltzfu"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "gmays",
      "descendants": 25,
      "id": 50780836,
      "kids": [
        50781446,
        50781191,
        50781243,
        50781009,
        50781267,
        50781277,
        50781127,
        50781395,
        50781174,
        50781329,
        50781385,
        50781249,
        50781242,
        50781176
      ],
      "score": 116,
      "time": 1796529836,
      "title": "MAI Transcribe 2.5: The new frontier of speech recognition",
      "type": "story",
      "url": "https://microsoft.ai/news/mai-transcribe-2-5/"
    },
    {
      "by": "aghuang",
      "descendants": 711,
      "id": 50775641,
      "kids": [
        50775928,
        50776242,
        50776089,
        50776808,
        50778148,
        50777571,
        50775965,
        50776421,
        50776300,
        50776748,
        50776968,
        50777771,
        50775940,
        50776001,
        50776870,
        50776207,
        50780811,
        50775807,
        50776264,
        50781107,
        50777725,
        50777437,
        50777096,
        50778428,
        50776534,
        50779466,
        50781158,
        50780234,
        50778015,
        50777219,
        50776668,
        50776445,
        50778907,
        50781152,
        50775966,
        50776352,
        50778963,
        50776311,
        50777456,
        50775861,
        50775694,
        50777744,
        50776062,
        50775887,
        50776310,
        50775862,
        50775830,
        50776018,
        50776025,
        50775899,
        50777028,
        50779863,
        50775813,
        50776491,
        50775811,
        50776423,
        50780797,
        50778836,
        50775865,
        50776624,
        50777897,
        50776214,
        50776942,
        50777582,
        50778112,
        50777885,
        50780106,
        50776959,
        50778159,
        50777357,
        50776871,
        50778800,
        50778386,
        50776705,
        50776728,
        50775879,
        50776058,
        50776643,
        50777321,
        50779807,
        50776687,
        50776570,
        50778227,
        50776134,
        50777433,
        50776289,
        50777332,
        50778627,
        50776042,
        50778491,
        50776878,
        50777758,
        50775761,
        50777418,
        50776105,
        50777818,
        50778263,
        50777186,
        50777555,
        50777438,
        50775839,
        50777131,
        50777784,
        50775660,
        50777125,
        50776007,
        50775937,
        50775934,
        50776121,
        50775871,
        50780731,
        50776565,
        50775875,
        50776306,
        50775819,
        50775691,
        50776816,
        50779387,
        50776312,
        50776209,
        50776022,
        50776067,
        50776003,
        50776327,
        50781413,
        50777444,
        50777473,
        50777460,
        50778519,
        50775868,
        50777233,
        50777191,
        50780592,
        50777228,
        50777226,
        50777198,
        50776195,
        50776543,
        50775872,
        50777195,
        50777208,
        50777222,
        50777223,
        50777213,
        50777187,
        50777209,
        50777215
      ],
      "score": 1039,
      "text": "<a href=\"https:&#x2F;&#x2F;openai.com&#x2F;index&#x2F;joint-statement-recent-advances-cryptography&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;openai.com&#x2F;index&#x2F;joint-statement-recent-advances-cry...</a>",
      "time": 1796491351,
      "title": "Joint statement from Anthropic and OpenAI on recent advances in cryptography",
      "type": "story",
      "url": "https://www.anthropic.com/news/joint-statement-cryptography"
    },
    {
      "by": "weeha",
      "descendants": 1,
      "id": 50781297,
      "kids": [
        50781468
      ],
      "score": 16,
      "time": 1796535438,
      "title": "OpenSSH adds support for composite ML-DSA 87 / ECDSA p384",
      "type": "story",
      "url": "https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94"
    },
    {
      "by": "rexbee",
      "descendants": 25,
      "id": 50780204,
      "kids": [
        50781216,
        50781111,
        50781371,
        50781290,
        50781341,
        50780882
      ],
      "score": 79,
      "time": 1796523252,
      "title": "Gaia unveils two-billion-star map of our galaxy and beyond",
      "type": "story",
      "url": "https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond"
    },
    {
      "by": "tosh",
      "descendants": 76,
      "id": 50779419,
      "kids": [
        50780303,
        50779783,
        50779949,
        50780543,
        50780338,
        50780039,
        50780070,
        50780955,
        50780448,
        50779594,
        50780665,
        50780855,
        50780332,
        50781058,
        50779876,
        50779980,
        50779661,
        50780817,
        50780317,
        50780341,
        50779637,
        50779715,
        50780657,
        50780024,
        50780814,
        50780208,
        50781421,
        50781348,
        50781047,
        50780832,
        50780777,
        50781014,
        50780845,
        50780263,
        50780377,
        50780295,
        50780691,
        50779888,
        50780645,
        50779894,
        50780825
      ],
      "score": 229,
      "time": 1796515588,
      "title": "The bitter lesson for agent memory",
      "type": "story",
      "url": "https://hatchery.build/blog/the-bitter-lesson-for-agent-memory"
    },
    {
      "by": "oleksg",
      "descendants": 38,
      "id": 50778976,
      "kids": [
        50780142,
        50780420,
        50780771,
        50780938,
        50780205,
        50780404,
        50781221,
        50780792,
        50780599,
        50781263,
        50781316,
        50780086,
        50780161,
        50781057,
        50781093,
        50780898,
        50780449,
        50780603
      ],
      "score": 132,
      "time": 1796512383,
      "title": "I gave Claude a $100 drone and some instructions",
      "type": "story",
      "url": "https://oleksgorpynich.com/blog/claude-drone"
    },
    {
      "by": "gregsadetsky",
      "descendants": 16,
      "id": 50780145,
      "kids": [
        50781439,
        50780310,
        50780602,
        50781319,
        50780490,
        50780361,
        50781118,
        50781068,
        50780389
      ],
      "score": 92,
      "time": 1796522592,
      "title": "Open Music Theory",
      "type": "story",
      "url": "https://viva.pressbooks.pub/openmusictheory/"
    },
    {
      "by": "starkparker",
      "descendants": 48,
      "id": 50778049,
      "kids": [
        50778749,
        50779710,
        50781074,
        50779422,
        50778617,
        50778450,
        50780044,
        50779649,
        50778829,
        50779480,
        50781109,
        50779428,
        50779506,
        50779264,
        50779287,
        50781368,
        50778489,
        50779484,
        50779652,
        50778528,
        50778984,
        50779541,
        50781365,
        50778527,
        50778485
      ],
      "score": 258,
      "time": 1796506311,
      "title": "OpenBridge, a modern standard for industrial UIs",
      "type": "story",
      "url": "https://www.openbridge.no"
    },
    {
      "by": "tomrod",
      "descendants": 2,
      "id": 50780294,
      "kids": [
        50780969,
        50781278
      ],
      "score": 48,
      "time": 1796524200,
      "title": "Plato's Key-a rotation and a global scale let an LLM use other's representations",
      "type": "story",
      "url": "https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key"
    },
    {
      "by": "tobr",
      "descendants": 1,
      "id": 50727227,
      "kids": [
        50781119
      ],
      "score": 25,
      "time": 1796205916,
      "title": "Two-Photon Mesoscope",
      "type": "story",
      "url": "https://github.com/benkrasnow/Two_photon_mesoscope"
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
      "title": "What Becoming a Developer Taught Me",
      "description": "Overview   This isn't a tutorial. There's no code to copy and nothing to install. What...",
      "url": "https://dev.to/startupcafe/what-becoming-a-developer-taught-me-46m7",
      "tags": "career, beginners, motivation, discuss",
      "reactions": 28,
      "comments": 2,
      "reading_time": 5,
      "author": "dvalin99"
    },
    {
      "title": "AI's 2026 on one page: the record IPO, the trillion-dollar stock crash, the 80-year maths problem a machine solved. Every box opens into a sourced story.\r\n\r\nhttps://ai-wrapped.site\r\n\r\nWhich story did I miss?",
      "description": "AI...",
      "url": "https://dev.to/arun_kt_bb670b3a571f5efd8/ais-2026-on-one-page-the-record-ipo-the-trillion-dollar-stock-crash-the-80-year-maths-problem-a-35d9",
      "tags": "ai, career, discuss, news",
      "reactions": 1,
      "comments": 0,
      "reading_time": 1,
      "author": "arun_kt_bb670b3a571f5efd8"
    },
    {
      "title": "Pessimism or optimism",
      "description": "A room with one door, and two ways to miss it.",
      "url": "https://dev.to/leksat/pessimism-or-optimism-2ip",
      "tags": "career, mentalhealth, productivity, ai",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "leksat"
    },
    {
      "title": "CompTIA Security+ SY0-801 (V8): Exam Format, Domains and 8 Free Practice Questions",
      "description": "Security+ V8 (SY0-801) launched on 17 November 2026: up to 90 questions, 90 minutes, pass at 750/900, 5 domains including AI risks. Plus 8 original practice questions with every option explained.",
      "url": "https://dev.to/getnivaro/comptia-security-sy0-801-v8-exam-format-domains-and-8-free-practice-questions-amp",
      "tags": "security, cybersecurity, certification, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "getnivaro"
    },
    {
      "title": "Calculating Cloud & Data Certification Costs in India (Handling USD Pricing + 18% GST Cleanly)",
      "description": "Many Indian developers preparing for Microsoft Azure, AWS, Databricks, or SAP global certifications...",
      "url": "https://dev.to/technical_worldofaditya/calculating-cloud-data-certification-costs-in-india-handling-usd-pricing-18-gst-cleanly-4mo9",
      "tags": "devops, india, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "technical_worldofaditya"
    },
    {
      "title": "I Gave 62 Tasks to Machines. Here Is What Compute Actually Eats.",
      "description": "The Pain: Everyone has heard that AI will replace part of the work. The problem is the sentence is...",
      "url": "https://dev.to/weiwuji/i-gave-62-tasks-to-machines-here-is-what-compute-actually-eats-577k",
      "tags": "ai, automation, productivity, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "weiwuji"
    },
    {
      "title": "AIP-C01 Practice Questions (2026): 8 AWS Generative AI Developer Pro Questions with Explanations",
      "description": "AIP-C01 facts (75 questions, 180 minutes, 750 to pass), the 5 domain weights, what to study first, and 8 original practice questions with every option explained.",
      "url": "https://dev.to/getnivaro/aip-c01-practice-questions-2026-8-aws-generative-ai-developer-pro-questions-with-explanations-20oi",
      "tags": "aws, ai, certification, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 9,
      "author": "getnivaro"
    },
    {
      "title": "PDF vs DOCX Resume: Which File Format ATS Parses Best",
      "description": "PDF vs DOCX resume: which file format ATS parses best, a 2-minute copy-paste test for your file, when Word is safer, and a checklist before you upload.",
      "url": "https://dev.to/muhammadalimughal/pdf-vs-docx-resume-which-file-format-ats-parses-best-19fn",
      "tags": "career, resume, jobsearch, beginners",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "muhammadalimughal"
    },
    {
      "title": "ISACA CCS Exam (Certified Cybersecurity Specialist): Format, Domains and 8 Free Practice Questions",
      "description": "Everything about the new ISACA CCS exam in one place: 120 questions, 3.5 hours, 3 domains, registration from 5 January 2027, plus 8 original practice questions with every option explained.",
      "url": "https://dev.to/getnivaro/isaca-ccs-exam-certified-cybersecurity-specialist-format-domains-and-8-free-practice-questions-1688",
      "tags": "cybersecurity, security, certification, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "getnivaro"
    },
    {
      "title": "MLA-C02 Practice Questions (2026): 8 Exam-Style Questions with Full Explanations",
      "description": "MLA-C02 beta facts (85 questions, 170 minutes), the 4 domain weights, what changed from MLA-C01, and 8 original practice questions with every option explained.",
      "url": "https://dev.to/getnivaro/mla-c02-practice-questions-2026-8-exam-style-questions-with-full-explanations-4jgc",
      "tags": "aws, machinelearning, certification, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "getnivaro"
    }
  ]
}
```

