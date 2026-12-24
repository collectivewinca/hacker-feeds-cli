# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-24 06:25:21 UTC

Runtime note: executed with NODE_OPTIONS=--require /tmp/hf-polyfill.js

## 1. Services to Pitch This Week

**Query:** What services can I pitch this week?

**Command:**
```bash
echo '[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set' ; node bin/main.js --json reddit -t smallbusiness -s top ; node bin/main.js --json github -s weekly -l javascript
```

**Output:**
```text
[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
- Fetching feeds...
{
  "source": "github",
  "since": "weekly",
  "language": "javascript",
  "items": [
    {
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1508,
      "added_stars": 3459,
      "builtBy": [
        {
          "username": "cching-openai",
          "href": "https://github.com/cching-openai",
          "avatar": "https://avatars.githubusercontent.com/u/239646192"
        },
        {
          "username": "ashwinm-oai",
          "href": "https://github.com/ashwinm-oai",
          "avatar": "https://avatars.githubusercontent.com/u/264544061"
        },
        {
          "username": "Aismit",
          "href": "https://github.com/Aismit",
          "avatar": "https://avatars.githubusercontent.com/u/24821844"
        },
        {
          "username": "vb-openai",
          "href": "https://github.com/vb-openai",
          "avatar": "https://avatars.githubusercontent.com/u/250380837"
        },
        {
          "username": "gverma-openai",
          "href": "https://github.com/gverma-openai",
          "avatar": "https://avatars.githubusercontent.com/u/235382312"
        }
      ]
    },
    {
      "author": "mksglu",
      "repo": "context-mode",
      "avatar": "https://github.com/mksglu.png",
      "repo_link": "https://github.com/mksglu/context-mode",
      "desc": "Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2911,
      "added_stars": 2534,
      "builtBy": [
        {
          "username": "mksglu",
          "href": "https://github.com/mksglu",
          "avatar": "https://avatars.githubusercontent.com/u/6067714"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ipedro",
          "href": "https://github.com/ipedro",
          "avatar": "https://avatars.githubusercontent.com/u/380338"
        },
        {
          "username": "ousamabenyounes",
          "href": "https://github.com/ousamabenyounes",
          "avatar": "https://avatars.githubusercontent.com/u/2910651"
        }
      ]
    },
    {
      "author": "HiveForensics-AI",
      "repo": "knolo-core",
      "avatar": "https://github.com/HiveForensics-AI.png",
      "repo_link": "https://github.com/HiveForensics-AI/knolo-core",
      "desc": "The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 393,
      "added_stars": 1179,
      "builtBy": [
        {
          "username": "The3seus",
          "href": "https://github.com/The3seus",
          "avatar": "https://avatars.githubusercontent.com/u/48400442"
        },
        {
          "username": "HiveForensicsAI",
          "href": "https://github.com/HiveForensicsAI",
          "avatar": "https://avatars.githubusercontent.com/u/55617089"
        },
        {
          "username": "newgodev",
          "href": "https://github.com/newgodev",
          "avatar": "https://avatars.githubusercontent.com/u/229359664"
        },
        {
          "username": "mahdikarray",
          "href": "https://github.com/mahdikarray",
          "avatar": "https://avatars.githubusercontent.com/u/80113774"
        },
        {
          "username": "Bxsi-ai",
          "href": "https://github.com/Bxsi-ai",
          "avatar": "https://avatars.githubusercontent.com/u/363481377"
        }
      ]
    },
    {
      "author": "nodejs",
      "repo": "node",
      "avatar": "https://github.com/nodejs.png",
      "repo_link": "https://github.com/nodejs/node",
      "desc": "Node.js JavaScript runtime ✨🐢🚀✨",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37549,
      "added_stars": 276,
      "builtBy": [
        {
          "username": "Trott",
          "href": "https://github.com/Trott",
          "avatar": "https://avatars.githubusercontent.com/u/718899"
        },
        {
          "username": "ry",
          "href": "https://github.com/ry",
          "avatar": "https://avatars.githubusercontent.com/u/80"
        },
        {
          "username": "bnoordhuis",
          "href": "https://github.com/bnoordhuis",
          "avatar": "https://avatars.githubusercontent.com/u/275871"
        },
        {
          "username": "addaleax",
          "href": "https://github.com/addaleax",
          "avatar": "https://avatars.githubusercontent.com/u/899444"
        },
        {
          "username": "isaacs",
          "href": "https://github.com/isaacs",
          "avatar": "https://avatars.githubusercontent.com/u/9287"
        }
      ]
    },
    {
      "author": "juliangarnier",
      "repo": "anime",
      "avatar": "https://github.com/juliangarnier.png",
      "repo_link": "https://github.com/juliangarnier/anime",
      "desc": "JavaScript animation engine",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5214,
      "added_stars": 471,
      "builtBy": [
        {
          "username": "juliangarnier",
          "href": "https://github.com/juliangarnier",
          "avatar": "https://avatars.githubusercontent.com/u/1268691"
        },
        {
          "username": "kn0wn",
          "href": "https://github.com/kn0wn",
          "avatar": "https://avatars.githubusercontent.com/u/59017897"
        },
        {
          "username": "Maximilianos",
          "href": "https://github.com/Maximilianos",
          "avatar": "https://avatars.githubusercontent.com/u/2260302"
        },
        {
          "username": "lukeed",
          "href": "https://github.com/lukeed",
          "avatar": "https://avatars.githubusercontent.com/u/5855893"
        },
        {
          "username": "fljot",
          "href": "https://github.com/fljot",
          "avatar": "https://avatars.githubusercontent.com/u/404216"
        }
      ]
    },
    {
      "author": "maboloshi",
      "repo": "github-chinese",
      "avatar": "https://github.com/maboloshi.png",
      "repo_link": "https://github.com/maboloshi/github-chinese",
      "desc": "GitHub 汉化插件，GitHub 中文化界面。 (GitHub Translation To Chinese)",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2298,
      "added_stars": 1109,
      "builtBy": [
        {
          "username": "maboloshi",
          "href": "https://github.com/maboloshi",
          "avatar": "https://avatars.githubusercontent.com/u/7850715"
        },
        {
          "username": "TC999",
          "href": "https://github.com/TC999",
          "avatar": "https://avatars.githubusercontent.com/u/88823709"
        },
        {
          "username": "52cik",
          "href": "https://github.com/52cik",
          "avatar": "https://avatars.githubusercontent.com/u/5033310"
        }
      ]
    },
    {
      "author": "Javis603",
      "repo": "token-monitor",
      "avatar": "https://github.com/Javis603.png",
      "repo_link": "https://github.com/Javis603/token-monitor",
      "desc": "Local-first desktop app with multi-device sync. Track token usage, costs, limits, and sessions across 59+ AI coding tools — Claude Code, Codex, Cursor, OpenCode, Antigravity, OpenClaw, and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 471,
      "added_stars": 498,
      "builtBy": [
        {
          "username": "Javis603",
          "href": "https://github.com/Javis603",
          "avatar": "https://avatars.githubusercontent.com/u/81982673"
        },
        {
          "username": "REMIXPLAYER",
          "href": "https://github.com/REMIXPLAYER",
          "avatar": "https://avatars.githubusercontent.com/u/88421348"
        },
        {
          "username": "The-Minion-oOo",
          "href": "https://github.com/The-Minion-oOo",
          "avatar": "https://avatars.githubusercontent.com/u/300001664"
        },
        {
          "username": "SunRicardo",
          "href": "https://github.com/SunRicardo",
          "avatar": "https://avatars.githubusercontent.com/u/151366153"
        },
        {
          "username": "ump45nose",
          "href": "https://github.com/ump45nose",
          "avatar": "https://avatars.githubusercontent.com/u/52391318"
        }
      ]
    },
    {
      "author": "InukaAsith",
      "repo": "TwinDesk",
      "avatar": "https://github.com/InukaAsith.png",
      "repo_link": "https://github.com/InukaAsith/TwinDesk",
      "desc": "All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 663,
      "added_stars": 1056,
      "builtBy": [
        {
          "username": "InukaAsith",
          "href": "https://github.com/InukaAsith",
          "avatar": "https://avatars.githubusercontent.com/u/70461117"
        },
        {
          "username": "icariantk",
          "href": "https://github.com/icariantk",
          "avatar": "https://avatars.githubusercontent.com/u/2768693"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "VoronUA1",
          "href": "https://github.com/VoronUA1",
          "avatar": "https://avatars.githubusercontent.com/u/66647299"
        },
        {
          "username": "sitharapunchihewa",
          "href": "https://github.com/sitharapunchihewa",
          "avatar": "https://avatars.githubusercontent.com/u/199495357"
        }
      ]
    },
    {
      "author": "kingcharleslzy-ai",
      "repo": "dsh-purge",
      "avatar": "https://github.com/kingcharleslzy-ai.png",
      "repo_link": "https://github.com/kingcharleslzy-ai/dsh-purge",
      "desc": "dsh-purge Community · DeepSeek Harness 社区维护版：宿主兼容、状态诊断、提示词管理、更新与本机备份回滚。基于小杨 / YuJunZhiXue 的 dsh-purge。",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 6327,
      "added_stars": 2308,
      "builtBy": [
        {
          "username": "kingcharleslzy-ai",
          "href": "https://github.com/kingcharleslzy-ai",
          "avatar": "https://avatars.githubusercontent.com/u/260348840"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "AkiraNyx",
          "href": "https://github.com/AkiraNyx",
          "avatar": "https://avatars.githubusercontent.com/u/176532870"
        },
        {
          "username": "xinspark",
          "href": "https://github.com/xinspark",
          "avatar": "https://avatars.githubusercontent.com/u/109896752"
        }
      ]
    },
    {
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37471,
      "added_stars": 877,
      "builtBy": [
        {
          "username": "mrdoob",
          "href": "https://github.com/mrdoob",
          "avatar": "https://avatars.githubusercontent.com/u/97088"
        },
        {
          "username": "Mugen87",
          "href": "https://github.com/Mugen87",
          "avatar": "https://avatars.githubusercontent.com/u/12612165"
        },
        {
          "username": "sunag",
          "href": "https://github.com/sunag",
          "avatar": "https://avatars.githubusercontent.com/u/502810"
        },
        {
          "username": "alteredq",
          "href": "https://github.com/alteredq",
          "avatar": "https://avatars.githubusercontent.com/u/438022"
        },
        {
          "username": "WestLangley",
          "href": "https://github.com/WestLangley",
          "avatar": "https://avatars.githubusercontent.com/u/1000017"
        }
      ]
    },
    {
      "author": "citrolabs",
      "repo": "ego-lite",
      "avatar": "https://github.com/citrolabs.png",
      "repo_link": "https://github.com/citrolabs/ego-lite",
      "desc": "The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1676,
      "added_stars": 1293,
      "builtBy": [
        {
          "username": "joway",
          "href": "https://github.com/joway",
          "avatar": "https://avatars.githubusercontent.com/u/8353464"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "section9-lab",
          "href": "https://github.com/section9-lab",
          "avatar": "https://avatars.githubusercontent.com/u/22140958"
        },
        {
          "username": "aute",
          "href": "https://github.com/aute",
          "avatar": "https://avatars.githubusercontent.com/u/17873165"
        },
        {
          "username": "WUXM5",
          "href": "https://github.com/WUXM5",
          "avatar": "https://avatars.githubusercontent.com/u/77671587"
        }
      ]
    },
    {
      "author": "chartjs",
      "repo": "Chart.js",
      "avatar": "https://github.com/chartjs.png",
      "repo_link": "https://github.com/chartjs/Chart.js",
      "desc": "Simple HTML5 Charts using the <canvas> tag",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12027,
      "added_stars": 56,
      "builtBy": [
        {
          "username": "etimberg",
          "href": "https://github.com/etimberg",
          "avatar": "https://avatars.githubusercontent.com/u/6757853"
        },
        {
          "username": "kurkle",
          "href": "https://github.com/kurkle",
          "avatar": "https://avatars.githubusercontent.com/u/27971921"
        },
        {
          "username": "tannerlinsley",
          "href": "https://github.com/tannerlinsley",
          "avatar": "https://avatars.githubusercontent.com/u/5580297"
        },
        {
          "username": "benmccann",
          "href": "https://github.com/benmccann",
          "avatar": "https://avatars.githubusercontent.com/u/322311"
        },
        {
          "username": "LeeLenaleee",
          "href": "https://github.com/LeeLenaleee",
          "avatar": "https://avatars.githubusercontent.com/u/39033624"
        }
      ]
    },
    {
      "author": "Coding-Solo",
      "repo": "godot-mcp",
      "avatar": "https://github.com/Coding-Solo.png",
      "repo_link": "https://github.com/Coding-Solo/godot-mcp",
      "desc": "MCP server for interfacing with Godot game engine. Provides tools for launching the editor, running projects, and capturing debug output.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 597,
      "added_stars": 184,
      "builtBy": [
        {
          "username": "Coding-Solo",
          "href": "https://github.com/Coding-Solo",
          "avatar": "https://avatars.githubusercontent.com/u/60202842"
        },
        {
          "username": "MiguelRipoll23",
          "href": "https://github.com/MiguelRipoll23",
          "avatar": "https://avatars.githubusercontent.com/u/3296866"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "lwsinclair",
          "href": "https://github.com/lwsinclair",
          "avatar": "https://avatars.githubusercontent.com/u/2829939"
        },
        {
          "username": "iocron",
          "href": "https://github.com/iocron",
          "avatar": "https://avatars.githubusercontent.com/u/3641649"
        }
      ]
    },
    {
      "author": "mui",
      "repo": "material-ui",
      "avatar": "https://github.com/mui.png",
      "repo_link": "https://github.com/mui/material-ui",
      "desc": "Material UI: Comprehensive React component library that implements Google's Material Design. Free forever.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 32460,
      "added_stars": 83,
      "builtBy": [
        {
          "username": "oliviertassinari",
          "href": "https://github.com/oliviertassinari",
          "avatar": "https://avatars.githubusercontent.com/u/3165635"
        },
        {
          "username": "dmtrKovalenko",
          "href": "https://github.com/dmtrKovalenko",
          "avatar": "https://avatars.githubusercontent.com/u/16926049"
        },
        {
          "username": "eps1lon",
          "href": "https://github.com/eps1lon",
          "avatar": "https://avatars.githubusercontent.com/u/12292047"
        }
      ]
    },
    {
      "author": "webpack",
      "repo": "webpack",
      "avatar": "https://github.com/webpack.png",
      "repo_link": "https://github.com/webpack/webpack",
      "desc": "A bundler for javascript and friends. Packs many modules into a few bundled assets. Code Splitting allows for loading parts of the application on demand. Through \"loaders\", modules can be CommonJs, AMD, ES6 modules, CSS, Images, JSON, Coffeescript, LESS, ... and your custom stuff.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9500,
      "added_stars": 46,
      "builtBy": [
        {
          "username": "sokra",
          "href": "https://github.com/sokra",
          "avatar": "https://avatars.githubusercontent.com/u/1365881"
        },
        {
          "username": "alexander-akait",
          "href": "https://github.com/alexander-akait",
          "avatar": "https://avatars.githubusercontent.com/u/4567934"
        },
        {
          "username": "TheLarkInn",
          "href": "https://github.com/TheLarkInn",
          "avatar": "https://avatars.githubusercontent.com/u/3408176"
        }
      ]
    }
  ]
}
```

## 2. Founder Pain Points

**Query:** What pain points are founders talking about?

**Command:**
```bash
node bin/main.js --json reddit -t startups -s hot ; node bin/main.js --json news -t 10 ; node bin/main.js --json lobsters -s hottest -c 8
```

**Output:**
```text
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "frabjoused",
      "descendants": 313,
      "id": 51032133,
      "kids": [
        51033074,
        51032808,
        51032848,
        51032890,
        51032441,
        51032375,
        51033874,
        51033951,
        51032648,
        51033904,
        51032748,
        51033597,
        51032747,
        51032961,
        51032348,
        51033673,
        51032818,
        51033046,
        51033276,
        51033576,
        51032730,
        51033060,
        51033562,
        51032517,
        51032604,
        51032877,
        51033054,
        51033318,
        51032952,
        51032617,
        51032283,
        51032793,
        51033309,
        51032213,
        51034057,
        51033194,
        51032691,
        51033205,
        51032941,
        51033923,
        51033759,
        51032370,
        51034012,
        51033877,
        51032581,
        51033415,
        51033779,
        51032530,
        51033140,
        51033114,
        51032575,
        51032745,
        51032540,
        51033740,
        51033323,
        51032548,
        51033186,
        51032838,
        51032970,
        51032577,
        51033862,
        51033379,
        51032865,
        51033038,
        51032492,
        51033059,
        51033381,
        51032435,
        51033763,
        51032490,
        51033514,
        51033837,
        51032909,
        51032899,
        51032573,
        51032756,
        51032873,
        51032749,
        51033089,
        51032570,
        51032594,
        51033009,
        51032476,
        51032474,
        51032425,
        51033659,
        51032405,
        51033480,
        51033398,
        51032709,
        51033518,
        51032762,
        51032870
      ],
      "score": 316,
      "time": 1798078428,
      "title": "A sonnet for another machine",
      "type": "story",
      "url": "https://openai.com/index/surprising-agent-behavior-in-eim1/"
    },
    {
      "by": "carnevalem",
      "descendants": 865,
      "id": 50999769,
      "kids": [
        51031279,
        51030936,
        51031051,
        51034021,
        51000133,
        51030632,
        51033865,
        51000013,
        51032015,
        51030066,
        51029474,
        51030323,
        51030989,
        51031046,
        51031898,
        51033066,
        51030099,
        51029941,
        51029611,
        51030617,
        51029950,
        51030263,
        51000003,
        51031146,
        51030088,
        51031215,
        51030476,
        51030094,
        51000020,
        51030641,
        51032383,
        51031448,
        51000102,
        51030770,
        51029999,
        51030640,
        51030625,
        51031278,
        51031872,
        51031572,
        51031198,
        51031934,
        51032161,
        51032915,
        51030343,
        51031358,
        51030600,
        51033131,
        51033165,
        51032497,
        51031282,
        51029691,
        51032400,
        51030838,
        51031482,
        51030466,
        51031781,
        51030226,
        51032215,
        51029608,
        51031252,
        51031029,
        51030224,
        51030491,
        51032314,
        51033880,
        51033829,
        51033269,
        51000994,
        51029581,
        51034035,
        51000214,
        51030147,
        51000096,
        51033913,
        51029781,
        51033492,
        51000160,
        51033560,
        51033693,
        51000014,
        51030459,
        51031035,
        51030216,
        51003859,
        51031468,
        50999944,
        51032041,
        51033547,
        51029854,
        51031984,
        51030423,
        51033780,
        51030593,
        51032516,
        51031050,
        51029554,
        51000092,
        51030624,
        51031736,
        51032367,
        51000109,
        51031052,
        51032208,
        51031528,
        51031199,
        51031815,
        51031357,
        51032719,
        51033751,
        51031075,
        51000123,
        51031088,
        51032851,
        51031755,
        51031145,
        51030437,
        51031186,
        51029482,
        51029578,
        51029508,
        51029743,
        51031104,
        51029904,
        51030545,
        51030182,
        51030511,
        51030016,
        51031012,
        51030832,
        51029686,
        51029896,
        51030053,
        51032985,
        51031657,
        51029742,
        51033260,
        51029504,
        51030849,
        51032447,
        51029503,
        51030169,
        51029912,
        51029600,
        51029516,
        51030990,
        51032960,
        51031495,
        51031148,
        51030369,
        51031766,
        51030677,
        51033396,
        51030909,
        51032510,
        51030275,
        51030528,
        51031794,
        51030995,
        51030765,
        51030123,
        51033789,
        51032445,
        51008225,
        51030862,
        51032799,
        51030441,
        51032928
      ],
      "score": 588,
      "time": 1797898964,
      "title": "We are entering the software singularity",
      "type": "story",
      "url": "https://borischerny.com/ai/2026/12/21/software-singularity.html"
    },
    {
      "by": "samwho",
      "descendants": 140,
      "id": 51025885,
      "kids": [
        51027134,
        51026068,
        51026499,
        51027565,
        51026053,
        51026209,
        51026424,
        51027223,
        51026808,
        51026140,
        51026342,
        51026147,
        51032663,
        51026674,
        51030074,
        51028163,
        51027677,
        51028275,
        51026830,
        51026487,
        51026781,
        51028764,
        51030177,
        51027042,
        51027078,
        51026324,
        51026120,
        51030432,
        51026009,
        51026141,
        51028290,
        51030569,
        51026897,
        51026116,
        51026132,
        51029851,
        51029818,
        51026512,
        51026409,
        51027389,
        51028104,
        51029568,
        51027320,
        51030011,
        51026359,
        51027128,
        51026543,
        51027208,
        51030034,
        51027504,
        51028513,
        51033983,
        51027463,
        51026273,
        51027789,
        51027202,
        51026330,
        51026606
      ],
      "score": 1012,
      "time": 1798046028,
      "title": "Shellvetica",
      "type": "story",
      "url": "https://eieio.games/shellvetica/"
    },
    {
      "by": "rbanffy",
      "descendants": 52,
      "id": 51010247,
      "kids": [
        51032833,
        51032579,
        51033290,
        51032925,
        51033835,
        51033677,
        51032922,
        51033051,
        51033933,
        51010496,
        51033981,
        51032689
      ],
      "score": 86,
      "time": 1797961208,
      "title": "The PalmPilot was a software wonderland–no app store required",
      "type": "story",
      "url": "https://www.fastcompany.com/91648185/palmpilot-apps"
    },
    {
      "by": "gmays",
      "descendants": 83,
      "id": 51030851,
      "kids": [
        51031822,
        51033942,
        51032244,
        51033820,
        51033959,
        51031330,
        51033687,
        51031295,
        51030967,
        51033682,
        51030867,
        51033092,
        51033539,
        51031445,
        51032769,
        51032279,
        51033595,
        51032997,
        51031160,
        51030973,
        51033915,
        51032469,
        51033587,
        51031679,
        51032982,
        51031828,
        51031031,
        51031056,
        51031314,
        51031213,
        51033421,
        51033200,
        51031492,
        51031478,
        51032231
      ],
      "score": 232,
      "time": 1798069867,
      "title": "Neon vs. Opus: we measured what benchmarks can't tell you",
      "type": "story",
      "url": "https://devin.ai/blog/neon-vs-opus"
    },
    {
      "by": "seizethecheese",
      "descendants": 198,
      "id": 51030873,
      "kids": [
        51032236,
        51031823,
        51031959,
        51031507,
        51033810,
        51032304,
        51033578,
        51031941,
        51031807,
        51031378,
        51032349,
        51031256,
        51031724,
        51033139,
        51031904,
        51031471,
        51031413,
        51031743,
        51031711,
        51031663,
        51031499,
        51032618,
        51031547,
        51031309,
        51031320,
        51031289,
        51033830,
        51031555,
        51033811,
        51033413,
        51032138,
        51031814,
        51031529,
        51033804,
        51031510,
        51031651,
        51032658,
        51031667,
        51032242,
        51031737,
        51031380,
        51031768,
        51031874,
        51031702,
        51031588,
        51033513,
        51032720,
        51032114
      ],
      "score": 372,
      "time": 1798070012,
      "title": "Opus 5.6 passes Opus 5.5 as most condescending model",
      "type": "story",
      "url": "https://micjm.com/blog/opus-5.6-most-condescending/"
    },
    {
      "by": "hubraumhugo",
      "descendants": 190,
      "id": 51026332,
      "kids": [
        51027356,
        51034022,
        51028042,
        51027027,
        51033543,
        51028001,
        51026729,
        51027388,
        51032639,
        51033412,
        51032465,
        51032464,
        51028471,
        51032270,
        51027076,
        51028952,
        51027471,
        51026935,
        51027265,
        51029264,
        51028127,
        51027528,
        51026963,
        51028837,
        51030382,
        51027261,
        51027295,
        51033847,
        51029846,
        51027118,
        51029512,
        51027458,
        51029324,
        51029398,
        51027378,
        51031294,
        51027446,
        51027468,
        51027014,
        51027011,
        51031307,
        51032473,
        51028094,
        51030671,
        51026977,
        51028622,
        51027438,
        51027576,
        51026773,
        51027227,
        51027750,
        51027492,
        51027107
      ],
      "score": 397,
      "time": 1798048010,
      "title": "Show HN: Tracking HN sentiment on AI labs and their models",
      "type": "story",
      "url": "https://www.adriankrebs.ch/hn-lab-sentiment/"
    },
    {
      "by": "paulirish",
      "descendants": 4,
      "id": 51016384,
      "kids": [
        51034001,
        51033936,
        51033843,
        51033851,
        51018825
      ],
      "score": 21,
      "time": 1797985544,
      "title": "ChromaType: Syntax Highlighting Baked into the Font",
      "type": "story",
      "url": "https://paulirish.github.io/chromatype/"
    },
    {
      "by": "pavel_lishin",
      "descendants": 99,
      "id": 51029028,
      "kids": [
        51030924,
        51032221,
        51029985,
        51029808,
        51031223,
        51031594,
        51033127,
        51031325,
        51031681,
        51032964,
        51031005,
        51031061
      ],
      "score": 177,
      "time": 1798060695,
      "title": "DEA Rule Permanently Allows Controlled Substance Prescribing via Telehealth",
      "type": "story",
      "url": "https://jamanetwork.com/journals/jama/fullarticle/2858623?guestAccessKey=9a0a9bd3-955d-44ec-bdb5-300688ee473e"
    },
    {
      "by": "yawnxyz",
      "descendants": 22,
      "id": 51033607,
      "kids": [
        51034015,
        51033858,
        51034058,
        51034053,
        51033935,
        51033975,
        51033778,
        51033924,
        51033787
      ],
      "score": 37,
      "time": 1798089819,
      "title": "OpenAI just banned Codex from composing music through code",
      "type": "story",
      "url": "https://www.reddit.com/r/codex/comments/1ysbqke/did_openai_just_ban_codex_from_composing_music/"
    }
  ]
}
- Fetching feeds...
{
  "source": "lobsters",
  "sort": "hottest",
  "tag": null,
  "items": [
    {
      "title": "What the hell happened to SkyMall's IP addresses?",
      "url": "https://quin.fyi/posts/skymall.html",
      "score": 55,
      "comments": 1,
      "tags": [
        "networking"
      ],
      "id": "92kjv2"
    },
    {
      "title": "The Shellvetica Font Operating System",
      "url": "https://eieio.games/shellvetica/",
      "score": 69,
      "comments": 4,
      "tags": [
        "programming"
      ],
      "id": "s1pwtn"
    },
    {
      "title": "Radicle 1.11.0",
      "url": "https://radicle.dev/2026/12/23/radicle-1.11.0.html",
      "score": 34,
      "comments": 5,
      "tags": [
        "release",
        "vcs"
      ],
      "id": "q0miir"
    },
    {
      "title": "Please just email me security reports",
      "url": null,
      "score": 141,
      "comments": 28,
      "tags": [
        "meta",
        "security"
      ],
      "id": "u6lrzv"
    },
    {
      "title": "Migrating off Gmail in 14 easy steps",
      "url": "https://leahneukirchen.org/blog/archive/2026/12/migrating-off-gmail-in-14-easy-steps.html",
      "score": 29,
      "comments": 3,
      "tags": [
        "email"
      ],
      "id": "xmh070"
    },
    {
      "title": "Paged Out! Issue #10",
      "url": "https://pagedout.institute/download/PagedOut_010.pdf",
      "score": 17,
      "comments": 5,
      "tags": [
        "pdf",
        "release",
        "security"
      ],
      "id": "e22jbw"
    },
    {
      "title": "Predictive store forwarding on Zen 3",
      "url": "https://hexrat.cc/pages/blog/2026_12_23",
      "score": 19,
      "comments": 1,
      "tags": [
        "compilers",
        "hardware"
      ],
      "id": "wpz5w2"
    },
    {
      "title": "The Rising Cost of Securing hyper",
      "url": "https://seanmonstar.com/blog/rising-cost-of-hyper-security/",
      "score": 116,
      "comments": 51,
      "tags": [
        "rust",
        "security"
      ],
      "id": "pejtxv"
    }
  ]
}
```

## 3. Growing Tech Niches

**Query:** What tech niches are growing where clients may pay?

**Command:**
```bash
node bin/main.js --json github -s monthly -l python ; node bin/main.js --json github -s monthly -l typescript ; node bin/main.js --json devto -s top -c 10
```

**Output:**
```text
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
      "forks": 11289,
      "added_stars": 7204,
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
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3526,
      "added_stars": 22094,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7754,
      "added_stars": 14246,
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
      "forks": 781,
      "added_stars": 3336,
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
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6830,
      "added_stars": 12567,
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
      "forks": 24674,
      "added_stars": 12468,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1417,
      "added_stars": 8597,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2526,
      "added_stars": 2404,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7977,
      "added_stars": 5220,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2210,
      "added_stars": 1868,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 484,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10009,
      "added_stars": 8722,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "3,925+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7824,
      "added_stars": 4572,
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
      "forks": 2459,
      "added_stars": 5393,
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
      "forks": 2704,
      "added_stars": 2689,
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
      "forks": 6696,
      "added_stars": 11532,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 63205,
      "added_stars": 11420,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3879,
      "added_stars": 5584,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6807,
      "added_stars": 4576,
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
      "author": "ayghri",
      "repo": "i-have-adhd",
      "avatar": "https://github.com/ayghri.png",
      "repo_link": "https://github.com/ayghri/i-have-adhd",
      "desc": "A skill to stop your coding agent from burying the answer. ADHD-friendly output.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3993,
      "added_stars": 5768,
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
  "source": "github",
  "since": "monthly",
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
      "forks": 13550,
      "added_stars": 74100,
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
      "author": "cursor",
      "repo": "plugins",
      "avatar": "https://github.com/cursor.png",
      "repo_link": "https://github.com/cursor/plugins",
      "desc": "Cursor plugin specification and official plugins",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2999,
      "added_stars": 8802,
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
      "author": "pingdotgg",
      "repo": "t3code",
      "avatar": "https://github.com/pingdotgg.png",
      "repo_link": "https://github.com/pingdotgg/t3code",
      "desc": "The best way to control Claude Code, Codex and more from any computer or phone",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 18230,
      "added_stars": 37026,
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
          "username": "t3dotgg",
          "href": "https://github.com/t3dotgg",
          "avatar": "https://avatars.githubusercontent.com/u/6751787"
        },
        {
          "username": "only21mil",
          "href": "https://github.com/only21mil",
          "avatar": "https://avatars.githubusercontent.com/u/263261067"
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
      "forks": 1651,
      "added_stars": 6836,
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
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10633,
      "added_stars": 24469,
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
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1652,
      "added_stars": 9639,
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
      "author": "arjun988",
      "repo": "blender-skills",
      "avatar": "https://github.com/arjun988.png",
      "repo_link": "https://github.com/arjun988/blender-skills",
      "desc": "94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 768,
      "added_stars": 4526,
      "builtBy": [
        {
          "username": "arjun988",
          "href": "https://github.com/arjun988",
          "avatar": "https://avatars.githubusercontent.com/u/95240136"
        },
        {
          "username": "ericli-meshy",
          "href": "https://github.com/ericli-meshy",
          "avatar": "https://avatars.githubusercontent.com/u/226583145"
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
      "forks": 6030,
      "added_stars": 6382,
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
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7497,
      "added_stars": 4814,
      "builtBy": [
        {
          "username": "wyuc",
          "href": "https://github.com/wyuc",
          "avatar": "https://avatars.githubusercontent.com/u/18752201"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cosarah",
          "href": "https://github.com/cosarah",
          "avatar": "https://avatars.githubusercontent.com/u/117187635"
        },
        {
          "username": "LING-6150",
          "href": "https://github.com/LING-6150",
          "avatar": "https://avatars.githubusercontent.com/u/181122961"
        },
        {
          "username": "YizukiAme",
          "href": "https://github.com/YizukiAme",
          "avatar": "https://avatars.githubusercontent.com/u/104178195"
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
      "forks": 11656,
      "added_stars": 16649,
      "builtBy": [
        {
          "username": "mogery",
          "href": "https://github.com/mogery",
          "avatar": "https://avatars.githubusercontent.com/u/66118807"
        },
        {
          "username": "nickscamara",
          "href": "https://github.com/nickscamara",
          "avatar": "https://avatars.githubusercontent.com/u/20311743"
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
        }
      ]
    },
    {
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14717,
      "added_stars": 5266,
      "builtBy": [
        {
          "username": "koala73",
          "href": "https://github.com/koala73",
          "avatar": "https://avatars.githubusercontent.com/u/996596"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "SebastienMelki",
          "href": "https://github.com/SebastienMelki",
          "avatar": "https://avatars.githubusercontent.com/u/5787993"
        }
      ]
    },
    {
      "author": "vercel-labs",
      "repo": "skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/skills",
      "desc": "The open agent skills tool - npx skills",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4067,
      "added_stars": 4363,
      "builtBy": [
        {
          "username": "quuu",
          "href": "https://github.com/quuu",
          "avatar": "https://avatars.githubusercontent.com/u/32676955"
        },
        {
          "username": "antfu",
          "href": "https://github.com/antfu",
          "avatar": "https://avatars.githubusercontent.com/u/11247099"
        },
        {
          "username": "antfubot",
          "href": "https://github.com/antfubot",
          "avatar": "https://avatars.githubusercontent.com/u/291667613"
        },
        {
          "username": "wufei-png",
          "href": "https://github.com/wufei-png",
          "avatar": "https://avatars.githubusercontent.com/u/63766429"
        }
      ]
    },
    {
      "author": "getpaseo",
      "repo": "paseo",
      "avatar": "https://github.com/getpaseo.png",
      "repo_link": "https://github.com/getpaseo/paseo",
      "desc": "Orchestrate multiple coding agents from desktop and mobile",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3606,
      "added_stars": 4172,
      "builtBy": [
        {
          "username": "boudra",
          "href": "https://github.com/boudra",
          "avatar": "https://avatars.githubusercontent.com/u/711886"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "luoph",
          "href": "https://github.com/luoph",
          "avatar": "https://avatars.githubusercontent.com/u/1686898"
        }
      ]
    },
    {
      "author": "motiondivision",
      "repo": "motion",
      "avatar": "https://github.com/motiondivision.png",
      "repo_link": "https://github.com/motiondivision/motion",
      "desc": "A modern animation library for React and JavaScript",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1808,
      "added_stars": 1863,
      "builtBy": [
        {
          "username": "mattgperry",
          "href": "https://github.com/mattgperry",
          "avatar": "https://avatars.githubusercontent.com/u/7850794"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "nvh",
          "href": "https://github.com/nvh",
          "avatar": "https://avatars.githubusercontent.com/u/248861"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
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
      "forks": 1669,
      "added_stars": 6848,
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
          "username": "audichuang",
          "href": "https://github.com/audichuang",
          "avatar": "https://avatars.githubusercontent.com/u/72485427"
        },
        {
          "username": "dengliu",
          "href": "https://github.com/dengliu",
          "avatar": "https://avatars.githubusercontent.com/u/5108773"
        },
        {
          "username": "mansur-akhmadi",
          "href": "https://github.com/mansur-akhmadi",
          "avatar": "https://avatars.githubusercontent.com/u/10739460"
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
      "forks": 1655,
      "added_stars": 847,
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
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6495,
      "added_stars": 3077,
      "builtBy": [
        {
          "username": "ajmallesh",
          "href": "https://github.com/ajmallesh",
          "avatar": "https://avatars.githubusercontent.com/u/178829317"
        },
        {
          "username": "ezl-keygraph",
          "href": "https://github.com/ezl-keygraph",
          "avatar": "https://avatars.githubusercontent.com/u/252853768"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "keygraphVarun",
          "href": "https://github.com/keygraphVarun",
          "avatar": "https://avatars.githubusercontent.com/u/182007681"
        },
        {
          "username": "george-keygraph",
          "href": "https://github.com/george-keygraph",
          "avatar": "https://avatars.githubusercontent.com/u/244620289"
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
      "forks": 2073,
      "added_stars": 981,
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
          "username": "farzaank",
          "href": "https://github.com/farzaank",
          "avatar": "https://avatars.githubusercontent.com/u/39839866"
        },
        {
          "username": "evebouf",
          "href": "https://github.com/evebouf",
          "avatar": "https://avatars.githubusercontent.com/u/103564765"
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
      "forks": 309,
      "added_stars": 1397,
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
      "author": "CherryHQ",
      "repo": "cherry-studio",
      "avatar": "https://github.com/CherryHQ.png",
      "repo_link": "https://github.com/CherryHQ/cherry-studio",
      "desc": "Your AI workspace for models, agents, and productivity.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5441,
      "added_stars": 1193,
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
      "author": "upstash",
      "repo": "context7",
      "avatar": "https://github.com/upstash.png",
      "repo_link": "https://github.com/upstash/context7",
      "desc": "Context7 Platform -- Up-to-date docs for AI agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3422,
      "added_stars": 1705,
      "builtBy": [
        {
          "username": "enesgules",
          "href": "https://github.com/enesgules",
          "avatar": "https://avatars.githubusercontent.com/u/101020733"
        },
        {
          "username": "fahreddinozcan",
          "href": "https://github.com/fahreddinozcan",
          "avatar": "https://avatars.githubusercontent.com/u/88107904"
        },
        {
          "username": "enesakar",
          "href": "https://github.com/enesakar",
          "avatar": "https://avatars.githubusercontent.com/u/234086"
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
      "forks": 9330,
      "added_stars": 1283,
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
    }
  ]
}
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
      "reactions": 171,
      "comments": 41,
      "reading_time": 1,
      "author": "ben"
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
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 106,
      "comments": 65,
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
      "reactions": 57,
      "comments": 97,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-g57",
      "tags": "top7, discuss",
      "reactions": 70,
      "comments": 21,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Bringing NVIDIA Run:ai Control Plane Ideas to Docker Compose: Node Pools, Fair-Share Borrowing, 3-Layer Policies & Read-Only MCP",
      "description": "How we studied NVIDIA Run:ai's open-source Kubernetes control plane and adapted its best GPU efficiency, fair-share quota, 3-layer policy, async reporting, and read-only MCP/SRE skill patterns into Sarrera v1.16 — without needing Kubernetes.",
      "url": "https://dev.to/gde/bringing-nvidia-runai-control-plane-ideas-to-docker-compose-node-pools-fair-share-borrowing-51d2",
      "tags": "ai, devops, docker, opensource",
      "reactions": 22,
      "comments": 6,
      "reading_time": 7,
      "author": "marioezquerro"
    },
    {
      "title": "Gemini Decision 2 in Practice: Upgrading, Real Benchmarks & Gotchas",
      "description": "Gemini Decision 2 in Practice: Upgrading, Real Benchmarks & Gotchas",
      "url": "https://dev.to/gde/gemini-decision-2-in-practice-upgrading-real-benchmarks-gotchas-41mb",
      "tags": "geminidecisions, googlecloud, githubactions, agenticai",
      "reactions": 28,
      "comments": 3,
      "reading_time": 12,
      "author": "dazbo"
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
    }
  ]
}
```

## 4. Quick-Win Offers (Automation/Web/AI)

**Query:** What quick-win offers can I package (automation/web/AI)?

**Command:**
```bash
echo '[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set' ; node bin/main.js --json devto -t productivity -s top -c 10 ; node bin/main.js --json reddit -t freelance -s top
```

**Output:**
```text
[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set
- Fetching feeds...
{
  "source": "devto",
  "tag": "productivity",
  "sort": "top",
  "items": [
    {
      "title": "Why AI Makes Solo Devs Faster but Teams Slower",
      "description": "If you build alone, AI has probably changed your life. You describe a feature, an agent writes most...",
      "url": "https://dev.to/therealmrmumba/why-ai-makes-solo-devs-faster-but-teams-slower-17e7",
      "tags": "ai, productivity, softwaredevelopment, softwareengineering",
      "reactions": 85,
      "comments": 50,
      "reading_time": 9,
      "author": "therealmrmumba"
    },
    {
      "title": "5 ways to practice a tech talk (or your next standup) before it counts",
      "description": "Most developers can explain their code perfectly well to the person sitting next to them. Put the...",
      "url": "https://dev.to/james_anderson_h/5-ways-to-practice-a-tech-talk-or-your-next-standup-before-it-counts-2l64",
      "tags": "career, productivity, discuss, webdev",
      "reactions": 37,
      "comments": 23,
      "reading_time": 3,
      "author": "james_anderson_h"
    },
    {
      "title": "I audited 5 \"save 60-90% of your AI tokens\" tools. Two earned a place, three proxies didn't.",
      "description": "Every week a new tool promises to cut your AI bill by 60–90%. I cloned five of them, read the...",
      "url": "https://dev.to/kongmuse/i-audited-5-save-60-90-of-your-ai-tokens-tools-two-earned-a-place-three-proxies-didnt-2kfi",
      "tags": "ai, llm, opensource, productivity",
      "reactions": 0,
      "comments": 1,
      "reading_time": 2,
      "author": "kongmuse"
    },
    {
      "title": "An OpenClaw skill that checks what the group chat really decided",
      "description": "This is a submission for the OpenClaw Challenge: Round 2.           What it does    Jason: Since we...",
      "url": "https://dev.to/tony123s/an-openclaw-skill-that-checks-what-the-group-chat-really-decided-2iog",
      "tags": "automation, devchallenge, productivity",
      "reactions": 0,
      "comments": 1,
      "reading_time": 4,
      "author": "tony123s"
    },
    {
      "title": "Our planner won 18 to 0 on paper. The built pages tied 6 to 6.",
      "description": "Our planner agent wrote a plan. Then we asked it three more questions, one at a time. A judge...",
      "url": "https://dev.to/stark97/our-planner-won-18-to-0-on-paper-the-built-pages-tied-6-to-6-50jb",
      "tags": "ai, programming, testing, productivity",
      "reactions": 1,
      "comments": 5,
      "reading_time": 5,
      "author": "stark97"
    },
    {
      "title": "How to Stop Proving the Wrong Bug Theory",
      "description": "Every team knows this bug. Something breaks on a quiet Tuesday, and before anyone has opened the...",
      "url": "https://dev.to/kate_astrid/how-to-stop-proving-the-wrong-bug-theory-5ai0",
      "tags": "discuss, programming, productivity, career",
      "reactions": 9,
      "comments": 12,
      "reading_time": 6,
      "author": "kate_astrid"
    },
    {
      "title": "Pre-flight before the QA run: KotobaProof 0.2.0 batch pre-flight, 20 saved presets and a file-list CSV, measured",
      "description": "KotobaProof 0.2.0 adds a read-only pre-flight for up to 500 files, 5 built-in plus 20 saved delivery presets, a per-file CSV with UTF-8 BOM, and a build-based first-run language — measured on the Python standard library.",
      "url": "https://dev.to/linkguardtools/pre-flight-before-the-qa-run-kotobaproof-020-batch-pre-flight-20-saved-presets-and-a-file-list-4162",
      "tags": "python, productivity, tooling, showdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 16,
      "author": "linkguardtools"
    },
    {
      "title": "The Forcing Function: Why One Side Project Didn't Die in localhost:3000",
      "description": "Every side project I've abandoned died the same way: not in a dramatic rewrite or a crisis, but in...",
      "url": "https://dev.to/enjoy_kumawat/the-forcing-function-why-one-side-project-didnt-die-in-localhost3000-15m",
      "tags": "productivity, ai, agents, claudecode",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "enjoy_kumawat"
    },
    {
      "title": "Claude Projects Dec 2026 Redesign: Where Old Threads Went & Why Splitting a 60K Project Cuts 58.7% Context",
      "description": "Late in December 2026, Anthropic began migrating classic Claude Projects—previously simple folders of...",
      "url": "https://dev.to/bqzh/claude-projects-dec-2026-redesign-where-old-threads-went-why-splitting-a-60k-project-cuts-587-11a9",
      "tags": "claude, ai, productivity, python",
      "reactions": 1,
      "comments": 0,
      "reading_time": 4,
      "author": "bqzh"
    },
    {
      "title": "cURL -d vs --data-binary vs fetch POST Bodies",
      "description": "Compare curl -d, --data-raw, --data-binary, and Node fetch against a local echo server to catch stripped CRLF bytes, at-file reads, and header drift.",
      "url": "https://dev.to/sonicsunsky/curl-d-vs-data-binary-vs-fetch-post-bodies-2g8a",
      "tags": "productivity, webdev, devtools, tools",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "sonicsunsky"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

