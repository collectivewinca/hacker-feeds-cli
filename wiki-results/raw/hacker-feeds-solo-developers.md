# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-23 06:25:51 UTC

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
      "forks": 666,
      "added_stars": 8028,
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
      "author": "twobirdsfly",
      "repo": "Hentai-Park",
      "avatar": "https://github.com/twobirdsfly.png",
      "repo_link": "https://github.com/twobirdsfly/Hentai-Park",
      "desc": "跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2388,
      "added_stars": 7768,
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
          "username": "Plastic-time",
          "href": "https://github.com/Plastic-time",
          "avatar": "https://avatars.githubusercontent.com/u/247457381"
        },
        {
          "username": "sucipnoto5-bit",
          "href": "https://github.com/sucipnoto5-bit",
          "avatar": "https://avatars.githubusercontent.com/u/266496692"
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
      "forks": 13360,
      "added_stars": 19518,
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
      "author": "garrytan",
      "repo": "gstack",
      "avatar": "https://github.com/garrytan.png",
      "repo_link": "https://github.com/garrytan/gstack",
      "desc": "Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 21504,
      "added_stars": 1340,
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
      "author": "yikart",
      "repo": "AiToEarn",
      "avatar": "https://github.com/yikart.png",
      "repo_link": "https://github.com/yikart/AiToEarn",
      "desc": "Let's use AI to Earn!",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5294,
      "added_stars": 1713,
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
      "author": "CherryHQ",
      "repo": "cherry-studio",
      "avatar": "https://github.com/CherryHQ.png",
      "repo_link": "https://github.com/CherryHQ/cherry-studio",
      "desc": "Your AI workspace for models, agents, and productivity.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5434,
      "added_stars": 319,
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
      "author": "bookorbit",
      "repo": "bookorbit",
      "avatar": "https://github.com/bookorbit.png",
      "repo_link": "https://github.com/bookorbit/bookorbit",
      "desc": "BookOrbit: Your Reading Space",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 678,
      "added_stars": 743,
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
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10566,
      "added_stars": 6148,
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
      "author": "cloudflare",
      "repo": "cloudflare-os",
      "avatar": "https://github.com/cloudflare.png",
      "repo_link": "https://github.com/cloudflare/cloudflare-os",
      "desc": "Agent workspace built on Cloudflare Workers for creating documents, building apps, and running agents with your company’s context and systems.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1536,
      "added_stars": 171,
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
      "author": "anomalyco",
      "repo": "models.dev",
      "avatar": "https://github.com/anomalyco.png",
      "repo_link": "https://github.com/anomalyco/models.dev",
      "desc": "An open-source database of AI models.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2464,
      "added_stars": 113,
      "builtBy": [
        {
          "username": "rekram1-node",
          "href": "https://github.com/rekram1-node",
          "avatar": "https://avatars.githubusercontent.com/u/63023139"
        },
        {
          "username": "fwang",
          "href": "https://github.com/fwang",
          "avatar": "https://avatars.githubusercontent.com/u/83515"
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
      "forks": 1635,
      "added_stars": 257,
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
      "author": "CodebuffAI",
      "repo": "freebuff",
      "avatar": "https://github.com/CodebuffAI.png",
      "repo_link": "https://github.com/CodebuffAI/freebuff",
      "desc": "Free unlimited AI coding agent for desktop, terminal (CLI), browser, and full-stack app deployment — plus Buffy personal AI assistant. Used by 1M+ developers.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1654,
      "added_stars": 331,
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
      "author": "l0ng-ai",
      "repo": "openidea",
      "avatar": "https://github.com/l0ng-ai.png",
      "repo_link": "https://github.com/l0ng-ai/openidea",
      "desc": "The IDE you know, rebuilt in Rust. IntelliJ IDEA–style keymap, tool windows and search-everywhere in a fast native app: editor, code insight, debugger, Git, terminal, database and HTTP clients for 60+ languages.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1638,
      "added_stars": 1497,
      "builtBy": [
        {
          "username": "l0ng-ai",
          "href": "https://github.com/l0ng-ai",
          "avatar": "https://avatars.githubusercontent.com/u/24760907"
        },
        {
          "username": "wildcatDownstairs",
          "href": "https://github.com/wildcatDownstairs",
          "avatar": "https://avatars.githubusercontent.com/u/26499420"
        },
        {
          "username": "dengliu",
          "href": "https://github.com/dengliu",
          "avatar": "https://avatars.githubusercontent.com/u/5108773"
        },
        {
          "username": "audichuang",
          "href": "https://github.com/audichuang",
          "avatar": "https://avatars.githubusercontent.com/u/72485427"
        },
        {
          "username": "arookieofc",
          "href": "https://github.com/arookieofc",
          "avatar": "https://avatars.githubusercontent.com/u/47634756"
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
      "forks": 8047,
      "added_stars": 2114,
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
      "author": "konvajs",
      "repo": "konva",
      "avatar": "https://github.com/konvajs.png",
      "repo_link": "https://github.com/konvajs/konva",
      "desc": "Konva.js is an HTML5 Canvas JavaScript framework for interactive graphics, design editors, whiteboards, and diagrams. Scene graph with events, drag and drop, transforms, animations, and export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1144,
      "added_stars": 230,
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
      "author": "cline",
      "repo": "cline",
      "avatar": "https://github.com/cline.png",
      "repo_link": "https://github.com/cline/cline",
      "desc": "Autonomous coding agent as an SDK, IDE extension, or CLI assistant.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8218,
      "added_stars": 228,
      "builtBy": [
        {
          "username": "saoudrizwan",
          "href": "https://github.com/saoudrizwan",
          "avatar": "https://avatars.githubusercontent.com/u/7799382"
        },
        {
          "username": "abeatrix",
          "href": "https://github.com/abeatrix",
          "avatar": "https://avatars.githubusercontent.com/u/68532117"
        },
        {
          "username": "celestial-vault",
          "href": "https://github.com/celestial-vault",
          "avatar": "https://avatars.githubusercontent.com/u/58194240"
        },
        {
          "username": "arafatkatze",
          "href": "https://github.com/arafatkatze",
          "avatar": "https://avatars.githubusercontent.com/u/11155207"
        },
        {
          "username": "BarreiroT",
          "href": "https://github.com/BarreiroT",
          "avatar": "https://avatars.githubusercontent.com/u/52393857"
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
      "forks": 836,
      "added_stars": 406,
      "builtBy": [
        {
          "username": "ZqyDaoDao",
          "href": "https://github.com/ZqyDaoDao",
          "avatar": "https://avatars.githubusercontent.com/u/23370107"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "author": "davidondrej",
      "repo": "cloudroom",
      "avatar": "https://github.com/davidondrej.png",
      "repo_link": "https://github.com/davidondrej/cloudroom",
      "desc": "Cloud agents for any harness. Claude Code, Codex, Pi, and OpenCode run in isolated sandboxes, and live sessions move between your Mac and the cloud.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 435,
      "added_stars": 334,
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
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 404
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
      "forks": 18066,
      "added_stars": 34089,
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
          "username": "renaesop",
          "href": "https://github.com/renaesop",
          "avatar": "https://avatars.githubusercontent.com/u/5894477"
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
      "forks": 407,
      "added_stars": 5117,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15134,
      "added_stars": 1016,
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
      "forks": 9486,
      "added_stars": 925,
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
      "forks": 8059,
      "added_stars": 4414,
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
      "forks": 3740,
      "added_stars": 2267,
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
      "forks": 1117,
      "added_stars": 1748,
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
      "author": "syncthing",
      "repo": "syncthing",
      "avatar": "https://github.com/syncthing.png",
      "repo_link": "https://github.com/syncthing/syncthing",
      "desc": "Open Source Continuous File Synchronization",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5719,
      "added_stars": 1695,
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
      "forks": 2197,
      "added_stars": 1050,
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
      "author": "traefik",
      "repo": "traefik",
      "avatar": "https://github.com/traefik.png",
      "repo_link": "https://github.com/traefik/traefik",
      "desc": "The Cloud Native Application Proxy",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6405,
      "added_stars": 766,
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
      "forks": 13898,
      "added_stars": 6358,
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
      "author": "t8y2",
      "repo": "motty",
      "avatar": "https://github.com/t8y2.png",
      "repo_link": "https://github.com/t8y2/motty",
      "desc": "SSH, SFTP, port forwarding, VNC/RDP and an AI assistant、MCP in one native window — a Go desktop app built on Viva, with no webview.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 493,
      "added_stars": 3566,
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
      "forks": 1992,
      "added_stars": 2552,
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
      "author": "spf13",
      "repo": "viper",
      "avatar": "https://github.com/spf13.png",
      "repo_link": "https://github.com/spf13/viper",
      "desc": "Go configuration with fangs",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2191,
      "added_stars": 246,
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
      "author": "grafana",
      "repo": "loki",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/loki",
      "desc": "Like Prometheus, but for logs.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4265,
      "added_stars": 590,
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
      "author": "RuoJi6",
      "repo": "ARTEX",
      "avatar": "https://github.com/RuoJi6.png",
      "repo_link": "https://github.com/RuoJi6/ARTEX",
      "desc": "Autumn-27/ARTEX 原始仓库开发者，现继续维护开源版本。Original repo developer of Autumn-27/ARTEX, now continuing the open-source version.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2448,
      "added_stars": 1839,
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
      "author": "fluxcd",
      "repo": "flux2",
      "avatar": "https://github.com/fluxcd.png",
      "repo_link": "https://github.com/fluxcd/flux2",
      "desc": "Open and extensible continuous delivery solution for Kubernetes. Powered by GitOps Toolkit.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 859,
      "added_stars": 364,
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
      "author": "googleapis",
      "repo": "mcp-toolbox",
      "avatar": "https://github.com/googleapis.png",
      "repo_link": "https://github.com/googleapis/mcp-toolbox",
      "desc": "MCP Toolbox for Databases is an open source MCP server for databases.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1868,
      "added_stars": 441,
      "builtBy": [
        {
          "username": "Yuan325",
          "href": "https://github.com/Yuan325",
          "avatar": "https://avatars.githubusercontent.com/u/45984206"
        },
        {
          "username": "duwenxin99",
          "href": "https://github.com/duwenxin99",
          "avatar": "https://avatars.githubusercontent.com/u/117315983"
        },
        {
          "username": "twishabansal",
          "href": "https://github.com/twishabansal",
          "avatar": "https://avatars.githubusercontent.com/u/58483338"
        },
        {
          "username": "averikitsch",
          "href": "https://github.com/averikitsch",
          "avatar": "https://avatars.githubusercontent.com/u/6519888"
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
      "added_stars": 1324,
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
      "author": "k3s-io",
      "repo": "k3s",
      "avatar": "https://github.com/k3s-io.png",
      "repo_link": "https://github.com/k3s-io/k3s",
      "desc": "Lightweight Kubernetes",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2840,
      "added_stars": 443,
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
      "forks": 5524,
      "added_stars": 547,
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
      "author": "tinygo-org",
      "repo": "tinygo",
      "avatar": "https://github.com/tinygo-org.png",
      "repo_link": "https://github.com/tinygo-org/tinygo",
      "desc": "Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1168,
      "added_stars": 360,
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
      "author": "rancher",
      "repo": "rancher",
      "avatar": "https://github.com/rancher.png",
      "repo_link": "https://github.com/rancher/rancher",
      "desc": "Complete container management platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3274,
      "added_stars": 472,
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
      "author": "HuskerMinion",
      "repo": "techo5",
      "avatar": "https://github.com/HuskerMinion.png",
      "repo_link": "https://github.com/HuskerMinion/techo5",
      "desc": "Open firmware for Amazon Echo Shows, the Echo Spot and other smart displays: Alpine Linux instead of Fire OS, no Alexa. A local Home Assistant voice satellite with its own touch screen, on-device wake word and signed A/B updates.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 234,
      "added_stars": 1098,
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
          "username": "miraassist",
          "href": "https://github.com/miraassist",
          "avatar": "https://avatars.githubusercontent.com/u/343333049"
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
      "forks": 3516,
      "added_stars": 23986,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11218,
      "added_stars": 7277,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7743,
      "added_stars": 14720,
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
      "forks": 6810,
      "added_stars": 13189,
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
      "forks": 24633,
      "added_stars": 12610,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2520,
      "added_stars": 2395,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1403,
      "added_stars": 9010,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2210,
      "added_stars": 1936,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10001,
      "added_stars": 9475,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7966,
      "added_stars": 5211,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 481,
      "added_stars": 621,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3854,
      "added_stars": 5499,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "3,913+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7785,
      "added_stars": 4126,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2428,
      "added_stars": 5326,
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
      "forks": 63060,
      "added_stars": 11421,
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
      "forks": 2693,
      "added_stars": 2705,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6677,
      "added_stars": 11603,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17532,
      "added_stars": 14790,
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
      "author": "googlecolab",
      "repo": "google-colab-cli",
      "avatar": "https://github.com/googlecolab.png",
      "repo_link": "https://github.com/googlecolab/google-colab-cli",
      "desc": "A CLI for interacting with Google Colab runtimes",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 568,
      "added_stars": 2097,
      "builtBy": [
        {
          "username": "sethtroisi",
          "href": "https://github.com/sethtroisi",
          "avatar": "https://avatars.githubusercontent.com/u/10172976"
        },
        {
          "username": "teeler",
          "href": "https://github.com/teeler",
          "avatar": "https://avatars.githubusercontent.com/u/45395"
        },
        {
          "username": "wh1ter4bb1t-js",
          "href": "https://github.com/wh1ter4bb1t-js",
          "avatar": "https://avatars.githubusercontent.com/u/49929463"
        },
        {
          "username": "hjjackyang",
          "href": "https://github.com/hjjackyang",
          "avatar": "https://avatars.githubusercontent.com/u/77074952"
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
      "forks": 3983,
      "added_stars": 5734,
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
      "reactions": 154,
      "comments": 38,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-g57",
      "tags": "top7, discuss",
      "reactions": 60,
      "comments": 18,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "What the Hack? Students on What They Really Learn at Hackathons",
      "description": "What do you actually get out of a hackathon? Students answer that question best.  This fall, Darin...",
      "url": "https://blog.mlh.com/what-the-hack-students-on-what-they-really-learn-at-hackathons-21ka",
      "tags": "hackathon, career",
      "reactions": 5,
      "comments": 1,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 46,
      "comments": 88,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "Auditing encrypted VPC traffic with VPC Flow Logs encryption_details and jq",
      "description": "Control-plane checks - like auditing Private Google Access settings, firewall rules, or Cloud NAT...",
      "url": "https://dev.to/googlecloud/auditing-encrypted-vpc-traffic-with-vpc-flow-logs-encryptiondetails-and-jq-5flm",
      "tags": "googlecloud, networking, security, observability",
      "reactions": 7,
      "comments": 4,
      "reading_time": 7,
      "author": "zachs"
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
      "title": "One llama.cpp Commit Makes Gemma 4 E2B Read Prompts 2.59x Faster on an Intel Iris Xe",
      "description": "Gemma 4 E2B on the Iris Xe GPU inside a Core i5-1340P laptop, on an October and a December build of llama.cpp. Prompt reading goes from 387 to 1,166 tokens a second, and one Gemma 4 commit accounts for most of it. Replies stay near 20 tokens a second on the GPU and the CPU, and a speculative drafter helps with code.",
      "url": "https://dev.to/gde/one-llamacpp-commit-makes-gemma-4-e2b-read-prompts-259x-faster-on-an-intel-iris-xe-15g7",
      "tags": "gemma, vulkan, llm, llamacpp",
      "reactions": 16,
      "comments": 7,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 104,
      "comments": 63,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Before Blaming a Docker Sandbox Policy, Count the Requests That Arrived",
      "description": "The client reported that it could not reach the receipt service. The service's counter stayed at one....",
      "url": "https://dev.to/gde/before-blaming-a-docker-sandbox-policy-count-the-requests-that-arrived-1n62",
      "tags": "containers, docker, devops, testing",
      "reactions": 20,
      "comments": 18,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Meme Monday",
      "description": "Meme Monday!  Today's cover image comes from the last thread.  DEV is an inclusive space! Humor in...",
      "url": "https://dev.to/ben/meme-monday-278h",
      "tags": "discuss, jokes, watercooler",
      "reactions": 47,
      "comments": 14,
      "reading_time": 1,
      "author": "ben"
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
      "title": "Disproof of a Flagship Hypothesis Leaves Computer Scientists Reeling",
      "url": "https://www.quantamagazine.org/disproof-of-a-flagship-hypothesis-leaves-computer-scientists-reeling-20261221/",
      "score": 2,
      "comments": 0,
      "tags": [
        "compsci"
      ],
      "id": "z1mpzo"
    },
    {
      "title": "Bloom: a (wip) design language for agentic development",
      "url": "https://smallcultfollowing.com/babysteps/blog/2026/12/22/bloom/",
      "score": 2,
      "comments": 0,
      "tags": [
        "building-ai-tooling",
        "plt"
      ],
      "id": "lzueys"
    },
    {
      "title": "why c can get away with incomplete arrays being a \"real type\" but hare can't",
      "url": "https://sebsite.pw/w/20260910-incompletearrays.html",
      "score": 2,
      "comments": 1,
      "tags": [
        "c",
        "plt"
      ],
      "id": "ydk2zi"
    },
    {
      "title": "Using threads and asynchronous exceptions to solve AoC1.1",
      "url": "https://blog.romes.pt/posts/2026-12-03-using-4016017-threads-and-asynchronous-exceptions.html",
      "score": 1,
      "comments": 0,
      "tags": [
        "haskell"
      ],
      "id": "ss1wkp"
    },
    {
      "title": "How fair is the lobste.rs' community regarding self-promo? (2025)",
      "url": "https://aneeshdurg.me/posts/2025/06/12-lobsters/",
      "score": 3,
      "comments": 1,
      "tags": [
        "culture",
        "meta"
      ],
      "id": "hwzqbg"
    },
    {
      "title": "Fast ISO Week Date Algorithms",
      "url": "https://www.benjoffe.com/fast-iso-week-date",
      "score": 4,
      "comments": 0,
      "tags": [
        "math",
        "performance"
      ],
      "id": "lixxuc"
    },
    {
      "title": "Executable PNGs for bare-metal Piet programs",
      "url": "https://goliath32.com/blog/piet.html",
      "score": 3,
      "comments": 0,
      "tags": [
        "art",
        "osdev"
      ],
      "id": "zlmtd2"
    },
    {
      "title": "Blood: a stupidly fast language for building anything",
      "url": "https://blood-lang.org/",
      "score": -2,
      "comments": 4,
      "tags": [
        "programming"
      ],
      "id": "3llrja"
    },
    {
      "title": "tufazip: Learning to Compress a Billion Bytes of Wikipedia",
      "url": "https://tufalabs.ai/research/tufazip/",
      "score": 2,
      "comments": 1,
      "tags": [
        "ai",
        "compsci"
      ],
      "id": "vvmqgf"
    },
    {
      "title": "Spritely Goblins v0.19.0: End-to-end encrypted relays",
      "url": "https://spritely.institute/news/spritely-goblins-v0-19-0-end-to-end-encrypted-relays.html",
      "score": 27,
      "comments": 2,
      "tags": [
        "networking"
      ],
      "id": "ykqvgb"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "BOOSTERHIDROGEN",
      "descendants": 1,
      "id": 51018472,
      "kids": [
        51018743
      ],
      "score": 70,
      "time": 1798001061,
      "title": "UTM 5 brings snapshots and disposable VMs to Apple Virtualization",
      "type": "story",
      "url": "https://github.com/utmapp/UTM/releases/tag/v5.0.8"
    },
    {
      "by": "iamronaldo",
      "descendants": 717,
      "id": 51012156,
      "kids": [
        51013184,
        51013943,
        51014298,
        51014632,
        51012290,
        51012180,
        51012254,
        51018412,
        51012419,
        51012333,
        51014454,
        51013357,
        51019019,
        51016535,
        51014653,
        51012934,
        51012280,
        51012471,
        51012579,
        51014614,
        51015564,
        51013917,
        51013431,
        51018517,
        51012582,
        51012322,
        51015565,
        51012868,
        51012196,
        51015112,
        51012336,
        51018085,
        51018156,
        51013111,
        51014054,
        51012423,
        51013059,
        51018089,
        51013265,
        51012202,
        51014373,
        51013454,
        51019050,
        51018679,
        51018081,
        51015482,
        51016808,
        51016699,
        51012739,
        51014998,
        51014417,
        51015803,
        51013581,
        51013248,
        51012219,
        51012852,
        51012235,
        51015229,
        51014063,
        51013630,
        51016928,
        51012285,
        51014685,
        51012758,
        51018174,
        51018019,
        51013238,
        51012528,
        51017535,
        51014038,
        51013705,
        51018030,
        51013652,
        51018050,
        51015149,
        51014414,
        51014201,
        51017790,
        51013623,
        51013828,
        51012926,
        51013115,
        51013321
      ],
      "score": 1329,
      "text": "<a href=\"https:&#x2F;&#x2F;www.bbc.com&#x2F;news&#x2F;live&#x2F;c6y9948vyq7xt\" rel=\"nofollow\">https:&#x2F;&#x2F;www.bbc.com&#x2F;news&#x2F;live&#x2F;c6y9948vyq7xt</a><p><a href=\"https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;12&#x2F;21&#x2F;science&#x2F;live-news&#x2F;spacex-starship-flight-16-double-catch-attempt\" rel=\"nofollow\">https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;12&#x2F;21&#x2F;science&#x2F;live-news&#x2F;spacex-star...</a><p><i>Starship Flight 16</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50997451\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50997451</a> (135 comments)",
      "time": 1797968786,
      "title": "Starship Caught",
      "type": "story",
      "url": "https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt"
    },
    {
      "by": "surprisetalk",
      "descendants": 81,
      "id": 51008888,
      "kids": [
        51013462,
        51019127,
        51018161,
        51013478,
        51012962,
        51018623,
        51018683,
        51016622,
        51014840,
        51016681,
        51013826,
        51013366,
        51013874,
        51018371,
        51015327,
        51018991,
        51019000,
        51016866,
        51015595,
        51014709,
        51016955,
        51015233,
        51012726,
        51016606,
        51018689,
        51017286,
        51014016,
        51017889,
        51015500
      ],
      "score": 692,
      "text": "Friendly reminder: You can influence what appears on the HN frontpage.<p>Use the &quot;upvote&quot; triangle button next to any story to boost its points. The &#x2F;newest page is the best place to catch stories early.<p>[0] <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;newest\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;newest</a><p>There are no &quot;downvote&quot; buttons on stories, but you can promote content that you personally prefer.<p>If there are no interesting stories on &#x2F;newest, consider sharing some on &#x2F;submit.<p>[1] <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;submit\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;submit</a>",
      "time": 1797956161,
      "title": "Tell HN: Upvote interesting stories on /newest",
      "type": "story"
    },
    {
      "by": "notfried",
      "descendants": 280,
      "id": 51008586,
      "kids": [
        51011033,
        51009538,
        51009745,
        51009290,
        51008863,
        51010246,
        51009185,
        51010494,
        51010030,
        51009369,
        51009519,
        51009710,
        51009416,
        51009345,
        51011792,
        51014775,
        51010190,
        51009566,
        51011526,
        51009344,
        51014115,
        51014145,
        51011522,
        51009736,
        51016222,
        51010018,
        51011045,
        51011272,
        51009930,
        51017727,
        51009403,
        51014160,
        51009169,
        51011738,
        51012641,
        51010368,
        51010168,
        51010429,
        51010289,
        51009646,
        51018513,
        51010892,
        51009952,
        51010027,
        51009749,
        51009385,
        51018277,
        51012737,
        51013079,
        51010673,
        51010003,
        51009340,
        51009429
      ],
      "score": 1427,
      "time": 1797955089,
      "title": "Mistral Discovery: Frontier AI in the hands of scientists",
      "type": "story",
      "url": "https://mistral.ai/news/mistral-discovery/"
    },
    {
      "by": "Seattle3503",
      "descendants": 193,
      "id": 51012951,
      "kids": [
        51013427,
        51018301,
        51013164,
        51013406,
        51013441,
        51016393,
        51014989,
        51013351,
        51013872,
        51013207,
        51014818,
        51013965,
        51015673,
        51014290,
        51015571,
        51015552,
        51016396,
        51018210,
        51015799,
        51013290,
        51015670,
        51017858,
        51015952,
        51017202,
        51017029,
        51017650,
        51016284,
        51013163,
        51014338,
        51014496,
        51014970,
        51013276,
        51013220,
        51013778,
        51017303,
        51017893,
        51013250,
        51018299,
        51015515,
        51015363,
        51016424,
        51017203,
        51016652,
        51015634,
        51014244,
        51015117,
        51015052,
        51015567,
        51013939,
        51017338,
        51013785,
        51013718,
        51013192,
        51013479,
        51013173,
        51016961,
        51015679,
        51015912,
        51013301
      ],
      "score": 433,
      "time": 1797971611,
      "title": "OpenRouter Introduces \"Verified ZDR\"",
      "type": "story",
      "url": "https://openrouter.ai/blog/announcements/verified-zdr/"
    },
    {
      "by": "brushfoot",
      "descendants": 32,
      "id": 51016411,
      "kids": [
        51017216,
        51016583,
        51017892,
        51017927,
        51017441,
        51017980,
        51017192,
        51016654,
        51018686,
        51016864,
        51017835,
        51016784,
        51016976,
        51017495,
        51017481,
        51017503
      ],
      "score": 357,
      "text": "On December 8, the page said:<p>&gt; What sets us apart is we do not train large language models (LLMs) ourselves, so customers never need to worry that their data is used to train LLMs.<p><a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261208220914&#x2F;https:&#x2F;&#x2F;www.cloudflare.com&#x2F;trust-hub&#x2F;responsible-ai&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261208220914&#x2F;https:&#x2F;&#x2F;www.cloud...</a><p>By December 15 (the next archive.org snapshot), that sentence had been removed.<p><a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261215162727&#x2F;https:&#x2F;&#x2F;www.cloudflare.com&#x2F;trust-hub&#x2F;responsible-ai&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261215162727&#x2F;https:&#x2F;&#x2F;www.cloud...</a><p>Does anyone know what LLMs they&#x27;re now training on customers&#x27; data?",
      "time": 1797985683,
      "title": "Cloudflare's Responsible AI page stops saying they don't train LLMs on your data",
      "type": "story"
    },
    {
      "by": "perks_12",
      "descendants": 54,
      "id": 51014479,
      "kids": [
        51017115,
        51018739,
        51015895,
        51015899,
        51018295,
        51015651,
        51015427,
        51015509,
        51015774,
        51017083,
        51016925
      ],
      "score": 240,
      "time": 1797976953,
      "title": "Mistral launching new Max-Tier: $1.8k in Vibe usage",
      "type": "story",
      "url": "https://mistral.ai/pricing/"
    },
    {
      "by": "hn_acker",
      "descendants": 99,
      "id": 50998293,
      "kids": [
        51013305,
        51014008,
        51013110,
        51017750,
        51013490,
        51012973,
        51017105
      ],
      "score": 401,
      "text": "See also <a href=\"https:&#x2F;&#x2F;blog.archive.org&#x2F;2026&#x2F;12&#x2F;21&#x2F;internet-archive-welcomes-governor-hochuls-veto-of-stealth-crawler-legislation&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;blog.archive.org&#x2F;2026&#x2F;12&#x2F;21&#x2F;internet-archive-welcome...</a>",
      "time": 1797891096,
      "title": "New York governor vetoes threat to the open web",
      "type": "story",
      "url": "https://www.eff.org/deeplinks/2026/12/victory-ny-gov-hochul-vetoes-threat-open-web"
    },
    {
      "by": "todsacerdoti",
      "descendants": 14,
      "id": 50984879,
      "kids": [
        51019112,
        51018967,
        50985084,
        51018831,
        50985643,
        51018878,
        51019022,
        51018798,
        51019006
      ],
      "score": 37,
      "time": 1797822302,
      "title": "We're probably looking at the end of running \"stable versions\"",
      "type": "story",
      "url": "https://utcc.utoronto.ca/~cks/space/blog/sysadmin/StableVersionsLikelyNoMore"
    },
    {
      "by": "iamronaldo",
      "descendants": 124,
      "id": 51017091,
      "kids": [
        51017518,
        51017461,
        51018435,
        51018401,
        51019118,
        51017639,
        51017236,
        51017747,
        51017408,
        51017556,
        51019086,
        51017627,
        51018293,
        51017752,
        51017581,
        51017634,
        51017672,
        51017238,
        51017681,
        51017169,
        51017366,
        51017391,
        51017700,
        51018131,
        51017459,
        51017782,
        51017374,
        51017386,
        51017962,
        51018688,
        51018784,
        51018507,
        51017217,
        51018726,
        51018187,
        51017335,
        51018372,
        51018369,
        51017569,
        51017167,
        51017649,
        51017663,
        51018306,
        51017792,
        51017903,
        51017715
      ],
      "score": 481,
      "time": 1797990163,
      "title": "Clint Eastwood has died",
      "type": "story",
      "url": "https://www.nytimes.com/2026/12/22/movies/clint-eastwood-dead.html"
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
      "title": "The worst advice juniors get is \"just build something\"",
      "description": "Every thread about getting into tech ends the same way. Build something. Put it on GitHub. Employers...",
      "url": "https://dev.to/maame-codes/the-worst-advice-juniors-get-is-just-build-something-465m",
      "tags": "discuss, beginners, career",
      "reactions": 99,
      "comments": 73,
      "reading_time": 2,
      "author": "maame-codes"
    },
    {
      "title": "What the Hack? Students on What They Really Learn at Hackathons",
      "description": "What do you actually get out of a hackathon? Students answer that question best.  This fall, Darin...",
      "url": "https://blog.mlh.com/what-the-hack-students-on-what-they-really-learn-at-hackathons-21ka",
      "tags": "hackathon, career",
      "reactions": 5,
      "comments": 1,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "Rebuilding Engineering Culture from the Ground Up: Moving Beyond Surface-Level AI",
      "description": "Handing out Copilot licenses changed the typing speed and nothing else. When 75% of developers still ask a person when they can't trust the AI, and 39% of skills transform by 2030, culture stops being the soft part — it's the context layer.",
      "url": "https://dev.to/debashish_ghosal/rebuilding-engineering-culture-from-the-ground-up-moving-beyond-surface-level-ai-j77",
      "tags": "discuss, ai, career, productivity",
      "reactions": 5,
      "comments": 0,
      "reading_time": 8,
      "author": "debashish_ghosal"
    },
    {
      "title": "How to list a degree you did not finish on a resume",
      "description": "Put the degree you did not finish in your Education section, with the institution, the years you...",
      "url": "https://dev.to/templuno/how-to-list-a-degree-you-did-not-finish-on-a-resume-1ih2",
      "tags": "resume, career, ats, jobsearch",
      "reactions": 0,
      "comments": 1,
      "reading_time": 4,
      "author": "templuno"
    },
    {
      "title": "How to scrape Greenhouse, Lever, Ashby and Workday jobs (with salaries), no login needed",
      "description": "If you've ever tried to collect job postings at scale, you know the pain. LinkedIn and Indeed block...",
      "url": "https://dev.to/monta_s/how-to-scrape-greenhouse-lever-ashby-and-workday-jobs-with-salaries-no-login-needed-5ajk",
      "tags": "webscraping, python, api, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "monta_s"
    },
    {
      "title": "The Same 100 Auto-Applications: €8.99, $39.99, or $99 Upfront",
      "description": "Some links in this post are affiliate links. If you subscribe through one I may earn a commission,...",
      "url": "https://dev.to/workcheatkeyai/the-same-100-auto-applications-eu899-3999-or-99-upfront-469i",
      "tags": "ai, career, productivity, saas",
      "reactions": 0,
      "comments": 0,
      "reading_time": 12,
      "author": "workcheatkeyai"
    },
    {
      "title": "Prompts are not magic words: write instructions your team can reuse",
      "description": "When an AI tool gives a bad answer, the usual conclusion is that the prompt was not clever enough. So...",
      "url": "https://dev.to/ayeshaafolks/prompts-are-not-magic-words-write-instructions-your-team-can-reuse-1cif",
      "tags": "ai, productivity, beginners, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "ayeshaafolks"
    },
    {
      "title": "UPI Hit 824 Million Payments a Day — The Tech Behind It, Explained",
      "description": "NPCI data for November 2026 shows UPI averaged a record 824 million transactions a day, about 9,500 every second. Behind that number are database transactions, ACID rules, APIs and system design ideas that every CSE student can learn and use in inter",
      "url": "https://dev.to/skills101india/upi-hit-824-million-payments-a-day-the-tech-behind-it-explained-14cl",
      "tags": "career, beginners, programming, interview",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "skills101india"
    },
    {
      "title": "I Tried to Land Freelance Work on 3 Major Platforms. Here's What Actually Blocks New Accounts.",
      "description": "A week ago I decided to find out something simple: how hard is it for a new developer account to...",
      "url": "https://dev.to/kaizhou_sec/i-tried-to-land-freelance-work-on-4-platforms-in-one-day-heres-what-actually-blocks-new-accounts-3g0j",
      "tags": "career, freelance, webdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "kaizhou_sec"
    },
    {
      "title": "AI Engineer in Kanpur: A Practical Roadmap to Learning Agentic AI",
      "description": "Mohd Zakir Hassan, a Tech Lead in Kanpur, lays out a practical roadmap to become an AI engineer and learn agentic AI: skills, projects, how to judge courses and coaches, and a 12-week plan.",
      "url": "https://dev.to/mohdzakirhassan/ai-engineer-in-kanpur-a-practical-roadmap-to-learning-agentic-ai-24n0",
      "tags": "ai, agents, career, beginners",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "mohdzakirhassan"
    }
  ]
}
```

