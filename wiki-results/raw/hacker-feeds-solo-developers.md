# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-08 06:26:26 UTC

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
      "forks": 1643,
      "added_stars": 4419,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10543,
      "added_stars": 15894,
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
      "author": "cursor",
      "repo": "plugins",
      "avatar": "https://github.com/cursor.png",
      "repo_link": "https://github.com/cursor/plugins",
      "desc": "Cursor plugin specification and official plugins",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2693,
      "added_stars": 1750,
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
      "forks": 1806,
      "added_stars": 2534,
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
      "author": "WhiteTowerAI",
      "repo": "ohmygame",
      "avatar": "https://github.com/WhiteTowerAI.png",
      "repo_link": "https://github.com/WhiteTowerAI/ohmygame",
      "desc": "The open-source studio for making games with AI. Your own one-person game studio. Everything you need to make games with AI, in one app. Game canvas. Bring your own key.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 669,
      "added_stars": 1790,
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
      "author": "Infisical",
      "repo": "infisical",
      "avatar": "https://github.com/Infisical.png",
      "repo_link": "https://github.com/Infisical/infisical",
      "desc": "Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2945,
      "added_stars": 1977,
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
      "author": "yc-software",
      "repo": "qm",
      "avatar": "https://github.com/yc-software.png",
      "repo_link": "https://github.com/yc-software/qm",
      "desc": "Multiplayer agent harness for teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2043,
      "added_stars": 398,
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
      "author": "toeverything",
      "repo": "AFFiNE",
      "avatar": "https://github.com/toeverything.png",
      "repo_link": "https://github.com/toeverything/AFFiNE",
      "desc": "There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6123,
      "added_stars": 1965,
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
      "author": "fluxerapp",
      "repo": "fluxer",
      "avatar": "https://github.com/fluxerapp.png",
      "repo_link": "https://github.com/fluxerapp/fluxer",
      "desc": "A free and open source instant messaging and VoIP chat app built for friends, groups, and communities.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 915,
      "added_stars": 231,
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
      "author": "ArnasDon",
      "repo": "wacrm",
      "avatar": "https://github.com/ArnasDon.png",
      "repo_link": "https://github.com/ArnasDon/wacrm",
      "desc": "Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7625,
      "added_stars": 963,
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
      "author": "danielmiessler",
      "repo": "LifeOS",
      "avatar": "https://github.com/danielmiessler.png",
      "repo_link": "https://github.com/danielmiessler/LifeOS",
      "desc": "⛰️ LifeOS — The AI-powered Life Operating System that helps you hill climb to wherever you're going.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2606,
      "added_stars": 281,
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
      "author": "WhiskeySockets",
      "repo": "Baileys",
      "avatar": "https://github.com/WhiskeySockets.png",
      "repo_link": "https://github.com/WhiskeySockets/Baileys",
      "desc": "Socket-based TS/JavaScript API for WhatsApp Web",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3591,
      "added_stars": 118,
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
      "author": "firecrawl",
      "repo": "firecrawl",
      "avatar": "https://github.com/firecrawl.png",
      "repo_link": "https://github.com/firecrawl/firecrawl",
      "desc": "Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11555,
      "added_stars": 4634,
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
      "author": "BytePioneer-AI",
      "repo": "codex-host",
      "avatar": "https://github.com/BytePioneer-AI.png",
      "repo_link": "https://github.com/BytePioneer-AI/codex-host",
      "desc": "Codex-grade GUI for multi-agent coding — seamless cross-harness delegation, multi-agent group chats, and cross-machine agent collaboration. Codex 级简洁体验：跨 Harness 委派 · 多 Agent 群聊 · 跨机器协作。",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 382,
      "added_stars": 206,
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
      "author": "medusajs",
      "repo": "medusa",
      "avatar": "https://github.com/medusajs.png",
      "repo_link": "https://github.com/medusajs/medusa",
      "desc": "The world's most flexible commerce platform for agents and developers",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5613,
      "added_stars": 205,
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
      "author": "GTAI-1",
      "repo": "flow-mcp",
      "avatar": "https://github.com/GTAI-1.png",
      "repo_link": "https://github.com/GTAI-1/flow-mcp",
      "desc": "Drive Google Flow from Claude, Codex or a local control panel, on Mac or Windows — using your Google AI subscription credits instead of the pay-per-use video API. No browser extension.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 359,
      "added_stars": 196,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "GTAI-1",
          "href": "https://github.com/GTAI-1",
          "avatar": "https://avatars.githubusercontent.com/u/34374811"
        }
      ]
    },
    {
      "author": "google-labs-code",
      "repo": "design.md",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/design.md",
      "desc": "A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2408,
      "added_stars": 488,
      "builtBy": [
        {
          "username": "davideast",
          "href": "https://github.com/davideast",
          "avatar": "https://avatars.githubusercontent.com/u/4570265"
        },
        {
          "username": "xkxx",
          "href": "https://github.com/xkxx",
          "avatar": "https://avatars.githubusercontent.com/u/824246"
        },
        {
          "username": "rmyndharis",
          "href": "https://github.com/rmyndharis",
          "avatar": "https://avatars.githubusercontent.com/u/2390382"
        },
        {
          "username": "mvanhorn",
          "href": "https://github.com/mvanhorn",
          "avatar": "https://avatars.githubusercontent.com/u/455140"
        },
        {
          "username": "Emp1500",
          "href": "https://github.com/Emp1500",
          "avatar": "https://avatars.githubusercontent.com/u/201552351"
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
      "forks": 4449,
      "added_stars": 3264,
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
      "forks": 9492,
      "added_stars": 837,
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
      "forks": 1791,
      "added_stars": 1777,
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
      "author": "JuliusBrussee",
      "repo": "caveman",
      "avatar": "https://github.com/JuliusBrussee.png",
      "repo_link": "https://github.com/JuliusBrussee/caveman",
      "desc": "why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7364,
      "added_stars": 7840,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15098,
      "added_stars": 1043,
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
      "forks": 3667,
      "added_stars": 1845,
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
      "author": "traefik",
      "repo": "traefik",
      "avatar": "https://github.com/traefik.png",
      "repo_link": "https://github.com/traefik/traefik",
      "desc": "The Cloud Native Application Proxy",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6349,
      "added_stars": 678,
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
      "author": "yetone",
      "repo": "magpie",
      "avatar": "https://github.com/yetone.png",
      "repo_link": "https://github.com/yetone/magpie",
      "desc": "Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… When one runs out, the next takes over.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4341,
      "added_stars": 15292,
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
      "forks": 998,
      "added_stars": 2698,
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
      "forks": 350,
      "added_stars": 4535,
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
      "forks": 6023,
      "added_stars": 1855,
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
      "forks": 536,
      "added_stars": 2748,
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
      "forks": 589,
      "added_stars": 3539,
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
      "author": "gitleaks",
      "repo": "gitleaks",
      "avatar": "https://github.com/gitleaks.png",
      "repo_link": "https://github.com/gitleaks/gitleaks",
      "desc": "Find secrets with Gitleaks 🔑",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2466,
      "added_stars": 923,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19463,
      "added_stars": 4205,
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
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7833,
      "added_stars": 4437,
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
      "author": "google",
      "repo": "agentmesh",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/agentmesh",
      "desc": "Agent Mesh",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 261,
      "added_stars": 726,
      "builtBy": [
        {
          "username": "aojea",
          "href": "https://github.com/aojea",
          "avatar": "https://avatars.githubusercontent.com/u/6450081"
        },
        {
          "username": "kaisoz",
          "href": "https://github.com/kaisoz",
          "avatar": "https://avatars.githubusercontent.com/u/4209540"
        },
        {
          "username": "HosniBelfeki",
          "href": "https://github.com/HosniBelfeki",
          "avatar": "https://avatars.githubusercontent.com/u/141432727"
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
      "forks": 6761,
      "added_stars": 620,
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
      "forks": 1010,
      "added_stars": 1043,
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
      "author": "moby",
      "repo": "moby",
      "avatar": "https://github.com/moby.png",
      "repo_link": "https://github.com/moby/moby",
      "desc": "The Moby Project - a collaborative project for the container ecosystem to assemble container-based systems",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19335,
      "added_stars": 216,
      "builtBy": [
        {
          "username": "thaJeztah",
          "href": "https://github.com/thaJeztah",
          "avatar": "https://avatars.githubusercontent.com/u/1804568"
        },
        {
          "username": "vvoland",
          "href": "https://github.com/vvoland",
          "avatar": "https://avatars.githubusercontent.com/u/5046555"
        },
        {
          "username": "cpuguy83",
          "href": "https://github.com/cpuguy83",
          "avatar": "https://avatars.githubusercontent.com/u/799078"
        },
        {
          "username": "crosbymichael",
          "href": "https://github.com/crosbymichael",
          "avatar": "https://avatars.githubusercontent.com/u/749551"
        },
        {
          "username": "vdemeester",
          "href": "https://github.com/vdemeester",
          "avatar": "https://avatars.githubusercontent.com/u/6508"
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
      "forks": 3447,
      "added_stars": 31033,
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
      "forks": 24092,
      "added_stars": 17676,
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
      "forks": 7485,
      "added_stars": 15187,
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
      "forks": 6642,
      "added_stars": 13558,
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
      "forks": 9161,
      "added_stars": 6560,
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
      "forks": 1151,
      "added_stars": 10248,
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
      "forks": 1539,
      "added_stars": 6495,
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
      "forks": 59727,
      "added_stars": 9253,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 9977,
      "added_stars": 11195,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 16896,
      "added_stars": 14411,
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
      "forks": 1804,
      "added_stars": 10038,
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
      "author": "sherlock-project",
      "repo": "sherlock",
      "avatar": "https://github.com/sherlock-project.png",
      "repo_link": "https://github.com/sherlock-project/sherlock",
      "desc": "Hunt down social media accounts by username across social networks",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 13806,
      "added_stars": 22614,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6168,
      "added_stars": 12354,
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
      "forks": 1964,
      "added_stars": 7307,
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
      "author": "Jakeschincariol",
      "repo": "founder-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/founder-skill",
      "desc": "Eleven free Claude skills that test a business before you launch it: a board trained on Hormozi, Thiel and Jobs, a marketing director, a CFO, and a consumer panel of 100 buyer agents. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 799,
      "added_stars": 3554,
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
      "forks": 3640,
      "added_stars": 3094,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1901,
      "added_stars": 4212,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3493,
      "added_stars": 4321,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2522,
      "added_stars": 2969,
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
      "forks": 3785,
      "added_stars": 823,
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
      "author": "homeassistant-ai",
      "repo": "ha-mcp",
      "avatar": "https://github.com/homeassistant-ai.png",
      "repo_link": "https://github.com/homeassistant-ai/ha-mcp",
      "desc": "Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 489,
      "added_stars": 2894,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "kingpanther13",
          "href": "https://github.com/kingpanther13",
          "avatar": "https://avatars.githubusercontent.com/u/25392815"
        },
        {
          "username": "julienld",
          "href": "https://github.com/julienld",
          "avatar": "https://avatars.githubusercontent.com/u/3122659"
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
      "title": "The latent heat of developer tools",
      "description": "Switching out parts in your developer stack can be expensive. Sure, agentic coding makes it faster...",
      "url": "https://blog.mlh.com/the-latent-heat-of-developer-tools-529b",
      "tags": "devtools, devrel, productivity, programming",
      "reactions": 26,
      "comments": 1,
      "reading_time": 5,
      "author": "matthewrevell"
    },
    {
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 123,
      "comments": 80,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Rebuilding Amplify for a World Where Everybody Builds",
      "description": "The new Amplify makes it simpler to go from code to live on AWS.  I have worked on Amplify for the...",
      "url": "https://dev.to/aspittel/rebuilding-amplify-for-a-world-where-everybody-builds-1806",
      "tags": "frontend, ai, webdev, javascript",
      "reactions": 21,
      "comments": 2,
      "reading_time": 5,
      "author": "aspittel"
    },
    {
      "title": "Reuse, Recreate, or Clone? Give Each Browser AI Task the Right Session",
      "description": "Two event briefs pass through the same browser AI feature. The first mentions a venue and date. The...",
      "url": "https://dev.to/gde/reuse-recreate-or-clone-give-each-browser-ai-task-the-right-session-5a5k",
      "tags": "ai, webdev, typescript, performance",
      "reactions": 21,
      "comments": 9,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "GKE across two regions: two failover layers, each with its own job",
      "description": "A multi-cluster Gateway for traffic from clients, Istio ambient multi-cluster for traffic between services. Each layer measured on its own, then together with a database failover, a zone loss and a region with no nodes.",
      "url": "https://dev.to/gde/gke-across-two-regions-two-failover-layers-each-with-its-own-job-21km",
      "tags": "googlecloud, kubernetes, devops, architecture",
      "reactions": 12,
      "comments": 0,
      "reading_time": 17,
      "author": "migas_moreno"
    },
    {
      "title": "Agents on Constrained Deployments: Gemma 4 E2B on a 4 GB GTX 1650 Ti",
      "description": "Gemma 4 E2B on a 4 GB laptop GTX 1650 Ti answered the same tool-calling tasks as on an 8 GB RTX 3050, level in five of six settings. Thinking on with a new conversation per task reached 322 of 500, against 323 on the 3050, at 2.03x the time.",
      "url": "https://dev.to/gde/agents-on-constrained-deployments-gemma-4-e2b-on-a-4-gb-gtx-1650-ti-3h7k",
      "tags": "gemma, llm, agents, ai",
      "reactions": 15,
      "comments": 0,
      "reading_time": 12,
      "author": "xbill"
    },
    {
      "title": "Meme Monday",
      "description": "Meme Monday!  Today's cover image comes from the last thread.  DEV is an inclusive space! Humor in...",
      "url": "https://dev.to/ben/meme-monday-29ng",
      "tags": "discuss, watercooler, jokes",
      "reactions": 55,
      "comments": 13,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Why Your AGENTS.md Rots: The 9.87% Reflex Ceiling, the D < N * C Law, and Keeping Agent Guardrails Fresh After Compaction",
      "description": "Answering the toughest engineering questions from Part 5: why prose rules still lose 9.87% of the time, the D < N * C crossover law for deterministic locks, garbage-collecting stale scars with Turn-2 probes, and surviving context compaction and anchoring.",
      "url": "https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4",
      "tags": "ai, programming, architecture, softwareengineering",
      "reactions": 30,
      "comments": 35,
      "reading_time": 17,
      "author": "randalschwartz"
    },
    {
      "title": "EmbeddingGemma 2 on the Free GPU Inside a Ryzen Laptop",
      "description": "The Radeon GPU inside a Ryzen 5 7530U comes with the laptop, and EmbeddingGemma 2 fits it: the weights sit in the 2 GiB the firmware already reserves for the GPU, and it embeds 877 tokens per second through llama.cpp Vulkan, 2.3x the CPU, 99.998% similar to sentence-transformers fp32 or better.",
      "url": "https://dev.to/gde/embeddinggemma-2-on-the-free-gpu-inside-a-ryzen-laptop-och",
      "tags": "gemma, embeddings, vulkan, llm",
      "reactions": 21,
      "comments": 0,
      "reading_time": 14,
      "author": "xbill"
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
      "title": "Beyond the theorem economy",
      "url": "https://davidbessis.substack.com/p/beyond-the-theorem-economy",
      "score": 1,
      "comments": 0,
      "tags": [
        "ai",
        "math"
      ],
      "id": "fh9tjl"
    },
    {
      "title": "The Stacks: How Far Can an Instruction See?",
      "url": "https://speakinginswift.substack.com/p/the-stacks-how-far-can-an-instruction",
      "score": 1,
      "comments": 0,
      "tags": [
        "compilers"
      ],
      "id": "dnx0wy"
    },
    {
      "title": "Practical recommendations from the NSA cryptography advisory",
      "url": "https://hashman.ca/nsa-advisory/",
      "score": 3,
      "comments": 0,
      "tags": [
        "cryptography",
        "security"
      ],
      "id": "htwgu1"
    },
    {
      "title": "Gödel’s letter to von Neumann",
      "url": "https://www.cs.cmu.edu/~cdm/resources/GoedelvonNeumann.pdf",
      "score": 4,
      "comments": 1,
      "tags": [
        "math",
        "pdf"
      ],
      "id": "7v6byd"
    },
    {
      "title": "Finding a zero-day RCE in Zoom's custom video codec",
      "url": "https://mrbruh.com/zoom/",
      "score": 9,
      "comments": 0,
      "tags": [
        "security"
      ],
      "id": "8fy0mt"
    },
    {
      "title": "What AI math is like: a look into the sub-n-log-n multiplication algorithm",
      "url": "https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html",
      "score": 3,
      "comments": 0,
      "tags": [
        "ai",
        "math"
      ],
      "id": "hrz9tm"
    },
    {
      "title": "Understanding is Compression, Problem-Solving is Search, Intuition is Pattern-Matching",
      "url": "https://ncase.me/alexnot-paper/AlexNot2026.pdf",
      "score": 1,
      "comments": 0,
      "tags": [
        "ai",
        "compsci",
        "pdf"
      ],
      "id": "biy6xo"
    },
    {
      "title": "Is 256-bit ECC broken? A running timeline with notes and commentary",
      "url": "https://christophetd.fr/cryptopocalypse/",
      "score": 2,
      "comments": 1,
      "tags": [
        "cryptography",
        "security"
      ],
      "id": "1byfgo"
    },
    {
      "title": "If you use Tokio, you should override the default allocator",
      "url": "https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/",
      "score": 8,
      "comments": 0,
      "tags": [
        "performance",
        "rust"
      ],
      "id": "vew2gy"
    },
    {
      "title": "Unprivileged Linux TCP port hijack (CVE-2026-143532)",
      "url": "https://agus.red/writeups/tcp-port-hijack/",
      "score": 11,
      "comments": 3,
      "tags": [
        "linux",
        "security"
      ],
      "id": "cwtdvk"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "wglb",
      "descendants": 87,
      "id": 50803268,
      "kids": [
        50803895,
        50803924,
        50803595,
        50804599,
        50804549,
        50803587,
        50803577,
        50803372,
        50804731,
        50803650,
        50803682,
        50804199,
        50804637,
        50804736,
        50804558,
        50803816,
        50803710,
        50803699,
        50804332,
        50804858,
        50803493,
        50804247,
        50803472,
        50804086,
        50803794,
        50804632,
        50803445
      ],
      "score": 177,
      "time": 1796694188,
      "title": "Allstate CEO: widespread tech outage was 'necessary' and done 'intentionally'",
      "type": "story",
      "url": "https://techcrunch.com/2026/12/07/allstate-ceo-says-widespread-tech-outage-was-necessary-and-done-intentionally/"
    },
    {
      "by": "acossta",
      "descendants": 121,
      "id": 50800677,
      "kids": [
        50801814,
        50800921,
        50802115,
        50803636,
        50802511,
        50801069,
        50801427,
        50804234,
        50801469,
        50803602,
        50802188,
        50803633,
        50803830,
        50804292,
        50804659,
        50801906,
        50802448,
        50803261,
        50801496,
        50802139,
        50803603,
        50802665,
        50802672,
        50801115,
        50802268
      ],
      "score": 530,
      "text": "<a href=\"https:&#x2F;&#x2F;agus.red&#x2F;writeups&#x2F;tcp-port-hijack&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;agus.red&#x2F;writeups&#x2F;tcp-port-hijack&#x2F;</a>",
      "time": 1796677586,
      "title": "Unprivileged users can hijack TCP ports on Linux kernels since 4.11",
      "type": "story",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/07/3"
    },
    {
      "by": "susam",
      "descendants": 90,
      "id": 50798828,
      "kids": [
        50804495,
        50800299,
        50803764,
        50799686,
        50804848,
        50800350,
        50800484,
        50804124,
        50804379,
        50800639,
        50800062,
        50801696,
        50801284,
        50803608,
        50800191,
        50802434,
        50802228,
        50802013,
        50799923,
        50803644,
        50802958,
        50798946,
        50800854,
        50800920,
        50800528,
        50800679,
        50801774,
        50799945,
        50801400,
        50801363,
        50800884,
        50800353,
        50799587,
        50799547,
        50800537,
        50800215,
        50800306,
        50799866,
        50803411,
        50799012,
        50799459,
        50804042,
        50801025,
        50802357,
        50803776,
        50800952,
        50800619,
        50801645,
        50800778,
        50800839,
        50800985,
        50803654,
        50802541,
        50801872,
        50800525,
        50801100
      ],
      "score": 846,
      "text": "Six years ago, the HN comment <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=22407624\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=22407624</a> inspired me to sign up for a mathematics module at the Open University, Milton Keynes, United Kingdom.  I had a full-time job and had been away from formal education for 15 years.  I took up the study of mathematics as a hobby, without any particular plans to complete a degree.<p>One module led to another and earlier this year I completed my Master&#x27;s in Mathematics with Distinction.<p>I&#x27;ve written a blog post about my experience over these six years, including a very high-level overview of the topics I studied:<p><a href=\"https:&#x2F;&#x2F;susam.net&#x2F;msc-maths.html\" rel=\"nofollow\">https:&#x2F;&#x2F;susam.net&#x2F;msc-maths.html</a><p>Thank you, HN, and in particular @EliRivers, whose comment got me started on what turned out to be a very rewarding six-year hobby project!",
      "time": 1796669169,
      "title": "Thank You HN: Six Years of Mathematics",
      "type": "story"
    },
    {
      "by": "mtlynch",
      "descendants": 13,
      "id": 50803168,
      "kids": [
        50804771,
        50804560,
        50804759,
        50804819,
        50804690,
        50804197,
        50804462,
        50804068
      ],
      "score": 124,
      "time": 1796693575,
      "title": "Finding a zero-day RCE in Zoom's custom video codec",
      "type": "story",
      "url": "https://mrbruh.com/zoom/"
    },
    {
      "by": "dylanhouli",
      "descendants": 474,
      "id": 50797973,
      "kids": [
        50802174,
        50800133,
        50804921,
        50804934,
        50800977,
        50802505,
        50801689,
        50800942,
        50798465,
        50799284,
        50804740,
        50799523,
        50804913,
        50804818,
        50802097,
        50804734,
        50804638,
        50804419,
        50804330,
        50804035,
        50802527,
        50803851,
        50800850,
        50802010,
        50798260,
        50800029,
        50802743,
        50802380,
        50803914,
        50802378,
        50804458,
        50800573,
        50804254,
        50800026,
        50804210,
        50798437,
        50804161,
        50804257,
        50804805,
        50801480,
        50800600,
        50799970,
        50798354,
        50801173,
        50803597,
        50798413,
        50799907,
        50800868,
        50802314,
        50801862,
        50804017,
        50802872,
        50800962,
        50803999,
        50803840,
        50798425,
        50804114,
        50803448,
        50802594,
        50798637,
        50804434,
        50801766,
        50801987,
        50798214,
        50802054,
        50802474,
        50800094,
        50801223,
        50799054,
        50801000,
        50804439,
        50801574,
        50803936,
        50802584,
        50804151,
        50803670,
        50802715,
        50798475,
        50798608,
        50802595,
        50803676,
        50801790,
        50803086,
        50801874,
        50800769,
        50802655,
        50802250,
        50799843,
        50803531,
        50799041,
        50802430,
        50802359,
        50803071,
        50802229,
        50802365,
        50804603,
        50803426,
        50800247,
        50801270,
        50802922,
        50801089,
        50798448,
        50803128,
        50803864,
        50798747,
        50802383,
        50803509,
        50803432,
        50799975,
        50802101,
        50801058,
        50798723,
        50800836,
        50800987,
        50802625,
        50799832,
        50798394,
        50802829,
        50801010,
        50798317,
        50802514,
        50803334,
        50804568,
        50798664,
        50802289,
        50798498,
        50804764,
        50798310,
        50803931,
        50798173,
        50802442,
        50798359,
        50798196,
        50803638,
        50800986,
        50800840,
        50803884,
        50801029,
        50803315,
        50804064,
        50800893,
        50802427,
        50801983,
        50799940,
        50802754,
        50801017,
        50798905,
        50801532,
        50804246,
        50798449,
        50801980,
        50801937,
        50800540,
        50802853,
        50802037,
        50801373,
        50802795,
        50798506,
        50802537,
        50798440,
        50802581,
        50802352,
        50802901,
        50800081,
        50804362,
        50804863,
        50804325,
        50798482,
        50798381,
        50801550,
        50803313,
        50802638,
        50798724,
        50801537,
        50803443,
        50802429,
        50801955,
        50802201,
        50801323,
        50802207,
        50798687,
        50804148,
        50799909,
        50800343,
        50799034,
        50798375,
        50801947,
        50803972,
        50802498,
        50803959,
        50801210,
        50802141,
        50804403,
        50800616,
        50801397,
        50798100,
        50801209,
        50798614,
        50803525,
        50801742,
        50803784,
        50801241,
        50802662,
        50802493,
        50802240,
        50802149,
        50801489,
        50801858,
        50801811,
        50804153,
        50801534,
        50801450,
        50801440,
        50801327,
        50801314,
        50801298,
        50801251,
        50801091,
        50800423,
        50800382,
        50799997,
        50799886,
        50798427,
        50798348,
        50801171,
        50798231,
        50804494,
        50798123,
        50802173,
        50798274,
        50804922,
        50804862,
        50802416,
        50804762,
        50803860,
        50804661,
        50802046,
        50802124,
        50802209,
        50803265,
        50803158,
        50798976,
        50803600,
        50803515,
        50800097,
        50801428,
        50801791,
        50802222,
        50802980,
        50800027,
        50802674,
        50804636
      ],
      "score": 533,
      "text": "I spent the last 3 years or so and ~3.1k hours building a time tracker that I always wished existed.<p>I was proud of a small design for the timer I had put into the app, so I shared it on Reddit. Soon after, even though I had only really asked for feedback on the timer design, someone came into the thread and scoffed at the app taking me a few years to make, claiming they could &quot;clone it with AI&quot; in 25 minutes.<p>They came back 5 minutes later with said clone, and although it was extremely broken and I know from experience that its the last 10% of a project that really takes the most time, it got under my skin.<p>It also just has me thinking now that if AI continues developing at its current pace and _can_ eventually just one shot entire apps in a single day (which by the rate things are going, doesn&#x27;t seem all that far fetched when looking 5-10 years into the future) what&#x27;s the point in learning these things?<p>If someone like me is looking to build skills that they hope will be marketable in the future, what are we supposed to focus on now? How are we supposed to know what won&#x27;t just be made obsolete by a smarter computer?<p>The reason the time tracker I built took me so long is I did things wrong many times and had to go back and rebuild them. I learned about time zones, handling offline + syncing across devices, indexedDB, matching up state across tabs, web locks, lots of cool tech and it was all interesting and fun, but I was also hoping these skills I spent time on would contribute to a career down the road.<p>Now I&#x27;m not so sure. And I don&#x27;t know what to focus on next. I like learning, but I also need to make money to survive. Do I start a poop scooping business or something?<p>How am I supposed to know what to invest my time into career-wise when things are changing so quickly?",
      "time": 1796665056,
      "title": "Ask HN: Is learning a waste of time?",
      "type": "story"
    },
    {
      "by": "lnyan",
      "descendants": 10,
      "id": 50803387,
      "kids": [
        50804238,
        50804852,
        50804878,
        50804808,
        50804696,
        50803828,
        50804039
      ],
      "score": 72,
      "time": 1796695403,
      "title": "Neural Deformable Optimizer: a learned iterative solver for cloth simulation",
      "type": "story",
      "url": "https://zhoujingyu.com/nedo/"
    },
    {
      "by": "talboren",
      "descendants": 65,
      "id": 50800830,
      "kids": [
        50803735,
        50804074,
        50800912,
        50801404,
        50801277,
        50801572,
        50802972,
        50803811,
        50803327,
        50801996,
        50802055,
        50804387,
        50801170,
        50802855,
        50803498,
        50803362,
        50804486,
        50801253,
        50802533,
        50801378,
        50801864
      ],
      "score": 224,
      "time": 1796678441,
      "title": "21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets",
      "type": "story",
      "url": "https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/"
    },
    {
      "by": "haunter",
      "descendants": 34,
      "id": 50767286,
      "kids": [
        50804912,
        50804237,
        50804162,
        50804652,
        50804779,
        50804885,
        50804152,
        50804487,
        50804540,
        50804837
      ],
      "score": 38,
      "time": 1796420433,
      "title": "Real Tracks Are Becoming Too Expensive for Racing Games",
      "type": "story",
      "url": "https://www.thedrive.com/news/real-tracks-are-becoming-too-expensive-for-racing-games"
    },
    {
      "by": "nathanfig",
      "descendants": 289,
      "id": 50797510,
      "kids": [
        50800620,
        50800945,
        50798897,
        50798184,
        50798097,
        50804018,
        50799937,
        50800479,
        50798401,
        50801543,
        50800290,
        50798697,
        50801432,
        50801263,
        50799536,
        50799082,
        50800445,
        50798631,
        50800189,
        50798698,
        50800650,
        50801416,
        50799460,
        50799783,
        50801614,
        50800367,
        50802094,
        50804300,
        50802159,
        50800695,
        50802619,
        50804311,
        50798654,
        50801306,
        50800749,
        50799978,
        50798213,
        50799510,
        50799607,
        50799391,
        50801245,
        50803698,
        50801435,
        50800560,
        50799614,
        50798695,
        50804778,
        50802913,
        50802091,
        50798346,
        50798651,
        50799261,
        50800125,
        50797978,
        50799831,
        50799740,
        50798276
      ],
      "score": 513,
      "time": 1796662854,
      "title": "They are vibecoding in the field",
      "type": "story",
      "url": "https://fig.blue/posts/they-are-vibecoding-in-the-field/"
    },
    {
      "by": "handfuloflight",
      "descendants": 100,
      "id": 50799662,
      "kids": [
        50801003,
        50800331,
        50803318,
        50800863,
        50800397,
        50801528,
        50800450,
        50802688,
        50800234,
        50801426,
        50801973,
        50799731,
        50800682,
        50803930,
        50803552,
        50801159,
        50800340,
        50800313,
        50800065,
        50801433,
        50801842,
        50801424,
        50801126,
        50802569,
        50802024,
        50800107,
        50800116,
        50801088,
        50804841,
        50804562,
        50804323,
        50801792,
        50800821,
        50800119,
        50800900,
        50802782,
        50800263
      ],
      "score": 325,
      "time": 1796672994,
      "title": "Cohere Transcribe 2: Open-Weight Speech Recognition",
      "type": "story",
      "url": "https://cohere.com/blog/transcribe-2"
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

