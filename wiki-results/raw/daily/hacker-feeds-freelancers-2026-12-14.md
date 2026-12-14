# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-14 06:41:21 UTC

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
      "forks": 2804,
      "added_stars": 3596,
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
      "author": "jackwener",
      "repo": "OpenCLI",
      "avatar": "https://github.com/jackwener.png",
      "repo_link": "https://github.com/jackwener/OpenCLI",
      "desc": "Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3273,
      "added_stars": 1483,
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
      "author": "tt-a1i",
      "repo": "archify",
      "avatar": "https://github.com/tt-a1i.png",
      "repo_link": "https://github.com/tt-a1i/archify",
      "desc": "Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7585,
      "added_stars": 5253,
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
      "forks": 12828,
      "added_stars": 6037,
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
      "author": "prettier",
      "repo": "prettier",
      "avatar": "https://github.com/prettier.png",
      "repo_link": "https://github.com/prettier/prettier",
      "desc": "Prettier is an opinionated code formatter.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5084,
      "added_stars": 350,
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
      "forks": 3734,
      "added_stars": 643,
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
      "forks": 3843,
      "added_stars": 69,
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
      "forks": 47197,
      "added_stars": 5046,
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
      "forks": 9870,
      "added_stars": 1411,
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
      "forks": 16246,
      "added_stars": 138,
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
      "forks": 549,
      "added_stars": 535,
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
          "username": "sitharapunchihewa",
          "href": "https://github.com/sitharapunchihewa",
          "avatar": "https://avatars.githubusercontent.com/u/199495357"
        },
        {
          "username": "alexfoxtm",
          "href": "https://github.com/alexfoxtm",
          "avatar": "https://avatars.githubusercontent.com/u/228959921"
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
      "by": "randycupertino",
      "descendants": 412,
      "id": 50883914,
      "kids": [
        50884945,
        50886273,
        50884492,
        50884522,
        50884279,
        50884923,
        50886243,
        50885880,
        50884690,
        50886192,
        50883915,
        50886170,
        50886174,
        50886056,
        50885257,
        50886003,
        50885462,
        50885468,
        50885051,
        50886090,
        50885123,
        50884756,
        50885279,
        50885676,
        50884933,
        50885473,
        50884903,
        50885333,
        50884906,
        50884821,
        50885578,
        50885026,
        50884777,
        50885008,
        50885140,
        50884991,
        50884942,
        50885110,
        50884985,
        50885490,
        50884418,
        50885117,
        50884678,
        50884694,
        50885156,
        50884541,
        50884377,
        50884744,
        50886262,
        50886123,
        50884234,
        50886114,
        50884957,
        50884301,
        50885751,
        50884344,
        50885268,
        50884970,
        50885621,
        50884538,
        50884715,
        50885094,
        50885075,
        50886194,
        50884723,
        50885032,
        50884738,
        50884263,
        50884705,
        50885344,
        50884324,
        50884206,
        50885105,
        50886088,
        50884340,
        50884878,
        50884543,
        50884578,
        50885812,
        50884609,
        50884515,
        50884464,
        50884743,
        50884501,
        50886106,
        50885219,
        50885762,
        50884493,
        50886132,
        50884445,
        50885625,
        50884297,
        50884412,
        50884387,
        50884975
      ],
      "score": 357,
      "time": 1797212248,
      "title": "Young viewers are losing interest in AI-made content",
      "type": "story",
      "url": "https://kidscreen.com/2026/05/04/report-young-viewers-are-rapidly-losing-interest-in-ai-made-content/"
    },
    {
      "by": "cyphar",
      "descendants": 79,
      "id": 50883369,
      "kids": [
        50884221,
        50883799,
        50884197,
        50883684,
        50883916,
        50883781,
        50883977,
        50886222,
        50885685,
        50884358,
        50884213,
        50883942,
        50883710,
        50883370,
        50884374,
        50884118,
        50885019,
        50886139,
        50884038,
        50885179,
        50884560,
        50884236,
        50884400
      ],
      "score": 223,
      "time": 1797208281,
      "title": "CVE-2026-146431: Dropbear SSH Timing Leak Allows Extraction of Ecdsa Private Key",
      "type": "story",
      "url": "https://nvd.nist.gov/vuln/detail/cve-2026-146431"
    },
    {
      "by": "lumpa",
      "descendants": 53,
      "id": 50882876,
      "kids": [
        50883218,
        50883172,
        50884330,
        50884784,
        50883988,
        50885384,
        50883755,
        50884482,
        50883531,
        50883300,
        50883486,
        50883497,
        50883493,
        50883453,
        50886144,
        50884408,
        50883139,
        50884141,
        50884120,
        50884359
      ],
      "score": 274,
      "time": 1797204679,
      "title": "I’m leaving Canonical and planning to support open source software in Namibia",
      "type": "story",
      "url": "https://vurt.org/articles/leaving-canonical/"
    },
    {
      "by": "vickyonit",
      "descendants": 11,
      "id": 50885734,
      "kids": [
        50886244,
        50886021,
        50886113,
        50886081,
        50886167,
        50886018,
        50886237,
        50885999,
        50886254,
        50886039,
        50885916
      ],
      "score": 19,
      "time": 1797226462,
      "title": "High Disruption WhatsApp Business API",
      "type": "story",
      "url": "https://metastatus.com/whatsapp-business-api"
    },
    {
      "by": "ADevWithAnIdea",
      "descendants": 208,
      "id": 50880229,
      "kids": [
        50880689,
        50883760,
        50883063,
        50881361,
        50881890,
        50880959,
        50886153,
        50881768,
        50880632,
        50881571,
        50885782,
        50885449,
        50882880,
        50882240,
        50882279,
        50881744,
        50882893,
        50881018,
        50880519,
        50881973,
        50880576,
        50881999,
        50881130,
        50882791,
        50885756,
        50880897,
        50884413,
        50883636,
        50881270,
        50881608,
        50881613
      ],
      "score": 459,
      "time": 1797190798,
      "title": "Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release",
      "type": "story",
      "url": "https://gravitylinux.org/blog/m4-release/"
    },
    {
      "by": "david927",
      "descendants": 750,
      "id": 50880426,
      "kids": [
        50881858,
        50886247,
        50886161,
        50881318,
        50886073,
        50886220,
        50886245,
        50885832,
        50885291,
        50881236,
        50882078,
        50886166,
        50886249,
        50886182,
        50886190,
        50883699,
        50885679,
        50884520,
        50882760,
        50886155,
        50886199,
        50886086,
        50886150,
        50880801,
        50885210,
        50882869,
        50885353,
        50884347,
        50883948,
        50883238,
        50880852,
        50883131,
        50881411,
        50881938,
        50882837,
        50881342,
        50883142,
        50885003,
        50885399,
        50885605,
        50885436,
        50883232,
        50886037,
        50881202,
        50884719,
        50885983,
        50885571,
        50885471,
        50885845,
        50885294,
        50881198,
        50884837,
        50885510,
        50881796,
        50885791,
        50881025,
        50885988,
        50885873,
        50885803,
        50885133,
        50885727,
        50881650,
        50880953,
        50882302,
        50885737,
        50885495,
        50885057,
        50885821,
        50881233,
        50884614,
        50882918,
        50885351,
        50885190,
        50883235,
        50883938,
        50883621,
        50883725,
        50885682,
        50884960,
        50884592,
        50885870,
        50885112,
        50885376,
        50884667,
        50886130,
        50885136,
        50883051,
        50885786,
        50885366,
        50885104,
        50882968,
        50882920,
        50885434,
        50885269,
        50884266,
        50885678,
        50884809,
        50885311,
        50882102,
        50882664,
        50882348,
        50884670,
        50884999,
        50882225,
        50884435,
        50881564,
        50884804,
        50881645,
        50884533,
        50884747,
        50884742,
        50883844,
        50885686,
        50885519,
        50883276,
        50884053,
        50882713,
        50884936,
        50882731,
        50885443,
        50884658,
        50882037,
        50884059,
        50881285,
        50883525,
        50885274,
        50883393,
        50883199,
        50882267,
        50885171,
        50884281,
        50884121,
        50884490,
        50880496,
        50884842,
        50880839,
        50880733,
        50884722,
        50884272,
        50882738,
        50885382,
        50882995,
        50884717,
        50884134,
        50883105,
        50881560,
        50886034,
        50883934,
        50881537,
        50883981,
        50881526,
        50881448,
        50884161,
        50883701,
        50883868,
        50885328,
        50883806,
        50881993,
        50885233,
        50884725,
        50885432,
        50885193,
        50880954,
        50880723,
        50884643,
        50881839,
        50880786,
        50881142,
        50883494,
        50883833,
        50881139,
        50882735,
        50885407,
        50885203,
        50884292,
        50885317,
        50884147,
        50883832,
        50885004,
        50885818,
        50881848,
        50884333,
        50883611,
        50881432,
        50881408,
        50885030,
        50884862,
        50883354,
        50884402,
        50884855,
        50882931,
        50881510,
        50882211,
        50883889,
        50883087,
        50882972,
        50885230,
        50883608,
        50882023,
        50882474,
        50882830,
        50882700,
        50882162,
        50883537,
        50884409,
        50883251,
        50881087,
        50884247,
        50881678,
        50880765,
        50881980,
        50883819,
        50881990,
        50884054,
        50885092,
        50881948,
        50883997,
        50881064,
        50884072,
        50882846,
        50883480,
        50881662,
        50885080,
        50883516,
        50882961,
        50881536,
        50882377,
        50882712,
        50882106,
        50880751,
        50884295,
        50883571,
        50884806,
        50885050,
        50881605,
        50881296,
        50883800,
        50881656,
        50884011,
        50883032,
        50881657,
        50881038,
        50881712,
        50882168,
        50883244,
        50884194,
        50883193,
        50883798,
        50883766,
        50882820,
        50880638,
        50882334,
        50881639,
        50881737,
        50883995,
        50882130,
        50882927,
        50882640,
        50883407,
        50882723,
        50880907,
        50883045,
        50883274,
        50884293,
        50881019,
        50883040,
        50881646,
        50881588,
        50883814,
        50880652,
        50883211,
        50884669,
        50883615,
        50881706,
        50881316,
        50883481,
        50882243,
        50883344,
        50884931,
        50881208,
        50882151,
        50882574,
        50882410,
        50881547,
        50884468,
        50881205,
        50883394,
        50880668,
        50881748,
        50881491,
        50884010,
        50881977,
        50883225,
        50883162,
        50882611,
        50880893,
        50884758,
        50884474,
        50885419,
        50880732,
        50885357,
        50881544,
        50883137,
        50882999,
        50882186,
        50881328,
        50880909,
        50882962,
        50882527,
        50883482,
        50883785,
        50881273,
        50882449,
        50885939,
        50882407,
        50881533,
        50883750,
        50881883,
        50883060,
        50881186,
        50883100,
        50881100,
        50883426,
        50882805,
        50881648,
        50883573,
        50883388,
        50881326,
        50882230,
        50881497,
        50882940,
        50882455,
        50883823,
        50881847,
        50880892,
        50881336,
        50882728,
        50885444,
        50885429,
        50883108,
        50882844,
        50881421,
        50881069,
        50883022,
        50880903,
        50881203,
        50883445,
        50882490,
        50884231,
        50883492,
        50881183,
        50881450,
        50881398,
        50880601,
        50881189,
        50881677,
        50881505,
        50885515,
        50883437,
        50880789,
        50881384,
        50883097,
        50882127,
        50881523,
        50882647,
        50880802,
        50882758,
        50883579,
        50883061,
        50883818,
        50884386,
        50884013,
        50881556,
        50881425,
        50881096,
        50882959,
        50883227,
        50881943,
        50881071,
        50883098,
        50881621,
        50881257,
        50882338,
        50883103,
        50881089,
        50881672,
        50881624,
        50882214,
        50882587,
        50883562,
        50883007,
        50882620,
        50882451,
        50881156,
        50881266,
        50884137,
        50882185,
        50882096,
        50881190,
        50882719,
        50882757,
        50883018,
        50881826,
        50881390,
        50882306,
        50881587,
        50882024,
        50883923,
        50883088,
        50881150,
        50882617,
        50882434,
        50883171,
        50881245,
        50882286,
        50882793,
        50882167,
        50881743,
        50882358,
        50880712,
        50882544,
        50884972,
        50881779,
        50880624,
        50882560,
        50881256,
        50884429,
        50881739,
        50883255,
        50883067,
        50884697,
        50882456,
        50881763,
        50881060,
        50883433,
        50881952,
        50882990,
        50884051,
        50881988,
        50881951,
        50881580,
        50880844,
        50883519,
        50881885,
        50881376,
        50883147,
        50882197,
        50880781,
        50882129,
        50881783,
        50882858,
        50885855,
        50880635,
        50881332,
        50884104,
        50881946,
        50881444,
        50883002,
        50881692,
        50882591,
        50880731,
        50880625,
        50880777,
        50883567,
        50881276,
        50880666,
        50881516,
        50881509,
        50881134,
        50881642,
        50880985,
        50881569,
        50884019,
        50882973,
        50881486,
        50882573,
        50880816,
        50881062,
        50882173,
        50881112,
        50881124,
        50882521,
        50882596,
        50881910,
        50882492,
        50883050,
        50881474,
        50883182,
        50882165,
        50881309,
        50884853,
        50880837,
        50881148,
        50881210,
        50881893,
        50881597,
        50881220,
        50880764,
        50880767,
        50880481,
        50881453,
        50881271,
        50882552,
        50885583,
        50880737,
        50881321,
        50880618,
        50880670,
        50880994,
        50883460,
        50880818,
        50883241,
        50880882,
        50880917,
        50880742,
        50880730,
        50880479,
        50880785,
        50881067,
        50883333,
        50880873,
        50881137,
        50880927,
        50881115,
        50885394,
        50881752,
        50881664,
        50883623,
        50883430,
        50881750,
        50881625,
        50881300,
        50881827,
        50881878,
        50881138,
        50882800,
        50883585,
        50883698,
        50882381,
        50882028,
        50883303,
        50882177,
        50884284,
        50884682,
        50884548,
        50881165,
        50884519,
        50885529,
        50884414,
        50883197,
        50882448,
        50881652,
        50884017,
        50882054,
        50880949,
        50885091,
        50881301,
        50883824,
        50884219,
        50883637,
        50883496,
        50883301,
        50882578,
        50883044,
        50882982,
        50882753,
        50882278,
        50882137,
        50882010,
        50882009,
        50881961,
        50881942,
        50881545,
        50885628,
        50881322,
        50881196,
        50881082,
        50880997,
        50880970,
        50880735,
        50886268,
        50882589,
        50883947,
        50880826,
        50883448,
        50881840,
        50886162,
        50886062,
        50885926,
        50885745,
        50885582,
        50885118,
        50885442,
        50884484,
        50885285,
        50884811,
        50885574,
        50885161,
        50885373,
        50883704,
        50883653,
        50883940,
        50884838,
        50884200,
        50882941,
        50883292,
        50885070,
        50883176,
        50883418,
        50882903,
        50884350,
        50883973,
        50884449,
        50881913,
        50883885,
        50882932,
        50881213,
        50882362,
        50882885,
        50882666,
        50883858,
        50882479,
        50882149,
        50882672,
        50881472,
        50880887,
        50882971,
        50883312,
        50881042,
        50881926,
        50881962,
        50882098,
        50882461,
        50881275,
        50880726,
        50882124,
        50882296,
        50882485,
        50881845,
        50882308,
        50884210,
        50881920,
        50882284,
        50883560,
        50880912,
        50883309,
        50880703,
        50883458,
        50882134,
        50880910,
        50881540,
        50882276,
        50884187,
        50881465,
        50881227,
        50882749,
        50885481,
        50883011,
        50881041,
        50884745,
        50881627,
        50881197,
        50882845,
        50882210,
        50880711,
        50881464,
        50883908,
        50884503,
        50881211,
        50880572,
        50884642,
        50881126,
        50881173
      ],
      "score": 233,
      "text": "What are you working on? What have you been curious about lately?",
      "time": 1797191917,
      "title": "Ask HN: What are you working on? (December 2026)",
      "type": "story"
    },
    {
      "by": "jinqueeny",
      "descendants": 6,
      "id": 50788156,
      "kids": [
        50885892,
        50885689,
        50885825
      ],
      "score": 28,
      "time": 1796593635,
      "title": "Slatedb, Etcd in Rust",
      "type": "story",
      "url": "https://github.com/slatedb/slatedb"
    },
    {
      "by": "tommygamedev",
      "descendants": 18,
      "id": 50854572,
      "kids": [
        50885770,
        50886105,
        50886201,
        50886072,
        50886060,
        50886119,
        50885172,
        50885195,
        50885618,
        50885301,
        50854687,
        50885635,
        50885465,
        50885451,
        50861369
      ],
      "score": 34,
      "text": "The concept of the game is figuring out how to guide lasers to their objectives using mirrors and later other mechanics like beam splitters, portals, linked grids and more.<p>The game has an added element of finding the solution that gets every star, which requires using all pieces on the board, and there’s only one such solution per level.<p>If the introduction levels are too slow for you, you can give the daily puzzles a try. The daily puzzles come with 3 modes:<p>- Standard: a puzzle like the chapter levels, but with all mechanics allowed (excluding linked grids)<p>- Speed: a challenge to see how fast you can solve the puzzle. Only a solution with every star stops the timer. See how you compare to other players that day<p>- Hardcore: the laser device starts out disabled, but other pieces can still be rotated. The positions of the lasers are known, but you don’t know which of the four possible directions they&#x27;re pointing. Only one direction is the correct one and will solve the puzzle with every star. Can you find it?<p>Each chapter takes place in a different world, with its own artwork and music. As you play, you collect runes that will open a portal to the next world, with the goal of returning to your home world.<p>Game development:\nThe levels are created procedurally with a generator and filtered by a set of rules and conditions, the levels are picked by an agent judge panel and then finally reviewed by me before being put into the game. This was honestly the most challenging part. AI doesn’t understand well what “fun” and “challenging” means to a human, and these concepts are also hard to put into concrete metrics that you can measure. It took a lot of playtesting and iterations to get right.<p>I’m still working on improving the game, so any feedback is appreciated!<p>AI disclosure: the code is written with Claude Code, and I’ve used ChatGPT’s image generator for artwork. The sounds are created on Elevenlabs and the music with Google Flow Music.",
      "time": 1797003663,
      "title": "Show HN: A logic puzzle game where you guide lasers with mirrors and portals",
      "type": "story",
      "url": "https://lasergrid.app/?from=rd-hn2"
    },
    {
      "by": "bitrotlab",
      "descendants": 1,
      "id": 50853857,
      "kids": [
        50886204,
        50886211,
        50853858
      ],
      "score": 13,
      "time": 1797000742,
      "title": "An Interactive HDD Simulator",
      "type": "story",
      "url": "https://bitrotlab.com/hdd-simulator/"
    },
    {
      "by": "leephillips",
      "descendants": 139,
      "id": 50839932,
      "kids": [
        50880011,
        50881786,
        50886124,
        50886265,
        50880945,
        50885101,
        50880634,
        50882851,
        50881302,
        50879831,
        50882976,
        50884416,
        50880482,
        50879993,
        50880679,
        50880573,
        50881864,
        50879874,
        50880254
      ],
      "score": 309,
      "time": 1796918076,
      "title": "The SØPHIA Android app can spot undercover cop cars using WiFi and Bluetooth",
      "type": "story",
      "url": "https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth"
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
      "title": "And now we are Rust",
      "url": "https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089",
      "score": 62,
      "comments": 13,
      "tags": [
        "release",
        "rust"
      ],
      "id": "fo3c2p"
    },
    {
      "title": "Stop the STOP CSAM Act",
      "url": "https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/",
      "score": 70,
      "comments": 10,
      "tags": [
        "law",
        "privacy"
      ],
      "id": "uw6jqr"
    },
    {
      "title": "Multiple Return Values, Without Boxing",
      "url": "https://jnkr.tech/blog/unboxed-multiple-returns",
      "score": 16,
      "comments": 5,
      "tags": [
        "javascript",
        "performance"
      ],
      "id": "gt11rp"
    },
    {
      "title": "goboscript is a text-based programming language that compiles to Scratch",
      "url": "https://aspiz.uk/goboscript/docs/getting-started/basic-examples.html",
      "score": 2,
      "comments": 0,
      "tags": [
        "compilers"
      ],
      "id": "ylj6dt"
    },
    {
      "title": "Rust needs to decentralize",
      "url": "https://jyn.dev/rust-needs-to-decentralize/",
      "score": 25,
      "comments": 10,
      "tags": [
        "culture",
        "rust"
      ],
      "id": "y0zb5t"
    },
    {
      "title": "A Language For Nobody",
      "url": "https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/",
      "score": 3,
      "comments": 0,
      "tags": [
        "ai"
      ],
      "id": "byrvks"
    },
    {
      "title": "JXL Art Gallery – JPEG XL",
      "url": "https://jpegxl.info/art/",
      "score": 85,
      "comments": 5,
      "tags": [
        "art"
      ],
      "id": "sc7ltz"
    },
    {
      "title": "Is xsync.Map Still Worth It After Go's sync.Map Rewrite?",
      "url": "https://puzpuzpuz.dev/is-xsync-map-still-worth-it-after-go-s-sync-map-rewrite",
      "score": 6,
      "comments": 0,
      "tags": [
        "go"
      ],
      "id": "cqd9nn"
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
      "forks": 3570,
      "added_stars": 32751,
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
      "forks": 9772,
      "added_stars": 6723,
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
      "forks": 7619,
      "added_stars": 16915,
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
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6766,
      "added_stars": 14691,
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
      "forks": 1266,
      "added_stars": 11037,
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
      "forks": 24345,
      "added_stars": 14288,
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
      "forks": 10030,
      "added_stars": 11869,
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
          "username": "basil-k-aji-dev",
          "href": "https://github.com/basil-k-aji-dev",
          "avatar": "https://avatars.githubusercontent.com/u/70605804"
        },
        {
          "username": "readlnh",
          "href": "https://github.com/readlnh",
          "avatar": "https://avatars.githubusercontent.com/u/16349082"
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
      "forks": 1593,
      "added_stars": 7007,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2202,
      "added_stars": 5659,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7939,
      "added_stars": 4594,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17166,
      "added_stars": 14828,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2519,
      "added_stars": 2127,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2575,
      "added_stars": 2883,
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
      "forks": 3620,
      "added_stars": 4586,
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
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "siddikisahil47",
          "href": "https://github.com/siddikisahil47",
          "avatar": "https://avatars.githubusercontent.com/u/134954614"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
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
      "forks": 4601,
      "added_stars": 6917,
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
      "author": "PostHog",
      "repo": "posthog",
      "avatar": "https://github.com/PostHog.png",
      "repo_link": "https://github.com/PostHog/posthog",
      "desc": "🦔 PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3808,
      "added_stars": 875,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Gilbert09",
          "href": "https://github.com/Gilbert09",
          "avatar": "https://avatars.githubusercontent.com/u/1459269"
        },
        {
          "username": "pauldambra",
          "href": "https://github.com/pauldambra",
          "avatar": "https://avatars.githubusercontent.com/u/984817"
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
      "forks": 567,
      "added_stars": 457,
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
      "author": "yt-dlp",
      "repo": "yt-dlp",
      "avatar": "https://github.com/yt-dlp.png",
      "repo_link": "https://github.com/yt-dlp/yt-dlp",
      "desc": "A feature-rich command-line audio/video downloader",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 19152,
      "added_stars": 8305,
      "builtBy": [
        {
          "username": "dstftw",
          "href": "https://github.com/dstftw",
          "avatar": "https://avatars.githubusercontent.com/u/1908898"
        },
        {
          "username": "phihag",
          "href": "https://github.com/phihag",
          "avatar": "https://avatars.githubusercontent.com/u/779568"
        },
        {
          "username": "pukkandan",
          "href": "https://github.com/pukkandan",
          "avatar": "https://avatars.githubusercontent.com/u/6623388"
        },
        {
          "username": "remitamine",
          "href": "https://github.com/remitamine",
          "avatar": "https://avatars.githubusercontent.com/u/10879694"
        },
        {
          "username": "jaimeMF",
          "href": "https://github.com/jaimeMF",
          "avatar": "https://avatars.githubusercontent.com/u/1239727"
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
      "forks": 1864,
      "added_stars": 7667,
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
      "forks": 1822,
      "added_stars": 9345,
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
      "author": "backnotprop",
      "repo": "plannotator",
      "avatar": "https://github.com/backnotprop.png",
      "repo_link": "https://github.com/backnotprop/plannotator",
      "desc": "The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1410,
      "added_stars": 7153,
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
      "author": "pingdotgg",
      "repo": "t3code",
      "avatar": "https://github.com/pingdotgg.png",
      "repo_link": "https://github.com/pingdotgg/t3code",
      "desc": "The best way to control Claude Code, Codex and more from any computer or phone",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 16832,
      "added_stars": 40460,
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
      "forks": 2821,
      "added_stars": 7838,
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
      "forks": 653,
      "added_stars": 4691,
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
      "forks": 11662,
      "added_stars": 56134,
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
      "author": "nightly-labs",
      "repo": "openbot",
      "avatar": "https://github.com/nightly-labs.png",
      "repo_link": "https://github.com/nightly-labs/openbot",
      "desc": "OpenBot — Run a team of AI agents on your computer. Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1648,
      "added_stars": 9307,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Sniezka1927",
          "href": "https://github.com/Sniezka1927",
          "avatar": "https://avatars.githubusercontent.com/u/48182795"
        },
        {
          "username": "NorbertBodziony",
          "href": "https://github.com/NorbertBodziony",
          "avatar": "https://avatars.githubusercontent.com/u/38857779"
        },
        {
          "username": "nrb-dev",
          "href": "https://github.com/nrb-dev",
          "avatar": "https://avatars.githubusercontent.com/u/90916274"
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
      "forks": 11607,
      "added_stars": 19349,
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
      "forks": 1646,
      "added_stars": 8303,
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
      "author": "ag-ui-protocol",
      "repo": "ag-ui",
      "avatar": "https://github.com/ag-ui-protocol.png",
      "repo_link": "https://github.com/ag-ui-protocol/ag-ui",
      "desc": "AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2027,
      "added_stars": 5789,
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
      "author": "microsoft",
      "repo": "playwright",
      "avatar": "https://github.com/microsoft.png",
      "repo_link": "https://github.com/microsoft/playwright",
      "desc": "Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7172,
      "added_stars": 2550,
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
      "forks": 3904,
      "added_stars": 4426,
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
      "forks": 9776,
      "added_stars": 13919,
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
      "author": "milind-soni",
      "repo": "OpenMausBot",
      "avatar": "https://github.com/milind-soni.png",
      "repo_link": "https://github.com/milind-soni/OpenMausBot",
      "desc": "Open-source Grok Bot alternative with a virtual machine that bots can use",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4638,
      "added_stars": 10370,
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
      "author": "GoogleChrome",
      "repo": "modern-web-guidance-src",
      "avatar": "https://github.com/GoogleChrome.png",
      "repo_link": "https://github.com/GoogleChrome/modern-web-guidance-src",
      "desc": "Keep your coding agent up to date with the latest web best practices",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 773,
      "added_stars": 8300,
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
      "forks": 7214,
      "added_stars": 3830,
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
      "author": "a2ui-project",
      "repo": "a2ui",
      "avatar": "https://github.com/a2ui-project.png",
      "repo_link": "https://github.com/a2ui-project/a2ui",
      "desc": "Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1573,
      "added_stars": 2465,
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
      "author": "getpaseo",
      "repo": "paseo",
      "avatar": "https://github.com/getpaseo.png",
      "repo_link": "https://github.com/getpaseo/paseo",
      "desc": "Orchestrate multiple coding agents from desktop and mobile",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3476,
      "added_stars": 4178,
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
      "author": "yc-software",
      "repo": "qm",
      "avatar": "https://github.com/yc-software.png",
      "repo_link": "https://github.com/yc-software/qm",
      "desc": "Multiplayer agent harness for teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2062,
      "added_stars": 968,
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
          "username": "evebouf",
          "href": "https://github.com/evebouf",
          "avatar": "https://avatars.githubusercontent.com/u/103564765"
        },
        {
          "username": "farzaank",
          "href": "https://github.com/farzaank",
          "avatar": "https://avatars.githubusercontent.com/u/39839866"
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
      "forks": 61850,
      "added_stars": 4993,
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
      "title": "You don't have to want to be a developer to build something anymore 🛠️",
      "description": "Hi friends!   A few weeks ago, I shared that the podcast I learned to code with is back. That I used...",
      "url": "https://dev.to/codenewbie/you-dont-have-to-want-to-be-a-developer-to-build-something-anymore-10ac",
      "tags": "vibecoding, ai, discuss, beginners",
      "reactions": 52,
      "comments": 15,
      "reading_time": 4,
      "author": "lolocoding"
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
      "title": "Congrats to the Presage SmartSpectra SDK Challenge Winners!",
      "description": "We are excited to announce the winners of the Presage SmartSpectra SDK Challenge!  We asked you to...",
      "url": "https://dev.to/devteam/congrats-to-the-presage-smartspectra-sdk-challenge-winners-563b",
      "tags": "presagechallenge, devchallenge, ai",
      "reactions": 59,
      "comments": 13,
      "reading_time": 5,
      "author": "heyitsjem"
    },
    {
      "title": "Gemma 4 E2B on an Intel Iris Xe Laptop at Every Power Profile",
      "description": "Gemma 4 E2B on the Iris Xe GPU and the CPU of a Core i7-1360P laptop, through llama.cpp, under the low-power, balanced and performance platform profiles, three passes each. The GPU reads prompts of 64 tokens or more 1.81x to 4.01x faster than the CPU; the two generate level at balanced and performance; at low-power the GPU's speed follows the clock it holds.",
      "url": "https://dev.to/gde/gemma-4-e2b-on-an-intel-iris-xe-laptop-at-every-power-profile-1lo2",
      "tags": "gemma, intel, vulkan, llm",
      "reactions": 20,
      "comments": 4,
      "reading_time": 13,
      "author": "xbill"
    },
    {
      "title": "Muse as Brain: Thin-Brain + Home-Hands Architecture and Token Economics",
      "description": "Subtitle: Why keeping your cloud AI assistant thin—and offloading execution to isolated workstation...",
      "url": "https://dev.to/gde/muse-as-brain-thin-brain-home-hands-architecture-and-token-economics-l2e",
      "tags": "ai, agents, google, programming",
      "reactions": 16,
      "comments": 6,
      "reading_time": 6,
      "author": "jimmyliao"
    },
    {
      "title": "Developer tool discovery is happening inside the agent",
      "description": "How is agentic coding changing how developers discover tools?",
      "url": "https://blog.mlh.com/developer-tool-discovery-is-happening-inside-the-agent-1p73",
      "tags": "devrel, ai, marketing",
      "reactions": 38,
      "comments": 2,
      "reading_time": 3,
      "author": "matthewrevell"
    },
    {
      "title": "On an 8 GB GPU, Gemma 4 E2B Keeps Up With the 12B on Charts",
      "description": "Gemma 4 E2B answered as many ChartQA questions as the 12B on an 8 GB RTX 3050, 290 of 500 against 285 at 280 image tokens. Size pays on diagrams, where the 12B leads 408 to 218, and E2B and E4B transcribe speech at 1.6 to 1.8x Whisper's error rate.",
      "url": "https://dev.to/gde/on-an-8-gb-gpu-gemma-4-e2b-keeps-up-with-the-12b-on-charts-3gh4",
      "tags": "gemma, llm, vision, speech",
      "reactions": 18,
      "comments": 5,
      "reading_time": 12,
      "author": "xbill"
    },
    {
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 134,
      "comments": 88,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Nano Banana 3: What Changed? What's New?",
      "description": "Nano Banana 3 bills $0.0336 per 1K image, the same as 2.1, and printed only the requested poster text in 8 of 10 runs against 0 of 10 for Nano Banana 2 and 2 Lite. Of the five models tested, only it accepted transparent PNGs, upscaling, layered SVG and 8K.",
      "url": "https://dev.to/gde/nano-banana-3-what-changed-whats-new-1le8",
      "tags": "gemini, ai, mcp, benchmark",
      "reactions": 28,
      "comments": 2,
      "reading_time": 10,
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
      "title": "ASNIPP v2 Development Update #1: The Snipping Tool Alternative With a Memory 🧠📸",
      "description": "Hi, it's me again! 👋   Remember when I said I was building my first C++ app? I'm building my...",
      "url": "https://dev.to/akhourianmolkumar/asnipp-v2-development-update-1-the-snipping-tool-alternative-with-a-memory-22p",
      "tags": "cpp, showdev, beginners, productivity",
      "reactions": 43,
      "comments": 33,
      "reading_time": 3,
      "author": "akhourianmolkumar"
    },
    {
      "title": "How to Keep Control of AI Agent Teams",
      "description": "When you run one coding agent, control is easy. You start it, you watch it, you read the diff and you...",
      "url": "https://dev.to/therealmrmumba/how-to-keep-control-of-ai-agent-teams-oe9",
      "tags": "webdev, ai, productivity",
      "reactions": 44,
      "comments": 8,
      "reading_time": 9,
      "author": "therealmrmumba"
    },
    {
      "title": "My GSoC 2026 attempt: I wasn't selected, but my first PR got merged into Meshery",
      "description": "I found out my PR was merged while sitting in an auto, on my way back to college with my luggage.  I...",
      "url": "https://dev.to/silapareddypraveenkumarreddy/my-gsoc-2026-attempt-i-wasnt-selected-but-my-first-pr-got-merged-into-meshery-3oga",
      "tags": "googlesummerofcode, opensource, beginners, productivity",
      "reactions": 6,
      "comments": 2,
      "reading_time": 5,
      "author": "silapareddypraveenkumarreddy"
    },
    {
      "title": "Measuring Autonomy: Why AI Task Completion Rate Lies to You",
      "description": "An agent can complete 100% of tasks while requiring human intervention on every single one.  That's...",
      "url": "https://dev.to/sriharsha_cr/measuring-autonomy-why-ai-task-completion-rate-lies-to-you-27mi",
      "tags": "agents, devops, aiops, productivity",
      "reactions": 1,
      "comments": 2,
      "reading_time": 4,
      "author": "sriharsha_cr"
    },
    {
      "title": "Your coding agents won't log their own failures. Read the forge instead",
      "description": "A five-month production study of an autonomous coding pipeline found every self-reported metric empty. What survived, and a template to copy.",
      "url": "https://dev.to/humanonmute401/your-coding-agents-wont-log-their-own-failures-read-the-forge-instead-1a4",
      "tags": "ai, git, devops, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "humanonmute401"
    },
    {
      "title": "Your LLM Wiki Has 21,000 Links. I Wrote a Link Audit for That.",
      "description": "On 14 December 2026, Arif Padaria posted the numbers from an audit of his Markdown vault. He doesn't...",
      "url": "https://dev.to/affineofficial/your-llm-wiki-has-21000-links-i-wrote-a-link-audit-for-that-23b1",
      "tags": "ai, opensource, productivity, python",
      "reactions": 0,
      "comments": 0,
      "reading_time": 16,
      "author": "donqu1xote"
    },
    {
      "title": "We moved five house rules to line 594 of CLAUDE.md and AGENTS.md. Claude Code still obeyed all five. Codex answered NONE.",
      "description": "Our codeword post checked which instruction files Claude Code, Codex and Copilot load. In the...",
      "url": "https://dev.to/joshinamsterdamai/we-moved-five-house-rules-to-line-594-of-claudemd-and-agentsmd-claude-code-still-obeyed-all-5b68",
      "tags": "ai, claudecode, codex, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "joshinamsterdamai"
    },
    {
      "title": "We told a Claude Code agent the ticket was taken. It pushed a duplicate anyway, 9 times out of 10. A claim branch stopped it 10 of 10.",
      "description": "Ten days ago we gave the same ticket to two Claude Code agents, 30 times. They wrote the same code...",
      "url": "https://dev.to/joshinamsterdamai/we-told-a-claude-code-agent-the-ticket-was-taken-it-pushed-a-duplicate-anyway-9-times-out-of-10-4fpl",
      "tags": "ai, git, claudecode, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "joshinamsterdamai"
    },
    {
      "title": "Automatic Cannot-Proceed Would Have Killed 27 Solved Jobs",
      "description": "\"Automatic\" is the word that breaks it.  The suggestion sounded clean. When the guard removes a tool...",
      "url": "https://dev.to/aheadkit/automatic-cannot-proceed-would-have-killed-27-solved-jobs-4bej",
      "tags": "ai, discuss, programming, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "aheadkit"
    },
    {
      "title": "I Turned a $70 Orange Pi Into a Network-Attached AI Accelerator",
      "description": "52 FPS. Four concurrent video streams. One $70 board. All inference offloaded from my...",
      "url": "https://dev.to/jeremsix/i-turned-a-70-orange-pi-into-a-network-attached-ai-accelerator-55jg",
      "tags": "opensource, productivity, architecture, showdev",
      "reactions": 1,
      "comments": 8,
      "reading_time": 6,
      "author": "jeremsix"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

