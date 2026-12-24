# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-24 06:25:21 UTC

Runtime note: executed with NODE_OPTIONS=--require /tmp/hf-polyfill.js

## 1. Hot Content Themes Today

**Query:** What content themes are hot today?

**Command:**
```bash
echo '[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set' ; node bin/main.js --json reddit -t popular -s hot ; node bin/main.js --json devto -s top -c 10
```

**Output:**
```text
[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set
- Fetching feeds...
Request error: Request failed with status code 404
✖ Request failed. Check network/API settings and try again.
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

## 2. This Week AI + Web Content Ideas

**Query:** What should I make a video/post about this week in AI + web?

**Command:**
```bash
node bin/main.js --json github -s weekly -l javascript ; node bin/main.js --json devto -t ai -s top -c 10 ; node bin/main.js --json news -t 10
```

**Output:**
```text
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
- Fetching feeds...
{
  "source": "devto",
  "tag": "ai",
  "sort": "top",
  "items": [
    {
      "title": "Three Years of Trust in an Imperfect Human–AI Working Relationship",
      "description": "Three years of trust in a working relationship between an imperfect human and AI.   Just the...",
      "url": "https://dev.to/thethirdcup/three-years-of-trust-in-an-imperfect-human-ai-working-relationship-4o0m",
      "tags": "discuss, ai, mentalhealth, opensource",
      "reactions": 27,
      "comments": 4,
      "reading_time": 8,
      "author": "pengeszikra"
    },
    {
      "title": "I gave an AI agent delete rights in my AWS account. It went for prod 6 times.",
      "description": "An AWS cleanup agent on Amazon Nova Pro and Strands, traced with Sentry from model call to EC2 API and checked against CloudTrail.",
      "url": "https://dev.to/sarvar_04/i-gave-an-ai-agent-delete-rights-in-my-aws-account-it-went-for-prod-6-times-15d0",
      "tags": "devchallenge, sentrychallenge, ai, discuss",
      "reactions": 61,
      "comments": 89,
      "reading_time": 11,
      "author": "sarvar_04"
    },
    {
      "title": "A Gitmas Carol: A Holiday Gift for Devs, with Three Ghosts",
      "description": "Built with GitHub Copilot Fusion. The third ghost reads your TODOs.   TL;DR: I built A Gitmas Carol...",
      "url": "https://dev.to/necoz/a-gitmas-carol-a-holiday-gift-for-devs-with-three-ghosts-4am2",
      "tags": "ai, showdev, githubcopilot, buildinpublic",
      "reactions": 38,
      "comments": 3,
      "reading_time": 10,
      "author": "earlgreyhot1701d"
    },
    {
      "title": "Your AI Gift Agent Trusts the Product Page. That's the Vulnerability.",
      "description": "A hidden div, a 24-line test, and the trust boundary I forgot to build between product data and my agent's instructions.",
      "url": "https://dev.to/johnnylemonny/your-ai-gift-agent-trusts-the-product-page-thats-the-vulnerability-5f0o",
      "tags": "ai, security, llm, python",
      "reactions": 37,
      "comments": 43,
      "reading_time": 4,
      "author": "johnnylemonny"
    },
    {
      "title": "Guilty Until Proven Innocent: The Customer Over Your Shoulder",
      "description": "In UK principles-based financial regulation, the goalposts move after the fact and personal...",
      "url": "https://dev.to/tony_smith/guilty-until-proven-innocent-the-customer-over-your-shoulder-2jap",
      "tags": "ai, architecture, discuss, regulation",
      "reactions": 8,
      "comments": 3,
      "reading_time": 5,
      "author": "tony_smith"
    },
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
      "title": "Claude Code Markdown Rendering in Agentic Pipelines in 2026: When Formatted Output Breaks Downstream Parsing",
      "description": "Claude Code ships Markdown by default, and that default silently breaks downstream JSON parsers in agentic pipelines. Learn how to enforce structured output, validate at the boundary, and build a defensive parser that survives Markdown leakage.",
      "url": "https://dev.to/jsmanifest/claude-code-markdown-rendering-in-agentic-pipelines-in-2026-when-formatted-output-breaks-1j4n",
      "tags": "javascript, ai, webdev, react",
      "reactions": 0,
      "comments": 0,
      "reading_time": 13,
      "author": "jsmanifest"
    },
    {
      "title": "AI Found 85,077 Security Issues in Open Source. Why Are Humans Still Needed?",
      "description": "Anthropic's OSS Scanner shows how AI is changing open-source security. But finding vulnerabilities is...",
      "url": "https://dev.to/divyesh5981/ai-found-85077-security-issues-in-open-source-why-are-humans-still-needed-45ik",
      "tags": "ai, security, opensource, programming",
      "reactions": 8,
      "comments": 0,
      "reading_time": 3,
      "author": "divyesh5981"
    },
    {
      "title": "The Fleet That Can't Run Amok — kernel-enforced agent policies with OpenClaw + OpenShell",
      "description": "The Fleet That Can't Run Amok — kernel-enforced agent policies with OpenClaw +...",
      "url": "https://dev.to/storycrafter/the-fleet-that-cant-run-amok-kernel-enforced-agent-policies-with-openclaw-openshell-2fpk",
      "tags": "openclawchallenge, ai, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "storycrafter"
    },
    {
      "title": "I Only Wanted My AI Agent to Stop Forgetting. At 4 AM, 1 CPU Core Beat an NVIDIA Blackwell GPU.",
      "description": "1M embeddings in 0.42 ms on 1 CPU core vs NVIDIA RTX PRO 4000 Blackwell Batch-1, 10M on an EUR 80 Raspberry Pi 5, offline $20 watch beating GPU rerankers, and 69 formal Rust Kani proofs.",
      "url": "https://dev.to/heinrichneb/i-only-wanted-my-ai-agent-to-stop-forgetting-at-4-am-1-cpu-core-beat-an-nvidia-blackwell-gpu-3p2i",
      "tags": "ai, rust, performance, opensource",
      "reactions": 1,
      "comments": 0,
      "reading_time": 8,
      "author": "heinrichneb"
    }
  ]
}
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
      "descendants": 864,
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
      "score": 587,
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
        51033983,
        51028513,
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
      "score": 231,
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
        51033578,
        51032304,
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
        51033811,
        51031555,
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
      "descendants": 21,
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
```

## 3. Product Launches to Review/React

**Query:** What products launched that I can review or react to?

**Command:**
```bash
echo '[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set' ; node bin/main.js --json reddit -t startups -s new
```

**Output:**
```text
[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

## 4. Current Tech Debate Talking Points

**Query:** What talking points are tech people debating right now?

**Command:**
```bash
node bin/main.js --json news -t 12 ; node bin/main.js --json lobsters -s hottest -c 10
```

**Output:**
```text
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
      "descendants": 864,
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
      "score": 587,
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
        51033983,
        51028513,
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
      "score": 231,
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
        51033578,
        51032304,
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
        51033811,
        51031555,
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
      "descendants": 21,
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
    },
    {
      "by": "anigbrowl",
      "descendants": 145,
      "id": 51030446,
      "kids": [
        51033688,
        51031628,
        51032397,
        51032809,
        51031134,
        51033132,
        51031554,
        51033660,
        51033035,
        51032080,
        51032923,
        51032898,
        51031141,
        51031472,
        51033950,
        51033972,
        51032210,
        51031429,
        51033075,
        51033085,
        51031664,
        51034024,
        51031208,
        51031286,
        51032002,
        51031863,
        51031906,
        51032107,
        51032115,
        51032825,
        51031254
      ],
      "score": 180,
      "time": 1798067410,
      "title": "I Stand with ASML",
      "type": "story",
      "url": "https://lithowar.com/stand-with-asml/"
    },
    {
      "by": "nojs",
      "descendants": 37,
      "id": 51031812,
      "kids": [
        51033551,
        51033487,
        51033711,
        51032661,
        51032670,
        51033669,
        51033625,
        51031947,
        51032856,
        51033173,
        51032507,
        51033853,
        51033895,
        51032459,
        51032519,
        51033612,
        51032312,
        51033799,
        51032973,
        51033222,
        51032907,
        51032806,
        51032991
      ],
      "score": 102,
      "text": "Just an FYI in case anyone is relying on Vultr: One of our production servers has been down for 3 days and counting.<p>We&#x27;ve opened numerous support tickets and received zero response or explanation. The instance is still being billed.<p>The error is entirely on the Vultr side, we haven&#x27;t changed anything. The instance is accessible via web console but not receiving a DHCP lease, and thus can&#x27;t be accessed.<p>I suspect it&#x27;s related to Singapore region maintenance they did a few days ago.<p>Going offline is annoying but not unexpected; 3 days with zero contact and no response to our tickets is extremely bad.<p>This is the first major issue I&#x27;ve had with Vultr; we run about 5 production servers with them. We&#x27;re now in the process of switching away.",
      "time": 1798076308,
      "title": "Warn HN: Vultr server down for 3 days, support unreachable",
      "type": "story"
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
    },
    {
      "title": "Disproof of a Flagship Hypothesis Leaves Computer Scientists Reeling",
      "url": "https://www.quantamagazine.org/disproof-of-a-flagship-hypothesis-leaves-computer-scientists-reeling-20261221/",
      "score": 31,
      "comments": 20,
      "tags": [
        "compsci"
      ],
      "id": "z1mpzo"
    },
    {
      "title": "Standing on the shoulders of giants",
      "url": "https://www.paulox.net/2026/12/23/standing-on-the-shoulders-of-giants/",
      "score": 3,
      "comments": 0,
      "tags": [
        "person",
        "python",
        "web"
      ],
      "id": "rcikmo"
    }
  ]
}
```

