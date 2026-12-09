# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-09 06:32:07 UTC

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
      "forks": 10770,
      "added_stars": 17137,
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
      "forks": 2661,
      "added_stars": 1782,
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
      "author": "Infisical",
      "repo": "infisical",
      "avatar": "https://github.com/Infisical.png",
      "repo_link": "https://github.com/Infisical/infisical",
      "desc": "Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2914,
      "added_stars": 2408,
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
      "author": "WhiteTowerAI",
      "repo": "ohmygame",
      "avatar": "https://github.com/WhiteTowerAI.png",
      "repo_link": "https://github.com/WhiteTowerAI/ohmygame",
      "desc": "The open-source studio for making games with AI. Your own one-person game studio. Everything you need to make games with AI, in one app. Game canvas. Bring your own key.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 683,
      "added_stars": 1874,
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
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1813,
      "added_stars": 2222,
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
      "author": "ArnasDon",
      "repo": "wacrm",
      "avatar": "https://github.com/ArnasDon.png",
      "repo_link": "https://github.com/ArnasDon/wacrm",
      "desc": "Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7670,
      "added_stars": 1051,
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
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1699,
      "added_stars": 5688,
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
      "author": "croffasia",
      "repo": "itsaplan",
      "avatar": "https://github.com/croffasia.png",
      "repo_link": "https://github.com/croffasia/itsaplan",
      "desc": "⭐️⭐️⭐️ Open-source, self-hosted alternative to Linear and Plane. Project management and issue tracking where teams and AI agents work side by side to plan and ship products.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 425,
      "added_stars": 460,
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
    },
    {
      "author": "ChromeDevTools",
      "repo": "chrome-devtools-mcp",
      "avatar": "https://github.com/ChromeDevTools.png",
      "repo_link": "https://github.com/ChromeDevTools/chrome-devtools-mcp",
      "desc": "Chrome DevTools for coding agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5265,
      "added_stars": 2125,
      "builtBy": [
        {
          "username": "OrKoN",
          "href": "https://github.com/OrKoN",
          "avatar": "https://avatars.githubusercontent.com/u/399150"
        },
        {
          "username": "Lightning00Blade",
          "href": "https://github.com/Lightning00Blade",
          "avatar": "https://avatars.githubusercontent.com/u/34244704"
        },
        {
          "username": "yulunz",
          "href": "https://github.com/yulunz",
          "avatar": "https://avatars.githubusercontent.com/u/11618243"
        },
        {
          "username": "browser-automation-bot",
          "href": "https://github.com/browser-automation-bot",
          "avatar": "https://avatars.githubusercontent.com/u/133232582"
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
      "forks": 3590,
      "added_stars": 112,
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
      "forks": 6102,
      "added_stars": 1525,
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
      "author": "yc-software",
      "repo": "qm",
      "avatar": "https://github.com/yc-software.png",
      "repo_link": "https://github.com/yc-software/qm",
      "desc": "Multiplayer agent harness for teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2046,
      "added_stars": 392,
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
      "author": "fluxerapp",
      "repo": "fluxer",
      "avatar": "https://github.com/fluxerapp.png",
      "repo_link": "https://github.com/fluxerapp/fluxer",
      "desc": "A free and open source instant messaging and VoIP chat app built for friends, groups, and communities.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 918,
      "added_stars": 254,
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
      "author": "iptv-org",
      "repo": "iptv",
      "avatar": "https://github.com/iptv-org.png",
      "repo_link": "https://github.com/iptv-org/iptv",
      "desc": "Collection of publicly available IPTV channels from all over the world",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8765,
      "added_stars": 1200,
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
      "author": "BytePioneer-AI",
      "repo": "codex-host",
      "avatar": "https://github.com/BytePioneer-AI.png",
      "repo_link": "https://github.com/BytePioneer-AI/codex-host",
      "desc": "Codex-grade GUI for multi-agent coding — seamless cross-harness delegation, multi-agent group chats, and cross-machine agent collaboration. Codex 级简洁体验：跨 Harness 委派 · 多 Agent 群聊 · 跨机器协作。",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 390,
      "added_stars": 228,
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
      "author": "lucasmarkes",
      "repo": "hairline",
      "avatar": "https://github.com/lucasmarkes.png",
      "repo_link": "https://github.com/lucasmarkes/hairline",
      "desc": "Isometric line figures that answer the pointer. For React and for anything with a DOM.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 310,
      "added_stars": 439,
      "builtBy": [
        {
          "username": "lucasmarkes",
          "href": "https://github.com/lucasmarkes",
          "avatar": "https://avatars.githubusercontent.com/u/66750157"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "m14r41",
      "repo": "PentestingEverything",
      "avatar": "https://github.com/m14r41.png",
      "repo_link": "https://github.com/m14r41/PentestingEverything",
      "desc": "Complete Solution for VAPT/AppSec and Pentesting Guide: Web | Mobile | API | Thick Client | Source Code Review | DevSecOps | Wireless | Network Pentesting | SAST | DAST etc...",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 561,
      "added_stars": 103,
      "builtBy": [
        {
          "username": "m14r41",
          "href": "https://github.com/m14r41",
          "avatar": "https://avatars.githubusercontent.com/u/95265573"
        },
        {
          "username": "InfoBugs",
          "href": "https://github.com/InfoBugs",
          "avatar": "https://avatars.githubusercontent.com/u/96067790"
        },
        {
          "username": "0xKayala",
          "href": "https://github.com/0xKayala",
          "avatar": "https://avatars.githubusercontent.com/u/16838353"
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
      "forks": 4474,
      "added_stars": 3273,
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
      "forks": 9497,
      "added_stars": 863,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15113,
      "added_stars": 1059,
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
      "author": "opensandbox-group",
      "repo": "OpenSandbox",
      "avatar": "https://github.com/opensandbox-group.png",
      "repo_link": "https://github.com/opensandbox-group/OpenSandbox",
      "desc": "Secure, Fast, and Extensible Sandbox runtime for AI agents.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1800,
      "added_stars": 1638,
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
      "forks": 7377,
      "added_stars": 7845,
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
      "forks": 3667,
      "added_stars": 1892,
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
      "forks": 6350,
      "added_stars": 702,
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
      "author": "BaaRai",
      "repo": "ARTEX",
      "avatar": "https://github.com/BaaRai.png",
      "repo_link": "https://github.com/BaaRai/ARTEX",
      "desc": "ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 12669,
      "added_stars": 33428,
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
      "author": "docker",
      "repo": "compose",
      "avatar": "https://github.com/docker.png",
      "repo_link": "https://github.com/docker/compose",
      "desc": "Define and run multi-container applications with Docker",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6018,
      "added_stars": 1851,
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
      "author": "agent-substrate",
      "repo": "substrate",
      "avatar": "https://github.com/agent-substrate.png",
      "repo_link": "https://github.com/agent-substrate/substrate",
      "desc": "Agent Substrate: the core system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1001,
      "added_stars": 2691,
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
      "forks": 357,
      "added_stars": 4549,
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
      "added_stars": 2745,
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
      "forks": 596,
      "added_stars": 3604,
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
      "forks": 2469,
      "added_stars": 940,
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
      "author": "RuoJi6",
      "repo": "ARTEX",
      "avatar": "https://github.com/RuoJi6.png",
      "repo_link": "https://github.com/RuoJi6/ARTEX",
      "desc": "Autumn-27/ARTEX 原始仓库开发者，现继续维护开源版本。Original repo developer of Autumn-27/ARTEX, now continuing the open-source version.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2020,
      "added_stars": 2049,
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
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "The team workspace for coding agents. Connect Antigravity, Claude Code, Codex, and more to one shared board. Self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7851,
      "added_stars": 4515,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19488,
      "added_stars": 4229,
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
      "author": "google",
      "repo": "agentmesh",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/agentmesh",
      "desc": "Agent Mesh",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 261,
      "added_stars": 731,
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
      "author": "juanfont",
      "repo": "headscale",
      "avatar": "https://github.com/juanfont.png",
      "repo_link": "https://github.com/juanfont/headscale",
      "desc": "An open source, self-hosted implementation of the Tailscale control server",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2714,
      "added_stars": 1261,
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
      "author": "netdata",
      "repo": "netdata",
      "avatar": "https://github.com/netdata.png",
      "repo_link": "https://github.com/netdata/netdata",
      "desc": "Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6767,
      "added_stars": 632,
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
      "author": "moby",
      "repo": "moby",
      "avatar": "https://github.com/moby.png",
      "repo_link": "https://github.com/moby/moby",
      "desc": "The Moby Project - a collaborative project for the container ecosystem to assemble container-based systems",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19331,
      "added_stars": 228,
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
      "forks": 1016,
      "added_stars": 1037,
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
      "forks": 3458,
      "added_stars": 31462,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7499,
      "added_stars": 15596,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24133,
      "added_stars": 17301,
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
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6650,
      "added_stars": 13760,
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
      "forks": 9275,
      "added_stars": 6583,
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
      "forks": 1165,
      "added_stars": 10400,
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
      "forks": 1543,
      "added_stars": 6588,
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
      "forks": 59798,
      "added_stars": 9209,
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
      "forks": 9961,
      "added_stars": 11339,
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
      "forks": 16951,
      "added_stars": 14855,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6207,
      "added_stars": 12331,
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
      "author": "NVIDIA",
      "repo": "auto-ontology",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/auto-ontology",
      "desc": "Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1812,
      "added_stars": 9654,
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
      "author": "Jakeschincariol",
      "repo": "founder-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/founder-skill",
      "desc": "Eleven free Claude skills that test a business before you launch it: a board trained on Hormozi, Thiel and Jobs, a marketing director, a CFO, and a consumer panel of 100 buyer agents. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 810,
      "added_stars": 3526,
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
      "repo": "instagram-agent-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/instagram-agent-skill",
      "desc": "Thirteen Claude skills that run an Instagram account: Reels off 26 scored hook formulas, a viral research skill, a caption linter, and a humanizer. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1988,
      "added_stars": 7274,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1954,
      "added_stars": 4338,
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
      "forks": 3508,
      "added_stars": 4374,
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
      "forks": 2534,
      "added_stars": 2973,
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
      "forks": 3789,
      "added_stars": 838,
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
      "author": "anthropics",
      "repo": "claude-quickstarts",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-quickstarts",
      "desc": "A collection of projects designed to help developers quickly get started with building deployable applications using the Claude API",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3641,
      "added_stars": 3005,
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
      "author": "AgriciDaniel",
      "repo": "claude-seo",
      "avatar": "https://github.com/AgriciDaniel.png",
      "repo_link": "https://github.com/AgriciDaniel/claude-seo",
      "desc": "Universal SEO skill for Claude Code. 29 sub-skills + 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, agent readiness (Lighthouse Agentic Browsing, WebMCP, llms.txt), backlinks, local SEO, e-commerce, international SEO, Google APIs, and PDF/HTML/Excel reporting. 11 optional extensions for live SEO data.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 4510,
      "added_stars": 7917,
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
      "author": "yt-dlp",
      "repo": "yt-dlp",
      "avatar": "https://github.com/yt-dlp.png",
      "repo_link": "https://github.com/yt-dlp/yt-dlp",
      "desc": "A feature-rich command-line audio/video downloader",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 19050,
      "added_stars": 8358,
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
      "title": "Nano Banana is back, with everything you asked for and even more!",
      "description": "Every time I talk about Nano Banana on stage or scroll through your comments, I hear the same...",
      "url": "https://dev.to/googleai/nano-banana-is-back-with-everything-you-asked-for-and-even-more-3d6l",
      "tags": "gemini, nanobanana, ai, tutorial",
      "reactions": 30,
      "comments": 0,
      "reading_time": 18,
      "author": "giom_v"
    },
    {
      "title": "The latent heat of developer tools",
      "description": "Switching out parts in your developer stack can be expensive. Sure, agentic coding makes it faster...",
      "url": "https://blog.mlh.com/the-latent-heat-of-developer-tools-529b",
      "tags": "devtools, devrel, productivity, programming",
      "reactions": 32,
      "comments": 6,
      "reading_time": 5,
      "author": "matthewrevell"
    },
    {
      "title": "Rebuilding Amplify for a World Where Everybody Builds",
      "description": "The new Amplify makes it simpler to go from code to live on AWS.  I have worked on Amplify for the...",
      "url": "https://dev.to/aspittel/rebuilding-amplify-for-a-world-where-everybody-builds-1806",
      "tags": "frontend, ai, webdev, javascript",
      "reactions": 22,
      "comments": 3,
      "reading_time": 5,
      "author": "aspittel"
    },
    {
      "title": "Reuse, Recreate, or Clone? Give Each Browser AI Task the Right Session",
      "description": "Two event briefs pass through the same browser AI feature. The first mentions a venue and date. The...",
      "url": "https://dev.to/gde/reuse-recreate-or-clone-give-each-browser-ai-task-the-right-session-5a5k",
      "tags": "ai, webdev, typescript, performance",
      "reactions": 27,
      "comments": 32,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-540d",
      "tags": "top7, discuss",
      "reactions": 64,
      "comments": 12,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Agents on Constrained Deployments: Gemma 4 E2B on a 4 GB GTX 1650 Ti",
      "description": "Gemma 4 E2B on a 4 GB laptop GTX 1650 Ti answered the same tool-calling tasks as on an 8 GB RTX 3050, level in five of six settings. Thinking on with a new conversation per task reached 322 of 500, against 323 on the 3050, at 2.03x the time.",
      "url": "https://dev.to/gde/agents-on-constrained-deployments-gemma-4-e2b-on-a-4-gb-gtx-1650-ti-3h7k",
      "tags": "gemma, llm, agents, ai",
      "reactions": 21,
      "comments": 0,
      "reading_time": 12,
      "author": "xbill"
    },
    {
      "title": "Why Your AGENTS.md Rots: The 9.87% Reflex Ceiling, the D < N * C Law, and Keeping Agent Guardrails Fresh After Compaction",
      "description": "Answering the toughest engineering questions from Part 5: why prose rules still lose 9.87% of the time, the D < N * C crossover law for deterministic locks, garbage-collecting stale scars with Turn-2 probes, and surviving context compaction and anchoring.",
      "url": "https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4",
      "tags": "ai, programming, architecture, softwareengineering",
      "reactions": 39,
      "comments": 80,
      "reading_time": 17,
      "author": "randalschwartz"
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
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 129,
      "comments": 83,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "GKE across two regions: two failover layers, each with its own job",
      "description": "A multi-cluster Gateway for traffic from clients, Istio ambient multi-cluster for traffic between services. Each layer measured on its own, then together with a database failover, a zone loss and a region with no nodes.",
      "url": "https://dev.to/gde/gke-across-two-regions-two-failover-layers-each-with-its-own-job-21km",
      "tags": "googlecloud, kubernetes, devops, architecture",
      "reactions": 15,
      "comments": 0,
      "reading_time": 17,
      "author": "migas_moreno"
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
      "title": "Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad",
      "url": "https://web.eecs.umich.edu/~paulgrub/essay.html",
      "score": 1,
      "comments": 0,
      "tags": [
        "ai",
        "cryptography",
        "law",
        "rant"
      ],
      "id": "fibogi"
    },
    {
      "title": "A homebrew 16K Sord M5 cartridge board",
      "url": "https://www.leadedsolder.com/2026/12/08/sord-m5-romcart-part-two.html",
      "score": 1,
      "comments": 0,
      "tags": [
        "hardware",
        "retrocomputing"
      ],
      "id": "99gsup"
    },
    {
      "title": "Making rustc faster with TPDE",
      "url": "https://technop.org/blog/tpde/",
      "score": 19,
      "comments": 3,
      "tags": [
        "performance",
        "rust"
      ],
      "id": "xtgdzi"
    },
    {
      "title": "The life of a composer",
      "url": "https://composer.pablostanley.com/",
      "score": 0,
      "comments": 2,
      "tags": [
        "web"
      ],
      "id": "gdsslp"
    },
    {
      "title": "Who compiled the compiler? Verifying the OCaml bootstrap",
      "url": "https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/",
      "score": 23,
      "comments": 0,
      "tags": [
        "ml",
        "plt"
      ],
      "id": "nx1gyj"
    },
    {
      "title": "Inside the Intel 8087 chip: logarithm algorithms",
      "url": "http://www.righto.com/2026/12/intel-8087-logarithm-microcode.html",
      "score": 11,
      "comments": 0,
      "tags": [
        "hardware",
        "historical",
        "reversing"
      ],
      "id": "g2hqby"
    },
    {
      "title": "Zig, C, Rust and Go: Which One for Which Job",
      "url": "https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/",
      "score": 31,
      "comments": 16,
      "tags": [
        "c",
        "go",
        "rust",
        "zig"
      ],
      "id": "3z3qdb"
    },
    {
      "title": "Anneal : Formal verification for Rust programs in Lean 4",
      "url": "https://anneal.rs/",
      "score": 14,
      "comments": 9,
      "tags": [
        "formalmethods"
      ],
      "id": "kyccuk"
    },
    {
      "title": "An open letter to web framework authors",
      "url": "https://open-letter-web-devs.stardustdb.com/",
      "score": 10,
      "comments": 9,
      "tags": [
        "performance",
        "web"
      ],
      "id": "cghdnp"
    },
    {
      "title": "Formatting code blocks in HTML",
      "url": "https://ratfactor.com/cards/html-code-blocks",
      "score": 16,
      "comments": 10,
      "tags": [
        "browsers",
        "web"
      ],
      "id": "1uvn7d"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "droidjj",
      "descendants": 56,
      "id": 50818064,
      "kids": [
        50818670,
        50818184,
        50818647,
        50818459,
        50818233,
        50818086,
        50818510,
        50818208,
        50818540,
        50818788,
        50818364,
        50818673,
        50818498,
        50818240,
        50819087,
        50818205,
        50818215,
        50818481
      ],
      "score": 178,
      "time": 1796787024,
      "title": "Anneal – Formal verification for Rust programs in Lean 4",
      "type": "story",
      "url": "https://github.com/google/anneal"
    },
    {
      "by": "ollin",
      "descendants": 479,
      "id": 50810966,
      "kids": [
        50811205,
        50812110,
        50811996,
        50811215,
        50812346,
        50811533,
        50811304,
        50811675,
        50811542,
        50816842,
        50811535,
        50811111,
        50818330,
        50812424,
        50812111,
        50817015,
        50813686,
        50813478,
        50811520,
        50816341,
        50813499,
        50816520,
        50813580,
        50812668,
        50812064,
        50814629,
        50818902,
        50814226,
        50815350,
        50815571,
        50815403,
        50816286,
        50816701,
        50811101,
        50812880,
        50811960,
        50813593,
        50816479,
        50813840,
        50814060,
        50811146,
        50813370,
        50814162,
        50811193,
        50811295,
        50811222,
        50813932,
        50811167,
        50815773,
        50815020,
        50812442,
        50811284,
        50813821,
        50812163,
        50817845,
        50814428,
        50813200,
        50811810,
        50811366,
        50811319,
        50811088,
        50812618,
        50811513,
        50811065,
        50812161,
        50817559,
        50811317,
        50818499,
        50818797,
        50813094,
        50811280,
        50811494,
        50814227,
        50816249,
        50812944,
        50812472,
        50811759,
        50812233,
        50811862,
        50811125
      ],
      "score": 975,
      "time": 1796749435,
      "title": "Nano Banana 3",
      "type": "story",
      "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
    },
    {
      "by": "greenchair",
      "descendants": 15,
      "id": 50778583,
      "kids": [
        50819035,
        50818938,
        50818980,
        50818924,
        50819156,
        50818852,
        50819014,
        50819140
      ],
      "score": 39,
      "time": 1796509719,
      "title": "Windows Subsystem for macOS",
      "type": "story",
      "url": "https://github.com/mxhm11cr/WSM"
    },
    {
      "by": "tech234a",
      "descendants": 12,
      "id": 50771154,
      "kids": [
        50818339,
        50818379,
        50818880,
        50818543
      ],
      "score": 81,
      "time": 1796455602,
      "title": "Chrome switched config signing from P-256 to hybrid post-quantum MLDSA and P-256",
      "type": "story",
      "url": "https://twitter.com/paulmillr/status/2129049156719427881"
    },
    {
      "by": "tptacek",
      "descendants": 110,
      "id": 50813672,
      "kids": [
        50817008,
        50816123,
        50818930,
        50816836,
        50818004,
        50817517,
        50815187,
        50818414,
        50816487,
        50814744,
        50814861,
        50816537,
        50813906,
        50816079,
        50816596,
        50815190,
        50814870,
        50814924,
        50818962,
        50817690,
        50815686,
        50817158,
        50817216,
        50816961,
        50817920,
        50814954,
        50818308,
        50815604,
        50818945,
        50815881
      ],
      "score": 300,
      "time": 1796759850,
      "title": "Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad",
      "type": "story",
      "url": "https://web.eecs.umich.edu/~paulgrub/essay.html"
    },
    {
      "by": "encyclopedism",
      "descendants": 542,
      "id": 50809071,
      "kids": [
        50817539,
        50815185,
        50810384,
        50809857,
        50818856,
        50809601,
        50809552,
        50818971,
        50810276,
        50810294,
        50816427,
        50810886,
        50816169,
        50810770,
        50812691,
        50809536,
        50812802,
        50812959,
        50810270,
        50813900,
        50809542,
        50811981,
        50810946,
        50813063,
        50810990,
        50810233,
        50818991,
        50814735,
        50809884,
        50809834,
        50814604,
        50810134,
        50815351,
        50814893,
        50816928,
        50810172,
        50811470,
        50809813,
        50814621,
        50809633,
        50809531,
        50816564,
        50810073,
        50817292,
        50814342,
        50809788,
        50810705,
        50809670,
        50809927,
        50810870,
        50815702,
        50809796
      ],
      "score": 794,
      "time": 1796741333,
      "title": "On Donald Knuth’s lecture “Claude and The Art of Computer Programming”",
      "type": "story",
      "url": "https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end"
    },
    {
      "by": "lnivlac",
      "descendants": 88,
      "id": 50813095,
      "kids": [
        50814371,
        50814045,
        50814573,
        50815302,
        50817161,
        50817067,
        50816534,
        50815163,
        50813408,
        50815279,
        50814078,
        50816236,
        50815878,
        50816480,
        50815485,
        50816130,
        50813497,
        50813428,
        50813779,
        50815591,
        50814343
      ],
      "score": 364,
      "time": 1796757550,
      "title": "Vega",
      "type": "story",
      "url": "https://www.nianticspatial.com/blog/vega"
    },
    {
      "by": "vinhnx",
      "descendants": 141,
      "id": 50810899,
      "kids": [
        50813561,
        50811850,
        50814578,
        50813032,
        50813123,
        50812628,
        50812633,
        50817800,
        50812741,
        50814635,
        50815242,
        50818387,
        50812946,
        50812408,
        50814251,
        50818130,
        50815344,
        50813401,
        50815613,
        50812360,
        50816232,
        50813219,
        50812102,
        50813958,
        50818584,
        50818378,
        50815096,
        50812448,
        50811757
      ],
      "score": 401,
      "time": 1796749216,
      "title": "State of AI, 2026",
      "type": "story",
      "url": "https://openrouter.ai/state-of-ai/2026"
    },
    {
      "by": "bryanrasmussen",
      "descendants": 4,
      "id": 50782476,
      "kids": [
        50818829,
        50819031
      ],
      "score": 45,
      "time": 1796550205,
      "title": "Lapis Lazuli Found in Japan for First Time in Niigata",
      "type": "story",
      "url": "https://japan-forward.com/lapis-lazuli-niigata-itoigawa-first-discovery/"
    },
    {
      "by": "mr_person",
      "descendants": 0,
      "id": 50818260,
      "kids": [
        50818886
      ],
      "score": 15,
      "time": 1796789102,
      "title": "Daemonless.io: Over 160 native FreeBSD OCI containers",
      "type": "story",
      "url": "https://daemonless.io/"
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

