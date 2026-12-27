# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-27 06:22:58 UTC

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
      "reactions": 206,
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
      "forks": 37545,
      "added_stars": 1123,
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
      "forks": 5461,
      "added_stars": 371,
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
      "forks": 32456,
      "added_stars": 91,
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
      "forks": 9507,
      "added_stars": 45,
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
      "author": "chartjs",
      "repo": "Chart.js",
      "avatar": "https://github.com/chartjs.png",
      "repo_link": "https://github.com/chartjs/Chart.js",
      "desc": "Simple HTML5 Charts using the <canvas> tag",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12060,
      "added_stars": 60,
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
      "author": "HiveForensics-AI",
      "repo": "knolo-core",
      "avatar": "https://github.com/HiveForensics-AI.png",
      "repo_link": "https://github.com/HiveForensics-AI/knolo-core",
      "desc": "The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 451,
      "added_stars": 1086,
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
      "author": "twbs",
      "repo": "bootstrap",
      "avatar": "https://github.com/twbs.png",
      "repo_link": "https://github.com/twbs/bootstrap",
      "desc": "The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 78571,
      "added_stars": 538,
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
      "forks": 686,
      "added_stars": 1180,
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
      "author": "greensock",
      "repo": "GSAP",
      "avatar": "https://github.com/greensock.png",
      "repo_link": "https://github.com/greensock/GSAP",
      "desc": "GSAP (GreenSock Animation Platform): high-performance JavaScript animation for anything JavaScript can touch. 100% free, including every plugin.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2699,
      "added_stars": 543,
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
      "author": "maboloshi",
      "repo": "github-chinese",
      "avatar": "https://github.com/maboloshi.png",
      "repo_link": "https://github.com/maboloshi/github-chinese",
      "desc": "GitHub 汉化插件，GitHub 中文化界面。 (GitHub Translation To Chinese)",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2309,
      "added_stars": 1083,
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
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1542,
      "added_stars": 1039,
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
      "author": "eslint",
      "repo": "eslint",
      "avatar": "https://github.com/eslint.png",
      "repo_link": "https://github.com/eslint/eslint",
      "desc": "Find and fix problems in your JavaScript code.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5250,
      "added_stars": 122,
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
      "author": "nodejs",
      "repo": "node",
      "avatar": "https://github.com/nodejs.png",
      "repo_link": "https://github.com/nodejs/node",
      "desc": "Node.js JavaScript runtime ✨🐢🚀✨",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37570,
      "added_stars": 293,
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
      "author": "react",
      "repo": "react",
      "avatar": "https://github.com/react.png",
      "repo_link": "https://github.com/react/react",
      "desc": "The library for web and native user interfaces.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 51928,
      "added_stars": 411,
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
      "author": "axios",
      "repo": "axios",
      "avatar": "https://github.com/axios.png",
      "repo_link": "https://github.com/axios/axios",
      "desc": "Promise based HTTP client for the browser and node.js",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12149,
      "added_stars": 169,
      "builtBy": [
        {
          "username": "jasonsaayman",
          "href": "https://github.com/jasonsaayman",
          "avatar": "https://avatars.githubusercontent.com/u/4814473"
        },
        {
          "username": "mzabriskie",
          "href": "https://github.com/mzabriskie",
          "avatar": "https://avatars.githubusercontent.com/u/199035"
        },
        {
          "username": "DigitalBrainJS",
          "href": "https://github.com/DigitalBrainJS",
          "avatar": "https://avatars.githubusercontent.com/u/12586868"
        },
        {
          "username": "nickuraltsev",
          "href": "https://github.com/nickuraltsev",
          "avatar": "https://avatars.githubusercontent.com/u/6316432"
        }
      ]
    },
    {
      "author": "lodash",
      "repo": "lodash",
      "avatar": "https://github.com/lodash.png",
      "repo_link": "https://github.com/lodash/lodash",
      "desc": "A modern JavaScript utility library delivering modularity, performance, & extras.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7271,
      "added_stars": 164,
      "builtBy": [
        {
          "username": "jdalton",
          "href": "https://github.com/jdalton",
          "avatar": "https://avatars.githubusercontent.com/u/4303"
        },
        {
          "username": "jashkenas",
          "href": "https://github.com/jashkenas",
          "avatar": "https://avatars.githubusercontent.com/u/4732"
        },
        {
          "username": "falsyvalues",
          "href": "https://github.com/falsyvalues",
          "avatar": "https://avatars.githubusercontent.com/u/1199350"
        },
        {
          "username": "greenkeeperio-bot",
          "href": "https://github.com/greenkeeperio-bot",
          "avatar": "https://avatars.githubusercontent.com/u/14790466"
        },
        {
          "username": "bnjmnt4n",
          "href": "https://github.com/bnjmnt4n",
          "avatar": "https://avatars.githubusercontent.com/u/813865"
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
      "title": "Did Google Delete a Post Because Of My Comment? That's Kinda Lame, Tho!",
      "description": "Hey everyone 👋,  Today's post is a little different, but it still falls into the category of my...",
      "url": "https://dev.to/wiseai/did-google-delete-a-post-because-of-my-comment-thats-kinda-lame-tho-6nj",
      "tags": "discuss, ai, llm, opensource",
      "reactions": 26,
      "comments": 25,
      "reading_time": 18,
      "author": "wiseai"
    },
    {
      "title": "It Looks Like a Game, But It's an Experiment: Interviewing My Playing Cards",
      "description": "Wishing you all a blessed Christmas! 🎄  I went to the trouble of over-explaining Singularity News...",
      "url": "https://dev.to/thethirdcup/it-looks-like-a-game-but-its-an-experiment-interviewing-my-playing-cards-26ff",
      "tags": "opensource, discuss, gamedev, ai",
      "reactions": 51,
      "comments": 17,
      "reading_time": 1,
      "author": "pengeszikra"
    },
    {
      "title": "Pixels Are Tokens: My AI Tutor Got Every Answer Right, and Sentry Showed It Wasting 67% of Its Tokens",
      "description": "This is a submission for the Sentry Agent Tracing Challenge  A phone photo of one homework page costs...",
      "url": "https://dev.to/pawan003/pixels-are-tokens-my-ai-tutor-got-every-answer-right-and-sentry-showed-it-wasting-67-of-its-g2",
      "tags": "devchallenge, sentrychallenge, ai, python",
      "reactions": 32,
      "comments": 16,
      "reading_time": 10,
      "author": "pawan003"
    },
    {
      "title": "My claims agent would have paid LKR 3 million on claims it should have refused",
      "description": "This is a submission for the Sentry Agent Tracing Challenge           The Summary   Across 34...",
      "url": "https://dev.to/mohamednizzad/my-claims-agent-would-have-paid-lkr-3-million-on-claims-it-should-have-refused-5ak6",
      "tags": "sentrychallenge, devchallenge, ai, python",
      "reactions": 13,
      "comments": 26,
      "reading_time": 18,
      "author": "mohamednizzad"
    },
    {
      "title": "Free Coffee for Anyone Who Doesn't Ask",
      "description": "At 9 PM on Christmas Eve, Dennis had a window seat, total confidence and no coffee. The confidence...",
      "url": "https://dev.to/thethirdcup/free-coffee-for-anyone-who-doesnt-ask-2d1e",
      "tags": "discuss, watercooler, ai",
      "reactions": 59,
      "comments": 28,
      "reading_time": 3,
      "author": "shubhradev"
    },
    {
      "title": "I planted 7 bugs for my QA agent. Did it say INVALID?",
      "description": "My Haiku QA agent gave the right verdict on all 7 planted problems, 6 of them behind a green test run. Then it failed the clean case in 2 of 3 runs, and it…",
      "url": "https://dev.to/shubham399/i-planted-7-bugs-for-my-qa-agent-did-it-say-invalid-4kd4",
      "tags": "ai, agents, testing, claudecode",
      "reactions": 5,
      "comments": 9,
      "reading_time": 8,
      "author": "shubham399"
    },
    {
      "title": "My SEO agent got 23 out of 24 title counts wrong. Sentry revealed it. Code fixed it.",
      "description": "This is a submission for the Sentry Agent Tracing Challenge.  Notes for the...",
      "url": "https://dev.to/dannwaneri/my-seo-agent-got-23-out-of-24-title-counts-wrong-sentry-revealed-it-code-fixed-it-1h27",
      "tags": "devchallenge, sentrychallenge, python, ai",
      "reactions": 30,
      "comments": 53,
      "reading_time": 14,
      "author": "dannwaneri"
    },
    {
      "title": "Work with Purpose",
      "description": "Of all the things I thought I'd see folks vibe code, an OKR tracking app I used to work on wasn't one...",
      "url": "https://dev.to/deeheber/work-with-purpose-54nk",
      "tags": "ai, career, opinion",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "deeheber"
    },
    {
      "title": "No regressions is two zeros: the detection floor your eval gate isn't printing",
      "description": "A 5+5 screen flags a 90% test case only after it has fallen to about 20%. The arithmetic behind an eval gate's blind spot, what to print in the CI message instead, and why erosion needs the run history rather than the gate.",
      "url": "https://dev.to/galagent/no-regressions-is-two-zeros-the-detection-floor-your-eval-gate-isnt-printing-28k2",
      "tags": "ai, llm, testing, devops",
      "reactions": 3,
      "comments": 11,
      "reading_time": 5,
      "author": "galagent"
    },
    {
      "title": "The Permission Was True When My AI Agent Checked. It Wasn't When the Email Landed.",
      "description": "This is a submission for the Sentry Agent Tracing Challenge   Old build. The commit returned 0.884 ms...",
      "url": "https://dev.to/kenielzep97/the-permission-was-true-when-my-ai-agent-checked-it-wasnt-when-the-email-landed-2k6b",
      "tags": "devchallenge, sentrychallenge, ai, python",
      "reactions": 15,
      "comments": 2,
      "reading_time": 10,
      "author": "kenielzep97"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "ksec",
      "descendants": 380,
      "id": 51062875,
      "kids": [
        51063265,
        51064591,
        51070899,
        51066378,
        51063761,
        51063389,
        51063037,
        51063236,
        51063222,
        51064365,
        51064266,
        51063221,
        51064892,
        51068222,
        51065935,
        51063903,
        51069451,
        51063931,
        51065294,
        51068211,
        51064410,
        51068132,
        51065254,
        51066454,
        51065032,
        51064073,
        51065835,
        51064110,
        51064444,
        51063841,
        51063385,
        51070335,
        51064124,
        51064720,
        51070569,
        51065366,
        51063839,
        51063336,
        51063994,
        51065712,
        51065249,
        51068069,
        51067797,
        51069225,
        51068889,
        51064330,
        51064134,
        51065579,
        51065833,
        51066306,
        51064754,
        51065465,
        51063210,
        51063568,
        51069788,
        51063540,
        51070797,
        51064785,
        51069224,
        51065332,
        51064260,
        51063402,
        51068002,
        51067037,
        51065717,
        51063328,
        51066709,
        51063963,
        51063417,
        51063295,
        51063032,
        51068266,
        51069488,
        51069607,
        51065875,
        51063916,
        51062951,
        51066708,
        51064048,
        51068732,
        51063570,
        51070189
      ],
      "score": 931,
      "time": 1798301959,
      "title": "Frontier AI arrives in laptop-sized open models approximately 11 months later",
      "type": "story",
      "url": "https://epoch.ai/data-insights/laptop-open-models-eci-gap"
    },
    {
      "by": "simonpure",
      "descendants": 3,
      "id": 51070257,
      "kids": [
        51070987,
        51070699,
        51070799
      ],
      "score": 39,
      "time": 1798344992,
      "title": "OSAI Defense: AI You Control, Not AI That Controls You",
      "type": "story",
      "url": "https://osaidefense.org/"
    },
    {
      "by": "ndr",
      "descendants": 8,
      "id": 51065904,
      "kids": [
        51070898,
        51070716,
        51070683,
        51070339,
        51070256,
        51070177,
        51070285,
        51070386
      ],
      "score": 163,
      "time": 1798315282,
      "title": "Filling arbitrary shapes with non-overlapping procedural floral patterns",
      "type": "story",
      "url": "https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/"
    },
    {
      "by": "JDDunn9",
      "descendants": 2,
      "id": 51070392,
      "kids": [
        51070722,
        51070707
      ],
      "score": 23,
      "time": 1798346206,
      "title": "WorldFlow – Large-scale Text-to-Video Generation in Representation Space",
      "type": "story",
      "url": "https://tianxingwu.github.io/pages/WorldFlow/"
    },
    {
      "by": "gmays",
      "descendants": 32,
      "id": 51070087,
      "kids": [
        51070521,
        51070929,
        51070729,
        51070668,
        51070784,
        51070711,
        51070909,
        51070653,
        51070648,
        51070553,
        51070238,
        51070864,
        51070660
      ],
      "score": 33,
      "time": 1798343272,
      "title": "Meta-Review Identifies What Works and What Doesn't, to Reduce Crime and Violence",
      "type": "story",
      "url": "https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and"
    },
    {
      "by": "droidjj",
      "descendants": 3,
      "id": 51070142,
      "kids": [
        51070509,
        51070440,
        51070664
      ],
      "score": 33,
      "time": 1798343854,
      "title": "Dither is a programming language for creative coding",
      "type": "story",
      "url": "https://dither-lang.netlify.app/"
    },
    {
      "by": "wewewedxfgdf",
      "descendants": 0,
      "id": 51033495,
      "kids": [
        51033512
      ],
      "score": 15,
      "time": 1798088977,
      "title": "Revisiting Windows NT circa April 1991",
      "type": "story",
      "url": "https://www.pcjs.org/blog/2026/12/21/"
    },
    {
      "by": "thelamer",
      "descendants": 1099,
      "id": 51061881,
      "kids": [
        51062885,
        51070981,
        51062725,
        51065024,
        51063762,
        51066459,
        51063510,
        51063063,
        51063721,
        51064550,
        51064390,
        51067322,
        51063070,
        51070651,
        51062934,
        51062521,
        51064921,
        51064280,
        51066049,
        51064604,
        51062883,
        51062554,
        51062647,
        51069998,
        51063220,
        51068872,
        51064039,
        51067045,
        51066348,
        51068463,
        51064671,
        51070517,
        51070630,
        51069110,
        51069624,
        51069757,
        51068565,
        51062859,
        51065135,
        51062891,
        51069518,
        51063888,
        51065199,
        51062609,
        51070015,
        51063283,
        51066877,
        51067973,
        51069189,
        51063752,
        51069485,
        51063750,
        51063388,
        51069747,
        51063007,
        51066759,
        51063499,
        51070274,
        51062784,
        51062556,
        51063027,
        51069459,
        51069731,
        51066213,
        51067383,
        51069390,
        51066362,
        51069102,
        51063214,
        51068018,
        51065728,
        51067643,
        51065231,
        51068171,
        51070303,
        51062923,
        51065238,
        51066124,
        51065576,
        51064518,
        51065985,
        51063529,
        51069616,
        51065983,
        51064811,
        51070435,
        51065015,
        51063492,
        51066951,
        51070659,
        51067112,
        51066616,
        51065735,
        51063669,
        51068793,
        51064746,
        51064810,
        51065383,
        51065010,
        51068183,
        51064074,
        51067605,
        51062657,
        51069945,
        51066543,
        51066263,
        51063908,
        51063333,
        51064679,
        51065868,
        51067671,
        51066627,
        51067114,
        51064677,
        51066313,
        51064575,
        51064346,
        51064402,
        51062800,
        51064620,
        51070214,
        51063537,
        51064206,
        51064717,
        51064416,
        51063905,
        51064627,
        51062688,
        51063019,
        51064807,
        51064091,
        51065046,
        51064652,
        51068930,
        51063204,
        51066686,
        51063496,
        51065005,
        51064874,
        51064227,
        51062581,
        51070607,
        51065747,
        51065522,
        51064397,
        51065750,
        51065390,
        51064355,
        51067538,
        51064507,
        51066303,
        51065416,
        51064881,
        51064512,
        51063174,
        51063483,
        51062786,
        51062743,
        51063354,
        51065145,
        51064182,
        51066958,
        51063322,
        51065688,
        51068583,
        51063822,
        51063301,
        51062971,
        51065298,
        51066286,
        51063962,
        51063275,
        51067882,
        51064366,
        51063379,
        51064747,
        51062879,
        51064566,
        51064231,
        51063779,
        51067728,
        51065654,
        51063270,
        51066548,
        51067222,
        51066608,
        51063426,
        51067171,
        51064063,
        51063675,
        51063420,
        51063474,
        51064593,
        51062977,
        51064028,
        51063577,
        51065089,
        51063353,
        51065081,
        51065002,
        51065047,
        51063396,
        51062208,
        51063113,
        51070396,
        51068736,
        51064602,
        51070341,
        51062782,
        51069687,
        51067184,
        51069505,
        51070645,
        51065451,
        51066753,
        51069358,
        51062916,
        51069951,
        51062877,
        51065224,
        51065859,
        51062384,
        51067979,
        51068071,
        51062816,
        51063783,
        51067771,
        51067793,
        51070154,
        51063197,
        51068566,
        51063723,
        51064483,
        51064016,
        51064127,
        51062773,
        51063845,
        51069443,
        51066024,
        51062777,
        51068068,
        51062722,
        51063438,
        51069857,
        51065471,
        51062780,
        51063715,
        51065926,
        51067964,
        51065917,
        51065431,
        51066947,
        51064935,
        51063636,
        51067185,
        51063958,
        51063944,
        51069496,
        51066468,
        51070050,
        51063096,
        51066141,
        51063021,
        51063114,
        51065769,
        51063169,
        51065593,
        51066796,
        51063036,
        51064599,
        51064639,
        51069920,
        51066598,
        51066527,
        51068327,
        51062770,
        51069262,
        51064431,
        51066259,
        51066410,
        51069553,
        51063057,
        51065116,
        51063569,
        51069156,
        51062969,
        51063076,
        51065495,
        51068968,
        51069860,
        51064582,
        51063688,
        51064753,
        51068788,
        51066940,
        51068698,
        51064613,
        51064914,
        51066369,
        51066422,
        51062085,
        51063451,
        51068172,
        51068226,
        51064209,
        51062739,
        51062430,
        51063450,
        51067730,
        51069551,
        51062952,
        51067519,
        51067432,
        51064015,
        51070378,
        51067201,
        51067194,
        51064827,
        51066096,
        51066937,
        51066784,
        51066444,
        51067820,
        51066868,
        51065638,
        51065617,
        51065561,
        51065560,
        51065538,
        51066160,
        51065301,
        51064690,
        51065092,
        51065066,
        51063413,
        51064997,
        51064928,
        51064911,
        51064587,
        51064838,
        51064631,
        51064748,
        51064597,
        51064576,
        51064504,
        51063942,
        51063656,
        51063276,
        51063198,
        51062955,
        51063768,
        51062881,
        51062823,
        51062791,
        51062681,
        51062515,
        51065326,
        51067330,
        51065783,
        51063242,
        51064065,
        51069441,
        51065544,
        51065000,
        51064443,
        51063495,
        51067005,
        51063573,
        51070342,
        51068858,
        51068987,
        51069326,
        51069173,
        51069121,
        51068267,
        51062735,
        51069035,
        51069548,
        51070243,
        51068630,
        51062167,
        51062752,
        51065984,
        51068814,
        51065990,
        51063246,
        51066275,
        51064802,
        51062501,
        51062667,
        51068291,
        51065121,
        51064952,
        51065307,
        51062779,
        51070264,
        51068532,
        51064240,
        51063196,
        51062505,
        51062911,
        51062772
      ],
      "score": 1559,
      "text": "We have a serious supply and demand problem in software right now. There are thousands of amazing non &quot;fire and forget slop&quot; projects being released every single day but no one is actually installing and using any of it.<p>Every person that is part of a niche community or used to be the audience is now spending all their time building their own thing for their community of users to also not try because they are all building their own things.<p>All this code needs direction we are drowning in it and no one is acting as any kind of ringleader, many of these agents would be better off giving people a multiple choice list of things they want their tokens going to and letting larger scale orgs define the tasks so we could at least get something of value out on the other side.",
      "time": 1798297846,
      "title": "Tell HN: Everyone is building something and no one is using anything",
      "type": "story"
    },
    {
      "by": "subtlemuffins",
      "descendants": 14,
      "id": 51069573,
      "kids": [
        51069930,
        51070052,
        51069939,
        51069999,
        51070665,
        51070600,
        51070220
      ],
      "score": 40,
      "time": 1798338948,
      "title": "Show HN: An ESP32 Car Gauge",
      "type": "story",
      "url": "https://github.com/zhengnanli/round-gauge"
    },
    {
      "by": "rdmuser",
      "descendants": 45,
      "id": 51066416,
      "kids": [
        51070966,
        51068530,
        51067826,
        51067063,
        51067908,
        51069457,
        51068772,
        51066916,
        51068303,
        51068305,
        51067630,
        51067980,
        51067163,
        51069380,
        51069623,
        51068035,
        51066582,
        51066800,
        51067312
      ],
      "score": 168,
      "time": 1798317860,
      "title": "UK Pirate Radio – Archive of British pirate radio stations",
      "type": "story",
      "url": "https://ukpirateradio.co.uk/"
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
Request error: Request failed with status code 404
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
      "by": "ksec",
      "descendants": 380,
      "id": 51062875,
      "kids": [
        51063265,
        51064591,
        51070899,
        51066378,
        51063761,
        51063389,
        51063037,
        51063236,
        51063222,
        51064365,
        51064266,
        51063221,
        51064892,
        51068222,
        51065935,
        51063903,
        51069451,
        51063931,
        51065294,
        51068211,
        51064410,
        51068132,
        51065254,
        51066454,
        51065032,
        51064073,
        51065835,
        51064110,
        51064444,
        51063841,
        51063385,
        51070335,
        51064124,
        51064720,
        51070569,
        51065366,
        51063839,
        51063336,
        51063994,
        51065712,
        51065249,
        51068069,
        51067797,
        51069225,
        51068889,
        51064330,
        51064134,
        51065579,
        51065833,
        51066306,
        51064754,
        51065465,
        51063210,
        51063568,
        51069788,
        51063540,
        51070797,
        51064785,
        51069224,
        51065332,
        51064260,
        51063402,
        51068002,
        51067037,
        51065717,
        51063328,
        51066709,
        51063963,
        51063417,
        51063295,
        51063032,
        51068266,
        51069488,
        51069607,
        51065875,
        51063916,
        51062951,
        51066708,
        51064048,
        51068732,
        51063570,
        51070189
      ],
      "score": 931,
      "time": 1798301959,
      "title": "Frontier AI arrives in laptop-sized open models approximately 11 months later",
      "type": "story",
      "url": "https://epoch.ai/data-insights/laptop-open-models-eci-gap"
    },
    {
      "by": "simonpure",
      "descendants": 3,
      "id": 51070257,
      "kids": [
        51070987,
        51070699,
        51070799
      ],
      "score": 39,
      "time": 1798344992,
      "title": "OSAI Defense: AI You Control, Not AI That Controls You",
      "type": "story",
      "url": "https://osaidefense.org/"
    },
    {
      "by": "ndr",
      "descendants": 8,
      "id": 51065904,
      "kids": [
        51070898,
        51070716,
        51070683,
        51070339,
        51070256,
        51070177,
        51070285,
        51070386
      ],
      "score": 163,
      "time": 1798315282,
      "title": "Filling arbitrary shapes with non-overlapping procedural floral patterns",
      "type": "story",
      "url": "https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/"
    },
    {
      "by": "JDDunn9",
      "descendants": 2,
      "id": 51070392,
      "kids": [
        51070722,
        51070707
      ],
      "score": 23,
      "time": 1798346206,
      "title": "WorldFlow – Large-scale Text-to-Video Generation in Representation Space",
      "type": "story",
      "url": "https://tianxingwu.github.io/pages/WorldFlow/"
    },
    {
      "by": "gmays",
      "descendants": 32,
      "id": 51070087,
      "kids": [
        51070521,
        51070929,
        51070729,
        51070668,
        51070784,
        51070711,
        51070909,
        51070653,
        51070648,
        51070553,
        51070238,
        51070864,
        51070660
      ],
      "score": 33,
      "time": 1798343272,
      "title": "Meta-Review Identifies What Works and What Doesn't, to Reduce Crime and Violence",
      "type": "story",
      "url": "https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and"
    },
    {
      "by": "droidjj",
      "descendants": 3,
      "id": 51070142,
      "kids": [
        51070509,
        51070440,
        51070664
      ],
      "score": 33,
      "time": 1798343854,
      "title": "Dither is a programming language for creative coding",
      "type": "story",
      "url": "https://dither-lang.netlify.app/"
    },
    {
      "by": "wewewedxfgdf",
      "descendants": 0,
      "id": 51033495,
      "kids": [
        51033512
      ],
      "score": 15,
      "time": 1798088977,
      "title": "Revisiting Windows NT circa April 1991",
      "type": "story",
      "url": "https://www.pcjs.org/blog/2026/12/21/"
    },
    {
      "by": "thelamer",
      "descendants": 1099,
      "id": 51061881,
      "kids": [
        51062885,
        51070981,
        51062725,
        51065024,
        51063762,
        51066459,
        51063510,
        51063063,
        51063721,
        51064550,
        51064390,
        51067322,
        51063070,
        51070651,
        51062934,
        51062521,
        51064921,
        51064280,
        51066049,
        51064604,
        51062883,
        51062554,
        51062647,
        51069998,
        51063220,
        51068872,
        51064039,
        51067045,
        51066348,
        51068463,
        51064671,
        51070517,
        51070630,
        51069110,
        51069624,
        51069757,
        51068565,
        51062859,
        51065135,
        51062891,
        51069518,
        51063888,
        51065199,
        51062609,
        51070015,
        51063283,
        51066877,
        51067973,
        51069189,
        51063752,
        51069485,
        51063750,
        51063388,
        51069747,
        51063007,
        51066759,
        51063499,
        51070274,
        51062784,
        51062556,
        51063027,
        51069459,
        51069731,
        51066213,
        51067383,
        51069390,
        51066362,
        51069102,
        51063214,
        51068018,
        51065728,
        51067643,
        51065231,
        51068171,
        51070303,
        51062923,
        51065238,
        51066124,
        51065576,
        51064518,
        51065985,
        51063529,
        51069616,
        51065983,
        51064811,
        51070435,
        51065015,
        51063492,
        51066951,
        51070659,
        51067112,
        51066616,
        51065735,
        51063669,
        51068793,
        51064746,
        51064810,
        51065383,
        51065010,
        51068183,
        51064074,
        51067605,
        51062657,
        51069945,
        51066543,
        51066263,
        51063908,
        51063333,
        51064679,
        51065868,
        51067671,
        51066627,
        51067114,
        51064677,
        51066313,
        51064575,
        51064346,
        51064402,
        51062800,
        51064620,
        51070214,
        51063537,
        51064206,
        51064717,
        51064416,
        51063905,
        51064627,
        51062688,
        51063019,
        51064807,
        51064091,
        51065046,
        51064652,
        51068930,
        51063204,
        51066686,
        51063496,
        51065005,
        51064874,
        51064227,
        51062581,
        51070607,
        51065747,
        51065522,
        51064397,
        51065750,
        51065390,
        51064355,
        51067538,
        51064507,
        51066303,
        51065416,
        51064881,
        51064512,
        51063174,
        51063483,
        51062786,
        51062743,
        51063354,
        51065145,
        51064182,
        51066958,
        51063322,
        51065688,
        51068583,
        51063822,
        51063301,
        51062971,
        51065298,
        51066286,
        51063962,
        51063275,
        51067882,
        51064366,
        51063379,
        51064747,
        51062879,
        51064566,
        51064231,
        51063779,
        51067728,
        51065654,
        51063270,
        51066548,
        51067222,
        51066608,
        51063426,
        51067171,
        51064063,
        51063675,
        51063420,
        51063474,
        51064593,
        51062977,
        51064028,
        51063577,
        51065089,
        51063353,
        51065081,
        51065002,
        51065047,
        51063396,
        51062208,
        51063113,
        51070396,
        51068736,
        51064602,
        51070341,
        51062782,
        51069687,
        51067184,
        51069505,
        51070645,
        51065451,
        51066753,
        51069358,
        51062916,
        51069951,
        51062877,
        51065224,
        51065859,
        51062384,
        51067979,
        51068071,
        51062816,
        51063783,
        51067771,
        51067793,
        51070154,
        51063197,
        51068566,
        51063723,
        51064483,
        51064016,
        51064127,
        51062773,
        51063845,
        51069443,
        51066024,
        51062777,
        51068068,
        51062722,
        51063438,
        51069857,
        51065471,
        51062780,
        51063715,
        51065926,
        51067964,
        51065917,
        51065431,
        51066947,
        51064935,
        51063636,
        51067185,
        51063958,
        51063944,
        51069496,
        51066468,
        51070050,
        51063096,
        51066141,
        51063021,
        51063114,
        51065769,
        51063169,
        51065593,
        51066796,
        51063036,
        51064599,
        51064639,
        51069920,
        51066598,
        51066527,
        51068327,
        51062770,
        51069262,
        51064431,
        51066259,
        51066410,
        51069553,
        51063057,
        51065116,
        51063569,
        51069156,
        51062969,
        51063076,
        51065495,
        51068968,
        51069860,
        51064582,
        51063688,
        51064753,
        51068788,
        51066940,
        51068698,
        51064613,
        51064914,
        51066369,
        51066422,
        51062085,
        51063451,
        51068172,
        51068226,
        51064209,
        51062739,
        51062430,
        51063450,
        51067730,
        51069551,
        51062952,
        51067519,
        51067432,
        51064015,
        51070378,
        51067201,
        51067194,
        51064827,
        51066096,
        51066937,
        51066784,
        51066444,
        51067820,
        51066868,
        51065638,
        51065617,
        51065561,
        51065560,
        51065538,
        51066160,
        51065301,
        51064690,
        51065092,
        51065066,
        51063413,
        51064997,
        51064928,
        51064911,
        51064587,
        51064838,
        51064631,
        51064748,
        51064597,
        51064576,
        51064504,
        51063942,
        51063656,
        51063276,
        51063198,
        51062955,
        51063768,
        51062881,
        51062823,
        51062791,
        51062681,
        51062515,
        51065326,
        51067330,
        51065783,
        51063242,
        51064065,
        51069441,
        51065544,
        51065000,
        51064443,
        51063495,
        51067005,
        51063573,
        51070342,
        51068858,
        51068987,
        51069326,
        51069173,
        51069121,
        51068267,
        51062735,
        51069035,
        51069548,
        51070243,
        51068630,
        51062167,
        51062752,
        51065984,
        51068814,
        51065990,
        51063246,
        51066275,
        51064802,
        51062501,
        51062667,
        51068291,
        51065121,
        51064952,
        51065307,
        51062779,
        51070264,
        51068532,
        51064240,
        51063196,
        51062505,
        51062911,
        51062772
      ],
      "score": 1559,
      "text": "We have a serious supply and demand problem in software right now. There are thousands of amazing non &quot;fire and forget slop&quot; projects being released every single day but no one is actually installing and using any of it.<p>Every person that is part of a niche community or used to be the audience is now spending all their time building their own thing for their community of users to also not try because they are all building their own things.<p>All this code needs direction we are drowning in it and no one is acting as any kind of ringleader, many of these agents would be better off giving people a multiple choice list of things they want their tokens going to and letting larger scale orgs define the tasks so we could at least get something of value out on the other side.",
      "time": 1798297846,
      "title": "Tell HN: Everyone is building something and no one is using anything",
      "type": "story"
    },
    {
      "by": "subtlemuffins",
      "descendants": 14,
      "id": 51069573,
      "kids": [
        51069930,
        51070052,
        51069939,
        51069999,
        51070665,
        51070600,
        51070220
      ],
      "score": 40,
      "time": 1798338948,
      "title": "Show HN: An ESP32 Car Gauge",
      "type": "story",
      "url": "https://github.com/zhengnanli/round-gauge"
    },
    {
      "by": "rdmuser",
      "descendants": 45,
      "id": 51066416,
      "kids": [
        51070966,
        51068530,
        51067826,
        51067063,
        51067908,
        51069457,
        51068772,
        51066916,
        51068303,
        51068305,
        51067630,
        51067980,
        51067163,
        51069380,
        51069623,
        51068035,
        51066582,
        51066800,
        51067312
      ],
      "score": 168,
      "time": 1798317860,
      "title": "UK Pirate Radio – Archive of British pirate radio stations",
      "type": "story",
      "url": "https://ukpirateradio.co.uk/"
    },
    {
      "by": "geox",
      "descendants": 72,
      "id": 51055663,
      "kids": [
        51065333,
        51065235,
        51070201,
        51066718,
        51068564,
        51065286,
        51064562,
        51065923,
        51070150,
        51070072,
        51065398,
        51066271,
        51065836,
        51065565,
        51067311
      ],
      "score": 297,
      "time": 1798245097,
      "title": "Pill designed to remove radioactive metals well tolerated in first human trial",
      "type": "story",
      "url": "https://www.michiganmedicine.org/health-lab/pill-designed-remove-radioactive-metals-well-tolerated-first-human-trial"
    },
    {
      "by": "gg2574",
      "descendants": 1,
      "id": 51070233,
      "kids": [
        51070901,
        51070902,
        51070803,
        51070661,
        51070234
      ],
      "score": 14,
      "time": 1798344708,
      "title": "Parrot – Find tests that pass without testing anything",
      "type": "story",
      "url": "https://github.com/ghassan-gaidi/parrot"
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
      "title": "Filling Arbitrary Shapes with Non-Overlapping Procedural Floral Patterns",
      "url": "https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/",
      "score": 50,
      "comments": 4,
      "tags": [
        "art"
      ],
      "id": "siyepb"
    },
    {
      "title": "Publishing Git repos with a static site generator",
      "url": "https://alexwlchan.net/2026/static-git/",
      "score": 59,
      "comments": 10,
      "tags": [
        "vcs"
      ],
      "id": "12fja2"
    },
    {
      "title": "Glibc cbrt is not monotonic",
      "url": "https://nick-black.com/dankwiki/index.php/Glibc_cbrt_is_not_monotonic",
      "score": 28,
      "comments": 8,
      "tags": [
        "linux",
        "math"
      ],
      "id": "h30ad1"
    },
    {
      "title": "Moonotype, a font that runs Lua",
      "url": "https://moonotype.jross.dev/",
      "score": 40,
      "comments": 4,
      "tags": [
        "lua"
      ],
      "id": "ggkpun"
    },
    {
      "title": "My blog does not have DNSSEC any more (or, a case study in how not to handle configuration changes)",
      "url": "https://www.ralfj.de/blog/2026/12/22/dnssec.html",
      "score": 18,
      "comments": 4,
      "tags": [
        "networking"
      ],
      "id": "oirdib"
    },
    {
      "title": "News/Merry Christmas 2026! NEVER SEEN",
      "url": "https://hiddenpalace.org/News/Merry_Christmas_2026!_NEVER_SEEN",
      "score": 4,
      "comments": 3,
      "tags": [
        "games",
        "retrocomputing"
      ],
      "id": "x9vmwz"
    },
    {
      "title": "Freenet 1.0",
      "url": "https://freenet.org/about/news/freenet-1-0/",
      "score": 35,
      "comments": 9,
      "tags": [
        "web"
      ],
      "id": "dxvhd8"
    },
    {
      "title": "Static site hosting, only slightly overengineered",
      "url": "https://overengineer.dev/blog/2026/12/26/static-site-hosting/",
      "score": 17,
      "comments": 8,
      "tags": [
        "web"
      ],
      "id": "npbk6t"
    },
    {
      "title": "How BART works",
      "url": "https://gaissmai.github.io/bart/",
      "score": 12,
      "comments": 2,
      "tags": [
        "go",
        "performance"
      ],
      "id": "b4uvul"
    },
    {
      "title": "A protocol for malleable software",
      "url": "https://stevekrouse.com/fabric",
      "score": 6,
      "comments": 0,
      "tags": [
        "programming"
      ],
      "id": "qfjprq"
    }
  ]
}
```

