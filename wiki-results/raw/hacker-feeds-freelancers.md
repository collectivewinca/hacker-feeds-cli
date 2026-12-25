# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-25 06:25:45 UTC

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
      "forks": 1519,
      "added_stars": 2416,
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
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37492,
      "added_stars": 1090,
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
      "author": "nodejs",
      "repo": "node",
      "avatar": "https://github.com/nodejs.png",
      "repo_link": "https://github.com/nodejs/node",
      "desc": "Node.js JavaScript runtime ✨🐢🚀✨",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37557,
      "added_stars": 287,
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
      "author": "HiveForensics-AI",
      "repo": "knolo-core",
      "avatar": "https://github.com/HiveForensics-AI.png",
      "repo_link": "https://github.com/HiveForensics-AI/knolo-core",
      "desc": "The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 410,
      "added_stars": 1198,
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
      "author": "mui",
      "repo": "material-ui",
      "avatar": "https://github.com/mui.png",
      "repo_link": "https://github.com/mui/material-ui",
      "desc": "Material UI: Comprehensive React component library that implements Google's Material Design. Free forever.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 32457,
      "added_stars": 92,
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
      "forks": 9497,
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
      "author": "sveltejs",
      "repo": "svelte",
      "avatar": "https://github.com/sveltejs.png",
      "repo_link": "https://github.com/sveltejs/svelte",
      "desc": "web development for the rest of us",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5450,
      "added_stars": 351,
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
      "author": "maboloshi",
      "repo": "github-chinese",
      "avatar": "https://github.com/maboloshi.png",
      "repo_link": "https://github.com/maboloshi/github-chinese",
      "desc": "GitHub 汉化插件，GitHub 中文化界面。 (GitHub Translation To Chinese)",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2301,
      "added_stars": 1076,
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
      "author": "chartjs",
      "repo": "Chart.js",
      "avatar": "https://github.com/chartjs.png",
      "repo_link": "https://github.com/chartjs/Chart.js",
      "desc": "Simple HTML5 Charts using the <canvas> tag",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12037,
      "added_stars": 59,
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
      "forks": 2682,
      "added_stars": 540,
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
      "author": "Javis603",
      "repo": "token-monitor",
      "avatar": "https://github.com/Javis603.png",
      "repo_link": "https://github.com/Javis603/token-monitor",
      "desc": "Local-first desktop app with multi-device sync. Track token usage, costs, limits, and sessions across 59+ AI coding tools — Claude Code, Codex, Cursor, OpenCode, Antigravity, OpenClaw, and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 477,
      "added_stars": 412,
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
      "author": "fastify",
      "repo": "fastify",
      "avatar": "https://github.com/fastify.png",
      "repo_link": "https://github.com/fastify/fastify",
      "desc": "Fast and low overhead web framework, for Node.js",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3121,
      "added_stars": 67,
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
      "author": "InukaAsith",
      "repo": "TwinDesk",
      "avatar": "https://github.com/InukaAsith.png",
      "repo_link": "https://github.com/InukaAsith/TwinDesk",
      "desc": "All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 671,
      "added_stars": 1095,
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
      "author": "twbs",
      "repo": "bootstrap",
      "avatar": "https://github.com/twbs.png",
      "repo_link": "https://github.com/twbs/bootstrap",
      "desc": "The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 78580,
      "added_stars": 529,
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
      "author": "dnshe",
      "repo": "DNSHE-FreeDomains",
      "avatar": "https://github.com/dnshe.png",
      "repo_link": "https://github.com/dnshe/DNSHE-FreeDomains",
      "desc": "🌐 DNSHE — Free subdomains for developers, with Anycast DNS, a REST API, and free renewal within 180 days before expiry. Available suffixes: us.ci, cc.cd, de5.net, ccwu.cc.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 609,
      "added_stars": 1171,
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
      "author": "juliangarnier",
      "repo": "anime",
      "avatar": "https://github.com/juliangarnier.png",
      "repo_link": "https://github.com/juliangarnier/anime",
      "desc": "JavaScript animation engine",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5218,
      "added_stars": 451,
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
      "by": "jorispeeters",
      "descendants": 467,
      "id": 51027595,
      "kids": [
        51042896,
        51046681,
        51044216,
        51042473,
        51043054,
        51042588,
        51041000,
        51043163,
        51046460,
        51042985,
        51041761,
        51043685,
        51041114,
        51041720,
        51042171,
        51042061,
        51040953,
        51042266,
        51041693,
        51042372,
        51042132,
        51044144,
        51042723,
        51046348,
        51043959,
        51045449,
        51042189,
        51042843,
        51045240,
        51041583,
        51045829,
        51042745,
        51042529,
        51044758,
        51044996,
        51043136,
        51043842,
        51045025,
        51041020,
        51042096,
        51044515,
        51044822,
        51042870,
        51044694,
        51041496,
        51041803,
        51044792,
        51041495,
        51041532,
        51041574,
        51041572,
        51046099,
        51042052,
        51046561,
        51046207,
        51045290,
        51041241,
        51042365,
        51041703,
        51044221,
        51043503,
        51042161,
        51041892,
        51041292
      ],
      "score": 1347,
      "time": 1798053465,
      "title": "Open-source AI backers are organizing for a Washington fight",
      "type": "story",
      "url": "https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight"
    },
    {
      "by": "nithinbekal",
      "descendants": 18,
      "id": 51045612,
      "kids": [
        51046181,
        51046411,
        51046495,
        51046016,
        51046098,
        51046523,
        51046102
      ],
      "score": 94,
      "time": 1798167534,
      "title": "What's New in Ruby 4.1",
      "type": "story",
      "url": "https://nithinbekal.com/posts/ruby-4-1/"
    },
    {
      "by": "abalashov",
      "descendants": 130,
      "id": 50991550,
      "kids": [
        51043672,
        51044375,
        51045029,
        51044320,
        51045851,
        51042928,
        51046474,
        51042819,
        51046416,
        51042103,
        51041820,
        51046357,
        51045603,
        51044449,
        51046541,
        51044997,
        51045221,
        51041792,
        51042043,
        51043003,
        51043495,
        51044182,
        51042498,
        51043898,
        51044426,
        51041663,
        51044728,
        51044094,
        51042615,
        51043214,
        51045815,
        51042090,
        51044560,
        51045051,
        51042349,
        51045255,
        51046024,
        51045708,
        51045684,
        51008128,
        50991565,
        51042210,
        51042836,
        51046307,
        51043108,
        51041716,
        50991860,
        51042499,
        51045347,
        51042810,
        51044277,
        51044032,
        51042153,
        51041928
      ],
      "score": 908,
      "text": "Author here. This is a tidied-up GiST of a comment thread on another article: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50990354\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50990354</a><p>I apologise for the appearance of self-promotion. I chose a GiST rather than to link back to a company or personal blog to avoid the appearance of advancing one&#x27;s &quot;brand&quot;. I&#x27;m just trying to get the word out for folks who have heard of open models but haven&#x27;t taken the leap, and, with the Anthropic news of late, it seemed a good a time as any for this write-up.<p>Suggestions for improvements or clarifications welcome and encouraged.",
      "time": 1797865191,
      "title": "Getting Started with Open Models",
      "type": "story",
      "url": "https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0"
    },
    {
      "by": "pr337h4m",
      "descendants": 17,
      "id": 51046440,
      "kids": [
        51046652,
        51046688,
        51046643,
        51046618,
        51046673,
        51046606,
        51046630,
        51046698,
        51046641,
        51046581,
        51046636,
        51046694,
        51046631,
        51046642
      ],
      "score": 87,
      "time": 1798176878,
      "title": "Opus had silently removed full protein sequences from our mutation SFT data",
      "type": "story",
      "url": "https://twitter.com/wufang40615703/status/2136311263143874671"
    },
    {
      "by": "amlweems",
      "descendants": 123,
      "id": 51041924,
      "kids": [
        51043078,
        51046458,
        51043551,
        51044874,
        51043686,
        51044407,
        51046076,
        51043283,
        51044088,
        51043093,
        51044284,
        51042960,
        51043640,
        51043555,
        51046010,
        51046179,
        51045445,
        51043983,
        51044424,
        51046223,
        51044964,
        51042676,
        51045147,
        51043437
      ],
      "score": 457,
      "time": 1798141685,
      "title": "Backdoor in upstream anacron since Dec 2025",
      "type": "story",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/24/12"
    },
    {
      "by": "deepspace",
      "descendants": 34,
      "id": 51045551,
      "kids": [
        51045964,
        51045918,
        51045552,
        51046354,
        51045972,
        51045988,
        51045738,
        51046519,
        51045819
      ],
      "score": 67,
      "time": 1798166967,
      "title": "Zerotier Data Security Incident",
      "type": "story",
      "url": "https://status.zerotier.com/posts/details/PEAUZTB"
    },
    {
      "by": "tech234a",
      "descendants": 71,
      "id": 51043148,
      "kids": [
        51046278,
        51044037,
        51044223,
        51044784,
        51044415,
        51045584,
        51044302,
        51044986,
        51044301
      ],
      "score": 238,
      "time": 1798148551,
      "title": "A full 0-click AirDrop chain from a TLS bug",
      "type": "story",
      "url": "https://calif.io/research/airdrop"
    },
    {
      "by": "Bluestein",
      "descendants": 361,
      "id": 51039205,
      "kids": [
        51043404,
        51039762,
        51039960,
        51039969,
        51040753,
        51045369,
        51046086,
        51045834,
        51039861,
        51046444,
        51039525,
        51046371,
        51039487,
        51045756,
        51040537,
        51046527,
        51044607,
        51039806,
        51045789,
        51040339,
        51045656,
        51043745,
        51045396,
        51046286,
        51045487,
        51046180,
        51046469,
        51043496,
        51046402,
        51045826,
        51040685,
        51040352,
        51046404,
        51039497,
        51042597,
        51040501,
        51045594,
        51040748,
        51045794,
        51045592,
        51045967,
        51045443,
        51046177,
        51046358,
        51042977,
        51039809,
        51039654,
        51039512,
        51045745,
        51040927,
        51041398,
        51042848,
        51043663,
        51040835,
        51040824,
        51041232,
        51045760,
        51046293,
        51046103,
        51043485,
        51044617,
        51040719,
        51039957,
        51046236,
        51046499,
        51045488,
        51046324,
        51039760,
        51045482,
        51040508,
        51045410,
        51043831,
        51043581,
        51041046,
        51039304,
        51043623,
        51043766,
        51045633,
        51045529,
        51040096,
        51042541,
        51044954,
        51044173,
        51041492,
        51040842,
        51045450,
        51039708,
        51043671,
        51040990,
        51039772,
        51041374,
        51045523,
        51043327,
        51045691,
        51044919,
        51043279,
        51045287,
        51042168,
        51040651,
        51039671,
        51043466,
        51045277,
        51043048,
        51045491,
        51039828,
        51042783,
        51043698,
        51042449,
        51041632,
        51039675,
        51040079,
        51039580,
        51044974,
        51041561,
        51043732,
        51040657,
        51039649,
        51040818,
        51039464,
        51041136,
        51040197,
        51040387,
        51040852,
        51039915,
        51039918,
        51039916,
        51042242,
        51043537,
        51040821,
        51040347,
        51040552,
        51040345,
        51040030,
        51040026,
        51040190,
        51041299,
        51039481,
        51039938,
        51041711,
        51043772,
        51040739,
        51041163,
        51041160,
        51040493,
        51040828,
        51040624,
        51041570,
        51039711,
        51044791,
        51040186,
        51045771,
        51039713,
        51042461,
        51041774,
        51044305,
        51044270,
        51044258,
        51043249,
        51040663,
        51039932,
        51040701,
        51040804,
        51042401,
        51045892,
        51039968,
        51041043,
        51040839,
        51040883,
        51040522,
        51040674,
        51043621,
        51039636,
        51043797,
        51046136,
        51040323,
        51040643,
        51043765,
        51039565,
        51040691,
        51039457,
        51043997
      ],
      "score": 1160,
      "text": "<p><pre><code>  Virtual UM66T -- melody ROM dump (reconstruction)\n  Source: Ken Shirriff, &#x27;Reverse-engineering a tiny 1980s chip that plays Christmas tunes&#x27;\n  Word = 6 bits: 4-bit pitch code + 2-bit duration (00=8th, 01=quarter, 10=half)\n\n  w00: 000100  START&#x2F;loop code             \n  w01: 011100  E5  eighth                  Jingle Bells\n  w02: 011100  E5  eighth                  \n  w03: 011101  E5  quarter                 \n  w04: 011100  E5  eighth                  \n  w05: 011100  E5  eighth                  \n  w06: 011101  E5  quarter                 \n  w07: 011100  E5  eighth                  \n  w08: 100100  G5  eighth                  \n  w09: 010100  C5  eighth                  \n  w10: 011000  D5  eighth                  \n  w11: 011110  E5  half                    \n  w12: 100000  F5  eighth                  \n  w13: 100000  F5  eighth                  \n  w14: 100000  F5  eighth                  \n  w15: 100001  F5  quarter                 \n  w16: 100000  F5  eighth                  \n  w17: 011100  E5  eighth                  \n  w18: 011101  E5  quarter                 \n  w19: 011100  E5  eighth                  \n  w20: 011000  D5  eighth                  \n  w21: 011001  D5  quarter                 \n  w22: 011100  E5  eighth                  \n  w23: 011001  D5  quarter                 \n  w24: 100110  G5  half                    \n\n  w25: 001000  G4  eighth                  Santa Claus Is Coming to Town\n  w26: 001000  G4  eighth                  \n  w27: 011100  E5  eighth                  \n  w28: 100000  F5  eighth                  \n  w29: 100101  G5  quarter                 \n  w30: 001100  A4  eighth                  \n  w31: 001100  A4  eighth                  \n  w32: 100000  F5  eighth                  \n  w33: 100100  G5  eighth                  \n  w34: 101001  A5  quarter                 \n  w35: 010000  B4  eighth                  \n  w36: 010000  B4  eighth                  \n  w37: 100100  G5  eighth                  \n  w38: 101000  A5  eighth                  \n  w39: 101101  B5  quarter                 \n  w40: 110010  C6  half                    \n\n  w41: 010101  C5  quarter                 We Wish You a Merry Christmas\n  w42: 100000  F5  eighth                  \n  w43: 100000  F5  eighth                  \n  w44: 100100  G5  eighth                  \n  w45: 100000  F5  eighth                  \n  w46: 011100  E5  eighth                  \n  w47: 011001  D5  quarter                 \n  w48: 011001  D5  quarter                 \n  w49: 010101  C5  quarter                 \n  w50: 100000  F5  eighth                  \n  w51: 100000  F5  eighth                  \n  w52: 100100  G5  eighth                  \n  w53: 100000  F5  eighth                  \n  w54: 011100  E5  eighth                  \n  w55: 011101  E5  quarter                 \n  w56: 011101  E5  quarter                 \n  w57: 100100  G5  eighth                  \n  w58: 100100  G5  eighth                  \n  w59: 101000  A5  eighth                  \n  w60: 100100  G5  eighth                  \n  w61: 100000  F5  eighth                  \n  w62: 011110  E5  half                    \n  w63: 000100  START&#x2F;loop code             (loop back)\n\n  Scale ROM (reconstructed; N = LFSR shifts, f = 32768&#x2F;N):\n    code  note     start    N    f_out  cents off\n  000010    G4 1001010   84   390.1      -8.4\n  000011    A4 0000101   74   442.8     +11.0\n  000100    B4 0100011   66   496.5      +9.1\n  000101    C5 0100100   63   520.1     -10.4\n  000110    D5 0110110   56   585.1      -6.5\n  000111    E5 1011010   50   655.4     -10.3\n  001000    F5 1111011   47   697.2      -3.1\n  001001    G5 0011011   42   780.2      -8.4\n  001010    A5 1011000   37   885.6     +11.0\n  001011    B5 0100101   33   993.0      +9.1\n  001100    C6 1101001   31  1057.0     +17.3</code></pre>",
      "time": 1798127906,
      "title": "Tell HN: Merry Christmas",
      "type": "story"
    },
    {
      "by": "trollied",
      "descendants": 214,
      "id": 51039008,
      "kids": [
        51042767,
        51045774,
        51041116,
        51040549,
        51039579,
        51039211,
        51039251,
        51042177,
        51039269,
        51039895,
        51042309,
        51039358,
        51040512,
        51039555,
        51042934,
        51039524,
        51039998,
        51040194,
        51042456,
        51040294,
        51042536,
        51039879,
        51041276,
        51039418,
        51039354,
        51040206,
        51040609,
        51040440,
        51039677,
        51041891,
        51039850,
        51039782,
        51046549,
        51046022,
        51040899,
        51041978,
        51040317,
        51040311,
        51041748,
        51042306,
        51039830,
        51040413
      ],
      "score": 473,
      "time": 1798126971,
      "title": "An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs",
      "type": "story",
      "url": "https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/"
    },
    {
      "by": "jacquesm",
      "descendants": 1058,
      "id": 51036098,
      "kids": [
        51036979,
        51046693,
        51037511,
        51037319,
        51036581,
        51037453,
        51037415,
        51036204,
        51036259,
        51037923,
        51038558,
        51044309,
        51037352,
        51036212,
        51039288,
        51038545,
        51038653,
        51037217,
        51036199,
        51037299,
        51036674,
        51037266,
        51038904,
        51036754,
        51036667,
        51039502,
        51036616,
        51044899,
        51037274,
        51036540,
        51039032,
        51039014,
        51037494,
        51038135,
        51044892,
        51038867,
        51036217,
        51040711,
        51037582,
        51037993,
        51037629,
        51037819,
        51038315,
        51041623,
        51038204,
        51036894,
        51036525,
        51037184,
        51037537,
        51036641,
        51037503,
        51037076,
        51037351,
        51039680,
        51038220,
        51036137,
        51037258,
        51039424,
        51040713,
        51037254,
        51036456,
        51036385,
        51037223,
        51038645,
        51039325,
        51037077,
        51039953,
        51036997,
        51036940,
        51039272,
        51039517,
        51036970,
        51046537,
        51037054,
        51036926,
        51036905,
        51036807,
        51038247,
        51044820,
        51044080,
        51038136,
        51037084,
        51038476,
        51037798,
        51036850,
        51036595,
        51045304,
        51036907,
        51036494,
        51037135,
        51036698,
        51036706,
        51038207,
        51045165,
        51046343,
        51037686,
        51036502,
        51038103,
        51038767,
        51043606,
        51044073,
        51038354,
        51039185,
        51037849,
        51036265,
        51040146,
        51038395,
        51037864,
        51037753,
        51036608,
        51038913,
        51040114,
        51037713,
        51041352,
        51038856,
        51038948,
        51038937,
        51038967,
        51039176,
        51045560,
        51036729,
        51039116,
        51040263,
        51036523,
        51040237,
        51038365,
        51043926,
        51040040,
        51038875,
        51038601,
        51045504,
        51038714,
        51037058,
        51038595,
        51041525,
        51040312,
        51036721,
        51037164,
        51039586,
        51038484,
        51037228,
        51039442,
        51039373,
        51039679,
        51043923,
        51038099,
        51046009,
        51038084,
        51037375,
        51037282,
        51037232,
        51037039,
        51037038,
        51037256,
        51037348,
        51036652,
        51036669,
        51039576,
        51041599,
        51039819,
        51037780,
        51036921,
        51044464,
        51037790,
        51039334,
        51036737,
        51039589,
        51041253,
        51041535,
        51037178,
        51040266,
        51037827,
        51037091,
        51037647,
        51036604,
        51036715
      ],
      "score": 763,
      "text": "<a href=\"https:&#x2F;&#x2F;www.thefirewall.eu&#x2F;en&#x2F;articles&#x2F;offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct\" rel=\"nofollow\">https:&#x2F;&#x2F;www.thefirewall.eu&#x2F;en&#x2F;articles&#x2F;offlimits-en-the-fire...</a>",
      "time": 1798111402,
      "title": "Dutch court orders Meta to halt sales of smart glasses in the Netherlands",
      "type": "story",
      "url": "https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/"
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
      "title": "backdoor in upstream anacron since Dec 2025",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/24/12",
      "score": 102,
      "comments": 19,
      "tags": [
        "security"
      ],
      "id": "4fbd1w"
    },
    {
      "title": "Happy Holidays to you and all of your folks",
      "url": null,
      "score": 132,
      "comments": 11,
      "tags": [
        "ask"
      ],
      "id": "rnxsrv"
    },
    {
      "title": "Futhark 1.0 released",
      "url": "https://futhark-lang.org/blog/2026-12-24-futhark-1.0-released.html",
      "score": 73,
      "comments": 11,
      "tags": [
        "programming",
        "release"
      ],
      "id": "s0q0jc"
    },
    {
      "title": "I Got an E-Ink Keychain Thing",
      "url": "https://abhi.now/blog/an-eink-keychain-thing/",
      "score": 27,
      "comments": 1,
      "tags": [
        "hardware"
      ],
      "id": "tb7z1m"
    },
    {
      "title": "Announcing Rust 1.101.0",
      "url": "https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/",
      "score": 48,
      "comments": 4,
      "tags": [
        "release",
        "rust"
      ],
      "id": "ccll5t"
    },
    {
      "title": "Roc is sans-io",
      "url": "https://arjunbajaj.com/roc-is-sans-io/",
      "score": 21,
      "comments": 1,
      "tags": [
        "programming"
      ],
      "id": "dwk7u1"
    },
    {
      "title": "Gram 3.8.0 released",
      "url": "https://gram-editor.com/posts/release-3.8.0/",
      "score": 55,
      "comments": 1,
      "tags": [
        "editors"
      ],
      "id": "pct003"
    },
    {
      "title": "mGBA 0.11.0",
      "url": "https://mgba.io/2026/12/23/mgba-0.11.0/",
      "score": 37,
      "comments": 0,
      "tags": [
        "games",
        "release",
        "retrocomputing"
      ],
      "id": "zofm3d"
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
      "forks": 11349,
      "added_stars": 7115,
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
      "author": "langbot-app",
      "repo": "LangBot",
      "avatar": "https://github.com/langbot-app.png",
      "repo_link": "https://github.com/langbot-app/LangBot",
      "desc": "AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、Knowledge、Plugins / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT Astra), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2546,
      "added_stars": 7830,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7780,
      "added_stars": 13821,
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
      "forks": 799,
      "added_stars": 3352,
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
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3533,
      "added_stars": 20419,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24714,
      "added_stars": 12436,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7992,
      "added_stars": 5215,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2535,
      "added_stars": 2411,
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
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6836,
      "added_stars": 11688,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1421,
      "added_stars": 8248,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "3,946+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7862,
      "added_stars": 4757,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 485,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2214,
      "added_stars": 1804,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2712,
      "added_stars": 2675,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2484,
      "added_stars": 5462,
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
      "forks": 63314,
      "added_stars": 11467,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6850,
      "added_stars": 4725,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10019,
      "added_stars": 8126,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3906,
      "added_stars": 5621,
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
      "author": "google",
      "repo": "skills",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/skills",
      "desc": "Agent Skills for Google products and technologies",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2276,
      "added_stars": 2733,
      "builtBy": [
        {
          "username": "cloud-ix-copybara",
          "href": "https://github.com/cloud-ix-copybara",
          "avatar": "https://avatars.githubusercontent.com/u/277152880"
        },
        {
          "username": "holtskinner",
          "href": "https://github.com/holtskinner",
          "avatar": "https://avatars.githubusercontent.com/u/13262395"
        },
        {
          "username": "rsamborski",
          "href": "https://github.com/rsamborski",
          "avatar": "https://avatars.githubusercontent.com/u/1068280"
        },
        {
          "username": "martinvarelaj",
          "href": "https://github.com/martinvarelaj",
          "avatar": "https://avatars.githubusercontent.com/u/52255361"
        },
        {
          "username": "helloeve",
          "href": "https://github.com/helloeve",
          "avatar": "https://avatars.githubusercontent.com/u/2510012"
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
      "forks": 13753,
      "added_stars": 75633,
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
      "forks": 3033,
      "added_stars": 8651,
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
      "forks": 1671,
      "added_stars": 9800,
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
      "author": "pingdotgg",
      "repo": "t3code",
      "avatar": "https://github.com/pingdotgg.png",
      "repo_link": "https://github.com/pingdotgg/t3code",
      "desc": "The best way to control Claude Code, Codex and more from any computer or phone",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 18392,
      "added_stars": 35219,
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
      "forks": 1657,
      "added_stars": 6526,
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
      "author": "n8n-io",
      "repo": "nod",
      "avatar": "https://github.com/n8n-io.png",
      "repo_link": "https://github.com/n8n-io/nod",
      "desc": "Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1205,
      "added_stars": 4678,
      "builtBy": [
        {
          "username": "aalises",
          "href": "https://github.com/aalises",
          "avatar": "https://avatars.githubusercontent.com/u/11021461"
        },
        {
          "username": "frstavares",
          "href": "https://github.com/frstavares",
          "avatar": "https://avatars.githubusercontent.com/u/16818300"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "luka-zivkovic",
          "href": "https://github.com/luka-zivkovic",
          "avatar": "https://avatars.githubusercontent.com/u/32032339"
        },
        {
          "username": "riqwan",
          "href": "https://github.com/riqwan",
          "avatar": "https://avatars.githubusercontent.com/u/5105988"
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
      "forks": 10730,
      "added_stars": 24411,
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
      "author": "toeverything",
      "repo": "AFFiNE",
      "avatar": "https://github.com/toeverything.png",
      "repo_link": "https://github.com/toeverything/AFFiNE",
      "desc": "There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6031,
      "added_stars": 5647,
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
      "author": "arjun988",
      "repo": "blender-skills",
      "avatar": "https://github.com/arjun988.png",
      "repo_link": "https://github.com/arjun988/blender-skills",
      "desc": "94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 784,
      "added_stars": 4638,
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
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14735,
      "added_stars": 5297,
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
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7505,
      "added_stars": 4859,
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
      "forks": 11673,
      "added_stars": 15724,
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
      "author": "vercel-labs",
      "repo": "skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/skills",
      "desc": "The open agent skills tool - npx skills",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4089,
      "added_stars": 4360,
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
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1662,
      "added_stars": 851,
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
      "author": "motiondivision",
      "repo": "motion",
      "avatar": "https://github.com/motiondivision.png",
      "repo_link": "https://github.com/motiondivision/motion",
      "desc": "A modern animation library for React and JavaScript",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1814,
      "added_stars": 1912,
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
      "author": "getpaseo",
      "repo": "paseo",
      "avatar": "https://github.com/getpaseo.png",
      "repo_link": "https://github.com/getpaseo/paseo",
      "desc": "Orchestrate multiple coding agents from desktop and mobile",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3623,
      "added_stars": 4020,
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
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6505,
      "added_stars": 3098,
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
      "author": "immich-app",
      "repo": "immich",
      "avatar": "https://github.com/immich-app.png",
      "repo_link": "https://github.com/immich-app/immich",
      "desc": "High performance self-hosted photo and video management solution.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8075,
      "added_stars": 4201,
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
      "author": "yc-software",
      "repo": "qm",
      "avatar": "https://github.com/yc-software.png",
      "repo_link": "https://github.com/yc-software/qm",
      "desc": "Multiplayer agent harness for teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2074,
      "added_stars": 974,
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
      "author": "l0ng-ai",
      "repo": "openidea",
      "avatar": "https://github.com/l0ng-ai.png",
      "repo_link": "https://github.com/l0ng-ai/openidea",
      "desc": "The IDE you know, rebuilt in Rust. IntelliJ IDEA–style keymap, tool windows and search-everywhere in a fast native app: editor, code insight, debugger, Git, terminal, database and HTTP clients for 60+ languages.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1696,
      "added_stars": 7031,
      "builtBy": [
        {
          "username": "l0ng-ai",
          "href": "https://github.com/l0ng-ai",
          "avatar": "https://avatars.githubusercontent.com/u/24760907"
        },
        {
          "username": "mansur-akhmadi",
          "href": "https://github.com/mansur-akhmadi",
          "avatar": "https://avatars.githubusercontent.com/u/10739460"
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
      "forks": 9336,
      "added_stars": 1366,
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
    },
    {
      "author": "CherryHQ",
      "repo": "cherry-studio",
      "avatar": "https://github.com/CherryHQ.png",
      "repo_link": "https://github.com/CherryHQ/cherry-studio",
      "desc": "Open-source AI workspace for multi-model chat and workflow automation. Build AI agents with Skills, MCP, and computer use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5448,
      "added_stars": 1186,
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
      "reactions": 187,
      "comments": 43,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 107,
      "comments": 67,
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
      "reactions": 67,
      "comments": 110,
      "reading_time": 6,
      "author": "randalschwartz"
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
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-g57",
      "tags": "top7, discuss",
      "reactions": 79,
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
      "title": "My account got suspended, because of my own tool 😢",
      "description": "I wasn't serious yesterday. But it happened again today.  I had built a small VS Code extension...",
      "url": "https://dev.to/thethirdcup/my-account-got-suspended-because-of-my-own-tool-18j7",
      "tags": "productivity, tools, ai, discuss",
      "reactions": 67,
      "comments": 74,
      "reading_time": 2,
      "author": "effessdev"
    },
    {
      "title": "How to Turn Your PDFs and SDK Docs into Reusable Google Antigravity SKILL.md Files with NotebookLM",
      "description": "Most developers treat AI coding agents like stateless chat windows. Every Monday morning, they paste...",
      "url": "https://dev.to/gde/how-to-turn-your-pdfs-and-sdk-docs-into-reusable-google-antigravity-skillmd-files-with-notebooklm-4caa",
      "tags": "ai, google, productivity, opensource",
      "reactions": 19,
      "comments": 14,
      "reading_time": 6,
      "author": "robinamirbahar"
    },
    {
      "title": "The Course Correction Playbook: Rescuing Stalled AI Initiatives Before the Board Pulls the Plug",
      "description": "The MIT number says 95% of enterprise AI pilots produce zero P&L impact, and Gartner expects 40% of agentic projects canceled by 2027. The stall isn't a verdict — it's information. The four-phase rescue, from the brutal audit to the board dashboard.",
      "url": "https://dev.to/debashish_ghosal/the-course-correction-playbook-rescuing-stalled-ai-initiatives-before-the-board-pulls-the-plug-led",
      "tags": "discuss, ai, career, productivity",
      "reactions": 13,
      "comments": 0,
      "reading_time": 8,
      "author": "debashish_ghosal"
    },
    {
      "title": "AI Dev: Specs Don't Work",
      "description": "TL;DR — My agents inhabit a fairly structured development process. I mostly interact with its...",
      "url": "https://dev.to/maximsaplin/ai-dev-specs-dont-work-4n5d",
      "tags": "ai, productivity, programming, agents",
      "reactions": 20,
      "comments": 13,
      "reading_time": 7,
      "author": "maximsaplin"
    },
    {
      "title": "Parsing Multi-Page Bank Statement PDFs Entirely in the Browser with pdf.js (No Backend)",
      "description": "A PDF does not know what a table is. It knows where glyphs are drawn. That is the core problem when...",
      "url": "https://dev.to/ledgercsv/parsing-multi-page-bank-statement-pdfs-entirely-in-the-browser-with-pdfjs-no-backend-5cgm",
      "tags": "productivity, javascript, webdev, pdf",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "ledgercsv"
    },
    {
      "title": "Voice Changer v2 Reached the API Dec 14 — Omit model_id, Get Deprecated English-Only v1; 6 New Fields Error Out When Modes Mix",
      "description": "Disclosure: the Make and ElevenLabs links in this post are affiliate links. Nothing in the blueprint...",
      "url": "https://dev.to/aiinnovationstudio/voice-changer-v2-reached-the-api-dec-14-omit-modelid-get-deprecated-english-only-v1-6-new-1156",
      "tags": "ai, automation, tutorial, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 15,
      "author": "aiinnovationstudio"
    },
    {
      "title": "A Feed Watcher That Uses 0 Bytes on Quiet Days: ETag, 304s and Entry IDs",
      "description": "A scheduled task at 15:00 asks the same question every run: did the blog publish anything new? The...",
      "url": "https://dev.to/aistackguide/a-feed-watcher-that-uses-0-bytes-on-quiet-days-etag-304s-and-entry-ids-2pff",
      "tags": "python, automation, api, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "aistackguide"
    },
    {
      "title": "如何和AI协同工作",
      "description": "或者说如何用AI高效的工作。 我想必须得有一套通用的规则。 因为其实有个问题，做已有东西的，你可能不需要这些，一句话就行了。 因为这些东西已经有了，等于说已经有规范了。AI自然能理解你的需求。 比如说一...",
      "url": "https://dev.to/bitcoinman/ru-he-he-aixie-tong-gong-zuo-24gi",
      "tags": "ai, productivity, softwaredevelopment, softwareengineering",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "bitcoinman"
    },
    {
      "title": "A 220B Open Model at 3.5 Cents a Million Tokens, Devs. What Are We Paying For?",
      "description": "$0.035. That's the price for a million input tokens on Tencent's Hy4.1 flash right now, and the...",
      "url": "https://dev.to/byteforgehq/a-220b-open-model-at-35-cents-a-million-tokens-devs-what-are-we-paying-for-5cb7",
      "tags": "ai, discuss, productivity, beginners",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "byteforgehq"
    },
    {
      "title": "Why Delegating Judgment to AI Just Gives You More Homework",
      "description": "Cheap execution still charges full price for your attention. Why delegating judgment to AI creates more homework—and the simple filter to stop the rabbit hole.",
      "url": "https://dev.to/julianbrown/why-delegating-judgment-to-ai-just-gives-you-more-homework-3cjk",
      "tags": "ai, productivity, softwareengineering, leadership",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "julianbrown"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

