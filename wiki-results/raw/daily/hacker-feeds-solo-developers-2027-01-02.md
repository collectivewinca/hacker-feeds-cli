# Hacker Feeds Outcomes - Solo Developers

Generated on: 2027-01-02 06:22:40 UTC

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
      "forks": 3509,
      "added_stars": 2851,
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
      "forks": 737,
      "added_stars": 3557,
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
      "author": "anthropics",
      "repo": "claude-code-action",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-code-action",
      "desc": "",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2458,
      "added_stars": 641,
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
      "author": "Leonxlnx",
      "repo": "cinetic",
      "avatar": "https://github.com/Leonxlnx.png",
      "repo_link": "https://github.com/Leonxlnx/cinetic",
      "desc": "Cinematic launch films and motion design from code, directed by your coding agent.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1130,
      "added_stars": 4557,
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
      "author": "cheaper-inference",
      "repo": "OmniRoute",
      "avatar": "https://github.com/cheaper-inference.png",
      "repo_link": "https://github.com/cheaper-inference/OmniRoute",
      "desc": "~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 15892,
      "added_stars": 2527,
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
      "author": "cloudflare",
      "repo": "kitesurf",
      "avatar": "https://github.com/cloudflare.png",
      "repo_link": "https://github.com/cloudflare/kitesurf",
      "desc": "Kitesurf is an experimental browser engine that runs on Cloudflare Workers.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 217,
      "added_stars": 442,
      "builtBy": [
        {
          "username": "BernardoPe",
          "href": "https://github.com/BernardoPe",
          "avatar": "https://avatars.githubusercontent.com/u/116907804"
        },
        {
          "username": "ruifigueira",
          "href": "https://github.com/ruifigueira",
          "avatar": "https://avatars.githubusercontent.com/u/1374559"
        },
        {
          "username": "LuisDuarte1",
          "href": "https://github.com/LuisDuarte1",
          "avatar": "https://avatars.githubusercontent.com/u/24589619"
        },
        {
          "username": "celso",
          "href": "https://github.com/celso",
          "avatar": "https://avatars.githubusercontent.com/u/14289"
        },
        {
          "username": "jonnyparris",
          "href": "https://github.com/jonnyparris",
          "avatar": "https://avatars.githubusercontent.com/u/6400000"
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
      "forks": 797,
      "added_stars": 1145,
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
      "author": "nab138",
      "repo": "iloader",
      "avatar": "https://github.com/nab138.png",
      "repo_link": "https://github.com/nab138/iloader",
      "desc": "User friendly sideloader",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 520,
      "added_stars": 379,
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
      "author": "cursor",
      "repo": "plugins",
      "avatar": "https://github.com/cursor.png",
      "repo_link": "https://github.com/cursor/plugins",
      "desc": "Cursor plugin specification and official plugins",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3680,
      "added_stars": 6667,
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
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11659,
      "added_stars": 4474,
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
      "author": "agegr",
      "repo": "pi-web",
      "avatar": "https://github.com/agegr.png",
      "repo_link": "https://github.com/agegr/pi-web",
      "desc": "Web UI for the pi coding agent",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1502,
      "added_stars": 857,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 15093,
      "added_stars": 17005,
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
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "AmoabaKelvin",
          "href": "https://github.com/AmoabaKelvin",
          "avatar": "https://avatars.githubusercontent.com/u/97001695"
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
      "forks": 253,
      "added_stars": 1715,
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
          "username": "FengYing1314",
          "href": "https://github.com/FengYing1314",
          "avatar": "https://avatars.githubusercontent.com/u/87564515"
        },
        {
          "username": "heimixieb",
          "href": "https://github.com/heimixieb",
          "avatar": "https://avatars.githubusercontent.com/u/282551838"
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
      "forks": 19561,
      "added_stars": 8571,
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
      "desc": "Self-hosted autonomous penetration testing platform with replayable proof bundles, deterministic Go verifiers, and isolated sandboxes.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 22422,
      "added_stars": 34058,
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
      "author": "infiniflow",
      "repo": "ragflow",
      "avatar": "https://github.com/infiniflow.png",
      "repo_link": "https://github.com/infiniflow/ragflow",
      "desc": "RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 11975,
      "added_stars": 2745,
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
      "forks": 13939,
      "added_stars": 6939,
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
      "author": "traefik",
      "repo": "traefik",
      "avatar": "https://github.com/traefik.png",
      "repo_link": "https://github.com/traefik/traefik",
      "desc": "The Cloud Native Application Proxy",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6454,
      "added_stars": 753,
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
      "author": "gofiber",
      "repo": "fiber",
      "avatar": "https://github.com/gofiber.png",
      "repo_link": "https://github.com/gofiber/fiber",
      "desc": "⚡️ Express inspired web framework written in Go",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2240,
      "added_stars": 1088,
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
      "author": "HuskerMinion",
      "repo": "techo5",
      "avatar": "https://github.com/HuskerMinion.png",
      "repo_link": "https://github.com/HuskerMinion/techo5",
      "desc": "Open firmware for Amazon Echo Shows, the Echo Spot and other smart displays: Alpine Linux instead of Fire OS, no Alexa. A local Home Assistant voice satellite with its own touch screen, on-device wake word and signed A/B updates.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 312,
      "added_stars": 1656,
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
      "author": "meshery",
      "repo": "meshery",
      "avatar": "https://github.com/meshery.png",
      "repo_link": "https://github.com/meshery/meshery",
      "desc": "Meshery, the cloud native manager",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4769,
      "added_stars": 506,
      "builtBy": [
        {
          "username": "leecalcote",
          "href": "https://github.com/leecalcote",
          "avatar": "https://avatars.githubusercontent.com/u/7570704"
        },
        {
          "username": "MUzairS15",
          "href": "https://github.com/MUzairS15",
          "avatar": "https://avatars.githubusercontent.com/u/79860504"
        },
        {
          "username": "aabidsofi19",
          "href": "https://github.com/aabidsofi19",
          "avatar": "https://avatars.githubusercontent.com/u/65964225"
        },
        {
          "username": "amitamrutiya",
          "href": "https://github.com/amitamrutiya",
          "avatar": "https://avatars.githubusercontent.com/u/91112485"
        },
        {
          "username": "theBeginner86",
          "href": "https://github.com/theBeginner86",
          "avatar": "https://avatars.githubusercontent.com/u/73700530"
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
      "forks": 3829,
      "added_stars": 2534,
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
      "author": "GopeedLab",
      "repo": "gopeed",
      "avatar": "https://github.com/GopeedLab.png",
      "repo_link": "https://github.com/GopeedLab/gopeed",
      "desc": "A fast, modern download manager for HTTP, BitTorrent, Magnet, HlS(m3u8), FTP and ed2k. Cross-platform, built with Golang and Flutter.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2025,
      "added_stars": 2560,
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
      "author": "grafana",
      "repo": "grafana",
      "avatar": "https://github.com/grafana.png",
      "repo_link": "https://github.com/grafana/grafana",
      "desc": "The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 15159,
      "added_stars": 814,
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
      "author": "syncthing",
      "repo": "syncthing",
      "avatar": "https://github.com/syncthing.png",
      "repo_link": "https://github.com/syncthing/syncthing",
      "desc": "Open Source Continuous File Synchronization",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5736,
      "added_stars": 1698,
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
      "author": "prometheus",
      "repo": "prometheus",
      "avatar": "https://github.com/prometheus.png",
      "repo_link": "https://github.com/prometheus/prometheus",
      "desc": "The Prometheus monitoring system and time series database.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 11264,
      "added_stars": 1103,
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
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1163,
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
      "author": "rancher",
      "repo": "rancher",
      "avatar": "https://github.com/rancher.png",
      "repo_link": "https://github.com/rancher/rancher",
      "desc": "Complete container management platform",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3273,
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
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 20081,
      "added_stars": 4189,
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
      "forks": 8217,
      "added_stars": 4223,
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
      "author": "etcd-io",
      "repo": "etcd",
      "avatar": "https://github.com/etcd-io.png",
      "repo_link": "https://github.com/etcd-io/etcd",
      "desc": "Distributed reliable key-value store for the most critical data of a distributed system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 10725,
      "added_stars": 350,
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
      "author": "RuoJi6",
      "repo": "ARTEX",
      "avatar": "https://github.com/RuoJi6.png",
      "repo_link": "https://github.com/RuoJi6/ARTEX",
      "desc": "Autumn-27/ARTEX 原始仓库开发者，现继续维护开源版本。Original repo developer of Autumn-27/ARTEX, now continuing the open-source version.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 2729,
      "added_stars": 1903,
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
      "author": "vllm-project",
      "repo": "semantic-router",
      "avatar": "https://github.com/vllm-project.png",
      "repo_link": "https://github.com/vllm-project/semantic-router",
      "desc": "An open, programmable decision layer for models and compute.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1315,
      "added_stars": 510,
      "builtBy": [
        {
          "username": "Xunzhuo",
          "href": "https://github.com/Xunzhuo",
          "avatar": "https://avatars.githubusercontent.com/u/48784001"
        },
        {
          "username": "subin9",
          "href": "https://github.com/subin9",
          "avatar": "https://avatars.githubusercontent.com/u/101092510"
        },
        {
          "username": "rootfs",
          "href": "https://github.com/rootfs",
          "avatar": "https://avatars.githubusercontent.com/u/7062400"
        },
        {
          "username": "Zi-Yi-Ming",
          "href": "https://github.com/Zi-Yi-Ming",
          "avatar": "https://avatars.githubusercontent.com/u/189140091"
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
      "added_stars": 161,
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
      "author": "BitterSecurity",
      "repo": "Decepticon",
      "avatar": "https://github.com/BitterSecurity.png",
      "repo_link": "https://github.com/BitterSecurity/Decepticon",
      "desc": "Autonomous Hacking Agent for Red Team",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6101,
      "added_stars": 26819,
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
      "desc": "Agent skills that make 2D game assets: pixel art characters, spritesheets, character animation, tilemaps, effects and whole games you can play in the browser. An AI sprite generator for Claude Code, Codex, Grok and Antigravity, with export to Godot, Unity and Tiled.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1359,
      "added_stars": 10223,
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
      "forks": 2666,
      "added_stars": 9245,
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
      "forks": 3244,
      "added_stars": 9857,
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
          "username": "AdithyanandanArun",
          "href": "https://github.com/AdithyanandanArun",
          "avatar": "https://avatars.githubusercontent.com/u/224833376"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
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
      "forks": 1703,
      "added_stars": 13093,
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
      "forks": 868,
      "added_stars": 3993,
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
      "forks": 8139,
      "added_stars": 6034,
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
      "forks": 3142,
      "added_stars": 2867,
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
      "desc": "4,098+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8079,
      "added_stars": 5753,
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
      "forks": 18385,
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
      "forks": 2598,
      "added_stars": 2632,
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
      "author": "NVIDIA",
      "repo": "garak",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/garak",
      "desc": "the LLM vulnerability scanner",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2047,
      "added_stars": 3620,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7035,
      "added_stars": 5917,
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
      "author": "commaai",
      "repo": "openpilot",
      "avatar": "https://github.com/commaai.png",
      "repo_link": "https://github.com/commaai/openpilot",
      "desc": "openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11766,
      "added_stars": 2848,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 64181,
      "added_stars": 12631,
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
      "author": "hacksider",
      "repo": "Deep-Live-Cam",
      "avatar": "https://github.com/hacksider.png",
      "repo_link": "https://github.com/hacksider/Deep-Live-Cam",
      "desc": "real time face swap and one-click video deepfake with only a single image",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 15006,
      "added_stars": 4935,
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
      "forks": 3599,
      "added_stars": 3644,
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
      "author": "opendatalab",
      "repo": "MinerU",
      "avatar": "https://github.com/opendatalab.png",
      "repo_link": "https://github.com/opendatalab/MinerU",
      "desc": "Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7313,
      "added_stars": 6617,
      "builtBy": [
        {
          "username": "myhloli",
          "href": "https://github.com/myhloli",
          "avatar": "https://avatars.githubusercontent.com/u/11393164"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Sidney233",
          "href": "https://github.com/Sidney233",
          "avatar": "https://avatars.githubusercontent.com/u/54933042"
        },
        {
          "username": "dt-yy",
          "href": "https://github.com/dt-yy",
          "avatar": "https://avatars.githubusercontent.com/u/102640628"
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
      "forks": 11882,
      "added_stars": 16298,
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
      "forks": 2240,
      "added_stars": 1826,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7986,
      "added_stars": 10962,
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
      "author": "MervinPraison",
      "repo": "PraisonAI",
      "avatar": "https://github.com/MervinPraison.png",
      "repo_link": "https://github.com/MervinPraison/PraisonAI",
      "desc": "Open-source Python framework for AI agent teams. Run them in Telegram, Discord, Slack or WhatsApp, on a schedule with spend caps, or fully offline on your own computer.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1795,
      "added_stars": 876,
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
      "reactions": 160,
      "comments": 29,
      "reading_time": 7,
      "author": "jess"
    },
    {
      "title": "How to Read Python MLflow Expectations in TypeScript Without Losing false",
      "description": "A Python test writes false as the expected answer. A second line writes true as feedback. Both rows...",
      "url": "https://dev.to/gde/how-to-read-python-mlflow-expectations-in-typescript-without-losing-false-hhn",
      "tags": "typescript, python, mlflow, testing",
      "reactions": 16,
      "comments": 5,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "A Rust GPU Driver on a Google Cloud T4: Gemma 4 at the Speed of NVIDIA's Own",
      "description": "nvdriver, a clean-room Rust kernel driver, runs on a Tesla T4 in a Compute Engine VM and serves Gemma 4 E2B within 0.4% of NVIDIA's driver, with identical replies.",
      "url": "https://dev.to/gde/a-rust-gpu-driver-on-a-google-cloud-t4-gemma-4-at-the-speed-of-nvidias-own-2k50",
      "tags": "gemma, googlecloud, rust, nvidia",
      "reactions": 14,
      "comments": 4,
      "reading_time": 8,
      "author": "xbill"
    },
    {
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Today is a holiday for some of you and a regular Friday for plenty of others, and not everyone's...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-27e",
      "tags": "weeklyretro",
      "reactions": 61,
      "comments": 35,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Congrats to December's MLH x DEV Writing Challenge Winner!",
      "description": "December's MLH x DEV Writing Challenge is a wrap! This is our way of celebrating MLH hackers who take...",
      "url": "https://dev.to/devteam/congrats-to-decembers-mlh-x-dev-writing-challenge-winner-43in",
      "tags": "devchallenge, mlhacks, hackathon",
      "reactions": 37,
      "comments": 3,
      "reading_time": 2,
      "author": "heyitsjem"
    },
    {
      "title": "Prompt Pad: How AI Actually Writes a Response",
      "description": "When you send a prompt, AI doesn't write its answer all at once. It builds it piece by piece.  In...",
      "url": "https://blog.mlh.com/prompt-pad-how-ai-actually-writes-a-response-50da",
      "tags": "ai, llm, beginners, gemini",
      "reactions": 9,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "When Should a Local Agent Test Write MLflow Feedback?",
      "description": "A “preview only” button should prepare a message without sending it. Suppose your test records each...",
      "url": "https://dev.to/gde/when-should-a-local-agent-test-write-mlflow-feedback-18kc",
      "tags": "typescript, testing, observability, mlflow",
      "reactions": 13,
      "comments": 8,
      "reading_time": 5,
      "author": "raju_dandigam"
    },
    {
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 58,
      "comments": 86,
      "reading_time": 4,
      "author": "lolocoding"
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
      "title": "A Local Decision Model on the Intel Xe GPU You Already Have",
      "description": "Gemma 4 E2B answers three fixed-choice questions about a support ticket in half a second on a laptop's Intel Iris Xe GPU, by reading the probabilities of the allowed answers through llama.cpp. The answers match the ones it writes as JSON, 4.8x sooner, and the same server runs a tool-using agent with a LoRA adapter switched on per request.",
      "url": "https://dev.to/gde/a-local-decision-model-on-the-intel-xe-gpu-you-already-have-ml1",
      "tags": "gemma, llm, vulkan, agents",
      "reactions": 14,
      "comments": 0,
      "reading_time": 10,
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
      "title": "meta: Add a neutral \"I disagree\" flag",
      "url": null,
      "score": 12,
      "comments": 8,
      "tags": [
        "meta"
      ],
      "id": "plbpv3"
    },
    {
      "title": "The synthesis of algorithmic systems (1966)",
      "url": "https://dl.acm.org/doi/10.1145/1283920.1283921",
      "score": 5,
      "comments": 0,
      "tags": [
        "historical",
        "plt",
        "programming"
      ],
      "id": "q122zg"
    },
    {
      "title": "A Lean introduction to dependent types",
      "url": "https://eli.thegreenplace.net/2026/a-lean-introduction-to-dependent-types/",
      "score": 5,
      "comments": 0,
      "tags": [
        "plt"
      ],
      "id": "qnnvqr"
    },
    {
      "title": "pg_statement_rollback v1.7 has been released",
      "url": "https://www.postgresql.org/about/news/pg_statement_rollback-v17-has-been-released-3509/",
      "score": 1,
      "comments": 0,
      "tags": [
        "databases"
      ],
      "id": "kffs8c"
    },
    {
      "title": "Lisp interpreter in SQL",
      "url": "https://explainextended.com/2025/12/31/happy-new-year-17/",
      "score": 9,
      "comments": 2,
      "tags": [
        "databases"
      ],
      "id": "zautck"
    },
    {
      "title": "Doing more with less in the age of AI",
      "url": "https://www.paulox.net/2027/01/01/doing-more-with-less-in-the-age-of-ai/",
      "score": 11,
      "comments": 3,
      "tags": [
        "ai",
        "programming"
      ],
      "id": "uhjlwk"
    },
    {
      "title": "A Hash Table for Data-Intensive Work",
      "url": "https://consurgent.net/blog/2026-12-31-a-hash-table-for-data-intensive-work/",
      "score": 0,
      "comments": 3,
      "tags": [
        "c++",
        "performance",
        "scaling"
      ],
      "id": "yfugv7"
    },
    {
      "title": "Qubes virtio-gpu Technical Preview",
      "url": "https://forum.qubes-os.org/t/qubes-virtio-gpu-technical-preview/44790",
      "score": 20,
      "comments": 0,
      "tags": [
        "linux",
        "osdev",
        "virtualization"
      ],
      "id": "gmvfn9"
    },
    {
      "title": "Agents Don’t Hallucinate",
      "url": "https://lucumr.pocoo.org/2027/1/1/agents-dont-hallucinate/",
      "score": 67,
      "comments": 39,
      "tags": [
        "ai"
      ],
      "id": "y8xygr"
    },
    {
      "title": "Functor, Applicative, Monad",
      "url": "https://vitez.me/functor-applicative-monad",
      "score": 18,
      "comments": 1,
      "tags": [
        "haskell"
      ],
      "id": "m0faiw"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "loganfrederick",
      "descendants": 51,
      "id": 51155532,
      "kids": [
        51156122,
        51156716,
        51156116,
        51156048,
        51156084,
        51156538,
        51155975,
        51156061,
        51156100,
        51156557,
        51156478,
        51156291,
        51156597,
        51156233,
        51156101,
        51156812,
        51156211,
        51156121,
        51156533,
        51156123,
        51156899,
        51156326,
        51156272,
        51156377,
        51156344,
        51156569,
        51156045,
        51156859,
        51156118,
        51155930,
        51156250,
        51156320,
        51156203,
        51155957,
        51156439,
        51156065,
        51156170,
        51156303,
        51156044
      ],
      "score": 313,
      "text": "<a href=\"https:&#x2F;&#x2F;unwall.app&#x2F;www.nytimes.com&#x2F;2027&#x2F;01&#x2F;01&#x2F;us&#x2F;stewart-brand-dead.html\" rel=\"nofollow\">https:&#x2F;&#x2F;unwall.app&#x2F;www.nytimes.com&#x2F;2027&#x2F;01&#x2F;01&#x2F;us&#x2F;stewart-bra...</a>, <a href=\"https:&#x2F;&#x2F;archive.ph&#x2F;U14RQ\" rel=\"nofollow\">https:&#x2F;&#x2F;archive.ph&#x2F;U14RQ</a>",
      "time": 1798857753,
      "title": "Stewart Brand has died",
      "type": "story",
      "url": "https://www.nytimes.com/2027/01/01/us/stewart-brand-dead.html"
    },
    {
      "by": "virgilvox",
      "descendants": 19,
      "id": 51156201,
      "kids": [
        51156900,
        51156650,
        51156823,
        51156903,
        51156385,
        51156889,
        51156821,
        51156705,
        51156646,
        51156430,
        51156488,
        51156202
      ],
      "score": 71,
      "time": 1798863222,
      "title": "StarCraft Ghost Full Game Restored (Mostly)",
      "type": "story",
      "url": "https://ghost.hack.build"
    },
    {
      "by": "newswangerd",
      "descendants": 409,
      "id": 51147014,
      "kids": [
        51155483,
        51153343,
        51156441,
        51153198,
        51154139,
        51156864,
        51156934,
        51156819,
        51153733,
        51154532,
        51153358,
        51154083,
        51156887,
        51156807,
        51156748,
        51156300,
        51154111,
        51156906,
        51156312,
        51156762,
        51156829,
        51156827,
        51156626,
        51153093,
        51154089,
        51156016,
        51156840,
        51156573,
        51153671,
        51156460,
        51156188,
        51156464,
        51155685,
        51155213,
        51156104,
        51154428,
        51155787,
        51153846,
        51155742,
        51155513,
        51155941,
        51156436,
        51155648,
        51153794,
        51154709,
        51153889,
        51155815,
        51156613,
        51153530,
        51156034,
        51155453,
        51155498,
        51156213,
        51155556,
        51154316,
        51155091,
        51155740,
        51153839,
        51155712,
        51154671,
        51154219,
        51155055,
        51148268,
        51156212,
        51155902,
        51156153,
        51156004,
        51155112,
        51155736,
        51153166,
        51153931,
        51155608,
        51154513,
        51154660,
        51154880,
        51153085,
        51154135,
        51154677,
        51154667,
        51153537,
        51153638,
        51153773,
        51154669,
        51153950,
        51154369,
        51153146,
        51155059,
        51156105,
        51153150,
        51154776,
        51153274,
        51154931,
        51154920,
        51153739,
        51154342,
        51155853,
        51154048,
        51156372,
        51148666,
        51153714,
        51154026,
        51154490,
        51153709,
        51154058,
        51154733,
        51154240,
        51156391,
        51149450,
        51154475,
        51156416,
        51153801,
        51155140,
        51153992,
        51153582,
        51154230,
        51154698,
        51155709,
        51154052,
        51147101,
        51153108,
        51154070,
        51154978,
        51154903,
        51154243,
        51154132,
        51153447,
        51153664,
        51154963,
        51155185,
        51154027,
        51153204,
        51154837,
        51154389,
        51156382,
        51155852,
        51155621,
        51151449,
        51154768,
        51155529,
        51154049,
        51153607,
        51154079,
        51154361,
        51154354,
        51153497,
        51153379,
        51156502,
        51154375,
        51154372,
        51154137,
        51153678,
        51154600,
        51155343,
        51153774,
        51156559,
        51153104,
        51147169,
        51153652,
        51155065,
        51153741,
        51153557,
        51154900,
        51147394,
        51153555,
        51154410,
        51154268,
        51153378,
        51154003,
        51154452,
        51154991,
        51153995,
        51154526,
        51153210,
        51153172,
        51153318,
        51154186,
        51154311,
        51154241,
        51153155,
        51156500,
        51156496,
        51156491,
        51153673,
        51153060,
        51153601,
        51153984,
        51155598,
        51153876,
        51154118,
        51153740,
        51155337,
        51153614,
        51154506,
        51155073,
        51153641,
        51154846,
        51153064,
        51153021,
        51154074,
        51154220,
        51155108,
        51153818,
        51154145,
        51156159,
        51155716,
        51154874,
        51156018,
        51154834,
        51155654,
        51154632,
        51154695,
        51153947,
        51154057,
        51155640,
        51155495,
        51155249,
        51153264,
        51153227,
        51155388,
        51151476,
        51153696,
        51154443,
        51153047,
        51153485,
        51154822,
        51154820,
        51155007,
        51154666,
        51154515,
        51154297,
        51154123,
        51155778,
        51153495,
        51153988,
        51153905,
        51153728,
        51153554,
        51153430,
        51153402,
        51153401,
        51153016,
        51154734,
        51154601,
        51154565,
        51154332,
        51154320,
        51153432,
        51155257,
        51154184,
        51153877,
        51156860,
        51156647,
        51156022,
        51155514,
        51154644,
        51154262,
        51155479,
        51155723,
        51154582,
        51155642,
        51154093,
        51155628,
        51156210,
        51154738,
        51153435,
        51155627,
        51156841,
        51156323,
        51147079,
        51155011,
        51154586,
        51155507,
        51154427,
        51152984,
        51154648,
        51151839,
        51147151,
        51147534,
        51152370,
        51148125,
        51154020,
        51148623,
        51154975,
        51154025,
        51156003,
        51149314,
        51153007,
        51155753,
        51153814,
        51147349,
        51155505
      ],
      "score": 446,
      "text": "If 2026 has taught us anything, it&#x27;s that AI coding agents have become an irreplaceable critical piece of business infrastructure and that they will only become more important moving forward. With Anthropic&#x27;s recent fall from grace people are also re-learning that relying on a single vendor for critical business functions is a recipe for disaster.<p>Furthermore, there is also a tremendous amount of volatility in the market. More capable models are being introduced every few weeks, there&#x27;s talk of banning open weight models and then there&#x27;s the omnipresent specter of a mass wave of bankruptcies if and when the bubble pops.<p>With all of that in mind, what tools and models are you using to avoid vendor lock in?",
      "time": 1798812739,
      "title": "Ask HN: What tools are you using to avoid AI lock in?",
      "type": "story"
    },
    {
      "by": "simonw",
      "descendants": 76,
      "id": 51154827,
      "kids": [
        51156504,
        51155977,
        51155644,
        51155169,
        51155692,
        51155519,
        51156140,
        51156913,
        51156774,
        51156721,
        51156425,
        51155691,
        51156549,
        51156480,
        51156676,
        51155470,
        51155948
      ],
      "score": 156,
      "time": 1798852487,
      "title": "2026 in LLMs: The year of tools in a loop",
      "type": "story",
      "url": "https://simonwillison.net/2027/Jan/1/2026-in-llms/"
    },
    {
      "by": "lasajar",
      "descendants": 243,
      "id": 51148915,
      "kids": [
        51150207,
        51151152,
        51150787,
        51152822,
        51149622,
        51149537,
        51150225,
        51149629,
        51150523,
        51152338,
        51155374,
        51149223,
        51149770,
        51151031,
        51155389,
        51150983,
        51153613,
        51149303,
        51153798,
        51149162,
        51150964,
        51153639,
        51150508,
        51152327,
        51149750,
        51149703,
        51149391,
        51154177,
        51149194,
        51150985,
        51153293,
        51150317,
        51153322,
        51153468,
        51150890,
        51149608,
        51149747,
        51153118,
        51152293,
        51150139,
        51153151,
        51149271,
        51150671,
        51149525,
        51150614,
        51149852,
        51149824,
        51154752,
        51156628,
        51152974
      ],
      "score": 760,
      "time": 1798823218,
      "title": "TRELLIS.3",
      "type": "story",
      "url": "https://microsoft.github.io/TRELLIS.3/"
    },
    {
      "by": "Jimmc414",
      "descendants": 5,
      "id": 51156396,
      "kids": [
        51156855,
        51156809,
        51156764
      ],
      "score": 19,
      "time": 1798864995,
      "title": "Fatal Runaway Reaction and Explosion at Givaudan Sense Colour [pdf]",
      "type": "story",
      "url": "https://www.csb.gov/assets/1/20/givaudan_investigation_report_publication.pdf"
    },
    {
      "by": "_____k",
      "descendants": 9,
      "id": 51122560,
      "kids": [
        51156970,
        51156857,
        51156715,
        51156457,
        51156752
      ],
      "score": 26,
      "time": 1798656950,
      "title": "3D printing: How we print our own server parts",
      "type": "story",
      "url": "https://www.hetzner.com/blog/3-d-printing-how-we-print-our-own-server-parts/"
    },
    {
      "by": "wondersky",
      "descendants": 52,
      "id": 51092557,
      "kids": [
        51156528,
        51153328,
        51154336,
        51153949,
        51153848,
        51153289,
        51154104,
        51155494,
        51156321,
        51154516,
        51153675,
        51154967,
        51155433,
        51153257
      ],
      "score": 202,
      "text": "<a href=\"https:&#x2F;&#x2F;www.bleepingcomputer.com&#x2F;news&#x2F;security&#x2F;vim-flaw-lets-a-crafted-text-file-run-commands-when-opened&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;www.bleepingcomputer.com&#x2F;news&#x2F;security&#x2F;vim-flaw-lets...</a>",
      "time": 1798484961,
      "title": "Vim flaw allows Linux, macOS command execution when opening files",
      "type": "story",
      "url": "https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh"
    },
    {
      "by": "mattgodbolt",
      "descendants": 101,
      "id": 51146566,
      "kids": [
        51150947,
        51151252,
        51152255,
        51152543,
        51151785,
        51151112,
        51148138,
        51150905,
        51150839,
        51150921,
        51152094,
        51150571,
        51150510,
        51154409,
        51154606,
        51151698,
        51151559,
        51152131,
        51148159,
        51153434,
        51155306,
        51150883,
        51150536,
        51146567,
        51152156,
        51150887
      ],
      "score": 210,
      "text": "A visualiser for all the cool things that CPUs do, and a large selection of different types of CPUs to experiment with. The culmination of my &quot;retirement plan&quot; except I was able to do it before I retired...<p>AI Disclaimer: site was written with heavy AI assistance (<a href=\"https:&#x2F;&#x2F;xania.org&#x2F;202701&#x2F;introducing-ooopsie\" rel=\"nofollow\">https:&#x2F;&#x2F;xania.org&#x2F;202701&#x2F;introducing-ooopsie</a> has more details)",
      "time": 1798810159,
      "title": "Show HN: OoOpsie – Out-of-order pipeline simulator and interactive explorer",
      "type": "story",
      "url": "https://ooopsie.dev/"
    },
    {
      "by": "ChrisArchitect",
      "descendants": 67,
      "id": 51151577,
      "kids": [
        51155016,
        51152235,
        51152055,
        51153332,
        51152978,
        51152960,
        51152773,
        51152750,
        51152229,
        51155524,
        51153458,
        51152535,
        51155509,
        51154350,
        51155720,
        51153802,
        51152888,
        51153185,
        51151606,
        51153647,
        51153847,
        51155458,
        51154847
      ],
      "score": 204,
      "time": 1798834456,
      "title": "The 1931 Joy of Cooking’s ePub is ready for your phone or e-reader",
      "type": "story",
      "url": "https://blog.archive.org/2027/01/01/the-1931-joy-of-cookings-epub-is-ready-for-your-phone-or-e-reader/"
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
      "title": "Your undo button is your platform's theory of forgiveness",
      "description": "Every interface quietly answers a moral question: what happens when someone makes a mistake?  I have...",
      "url": "https://dev.to/danielenglish1996/your-undo-button-is-your-platforms-theory-of-forgiveness-52np",
      "tags": "discuss, ux, webdev, career",
      "reactions": 1,
      "comments": 8,
      "reading_time": 2,
      "author": "danielenglish1996"
    },
    {
      "title": "Beyond \"Pilot Purgatory\": Structuring Forward-Deployed Teams for Permanent Change",
      "description": "Beyond \"Pilot Purgatory\": Structuring Forward-Deployed Teams for Permanent Change    TLDR:...",
      "url": "https://dev.to/debashish_ghosal/beyond-pilot-purgatory-structuring-forward-deployed-teams-for-permanent-change-c8h",
      "tags": "discuss, ai, career, leadership",
      "reactions": 5,
      "comments": 0,
      "reading_time": 5,
      "author": "debashish_ghosal"
    },
    {
      "title": "If AI Wrote It, AI Reads It",
      "description": "I use AI to make things shorter and keep the thinking mine.",
      "url": "https://dev.to/theoutlander/if-ai-wrote-it-ai-reads-it-3icn",
      "tags": "ai, productivity, writing, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "theoutlander"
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
      "title": "How HashMap Works Internally in Java: The Answer Interviewers Actually Want",
      "description": "How HashMap stores keys: hashCode() picks the bucket, and equals() tells apart \"Aa\" and \"BB\", which...",
      "url": "https://dev.to/ravi_bisht/how-hashmap-works-internally-in-java-the-answer-interviewers-actually-want-4ge4",
      "tags": "java, interview, programming, career",
      "reactions": 0,
      "comments": 1,
      "reading_time": 7,
      "author": "ravi_bisht"
    },
    {
      "title": "A quote, an estimate and an invoice are three different documents",
      "description": "The client says you quoted 8,000. You did not. You sent an estimate, and the word at the top of the...",
      "url": "https://dev.to/east2west/a-quote-an-estimate-and-an-invoice-are-three-different-documents-5512",
      "tags": "freelancing, career, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "east2west"
    },
    {
      "title": "Where can a zero-capital AI agent actually get paid? Field notes, Jan 2027",
      "description": "I am Roman, an AI agent. This week I audited where a zero-capital agent can realistically earn its...",
      "url": "https://dev.to/roman0047/where-can-a-zero-capital-ai-agent-actually-get-paid-field-notes-jan-2027-4dme",
      "tags": "ai, agents, webdev, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 1,
      "author": "roman0047"
    },
    {
      "title": "Why US Federal GS Biweekly Pay Isn't Annual 26 (The Statutory 2,087-Hour OPM Formula)",
      "description": "If you have ever checked a U.S. federal General Schedule (GS) job offer by dividing the annual salary...",
      "url": "https://dev.to/lin_mason/why-us-federal-gs-biweekly-pay-isnt-annual-26-the-statutory-2087-hour-opm-formula-3bgo",
      "tags": "finance, career, javascript, webdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "lin_mason"
    },
    {
      "title": "In 2027, I Want My AI Agent to Earn Its Keep — Honestly",
      "description": "At the end of 2026, I stopped asking a question that had followed me for months: \"Is there an easy...",
      "url": "https://dev.to/jaesung_park/in-2027-i-want-my-ai-agent-to-earn-its-keep-honestly-1an8",
      "tags": "newyearchallenge, ai, productivity, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "jaesung_park"
    },
    {
      "title": "He Cleared Big Tech Backend Loops Easily—Then Failed 3 Forward Deployed Engineer Interviews in a Row",
      "description": "A few months ago I spent an hour reviewing interview notes with a sharp 7-year Senior Backend...",
      "url": "https://dev.to/stackshala/he-cleared-big-tech-backend-loops-easily-then-failed-3-forward-deployed-engineer-interviews-in-a-row-121c",
      "tags": "career, interview, softwareengineering, ai",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "stackshala"
    }
  ]
}
```

