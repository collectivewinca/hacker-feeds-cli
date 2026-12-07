# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-07 06:35:39 UTC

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
      "forks": 10378,
      "added_stars": 15240,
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
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1479,
      "added_stars": 3232,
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
      "author": "yc-software",
      "repo": "qm",
      "avatar": "https://github.com/yc-software.png",
      "repo_link": "https://github.com/yc-software/qm",
      "desc": "Multiplayer agent harness for teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2036,
      "added_stars": 405,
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
      "forks": 2786,
      "added_stars": 1798,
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
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1945,
      "added_stars": 2853,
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
      "author": "toeverything",
      "repo": "AFFiNE",
      "avatar": "https://github.com/toeverything.png",
      "repo_link": "https://github.com/toeverything/AFFiNE",
      "desc": "There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6235,
      "added_stars": 2417,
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
      "author": "WhiteTowerAI",
      "repo": "ohmygame",
      "avatar": "https://github.com/WhiteTowerAI.png",
      "repo_link": "https://github.com/WhiteTowerAI/ohmygame",
      "desc": "The open-source studio for making games with AI. Your own one-person game studio. Everything you need to make games with AI, in one app. Game canvas. Bring your own key.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 648,
      "added_stars": 1720,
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
      "forks": 1066,
      "added_stars": 194,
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
      "author": "WhiskeySockets",
      "repo": "Baileys",
      "avatar": "https://github.com/WhiskeySockets.png",
      "repo_link": "https://github.com/WhiskeySockets/Baileys",
      "desc": "Socket-based TS/JavaScript API for WhatsApp Web",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3589,
      "added_stars": 116,
      "builtBy": [
        {
          "username": "adiwajshing",
          "href": "https://github.com/adiwajshing",
          "avatar": "https://avatars.githubusercontent.com/u/8328864"
        },
        {
          "username": "purpshell",
          "href": "https://github.com/purpshell",
          "avatar": "https://avatars.githubusercontent.com/u/52720753"
        },
        {
          "username": "jlucaso1",
          "href": "https://github.com/jlucaso1",
          "avatar": "https://avatars.githubusercontent.com/u/55464917"
        },
        {
          "username": "edgardmessias",
          "href": "https://github.com/edgardmessias",
          "avatar": "https://avatars.githubusercontent.com/u/1530997"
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
      "forks": 913,
      "added_stars": 240,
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
      "author": "danielmiessler",
      "repo": "LifeOS",
      "avatar": "https://github.com/danielmiessler.png",
      "repo_link": "https://github.com/danielmiessler/LifeOS",
      "desc": "⛰️ LifeOS — The AI-powered Life Operating System that helps you hill climb to wherever you're going.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2603,
      "added_stars": 357,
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
      "author": "Infisical",
      "repo": "infisical",
      "avatar": "https://github.com/Infisical.png",
      "repo_link": "https://github.com/Infisical/infisical",
      "desc": "Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2834,
      "added_stars": 1434,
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
      "forks": 1023,
      "added_stars": 1850,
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
      "author": "trpc",
      "repo": "trpc",
      "avatar": "https://github.com/trpc.png",
      "repo_link": "https://github.com/trpc/trpc",
      "desc": "🧙‍♀️ Move Fast and Break Nothing. End-to-end typesafe APIs made easy.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1772,
      "added_stars": 181,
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
      "author": "Marker-Inc-Korea",
      "repo": "AutoRAG",
      "avatar": "https://github.com/Marker-Inc-Korea.png",
      "repo_link": "https://github.com/Marker-Inc-Korea/AutoRAG",
      "desc": "Your Personal Librarian Agent. Ask anything on your computer, organize files, remember important info and files.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 571,
      "added_stars": 545,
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
      "author": "ArnasDon",
      "repo": "wacrm",
      "avatar": "https://github.com/ArnasDon.png",
      "repo_link": "https://github.com/ArnasDon/wacrm",
      "desc": "Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7515,
      "added_stars": 644,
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
      "author": "hieunc229",
      "repo": "mailflare",
      "avatar": "https://github.com/hieunc229.png",
      "repo_link": "https://github.com/hieunc229/mailflare",
      "desc": "Email and Workspace, open-source for Professionals and Teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1605,
      "added_stars": 800,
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
      "author": "firecrawl",
      "repo": "firecrawl",
      "avatar": "https://github.com/firecrawl.png",
      "repo_link": "https://github.com/firecrawl/firecrawl",
      "desc": "Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11659,
      "added_stars": 5019,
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
      "forks": 257,
      "added_stars": 576,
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
      "forks": 4429,
      "added_stars": 3277,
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
      "forks": 9524,
      "added_stars": 813,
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
      "forks": 1786,
      "added_stars": 1760,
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
      "forks": 15086,
      "added_stars": 1033,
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
      "forks": 7355,
      "added_stars": 7837,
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
      "forks": 3656,
      "added_stars": 1799,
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
      "author": "yetone",
      "repo": "magpie",
      "avatar": "https://github.com/yetone.png",
      "repo_link": "https://github.com/yetone/magpie",
      "desc": "Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… When one runs out, the next takes over.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4296,
      "added_stars": 15528,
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
      "author": "agent-substrate",
      "repo": "substrate",
      "avatar": "https://github.com/agent-substrate.png",
      "repo_link": "https://github.com/agent-substrate/substrate",
      "desc": "Agent Substrate: the core system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 993,
      "added_stars": 2724,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "Shared task board where people and AI coding agents work as teammates. Source-available, self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7817,
      "added_stars": 4383,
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
      "author": "traefik",
      "repo": "traefik",
      "avatar": "https://github.com/traefik.png",
      "repo_link": "https://github.com/traefik/traefik",
      "desc": "The Cloud Native Application Proxy",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6348,
      "added_stars": 656,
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
      "forks": 348,
      "added_stars": 4519,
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
      "author": "docker",
      "repo": "compose",
      "avatar": "https://github.com/docker.png",
      "repo_link": "https://github.com/docker/compose",
      "desc": "Define and run multi-container applications with Docker",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6076,
      "added_stars": 1802,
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
      "forks": 566,
      "added_stars": 2729,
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
      "forks": 583,
      "added_stars": 3466,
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
      "forks": 19444,
      "added_stars": 4216,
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
      "author": "gitleaks",
      "repo": "gitleaks",
      "avatar": "https://github.com/gitleaks.png",
      "repo_link": "https://github.com/gitleaks/gitleaks",
      "desc": "Find secrets with Gitleaks 🔑",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2458,
      "added_stars": 922,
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
      "author": "gvisor",
      "repo": "gvisor",
      "avatar": "https://github.com/gvisor.png",
      "repo_link": "https://github.com/gvisor/gvisor",
      "desc": "Application Kernel for Containers",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2159,
      "added_stars": 363,
      "builtBy": [
        {
          "username": "gvisor-bot",
          "href": "https://github.com/gvisor-bot",
          "avatar": "https://avatars.githubusercontent.com/u/51218664"
        },
        {
          "username": "ayushr2",
          "href": "https://github.com/ayushr2",
          "avatar": "https://avatars.githubusercontent.com/u/21375263"
        },
        {
          "username": "tamird",
          "href": "https://github.com/tamird",
          "avatar": "https://avatars.githubusercontent.com/u/1535036"
        },
        {
          "username": "EtiennePerot",
          "href": "https://github.com/EtiennePerot",
          "avatar": "https://avatars.githubusercontent.com/u/1330673"
        },
        {
          "username": "avagin",
          "href": "https://github.com/avagin",
          "avatar": "https://avatars.githubusercontent.com/u/1049830"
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
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2707,
      "added_stars": 1177,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1004,
      "added_stars": 1049,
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
      "forks": 3560,
      "added_stars": 30664,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24060,
      "added_stars": 17647,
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
      "forks": 7588,
      "added_stars": 14858,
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
      "forks": 6756,
      "added_stars": 13363,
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
      "forks": 9007,
      "added_stars": 6385,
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
      "forks": 1145,
      "added_stars": 10064,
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
      "forks": 1556,
      "added_stars": 6372,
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
      "author": "ZhuLinsen",
      "repo": "daily_stock_analysis",
      "avatar": "https://github.com/ZhuLinsen.png",
      "repo_link": "https://github.com/ZhuLinsen/daily_stock_analysis",
      "desc": "LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。 LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 59659,
      "added_stars": 9048,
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
      "author": "sherlock-project",
      "repo": "sherlock",
      "avatar": "https://github.com/sherlock-project.png",
      "repo_link": "https://github.com/sherlock-project/sherlock",
      "desc": "Hunt down social media accounts by username across social networks",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 13773,
      "added_stars": 24249,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 16841,
      "added_stars": 14285,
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
      "author": "NVIDIA",
      "repo": "auto-ontology",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/auto-ontology",
      "desc": "Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1784,
      "added_stars": 11024,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10077,
      "added_stars": 11134,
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
      "forks": 6146,
      "added_stars": 12381,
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
      "forks": 1937,
      "added_stars": 7319,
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
      "forks": 3631,
      "added_stars": 3066,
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
      "author": "Jakeschincariol",
      "repo": "founder-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/founder-skill",
      "desc": "Eleven free Claude skills that test a business before you launch it: a board trained on Hormozi, Thiel and Jobs, a marketing director, a CFO, and a consumer panel of 100 buyer agents. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 793,
      "added_stars": 3548,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3473,
      "added_stars": 4213,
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
      "author": "google",
      "repo": "elephant-goldfish-model",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/elephant-goldfish-model",
      "desc": "Open-source plugin for designing and reviewing software with agents",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1899,
      "added_stars": 12633,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1859,
      "added_stars": 4195,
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
      "forks": 2513,
      "added_stars": 2976,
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
      "author": "PostHog",
      "repo": "posthog",
      "avatar": "https://github.com/PostHog.png",
      "repo_link": "https://github.com/PostHog/posthog",
      "desc": "🦔 PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3786,
      "added_stars": 822,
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
      "reactions": 111,
      "comments": 76,
      "reading_time": 1,
      "author": "jess"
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
    },
    {
      "title": "Long Contexts on Constrained Deployments: Gemma 4 E2B on a 4 GB GTX 1650 Ti",
      "description": "A 4 GB GTX 1650 Ti runs Gemma 4 E2B as accurately as an 8 GB RTX 3050, and on both cards E2B finds about one hidden code in eight in a 127k-token document. The 4 GB card takes 27 minutes to read it.",
      "url": "https://dev.to/gde/long-contexts-on-constrained-deployments-gemma-4-e2b-on-a-4-gb-gtx-1650-ti-34mj",
      "tags": "gemma, llm, benchmark, ai",
      "reactions": 22,
      "comments": 6,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Her AI Studio's year-end fundraiser is live, and we'd love your help!",
      "description": "Back in June, @jenlooper announced a new nonprofit called Her AI Studio. I left a comment saying I'd...",
      "url": "https://dev.to/heraistudio/her-ai-studios-year-end-fundraiser-is-live-and-wed-love-your-help-25ha",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 74,
      "comments": 5,
      "reading_time": 2,
      "author": "jess"
    },
    {
      "title": "Congrats to November's MLH x DEV Writing Challenge Winner!",
      "description": "November's MLH x DEV Writing Challenge is a wrap! This is our way of celebrating MLH hackers who take...",
      "url": "https://dev.to/devteam/congrats-to-novembers-mlh-x-dev-writing-challenge-winner-293e",
      "tags": "devchallenge, mlhacks, hackathon",
      "reactions": 72,
      "comments": 10,
      "reading_time": 1,
      "author": "heyitsjem"
    },
    {
      "title": "Has an AI Agent Ever Deleted Your Data? Tell Us What Happened",
      "description": "Hi friends! 👋  Raise your hand if an AI agent has ever done something to your data that made your...",
      "url": "https://dev.to/codenewbie/has-an-ai-agent-ever-deleted-your-data-tell-us-what-happened-4j9a",
      "tags": "codenewbie, ai, beginners, database",
      "reactions": 23,
      "comments": 11,
      "reading_time": 3,
      "author": "lolocoding"
    },
    {
      "title": "The mental toll of working in tech",
      "description": "Hi folks! 👋 It's been a while since I last wrote here. As some of you may remember, some time ago I...",
      "url": "https://dev.to/klaudiagrz/the-mental-toll-of-working-in-tech-2m6k",
      "tags": "mentalhealth, discuss, career",
      "reactions": 168,
      "comments": 96,
      "reading_time": 7,
      "author": "klaudiagrz"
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
      "title": "Anonymous Lean proof of resolution of singularities",
      "url": "https://www.math.ias.edu/~bhatt/resolutions/index.html",
      "score": 1,
      "comments": 0,
      "tags": [
        "math"
      ],
      "id": "fauedj"
    },
    {
      "title": "Avent of TinyGo: //go:inline",
      "url": "https://dave.cheney.net/2026/12/07/avent-of-tinygo-go-inline",
      "score": 2,
      "comments": 1,
      "tags": [
        "go"
      ],
      "id": "8cy20r"
    },
    {
      "title": "NixOS is not just a distro — it's a manifesto",
      "url": "https://r1w1s1.github.io/articles/nixos-manifesto/",
      "score": 0,
      "comments": 2,
      "tags": [
        "culture",
        "linux",
        "nix"
      ],
      "id": "i0afzx"
    },
    {
      "title": "Create your own TLA+ tools",
      "url": "https://ahelwer.ca/post/2026-12-06-tla-tutorial/",
      "score": 6,
      "comments": 1,
      "tags": [
        "formalmethods"
      ],
      "id": "l0hqnc"
    },
    {
      "title": "The Last Human Release of SQLite",
      "url": "https://hackernoon.com/the-last-human-release-of-sqlite",
      "score": 49,
      "comments": 15,
      "tags": [
        "databases",
        "person"
      ],
      "id": "cljmxt"
    },
    {
      "title": "Expert commentaries on AI-generated mathematical proofs",
      "url": "https://serfatysylvia.github.io/AI-proofs-commentary/AI-proofs-commentary.pdf",
      "score": 3,
      "comments": 1,
      "tags": [
        "math",
        "pdf"
      ],
      "id": "msspgy"
    },
    {
      "title": "What are the filter / map / reduce of error handling?",
      "url": "https://ryelang.org/blog/posts/filter-map-reduce-of-error-handling/",
      "score": 17,
      "comments": 11,
      "tags": [
        "plt"
      ],
      "id": "s0vewy"
    },
    {
      "title": "Intel Hyper-Threading bug in multiple Core CPU generations",
      "url": "https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html",
      "score": 13,
      "comments": 5,
      "tags": [
        "hardware"
      ],
      "id": "kghacv"
    },
    {
      "title": "For random numbers on the GPU, encrypt a counter",
      "url": "https://klauria.tech/for-random-numbers-on-the-gpu-encrypt-a-counter/",
      "score": 10,
      "comments": 13,
      "tags": [
        "programming"
      ],
      "id": "hsfd0y"
    },
    {
      "title": "Turning BIRD configuration language into NixOS modules through lexer and parser specifications",
      "url": "https://discourse.nixos.org/t/100-of-bird-configuration-in-nix/81302",
      "score": 6,
      "comments": 0,
      "tags": [
        "networking",
        "nix",
        "plt"
      ],
      "id": "qlrrtq"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "FiderHi",
      "descendants": 63,
      "id": 50790743,
      "kids": [
        50791846,
        50791290,
        50791070,
        50791487,
        50791345,
        50791265,
        50791262,
        50791737,
        50791194,
        50791674,
        50791565,
        50791185,
        50791127,
        50791410,
        50790923,
        50791635,
        50791308,
        50791463,
        50791249,
        50791086,
        50791236,
        50791554,
        50791183,
        50791494,
        50791446,
        50791471,
        50791780,
        50791814,
        50791735,
        50791725,
        50791002,
        50791705,
        50791209,
        50790880,
        50791693,
        50790970,
        50791240,
        50791464,
        50791395,
        50791065,
        50790913,
        50791451,
        50791343,
        50791503,
        50791529,
        50791330,
        50790952,
        50791250,
        50791449
      ],
      "score": 302,
      "time": 1796614888,
      "title": "Pelican Ride – a 3D ASCII pelican on a bicycle, rendered in a single <pre>",
      "type": "story",
      "url": "https://chetaslua.github.io/pelican-ride/"
    },
    {
      "by": "fireflysentinel",
      "descendants": 127,
      "id": 50790089,
      "kids": [
        50790370,
        50790434,
        50790452,
        50791626,
        50790797,
        50790982,
        50790351,
        50790691,
        50790915,
        50790587,
        50790882,
        50791644,
        50790289,
        50790928,
        50791353
      ],
      "score": 286,
      "time": 1796608738,
      "title": "Anonymous Lean proof of resolution of singularities",
      "type": "story",
      "url": "https://www.math.ias.edu/~bhatt/resolutions/index.html"
    },
    {
      "by": "eatitraw",
      "descendants": 68,
      "id": 50790598,
      "kids": [
        50791860,
        50791045,
        50791535,
        50791027,
        50791028,
        50791453,
        50791019,
        50791356,
        50791124,
        50791675,
        50790986,
        50791850,
        50791443,
        50791579,
        50790825,
        50790711,
        50791455,
        50791514,
        50791110,
        50791359
      ],
      "score": 102,
      "time": 1796613571,
      "title": "I spent $715 trying to claim the Pangram bounty using the LessWrong corpus",
      "type": "story",
      "url": "https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the"
    },
    {
      "by": "iamjs",
      "descendants": 306,
      "id": 50784883,
      "kids": [
        50785163,
        50785214,
        50786367,
        50785862,
        50789444,
        50785272,
        50786196,
        50787756,
        50785257,
        50787825,
        50786330,
        50785099,
        50785189,
        50786349,
        50785223,
        50785196,
        50786745,
        50785153,
        50786234,
        50785815,
        50789293,
        50785052,
        50790401,
        50786502,
        50790322,
        50785180,
        50788199,
        50789724,
        50785146,
        50785465,
        50785948,
        50788091,
        50785171,
        50786177,
        50790220,
        50787760,
        50785710,
        50785631,
        50785191,
        50785108,
        50785152
      ],
      "score": 853,
      "time": 1796573081,
      "title": "Making open-source models reliable research assistants for mathematicians",
      "type": "story",
      "url": "https://hy.tencent.ai/research/hymath?langVersion=en"
    },
    {
      "by": "teleforce",
      "descendants": 26,
      "id": 50753954,
      "kids": [
        50791827,
        50791500,
        50791563,
        50791738,
        50791256,
        50790873,
        50791594,
        50791318,
        50790912,
        50791074,
        50791100
      ],
      "score": 84,
      "time": 1796340229,
      "title": "Hardware design rules you should never break",
      "type": "story",
      "url": "https://predictabledesigns.com/hardware-design-rules-never-break/"
    },
    {
      "by": "reasonableklout",
      "descendants": 50,
      "id": 50790538,
      "kids": [
        50791527,
        50790836,
        50791362,
        50791621,
        50790633,
        50791151,
        50791025,
        50790963,
        50790958,
        50790771,
        50790980,
        50790933,
        50791472,
        50790945,
        50791282,
        50790898,
        50791079,
        50790763,
        50791212
      ],
      "score": 69,
      "time": 1796613045,
      "title": "Sovereign Agents: The Pathway to Irreversible Loss of Control",
      "type": "story",
      "url": "https://www.cnas.org/publications/reports/sovereign-agents"
    },
    {
      "by": "AlenaSato",
      "descendants": 14,
      "id": 50790663,
      "kids": [
        50791436,
        50791444,
        50791703,
        50791161
      ],
      "score": 59,
      "time": 1796614312,
      "title": "FreeCAD 26.3 released, moving to three releases a year",
      "type": "story",
      "url": "https://github.com/FreeCAD/FreeCAD/releases/tag/26.3"
    },
    {
      "by": "m-hodges",
      "descendants": 254,
      "id": 50787397,
      "kids": [
        50788116,
        50789940,
        50790204,
        50790775,
        50791702,
        50790123,
        50790318,
        50790010,
        50790332,
        50788148,
        50790804,
        50787905,
        50787739,
        50791716,
        50787570,
        50787775,
        50791631,
        50791311,
        50788158,
        50790638,
        50791223,
        50790686,
        50790772,
        50790411,
        50790063,
        50788367,
        50789156,
        50790158,
        50790263,
        50789952,
        50790583,
        50789980,
        50790077,
        50790513,
        50788590,
        50790561,
        50790226,
        50789884,
        50791154,
        50790834,
        50787735,
        50790202,
        50788408,
        50790201,
        50790343,
        50788279,
        50788149,
        50791856,
        50791847,
        50787878,
        50790539,
        50789723
      ],
      "score": 261,
      "time": 1796588953,
      "title": "NSA weighing restrictions on AI-powered cryptography work",
      "type": "story",
      "url": "https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/"
    },
    {
      "by": "thetrustworthy",
      "descendants": 78,
      "id": 50785014,
      "kids": [
        50788647,
        50787420,
        50786256,
        50785955,
        50791704,
        50785673,
        50785779,
        50789369,
        50785796,
        50785439,
        50785800,
        50786134,
        50788945,
        50791836,
        50786646,
        50785718,
        50787819,
        50785514
      ],
      "score": 484,
      "time": 1796574037,
      "title": "Cracking the cryptogram in a Zürich law firm's window",
      "type": "story",
      "url": "https://www.dogatekin.com/blog/zurich-cryptogram/"
    },
    {
      "by": "mateusz6768",
      "descendants": 41,
      "id": 50788025,
      "kids": [
        50789312,
        50789129,
        50791545,
        50789521,
        50790727,
        50789706,
        50790151,
        50790112,
        50789616,
        50791351,
        50789663,
        50789089,
        50790650,
        50789793,
        50790314,
        50788871,
        50788759
      ],
      "score": 152,
      "time": 1796592816,
      "title": "Open source firmware for MediaTek MT7601U USB WiFi cards",
      "type": "story",
      "url": "https://github.com/matu6968/open-mt7601u-fw"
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
      "title": "Career Paths for Emissaries: Structuring the Forward Deployed Engineering Career Matrix",
      "description": "Career Paths for Emissaries: Structuring the Forward Deployed Engineering Career...",
      "url": "https://dev.to/debashish_ghosal/career-paths-for-emissaries-structuring-the-forward-deployed-engineering-career-matrix-44j4",
      "tags": "discuss, ai, career, leadership",
      "reactions": 5,
      "comments": 0,
      "reading_time": 5,
      "author": "debashish_ghosal"
    },
    {
      "title": "When an Interviewer Asks What You Built, Start With the Part You Owned",
      "description": "A portfolio says you built a marketplace. The interviewer asks how payments worked, and suddenly the...",
      "url": "https://dev.to/vineet_sharma_8f19364525e/when-an-interviewer-asks-what-you-built-start-with-the-part-you-owned-45l2",
      "tags": "career, interview, programming, discuss",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "vineet_sharma_8f19364525e"
    },
    {
      "title": "Developer Burnout Has 12 Faces: Which One Is Yours?",
      "description": "It is Thursday of your on-call week. The pager went off at 2:14 and again at 4:40. Both alerts were...",
      "url": "https://dev.to/white_rebel/developer-burnout-has-12-faces-which-one-is-yours-34a1",
      "tags": "career, productivity, mentalhealth, programming",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "white_rebel"
    },
    {
      "title": "The AI stack for enterprise sales: eight layers around one process",
      "description": "CRM, prospecting, AI assistants, automation, knowledge, communication, analytics and visualization: what a sales team actually needs, and in what order.",
      "url": "https://dev.to/kzsaleshub/the-ai-stack-for-enterprise-sales-eight-layers-around-one-process-2eh1",
      "tags": "ai, productivity, tooling, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "kzsaleshub"
    },
    {
      "title": "Giving AI Permission to Act: Why Physical AI Needs Safety Boundaries",
      "description": "Today's AI systems are very adept at following instructions, processing information, making...",
      "url": "https://dev.to/abrariqbal2002/giving-ai-permission-to-act-why-physical-ai-needs-safety-boundaries-nji",
      "tags": "ai, automation, career, machinelearning",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "abrariqbal2002"
    },
    {
      "title": "Humans building for humans",
      "description": "I just got back from my sixth AWS re:Invent. It felt like a week in a parallel universe, in a good...",
      "url": "https://dev.to/aws-heroes/humans-building-for-humans-3dcp",
      "tags": "community, ai, aws, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "deeheber"
    },
    {
      "title": "How a Slow Start on Upwork Shaped How I Run GHL Scales",
      "description": "I'm Ismail Sadaqat, a GoHighLevel specialist. I started on Upwork in 2024 with no history to point...",
      "url": "https://dev.to/ismailsadaqat/how-a-slow-start-on-upwork-shaped-how-i-run-ghl-scales-glm",
      "tags": "career, freelancing, upwork, gohighlevel",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "ismailsadaqat"
    },
    {
      "title": "How to Build a Talent Review Deck From Evidence (2026): Separate Facts From Opinions, Turn Contradictions Into Calibration Questions",
      "description": "A practical method for managers and HR partners preparing talent-review or calibration slides. Start from the decisions leadership must make, separate observed evidence from interpretation, flag missing evidence, and end every open item with an owner and a date.",
      "url": "https://dev.to/agentworkshop/how-to-build-a-talent-review-deck-from-evidence-2026-separate-facts-from-opinions-turn-19b4",
      "tags": "career, management, productivity, hr",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "agentworkshop"
    },
    {
      "title": "Two-Column Resumes: How ATS Scrambles Reading Order",
      "description": "Does a two-column resume work with ATS? See how parsers merge sidebar text into job bullets, three weak vs fixed layouts, and a 10-minute layout test.",
      "url": "https://dev.to/muhammadalimughal/two-column-resumes-how-ats-scrambles-reading-order-5h86",
      "tags": "career, resume, jobsearch, beginners",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "muhammadalimughal"
    },
    {
      "title": "De digitador a orquestrador: como usar agentes de IA sem empobrecer a mente",
      "description": "Nos últimos seis meses eu pensei muito sobre todo esse movimento dos agentes de código. E, depois de...",
      "url": "https://dev.to/emanoelcarvalho/de-digitador-a-orquestrador-como-usar-agentes-de-ia-sem-empobrecer-a-mente-1f1e",
      "tags": "ai, career, programming, productivity",
      "reactions": 1,
      "comments": 0,
      "reading_time": 6,
      "author": "emanoelcarvalho"
    }
  ]
}
```

