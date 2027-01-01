# Hacker Feeds Outcomes - Solo Developers

Generated on: 2027-01-01 06:25:54 UTC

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
      "author": "anhao",
      "repo": "ai-pose-gallery-zh",
      "avatar": "https://github.com/anhao.png",
      "repo_link": "https://github.com/anhao/ai-pose-gallery-zh",
      "desc": "Open-source AI Character Reference Workbench & ComfyUI Plugin — 4-in-1 gallery with 1,000 Original Character Sheets (3-view + outfit breakdown), Pose (Depth), Costume & Portrait + GPT Image, Gemini, Qwen, Doubao, PixAI & ComfyUI Studio (中文 / EN / ไทย)",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3455,
      "added_stars": 2643,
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
      "author": "shinyobjectz",
      "repo": "raea",
      "avatar": "https://github.com/shinyobjectz.png",
      "repo_link": "https://github.com/shinyobjectz/raea",
      "desc": "Render Anything Engine: tell your AI what to make. Videos, motion graphics, 3D and games in TypeScript, with Solid and Three.js, rendered on your own GPU. macOS, Linux and Windows.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 700,
      "added_stars": 2488,
      "builtBy": [
        {
          "username": "shinyobjectz",
          "href": "https://github.com/shinyobjectz",
          "avatar": "https://avatars.githubusercontent.com/u/198368214"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Sarverott",
          "href": "https://github.com/Sarverott",
          "avatar": "https://avatars.githubusercontent.com/u/29676193"
        },
        {
          "username": "JimGHTB12",
          "href": "https://github.com/JimGHTB12",
          "avatar": "https://avatars.githubusercontent.com/u/292991971"
        },
        {
          "username": "SirSicard",
          "href": "https://github.com/SirSicard",
          "avatar": "https://avatars.githubusercontent.com/u/69670970"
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
      "forks": 1103,
      "added_stars": 4689,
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
      "repo": "claude-code-action",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-code-action",
      "desc": "",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2455,
      "added_stars": 922,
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
      "author": "cheaper-inference",
      "repo": "OmniRoute",
      "avatar": "https://github.com/cheaper-inference.png",
      "repo_link": "https://github.com/cheaper-inference/OmniRoute",
      "desc": "~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 15818,
      "added_stars": 2401,
      "builtBy": [
        {
          "username": "diegosouzapw",
          "href": "https://github.com/diegosouzapw",
          "avatar": "https://avatars.githubusercontent.com/u/8016841"
        },
        {
          "username": "serenity-X",
          "href": "https://github.com/serenity-X",
          "avatar": "https://avatars.githubusercontent.com/u/295272363"
        },
        {
          "username": "JxnLexn",
          "href": "https://github.com/JxnLexn",
          "avatar": "https://avatars.githubusercontent.com/u/10897478"
        },
        {
          "username": "HouMinXi",
          "href": "https://github.com/HouMinXi",
          "avatar": "https://avatars.githubusercontent.com/u/19586012"
        },
        {
          "username": "maxmad64bis",
          "href": "https://github.com/maxmad64bis",
          "avatar": "https://avatars.githubusercontent.com/u/112548150"
        }
      ]
    },
    {
      "author": "ccch1mneyyy",
      "repo": "dsh-TUI",
      "avatar": "https://github.com/ccch1mneyyy.png",
      "repo_link": "https://github.com/ccch1mneyyy/dsh-TUI",
      "desc": "DSH's officially top-recommended TUI plugin — high performance, low overhead, cute pixel whale, smooth mouse interaction. One-command install via npm. / DSH 官方首推的 TUI 插件，高性能低占用，可爱像素鲸鱼，流畅鼠标交互，npm 一键安装",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 496,
      "added_stars": 608,
      "builtBy": [
        {
          "username": "ccch1mneyyy",
          "href": "https://github.com/ccch1mneyyy",
          "avatar": "https://avatars.githubusercontent.com/u/268149062"
        },
        {
          "username": "CikeSeven",
          "href": "https://github.com/CikeSeven",
          "avatar": "https://avatars.githubusercontent.com/u/78466962"
        },
        {
          "username": "T-Auto",
          "href": "https://github.com/T-Auto",
          "avatar": "https://avatars.githubusercontent.com/u/183904010"
        },
        {
          "username": "Nagi-ovo",
          "href": "https://github.com/Nagi-ovo",
          "avatar": "https://avatars.githubusercontent.com/u/101612750"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "nab138",
      "repo": "iloader",
      "avatar": "https://github.com/nab138.png",
      "repo_link": "https://github.com/nab138/iloader",
      "desc": "User friendly sideloader",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 517,
      "added_stars": 346,
      "builtBy": [
        {
          "username": "nab138",
          "href": "https://github.com/nab138",
          "avatar": "https://avatars.githubusercontent.com/u/56705177"
        },
        {
          "username": "okinaau",
          "href": "https://github.com/okinaau",
          "avatar": "https://avatars.githubusercontent.com/u/174910454"
        },
        {
          "username": "CelloSerenity",
          "href": "https://github.com/CelloSerenity",
          "avatar": "https://avatars.githubusercontent.com/u/195480169"
        },
        {
          "username": "baocreata",
          "href": "https://github.com/baocreata",
          "avatar": "https://avatars.githubusercontent.com/u/110660302"
        },
        {
          "username": "se2crid",
          "href": "https://github.com/se2crid",
          "avatar": "https://avatars.githubusercontent.com/u/151872490"
        }
      ]
    },
    {
      "author": "Bennettxai",
      "repo": "FounderOS",
      "avatar": "https://github.com/Bennettxai.png",
      "repo_link": "https://github.com/Bennettxai/FounderOS",
      "desc": "An open-source, single-operator business command center: run a one-person operated company as AI-assisted departments (comms, funnel, social, finances, agents, and a knowledge graph) from one live dashboard.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 745,
      "added_stars": 982,
      "builtBy": [
        {
          "username": "Bennettxai",
          "href": "https://github.com/Bennettxai",
          "avatar": "https://avatars.githubusercontent.com/u/203468938"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "brodyautomates",
          "href": "https://github.com/brodyautomates",
          "avatar": "https://avatars.githubusercontent.com/u/266376606"
        },
        {
          "username": "Alphanace",
          "href": "https://github.com/Alphanace",
          "avatar": "https://avatars.githubusercontent.com/u/90073564"
        },
        {
          "username": "mind-g0",
          "href": "https://github.com/mind-g0",
          "avatar": "https://avatars.githubusercontent.com/u/144286463"
        }
      ]
    },
    {
      "author": "pingdotgg",
      "repo": "t3code",
      "avatar": "https://github.com/pingdotgg.png",
      "repo_link": "https://github.com/pingdotgg/t3code",
      "desc": "The best way to control Claude Code, Codex and more from any computer or phone",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 19437,
      "added_stars": 8905,
      "builtBy": [
        {
          "username": "juliusmarminge",
          "href": "https://github.com/juliusmarminge",
          "avatar": "https://avatars.githubusercontent.com/u/51714798"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "maria-rcks",
          "href": "https://github.com/maria-rcks",
          "avatar": "https://avatars.githubusercontent.com/u/254055478"
        },
        {
          "username": "only21mil",
          "href": "https://github.com/only21mil",
          "avatar": "https://avatars.githubusercontent.com/u/263261067"
        },
        {
          "username": "t3dotgg",
          "href": "https://github.com/t3dotgg",
          "avatar": "https://avatars.githubusercontent.com/u/6751787"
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
      "forks": 11531,
      "added_stars": 4361,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14970,
      "added_stars": 18267,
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
          "username": "AmoabaKelvin",
          "href": "https://github.com/AmoabaKelvin",
          "avatar": "https://avatars.githubusercontent.com/u/97001695"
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
      "forks": 3629,
      "added_stars": 6279,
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
          "username": "sahasravellanki1",
          "href": "https://github.com/sahasravellanki1",
          "avatar": "https://avatars.githubusercontent.com/u/356023918"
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
      "forks": 1884,
      "added_stars": 3910,
      "builtBy": [
        {
          "username": "AbhinRustagi",
          "href": "https://github.com/AbhinRustagi",
          "avatar": "https://avatars.githubusercontent.com/u/55152006"
        },
        {
          "username": "i-subham23",
          "href": "https://github.com/i-subham23",
          "avatar": "https://avatars.githubusercontent.com/u/173032156"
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
      "author": "earendil-works",
      "repo": "pi",
      "avatar": "https://github.com/earendil-works.png",
      "repo_link": "https://github.com/earendil-works/pi",
      "desc": "AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 17082,
      "added_stars": 1795,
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
      "forks": 22072,
      "added_stars": 34539,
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
          "username": "sisantaChhatoi",
          "href": "https://github.com/sisantaChhatoi",
          "avatar": "https://avatars.githubusercontent.com/u/87436029"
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
      "added_stars": 752,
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
      "author": "infiniflow",
      "repo": "ragflow",
      "avatar": "https://github.com/infiniflow.png",
      "repo_link": "https://github.com/infiniflow/ragflow",
      "desc": "RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 11958,
      "added_stars": 2731,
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
      "author": "avelino",
      "repo": "awesome-go",
      "avatar": "https://github.com/avelino.png",
      "repo_link": "https://github.com/avelino/awesome-go",
      "desc": "A curated list of awesome Go frameworks, libraries and software",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 13927,
      "added_stars": 6883,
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
      "forks": 2235,
      "added_stars": 1097,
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
      "forks": 3815,
      "added_stars": 2547,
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
      "author": "HuskerMinion",
      "repo": "techo5",
      "avatar": "https://github.com/HuskerMinion.png",
      "repo_link": "https://github.com/HuskerMinion/techo5",
      "desc": "Open firmware for Amazon Echo Shows, the Echo Spot and other smart displays: Alpine Linux instead of Fire OS, no Alexa. A local Home Assistant voice satellite with its own touch screen, on-device wake word and signed A/B updates.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 306,
      "added_stars": 1625,
      "builtBy": [
        {
          "username": "HuskerMinion",
          "href": "https://github.com/HuskerMinion",
          "avatar": "https://avatars.githubusercontent.com/u/28571744"
        },
        {
          "username": "SwayneManor",
          "href": "https://github.com/SwayneManor",
          "avatar": "https://avatars.githubusercontent.com/u/121130758"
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
          "username": "gitze",
          "href": "https://github.com/gitze",
          "avatar": "https://avatars.githubusercontent.com/u/8182532"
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
      "forks": 5736,
      "added_stars": 1718,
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
      "added_stars": 445,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15155,
      "added_stars": 808,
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
      "author": "FiloSottile",
      "repo": "age",
      "avatar": "https://github.com/FiloSottile.png",
      "repo_link": "https://github.com/FiloSottile/age",
      "desc": "A simple, modern and secure encryption tool (and Go library) with small explicit keys, no config options, and UNIX-style composability.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 723,
      "added_stars": 781,
      "builtBy": [
        {
          "username": "FiloSottile",
          "href": "https://github.com/FiloSottile",
          "avatar": "https://avatars.githubusercontent.com/u/1225294"
        },
        {
          "username": "codesoap",
          "href": "https://github.com/codesoap",
          "avatar": "https://avatars.githubusercontent.com/u/42150522"
        },
        {
          "username": "0x2b3bfa0",
          "href": "https://github.com/0x2b3bfa0",
          "avatar": "https://avatars.githubusercontent.com/u/11387611"
        },
        {
          "username": "noncombatant",
          "href": "https://github.com/noncombatant",
          "avatar": "https://avatars.githubusercontent.com/u/372693"
        },
        {
          "username": "interrato",
          "href": "https://github.com/interrato",
          "avatar": "https://avatars.githubusercontent.com/u/26801023"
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
      "forks": 8213,
      "added_stars": 4345,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1159,
      "added_stars": 1707,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 20047,
      "added_stars": 4227,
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
      "author": "rancher",
      "repo": "rancher",
      "avatar": "https://github.com/rancher.png",
      "repo_link": "https://github.com/rancher/rancher",
      "desc": "Complete container management platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3271,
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
      "author": "RuoJi6",
      "repo": "ARTEX",
      "avatar": "https://github.com/RuoJi6.png",
      "repo_link": "https://github.com/RuoJi6/ARTEX",
      "desc": "Autumn-27/ARTEX 原始仓库开发者，现继续维护开源版本。Original repo developer of Autumn-27/ARTEX, now continuing the open-source version.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2709,
      "added_stars": 1928,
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
      "author": "pocket-id",
      "repo": "pocket-id",
      "avatar": "https://github.com/pocket-id.png",
      "repo_link": "https://github.com/pocket-id/pocket-id",
      "desc": "The most user-friendly OpenID Connect Certified™ and OAuth 2.0 provider that lets users sign in to your applications with passkeys.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 403,
      "added_stars": 901,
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
      "added_stars": 162,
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
      "author": "etcd-io",
      "repo": "etcd",
      "avatar": "https://github.com/etcd-io.png",
      "repo_link": "https://github.com/etcd-io/etcd",
      "desc": "Distributed reliable key-value store for the most critical data of a distributed system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 10725,
      "added_stars": 336,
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
      "forks": 5988,
      "added_stars": 886,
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
      "forks": 2019,
      "added_stars": 2614,
      "builtBy": [
        {
          "username": "monkeyWie",
          "href": "https://github.com/monkeyWie",
          "avatar": "https://avatars.githubusercontent.com/u/13160176"
        },
        {
          "username": "xuqianhui1001",
          "href": "https://github.com/xuqianhui1001",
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
      "author": "prometheus",
      "repo": "prometheus",
      "avatar": "https://github.com/prometheus.png",
      "repo_link": "https://github.com/prometheus/prometheus",
      "desc": "The Prometheus monitoring system and time series database.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 11254,
      "added_stars": 1078,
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
      "forks": 5897,
      "added_stars": 26025,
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
        },
        {
          "username": "samirhvbr",
          "href": "https://github.com/samirhvbr",
          "avatar": "https://avatars.githubusercontent.com/u/123646616"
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
      "forks": 1311,
      "added_stars": 9413,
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
          "username": "hwl668",
          "href": "https://github.com/hwl668",
          "avatar": "https://avatars.githubusercontent.com/u/219405606"
        },
        {
          "username": "freespace8",
          "href": "https://github.com/freespace8",
          "avatar": "https://avatars.githubusercontent.com/u/4084411"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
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
      "forks": 2656,
      "added_stars": 9119,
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
      "author": "Thysrael",
      "repo": "Horizon",
      "avatar": "https://github.com/Thysrael.png",
      "repo_link": "https://github.com/Thysrael/Horizon",
      "desc": "📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3207,
      "added_stars": 9553,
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
      "author": "kalil0321",
      "repo": "reverse-api-engineer",
      "avatar": "https://github.com/kalil0321.png",
      "repo_link": "https://github.com/kalil0321/reverse-api-engineer",
      "desc": "Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1620,
      "added_stars": 12054,
      "builtBy": [
        {
          "username": "kalil0321",
          "href": "https://github.com/kalil0321",
          "avatar": "https://avatars.githubusercontent.com/u/92564081"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "johnson020202",
          "href": "https://github.com/johnson020202",
          "avatar": "https://avatars.githubusercontent.com/u/38157959"
        },
        {
          "username": "maxazure",
          "href": "https://github.com/maxazure",
          "avatar": "https://avatars.githubusercontent.com/u/405711"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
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
      "forks": 862,
      "added_stars": 3932,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8107,
      "added_stars": 5869,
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
      "author": "Wan-Video",
      "repo": "Wan2.2",
      "avatar": "https://github.com/Wan-Video.png",
      "repo_link": "https://github.com/Wan-Video/Wan2.2",
      "desc": "Wan: Open and Advanced Large-Scale Video Generative Models",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3120,
      "added_stars": 2760,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "4,077+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8063,
      "added_stars": 5710,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 18319,
      "added_stars": 21694,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2594,
      "added_stars": 2633,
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
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7019,
      "added_stars": 5926,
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
      "author": "NVIDIA",
      "repo": "garak",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/garak",
      "desc": "the LLM vulnerability scanner",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2041,
      "added_stars": 3609,
      "builtBy": [
        {
          "username": "leondz",
          "href": "https://github.com/leondz",
          "avatar": "https://avatars.githubusercontent.com/u/121934"
        },
        {
          "username": "jmartin-tech",
          "href": "https://github.com/jmartin-tech",
          "avatar": "https://avatars.githubusercontent.com/u/7873740"
        },
        {
          "username": "patriciapampanelli",
          "href": "https://github.com/patriciapampanelli",
          "avatar": "https://avatars.githubusercontent.com/u/38949950"
        },
        {
          "username": "erickgalinkin",
          "href": "https://github.com/erickgalinkin",
          "avatar": "https://avatars.githubusercontent.com/u/43585941"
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
      "forks": 64062,
      "added_stars": 12708,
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
      "author": "commaai",
      "repo": "openpilot",
      "avatar": "https://github.com/commaai.png",
      "repo_link": "https://github.com/commaai/openpilot",
      "desc": "openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11762,
      "added_stars": 2828,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7963,
      "added_stars": 11549,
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
      "author": "hacksider",
      "repo": "Deep-Live-Cam",
      "avatar": "https://github.com/hacksider.png",
      "repo_link": "https://github.com/hacksider/Deep-Live-Cam",
      "desc": "real time face swap and one-click video deepfake with only a single image",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 15000,
      "added_stars": 4941,
      "builtBy": [
        {
          "username": "hacksider",
          "href": "https://github.com/hacksider",
          "avatar": "https://avatars.githubusercontent.com/u/1267200"
        },
        {
          "username": "KRSHH",
          "href": "https://github.com/KRSHH",
          "avatar": "https://avatars.githubusercontent.com/u/136873090"
        },
        {
          "username": "kier007",
          "href": "https://github.com/kier007",
          "avatar": "https://avatars.githubusercontent.com/u/8604601"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "maxwbuckley",
          "href": "https://github.com/maxwbuckley",
          "avatar": "https://avatars.githubusercontent.com/u/4339561"
        }
      ]
    },
    {
      "author": "0x4m4",
      "repo": "hexstrike-ai",
      "avatar": "https://github.com/0x4m4.png",
      "repo_link": "https://github.com/0x4m4/hexstrike-ai",
      "desc": "HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research. Seamlessly bridge LLMs with real-world offensive security capabilities.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3577,
      "added_stars": 3614,
      "builtBy": [
        {
          "username": "0x4m4",
          "href": "https://github.com/0x4m4",
          "avatar": "https://avatars.githubusercontent.com/u/127080303"
        },
        {
          "username": "aoxley",
          "href": "https://github.com/aoxley",
          "avatar": "https://avatars.githubusercontent.com/u/24130283"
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
      "forks": 2672,
      "added_stars": 5805,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11684,
      "added_stars": 6705,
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
      "author": "MervinPraison",
      "repo": "PraisonAI",
      "avatar": "https://github.com/MervinPraison.png",
      "repo_link": "https://github.com/MervinPraison/PraisonAI",
      "desc": "Open-source Python framework for AI agent teams. Run them in Telegram, Discord, Slack or WhatsApp, on a schedule with spend caps, or fully offline on your own computer.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1792,
      "added_stars": 881,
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
      "author": "Panniantong",
      "repo": "Agent-Reach",
      "avatar": "https://github.com/Panniantong.png",
      "repo_link": "https://github.com/Panniantong/Agent-Reach",
      "desc": "Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11838,
      "added_stars": 16162,
      "builtBy": [
        {
          "username": "Panniantong",
          "href": "https://github.com/Panniantong",
          "avatar": "https://avatars.githubusercontent.com/u/73925474"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "LohseZSai",
          "href": "https://github.com/LohseZSai",
          "avatar": "https://avatars.githubusercontent.com/u/116092574"
        },
        {
          "username": "remote-controlled-man",
          "href": "https://github.com/remote-controlled-man",
          "avatar": "https://avatars.githubusercontent.com/u/134844631"
        },
        {
          "username": "nyxst4ck",
          "href": "https://github.com/nyxst4ck",
          "avatar": "https://avatars.githubusercontent.com/u/289980115"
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
      "title": "Modern TypeScript 7.1+ support for Node.js 24+",
      "url": "https://github.com/AviVahl/ts-node-hooks",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-30T10:49:58.000Z"
    },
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
      "title": "Our 10th Year, and a New Home: DEV's 2026 in Review 🎉",
      "description": "2026 marked DEV's 10th anniversary. The first posts went up on this site in January 2016, and over a...",
      "url": "https://dev.to/devteam/our-10th-year-and-a-new-home-devs-2026-in-review-2lhb",
      "tags": "devto, community, discuss, devchallenge",
      "reactions": 111,
      "comments": 18,
      "reading_time": 7,
      "author": "jess"
    },
    {
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 53,
      "comments": 74,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "When Should a Local Agent Test Write MLflow Feedback?",
      "description": "A “preview only” button should prepare a message without sending it. Suppose your test records each...",
      "url": "https://dev.to/gde/when-should-a-local-agent-test-write-mlflow-feedback-18kc",
      "tags": "typescript, testing, observability, mlflow",
      "reactions": 12,
      "comments": 4,
      "reading_time": 5,
      "author": "raju_dandigam"
    },
    {
      "title": "A Rust GPU Driver Against NVIDIA's Own: Gemma 4 on an RTX 3050, Side by Side",
      "description": "nvdriver, a clean-room Rust kernel driver, served Gemma 4 E2B at the same speed as NVIDIA's own driver on an RTX 3050, with identical answers. One llama.cpp flag added 12% on both. A memory clock offset added 3%.",
      "url": "https://dev.to/gde/a-rust-gpu-driver-against-nvidias-own-gemma-4-on-an-rtx-3050-side-by-side-57lj",
      "tags": "gemma, nvidia, rust, llamacpp",
      "reactions": 18,
      "comments": 3,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "Prompt Pad: How AI Actually Writes a Response",
      "description": "When you send a prompt, AI doesn't write its answer all at once. It builds it piece by piece.  In...",
      "url": "https://blog.mlh.com/prompt-pad-how-ai-actually-writes-a-response-50da",
      "tags": "ai, llm, beginners, gemini",
      "reactions": 8,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "A Local Decision Model on the Intel Xe GPU You Already Have",
      "description": "Gemma 4 E2B answers three fixed-choice questions about a support ticket in half a second on a laptop's Intel Iris Xe GPU, by reading the probabilities of the allowed answers through llama.cpp. The answers match the ones it writes as JSON, 4.8x sooner, and the same server runs a tool-using agent with a LoRA adapter switched on per request.",
      "url": "https://dev.to/gde/a-local-decision-model-on-the-intel-xe-gpu-you-already-have-ml1",
      "tags": "gemma, llm, vulkan, agents",
      "reactions": 13,
      "comments": 0,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "A Clean MLflow Preview Can Still Hide the Original Input",
      "description": "Read the request preview on two MLflow traces. The first says “support request.” The second says...",
      "url": "https://dev.to/gde/a-clean-mlflow-preview-can-still-hide-the-original-input-921",
      "tags": "typescript, mlflow, observability, testing",
      "reactions": 14,
      "comments": 5,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "I Evolved Prompts on Google Cloud, and a Single Reflection Did Just as Well",
      "description": "I spent about $60 testing evolutionary algorithms on Gemini prompts (in both English and Portuguese)....",
      "url": "https://dev.to/gde/i-evolved-prompts-on-google-cloud-and-a-single-reflection-did-just-as-well-3mb5",
      "tags": "ai, googlecloud, gemini, tutorial",
      "reactions": 32,
      "comments": 36,
      "reading_time": 11,
      "author": "marcelinoicaro"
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
      "title": "Join the DEV New Year Challenge! $1,000 in Prizes Across TEN Winners. Submissions Due January 17. 🎉",
      "description": "As 2026 comes to a close, we want to celebrate the year with the people who made it what it was: you!...",
      "url": "https://dev.to/devteam/join-the-dev-new-year-challenge-look-back-at-2026-and-ahead-to-2027-3jo3",
      "tags": "devchallenge, newyearchallenge, ai, webdev",
      "reactions": 108,
      "comments": 21,
      "reading_time": 6,
      "author": "heyitsjem"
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
      "title": "Cookies refreshed: RFC 10025",
      "url": "https://daniel.haxx.se/blog/2027/01/01/cookies-refreshed-rfc-10025/",
      "score": 8,
      "comments": 0,
      "tags": [
        "networking"
      ],
      "id": "yvvcny"
    },
    {
      "title": "Meta: Should Lobsters allow LaTeX in comments?",
      "url": null,
      "score": 7,
      "comments": 5,
      "tags": [
        "math",
        "meta"
      ],
      "id": "aosbir"
    },
    {
      "title": "The Mac I Want is Linux",
      "url": "https://ignorethecode.net/blog/2026/12/30/the_mac_i_want_is_linux/",
      "score": 31,
      "comments": 9,
      "tags": [
        "linux",
        "mac"
      ],
      "id": "ejjfrn"
    },
    {
      "title": "Contributing to Firefox in 2026",
      "url": "https://sajidanwar.com/blog/2026/contributing-to-firefox/",
      "score": 4,
      "comments": 2,
      "tags": [
        "browsers",
        "css"
      ],
      "id": "eh6zyr"
    },
    {
      "title": "The Contract Is the DRM, or, That One Time I Was an Expert Witness",
      "url": "https://zyghost.com/articles/expert-witness.html",
      "score": 10,
      "comments": 3,
      "tags": [
        "compilers",
        "javascript",
        "law"
      ],
      "id": "z0phqc"
    },
    {
      "title": "Anchorsort: Simple Stable In-Place O(n log n) Sorting",
      "url": "https://orlp.net/blog/anchorsort/",
      "score": 6,
      "comments": 0,
      "tags": [
        "compsci"
      ],
      "id": "wxgxpq"
    },
    {
      "title": "DOS95: A new 32-bit operating system that can run DOS, Classic MacOS and Unix apps",
      "url": "https://getdos95.com/",
      "score": 0,
      "comments": 3,
      "tags": [
        "osdev"
      ],
      "id": "kcebgg"
    },
    {
      "title": "Performance Prompts",
      "url": "https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html",
      "score": 0,
      "comments": 0,
      "tags": [
        "ai",
        "performance"
      ],
      "id": "8w3ymm"
    },
    {
      "title": "Ruby 4.1 changes",
      "url": "https://rubyreferences.github.io/rubychanges/4.1.html",
      "score": 11,
      "comments": 0,
      "tags": [
        "ruby"
      ],
      "id": "leains"
    },
    {
      "title": "Building a tiny proof checker",
      "url": "https://bernsteinbear.com/blog/tiny-proof/",
      "score": 34,
      "comments": 0,
      "tags": [
        "formalmethods"
      ],
      "id": "yapdmp"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "rzk",
      "descendants": 30,
      "id": 51137492,
      "kids": [
        51143443,
        51137614,
        51143423,
        51143394,
        51143067,
        51143470,
        51143098
      ],
      "score": 193,
      "time": 1798744742,
      "title": "The Last Shelf – A Project to Decentralize Anna's Archive",
      "type": "story",
      "url": "https://thelastshelf.org/"
    },
    {
      "by": "jasondavies",
      "descendants": 183,
      "id": 51136885,
      "kids": [
        51139740,
        51143498,
        51138019,
        51142602,
        51138264,
        51137847,
        51142810,
        51141169,
        51139404,
        51138855,
        51137802,
        51140865,
        51142130,
        51139342,
        51138162,
        51139778,
        51139519,
        51137916,
        51138483,
        51138966,
        51137587,
        51137873,
        51138436,
        51138399,
        51138958,
        51141488,
        51143409,
        51140277,
        51140070,
        51141752,
        51137859
      ],
      "score": 754,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;river_ai_inc&#x2F;status&#x2F;2138699338805301254\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;river_ai_inc&#x2F;status&#x2F;2138699338805301254</a>",
      "time": 1798742142,
      "title": "River-1-Base: 2.66T-parameter open-weight model",
      "type": "story",
      "url": "https://river.ai/river-1-base"
    },
    {
      "by": "momentmaker",
      "descendants": 0,
      "id": 51139122,
      "kids": [
        51143399
      ],
      "score": 45,
      "time": 1798753037,
      "title": "Squid reveal a different evolutionary route to complex nervous systems",
      "type": "story",
      "url": "https://scitechdaily.com/squid-are-breaking-the-rules-of-how-brains-grow/"
    },
    {
      "by": "Curiositry",
      "descendants": 4,
      "id": 51142878,
      "kids": [
        51143262,
        51143129
      ],
      "score": 31,
      "time": 1798777733,
      "title": "The Joy of Kintsugi",
      "type": "story",
      "url": "https://www.autodidacts.io/the-joy-of-kintsugi/"
    },
    {
      "by": "saikatsg",
      "descendants": 4,
      "id": 51136895,
      "kids": [
        51143516,
        51143282,
        51143460
      ],
      "score": 48,
      "time": 1798742168,
      "title": "Bliss lies on the other side of boredom",
      "type": "story",
      "url": "https://www.henrikkarlsson.xyz/p/boredom"
    },
    {
      "by": "saaaaaam",
      "descendants": 601,
      "id": 51134890,
      "kids": [
        51130552,
        51142488,
        51130197,
        51134291,
        51132581,
        51131465,
        51143371,
        51142474,
        51142391,
        51136786,
        51143293,
        51132788,
        51131429,
        51130618,
        51135309,
        51130622,
        51142628,
        51135310,
        51142714,
        51137422,
        51130564,
        51131047,
        51134207,
        51132139,
        51138829,
        51132070,
        51132197,
        51133920,
        51136462,
        51142299,
        51138223,
        51138245,
        51138411,
        51142243,
        51142698,
        51142508,
        51142416,
        51131531,
        51131957,
        51142103,
        51137087,
        51133835,
        51131021,
        51142713,
        51142657,
        51137575,
        51131444,
        51142598,
        51131598,
        51142549,
        51130820,
        51131790,
        51136949,
        51134562,
        51139704,
        51142343,
        51138027,
        51134891,
        51142188,
        51139859,
        51132691,
        51131269,
        51132425,
        51142398,
        51131543,
        51131962,
        51131718,
        51134708,
        51130912,
        51133573,
        51140691,
        51137465,
        51137427,
        51133503,
        51142678,
        51136347,
        51142427,
        51142523,
        51140447,
        51130638,
        51139177,
        51130931,
        51131844,
        51131725,
        51132491,
        51142525,
        51130886,
        51142560,
        51131415,
        51137303,
        51142845,
        51131640,
        51132068,
        51131372,
        51130636,
        51131058,
        51133387,
        51137981,
        51130656,
        51130723,
        51130933,
        51136999,
        51131365,
        51132597,
        51137470,
        51135314,
        51138024,
        51130704,
        51136470,
        51132533,
        51135615,
        51134077,
        51133919,
        51133854,
        51133789,
        51132553,
        51132193,
        51138542,
        51142500,
        51132032,
        51133381,
        51131223,
        51130717,
        51132742,
        51131160,
        51130860,
        51136585,
        51136453,
        51135387,
        51130650,
        51142699,
        51136013,
        51143047,
        51139914,
        51133334,
        51137400,
        51137066,
        51143016,
        51132644,
        51142221,
        51131480,
        51132646,
        51131935,
        51131905,
        51131303,
        51130713,
        51130567,
        51130691
      ],
      "score": 802,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;DavidRBellamy&#x2F;status&#x2F;2138458339247833340\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;DavidRBellamy&#x2F;status&#x2F;2138458339247833340</a><p><i>Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain</i>:<p><a href=\"https:&#x2F;&#x2F;www.tomshardware.com&#x2F;tech-industry&#x2F;cyber-security&#x2F;claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers\" rel=\"nofollow\">https:&#x2F;&#x2F;www.tomshardware.com&#x2F;tech-industry&#x2F;cyber-security&#x2F;cl...</a><p><i>Chat titles and location data erroneously shared with fraud prevention provider</i>:<p><a href=\"https:&#x2F;&#x2F;support.claude.com&#x2F;en&#x2F;articles&#x2F;19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider\" rel=\"nofollow\">https:&#x2F;&#x2F;support.claude.com&#x2F;en&#x2F;articles&#x2F;19350237-chat-titles-...</a>",
      "time": 1798734144,
      "title": "Claude Sift Beacon Evidence",
      "type": "story",
      "url": "https://github.com/DavidBellamy/claude-sift-beacon-evidence"
    },
    {
      "by": "davecheney",
      "descendants": 2,
      "id": 51124141,
      "kids": [
        51143376,
        51143503
      ],
      "score": 19,
      "time": 1798663454,
      "title": "TinyGo on a Macintosh Plus",
      "type": "story",
      "url": "https://dave.cheney.net/tinygo-m68k/"
    },
    {
      "by": "downbad_",
      "descendants": 20,
      "id": 51133319,
      "kids": [
        51143322,
        51143345,
        51143169,
        51143286,
        51143416,
        51143369,
        51143155,
        51143440,
        51143132
      ],
      "score": 51,
      "time": 1798727765,
      "title": "Brain scans show children with ADHD fall into 2 opposite neurological profiles",
      "type": "story",
      "url": "https://www.sciencealert.com/brain-scans-suggest-children-with-adhd-actually-fall-into-2-opposite-neurological-profiles"
    },
    {
      "by": "holler",
      "descendants": 51,
      "id": 51137210,
      "kids": [
        51143563,
        51137611,
        51143117,
        51138481,
        51143035,
        51143074,
        51143154,
        51143126,
        51138549,
        51143367,
        51143059,
        51136307,
        51143454,
        51142907,
        51143424,
        51143352,
        51143246,
        51143479,
        51141967,
        51142887
      ],
      "score": 62,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;Tesla&#x2F;status&#x2F;2138675713834365309\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;Tesla&#x2F;status&#x2F;2138675713834365309</a>",
      "time": 1798743602,
      "title": "Optimus Gen 3 plays soccer [video]",
      "type": "story",
      "url": "https://www.youtube.com/watch?v=QdqXwaX1sqg"
    },
    {
      "by": "whythismatters",
      "descendants": 41,
      "id": 51139625,
      "kids": [
        51141200,
        51140554,
        51140658,
        51139947,
        51140076,
        51139856,
        51140934,
        51140192,
        51141553,
        51141444,
        51140336,
        51142978,
        51140745,
        51140014
      ],
      "score": 143,
      "text": "The list is at <a href=\"https:&#x2F;&#x2F;historyproblems.com&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;historyproblems.com&#x2F;</a>",
      "time": 1798756114,
      "title": "Open Problems in History",
      "type": "story",
      "url": "https://historyproblems.com/about"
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
      "reactions": 53,
      "comments": 74,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Stop Writing New Year's Dev Resolutions — Run a 30-Minute Career Post-Mortem Instead",
      "description": "New Year's resolutions fail because they ignore how your year actually broke down. Use this 30-minute blameless post-mortem template to diagnose 2026 and fix one real bottleneck in 2027.",
      "url": "https://dev.to/necoz/stop-writing-new-years-dev-resolutions-run-a-30-minute-career-post-mortem-instead-2kbp",
      "tags": "career, productivity, discuss, learning",
      "reactions": 24,
      "comments": 2,
      "reading_time": 3,
      "author": "johnnylemonny"
    },
    {
      "title": "Coffee, Code, and a Few Thoughts Before 2027 ☕",
      "description": "I'm sitting in a café, drinking my coffee and thinking about the past twelve months.  2026 went by...",
      "url": "https://dev.to/thethirdcup/coffee-code-and-a-few-thoughts-before-2027-bia",
      "tags": "discuss, community, softwareengineering, career",
      "reactions": 30,
      "comments": 15,
      "reading_time": 2,
      "author": "weichen31490"
    },
    {
      "title": "Reflecting on 2026: The Adventures of Blink",
      "description": "Hey friends!  Today's the last day of 2026, and... it's been a weird year, hasn't it?  I thought I'd...",
      "url": "https://dev.to/linkbenjamin/reflecting-on-2026-the-adventures-of-blink-1fgn",
      "tags": "yearinreview, ai, development, career",
      "reactions": 2,
      "comments": 0,
      "reading_time": 5,
      "author": "linkbenjamin"
    },
    {
      "title": "2026: The Year I Took Charge of My Own Path",
      "description": "In January I gave 2026 one theme: go deeper, not wider. Here's my honest look at the year: what I built, what was hard, what I let go of, and why 2027 is all about letting go and letting flow.",
      "url": "https://dev.to/francescoronel/2026-the-year-i-took-charge-of-my-own-path-555l",
      "tags": "essays, ai, career, opensource",
      "reactions": 0,
      "comments": 1,
      "reading_time": 14,
      "author": "francescoronel"
    },
    {
      "title": "I Sold Nothing in December. Here's What I'm Building in 2027.",
      "description": "This is a submission for the DEV New Year Challenge: Write About Your Goals for 2027  On December 31,...",
      "url": "https://dev.to/jinrov72/i-sold-nothing-in-december-heres-what-im-building-in-2027-4385",
      "tags": "devchallenge, newyearchallenge, ai, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "jinrov72"
    },
    {
      "title": "5 SQL Performance Interview Questions, Answered in 30 Seconds Each",
      "description": "SQL performance questions are where interviews separate \"I write queries\" from \"I understand what the...",
      "url": "https://dev.to/interviewsprintkit/5-sql-performance-interview-questions-answered-in-30-seconds-each-4ibj",
      "tags": "oracle, sql, career, interview",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "interviewsprintkit"
    },
    {
      "title": "How do I keep a work Mac awake without admin rights?",
      "description": "You can, as long as you don't try to change the sleep settings themselves. On a company Mac the...",
      "url": "https://dev.to/ashsoft/how-do-i-keep-a-work-mac-awake-without-admin-rights-4io8",
      "tags": "macos, productivity, terminal, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "ashsoft"
    },
    {
      "title": "The break didn't fix it: quiet burnout in the first week back",
      "description": "A lot of developers are heading back to work this week after some time off. Some will feel fine. Some...",
      "url": "https://dev.to/kanishka_bedia/the-break-didnt-fix-it-quiet-burnout-in-the-first-week-back-4k2o",
      "tags": "mentalhealth, career, productivity, burnout",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "kanishka_bedia"
    },
    {
      "title": "First person on a resume: what the pronoun costs",
      "description": "Write bullets in implied first person: \"Led a team of four\", not \"I led a team of four\". Not because...",
      "url": "https://dev.to/templuno/first-person-on-a-resume-what-the-pronoun-costs-48nb",
      "tags": "resume, career, ats, jobsearch",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "templuno"
    }
  ]
}
```

