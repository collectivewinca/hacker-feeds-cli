# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-15 06:31:57 UTC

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
      "author": "mksglu",
      "repo": "context-mode",
      "avatar": "https://github.com/mksglu.png",
      "repo_link": "https://github.com/mksglu/context-mode",
      "desc": "Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2687,
      "added_stars": 4998,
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
      "author": "tt-a1i",
      "repo": "archify",
      "avatar": "https://github.com/tt-a1i.png",
      "repo_link": "https://github.com/tt-a1i/archify",
      "desc": "Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7598,
      "added_stars": 5274,
      "builtBy": [
        {
          "username": "tt-a1i",
          "href": "https://github.com/tt-a1i",
          "avatar": "https://avatars.githubusercontent.com/u/53142663"
        },
        {
          "username": "outlier27-cell",
          "href": "https://github.com/outlier27-cell",
          "avatar": "https://avatars.githubusercontent.com/u/198414770"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sunsunsun-java",
          "href": "https://github.com/sunsunsun-java",
          "avatar": "https://avatars.githubusercontent.com/u/55621390"
        }
      ]
    },
    {
      "author": "DietrichGebert",
      "repo": "ponytail",
      "avatar": "https://github.com/DietrichGebert.png",
      "repo_link": "https://github.com/DietrichGebert/ponytail",
      "desc": "Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12651,
      "added_stars": 6790,
      "builtBy": [
        {
          "username": "DietrichGebert",
          "href": "https://github.com/DietrichGebert",
          "avatar": "https://avatars.githubusercontent.com/u/137048761"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ousamabenyounes",
          "href": "https://github.com/ousamabenyounes",
          "avatar": "https://avatars.githubusercontent.com/u/2910651"
        },
        {
          "username": "Lakshya77089",
          "href": "https://github.com/Lakshya77089",
          "avatar": "https://avatars.githubusercontent.com/u/169168095"
        },
        {
          "username": "dhedhialy",
          "href": "https://github.com/dhedhialy",
          "avatar": "https://avatars.githubusercontent.com/u/91044156"
        }
      ]
    },
    {
      "author": "jackwener",
      "repo": "OpenCLI",
      "avatar": "https://github.com/jackwener.png",
      "repo_link": "https://github.com/jackwener/OpenCLI",
      "desc": "Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3267,
      "added_stars": 1321,
      "builtBy": [
        {
          "username": "jackwener",
          "href": "https://github.com/jackwener",
          "avatar": "https://avatars.githubusercontent.com/u/30525741"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Benjamin-eecs",
          "href": "https://github.com/Benjamin-eecs",
          "avatar": "https://avatars.githubusercontent.com/u/32269413"
        },
        {
          "username": "Astro-Han",
          "href": "https://github.com/Astro-Han",
          "avatar": "https://avatars.githubusercontent.com/u/255364436"
        },
        {
          "username": "huanghe",
          "href": "https://github.com/huanghe",
          "avatar": "https://avatars.githubusercontent.com/u/3206545"
        }
      ]
    },
    {
      "author": "prettier",
      "repo": "prettier",
      "avatar": "https://github.com/prettier.png",
      "repo_link": "https://github.com/prettier/prettier",
      "desc": "Prettier is an opinionated code formatter.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5062,
      "added_stars": 334,
      "builtBy": [
        {
          "username": "fisker",
          "href": "https://github.com/fisker",
          "avatar": "https://avatars.githubusercontent.com/u/172584"
        },
        {
          "username": "vjeux",
          "href": "https://github.com/vjeux",
          "avatar": "https://avatars.githubusercontent.com/u/197597"
        },
        {
          "username": "sosukesuzuki",
          "href": "https://github.com/sosukesuzuki",
          "avatar": "https://avatars.githubusercontent.com/u/14838850"
        }
      ]
    },
    {
      "author": "serhii-londar",
      "repo": "open-source-mac-os-apps",
      "avatar": "https://github.com/serhii-londar.png",
      "repo_link": "https://github.com/serhii-londar/open-source-mac-os-apps",
      "desc": "🚀 Awesome list of open source applications for macOS. https://serhii-londar.github.io/open-source-mac-os-apps https://t.me/s/opensourcemacosapps",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3753,
      "added_stars": 645,
      "builtBy": [
        {
          "username": "serhii-londar",
          "href": "https://github.com/serhii-londar",
          "avatar": "https://avatars.githubusercontent.com/u/15808174"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "justinclift",
          "href": "https://github.com/justinclift",
          "avatar": "https://avatars.githubusercontent.com/u/406299"
        },
        {
          "username": "ThijmenDam",
          "href": "https://github.com/ThijmenDam",
          "avatar": "https://avatars.githubusercontent.com/u/24394485"
        },
        {
          "username": "bot",
          "href": "https://github.com/bot",
          "avatar": "https://avatars.githubusercontent.com/u/58210622"
        }
      ]
    },
    {
      "author": "projectdiscovery",
      "repo": "nuclei-templates",
      "avatar": "https://github.com/projectdiscovery.png",
      "repo_link": "https://github.com/projectdiscovery/nuclei-templates",
      "desc": "Community curated list of templates for the nuclei engine to find security vulnerabilities.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3849,
      "added_stars": 73,
      "builtBy": [
        {
          "username": "actions-user",
          "href": "https://github.com/actions-user",
          "avatar": "https://avatars.githubusercontent.com/u/65916846"
        },
        {
          "username": "DhiyaneshGeek",
          "href": "https://github.com/DhiyaneshGeek",
          "avatar": "https://avatars.githubusercontent.com/u/24750220"
        },
        {
          "username": "princechaddha",
          "href": "https://github.com/princechaddha",
          "avatar": "https://avatars.githubusercontent.com/u/16654365"
        },
        {
          "username": "ritikchaddha",
          "href": "https://github.com/ritikchaddha",
          "avatar": "https://avatars.githubusercontent.com/u/44563978"
        },
        {
          "username": "ehsandeep",
          "href": "https://github.com/ehsandeep",
          "avatar": "https://avatars.githubusercontent.com/u/8293321"
        }
      ]
    },
    {
      "author": "affaan-m",
      "repo": "ECC",
      "avatar": "https://github.com/affaan-m.png",
      "repo_link": "https://github.com/affaan-m/ECC",
      "desc": "The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 47268,
      "added_stars": 4746,
      "builtBy": [
        {
          "username": "affaan-m",
          "href": "https://github.com/affaan-m",
          "avatar": "https://avatars.githubusercontent.com/u/124439313"
        },
        {
          "username": "haelyra",
          "href": "https://github.com/haelyra",
          "avatar": "https://avatars.githubusercontent.com/u/49814733"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "montjeffrey",
          "href": "https://github.com/montjeffrey",
          "avatar": "https://avatars.githubusercontent.com/u/24193489"
        }
      ]
    },
    {
      "author": "coreyhaines31",
      "repo": "marketingskills",
      "avatar": "https://github.com/coreyhaines31.png",
      "repo_link": "https://github.com/coreyhaines31/marketingskills",
      "desc": "Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9910,
      "added_stars": 1371,
      "builtBy": [
        {
          "username": "coreyhaines31",
          "href": "https://github.com/coreyhaines31",
          "avatar": "https://avatars.githubusercontent.com/u/34802794"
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
          "username": "ampagent",
          "href": "https://github.com/ampagent",
          "avatar": "https://avatars.githubusercontent.com/u/289058786"
        },
        {
          "username": "aaronbeashel",
          "href": "https://github.com/aaronbeashel",
          "avatar": "https://avatars.githubusercontent.com/u/93219218"
        }
      ]
    },
    {
      "author": "microsoft",
      "repo": "Web-Dev-For-Beginners",
      "avatar": "https://github.com/microsoft.png",
      "repo_link": "https://github.com/microsoft/Web-Dev-For-Beginners",
      "desc": "24 Lessons, 12 Weeks, Get Started as a Web Developer",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 16251,
      "added_stars": 130,
      "builtBy": [
        {
          "username": "leestott",
          "href": "https://github.com/leestott",
          "avatar": "https://avatars.githubusercontent.com/u/2511341"
        },
        {
          "username": "jlooper",
          "href": "https://github.com/jlooper",
          "avatar": "https://avatars.githubusercontent.com/u/1450004"
        },
        {
          "username": "skytin1004",
          "href": "https://github.com/skytin1004",
          "avatar": "https://avatars.githubusercontent.com/u/99078115"
        },
        {
          "username": "softchris",
          "href": "https://github.com/softchris",
          "avatar": "https://avatars.githubusercontent.com/u/4598064"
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
      "by": "bigwheels",
      "descendants": 184,
      "id": 50899404,
      "kids": [
        50901134,
        50899945,
        50899537,
        50899965,
        50899863,
        50900744,
        50900658,
        50900110,
        50901508,
        50900008,
        50900365,
        50899808,
        50900900,
        50901350,
        50901230,
        50900750,
        50901052,
        50901576,
        50899652,
        50900684,
        50900720,
        50900490,
        50900769,
        50900518,
        50901447,
        50900915,
        50901304,
        50900696,
        50900078,
        50901621,
        50901452,
        50901477,
        50900488,
        50901488,
        50901433,
        50900176,
        50900567,
        50900319,
        50899653,
        50900683,
        50900362,
        50899880,
        50899847,
        50900328,
        50900181,
        50900106,
        50901169,
        50901139,
        50900771,
        50901086,
        50901507,
        50901090,
        50900354,
        50900063,
        50900029,
        50899966,
        50899774
      ],
      "score": 432,
      "time": 1797295310,
      "title": "GPT-6.3 Astra is a beast at video creation and 3D modeling",
      "type": "story",
      "url": "https://simonwillison.net/2026/Dec/13/astra-is-a-beast/"
    },
    {
      "by": "amima",
      "descendants": 1125,
      "id": 50895017,
      "kids": [
        50895628,
        50896722,
        50896056,
        50899646,
        50895621,
        50897495,
        50895884,
        50897696,
        50898125,
        50895475,
        50895377,
        50899286,
        50895634,
        50896813,
        50895374,
        50896073,
        50899800,
        50897074,
        50895481,
        50901485,
        50895858,
        50895176,
        50901396,
        50895156,
        50898713,
        50895899,
        50900060,
        50901001,
        50896240,
        50897100,
        50899468,
        50897205,
        50896075,
        50895516,
        50901011,
        50900472,
        50895744,
        50898766,
        50900835,
        50896099,
        50896093,
        50897580,
        50895237,
        50896331,
        50900174,
        50900948,
        50898838,
        50895966,
        50897467,
        50896539,
        50895866,
        50895931,
        50898749,
        50900983,
        50898953,
        50896210,
        50895208,
        50896209,
        50895576,
        50900040,
        50897130,
        50897281,
        50895521,
        50897522,
        50895765,
        50901266,
        50900369,
        50895453,
        50895486,
        50896076,
        50898552,
        50899244,
        50897506,
        50900068,
        50901386,
        50899285,
        50895365,
        50897077,
        50898361,
        50895186,
        50895906,
        50899865,
        50897023,
        50895898,
        50899135,
        50895822,
        50897158,
        50896768,
        50895233,
        50896148,
        50899485,
        50897664,
        50900964,
        50896907,
        50896798,
        50899782,
        50898124,
        50898264,
        50899433,
        50898646,
        50897399,
        50899583,
        50897256,
        50897464,
        50898332,
        50895499,
        50898102,
        50895351,
        50897536,
        50898890,
        50898238,
        50897631,
        50896158,
        50898810,
        50900841,
        50897253,
        50898593,
        50895863,
        50898529,
        50896741,
        50898985,
        50897556,
        50897832,
        50897034,
        50896737,
        50897562,
        50896597,
        50895827,
        50897369,
        50895559,
        50896665,
        50898143,
        50895555,
        50896982,
        50897332,
        50897297,
        50897395,
        50895871,
        50895045,
        50897103,
        50897274,
        50895504,
        50895957,
        50895473,
        50897877,
        50895248,
        50895993,
        50899356,
        50896012,
        50895572,
        50899622,
        50896825,
        50897115,
        50896068,
        50896669,
        50896617,
        50898718,
        50896960,
        50897844,
        50895843,
        50897647,
        50896541,
        50895849,
        50895281,
        50896889,
        50895426,
        50895317,
        50896967,
        50897559,
        50898765,
        50896861,
        50896411,
        50899976,
        50896381,
        50895263,
        50898474,
        50897662,
        50898536,
        50895460,
        50897727,
        50896146,
        50896309,
        50895348,
        50895352,
        50900126,
        50895199,
        50895540,
        50895814,
        50895333,
        50901450,
        50895396,
        50895124,
        50895303,
        50895972,
        50895363,
        50896174,
        50895239,
        50895725,
        50895666,
        50896470,
        50896683,
        50901240,
        50900805,
        50900489,
        50896537,
        50895608,
        50896943,
        50901054,
        50899042,
        50897771,
        50900136,
        50900100,
        50898147,
        50899715,
        50900605,
        50901493,
        50898935,
        50897749,
        50896024,
        50900681,
        50900487,
        50896721,
        50900852,
        50896630,
        50896473,
        50900619,
        50896191,
        50897007,
        50896877,
        50895273,
        50898161,
        50895267,
        50897106,
        50898811,
        50898309,
        50897200,
        50899360,
        50896731,
        50899056,
        50896552,
        50900514,
        50898836,
        50895947,
        50897145,
        50895840,
        50899084,
        50897250,
        50898538,
        50897125,
        50896619,
        50897572,
        50896226,
        50896595,
        50896256,
        50900149,
        50899534,
        50898460,
        50896049,
        50896628,
        50897323,
        50897144,
        50896495,
        50897892,
        50898638,
        50898490,
        50896601,
        50899171,
        50895830,
        50897424,
        50896843,
        50898965,
        50898961,
        50896862,
        50897635,
        50896065,
        50896663,
        50896072,
        50899788,
        50897405,
        50897159,
        50895755,
        50896359,
        50895926,
        50895886,
        50896271,
        50899118,
        50896404,
        50896952,
        50900021,
        50896818,
        50895523,
        50897648,
        50895975,
        50896107,
        50899163,
        50895876,
        50895604,
        50899512,
        50895159,
        50898869,
        50895973,
        50899663,
        50895956,
        50895726,
        50895649,
        50895230,
        50898349,
        50895177,
        50896717,
        50899133,
        50899011,
        50896676,
        50896335,
        50896050,
        50898684,
        50898320,
        50897233,
        50898363,
        50898258,
        50897935,
        50896766,
        50897403,
        50899879,
        50897355,
        50897061,
        50897685,
        50897186,
        50896856,
        50901192,
        50896656,
        50899887,
        50895885,
        50896317,
        50896035,
        50895902,
        50895847,
        50895790,
        50895561,
        50900058,
        50895490,
        50895355,
        50895804,
        50898123,
        50895268,
        50899874,
        50897948,
        50896225,
        50897793,
        50895567,
        50895753,
        50895547,
        50896748,
        50896926,
        50897198,
        50897531,
        50899972,
        50896863,
        50896574,
        50896322,
        50896129,
        50895962,
        50895596,
        50896205,
        50897112,
        50898587,
        50895831,
        50899678,
        50896754,
        50897934,
        50895823,
        50898384,
        50896644
      ],
      "score": 1292,
      "time": 1797274964,
      "title": "Skydive",
      "type": "story",
      "url": "https://openai.com/index/meet-skydive/"
    },
    {
      "by": "dares2573",
      "descendants": 875,
      "id": 50889013,
      "kids": [
        50889145,
        50889227,
        50896933,
        50893886,
        50889518,
        50889763,
        50898478,
        50889340,
        50900982,
        50890327,
        50889165,
        50891410,
        50894882,
        50889200,
        50898647,
        50899993,
        50889931,
        50889749,
        50889177,
        50892194,
        50889243,
        50889194,
        50889986,
        50889473,
        50892846,
        50894816,
        50893283,
        50891340,
        50891265,
        50900842,
        50891975,
        50896808,
        50890098,
        50889272,
        50889101,
        50889343,
        50893701,
        50889961,
        50891601,
        50890077,
        50896918,
        50889290,
        50891066,
        50890554,
        50898915,
        50891139,
        50889711,
        50889444,
        50900965,
        50889168,
        50889864,
        50889261,
        50892701,
        50889557,
        50890884,
        50889668,
        50892069,
        50895518,
        50890165,
        50896642,
        50898943,
        50895016,
        50891709,
        50893363,
        50890085,
        50896080,
        50889812,
        50891799,
        50889158,
        50889702,
        50894065,
        50897829,
        50890793,
        50889634,
        50899249,
        50889275,
        50891825,
        50893891,
        50889963,
        50895031,
        50897605,
        50893076,
        50890177,
        50889558,
        50894179,
        50890208,
        50889226,
        50890498,
        50893066,
        50891577,
        50889768,
        50892321,
        50891012,
        50892895,
        50892590,
        50889883,
        50892873,
        50894479,
        50897349,
        50890603,
        50889347,
        50890564,
        50891432,
        50890186,
        50890673,
        50892541,
        50889973,
        50890154,
        50901516,
        50893301,
        50895202,
        50892379,
        50890095,
        50892580,
        50901095,
        50896727,
        50896760,
        50889524,
        50890680,
        50889881,
        50889985,
        50898666,
        50889378,
        50892280,
        50889939,
        50894869,
        50889720,
        50889436,
        50889140,
        50889622,
        50895232
      ],
      "score": 2043,
      "time": 1797252017,
      "title": "DeepSeek-v4.1-Flash-1214",
      "type": "story",
      "url": "https://api-docs.deepseek.com/zh-cn/updates/"
    },
    {
      "by": "weddpros",
      "descendants": 32,
      "id": 50854178,
      "kids": [
        50900809,
        50901382,
        50900855,
        50900827,
        50901315,
        50901223,
        50901557
      ],
      "score": 83,
      "time": 1797002080,
      "title": "How to get P-384 certificates from Let's Encrypt",
      "type": "story",
      "url": "https://sslboard.com/blog/p384-certificates-lets-encrypt.md/"
    },
    {
      "by": "thunderbong",
      "descendants": 3,
      "id": 50872804,
      "kids": [
        50901474,
        50901551,
        50901632
      ],
      "score": 19,
      "time": 1797135488,
      "title": "Qualcomm builds its next flagship phone chip like a laptop processor",
      "type": "story",
      "url": "https://www.notebookcheck.net/Exclusive-Qualcomm-builds-its-next-flagship-phone-chip-like-a-laptop-processor-and-that-is-concerning.1475714.0.html"
    },
    {
      "by": "steveklabnik",
      "descendants": 92,
      "id": 50895419,
      "kids": [
        50899123,
        50898366,
        50897450,
        50897947,
        50898606,
        50901194,
        50900468,
        50898824,
        50900737,
        50900086,
        50899671,
        50899857,
        50899621,
        50899125
      ],
      "score": 314,
      "time": 1797276333,
      "title": "Technical Review at Oxide",
      "type": "story",
      "url": "https://rfd.shared.oxide.computer/rfd/0801"
    },
    {
      "by": "daRealDodo",
      "descendants": 79,
      "id": 50896804,
      "kids": [
        50897304,
        50900749,
        50897176,
        50898653,
        50901291,
        50900120,
        50898137,
        50898025,
        50901234,
        50899967,
        50898768,
        50897735,
        50897742,
        50897798,
        50898920,
        50898405,
        50898651,
        50898597,
        50900236,
        50897855,
        50897997,
        50901317,
        50897976,
        50898680,
        50900654,
        50900294,
        50897432,
        50899210,
        50898522,
        50898817,
        50897994,
        50901275,
        50900857,
        50899851,
        50900023,
        50899467,
        50898865,
        50897689,
        50897131
      ],
      "score": 272,
      "time": 1797281001,
      "title": "MacBooks can feel what you type: read keystrokes from the built-in motion sensor",
      "type": "story",
      "url": "https://github.com/ds-kimi/keytremor"
    },
    {
      "by": "LelouBil",
      "descendants": 44,
      "id": 50897197,
      "kids": [
        50897983,
        50900562,
        50897918,
        50898397,
        50898027,
        50900098,
        50898581,
        50899856,
        50900079,
        50899496,
        50900999
      ],
      "score": 182,
      "time": 1797282753,
      "title": "Unauthorized access to the information system of France's Ministry of Finance",
      "type": "story",
      "url": "https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/"
    },
    {
      "by": "asdfologist",
      "descendants": 240,
      "id": 50893169,
      "kids": [
        50894355,
        50895114,
        50894501,
        50897804,
        50894484,
        50894109,
        50894638,
        50894152,
        50894413,
        50894605,
        50898208,
        50898675,
        50894918,
        50894231,
        50901361,
        50898103,
        50896260,
        50894616,
        50894933,
        50900069,
        50897420,
        50894339,
        50894600,
        50894351,
        50896664,
        50896232,
        50895073,
        50894577,
        50894528,
        50895651,
        50894320,
        50894517,
        50894823,
        50894391,
        50899617,
        50894375,
        50894267,
        50898281,
        50896903,
        50896364,
        50894640,
        50895914,
        50894890,
        50897943,
        50895842,
        50894326,
        50897838,
        50897481,
        50894147,
        50894864,
        50895500,
        50899746,
        50896609,
        50895467,
        50894897,
        50894568,
        50895789,
        50894534,
        50895203,
        50895663,
        50893193,
        50896132
      ],
      "score": 495,
      "time": 1797268351,
      "title": "Gemini Agent",
      "type": "story",
      "url": "https://gemini.google/overview/agent/"
    },
    {
      "by": "renehsz",
      "descendants": 23,
      "id": 50899849,
      "kids": [
        50901622,
        50900114,
        50901550,
        50900672
      ],
      "score": 59,
      "time": 1797298893,
      "title": "Haiku Activity and Contract Report, November 2026",
      "type": "story",
      "url": "https://www.haiku-os.org/blog/waddlesplash/2026-12-14-haiku_activity_contract_report_november_2026"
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
      "title": "No home",
      "url": "https://ethanmarcotte.com/wrote/no-home/",
      "score": 95,
      "comments": 19,
      "tags": [
        "privacy"
      ],
      "id": "ov9kqg"
    },
    {
      "title": "Go Contributions in the LLM Era",
      "url": "https://go.dev/blog/llm-era",
      "score": 19,
      "comments": 6,
      "tags": [
        "go"
      ],
      "id": "3dxee8"
    },
    {
      "title": "Let's Code Like It's 1995",
      "url": "https://www.htmhell.dev/adventcalendar/2026/11/",
      "score": 64,
      "comments": 24,
      "tags": [
        "web"
      ],
      "id": "emrmni"
    },
    {
      "title": "Haiku Activity & Contract Report, November 2026",
      "url": "https://www.haiku-os.org/blog/waddlesplash/2026-12-14-haiku_activity_contract_report_november_2026/",
      "score": 16,
      "comments": 2,
      "tags": [
        "osdev"
      ],
      "id": "5ma13f"
    },
    {
      "title": "RFD 801 Technical Review at Oxide",
      "url": "https://rfd.shared.oxide.computer/rfd/0801",
      "score": 25,
      "comments": 1,
      "tags": [
        "practices"
      ],
      "id": "eyhqyo"
    },
    {
      "title": "Cube-root attacks",
      "url": "https://projectbullrun.org/statements/20261214-cuberoot.html",
      "score": 29,
      "comments": 7,
      "tags": [
        "cryptography"
      ],
      "id": "ur8sep"
    },
    {
      "title": "The Apparent End Of The Road For Oracle VirtualBox",
      "url": "https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End",
      "score": 10,
      "comments": 1,
      "tags": [
        "virtualization"
      ],
      "id": "wmzyo6"
    },
    {
      "title": "A Language For Nobody",
      "url": "https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/",
      "score": 54,
      "comments": 19,
      "tags": [
        "ai"
      ],
      "id": "byrvks"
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
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3592,
      "added_stars": 32907,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "elementalsouls",
          "href": "https://github.com/elementalsouls",
          "avatar": "https://avatars.githubusercontent.com/u/49252733"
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
      "forks": 9859,
      "added_stars": 6743,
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
      "forks": 7666,
      "added_stars": 17116,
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
      "author": "EL4CTEO",
      "repo": "blender-skills",
      "avatar": "https://github.com/EL4CTEO.png",
      "repo_link": "https://github.com/EL4CTEO/blender-skills",
      "desc": "Professional Blender 5.3 workflows as Agent Skills for Claude Code, Codex, Gemini CLI, Copilot and Cursor: modeling, UVs, PBR, baking, rigging, animation, export and QA.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 570,
      "added_stars": 4891,
      "builtBy": [
        {
          "username": "EL4CTEO",
          "href": "https://github.com/EL4CTEO",
          "avatar": "https://avatars.githubusercontent.com/u/215285446"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sandikodev",
          "href": "https://github.com/sandikodev",
          "avatar": "https://avatars.githubusercontent.com/u/33443311"
        },
        {
          "username": "GamerDubz",
          "href": "https://github.com/GamerDubz",
          "avatar": "https://avatars.githubusercontent.com/u/105694977"
        },
        {
          "username": "1915rising",
          "href": "https://github.com/1915rising",
          "avatar": "https://avatars.githubusercontent.com/u/127124202"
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
      "forks": 6782,
      "added_stars": 15006,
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
      "forks": 1289,
      "added_stars": 11181,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24385,
      "added_stars": 14166,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10039,
      "added_stars": 11989,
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
      "author": "tradermonty",
      "repo": "claude-trading-skills",
      "avatar": "https://github.com/tradermonty.png",
      "repo_link": "https://github.com/tradermonty/claude-trading-skills",
      "desc": "Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1604,
      "added_stars": 6495,
      "builtBy": [
        {
          "username": "tradermonty",
          "href": "https://github.com/tradermonty",
          "avatar": "https://avatars.githubusercontent.com/u/205491838"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "pinewhite",
          "href": "https://github.com/pinewhite",
          "avatar": "https://avatars.githubusercontent.com/u/141511080"
        },
        {
          "username": "charlie-morrison",
          "href": "https://github.com/charlie-morrison",
          "avatar": "https://avatars.githubusercontent.com/u/271589886"
        }
      ]
    },
    {
      "author": "NVIDIA",
      "repo": "SkillEvaluator",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/SkillEvaluator",
      "desc": "Multi-tier framework for evaluating AI agent skills and plugins with quality gates, security scanning, harness compatibility checks, semantic overlap detection, synthetic evaluation dataset generation, and live agent evaluation that measures how skills affect agent behavior. Ships reusable CI templates that bring every check to any repository.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 475,
      "added_stars": 3794,
      "builtBy": [
        {
          "username": "rng1995",
          "href": "https://github.com/rng1995",
          "avatar": "https://avatars.githubusercontent.com/u/32655573"
        },
        {
          "username": "chrisknvidia",
          "href": "https://github.com/chrisknvidia",
          "avatar": "https://avatars.githubusercontent.com/u/256191862"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "YMuskrat",
          "href": "https://github.com/YMuskrat",
          "avatar": "https://avatars.githubusercontent.com/u/101849520"
        },
        {
          "username": "Afloat16",
          "href": "https://github.com/Afloat16",
          "avatar": "https://avatars.githubusercontent.com/u/132809511"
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
      "forks": 2239,
      "added_stars": 5714,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6423,
      "added_stars": 11922,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2588,
      "added_stars": 2910,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2506,
      "added_stars": 2176,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Local UI to run and train LLMs and diffusion models fast. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7928,
      "added_stars": 4721,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3644,
      "added_stars": 4704,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17210,
      "added_stars": 14859,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 472,
      "added_stars": 469,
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
      "author": "AgriciDaniel",
      "repo": "claude-seo",
      "avatar": "https://github.com/AgriciDaniel.png",
      "repo_link": "https://github.com/AgriciDaniel/claude-seo",
      "desc": "Universal SEO skill for Claude Code. 29 sub-skills + 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, agent readiness (Lighthouse Agentic Browsing, WebMCP, llms.txt), backlinks, local SEO, e-commerce, international SEO, Google APIs, and PDF/HTML/Excel reporting. 11 optional extensions for live SEO data.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 4629,
      "added_stars": 6737,
      "builtBy": [
        {
          "username": "AgriciDaniel",
          "href": "https://github.com/AgriciDaniel",
          "avatar": "https://avatars.githubusercontent.com/u/223140489"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Afloat16",
          "href": "https://github.com/Afloat16",
          "avatar": "https://avatars.githubusercontent.com/u/132809511"
        },
        {
          "username": "Nordalux",
          "href": "https://github.com/Nordalux",
          "avatar": "https://avatars.githubusercontent.com/u/129338099"
        }
      ]
    },
    {
      "author": "NVIDIA",
      "repo": "auto-ontology",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/auto-ontology",
      "desc": "Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1876,
      "added_stars": 7457,
      "builtBy": [
        {
          "username": "DinaLaptii",
          "href": "https://github.com/DinaLaptii",
          "avatar": "https://avatars.githubusercontent.com/u/263323607"
        },
        {
          "username": "yuvalshkolar",
          "href": "https://github.com/yuvalshkolar",
          "avatar": "https://avatars.githubusercontent.com/u/21292702"
        },
        {
          "username": "liavnave",
          "href": "https://github.com/liavnave",
          "avatar": "https://avatars.githubusercontent.com/u/29655923"
        },
        {
          "username": "liofnv",
          "href": "https://github.com/liofnv",
          "avatar": "https://avatars.githubusercontent.com/u/263700388"
        },
        {
          "username": "ftatiana-nv",
          "href": "https://github.com/ftatiana-nv",
          "avatar": "https://avatars.githubusercontent.com/u/263323788"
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
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1825,
      "added_stars": 9400,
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
      "forks": 17000,
      "added_stars": 40791,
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
          "username": "saphid",
          "href": "https://github.com/saphid",
          "avatar": "https://avatars.githubusercontent.com/u/4596216"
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
      "forks": 2900,
      "added_stars": 8361,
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
          "username": "djiang-jq",
          "href": "https://github.com/djiang-jq",
          "avatar": "https://avatars.githubusercontent.com/u/257394719"
        },
        {
          "username": "minupalaniappan",
          "href": "https://github.com/minupalaniappan",
          "avatar": "https://avatars.githubusercontent.com/u/2145689"
        },
        {
          "username": "sahasravellanki1",
          "href": "https://github.com/sahasravellanki1",
          "avatar": "https://avatars.githubusercontent.com/u/356023918"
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
      "forks": 671,
      "added_stars": 4896,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11822,
      "added_stars": 58260,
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
          "username": "OrcaWin",
          "href": "https://github.com/OrcaWin",
          "avatar": "https://avatars.githubusercontent.com/u/293788423"
        },
        {
          "username": "Jinwoo-H",
          "href": "https://github.com/Jinwoo-H",
          "avatar": "https://avatars.githubusercontent.com/u/73622457"
        }
      ]
    },
    {
      "author": "backnotprop",
      "repo": "plannotator",
      "avatar": "https://github.com/backnotprop.png",
      "repo_link": "https://github.com/backnotprop/plannotator",
      "desc": "The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1413,
      "added_stars": 6691,
      "builtBy": [
        {
          "username": "backnotprop",
          "href": "https://github.com/backnotprop",
          "avatar": "https://avatars.githubusercontent.com/u/7244317"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Juupeee",
          "href": "https://github.com/Juupeee",
          "avatar": "https://avatars.githubusercontent.com/u/127651222"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "bendrucker",
          "href": "https://github.com/bendrucker",
          "avatar": "https://avatars.githubusercontent.com/u/808808"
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
      "forks": 11622,
      "added_stars": 19419,
      "builtBy": [
        {
          "username": "nickscamara",
          "href": "https://github.com/nickscamara",
          "avatar": "https://avatars.githubusercontent.com/u/20311743"
        },
        {
          "username": "mogery",
          "href": "https://github.com/mogery",
          "avatar": "https://avatars.githubusercontent.com/u/66118807"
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
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1632,
      "added_stars": 8524,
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
      "author": "microsoft",
      "repo": "playwright",
      "avatar": "https://github.com/microsoft.png",
      "repo_link": "https://github.com/microsoft/playwright",
      "desc": "Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7189,
      "added_stars": 2552,
      "builtBy": [
        {
          "username": "pavelfeldman",
          "href": "https://github.com/pavelfeldman",
          "avatar": "https://avatars.githubusercontent.com/u/883973"
        },
        {
          "username": "dgozman",
          "href": "https://github.com/dgozman",
          "avatar": "https://avatars.githubusercontent.com/u/9881434"
        },
        {
          "username": "yury-s",
          "href": "https://github.com/yury-s",
          "avatar": "https://avatars.githubusercontent.com/u/9798949"
        },
        {
          "username": "mxschmitt",
          "href": "https://github.com/mxschmitt",
          "avatar": "https://avatars.githubusercontent.com/u/17984549"
        },
        {
          "username": "aslushnikov",
          "href": "https://github.com/aslushnikov",
          "avatar": "https://avatars.githubusercontent.com/u/746130"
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
      "forks": 3924,
      "added_stars": 4461,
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
          "username": "huozhi",
          "href": "https://github.com/huozhi",
          "avatar": "https://avatars.githubusercontent.com/u/4800338"
        }
      ]
    },
    {
      "author": "tashfeenahmed",
      "repo": "freellmapi",
      "avatar": "https://github.com/tashfeenahmed.png",
      "repo_link": "https://github.com/tashfeenahmed/freellmapi",
      "desc": "10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9845,
      "added_stars": 13720,
      "builtBy": [
        {
          "username": "tashfeenahmed",
          "href": "https://github.com/tashfeenahmed",
          "avatar": "https://avatars.githubusercontent.com/u/9307356"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "suantea",
          "href": "https://github.com/suantea",
          "avatar": "https://avatars.githubusercontent.com/u/108558399"
        },
        {
          "username": "tashdroid",
          "href": "https://github.com/tashdroid",
          "avatar": "https://avatars.githubusercontent.com/u/319142293"
        },
        {
          "username": "OhOkThisIsFine",
          "href": "https://github.com/OhOkThisIsFine",
          "avatar": "https://avatars.githubusercontent.com/u/102485413"
        }
      ]
    },
    {
      "author": "ag-ui-protocol",
      "repo": "ag-ui",
      "avatar": "https://github.com/ag-ui-protocol.png",
      "repo_link": "https://github.com/ag-ui-protocol/ag-ui",
      "desc": "AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2027,
      "added_stars": 5740,
      "builtBy": [
        {
          "username": "ranst91",
          "href": "https://github.com/ranst91",
          "avatar": "https://avatars.githubusercontent.com/u/11162004"
        },
        {
          "username": "contextablemark",
          "href": "https://github.com/contextablemark",
          "avatar": "https://avatars.githubusercontent.com/u/215433208"
        },
        {
          "username": "mme",
          "href": "https://github.com/mme",
          "avatar": "https://avatars.githubusercontent.com/u/247775"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "jpr5",
          "href": "https://github.com/jpr5",
          "avatar": "https://avatars.githubusercontent.com/u/86957"
        }
      ]
    },
    {
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9975,
      "added_stars": 19514,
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
          "username": "vanceingalls",
          "href": "https://github.com/vanceingalls",
          "avatar": "https://avatars.githubusercontent.com/u/337856"
        },
        {
          "username": "jrusso1020",
          "href": "https://github.com/jrusso1020",
          "avatar": "https://avatars.githubusercontent.com/u/7664106"
        },
        {
          "username": "ukimsanov",
          "href": "https://github.com/ukimsanov",
          "avatar": "https://avatars.githubusercontent.com/u/165517112"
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
      "forks": 7250,
      "added_stars": 3889,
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
      "author": "milind-soni",
      "repo": "OpenMausBot",
      "avatar": "https://github.com/milind-soni.png",
      "repo_link": "https://github.com/milind-soni/OpenMausBot",
      "desc": "Open-source Grok Bot alternative with a virtual machine that bots can use",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4665,
      "added_stars": 10027,
      "builtBy": [
        {
          "username": "milind-soni",
          "href": "https://github.com/milind-soni",
          "avatar": "https://avatars.githubusercontent.com/u/46266943"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "AdityaUmale",
          "href": "https://github.com/AdityaUmale",
          "avatar": "https://avatars.githubusercontent.com/u/146627237"
        },
        {
          "username": "aivsomkar",
          "href": "https://github.com/aivsomkar",
          "avatar": "https://avatars.githubusercontent.com/u/255997030"
        },
        {
          "username": "robinsonnblack",
          "href": "https://github.com/robinsonnblack",
          "avatar": "https://avatars.githubusercontent.com/u/331326017"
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
      "forks": 3493,
      "added_stars": 4208,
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
          "username": "mcowger",
          "href": "https://github.com/mcowger",
          "avatar": "https://avatars.githubusercontent.com/u/1929548"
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
      "forks": 14758,
      "added_stars": 4308,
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
      "author": "a2ui-project",
      "repo": "a2ui",
      "avatar": "https://github.com/a2ui-project.png",
      "repo_link": "https://github.com/a2ui-project/a2ui",
      "desc": "Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1577,
      "added_stars": 2463,
      "builtBy": [
        {
          "username": "gspencergoog",
          "href": "https://github.com/gspencergoog",
          "avatar": "https://avatars.githubusercontent.com/u/8867023"
        },
        {
          "username": "nan-yu",
          "href": "https://github.com/nan-yu",
          "avatar": "https://avatars.githubusercontent.com/u/57464258"
        },
        {
          "username": "jacobsimionato",
          "href": "https://github.com/jacobsimionato",
          "avatar": "https://avatars.githubusercontent.com/u/6869388"
        },
        {
          "username": "josemontespg",
          "href": "https://github.com/josemontespg",
          "avatar": "https://avatars.githubusercontent.com/u/64992551"
        }
      ]
    },
    {
      "author": "n8n-io",
      "repo": "n8n",
      "avatar": "https://github.com/n8n-io.png",
      "repo_link": "https://github.com/n8n-io/n8n",
      "desc": "Fair-code workflow automation platform with native AI capabilities. Combine visual building with custom code, self-host or cloud, 400+ integrations.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 61865,
      "added_stars": 5010,
      "builtBy": [
        {
          "username": "janober",
          "href": "https://github.com/janober",
          "avatar": "https://avatars.githubusercontent.com/u/6249596"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ivov",
          "href": "https://github.com/ivov",
          "avatar": "https://avatars.githubusercontent.com/u/44588767"
        },
        {
          "username": "netroy",
          "href": "https://github.com/netroy",
          "avatar": "https://avatars.githubusercontent.com/u/196144"
        },
        {
          "username": "RicardoE105",
          "href": "https://github.com/RicardoE105",
          "avatar": "https://avatars.githubusercontent.com/u/16496553"
        }
      ]
    },
    {
      "author": "GoogleChrome",
      "repo": "modern-web-guidance-src",
      "avatar": "https://github.com/GoogleChrome.png",
      "repo_link": "https://github.com/GoogleChrome/modern-web-guidance-src",
      "desc": "Keep your coding agent up to date with the latest web best practices",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 776,
      "added_stars": 7494,
      "builtBy": [
        {
          "username": "paulirish",
          "href": "https://github.com/paulirish",
          "avatar": "https://avatars.githubusercontent.com/u/39191"
        },
        {
          "username": "rviscomi",
          "href": "https://github.com/rviscomi",
          "avatar": "https://avatars.githubusercontent.com/u/1120896"
        },
        {
          "username": "micahjo7",
          "href": "https://github.com/micahjo7",
          "avatar": "https://avatars.githubusercontent.com/u/126118814"
        },
        {
          "username": "LeaVerou",
          "href": "https://github.com/LeaVerou",
          "avatar": "https://avatars.githubusercontent.com/u/175836"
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
      "title": "music monday",
      "description": "Let's make our mondays a little more magical with music! 🎶 Sometimes a song can brighten our day,...",
      "url": "https://dev.to/necoz/music-monday-3ifp",
      "tags": "music, neocz",
      "reactions": 55,
      "comments": 19,
      "reading_time": 1,
      "author": "star123"
    },
    {
      "title": "With Thinking On, Gemma 4 E2B Reads Diagrams Like E4B on an 8 GB GPU",
      "description": "With thinking on, Gemma 4 E2B answered 348 of 500 AI2D diagram questions on an 8 GB RTX 3050, against 235 with it off and level with E4B's 346. The 12B gains on charts, 318 against 285, but on diagrams it thought until the limit on 106 questions.",
      "url": "https://dev.to/gde/with-thinking-on-gemma-4-e2b-reads-diagrams-like-e4b-on-an-8-gb-gpu-52c0",
      "tags": "gemma, llm, vision, reasoning",
      "reactions": 17,
      "comments": 8,
      "reading_time": 8,
      "author": "xbill"
    },
    {
      "title": "Trace One Agent Decision Back to Two Independent Events",
      "description": "A flight changes gates. Separately, a travel policy changes who needs assistance. One decision...",
      "url": "https://dev.to/gde/trace-one-agent-decision-back-to-two-independent-events-2loe",
      "tags": "observability, opentelemetry, typescript, ai",
      "reactions": 21,
      "comments": 11,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Command-Z: Undo for AI Agents on Google Cloud",
      "description": "Most cloud infrastructure was built for human users, not AI agents. Why reversibility matters, why database rollback isn't enough, and how per-run undo holds up on Google Cloud.",
      "url": "https://dev.to/googleai/command-z-undo-for-ai-agents-on-google-cloud-8h4",
      "tags": "ai, googlecloud, agents, opensource",
      "reactions": 22,
      "comments": 5,
      "reading_time": 7,
      "author": "patrickjohnkelly"
    },
    {
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 254,
      "comments": 120,
      "reading_time": 8,
      "author": "hemapriya_kanagala"
    },
    {
      "title": "Meme Monday",
      "description": "Meme Monday!  Today's cover image comes from the last thread.  DEV is an inclusive space! Humor in...",
      "url": "https://dev.to/ben/meme-monday-1kk1",
      "tags": "discuss, jokes, watercooler",
      "reactions": 66,
      "comments": 18,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Prompt Pad: Build an AI Tricorder with Gemma on the Arduino UNO Q",
      "description": "In our first long-form episode of Prompt Pad, @rosendo_pili turns the UNO Q into a tricorder. It runs...",
      "url": "https://blog.mlh.com/prompt-pad-build-an-ai-tricorder-with-gemma-on-the-arduino-uno-q-20md",
      "tags": "arduino, ai, gemma, opensource",
      "reactions": 7,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "One Angular Click, Two AI Requests? Count the Subscribers",
      "description": "The UI had one Generate button. A status label subscribed to the job response, and a results panel...",
      "url": "https://dev.to/gde/one-angular-click-two-ai-requests-count-the-subscribers-5eom",
      "tags": "angular, rxjs, typescript, webdev",
      "reactions": 21,
      "comments": 3,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "The ADK Hello World on Gemma 4, From a 4 GB Laptop GPU",
      "description": "The ADK 2.x hello world agent on Gemma 4 E2B and E4B, served by llama.cpp on a 4 GB GTX 1650 Ti and scored by code over 200 sessions per setting. E2B answers right 199 times in 200 with two small additions: a retry for empty turns and a tool for time differences.",
      "url": "https://dev.to/gde/the-adk-hello-world-on-gemma-4-from-a-4-gb-laptop-gpu-5a4o",
      "tags": "gemma, adk, llamacpp, llm",
      "reactions": 20,
      "comments": 4,
      "reading_time": 12,
      "author": "xbill"
    },
    {
      "title": "Gemini 4 Live Models and ADK Agents: What Changed?",
      "description": "Gemini 4 Live against the Live previews, and ADK 2.16.1 against the releases before it, measured on one camera-and-voice agent: the model id, the frame field, proactive audio, tool scheduling and thinking.",
      "url": "https://dev.to/gde/gemini-4-live-models-and-adk-agents-what-changed-npc",
      "tags": "python, googleadk, gemini, geminilive",
      "reactions": 19,
      "comments": 1,
      "reading_time": 24,
      "author": "xbill"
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
      "title": "How I Run Two Free Products With 25k+ Users on a $20 Bill",
      "description": "SharePad and PostItUp are free, open source, and need no signup. Here is what they actually cost, how they stay alive, and where the users come from.",
      "url": "https://dev.to/varshithvhegde/how-i-run-two-free-products-with-25k-users-on-a-20-bill-4e00",
      "tags": "webdev, productivity, opensource, beginners",
      "reactions": 30,
      "comments": 18,
      "reading_time": 15,
      "author": "varshithvhegde"
    },
    {
      "title": "SatisCode: The Simple, Begginner friendly IDE",
      "description": "Hello Cats of Necoz! 🐾  I come bearing a gift: a simpler alternative to the editors many of us use...",
      "url": "https://dev.to/necoz/satiscode-the-simple-begginner-friendly-ide-4i2b",
      "tags": "programming, productivity, typescript, javascript",
      "reactions": 23,
      "comments": 3,
      "reading_time": 1,
      "author": "gtref"
    },
    {
      "title": "Consent Mode by region without a paid consent platform",
      "description": "If you run Google Analytics or Google Ads through Google Tag Manager, Google expects Consent Mode v2...",
      "url": "https://dev.to/anujdev/consent-mode-by-region-without-a-paid-consent-platform-3ebl",
      "tags": "productivity, privacy, gdpr, react",
      "reactions": 0,
      "comments": 6,
      "reading_time": 3,
      "author": "anujdev"
    },
    {
      "title": "No Spec, So What Are the Tests Based On? Using Real Implementations as the Source of Truth — Agentic Coding Field Notes #6",
      "description": "I asked Claude what its tests were based on. It sorted them into three kinds and named their weaknesses. Coverage then uncovered nine issues.",
      "url": "https://dev.to/tntetsu/no-spec-so-what-are-the-tests-based-on-using-real-implementations-as-the-source-of-truth--38p3",
      "tags": "ai, claudecode, productivity, programming",
      "reactions": 1,
      "comments": 4,
      "reading_time": 14,
      "author": "tntetsu"
    },
    {
      "title": "When Two Agents Edit the Same Wiki Page, Who Wins? Compare-and-Swap for Markdown Knowledge Bases",
      "description": "On 13 December, Bevan Ho replied to someone describing a hub in their homelab that every agent...",
      "url": "https://dev.to/affineofficial/when-two-agents-edit-the-same-wiki-page-who-wins-compare-and-swap-for-markdown-knowledge-bases-lp8",
      "tags": "python, ai, opensource, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 15,
      "author": "donqu1xote"
    },
    {
      "title": "A reader said one line in AGENTS.md pointing at the decisions would fix our agents. Without it, they found the decision 40 of 40 times.",
      "description": "Last week we asked Claude Code and Codex to change a tax rate \"we agreed last week\", when the...",
      "url": "https://dev.to/joshinamsterdamai/a-reader-said-one-line-in-agentsmd-pointing-at-the-decisions-would-fix-our-agents-without-it-393h",
      "tags": "ai, claudecode, codex, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "joshinamsterdamai"
    },
    {
      "title": "Your reply to a 1-star review is a HIPAA disclosure — 20 front-desk drafts, tested",
      "description": "A one-star review lands on a medspa's Google Business Profile on a Friday night. It says the injector...",
      "url": "https://dev.to/inventorintp/your-reply-to-a-1-star-review-is-a-hipaa-disclosure-20-front-desk-drafts-tested-2cp2",
      "tags": "api, healthcare, privacy, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 10,
      "author": "inventorintp"
    },
    {
      "title": "Claude Code 2.1.347 Lets You Test Your Review Rules on Past PRs — and Refuses to rm Your Home Folder",
      "description": "Anthropic shipped Claude Code 2.1.347 on December 14, and the headline item is not a new model or a...",
      "url": "https://dev.to/argumentmoney8117/claude-code-21347-lets-you-test-your-review-rules-on-past-prs-and-refuses-to-rm-your-home-folder-1hb0",
      "tags": "ai, programming, devtools, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "argumentmoney8117"
    },
    {
      "title": "Freelance devs: work out your minimum hourly rate in 10 minutes",
      "description": "Most freelancers pick a rate by vibes. Here's the 4-number formula I use, with a worked example and a free spreadsheet.",
      "url": "https://dev.to/v0it3ch/freelance-devs-work-out-your-minimum-hourly-rate-in-10-minutes-2nlg",
      "tags": "freelance, career, productivity, beginners",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "v0it3ch"
    },
    {
      "title": "Planning a Production Launch With a Client: The Go-Live Checklist That Prevents Launch-Day Surprises",
      "description": "I have watched a team spend months building a product, get the last feature signed off and still have...",
      "url": "https://dev.to/ashkan/planning-a-production-launch-with-a-client-the-go-live-checklist-that-prevents-launch-day-surprises-152j",
      "tags": "career, leadership, devops, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "ashkan"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

