# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-26 06:23:18 UTC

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
      "forks": 11397,
      "added_stars": 6998,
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
      "forks": 2561,
      "added_stars": 7999,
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
      "author": "google-gemini",
      "repo": "gemini-skills",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-skills",
      "desc": "Skills for the Gemini API, SDK and model/agent interactions",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 812,
      "added_stars": 3447,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7794,
      "added_stars": 13118,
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
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3541,
      "added_stars": 18972,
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
      "author": "wondelai",
      "repo": "skills",
      "avatar": "https://github.com/wondelai.png",
      "repo_link": "https://github.com/wondelai/skills",
      "desc": "Solve business, design and code problems with the methods of well-known books. 67 agent skills, 14 of them guided projects, for Claude, ChatGPT, Codex, Gemini, Grok, Cursor, Copilot and other AI agents.",
      "lang": "Shell",
      "languageColor": "#89e051",
      "stars": 0,
      "forks": 393,
      "added_stars": 1155,
      "builtBy": [
        {
          "username": "mjaskolski",
          "href": "https://github.com/mjaskolski",
          "avatar": "https://avatars.githubusercontent.com/u/8319586"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "igorcosta",
          "href": "https://github.com/igorcosta",
          "avatar": "https://avatars.githubusercontent.com/u/1169752"
        },
        {
          "username": "maximebrmd",
          "href": "https://github.com/maximebrmd",
          "avatar": "https://avatars.githubusercontent.com/u/25005217"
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
      "forks": 7999,
      "added_stars": 5206,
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
      "forks": 2541,
      "added_stars": 2440,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24752,
      "added_stars": 12428,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "3,967+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7886,
      "added_stars": 4890,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Video editing for AI agents: say what should change, one call makes it with FFmpeg on your machine and checks the file. Captions, vertical, pauses out, loudness. For Claude Code, Cursor and Codex. No cloud, no API keys.",
      "lang": "Rust",
      "languageColor": "#dea584",
      "stars": 0,
      "forks": 1426,
      "added_stars": 7825,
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
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6838,
      "added_stars": 10656,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2216,
      "added_stars": 1779,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 63418,
      "added_stars": 11455,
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
      "forks": 2724,
      "added_stars": 2682,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3930,
      "added_stars": 5720,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2510,
      "added_stars": 5451,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6872,
      "added_stars": 4983,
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
      "author": "google",
      "repo": "skills",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/skills",
      "desc": "Agent Skills for Google products and technologies",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2291,
      "added_stars": 3069,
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
      "forks": 13924,
      "added_stars": 76589,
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
      "forks": 3040,
      "added_stars": 8439,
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
      "forks": 1721,
      "added_stars": 10163,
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
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1656,
      "added_stars": 6255,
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
      "author": "pingdotgg",
      "repo": "t3code",
      "avatar": "https://github.com/pingdotgg.png",
      "repo_link": "https://github.com/pingdotgg/t3code",
      "desc": "The best way to control Claude Code, Codex and more from any computer or phone",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 18531,
      "added_stars": 34030,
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
      "author": "arjun988",
      "repo": "blender-skills",
      "avatar": "https://github.com/arjun988.png",
      "repo_link": "https://github.com/arjun988/blender-skills",
      "desc": "94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 795,
      "added_stars": 4716,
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
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10816,
      "added_stars": 24271,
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
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14737,
      "added_stars": 5298,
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
      "author": "toeverything",
      "repo": "AFFiNE",
      "avatar": "https://github.com/toeverything.png",
      "repo_link": "https://github.com/toeverything/AFFiNE",
      "desc": "There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6026,
      "added_stars": 5304,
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
      "author": "n8n-io",
      "repo": "nod",
      "avatar": "https://github.com/n8n-io.png",
      "repo_link": "https://github.com/n8n-io/nod",
      "desc": "Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1213,
      "added_stars": 4629,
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
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7525,
      "added_stars": 4906,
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
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1664,
      "added_stars": 856,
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
      "author": "vercel-labs",
      "repo": "skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/skills",
      "desc": "The open agent skills tool - npx skills",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4106,
      "added_stars": 4334,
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
      "author": "motiondivision",
      "repo": "motion",
      "avatar": "https://github.com/motiondivision.png",
      "repo_link": "https://github.com/motiondivision/motion",
      "desc": "A modern animation library for React and JavaScript",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1818,
      "added_stars": 1920,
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
      "author": "firecrawl",
      "repo": "firecrawl",
      "avatar": "https://github.com/firecrawl.png",
      "repo_link": "https://github.com/firecrawl/firecrawl",
      "desc": "Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11683,
      "added_stars": 15087,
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
      "author": "immich-app",
      "repo": "immich",
      "avatar": "https://github.com/immich-app.png",
      "repo_link": "https://github.com/immich-app/immich",
      "desc": "High performance self-hosted photo and video management solution.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8095,
      "added_stars": 4310,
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
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6512,
      "added_stars": 3081,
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
      "added_stars": 975,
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
      "author": "getpaseo",
      "repo": "paseo",
      "avatar": "https://github.com/getpaseo.png",
      "repo_link": "https://github.com/getpaseo/paseo",
      "desc": "Orchestrate multiple coding agents from desktop and mobile",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3634,
      "added_stars": 3752,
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
      "author": "l0ng-ai",
      "repo": "openidea",
      "avatar": "https://github.com/l0ng-ai.png",
      "repo_link": "https://github.com/l0ng-ai/openidea",
      "desc": "Open-source IDE with a workspace for running coding agents in parallel. Code intelligence, debugger, Git, database and HTTP clients for 60+ languages. Built in Rust for macOS, Windows and Linux.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1721,
      "added_stars": 7069,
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
      "author": "CherryHQ",
      "repo": "cherry-studio",
      "avatar": "https://github.com/CherryHQ.png",
      "repo_link": "https://github.com/CherryHQ/cherry-studio",
      "desc": "Open-source AI workspace for multi-model chat and workflow automation. Build AI agents with Skills, MCP, and computer use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5453,
      "added_stars": 1172,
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
      "author": "TanStack",
      "repo": "query",
      "avatar": "https://github.com/TanStack.png",
      "repo_link": "https://github.com/TanStack/query",
      "desc": "🤖 Powerful asynchronous state management, server-state utilities and data fetching for the web. TS/JS, React Query, Solid Query, Svelte Query and Vue Query.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4226,
      "added_stars": 588,
      "builtBy": [
        {
          "username": "sukvvon",
          "href": "https://github.com/sukvvon",
          "avatar": "https://avatars.githubusercontent.com/u/66409882"
        },
        {
          "username": "tannerlinsley",
          "href": "https://github.com/tannerlinsley",
          "avatar": "https://avatars.githubusercontent.com/u/5580297"
        },
        {
          "username": "TkDodo",
          "href": "https://github.com/TkDodo",
          "avatar": "https://avatars.githubusercontent.com/u/1021430"
        },
        {
          "username": "lachlancollins",
          "href": "https://github.com/lachlancollins",
          "avatar": "https://avatars.githubusercontent.com/u/1667261"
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
      "description": "I wasn't serious yesterday. But it happened again today. 🤯  I had built a small VS Code extension...",
      "url": "https://dev.to/thethirdcup/my-account-got-suspended-because-of-my-own-tool-18j7",
      "tags": "productivity, tools, ai, discuss",
      "reactions": 91,
      "comments": 141,
      "reading_time": 2,
      "author": "effessdev"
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
      "title": "I Built 22 Free Browser Tools. Here’s What I Learned About Keeping Data Local",
      "description": "Building privacy-conscious browser tools for JSON, OCR and device information.",
      "url": "https://dev.to/yellowstars/i-built-22-free-browser-tools-heres-what-i-learned-about-keeping-data-local-2nem",
      "tags": "webdev, javascript, productivity, showdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "yellowstars"
    },
    {
      "title": "How I Built a Clean-Room Maven Central Search Plugin for IntelliJ IDEA (After mvn.coderead.cn Went Down)",
      "description": "If you have searched Maven artifacts from inside IntelliJ IDEA in the last few years, there is a good...",
      "url": "https://dev.to/jwrkh0943ctrl/how-i-built-a-clean-room-maven-central-search-plugin-for-intellij-idea-after-mvncodereadcn-went-5f19",
      "tags": "java, jetbrains, tooling, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "jwrkh0943ctrl"
    },
    {
      "title": "Monday morning: five questions to ask your ERP in plain words, and how to check the answers",
      "description": "It is 8:40 on Monday. The weekly meeting starts at nine, and somebody asks you to \"just pull the...",
      "url": "https://dev.to/tarleaks/monday-morning-five-questions-to-ask-your-erp-in-plain-words-and-how-to-check-the-answers-4jfb",
      "tags": "ai, management, productivity, automation",
      "reactions": 1,
      "comments": 1,
      "reading_time": 4,
      "author": "tarleaks"
    },
    {
      "title": "Claude로 만든 행사 시간표가 왜 교실을 이중 예약했을까, 답은 osFoundry 노트 6번째 줄에 있었다",
      "description": "시간표를 검사하는 스크립트를 돌렸더니 결과가 이랬다.    first_try.csv: 7 rows, 2 pairs compared, 0 clashes        Enter...",
      "url": "https://dev.to/bbt-ko/claudero-mandeun-haengsa-siganpyoga-wae-gyosileul-ijung-yeyaghaesseulgga-dabeun-osfoundry-noteu-6beonjjae-jule-isseossda-1jbk",
      "tags": "claude, planning, productivity, python",
      "reactions": 0,
      "comments": 0,
      "reading_time": 1,
      "author": "bbt_c84feb0f535"
    },
    {
      "title": "Open Source GitHub Habits for Solo Builders: README, Issues, Releases, and Consistency",
      "description": "By Pawan Kumar (Its2Pawan) — Vibe Coder. I build open-source tools, bots, and plugins. GitHub:...",
      "url": "https://dev.to/its2pawan/open-source-github-habits-for-solo-builders-readme-issues-releases-and-consistency-2b3o",
      "tags": "github, opensource, productivity, programming",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "its2pawan"
    },
    {
      "title": "How to Convert Bank Statement PDFs to Verified Excel & QuickBooks (.qbo) Offline on Windows",
      "description": "Most online PDF-to-Excel tools expect you to upload sensitive checking and credit card statements to...",
      "url": "https://dev.to/lessworkapps/how-to-convert-bank-statement-pdfs-to-verified-excel-quickbooks-qbo-offline-on-windows-532n",
      "tags": "python, windows, pdf, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "lessworkapps"
    },
    {
      "title": "I built a native Apple Silicon image compressor because every web tool wanted to upload my assets",
      "description": "Every time I needed to shrink a folder of screenshots or convert iPhone HEIC files for a client site,...",
      "url": "https://dev.to/babapic/i-built-a-native-apple-silicon-image-compressor-because-every-web-tool-wanted-to-upload-my-assets-15g4",
      "tags": "webdev, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "babapic"
    },
    {
      "title": "I built a free JSON visualizer to understand large API responses without endless scrolling",
      "description": "Finding a value in a JSON response is easy. Just hit Ctrl+F.  Understanding how everything fits...",
      "url": "https://dev.to/jsoncanvas/i-built-a-free-json-visualizer-to-understand-large-api-responses-without-endless-scrolling-2do4",
      "tags": "json, javascript, webdev, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "jsoncanvas"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

