# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-26 06:23:18 UTC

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
      "reactions": 202,
      "comments": 45,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 67,
      "comments": 114,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 107,
      "comments": 68,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 258,
      "comments": 128,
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
      "title": "What the Hack? Students on What They Really Learn at Hackathons",
      "description": "What do you actually get out of a hackathon? Students answer that question best.  This fall, Darin...",
      "url": "https://blog.mlh.com/what-the-hack-students-on-what-they-really-learn-at-hackathons-21ka",
      "tags": "hackathon, career",
      "reactions": 16,
      "comments": 2,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-g57",
      "tags": "top7, discuss",
      "reactions": 80,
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
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37511,
      "added_stars": 1100,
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
      "author": "sveltejs",
      "repo": "svelte",
      "avatar": "https://github.com/sveltejs.png",
      "repo_link": "https://github.com/sveltejs/svelte",
      "desc": "web development for the rest of us",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5449,
      "added_stars": 367,
      "builtBy": [
        {
          "username": "Rich-Harris",
          "href": "https://github.com/Rich-Harris",
          "avatar": "https://avatars.githubusercontent.com/u/1162160"
        },
        {
          "username": "dummdidumm",
          "href": "https://github.com/dummdidumm",
          "avatar": "https://avatars.githubusercontent.com/u/5968653"
        },
        {
          "username": "Conduitry",
          "href": "https://github.com/Conduitry",
          "avatar": "https://avatars.githubusercontent.com/u/16696352"
        },
        {
          "username": "trueadm",
          "href": "https://github.com/trueadm",
          "avatar": "https://avatars.githubusercontent.com/u/1519870"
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
      "forks": 32452,
      "added_stars": 93,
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
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1534,
      "added_stars": 1245,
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
      "author": "HiveForensics-AI",
      "repo": "knolo-core",
      "avatar": "https://github.com/HiveForensics-AI.png",
      "repo_link": "https://github.com/HiveForensics-AI/knolo-core",
      "desc": "The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 423,
      "added_stars": 1184,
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
      "forks": 37563,
      "added_stars": 288,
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
      "author": "chartjs",
      "repo": "Chart.js",
      "avatar": "https://github.com/chartjs.png",
      "repo_link": "https://github.com/chartjs/Chart.js",
      "desc": "Simple HTML5 Charts using the <canvas> tag",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12046,
      "added_stars": 62,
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
      "author": "webpack",
      "repo": "webpack",
      "avatar": "https://github.com/webpack.png",
      "repo_link": "https://github.com/webpack/webpack",
      "desc": "A bundler for javascript and friends. Packs many modules into a few bundled assets. Code Splitting allows for loading parts of the application on demand. Through \"loaders\", modules can be CommonJs, AMD, ES6 modules, CSS, Images, JSON, Coffeescript, LESS, ... and your custom stuff.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9500,
      "added_stars": 48,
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
    },
    {
      "author": "greensock",
      "repo": "GSAP",
      "avatar": "https://github.com/greensock.png",
      "repo_link": "https://github.com/greensock/GSAP",
      "desc": "GSAP (GreenSock Animation Platform): high-performance JavaScript animation for anything JavaScript can touch. 100% free, including every plugin.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2687,
      "added_stars": 539,
      "builtBy": [
        {
          "username": "jackdoyle",
          "href": "https://github.com/jackdoyle",
          "avatar": "https://avatars.githubusercontent.com/u/2389714"
        },
        {
          "username": "PeterDaveHello",
          "href": "https://github.com/PeterDaveHello",
          "avatar": "https://avatars.githubusercontent.com/u/3691490"
        }
      ]
    },
    {
      "author": "twbs",
      "repo": "bootstrap",
      "avatar": "https://github.com/twbs.png",
      "repo_link": "https://github.com/twbs/bootstrap",
      "desc": "The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 78572,
      "added_stars": 535,
      "builtBy": [
        {
          "username": "mdo",
          "href": "https://github.com/mdo",
          "avatar": "https://avatars.githubusercontent.com/u/98681"
        },
        {
          "username": "cvrebert",
          "href": "https://github.com/cvrebert",
          "avatar": "https://avatars.githubusercontent.com/u/419884"
        },
        {
          "username": "XhmikosR",
          "href": "https://github.com/XhmikosR",
          "avatar": "https://avatars.githubusercontent.com/u/349621"
        },
        {
          "username": "fat",
          "href": "https://github.com/fat",
          "avatar": "https://avatars.githubusercontent.com/u/169705"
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
      "forks": 679,
      "added_stars": 1138,
      "builtBy": [
        {
          "username": "InukaAsith",
          "href": "https://github.com/InukaAsith",
          "avatar": "https://avatars.githubusercontent.com/u/70461117"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "icariantk",
          "href": "https://github.com/icariantk",
          "avatar": "https://avatars.githubusercontent.com/u/2768693"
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
      "author": "maboloshi",
      "repo": "github-chinese",
      "avatar": "https://github.com/maboloshi.png",
      "repo_link": "https://github.com/maboloshi/github-chinese",
      "desc": "GitHub 汉化插件，GitHub 中文化界面。 (GitHub Translation To Chinese)",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2305,
      "added_stars": 1072,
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
      "author": "playcanvas",
      "repo": "engine",
      "avatar": "https://github.com/playcanvas.png",
      "repo_link": "https://github.com/playcanvas/engine",
      "desc": "Open-source web graphics engine built on WebGPU and WebGL2",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2112,
      "added_stars": 81,
      "builtBy": [
        {
          "username": "willeastcott",
          "href": "https://github.com/willeastcott",
          "avatar": "https://avatars.githubusercontent.com/u/697563"
        },
        {
          "username": "mvaligursky",
          "href": "https://github.com/mvaligursky",
          "avatar": "https://avatars.githubusercontent.com/u/59932779"
        },
        {
          "username": "daredevildave",
          "href": "https://github.com/daredevildave",
          "avatar": "https://avatars.githubusercontent.com/u/504980"
        },
        {
          "username": "guycalledfrank",
          "href": "https://github.com/guycalledfrank",
          "avatar": "https://avatars.githubusercontent.com/u/7008423"
        },
        {
          "username": "vkalpias",
          "href": "https://github.com/vkalpias",
          "avatar": "https://avatars.githubusercontent.com/u/850969"
        }
      ]
    },
    {
      "author": "dnshe",
      "repo": "DNSHE-FreeDomains",
      "avatar": "https://github.com/dnshe.png",
      "repo_link": "https://github.com/dnshe/DNSHE-FreeDomains",
      "desc": "🌐 DNSHE — Free subdomains for developers, with Anycast DNS, a REST API, and free renewal within 180 days before expiry. Available suffixes: us.ci, cc.cd, de5.net, ccwu.cc.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 615,
      "added_stars": 1170,
      "builtBy": [
        {
          "username": "dnshe",
          "href": "https://github.com/dnshe",
          "avatar": "https://avatars.githubusercontent.com/u/234883652"
        },
        {
          "username": "Taupehardy",
          "href": "https://github.com/Taupehardy",
          "avatar": "https://avatars.githubusercontent.com/u/130592153"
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
      "forks": 480,
      "added_stars": 284,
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
          "username": "ousugo",
          "href": "https://github.com/ousugo",
          "avatar": "https://avatars.githubusercontent.com/u/43401755"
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
      "title": "It Looks Like a Game, But It's an Experiment: Interviewing My Playing Cards",
      "description": "Wishing you all a blessed Christmas! 🎄  I went to the trouble of over-explaining Singularity News...",
      "url": "https://dev.to/thethirdcup/it-looks-like-a-game-but-its-an-experiment-interviewing-my-playing-cards-26ff",
      "tags": "opensource, discuss, gamedev, ai",
      "reactions": 45,
      "comments": 11,
      "reading_time": 1,
      "author": "pengeszikra"
    },
    {
      "title": "LLM as a Judge: I Made the Wrong Answer Longer, and Right Verdicts Fell From 144 to 116 of 160",
      "description": "LLM as a judge, tested on 40 questions with known answers. How length and order fool the judge, and what a reference answer and a rubric fixed.",
      "url": "https://dev.to/vladimir_beskorovainyi/llm-as-a-judge-i-made-the-wrong-answer-longer-and-right-verdicts-fell-from-144-to-116-of-160-2nig",
      "tags": "ai, llm, machinelearning, python",
      "reactions": 11,
      "comments": 44,
      "reading_time": 9,
      "author": "vladimir_beskorovainyi"
    },
    {
      "title": "My account got suspended, because of my own tool 😢",
      "description": "I wasn't serious yesterday. But it happened again today. 🤯  I had built a small VS Code extension...",
      "url": "https://dev.to/thethirdcup/my-account-got-suspended-because-of-my-own-tool-18j7",
      "tags": "productivity, tools, ai, discuss",
      "reactions": 91,
      "comments": 141,
      "reading_time": 2,
      "author": "effessdev"
    },
    {
      "title": "The rule that never fired: a zero in your audit column means two opposite things",
      "description": "Two days ago I published the hobble audit: the four-column table I think every agent harness should...",
      "url": "https://dev.to/galagent/the-rule-that-never-fired-a-zero-in-your-audit-column-means-two-opposite-things-3fa9",
      "tags": "ai, agents, llm, testing",
      "reactions": 6,
      "comments": 70,
      "reading_time": 6,
      "author": "galagent"
    },
    {
      "title": "How Many Times Should an AI Agent Loop? Run Two Rounds and Stop",
      "description": "A research agent and a critic can go round all day. Counting facts over 60 courses with Gemma 4 E2B on a laptop CPU, the second round adds something and the third almost nothing. What to set, what it costs in time, and what to check in the result.",
      "url": "https://dev.to/gde/how-many-times-should-an-ai-agent-loop-run-two-rounds-and-stop-5bb4",
      "tags": "gemma, adk, ai, agents",
      "reactions": 7,
      "comments": 17,
      "reading_time": 7,
      "author": "xbill"
    },
    {
      "title": "My coding agent doesn't decide when it's done. A 9-line script does, and it has two holes",
      "description": "Two headless Claude Code sessions hit a weekly limit the same night. One PR was already finished. Testing the completion check exposed two gaps.",
      "url": "https://dev.to/dot_phil/my-coding-agent-doesnt-decide-when-its-done-a-9-line-script-does-and-it-has-two-holes-2og3",
      "tags": "ai, showdev, buildinpublic, productivity",
      "reactions": 13,
      "comments": 19,
      "reading_time": 5,
      "author": "dot_phil"
    },
    {
      "title": "Free Coffee for Anyone Who Doesn't Ask",
      "description": "At 9 PM on Christmas Eve, Dennis had a window seat, total confidence and no coffee. The confidence...",
      "url": "https://dev.to/shubhradev/free-coffee-for-anyone-who-doesnt-ask-2d1e",
      "tags": "discuss, watercooler, ai",
      "reactions": 52,
      "comments": 12,
      "reading_time": 3,
      "author": "shubhradev"
    },
    {
      "title": "Replying to a comment is much harder now 😖",
      "description": "Previously, replying to a comment was just:   Read the comment Write the reply Press...",
      "url": "https://dev.to/thethirdcup/replying-to-a-comment-is-much-harder-now-pfe",
      "tags": "discuss, ai, llm, agents",
      "reactions": 56,
      "comments": 18,
      "reading_time": 1,
      "author": "effessdev"
    },
    {
      "title": "When Do Multi-Agent Systems Suffer From Communication Overhead and Coordination Failure?",
      "description": "Adding agents is the easiest way to look sophisticated while making your system slower, pricier, and...",
      "url": "https://dev.to/kami_butt_69b922ade8de012/when-do-multi-agent-systems-suffer-from-communication-overhead-and-coordination-failure-dkd",
      "tags": "ai, agents, programming, devops",
      "reactions": 3,
      "comments": 7,
      "reading_time": 3,
      "author": "kami_butt_69b922ade8de012"
    },
    {
      "title": "How I Ended Up Building Splat Labs",
      "description": "I kept seeing people on X building games with their kids using AI. A parent would post something they...",
      "url": "https://dev.to/headzoo/how-i-ended-up-building-splat-labs-41jd",
      "tags": "ai, gamedev, kids, learning",
      "reactions": 3,
      "comments": 0,
      "reading_time": 5,
      "author": "headzoo"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "theanonymousone",
      "descendants": 316,
      "id": 51052051,
      "kids": [
        51053353,
        51058037,
        51053742,
        51055161,
        51053419,
        51052435,
        51054740,
        51053432,
        51052660,
        51053015,
        51055802,
        51053382,
        51053082,
        51057659,
        51055343,
        51052922,
        51055985,
        51055570,
        51055608,
        51053032,
        51054564,
        51053847,
        51052927,
        51054191,
        51057428,
        51053650,
        51054231,
        51056660,
        51053610,
        51052884,
        51053551,
        51054582,
        51054190,
        51054140,
        51053982,
        51055543,
        51057539,
        51052984,
        51057112,
        51057097,
        51054802,
        51053622,
        51054205,
        51052906,
        51057232,
        51053661,
        51056745,
        51053051,
        51056139,
        51053109,
        51052988,
        51053838,
        51054738,
        51054200,
        51052994,
        51057380,
        51053186,
        51053393,
        51052875,
        51053068,
        51056574,
        51055958,
        51052394,
        51057800,
        51057797,
        51057793,
        51052908,
        51052879,
        51052553,
        51052430
      ],
      "score": 926,
      "time": 1798221716,
      "title": "Freenet 1.0",
      "type": "story",
      "url": "https://freenet.org/about/news/freenet-1-0/"
    },
    {
      "by": "floweronthehill",
      "descendants": 514,
      "id": 51053147,
      "kids": [
        51058040,
        51058041,
        51058027,
        51054944,
        51056872,
        51053921,
        51057382,
        51057397,
        51057376,
        51055521,
        51054699,
        51055310,
        51057925,
        51056213,
        51057249,
        51056815,
        51055114,
        51057917,
        51056571,
        51055329,
        51056262,
        51057237,
        51057385,
        51057215,
        51057332,
        51057088,
        51055688,
        51056696,
        51057789,
        51057101,
        51055335,
        51057748,
        51055228,
        51056755,
        51056184,
        51055970,
        51054761,
        51057771,
        51053711,
        51056210,
        51056135,
        51055572,
        51055833,
        51057690,
        51057761,
        51054194,
        51057182,
        51055951,
        51055141,
        51056822,
        51054867,
        51055626,
        51055617,
        51057387,
        51057359,
        51055462,
        51054890,
        51054218,
        51053964,
        51056323,
        51057518,
        51054132,
        51054946,
        51056502,
        51055295,
        51056896,
        51055978,
        51057115,
        51056408,
        51056724,
        51054811,
        51056564,
        51055206,
        51055166,
        51057306,
        51057282,
        51055031,
        51055957,
        51057611,
        51053286,
        51054947,
        51054133,
        51054929,
        51057365,
        51056260,
        51057468,
        51055179,
        51053951,
        51057733,
        51055375,
        51055756,
        51054803,
        51056939,
        51054922,
        51057517,
        51056084,
        51053577,
        51056805,
        51054994,
        51055112,
        51055372,
        51054991,
        51054783,
        51055476,
        51054232,
        51055273,
        51056820,
        51054012,
        51055777,
        51056177,
        51054031,
        51055081,
        51057575,
        51054889,
        51057054,
        51057022,
        51054039,
        51054153,
        51056073,
        51053166,
        51057162,
        51057525,
        51057078,
        51056605,
        51057076,
        51057605,
        51054044,
        51055265,
        51055690,
        51055229,
        51054176,
        51054103,
        51056948,
        51055110,
        51055076,
        51055747,
        51055268,
        51055820,
        51054739,
        51056219,
        51055094,
        51055434,
        51054129,
        51056053,
        51053908,
        51056009,
        51054866,
        51054677,
        51056674,
        51055145,
        51054963,
        51056682,
        51054883,
        51054879,
        51056087,
        51053207,
        51056176,
        51054901,
        51055151,
        51054104,
        51055719,
        51053437,
        51054682,
        51055245,
        51055277,
        51055488,
        51055916,
        51057588,
        51055804,
        51056464,
        51053161,
        51057019,
        51057352,
        51053753,
        51054959,
        51056998,
        51055364,
        51055482,
        51057441,
        51055468,
        51054325,
        51055320,
        51054774,
        51057409,
        51055111,
        51055356,
        51056554,
        51054179,
        51054997,
        51055912,
        51054071,
        51054025,
        51054177,
        51056492,
        51054155,
        51056190,
        51056091,
        51057183,
        51054007,
        51056353,
        51055294,
        51056981,
        51056136,
        51056700,
        51056556,
        51056156,
        51055280,
        51055875,
        51055806,
        51054028,
        51055679,
        51055352,
        51057674,
        51054164,
        51056108,
        51053914,
        51055269,
        51054815,
        51055172,
        51057566,
        51054950,
        51056133,
        51056814
      ],
      "score": 299,
      "text": "Other book threads lean heavily, almost exclusively, towards non-fiction. However I&#x27;m interested in fiction novels hackers are reading. Whether they be ancient classics, 19th century authors, recently published novels, serious literary works or lighthearted fun summer readings. What have you read this year?<p>As for myself, I&#x27;ve finally read A Tale of Two Cities, by Charles Dickens.<p>The Power of the Dog, followed by The Cartel and finally The Border, which all three of them constitute The Cartel series by Don Winslow. It&#x27;s the first thriller&#x2F;crime series I&#x27;ve read in a long time and it made me want to read more of this sort of stories.<p>I attempted James Joyce&#x27;s Ulysses for the third time and at this point I&#x27;m ready to accept that it&#x27;s not for me.<p>The last book I&#x27;ve read this year that I&#x27;d recommend is The Red and the Black by Stendhal. I picked it up somewhat randomly at the bookstore and enjoyed it more than I thought I would.",
      "time": 1798228400,
      "title": "Ask HN: What fiction books have you been reading in 2026?",
      "type": "story"
    },
    {
      "by": "rbanffy",
      "descendants": 31,
      "id": 51055742,
      "kids": [
        51056776,
        51056681,
        51057476,
        51057345,
        51056817,
        51057412,
        51057778,
        51056874
      ],
      "score": 53,
      "time": 1798245554,
      "title": "Thin NbP wires outperform copper in computer chips",
      "type": "story",
      "url": "https://www.asminternational.org/thin-nbp-wires-outperform-copper-in-computer-chips/"
    },
    {
      "by": "czottmann",
      "descendants": 204,
      "id": 51054158,
      "kids": [
        51057684,
        51055465,
        51055479,
        51055158,
        51055883,
        51056356,
        51056827,
        51055898,
        51056025,
        51055709,
        51057900,
        51054862,
        51055086,
        51056010,
        51055439,
        51055223,
        51055261,
        51055538,
        51057880,
        51055371,
        51055103,
        51057744,
        51056608,
        51055369,
        51055044,
        51055136,
        51055344,
        51055287,
        51055361,
        51056112,
        51056268,
        51055667
      ],
      "score": 215,
      "time": 1798234197,
      "title": "End of an Era",
      "type": "story",
      "url": "https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era"
    },
    {
      "by": "ntnsndr",
      "descendants": 118,
      "id": 51050669,
      "kids": [
        51052952,
        51051520,
        51051796,
        51052149,
        51056258,
        51051222,
        51051363,
        51052181,
        51052754,
        51055893,
        51054442,
        51056211,
        51054528,
        51053199,
        51051777,
        51057583,
        51055264,
        51051318,
        51055442,
        51052776,
        51055868,
        51051999,
        51052203,
        51057824,
        51051648,
        51051433,
        51054730
      ],
      "score": 334,
      "time": 1798213794,
      "title": "Inference Cooperative",
      "type": "story",
      "url": "https://docs.inference.coop/"
    },
    {
      "by": "tosh",
      "descendants": 15,
      "id": 51052363,
      "kids": [
        51055840,
        51057301,
        51056925,
        51056126,
        51056677,
        51054968
      ],
      "score": 156,
      "text": "<a href=\"https:&#x2F;&#x2F;www.space.com&#x2F;space-exploration&#x2F;international-space-station&#x2F;astronauts-on-christmas-eve-spacewalk-begin-iss-cooling-system-fix-but-are-thwarted-by-stuck-fluid-line\" rel=\"nofollow\">https:&#x2F;&#x2F;www.space.com&#x2F;space-exploration&#x2F;international-space-...</a>",
      "time": 1798223539,
      "title": "Astronauts conduct Christmas Eve spacewalk to repair ISS",
      "type": "story",
      "url": "https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/"
    },
    {
      "by": "sohkamyung",
      "descendants": 24,
      "id": 51054657,
      "kids": [
        51055819,
        51055926,
        51057608,
        51055309,
        51056308,
        51057344,
        51055243,
        51056845,
        51055558,
        51057558,
        51055187,
        51055137
      ],
      "score": 80,
      "time": 1798238047,
      "title": "150 Years of the Telephone",
      "type": "story",
      "url": "https://spectrum.ieee.org/ieee-150-years-telephone"
    },
    {
      "by": "drozd",
      "descendants": 2,
      "id": 51056331,
      "kids": [
        51057839,
        51057318,
        51057930,
        51056392
      ],
      "score": 30,
      "time": 1798249994,
      "title": "In-browser STM32 bare metal Arduino-like IDE",
      "type": "story",
      "url": "https://www.eevblog.com/forum/microcontrollers/in-browser-stm32-bare-metal-ide/"
    },
    {
      "by": "luyu_wu",
      "descendants": 85,
      "id": 51046184,
      "kids": [
        51058043,
        51057981,
        51053897,
        51054303,
        51057991,
        51055363,
        51051422,
        51054258,
        51050864,
        51056494,
        51054377,
        51057389,
        51056641,
        51055266,
        51056075,
        51046187,
        51055503,
        51054474,
        51053963,
        51057848,
        51054146,
        51055099,
        51054225,
        51055725,
        51054223,
        51054504,
        51054694,
        51054108,
        51053956,
        51046447,
        51054943,
        51057262,
        51055414,
        51054298,
        51054590,
        51054128,
        51054069,
        51054877,
        51057305,
        51053970,
        51054101
      ],
      "score": 154,
      "time": 1798173501,
      "title": "A proposal for a new KDE design system",
      "type": "story",
      "url": "https://thelibre.news/a-proposal-for-a-new-kde-styling-system/"
    },
    {
      "by": "tosh",
      "descendants": 198,
      "id": 51049398,
      "kids": [
        51052270,
        51050003,
        51049722,
        51050794,
        51050178,
        51056348,
        51049724,
        51052230,
        51050518,
        51049858,
        51050151,
        51051106,
        51049609,
        51050898,
        51052775,
        51050520,
        51051517,
        51054378,
        51050822,
        51053243,
        51054143,
        51050002,
        51051223,
        51050468,
        51051848,
        51051762,
        51049949,
        51049891,
        51052200,
        51049847,
        51052177,
        51050040,
        51049637,
        51049802,
        51052947,
        51049702,
        51050640,
        51053044,
        51053825,
        51050189,
        51049934,
        51049788,
        51049818,
        51055869,
        51050259,
        51050310,
        51050166,
        51055397,
        51052926,
        51051382,
        51050677,
        51054748,
        51050793,
        51050021,
        51051455,
        51050502,
        51050556,
        51050284
      ],
      "score": 621,
      "time": 1798205744,
      "title": "The Grug Brained Developer (2022)",
      "type": "story",
      "url": "https://grugbrain.dev/"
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
      "by": "theanonymousone",
      "descendants": 316,
      "id": 51052051,
      "kids": [
        51053353,
        51058037,
        51053742,
        51055161,
        51053419,
        51052435,
        51054740,
        51053432,
        51052660,
        51053015,
        51055802,
        51053382,
        51053082,
        51057659,
        51055343,
        51052922,
        51055985,
        51055570,
        51055608,
        51053032,
        51054564,
        51053847,
        51052927,
        51054191,
        51057428,
        51053650,
        51054231,
        51056660,
        51053610,
        51052884,
        51053551,
        51054582,
        51054190,
        51054140,
        51053982,
        51055543,
        51057539,
        51052984,
        51057112,
        51057097,
        51054802,
        51053622,
        51054205,
        51052906,
        51057232,
        51053661,
        51056745,
        51053051,
        51056139,
        51053109,
        51052988,
        51053838,
        51054738,
        51054200,
        51052994,
        51057380,
        51053186,
        51053393,
        51052875,
        51053068,
        51056574,
        51055958,
        51052394,
        51057800,
        51057797,
        51057793,
        51052908,
        51052879,
        51052553,
        51052430
      ],
      "score": 926,
      "time": 1798221716,
      "title": "Freenet 1.0",
      "type": "story",
      "url": "https://freenet.org/about/news/freenet-1-0/"
    },
    {
      "by": "floweronthehill",
      "descendants": 514,
      "id": 51053147,
      "kids": [
        51058040,
        51058041,
        51058027,
        51054944,
        51056872,
        51053921,
        51057382,
        51057397,
        51057376,
        51055521,
        51054699,
        51055310,
        51057925,
        51056213,
        51057249,
        51056815,
        51055114,
        51057917,
        51056571,
        51055329,
        51056262,
        51057237,
        51057385,
        51057215,
        51057332,
        51057088,
        51055688,
        51056696,
        51057789,
        51057101,
        51055335,
        51057748,
        51055228,
        51056755,
        51056184,
        51055970,
        51054761,
        51057771,
        51053711,
        51056210,
        51056135,
        51055572,
        51055833,
        51057690,
        51057761,
        51054194,
        51057182,
        51055951,
        51055141,
        51056822,
        51054867,
        51055626,
        51055617,
        51057387,
        51057359,
        51055462,
        51054890,
        51054218,
        51053964,
        51056323,
        51057518,
        51054132,
        51054946,
        51056502,
        51055295,
        51056896,
        51055978,
        51057115,
        51056408,
        51056724,
        51054811,
        51056564,
        51055206,
        51055166,
        51057306,
        51057282,
        51055031,
        51055957,
        51057611,
        51053286,
        51054947,
        51054133,
        51054929,
        51057365,
        51056260,
        51057468,
        51055179,
        51053951,
        51057733,
        51055375,
        51055756,
        51054803,
        51056939,
        51054922,
        51057517,
        51056084,
        51053577,
        51056805,
        51054994,
        51055112,
        51055372,
        51054991,
        51054783,
        51055476,
        51054232,
        51055273,
        51056820,
        51054012,
        51055777,
        51056177,
        51054031,
        51055081,
        51057575,
        51054889,
        51057054,
        51057022,
        51054039,
        51054153,
        51056073,
        51053166,
        51057162,
        51057525,
        51057078,
        51056605,
        51057076,
        51057605,
        51054044,
        51055265,
        51055690,
        51055229,
        51054176,
        51054103,
        51056948,
        51055110,
        51055076,
        51055747,
        51055268,
        51055820,
        51054739,
        51056219,
        51055094,
        51055434,
        51054129,
        51056053,
        51053908,
        51056009,
        51054866,
        51054677,
        51056674,
        51055145,
        51054963,
        51056682,
        51054883,
        51054879,
        51056087,
        51053207,
        51056176,
        51054901,
        51055151,
        51054104,
        51055719,
        51053437,
        51054682,
        51055245,
        51055277,
        51055488,
        51055916,
        51057588,
        51055804,
        51056464,
        51053161,
        51057019,
        51057352,
        51053753,
        51054959,
        51056998,
        51055364,
        51055482,
        51057441,
        51055468,
        51054325,
        51055320,
        51054774,
        51057409,
        51055111,
        51055356,
        51056554,
        51054179,
        51054997,
        51055912,
        51054071,
        51054025,
        51054177,
        51056492,
        51054155,
        51056190,
        51056091,
        51057183,
        51054007,
        51056353,
        51055294,
        51056981,
        51056136,
        51056700,
        51056556,
        51056156,
        51055280,
        51055875,
        51055806,
        51054028,
        51055679,
        51055352,
        51057674,
        51054164,
        51056108,
        51053914,
        51055269,
        51054815,
        51055172,
        51057566,
        51054950,
        51056133,
        51056814
      ],
      "score": 299,
      "text": "Other book threads lean heavily, almost exclusively, towards non-fiction. However I&#x27;m interested in fiction novels hackers are reading. Whether they be ancient classics, 19th century authors, recently published novels, serious literary works or lighthearted fun summer readings. What have you read this year?<p>As for myself, I&#x27;ve finally read A Tale of Two Cities, by Charles Dickens.<p>The Power of the Dog, followed by The Cartel and finally The Border, which all three of them constitute The Cartel series by Don Winslow. It&#x27;s the first thriller&#x2F;crime series I&#x27;ve read in a long time and it made me want to read more of this sort of stories.<p>I attempted James Joyce&#x27;s Ulysses for the third time and at this point I&#x27;m ready to accept that it&#x27;s not for me.<p>The last book I&#x27;ve read this year that I&#x27;d recommend is The Red and the Black by Stendhal. I picked it up somewhat randomly at the bookstore and enjoyed it more than I thought I would.",
      "time": 1798228400,
      "title": "Ask HN: What fiction books have you been reading in 2026?",
      "type": "story"
    },
    {
      "by": "rbanffy",
      "descendants": 31,
      "id": 51055742,
      "kids": [
        51056776,
        51056681,
        51057476,
        51057345,
        51056817,
        51057412,
        51057778,
        51056874
      ],
      "score": 53,
      "time": 1798245554,
      "title": "Thin NbP wires outperform copper in computer chips",
      "type": "story",
      "url": "https://www.asminternational.org/thin-nbp-wires-outperform-copper-in-computer-chips/"
    },
    {
      "by": "czottmann",
      "descendants": 204,
      "id": 51054158,
      "kids": [
        51057684,
        51055465,
        51055479,
        51055158,
        51055883,
        51056356,
        51056827,
        51055898,
        51056025,
        51055709,
        51057900,
        51054862,
        51055086,
        51056010,
        51055439,
        51055223,
        51055261,
        51055538,
        51057880,
        51055371,
        51055103,
        51057744,
        51056608,
        51055369,
        51055044,
        51055136,
        51055344,
        51055287,
        51055361,
        51056112,
        51056268,
        51055667
      ],
      "score": 215,
      "time": 1798234197,
      "title": "End of an Era",
      "type": "story",
      "url": "https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era"
    },
    {
      "by": "ntnsndr",
      "descendants": 118,
      "id": 51050669,
      "kids": [
        51052952,
        51051520,
        51051796,
        51052149,
        51056258,
        51051222,
        51051363,
        51052181,
        51052754,
        51055893,
        51054442,
        51056211,
        51054528,
        51053199,
        51051777,
        51057583,
        51055264,
        51051318,
        51055442,
        51052776,
        51055868,
        51051999,
        51052203,
        51057824,
        51051648,
        51051433,
        51054730
      ],
      "score": 334,
      "time": 1798213794,
      "title": "Inference Cooperative",
      "type": "story",
      "url": "https://docs.inference.coop/"
    },
    {
      "by": "tosh",
      "descendants": 15,
      "id": 51052363,
      "kids": [
        51055840,
        51057301,
        51056925,
        51056126,
        51056677,
        51054968
      ],
      "score": 156,
      "text": "<a href=\"https:&#x2F;&#x2F;www.space.com&#x2F;space-exploration&#x2F;international-space-station&#x2F;astronauts-on-christmas-eve-spacewalk-begin-iss-cooling-system-fix-but-are-thwarted-by-stuck-fluid-line\" rel=\"nofollow\">https:&#x2F;&#x2F;www.space.com&#x2F;space-exploration&#x2F;international-space-...</a>",
      "time": 1798223539,
      "title": "Astronauts conduct Christmas Eve spacewalk to repair ISS",
      "type": "story",
      "url": "https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/"
    },
    {
      "by": "sohkamyung",
      "descendants": 24,
      "id": 51054657,
      "kids": [
        51055819,
        51055926,
        51057608,
        51055309,
        51056308,
        51057344,
        51055243,
        51056845,
        51055558,
        51057558,
        51055187,
        51055137
      ],
      "score": 80,
      "time": 1798238047,
      "title": "150 Years of the Telephone",
      "type": "story",
      "url": "https://spectrum.ieee.org/ieee-150-years-telephone"
    },
    {
      "by": "drozd",
      "descendants": 2,
      "id": 51056331,
      "kids": [
        51057839,
        51057318,
        51057930,
        51056392
      ],
      "score": 30,
      "time": 1798249994,
      "title": "In-browser STM32 bare metal Arduino-like IDE",
      "type": "story",
      "url": "https://www.eevblog.com/forum/microcontrollers/in-browser-stm32-bare-metal-ide/"
    },
    {
      "by": "luyu_wu",
      "descendants": 85,
      "id": 51046184,
      "kids": [
        51058043,
        51057981,
        51053897,
        51054303,
        51057991,
        51055363,
        51051422,
        51054258,
        51050864,
        51056494,
        51054377,
        51057389,
        51056641,
        51055266,
        51056075,
        51046187,
        51055503,
        51054474,
        51053963,
        51057848,
        51054146,
        51055099,
        51054225,
        51055725,
        51054223,
        51054504,
        51054694,
        51054108,
        51053956,
        51046447,
        51054943,
        51057262,
        51055414,
        51054298,
        51054590,
        51054128,
        51054069,
        51054877,
        51057305,
        51053970,
        51054101
      ],
      "score": 154,
      "time": 1798173501,
      "title": "A proposal for a new KDE design system",
      "type": "story",
      "url": "https://thelibre.news/a-proposal-for-a-new-kde-styling-system/"
    },
    {
      "by": "tosh",
      "descendants": 198,
      "id": 51049398,
      "kids": [
        51052270,
        51050003,
        51049722,
        51050794,
        51050178,
        51056348,
        51049724,
        51052230,
        51050518,
        51049858,
        51050151,
        51051106,
        51049609,
        51050898,
        51052775,
        51050520,
        51051517,
        51054378,
        51050822,
        51053243,
        51054143,
        51050002,
        51051223,
        51050468,
        51051848,
        51051762,
        51049949,
        51049891,
        51052200,
        51049847,
        51052177,
        51050040,
        51049637,
        51049802,
        51052947,
        51049702,
        51050640,
        51053044,
        51053825,
        51050189,
        51049934,
        51049788,
        51049818,
        51055869,
        51050259,
        51050310,
        51050166,
        51055397,
        51052926,
        51051382,
        51050677,
        51054748,
        51050793,
        51050021,
        51051455,
        51050502,
        51050556,
        51050284
      ],
      "score": 621,
      "time": 1798205744,
      "title": "The Grug Brained Developer (2022)",
      "type": "story",
      "url": "https://grugbrain.dev/"
    },
    {
      "by": "sean_pedersen",
      "descendants": 4,
      "id": 51056627,
      "kids": [
        51057723,
        51057621,
        51057777
      ],
      "score": 15,
      "time": 1798252556,
      "title": "FTLC is a _fast_ C and C++ compiler",
      "type": "story",
      "url": "https://github.com/rysana-os/ftlc"
    },
    {
      "by": "Tomte",
      "descendants": 41,
      "id": 51051998,
      "kids": [
        51058042,
        51055038,
        51055074,
        51055040,
        51056113,
        51054788,
        51055896,
        51056306,
        51054520,
        51056358,
        51057417
      ],
      "score": 111,
      "time": 1798221469,
      "title": "World's largest telescope dome perform its first half-turn",
      "type": "story",
      "url": "https://nautil.us/check-out-the-worlds-largest-telescope-dome-perform-its-first-ever-half-turn-1287912"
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
      "title": "The Grug Brained AI-Developer: An LLM appendix",
      "url": "https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a",
      "score": 36,
      "comments": 13,
      "tags": [
        "ai",
        "programming"
      ],
      "id": "uxh33q"
    },
    {
      "title": "backdoor in upstream anacron since Dec 2025",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/24/12",
      "score": 168,
      "comments": 36,
      "tags": [
        "security"
      ],
      "id": "4fbd1w"
    },
    {
      "title": "My vibe-coded Go WiFi supplicant gets me online",
      "url": "https://michael.stapelberg.ch/posts/2026-12-25-gokrazy-wifi-vibe-supplicant/",
      "score": 27,
      "comments": 5,
      "tags": [
        "go",
        "networking"
      ],
      "id": "bbzmrx"
    },
    {
      "title": "Happy Holidays to you and all of your folks",
      "url": null,
      "score": 207,
      "comments": 14,
      "tags": [
        "ask"
      ],
      "id": "rnxsrv"
    },
    {
      "title": "I Got an E-Ink Keychain Thing",
      "url": "https://abhi.now/blog/an-eink-keychain-thing/",
      "score": 60,
      "comments": 7,
      "tags": [
        "hardware"
      ],
      "id": "tb7z1m"
    },
    {
      "title": "What are you doing this weekend?",
      "url": null,
      "score": 10,
      "comments": 15,
      "tags": [
        "ask",
        "programming"
      ],
      "id": "fny2xq"
    },
    {
      "title": "Freenet 1.0",
      "url": "https://freenet.org/about/news/freenet-1-0/",
      "score": 4,
      "comments": 0,
      "tags": [
        "web"
      ],
      "id": "dxvhd8"
    },
    {
      "title": "New \"Tokamak\" Visual Style Shown For KDE Plasma",
      "url": "https://www.phoronix.com/news/KDE-Tokamak-Design-Style",
      "score": 34,
      "comments": 17,
      "tags": [
        "design",
        "linux"
      ],
      "id": "7vpva4"
    },
    {
      "title": "IRC docs and links",
      "url": "https://ircdocs.horse/",
      "score": 42,
      "comments": 5,
      "tags": [
        "networking"
      ],
      "id": "zkkjzg"
    },
    {
      "title": "Ruby 4.1.0 Released",
      "url": "https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/",
      "score": 17,
      "comments": 2,
      "tags": [
        "ruby"
      ],
      "id": "nzyzma"
    }
  ]
}
```

