# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-21 06:31:31 UTC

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
      "forks": 1462,
      "added_stars": 3746,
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
      "forks": 2857,
      "added_stars": 4725,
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
      "author": "DietrichGebert",
      "repo": "ponytail",
      "avatar": "https://github.com/DietrichGebert.png",
      "repo_link": "https://github.com/DietrichGebert/ponytail",
      "desc": "Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12813,
      "added_stars": 5590,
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
      "author": "tt-a1i",
      "repo": "archify",
      "avatar": "https://github.com/tt-a1i.png",
      "repo_link": "https://github.com/tt-a1i/archify",
      "desc": "Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7767,
      "added_stars": 3225,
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
      "author": "juliangarnier",
      "repo": "anime",
      "avatar": "https://github.com/juliangarnier.png",
      "repo_link": "https://github.com/juliangarnier/anime",
      "desc": "JavaScript animation engine",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5204,
      "added_stars": 540,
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
      "author": "HiveForensics-AI",
      "repo": "knolo-core",
      "avatar": "https://github.com/HiveForensics-AI.png",
      "repo_link": "https://github.com/HiveForensics-AI/knolo-core",
      "desc": "The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 339,
      "added_stars": 568,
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
      "author": "amElnagdy",
      "repo": "delegate-skills",
      "avatar": "https://github.com/amElnagdy.png",
      "repo_link": "https://github.com/amElnagdy/delegate-skills",
      "desc": "Delegate a coding task to a separate coding agent CLI, review the diff, land the commit yourself — one per implementer.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 239,
      "added_stars": 157,
      "builtBy": [
        {
          "username": "amElnagdy",
          "href": "https://github.com/amElnagdy",
          "avatar": "https://avatars.githubusercontent.com/u/7650147"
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
          "username": "h-zahran",
          "href": "https://github.com/h-zahran",
          "avatar": "https://avatars.githubusercontent.com/u/39742364"
        },
        {
          "username": "ElDEEB21",
          "href": "https://github.com/ElDEEB21",
          "avatar": "https://avatars.githubusercontent.com/u/116762512"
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
      "forks": 2277,
      "added_stars": 1095,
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
      "desc": "Local-first desktop app with multi-device sync. Track token usage, costs, limits, and sessions across 57+ AI coding tools — Claude Code, Codex, Cursor, OpenCode, Antigravity, OpenClaw, and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 458,
      "added_stars": 471,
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
      "author": "dnshe",
      "repo": "DNSHE-FreeDomains",
      "avatar": "https://github.com/dnshe.png",
      "repo_link": "https://github.com/dnshe/DNSHE-FreeDomains",
      "desc": "🌐 DNSHE — Free subdomains for developers, with Anycast DNS, a REST API, and free renewal within 180 days before expiry. Available suffixes: us.ci, cc.cd, de5.net, ccwu.cc.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 597,
      "added_stars": 1214,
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
      "author": "poteto",
      "repo": "hiring-without-whiteboards",
      "avatar": "https://github.com/poteto.png",
      "repo_link": "https://github.com/poteto/hiring-without-whiteboards",
      "desc": "⭐️ Companies that don't have a broken hiring process",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 4037,
      "added_stars": 352,
      "builtBy": [
        {
          "username": "poteto",
          "href": "https://github.com/poteto",
          "avatar": "https://avatars.githubusercontent.com/u/1390709"
        },
        {
          "username": "desjardinsalec",
          "href": "https://github.com/desjardinsalec",
          "avatar": "https://avatars.githubusercontent.com/u/147104355"
        },
        {
          "username": "abdusabri",
          "href": "https://github.com/abdusabri",
          "avatar": "https://avatars.githubusercontent.com/u/25670682"
        },
        {
          "username": "theflippedbit",
          "href": "https://github.com/theflippedbit",
          "avatar": "https://avatars.githubusercontent.com/u/7685578"
        }
      ]
    },
    {
      "author": "HaD0Yun",
      "repo": "CozyClay",
      "avatar": "https://github.com/HaD0Yun.png",
      "repo_link": "https://github.com/HaD0Yun/CozyClay",
      "desc": "Open source previs software in the browser: block a scene, pose characters, author camera moves and cuts, then take the same shots to an AI video model. CozyClay Desktop (Mac app) is a separate product: questions on Discord.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 225,
      "added_stars": 163,
      "builtBy": [
        {
          "username": "HaD0Yun",
          "href": "https://github.com/HaD0Yun",
          "avatar": "https://avatars.githubusercontent.com/u/102889891"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sisyphus-dev-ai",
          "href": "https://github.com/sisyphus-dev-ai",
          "avatar": "https://avatars.githubusercontent.com/u/238992291"
        },
        {
          "username": "Eastsidegunn",
          "href": "https://github.com/Eastsidegunn",
          "avatar": "https://avatars.githubusercontent.com/u/86390053"
        },
        {
          "username": "jeongpiano",
          "href": "https://github.com/jeongpiano",
          "avatar": "https://avatars.githubusercontent.com/u/69761728"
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
Request error: Request failed with status code 404
✖ Request failed. Check network/API settings and try again.
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "v_e_r_n_e",
      "descendants": 480,
      "id": 50983207,
      "kids": [
        50984833,
        50984603,
        50984716,
        50984855,
        50984625,
        50985789,
        50985708,
        50986449,
        50986162,
        50984467,
        50984989,
        50984622,
        50985754,
        50984640,
        50985767,
        50985208,
        50985555,
        50985874,
        50985902,
        50984971,
        50985373,
        50985543,
        50985696,
        50985139,
        50985999,
        50984828,
        50984895,
        50984990,
        50984604,
        50985561,
        50985109,
        50984983,
        50984408,
        50986617,
        50985917,
        50985237,
        50986199,
        50986201,
        50984240,
        50984318,
        50984460,
        50983482,
        50984432,
        50986299,
        50984925,
        50985864,
        50986252,
        50986153,
        50985060,
        50984916,
        50986406,
        50986286,
        50986359,
        50986214,
        50985523,
        50986353,
        50984824,
        50986593,
        50984835,
        50984954,
        50985785,
        50986457,
        50985264,
        50985460,
        50984512,
        50986218,
        50985014,
        50985718,
        50984776,
        50985776,
        50986110,
        50985951,
        50985494,
        50986200,
        50984412,
        50986282,
        50984762,
        50984766,
        50984908,
        50985504,
        50984574,
        50984165
      ],
      "score": 1004,
      "time": 1797810636,
      "title": "Goodbye, Anthropic",
      "type": "story",
      "url": "https://verne.sh/goodbye-anthropic/"
    },
    {
      "by": "zanek",
      "descendants": 160,
      "id": 50983657,
      "kids": [
        50986553,
        50985071,
        50986241,
        50983886,
        50985045,
        50983829,
        50985160,
        50984757,
        50985879,
        50985676,
        50984977,
        50984926,
        50984994,
        50984455,
        50985101,
        50985681,
        50984282,
        50984808,
        50986445,
        50985980,
        50984325,
        50985564,
        50984903,
        50985117,
        50984518,
        50985215,
        50983730,
        50986192,
        50986160,
        50986048,
        50985602,
        50984453,
        50986096,
        50984988,
        50985553
      ],
      "score": 480,
      "time": 1797813677,
      "title": "Anthropic's Endgame: AI Guardrails Enforced by Law, Verified by Cryptography",
      "type": "story",
      "url": "https://danclark.org/blog/anthropic-verified-ai-guardrails"
    },
    {
      "by": "nreece",
      "descendants": 87,
      "id": 50984235,
      "kids": [
        50986611,
        50985261,
        50985866,
        50985291,
        50984811,
        50985409,
        50985539,
        50985596,
        50986319,
        50984887,
        50985000,
        50985383,
        50985801,
        50985583,
        50986368,
        50986607,
        50986472,
        50986251,
        50985984,
        50985365,
        50984933,
        50985037,
        50984866,
        50986545,
        50986269,
        50986469,
        50985073,
        50985786,
        50984883,
        50985061,
        50985573,
        50984804,
        50985560,
        50984897,
        50986167,
        50984799,
        50985897,
        50985841,
        50984815,
        50985576,
        50985151,
        50984446,
        50985657,
        50985833
      ],
      "score": 190,
      "time": 1797818311,
      "title": "EY study: 58% employees say checking the output of AI agents takes more effort",
      "type": "story",
      "url": "https://www.ey.com/en_gl/newsroom/2026/12/ey-study-finds-ai-is-everywhere-but-value-is-lost-where-work-hasnt-been-redesigned"
    },
    {
      "by": "sdko",
      "descendants": 174,
      "id": 50980867,
      "kids": [
        50983394,
        50984401,
        50983200,
        50980927,
        50983133,
        50983739,
        50983125,
        50984575,
        50985660,
        50984500,
        50983290,
        50983916,
        50982980,
        50984285,
        50983105,
        50981621,
        50986068,
        50982345,
        50981007,
        50983156,
        50984690,
        50982536,
        50984289,
        50983167,
        50985094,
        50982278,
        50981472,
        50983735,
        50982929,
        50983094,
        50982194
      ],
      "score": 629,
      "time": 1797796325,
      "title": "I got a live feed of everyone's Gemini chat titles",
      "type": "story",
      "url": "https://paul.koeck.dev/writeups/gemini-chat-titles"
    },
    {
      "by": "tomclancy",
      "descendants": 53,
      "id": 50983461,
      "kids": [
        50984473,
        50983936,
        50983873,
        50986207,
        50985751,
        50983818,
        50984583,
        50984429,
        50983926,
        50985877,
        50984142
      ],
      "score": 128,
      "time": 1797812536,
      "title": "Japan's smartphone act at one year: app fees fall, 4% switched browser or search",
      "type": "story",
      "url": "https://tokyobrief.com/articles/japan-smartphone-act-one-year-app-fees-choice-screens"
    },
    {
      "by": "pcvarmint",
      "descendants": 67,
      "id": 50984048,
      "kids": [
        50986181,
        50984534,
        50984684,
        50985072,
        50984230,
        50985136,
        50984537,
        50985364,
        50986512,
        50985098,
        50985153,
        50985379,
        50984278,
        50984620,
        50986548,
        50985570
      ],
      "score": 361,
      "time": 1797816652,
      "title": "Anthropic to block Claude from being used to pretrain new AI models",
      "type": "story",
      "url": "https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html"
    },
    {
      "by": "csomar",
      "descendants": 1061,
      "id": 50977627,
      "kids": [
        50979500,
        50983335,
        50981564,
        50980813,
        50980227,
        50986237,
        50981229,
        50983180,
        50981157,
        50980753,
        50980244,
        50978531,
        50980194,
        50980637,
        50978980,
        50980839,
        50980446,
        50982204,
        50980682,
        50979260,
        50985710,
        50981613,
        50982229,
        50986263,
        50981734,
        50985179,
        50983103,
        50980306,
        50981784,
        50978476,
        50985436,
        50986317,
        50983910,
        50980255,
        50982614,
        50983539,
        50982419,
        50983109,
        50981939,
        50983862,
        50981645,
        50982525,
        50985137,
        50981251,
        50983570,
        50978760,
        50978965,
        50980953,
        50984098,
        50981208,
        50985466,
        50984049,
        50982970,
        50983995,
        50981464,
        50981606,
        50983142,
        50984470,
        50982947,
        50982605,
        50980321,
        50985582,
        50982524,
        50981525,
        50983429,
        50986044,
        50984053,
        50981025,
        50982032,
        50982143,
        50977878,
        50982183,
        50982011,
        50984043,
        50980359,
        50981981,
        50980404,
        50985777,
        50984914,
        50986213,
        50980580,
        50983336,
        50981029,
        50981946,
        50981732,
        50980584,
        50986032,
        50981819,
        50984135,
        50985441,
        50981582,
        50983300,
        50979065,
        50985016,
        50978715,
        50982139,
        50980373,
        50981867,
        50981263,
        50983892,
        50978947,
        50983643,
        50980810,
        50982642,
        50981287,
        50981006,
        50980533,
        50984047,
        50980972,
        50977860,
        50980538,
        50983780,
        50981959,
        50980335,
        50980951,
        50977857,
        50984671,
        50983981,
        50981118,
        50983835,
        50979000,
        50983627,
        50979047,
        50980719,
        50978546,
        50984273,
        50978370,
        50982070,
        50986247,
        50982518,
        50981399,
        50978059,
        50981532,
        50981591,
        50983079,
        50980954,
        50981102,
        50983560,
        50983187,
        50981234,
        50983351,
        50980544,
        50981869,
        50978920,
        50980432,
        50983869,
        50980899,
        50983382,
        50983071,
        50982852,
        50980390,
        50983005,
        50980840,
        50981064,
        50979037,
        50982808,
        50978660,
        50985717,
        50980338,
        50981271,
        50984395,
        50983299,
        50985217,
        50977675,
        50978755,
        50981210,
        50982393,
        50977869,
        50980757,
        50977909,
        50981095,
        50982895,
        50980770,
        50980558,
        50980466,
        50981129,
        50984647,
        50980402,
        50981221,
        50983568,
        50981736,
        50984069,
        50981325,
        50983143,
        50980778,
        50978966,
        50981081,
        50983134,
        50980396,
        50983783,
        50980285,
        50985839,
        50982477,
        50981132,
        50978749,
        50978429,
        50982367,
        50980502,
        50980570,
        50982772,
        50984599,
        50982678,
        50978905,
        50981510,
        50981443,
        50980336,
        50980625,
        50986598,
        50986565,
        50986148,
        50984397,
        50978698,
        50986491,
        50982447,
        50984051,
        50980771,
        50982972,
        50981047,
        50986401,
        50980735,
        50982277,
        50984755,
        50983292,
        50981214,
        50986458,
        50983055,
        50983546,
        50981762,
        50983484,
        50981797,
        50982009,
        50985816,
        50980868,
        50979208,
        50981596,
        50981357,
        50981111,
        50981594,
        50981492,
        50980775,
        50980522,
        50980138,
        50982239,
        50981634,
        50980644,
        50980960,
        50982949,
        50979045,
        50980994,
        50981563,
        50981722,
        50981832,
        50981182,
        50978936,
        50982074,
        50984999,
        50982388,
        50981964,
        50981318,
        50981356,
        50978699,
        50984288,
        50984105,
        50982127,
        50984468,
        50981008,
        50980952,
        50980330,
        50982853,
        50980749,
        50984046,
        50979021,
        50982689,
        50982237,
        50979502,
        50978834,
        50984447,
        50983554,
        50983921,
        50983281,
        50983536,
        50983396,
        50984016,
        50981705,
        50982396,
        50981701,
        50980594,
        50983788,
        50985463,
        50982620,
        50980634,
        50981573,
        50981175,
        50980430,
        50980870,
        50983453,
        50980745,
        50980766,
        50980470,
        50981331,
        50981763,
        50980642,
        50982034,
        50981662,
        50981349,
        50980692,
        50981238,
        50984371,
        50984309,
        50984198,
        50981066,
        50980457,
        50981201,
        50980805,
        50983975,
        50980943,
        50983211,
        50980900,
        50981880,
        50980384,
        50981524,
        50978740,
        50980326,
        50981018,
        50977897,
        50978993,
        50978836,
        50982297,
        50980315,
        50978519,
        50983033,
        50983825,
        50980427,
        50982864,
        50980919,
        50981814,
        50981638,
        50981253,
        50980607,
        50982262,
        50982241,
        50981826,
        50981738,
        50981677,
        50981475,
        50981368,
        50981252,
        50981149,
        50981088,
        50983967,
        50982803,
        50980869,
        50980786,
        50981110,
        50980553,
        50980546,
        50980334,
        50981952,
        50979609,
        50978831,
        50978819,
        50978690,
        50978411,
        50978754,
        50982392,
        50980295,
        50980152,
        50980750,
        50980380,
        50984919,
        50981916,
        50977850,
        50981539,
        50978942,
        50983615,
        50980859,
        50981420,
        50981823,
        50980542,
        50978471,
        50980736,
        50979126,
        50982606,
        50980715,
        50981822,
        50980458,
        50978354,
        50984890,
        50982883,
        50978794,
        50986093,
        50980695,
        50986210,
        50982658,
        50981541,
        50985961,
        50978848,
        50980986,
        50981686,
        50981059,
        50982391,
        50979090,
        50980772,
        50982223,
        50980590,
        50983078,
        50977988,
        50984253,
        50980474,
        50981393,
        50977884,
        50983225,
        50982230,
        50978954
      ],
      "score": 482,
      "text": "- Use lists instead of long paragraphs. - One prediction per list item.\nHistorical:<p>2026: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=46297348\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=46297348</a><p>2025: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=42490343\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=42490343</a><p>2024: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=38777115\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=38777115</a><p>2023: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=34125628\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=34125628</a><p>2022: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=29746236\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=29746236</a><p>2021: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=25594068\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=25594068</a><p>2020: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=21802596\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=21802596</a><p>2019: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=18753859\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=18753859</a><p>2018: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=16007988\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=16007988</a><p>2017: none?<p>2016: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=10809767\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=10809767</a><p>2015: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=8822723\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=8822723</a><p>2014: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=6994370\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=6994370</a><p>2013: none?<p>2012: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=3395201\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=3395201</a><p>2011: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=1970023\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=1970023</a><p>2010: <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=1025681\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=1025681</a>",
      "time": 1797779161,
      "title": "Ask HN: What are your predictions for 2027?",
      "type": "story"
    },
    {
      "by": "gjuggler",
      "descendants": 0,
      "id": 50951571,
      "score": 44,
      "time": 1797602438,
      "title": "The rise and fall of hallucinated citations",
      "type": "story",
      "url": "https://paperpile.com/blog/rise-and-fall-hallucinations/"
    },
    {
      "by": "ModelForge",
      "descendants": 49,
      "id": 50952276,
      "kids": [
        50982827,
        50980314,
        50981312,
        50980691,
        50980604,
        50980333,
        50981039,
        50981726,
        50984434,
        50981240,
        50984378,
        50986477,
        50986531,
        50983979,
        50980677,
        50980784,
        50980622
      ],
      "score": 408,
      "time": 1797605484,
      "title": "Mistral 5 Architecture Notes",
      "type": "story",
      "url": "https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html"
    },
    {
      "by": "fzumstein",
      "descendants": 12,
      "id": 50950956,
      "kids": [
        50984730,
        50986599,
        50985870,
        50985043,
        50985336,
        50984579,
        50984862,
        50985159
      ],
      "score": 43,
      "time": 1797599381,
      "title": "It took me 13 years to build a successor to Excel VBA",
      "type": "story",
      "url": "https://www.xlwings.org/blog/it-took-me-13-years-to-build-a-vba-successor"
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
      "title": "We have protobuf at home",
      "url": "https://linkdd.github.io/blog/posts/2026-12-20-we-have-protobuf-at-home/",
      "score": 24,
      "comments": 3,
      "tags": [
        "c",
        "programming"
      ],
      "id": "ahbqfs"
    },
    {
      "title": "Adobe Must Die",
      "url": "https://www.youtube.com/watch?v=5Xhs11FMI0w",
      "score": 103,
      "comments": 26,
      "tags": [
        "finance",
        "law",
        "video"
      ],
      "id": "r0swnt"
    },
    {
      "title": "The idea was so cool, I just had to try it",
      "url": "https://unsung.aresluna.org/the-idea-was-so-cool-i-just-had-to-try-it/",
      "score": 59,
      "comments": 4,
      "tags": [
        "design",
        "historical"
      ],
      "id": "ehd2d8"
    },
    {
      "title": "A 17 year old macOS bug",
      "url": "https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug",
      "score": 20,
      "comments": 1,
      "tags": [
        "c",
        "osdev"
      ],
      "id": "prxzq7"
    },
    {
      "title": "Postmortem on Compiler Explorer hacks 2026-12-17 through 2026-12-19",
      "url": "https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593",
      "score": 41,
      "comments": 4,
      "tags": [
        "security"
      ],
      "id": "bqr7fk"
    },
    {
      "title": "yubikey-agent, Now with Post-Quantum SSH Keys",
      "url": "https://words.filippo.io/yubikey-agent-pqc/",
      "score": 13,
      "comments": 0,
      "tags": [
        "release",
        "security"
      ],
      "id": "l1bhmq"
    },
    {
      "title": "How I made a custom game engine and released my first indie game",
      "url": "https://www.youtube.com/watch?v=vgLJN18-FWI",
      "score": 5,
      "comments": 0,
      "tags": [
        "c++",
        "games",
        "graphics",
        "video"
      ],
      "id": "jwv7eq"
    },
    {
      "title": "Ruby 4.1 Is the Most Memory Efficient Version of Ruby",
      "url": "https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/",
      "score": 32,
      "comments": 11,
      "tags": [
        "ruby"
      ],
      "id": "scp6wz"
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
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3671,
      "added_stars": 26947,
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
      "forks": 7827,
      "added_stars": 15273,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10870,
      "added_stars": 6220,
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
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6885,
      "added_stars": 14224,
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
      "forks": 24616,
      "added_stars": 12753,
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
      "forks": 1383,
      "added_stars": 9511,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10092,
      "added_stars": 10441,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2503,
      "added_stars": 2360,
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
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7947,
      "added_stars": 5179,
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
      "forks": 2195,
      "added_stars": 1809,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2382,
      "added_stars": 5283,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 482,
      "added_stars": 619,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 62861,
      "added_stars": 11175,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17408,
      "added_stars": 14474,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2669,
      "added_stars": 2707,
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
      "forks": 3799,
      "added_stars": 5266,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6623,
      "added_stars": 11521,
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
      "author": "ayghri",
      "repo": "i-have-adhd",
      "avatar": "https://github.com/ayghri.png",
      "repo_link": "https://github.com/ayghri/i-have-adhd",
      "desc": "A skill to stop your coding agent from burying the answer. ADHD-friendly output.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3975,
      "added_stars": 5675,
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
      "forks": 19273,
      "added_stars": 8244,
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
      "forks": 12961,
      "added_stars": 68391,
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
      "author": "pingdotgg",
      "repo": "t3code",
      "avatar": "https://github.com/pingdotgg.png",
      "repo_link": "https://github.com/pingdotgg/t3code",
      "desc": "The best way to control Claude Code, Codex and more from any computer or phone",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 17838,
      "added_stars": 40056,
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
      "author": "cursor",
      "repo": "plugins",
      "avatar": "https://github.com/cursor.png",
      "repo_link": "https://github.com/cursor/plugins",
      "desc": "Cursor plugin specification and official plugins",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3065,
      "added_stars": 8997,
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
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1812,
      "added_stars": 7815,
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
      "desc": "Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10402,
      "added_stars": 24064,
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
      "forks": 1645,
      "added_stars": 9373,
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
      "forks": 742,
      "added_stars": 4360,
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
      "author": "firecrawl",
      "repo": "firecrawl",
      "avatar": "https://github.com/firecrawl.png",
      "repo_link": "https://github.com/firecrawl/firecrawl",
      "desc": "Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11704,
      "added_stars": 18164,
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
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7400,
      "added_stars": 4275,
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
      "author": "microsoft",
      "repo": "playwright",
      "avatar": "https://github.com/microsoft.png",
      "repo_link": "https://github.com/microsoft/playwright",
      "desc": "Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7256,
      "added_stars": 2514,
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
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14674,
      "added_stars": 5149,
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
      "author": "getpaseo",
      "repo": "paseo",
      "avatar": "https://github.com/getpaseo.png",
      "repo_link": "https://github.com/getpaseo/paseo",
      "desc": "Orchestrate multiple coding agents from desktop and mobile",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3575,
      "added_stars": 4184,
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
      "forks": 1786,
      "added_stars": 1725,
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
      "author": "vercel-labs",
      "repo": "skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/skills",
      "desc": "The open agent skills tool - npx skills",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4019,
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
          "username": "huozhi",
          "href": "https://github.com/huozhi",
          "avatar": "https://avatars.githubusercontent.com/u/4800338"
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
      "forks": 6467,
      "added_stars": 2980,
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
      "author": "a2ui-project",
      "repo": "a2ui",
      "avatar": "https://github.com/a2ui-project.png",
      "repo_link": "https://github.com/a2ui-project/a2ui",
      "desc": "Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1588,
      "added_stars": 2321,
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
      "author": "yc-software",
      "repo": "qm",
      "avatar": "https://github.com/yc-software.png",
      "repo_link": "https://github.com/yc-software/qm",
      "desc": "Multiplayer agent harness for teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2067,
      "added_stars": 985,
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
      "author": "tashfeenahmed",
      "repo": "freellmapi",
      "avatar": "https://github.com/tashfeenahmed.png",
      "repo_link": "https://github.com/tashfeenahmed/freellmapi",
      "desc": "10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10273,
      "added_stars": 12273,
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
      "author": "upstash",
      "repo": "context7",
      "avatar": "https://github.com/upstash.png",
      "repo_link": "https://github.com/upstash/context7",
      "desc": "Context7 Platform -- Up-to-date docs for AI agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3417,
      "added_stars": 1709,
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
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 92,
      "comments": 53,
      "reading_time": 1,
      "author": "jess"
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
      "title": "How SynthID hides a watermark in AI text (and why it skips code)",
      "description": "A couple of years ago you could catch AI images by counting fingers. Models got better, and people...",
      "url": "https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d",
      "tags": "ai, gemini, machinelearning, python",
      "reactions": 44,
      "comments": 16,
      "reading_time": 7,
      "author": "annthurium"
    },
    {
      "title": "The ADK Hello World on a Cloud TPU VM, Next to Gemma 4",
      "description": "The ADK 2.x hello world agent runs on the host CPU of a Cloud TPU v5e-1 and calls Gemma 4 E2B on vLLM at 127.0.0.1. Scored by code over 200 sessions, it answers right 200 times in 200, at 1.27 seconds per question.",
      "url": "https://dev.to/gde/the-adk-hello-world-on-a-cloud-tpu-vm-next-to-gemma-4-5b9b",
      "tags": "gemma, adk, tpu, vllm",
      "reactions": 17,
      "comments": 1,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "How Do You Diagnose a Headless Cypress Session That Never Reaches a Test?",
      "description": "Cypress accepted my command to run a broken spec. The command exited with code zero. A moment later...",
      "url": "https://dev.to/gde/how-do-you-diagnose-a-headless-cypress-session-that-never-reaches-a-test-43d3",
      "tags": "cypress, testing, webdev, debugging",
      "reactions": 22,
      "comments": 9,
      "reading_time": 3,
      "author": "raju_dandigam"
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
      "title": "Gemini 4 Helium Against Neon, Hydrogen, Carbon, Argon, Flash and Gemma: Same Scores, Smallest Bill",
      "description": "Gemini 4 Helium through the Gemini API on GSM8K, BFCL and all 30 AIME 2025 problems, beside the seven Gemini and Gemma models measured before. It scores level with every Gemini 4 model, costs a quarter of Neon on short problems and a third on hard ones, and answers hard problems faster than Neon on every one.",
      "url": "https://dev.to/gde/gemini-4-helium-against-neon-hydrogen-carbon-argon-flash-and-gemma-same-scores-smallest-bill-2o8l",
      "tags": "gemini, gemma, benchmark, ai",
      "reactions": 21,
      "comments": 2,
      "reading_time": 8,
      "author": "xbill"
    },
    {
      "title": "Agents CLI 2.0 alpha: CLI for coding agents, Command Center for humans",
      "description": "Your coding agent drives Agents CLI in the terminal. Agent Command Center in 2.0 alpha shows you the same runs, traces, and evals, so you control the loop.",
      "url": "https://dev.to/googlecloud/agents-cli-20-alpha-cli-for-coding-agents-command-center-for-humans-1maf",
      "tags": "agents, ai, cli, opensource",
      "reactions": 9,
      "comments": 2,
      "reading_time": 9,
      "author": "eliasecchi"
    },
    {
      "title": "Postgres Is Healthy. Can My Agent Use Its Database Yet?",
      "description": "PostgreSQL said it was accepting connections. My first query immediately failed with relation...",
      "url": "https://dev.to/gde/postgres-is-healthy-can-my-agent-use-its-database-yet-3133",
      "tags": "testing, docker, postgres, devops",
      "reactions": 27,
      "comments": 25,
      "reading_time": 3,
      "author": "raju_dandigam"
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
      "title": "5 tools that helped me stop reaching for my phone between builds",
      "description": "You know the moment. You hit run, the build takes 40 seconds, and your hand is already on your phone....",
      "url": "https://dev.to/james_anderson_h/5-tools-that-helped-me-stop-reaching-for-my-phone-between-builds-fal",
      "tags": "productivity, mentalhealth, career, discuss",
      "reactions": 28,
      "comments": 16,
      "reading_time": 3,
      "author": "james_anderson_h"
    },
    {
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 18,
      "comments": 45,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "I got tired of my AI chatbot either knowing too much or too little about my project",
      "description": "So quick context if you've never heard of ReptClip: it's a VS Code extension I've been building that...",
      "url": "https://dev.to/necoz/i-got-tired-of-my-ai-chatbot-either-knowing-too-much-or-too-little-about-my-project-5djf",
      "tags": "ai, productivity, programming, opensource",
      "reactions": 76,
      "comments": 29,
      "reading_time": 4,
      "author": "effessdev"
    },
    {
      "title": "AI Avatar v32 (Anki Flashcards, Voxel Avatar, Image Generation, Avatar Run)🤩",
      "description": "Intro   AI Avatar is a free app where your VRoid (VRM) avatar cheers you with all its...",
      "url": "https://dev.to/webdeveloperhyper/ai-avatar-v32-anki-flashcards-voxel-avatar-image-generation-avatar-run-m7o",
      "tags": "ai, webdev, productivity, discuss",
      "reactions": 16,
      "comments": 3,
      "reading_time": 5,
      "author": "webdeveloperhyper"
    },
    {
      "title": "Which Test Proves the Customer Can Pay?",
      "description": "Your coding agent fixed checkout and every test passed. Try breaking the fix on purpose to see what the tests actually prove and where verification debt hides.",
      "url": "https://dev.to/steve-o/which-test-proves-the-customer-can-pay-2g4a",
      "tags": "ai, productivity, testing, discuss",
      "reactions": 2,
      "comments": 6,
      "reading_time": 8,
      "author": "steve-o"
    },
    {
      "title": "Cheap Tokens, Expensive Intelligence",
      "description": "Cheap Tokens, Expensive Intelligence   Rethinking the economics, efficiency, and real-world...",
      "url": "https://dev.to/rackvector/cheap-tokens-expensive-intelligence-568o",
      "tags": "ai, deepseek, productivity, chatgpt",
      "reactions": 5,
      "comments": 1,
      "reading_time": 15,
      "author": "danielrfoster"
    },
    {
      "title": "My Editor Finishes My Sentences Now",
      "description": "A ghost haunts my editor.  It types in gray italics, half a thought ahead of my cursor. I write...",
      "url": "https://dev.to/debashish_ghosal/my-editor-finishes-my-sentences-now-4n2h",
      "tags": "discuss, ai, productivity, softwareengineering",
      "reactions": 6,
      "comments": 0,
      "reading_time": 2,
      "author": "debashish_ghosal"
    },
    {
      "title": "Tools Deployed Is a Vanity Metric. Here's What to Count Instead.",
      "description": "Every stalled AI program has the same slide deck — a good deck, which is the problem. Twelve pilots...",
      "url": "https://dev.to/debashish_ghosal/tools-deployed-is-a-vanity-metric-heres-what-to-count-instead-378a",
      "tags": "discuss, ai, leadership, productivity",
      "reactions": 6,
      "comments": 0,
      "reading_time": 5,
      "author": "debashish_ghosal"
    },
    {
      "title": "how i made a self healing and nearly* malware immune Openclaw bot 4 my house",
      "description": "This is a submission for the OpenClaw Challenge: Round 2.  Let’s face the facts, if you’re reading...",
      "url": "https://dev.to/scotej/how-i-made-a-self-healing-and-nearly-malware-immune-openclaw-bot-4-my-house-208",
      "tags": "programming, productivity, automation, openclawchallenge",
      "reactions": 10,
      "comments": 2,
      "reading_time": 11,
      "author": "scotej"
    },
    {
      "title": "Why 90% of Side Projects Die in localhost:3000 (And How to Actually Ship)",
      "description": "Every developer has a graveyard.  Not a real one—a folder on your hard drive called projects or dev....",
      "url": "https://dev.to/necoz/why-90-of-side-projects-die-in-localhost3000-and-how-to-actually-ship-5b4h",
      "tags": "productivity, programming, tutorial, career",
      "reactions": 52,
      "comments": 35,
      "reading_time": 2,
      "author": "pratyush_ranjan_roul"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

