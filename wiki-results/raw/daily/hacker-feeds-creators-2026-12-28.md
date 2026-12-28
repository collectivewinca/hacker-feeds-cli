# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-28 06:33:25 UTC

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
      "reactions": 208,
      "comments": 46,
      "reading_time": 1,
      "author": "ben"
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
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 67,
      "comments": 115,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 258,
      "comments": 129,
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
      "title": "Auditing encrypted VPC traffic with VPC Flow Logs encryption_details and jq",
      "description": "Control-plane checks - like auditing Private Google Access settings, firewall rules, or Cloud NAT...",
      "url": "https://dev.to/googlecloud/auditing-encrypted-vpc-traffic-with-vpc-flow-logs-encryptiondetails-and-jq-5flm",
      "tags": "googlecloud, networking, security, observability",
      "reactions": 10,
      "comments": 4,
      "reading_time": 7,
      "author": "zachs"
    },
    {
      "title": "Before Blaming a Docker Sandbox Policy, Count the Requests That Arrived",
      "description": "The client reported that it could not reach the receipt service. The service's counter stayed at one....",
      "url": "https://dev.to/gde/before-blaming-a-docker-sandbox-policy-count-the-requests-that-arrived-1n62",
      "tags": "containers, docker, devops, testing",
      "reactions": 23,
      "comments": 19,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Co-Researching Chemo Neuropathy for My Family with Gemini and Antigravity",
      "description": "Using AI swarms and physics simulation to find practical chemo-care choices    Before my family...",
      "url": "https://dev.to/gde/co-researching-chemo-neuropathy-for-my-family-with-gemini-and-antigravity-24o6",
      "tags": "ai, gemini, antigravity, science",
      "reactions": 16,
      "comments": 9,
      "reading_time": 78,
      "author": "tanaike"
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
      "author": "HiveForensics-AI",
      "repo": "knolo-core",
      "avatar": "https://github.com/HiveForensics-AI.png",
      "repo_link": "https://github.com/HiveForensics-AI/knolo-core",
      "desc": "The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 473,
      "added_stars": 765,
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
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37571,
      "added_stars": 1218,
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
      "forks": 5466,
      "added_stars": 390,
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
      "forks": 32463,
      "added_stars": 105,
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
      "forks": 9508,
      "added_stars": 52,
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
      "author": "twbs",
      "repo": "bootstrap",
      "avatar": "https://github.com/twbs.png",
      "repo_link": "https://github.com/twbs/bootstrap",
      "desc": "The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 78571,
      "added_stars": 540,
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
      "author": "chartjs",
      "repo": "Chart.js",
      "avatar": "https://github.com/chartjs.png",
      "repo_link": "https://github.com/chartjs/Chart.js",
      "desc": "Simple HTML5 Charts using the <canvas> tag",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12070,
      "added_stars": 71,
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
      "author": "greensock",
      "repo": "GSAP",
      "avatar": "https://github.com/greensock.png",
      "repo_link": "https://github.com/greensock/GSAP",
      "desc": "GSAP (GreenSock Animation Platform): high-performance JavaScript animation for anything JavaScript can touch. 100% free, including every plugin.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2709,
      "added_stars": 566,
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
      "author": "google-gemini",
      "repo": "demolab",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/demolab",
      "desc": "Skills, prompts, and scripts used to build and reproduce Gemini model demos",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 705,
      "added_stars": 3060,
      "builtBy": [
        {
          "username": "philschmid",
          "href": "https://github.com/philschmid",
          "avatar": "https://avatars.githubusercontent.com/u/32632186"
        },
        {
          "username": "genevieve-h",
          "href": "https://github.com/genevieve-h",
          "avatar": "https://avatars.githubusercontent.com/u/352363009"
        },
        {
          "username": "bebechien",
          "href": "https://github.com/bebechien",
          "avatar": "https://avatars.githubusercontent.com/u/19182598"
        },
        {
          "username": "ASCCJR",
          "href": "https://github.com/ASCCJR",
          "avatar": "https://avatars.githubusercontent.com/u/191003133"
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
      "forks": 692,
      "added_stars": 873,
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
      "author": "playcanvas",
      "repo": "engine",
      "avatar": "https://github.com/playcanvas.png",
      "repo_link": "https://github.com/playcanvas/engine",
      "desc": "Open-source web graphics engine built on WebGPU and WebGL2",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2123,
      "added_stars": 87,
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
      "author": "vercel",
      "repo": "next.js",
      "avatar": "https://github.com/vercel.png",
      "repo_link": "https://github.com/vercel/next.js",
      "desc": "The React Framework",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 32184,
      "added_stars": 291,
      "builtBy": [
        {
          "username": "ijjk",
          "href": "https://github.com/ijjk",
          "avatar": "https://avatars.githubusercontent.com/u/22380829"
        },
        {
          "username": "timneutkens",
          "href": "https://github.com/timneutkens",
          "avatar": "https://avatars.githubusercontent.com/u/6324199"
        },
        {
          "username": "sokra",
          "href": "https://github.com/sokra",
          "avatar": "https://avatars.githubusercontent.com/u/1365881"
        },
        {
          "username": "vercel-release-bot",
          "href": "https://github.com/vercel-release-bot",
          "avatar": "https://avatars.githubusercontent.com/u/88769842"
        },
        {
          "username": "huozhi",
          "href": "https://github.com/huozhi",
          "avatar": "https://avatars.githubusercontent.com/u/4800338"
        }
      ]
    },
    {
      "author": "eslint",
      "repo": "eslint",
      "avatar": "https://github.com/eslint.png",
      "repo_link": "https://github.com/eslint/eslint",
      "desc": "Find and fix problems in your JavaScript code.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5250,
      "added_stars": 129,
      "builtBy": [
        {
          "username": "nzakas",
          "href": "https://github.com/nzakas",
          "avatar": "https://avatars.githubusercontent.com/u/38546"
        },
        {
          "username": "mdjermanovic",
          "href": "https://github.com/mdjermanovic",
          "avatar": "https://avatars.githubusercontent.com/u/44349756"
        },
        {
          "username": "ilyavolodin",
          "href": "https://github.com/ilyavolodin",
          "avatar": "https://avatars.githubusercontent.com/u/1380062"
        },
        {
          "username": "not-an-aardvark",
          "href": "https://github.com/not-an-aardvark",
          "avatar": "https://avatars.githubusercontent.com/u/11638619"
        },
        {
          "username": "mysticatea",
          "href": "https://github.com/mysticatea",
          "avatar": "https://avatars.githubusercontent.com/u/1937871"
        }
      ]
    },
    {
      "author": "fastify",
      "repo": "fastify",
      "avatar": "https://github.com/fastify.png",
      "repo_link": "https://github.com/fastify/fastify",
      "desc": "Fast and low overhead web framework, for Node.js",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3132,
      "added_stars": 65,
      "builtBy": [
        {
          "username": "mcollina",
          "href": "https://github.com/mcollina",
          "avatar": "https://avatars.githubusercontent.com/u/52195"
        },
        {
          "username": "delvedor",
          "href": "https://github.com/delvedor",
          "avatar": "https://avatars.githubusercontent.com/u/4865608"
        },
        {
          "username": "Eomm",
          "href": "https://github.com/Eomm",
          "avatar": "https://avatars.githubusercontent.com/u/11404065"
        },
        {
          "username": "Fdawgs",
          "href": "https://github.com/Fdawgs",
          "avatar": "https://avatars.githubusercontent.com/u/43814140"
        }
      ]
    },
    {
      "author": "react",
      "repo": "react",
      "avatar": "https://github.com/react.png",
      "repo_link": "https://github.com/react/react",
      "desc": "The library for web and native user interfaces.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 51927,
      "added_stars": 438,
      "builtBy": [
        {
          "username": "sebmarkbage",
          "href": "https://github.com/sebmarkbage",
          "avatar": "https://avatars.githubusercontent.com/u/63648"
        },
        {
          "username": "zpao",
          "href": "https://github.com/zpao",
          "avatar": "https://avatars.githubusercontent.com/u/8445"
        },
        {
          "username": "gaearon",
          "href": "https://github.com/gaearon",
          "avatar": "https://avatars.githubusercontent.com/u/810438"
        },
        {
          "username": "acdlite",
          "href": "https://github.com/acdlite",
          "avatar": "https://avatars.githubusercontent.com/u/3624098"
        },
        {
          "username": "sophiebits",
          "href": "https://github.com/sophiebits",
          "avatar": "https://avatars.githubusercontent.com/u/6820"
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
      "forks": 2311,
      "added_stars": 1107,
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
      "title": "Over 400 comments fixed my AI audit record",
      "description": "Six months after an AI system makes a decision, someone will ask you to explain it. It might be a...",
      "url": "https://dev.to/startupcafe/over-400-comments-fixed-my-ai-audit-record-2en7",
      "tags": "ai, discuss, security, startup",
      "reactions": 37,
      "comments": 23,
      "reading_time": 6,
      "author": "ndcodes"
    },
    {
      "title": "My AI Wrote a Tutorial. I Trashed It and Started Over.",
      "description": "A while back, I made an embedded C tutorial with AI. It came together fast, and on a first skim it...",
      "url": "https://dev.to/embedded/my-ai-wrote-a-tutorial-i-trashed-it-and-started-over-4i48",
      "tags": "ai, tutorial, discuss, opensource",
      "reactions": 60,
      "comments": 65,
      "reading_time": 3,
      "author": "effessdev"
    },
    {
      "title": "The law died on schedule: results of the preregistered transfer test",
      "description": "TL;DR — Yesterday I published the preregistration of a transfer test: does the position of a rulebook...",
      "url": "https://dev.to/inkandchoice/the-law-died-on-schedule-results-of-the-preregistered-transfer-test-2601",
      "tags": "ai, agents, llm, science",
      "reactions": 1,
      "comments": 89,
      "reading_time": 16,
      "author": "inkandchoice"
    },
    {
      "title": "My agent made a query 141x faster. Then it described a query plan that never existed.",
      "description": "This is a submission for the Sentry Agent Tracing Challenge  My database agent took a query from...",
      "url": "https://dev.to/chintanonweb/my-agent-made-a-query-141x-faster-then-it-described-a-query-plan-that-never-existed-1c79",
      "tags": "sentrychallenge, devchallenge, ai, sqlite",
      "reactions": 11,
      "comments": 40,
      "reading_time": 13,
      "author": "chintanonweb"
    },
    {
      "title": "One $120 approval, two refunds. Tracing the retry in Sentry",
      "description": "This is a submission for the Sentry Agent Tracing Challenge           What I Built   The first...",
      "url": "https://dev.to/gde/one-120-approval-two-refunds-tracing-the-retry-in-sentry-e4e",
      "tags": "devchallenge, sentrychallenge, typescript, ai",
      "reactions": 6,
      "comments": 7,
      "reading_time": 6,
      "author": "raju_dandigam"
    },
    {
      "title": "Did Google Delete a Post Because Of My Comment? That's Kinda Lame, Tho!",
      "description": "Hey everyone 👋,  Today's post is a little different, but it still falls into the category of my...",
      "url": "https://dev.to/wiseai/did-google-delete-a-post-because-of-my-comment-thats-kinda-lame-tho-6nj",
      "tags": "discuss, ai, llm, opensource",
      "reactions": 35,
      "comments": 37,
      "reading_time": 18,
      "author": "wiseai"
    },
    {
      "title": "My refund agent timed out twice. Would you show a “Try again” button?",
      "description": "I started my career building front ends. I’ve been testing an AI refund agent, and the part I’d like...",
      "url": "https://dev.to/raju_dandigam/my-refund-agent-timed-out-twice-would-you-show-a-try-again-button-554b",
      "tags": "codenewbiestory, codenewbie, ai, beginners",
      "reactions": 4,
      "comments": 0,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "I planted 7 bugs for my QA agent. Did it say INVALID?",
      "description": "My Haiku QA agent gave the right verdict on all 7 planted problems, 6 of them behind a green test run. Then it failed the clean case in 2 of 3 runs, and it…",
      "url": "https://dev.to/shubham399/i-planted-7-bugs-for-my-qa-agent-did-it-say-invalid-4kd4",
      "tags": "ai, agents, testing, claudecode",
      "reactions": 19,
      "comments": 100,
      "reading_time": 8,
      "author": "shubham399"
    },
    {
      "title": "Does a $120 approval cover $119.99? Testing a HazelJS refund agent",
      "description": "If I approve a full refund of $120 and the customer gets $119.99, did the agent follow my...",
      "url": "https://dev.to/gde/does-a-120-approval-cover-11999-testing-a-hazeljs-refund-agent-odb",
      "tags": "hazeljs, typescript, testing, ai",
      "reactions": 7,
      "comments": 4,
      "reading_time": 5,
      "author": "raju_dandigam"
    },
    {
      "title": "The dose ladder answers: nothing moves — the texture account is dead at its chosen position",
      "description": "Yesterday the follow-up froze in public — byte-identical materials, twenty-seven numbered amendments...",
      "url": "https://dev.to/inkandchoice/the-dose-ladder-answers-nothing-moves-the-texture-account-is-dead-at-its-chosen-position-14c4",
      "tags": "ai, llm, science, preregistration",
      "reactions": 0,
      "comments": 21,
      "reading_time": 10,
      "author": "inkandchoice"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "pavel_lishin",
      "descendants": 29,
      "id": 51081074,
      "kids": [
        51081662,
        51082677,
        51081880,
        51082765,
        51082004,
        51082771,
        51081990,
        51082547,
        51082617,
        51081887,
        51081653,
        51082714,
        51082084,
        51082545,
        51082157,
        51082311,
        51082266,
        51082105,
        51082569,
        51081947,
        51082197
      ],
      "score": 158,
      "time": 1798426746,
      "title": "Writing Leads to Thinking",
      "type": "story",
      "url": "https://www.historians.org/perspectives-article/how-writing-leads-to-thinking-february-2010/"
    },
    {
      "by": "cwaffles",
      "descendants": 194,
      "id": 51080048,
      "kids": [
        51080388,
        51082111,
        51080135,
        51080725,
        51082582,
        51080484,
        51082123,
        51082185,
        51082291,
        51082425,
        51080328,
        51080480,
        51081542,
        51080251,
        51080267,
        51080982,
        51080620,
        51081916,
        51080498,
        51082297,
        51080897,
        51080529,
        51082687,
        51082616,
        51080602,
        51082420,
        51081643,
        51082075,
        51080313,
        51081882,
        51082177,
        51080784,
        51081612,
        51081739,
        51081505,
        51080721,
        51080248,
        51081767,
        51080951,
        51081078,
        51081989,
        51080304
      ],
      "score": 360,
      "time": 1798419404,
      "title": "M4 Max on Linux: up to 2.8× the battery life",
      "type": "story",
      "url": "https://axxzywastaken.github.io/aurora-feed/"
    },
    {
      "by": "ircompute",
      "descendants": 2,
      "id": 51081476,
      "kids": [
        51082508,
        51082099,
        51082141
      ],
      "score": 46,
      "time": 1798429535,
      "title": "University of Arizona Systems Down After Cybersecurity Incident",
      "type": "story",
      "url": "https://it.arizona.edu/incident"
    },
    {
      "by": "joshstrange",
      "descendants": 582,
      "id": 51074546,
      "kids": [
        51076087,
        51078685,
        51077183,
        51076027,
        51074660,
        51076155,
        51076629,
        51078834,
        51076701,
        51076829,
        51081515,
        51078780,
        51077569,
        51079427,
        51080958,
        51077258,
        51079460,
        51078602,
        51076831,
        51080160,
        51079782,
        51079063,
        51077051,
        51076134,
        51078640,
        51078628,
        51077371,
        51081638,
        51079195,
        51077277,
        51079854,
        51077216,
        51076022,
        51077128,
        51076530,
        51078692,
        51082709,
        51082270,
        51077514,
        51079859,
        51079817,
        51076072,
        51082040,
        51076115,
        51075949,
        51078458,
        51082022,
        51080801,
        51076850,
        51079210,
        51080470,
        51080527,
        51077553,
        51076235,
        51077594,
        51077340,
        51076459,
        51079814,
        51077147,
        51078958,
        51076248,
        51077019,
        51081073,
        51079607,
        51079807,
        51078661,
        51080628,
        51075721,
        51080483,
        51081261,
        51081690,
        51079236,
        51077821,
        51077360,
        51077418,
        51080015,
        51079705,
        51080993,
        51075798,
        51076696,
        51076297
      ],
      "score": 1320,
      "time": 1798383758,
      "title": "Pulling up the ladder, locking down the future",
      "type": "story",
      "url": "https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/"
    },
    {
      "by": "stefan_",
      "descendants": 230,
      "id": 51080837,
      "kids": [
        51081269,
        51081410,
        51081369,
        51082789,
        51081252,
        51081565,
        51081263,
        51081133,
        51081483,
        51081716,
        51082767,
        51081667,
        51082722,
        51081799,
        51082571,
        51081091,
        51081285,
        51082042,
        51081016,
        51082190,
        51081642,
        51081257,
        51081300,
        51081072,
        51082076,
        51081498,
        51081283,
        51082389,
        51082065,
        51081070,
        51081926,
        51082445,
        51081649,
        51081186,
        51082274,
        51082088,
        51082455,
        51081983,
        51082358,
        51081696,
        51082151,
        51081318,
        51081548,
        51081319,
        51081170,
        51082338,
        51081425,
        51082096,
        51082037,
        51081853,
        51082003,
        51081674,
        51082584,
        51081352,
        51081168
      ],
      "score": 838,
      "time": 1798425135,
      "title": "Anthropic engineer confirms putting a trojan in Claude Desktop",
      "type": "story",
      "url": "https://twitter.com/addyosmani/status/2137276318526148657"
    },
    {
      "by": "geerlingguy",
      "descendants": 47,
      "id": 51079983,
      "kids": [
        51081481,
        51080541,
        51080648,
        51080374,
        51081817,
        51081147,
        51081337,
        51081684,
        51081065,
        51080420,
        51082567,
        51080460,
        51081764,
        51080866,
        51080317,
        51080418,
        51080895
      ],
      "score": 118,
      "time": 1798418803,
      "title": "Ansible Galaxy down over 24 hours, no ETA for recovery",
      "type": "story",
      "url": "https://status.ansible.community"
    },
    {
      "by": "cookiengineer",
      "descendants": 162,
      "id": 51080177,
      "kids": [
        51082785,
        51082426,
        51082719,
        51082517,
        51082711,
        51082536,
        51082245,
        51082723,
        51082653,
        51082585,
        51082679,
        51082739,
        51082680,
        51082349,
        51082781,
        51082685,
        51082329,
        51082638,
        51082580,
        51082614,
        51082192,
        51082715,
        51082488,
        51082348,
        51080454,
        51080702,
        51082391,
        51080606,
        51082577,
        51082596,
        51082343,
        51080504,
        51082560,
        51082146,
        51082484,
        51082500,
        51082533,
        51082223,
        51082535,
        51082154,
        51082244,
        51082471,
        51082388,
        51080717,
        51082482,
        51082319,
        51082252,
        51080641,
        51080651,
        51082507,
        51082277,
        51082460,
        51082307,
        51082512,
        51082326,
        51081523,
        51082434,
        51082626,
        51082493,
        51082466,
        51080773,
        51082749,
        51080701,
        51081312,
        51082248,
        51080537,
        51080680,
        51080494,
        51082497,
        51080380,
        51080571,
        51081295,
        51082453,
        51080623,
        51081995,
        51082707,
        51080941,
        51081655,
        51082160,
        51080438,
        51080587,
        51080526,
        51080610,
        51080553,
        51082430,
        51080244,
        51080505,
        51080369,
        51080440,
        51080616,
        51080570,
        51080574,
        51080640,
        51080890,
        51080686,
        51080367,
        51080495,
        51080642,
        51080344,
        51080468,
        51080301,
        51080791,
        51080557,
        51080779,
        51080604,
        51080493,
        51080296,
        51080295,
        51080479,
        51080973,
        51080637,
        51080474,
        51082407,
        51080672,
        51080263,
        51082489,
        51080371,
        51080563,
        51080577,
        51080332,
        51080832,
        51080507,
        51082193,
        51080699,
        51080336,
        51080903,
        51080485,
        51080310,
        51080592,
        51081075,
        51080928,
        51080515,
        51080324,
        51082656,
        51082676,
        51082446,
        51082410,
        51082330,
        51082205,
        51082442,
        51080819,
        51080678,
        51080635,
        51080673,
        51080503,
        51080654,
        51080605,
        51080318,
        51080308,
        51081220,
        51082296,
        51080455,
        51080489,
        51081208,
        51080311
      ],
      "score": 75,
      "text": "I&#x27;ve started working on my Commander Keen FPS puzzle quake like platformer remake, and it&#x27;s tons of fun to work on!<p>Still early stage, lots of bugs included, but that&#x27;s what we&#x27;re building things like this for, right?<p>Video: <a href=\"https:&#x2F;&#x2F;www.youtube.com&#x2F;watch?v=cS_yhG3PGwI\" rel=\"nofollow\">https:&#x2F;&#x2F;www.youtube.com&#x2F;watch?v=cS_yhG3PGwI</a><p>PS: Also, belated Merry Christmas everyone!",
      "time": 1798420496,
      "title": "Ask HN: What are you building in your Christmas holidays?",
      "type": "story"
    },
    {
      "by": "andsoitis",
      "descendants": 56,
      "id": 51079804,
      "kids": [
        51081080,
        51082294,
        51080692,
        51082233,
        51082200,
        51081462,
        51081564,
        51081063,
        51080580,
        51081362,
        51082106,
        51080722,
        51082649,
        51081540,
        51081691,
        51082203,
        51081895,
        51080974,
        51080799,
        51080793
      ],
      "score": 92,
      "time": 1798417176,
      "title": "AI in 2050: Three obsessions and a utopia",
      "type": "story",
      "url": "https://royalsociety.org/opinions/2026/12/ai-in-2050-three-obsessions-and-a-utopia/"
    },
    {
      "by": "kakedadaba",
      "descendants": 33,
      "id": 51080492,
      "kids": [
        51081754,
        51081771,
        51082700,
        51081459,
        51081039,
        51081058
      ],
      "score": 70,
      "time": 1798422556,
      "title": "Researchers use RH lean formalization to leap frog Qwens's math abilities",
      "type": "story",
      "url": "https://arxiv.org/abs/2612.32252"
    },
    {
      "by": "matthewmatthew",
      "descendants": 95,
      "id": 51075712,
      "kids": [
        51077144,
        51077113,
        51076317,
        51078625,
        51076909,
        51076204,
        51076138,
        51080726,
        51076177,
        51079209,
        51079879,
        51077237,
        51077610,
        51079166,
        51078060,
        51082469,
        51078735,
        51076751,
        51076892,
        51077977,
        51076427,
        51078889,
        51078896,
        51076763,
        51078113,
        51082550,
        51078588,
        51077015,
        51077405,
        51077501,
        51078832,
        51076733,
        51078016,
        51077639,
        51076149,
        51078389,
        51076713,
        51076922,
        51082049,
        51078595,
        51076699,
        51078213,
        51077337,
        51076795,
        51077254,
        51077342,
        51076667,
        51076832,
        51076103
      ],
      "score": 534,
      "time": 1798390260,
      "title": "JSON Huang: an algorithm for parsing JSON on GPUs",
      "type": "story",
      "url": "http://chunkofcoal.com/posts/gpu-json/"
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
      "by": "pavel_lishin",
      "descendants": 29,
      "id": 51081074,
      "kids": [
        51081662,
        51082677,
        51081880,
        51082765,
        51082004,
        51082771,
        51081990,
        51082547,
        51082617,
        51081887,
        51081653,
        51082714,
        51082084,
        51082545,
        51082157,
        51082311,
        51082266,
        51082105,
        51082569,
        51081947,
        51082197
      ],
      "score": 158,
      "time": 1798426746,
      "title": "Writing Leads to Thinking",
      "type": "story",
      "url": "https://www.historians.org/perspectives-article/how-writing-leads-to-thinking-february-2010/"
    },
    {
      "by": "cwaffles",
      "descendants": 194,
      "id": 51080048,
      "kids": [
        51080388,
        51082111,
        51080135,
        51080725,
        51082582,
        51080484,
        51082123,
        51082185,
        51082291,
        51082425,
        51080328,
        51080480,
        51081542,
        51080251,
        51080267,
        51080982,
        51080620,
        51081916,
        51080498,
        51082297,
        51080897,
        51080529,
        51082687,
        51082616,
        51080602,
        51082420,
        51081643,
        51082075,
        51080313,
        51081882,
        51082177,
        51080784,
        51081612,
        51081739,
        51081505,
        51080721,
        51080248,
        51081767,
        51080951,
        51081078,
        51081989,
        51080304
      ],
      "score": 360,
      "time": 1798419404,
      "title": "M4 Max on Linux: up to 2.8× the battery life",
      "type": "story",
      "url": "https://axxzywastaken.github.io/aurora-feed/"
    },
    {
      "by": "ircompute",
      "descendants": 2,
      "id": 51081476,
      "kids": [
        51082508,
        51082099,
        51082141
      ],
      "score": 46,
      "time": 1798429535,
      "title": "University of Arizona Systems Down After Cybersecurity Incident",
      "type": "story",
      "url": "https://it.arizona.edu/incident"
    },
    {
      "by": "joshstrange",
      "descendants": 582,
      "id": 51074546,
      "kids": [
        51076087,
        51078685,
        51077183,
        51076027,
        51074660,
        51076155,
        51076629,
        51078834,
        51076701,
        51076829,
        51081515,
        51078780,
        51077569,
        51079427,
        51080958,
        51077258,
        51079460,
        51078602,
        51076831,
        51080160,
        51079782,
        51079063,
        51077051,
        51076134,
        51078640,
        51078628,
        51077371,
        51081638,
        51079195,
        51077277,
        51079854,
        51077216,
        51076022,
        51077128,
        51076530,
        51078692,
        51082709,
        51082270,
        51077514,
        51079859,
        51079817,
        51076072,
        51082040,
        51076115,
        51075949,
        51078458,
        51082022,
        51080801,
        51076850,
        51079210,
        51080470,
        51080527,
        51077553,
        51076235,
        51077594,
        51077340,
        51076459,
        51079814,
        51077147,
        51078958,
        51076248,
        51077019,
        51081073,
        51079607,
        51079807,
        51078661,
        51080628,
        51075721,
        51080483,
        51081261,
        51081690,
        51079236,
        51077821,
        51077360,
        51077418,
        51080015,
        51079705,
        51080993,
        51075798,
        51076696,
        51076297
      ],
      "score": 1320,
      "time": 1798383758,
      "title": "Pulling up the ladder, locking down the future",
      "type": "story",
      "url": "https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/"
    },
    {
      "by": "stefan_",
      "descendants": 230,
      "id": 51080837,
      "kids": [
        51081269,
        51081410,
        51081369,
        51082789,
        51081252,
        51081565,
        51081263,
        51081133,
        51081483,
        51081716,
        51082767,
        51081667,
        51082722,
        51081799,
        51082571,
        51081091,
        51081285,
        51082042,
        51081016,
        51082190,
        51081642,
        51081257,
        51081300,
        51081072,
        51082076,
        51081498,
        51081283,
        51082389,
        51082065,
        51081070,
        51081926,
        51082445,
        51081649,
        51081186,
        51082274,
        51082088,
        51082455,
        51081983,
        51082358,
        51081696,
        51082151,
        51081318,
        51081548,
        51081319,
        51081170,
        51082338,
        51081425,
        51082096,
        51082037,
        51081853,
        51082003,
        51081674,
        51082584,
        51081352,
        51081168
      ],
      "score": 838,
      "time": 1798425135,
      "title": "Anthropic engineer confirms putting a trojan in Claude Desktop",
      "type": "story",
      "url": "https://twitter.com/addyosmani/status/2137276318526148657"
    },
    {
      "by": "geerlingguy",
      "descendants": 47,
      "id": 51079983,
      "kids": [
        51081481,
        51080541,
        51080648,
        51080374,
        51081817,
        51081147,
        51081337,
        51081684,
        51081065,
        51080420,
        51082567,
        51080460,
        51081764,
        51080866,
        51080317,
        51080418,
        51080895
      ],
      "score": 118,
      "time": 1798418803,
      "title": "Ansible Galaxy down over 24 hours, no ETA for recovery",
      "type": "story",
      "url": "https://status.ansible.community"
    },
    {
      "by": "cookiengineer",
      "descendants": 162,
      "id": 51080177,
      "kids": [
        51082785,
        51082426,
        51082719,
        51082517,
        51082711,
        51082536,
        51082245,
        51082723,
        51082653,
        51082585,
        51082679,
        51082739,
        51082680,
        51082349,
        51082781,
        51082685,
        51082329,
        51082638,
        51082580,
        51082614,
        51082192,
        51082715,
        51082488,
        51082348,
        51080454,
        51080702,
        51082391,
        51080606,
        51082577,
        51082596,
        51082343,
        51080504,
        51082560,
        51082146,
        51082484,
        51082500,
        51082533,
        51082223,
        51082535,
        51082154,
        51082244,
        51082471,
        51082388,
        51080717,
        51082482,
        51082319,
        51082252,
        51080641,
        51080651,
        51082507,
        51082277,
        51082460,
        51082307,
        51082512,
        51082326,
        51081523,
        51082434,
        51082626,
        51082493,
        51082466,
        51080773,
        51082749,
        51080701,
        51081312,
        51082248,
        51080537,
        51080680,
        51080494,
        51082497,
        51080380,
        51080571,
        51081295,
        51082453,
        51080623,
        51081995,
        51082707,
        51080941,
        51081655,
        51082160,
        51080438,
        51080587,
        51080526,
        51080610,
        51080553,
        51082430,
        51080244,
        51080505,
        51080369,
        51080440,
        51080616,
        51080570,
        51080574,
        51080640,
        51080890,
        51080686,
        51080367,
        51080495,
        51080642,
        51080344,
        51080468,
        51080301,
        51080791,
        51080557,
        51080779,
        51080604,
        51080493,
        51080296,
        51080295,
        51080479,
        51080973,
        51080637,
        51080474,
        51082407,
        51080672,
        51080263,
        51082489,
        51080371,
        51080563,
        51080577,
        51080332,
        51080832,
        51080507,
        51082193,
        51080699,
        51080336,
        51080903,
        51080485,
        51080310,
        51080592,
        51081075,
        51080928,
        51080515,
        51080324,
        51082656,
        51082676,
        51082446,
        51082410,
        51082330,
        51082205,
        51082442,
        51080819,
        51080678,
        51080635,
        51080673,
        51080503,
        51080654,
        51080605,
        51080318,
        51080308,
        51081220,
        51082296,
        51080455,
        51080489,
        51081208,
        51080311
      ],
      "score": 75,
      "text": "I&#x27;ve started working on my Commander Keen FPS puzzle quake like platformer remake, and it&#x27;s tons of fun to work on!<p>Still early stage, lots of bugs included, but that&#x27;s what we&#x27;re building things like this for, right?<p>Video: <a href=\"https:&#x2F;&#x2F;www.youtube.com&#x2F;watch?v=cS_yhG3PGwI\" rel=\"nofollow\">https:&#x2F;&#x2F;www.youtube.com&#x2F;watch?v=cS_yhG3PGwI</a><p>PS: Also, belated Merry Christmas everyone!",
      "time": 1798420496,
      "title": "Ask HN: What are you building in your Christmas holidays?",
      "type": "story"
    },
    {
      "by": "andsoitis",
      "descendants": 56,
      "id": 51079804,
      "kids": [
        51081080,
        51082294,
        51080692,
        51082233,
        51082200,
        51081462,
        51081564,
        51081063,
        51080580,
        51081362,
        51082106,
        51080722,
        51082649,
        51081540,
        51081691,
        51082203,
        51081895,
        51080974,
        51080799,
        51080793
      ],
      "score": 92,
      "time": 1798417176,
      "title": "AI in 2050: Three obsessions and a utopia",
      "type": "story",
      "url": "https://royalsociety.org/opinions/2026/12/ai-in-2050-three-obsessions-and-a-utopia/"
    },
    {
      "by": "kakedadaba",
      "descendants": 33,
      "id": 51080492,
      "kids": [
        51081754,
        51081771,
        51082700,
        51081459,
        51081039,
        51081058
      ],
      "score": 70,
      "time": 1798422556,
      "title": "Researchers use RH lean formalization to leap frog Qwens's math abilities",
      "type": "story",
      "url": "https://arxiv.org/abs/2612.32252"
    },
    {
      "by": "matthewmatthew",
      "descendants": 95,
      "id": 51075712,
      "kids": [
        51077144,
        51077113,
        51076317,
        51078625,
        51076909,
        51076204,
        51076138,
        51080726,
        51076177,
        51079209,
        51079879,
        51077237,
        51077610,
        51079166,
        51078060,
        51082469,
        51078735,
        51076751,
        51076892,
        51077977,
        51076427,
        51078889,
        51078896,
        51076763,
        51078113,
        51082550,
        51078588,
        51077015,
        51077405,
        51077501,
        51078832,
        51076733,
        51078016,
        51077639,
        51076149,
        51078389,
        51076713,
        51076922,
        51082049,
        51078595,
        51076699,
        51078213,
        51077337,
        51076795,
        51077254,
        51077342,
        51076667,
        51076832,
        51076103
      ],
      "score": 534,
      "time": 1798390260,
      "title": "JSON Huang: an algorithm for parsing JSON on GPUs",
      "type": "story",
      "url": "http://chunkofcoal.com/posts/gpu-json/"
    },
    {
      "by": "mindracer",
      "descendants": 1,
      "id": 51081936,
      "kids": [
        51082424
      ],
      "score": 23,
      "time": 1798432766,
      "title": "FM Radio Cartridge for Game Boy",
      "type": "story",
      "url": "https://epbarger.github.io/electronics/2026/08/25/game-boy-fm-radio-cartridge.html"
    },
    {
      "by": "Curiositry",
      "descendants": 43,
      "id": 51080118,
      "kids": [
        51081581,
        51081669,
        51081131,
        51082400,
        51081615,
        51081454,
        51082239,
        51082668,
        51082468,
        51081555,
        51081264,
        51081304,
        51082368,
        51082611,
        51082136,
        51081127,
        51081466,
        51082474,
        51081270,
        51081457,
        51081637,
        51081037,
        51081997,
        51081945,
        51080254,
        51081031,
        51080787
      ],
      "score": 98,
      "time": 1798420081,
      "title": "Why people don't use RSS readers",
      "type": "story",
      "url": "https://dynomight.net/feed-readers/"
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
      "title": "\"Goodbye, World!\" A funeral for coding",
      "url": "https://shkspr.mobi/blog/2026/12/goodbye-world-a-funeral-for-coding/",
      "score": 41,
      "comments": 41,
      "tags": [
        "programming"
      ],
      "id": "ztcmo5"
    },
    {
      "title": "Windows 3.1 source code leaked",
      "url": "https://www.osnews.com/story/147188/windows-3-1-source-code-leaked/",
      "score": 36,
      "comments": 4,
      "tags": [
        "historical",
        "retrocomputing",
        "windows"
      ],
      "id": "yjn8p0"
    },
    {
      "title": "Dither Programming Language",
      "url": "https://dither-lang.netlify.app/",
      "score": 21,
      "comments": 2,
      "tags": [
        "art",
        "plt"
      ],
      "id": "8skmvv"
    },
    {
      "title": "Asahi Linux Progress Report: Linux 7.4",
      "url": "https://asahilinux.org/2026/12/progress-report-7-4/",
      "score": 84,
      "comments": 1,
      "tags": [
        "linux",
        "mac"
      ],
      "id": "ms8hdi"
    },
    {
      "title": "JSON Huang: an algorithm for parsing JSON on GPUs. Maps, monoids, and prefix scans",
      "url": "https://chunkofcoal.com/posts/gpu-json/",
      "score": 18,
      "comments": 1,
      "tags": [
        "graphics",
        "rust"
      ],
      "id": "jrqr4r"
    },
    {
      "title": "ARMing Java: digging into an obscure hardware JVM",
      "url": "https://fractalfir.github.io/generated_html/jazelle.html",
      "score": 23,
      "comments": 2,
      "tags": [
        "hardware",
        "java"
      ],
      "id": "vbndef"
    },
    {
      "title": "conflagrate.software",
      "url": "https://conflagrate.software",
      "score": 27,
      "comments": 21,
      "tags": [
        "culture"
      ],
      "id": "v3eafa"
    },
    {
      "title": "New Collision Attacks on SHA-512",
      "url": "https://eprint.iacr.org/2026/3595",
      "score": 21,
      "comments": 5,
      "tags": [
        "cryptography"
      ],
      "id": "qt3qth"
    },
    {
      "title": "40C3: Model Citizens Streaming",
      "url": "https://streaming.media.ccc.de/40c3",
      "score": 24,
      "comments": 7,
      "tags": [
        "event",
        "video"
      ],
      "id": "rmqlk0"
    },
    {
      "title": "30 years on Linux, and where I'm going from there",
      "url": "https://chronicles.mad-scientist.club/tales/xxx/",
      "score": 3,
      "comments": 1,
      "tags": [
        "linux",
        "netbsd"
      ],
      "id": "fuaovk"
    }
  ]
}
```

