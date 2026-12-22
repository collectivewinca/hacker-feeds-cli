# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-22 06:25:10 UTC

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
      "forks": 1484,
      "added_stars": 3891,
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
      "forks": 2882,
      "added_stars": 3543,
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
      "author": "juliangarnier",
      "repo": "anime",
      "avatar": "https://github.com/juliangarnier.png",
      "repo_link": "https://github.com/juliangarnier/anime",
      "desc": "JavaScript animation engine",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5215,
      "added_stars": 464,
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
      "forks": 371,
      "added_stars": 970,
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
      "forks": 240,
      "added_stars": 132,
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
      "forks": 2281,
      "added_stars": 1114,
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
      "author": "dnshe",
      "repo": "DNSHE-FreeDomains",
      "avatar": "https://github.com/dnshe.png",
      "repo_link": "https://github.com/dnshe/DNSHE-FreeDomains",
      "desc": "🌐 DNSHE — Free subdomains for developers, with Anycast DNS, a REST API, and free renewal within 180 days before expiry. Available suffixes: us.ci, cc.cd, de5.net, ccwu.cc.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 600,
      "added_stars": 1174,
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
      "forks": 463,
      "added_stars": 499,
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
      "author": "DietrichGebert",
      "repo": "ponytail",
      "avatar": "https://github.com/DietrichGebert.png",
      "repo_link": "https://github.com/DietrichGebert/ponytail",
      "desc": "Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12865,
      "added_stars": 4858,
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
      "author": "openwrt",
      "repo": "luci",
      "avatar": "https://github.com/openwrt.png",
      "repo_link": "https://github.com/openwrt/luci",
      "desc": "LuCI - OpenWrt Configuration Interface",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3053,
      "added_stars": 24,
      "builtBy": [
        {
          "username": "jow-",
          "href": "https://github.com/jow-",
          "avatar": "https://avatars.githubusercontent.com/u/2528802"
        },
        {
          "username": "hnyman",
          "href": "https://github.com/hnyman",
          "avatar": "https://avatars.githubusercontent.com/u/7926856"
        },
        {
          "username": "sbyx",
          "href": "https://github.com/sbyx",
          "avatar": "https://avatars.githubusercontent.com/u/2621634"
        },
        {
          "username": "feckert",
          "href": "https://github.com/feckert",
          "avatar": "https://avatars.githubusercontent.com/u/553091"
        },
        {
          "username": "systemcrash",
          "href": "https://github.com/systemcrash",
          "avatar": "https://avatars.githubusercontent.com/u/647633"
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
      "forks": 4038,
      "added_stars": 353,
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
      "author": "tt-a1i",
      "repo": "archify",
      "avatar": "https://github.com/tt-a1i.png",
      "repo_link": "https://github.com/tt-a1i/archify",
      "desc": "Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7782,
      "added_stars": 2832,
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
      "author": "InukaAsith",
      "repo": "TwinDesk",
      "avatar": "https://github.com/InukaAsith.png",
      "repo_link": "https://github.com/InukaAsith/TwinDesk",
      "desc": "All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 639,
      "added_stars": 998,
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
    },
    {
      "author": "Mintplex-Labs",
      "repo": "anything-llm",
      "avatar": "https://github.com/Mintplex-Labs.png",
      "repo_link": "https://github.com/Mintplex-Labs/anything-llm",
      "desc": "Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7903,
      "added_stars": 278,
      "builtBy": [
        {
          "username": "timothycarambat",
          "href": "https://github.com/timothycarambat",
          "avatar": "https://avatars.githubusercontent.com/u/16845892"
        },
        {
          "username": "shatfield4",
          "href": "https://github.com/shatfield4",
          "avatar": "https://avatars.githubusercontent.com/u/2336488"
        },
        {
          "username": "angelplusultra",
          "href": "https://github.com/angelplusultra",
          "avatar": "https://avatars.githubusercontent.com/u/106866560"
        },
        {
          "username": "MarMarLabs",
          "href": "https://github.com/MarMarLabs",
          "avatar": "https://avatars.githubusercontent.com/u/271345736"
        },
        {
          "username": "Fahmid-Arman",
          "href": "https://github.com/Fahmid-Arman",
          "avatar": "https://avatars.githubusercontent.com/u/184666560"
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
      "by": "ubutler",
      "descendants": 472,
      "id": 50999227,
      "kids": [
        51001595,
        50999927,
        51000248,
        50999690,
        51002047,
        51002154,
        50999776,
        51000270,
        50999781,
        50999687,
        51000580,
        51001739,
        50999720,
        50999522,
        50999527,
        51001229,
        51001224,
        51001091,
        51002389,
        51000829,
        51002028,
        51000304,
        51000775,
        51000207,
        51002219,
        51001573,
        51000393,
        50999632,
        50999955,
        51001564,
        51001395,
        51002003,
        51001613,
        51001866,
        51000843,
        51000072,
        51001374,
        51000995,
        51002283,
        51000076,
        51000862,
        51000312,
        51002146,
        51000472,
        51002075,
        51001788,
        51000813,
        51000336,
        51000004,
        51000100,
        51001679,
        51001366,
        51000147,
        51001583,
        51002360,
        51002368,
        51000234,
        51001531,
        51000385,
        50999835,
        51000331,
        51000785,
        50999689,
        50999456,
        51001068,
        51002490,
        50999701,
        50999486,
        50999503,
        51002408,
        51000294,
        51002106,
        51000796,
        50999964,
        51000201,
        51002216,
        50999976,
        50999738,
        51001677,
        51000179,
        51001791,
        51000636,
        51000111,
        51002060,
        51002473,
        50999858,
        51002039,
        51000467,
        51001744,
        50999707,
        50999709,
        51001377,
        51001546,
        51002420,
        51000139,
        50999839,
        51001975,
        51001644,
        51002197,
        50999982,
        50999953,
        51001711,
        51001996,
        51000611,
        51001553,
        51000691,
        50999934,
        51000290,
        50999862,
        51002225,
        51000006,
        50999400,
        51000943,
        51000112,
        51002171,
        51002289,
        51001530,
        50999450,
        51000225,
        51000426,
        50999470,
        50999477,
        51000406,
        51000176,
        51000573,
        51000595,
        51000372,
        51000141,
        51000400,
        50999847,
        51000819,
        51001334,
        51001020,
        51000446,
        51000585,
        50999980,
        50999732,
        50999742,
        51000814,
        51000809,
        51000776,
        51000191,
        51000379,
        51000346,
        51000324,
        51000512,
        50999859,
        50999841,
        51001169,
        51001000,
        50999866,
        51000192,
        51000095,
        51001781,
        50999622,
        50999507,
        51000210,
        51001916,
        51000078,
        50999786,
        50999491
      ],
      "score": 1567,
      "time": 1797896060,
      "title": "\"I can't give you that tokenizer\"",
      "type": "story",
      "url": "https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1"
    },
    {
      "by": "0xbadcafebee",
      "descendants": 159,
      "id": 51000839,
      "kids": [
        51002510,
        51001132,
        51001580,
        51001579,
        51001701,
        51001268,
        51001611,
        51001254,
        51002405,
        51002030,
        51001042,
        51001071,
        51001252,
        51001236,
        51001193,
        51002176,
        51002303,
        51001790,
        51001649,
        51001507,
        51001284,
        51001155,
        51001982,
        51001035,
        51001505
      ],
      "score": 377,
      "time": 1797905896,
      "title": "DeepSeek prices may be causing Anthropic to influence government regulations",
      "type": "story",
      "url": "https://mutable.cc/blog/deepseek-is-crushing-anthropic/"
    },
    {
      "by": "tocariimaa",
      "descendants": 91,
      "id": 51000756,
      "kids": [
        51001253,
        51000970,
        51002085,
        51002072,
        51000851,
        51001594,
        51000892,
        51000922,
        51000853,
        51000882,
        51000979,
        51001313,
        51001158,
        51001664,
        51001396,
        51001063
      ],
      "score": 392,
      "time": 1797905443,
      "title": "Kimi K3.2 Flash",
      "type": "story",
      "url": "https://www.kimi.ai/blog/kimi-k3-2-flash"
    },
    {
      "by": "_hmj",
      "descendants": 1245,
      "id": 50995718,
      "kids": [
        50997690,
        50998799,
        50998414,
        50996755,
        50996564,
        50997561,
        50995737,
        50998731,
        50996429,
        50996664,
        50997685,
        50996085,
        50995778,
        50998302,
        50997731,
        50996180,
        50996077,
        50996767,
        50996758,
        50999428,
        50996227,
        50996068,
        50995906,
        50998771,
        50995814,
        50995810,
        50995764,
        50997175,
        50996993,
        50998690,
        50995627,
        50996626,
        50995767,
        50995990,
        51001832,
        50996966,
        50996544,
        50998195,
        51001477,
        50996021,
        50995610,
        50997324,
        50996502,
        50995991,
        50996439,
        51001598,
        50996386,
        50999358,
        50997860,
        50999832,
        50998086,
        50997841,
        50998405,
        51000733,
        50996186,
        50996046,
        50996702,
        50999406,
        50997714,
        50996251,
        50998466,
        50996635,
        50996417,
        50995520,
        50996829,
        50995692,
        50995977,
        50999734,
        50999079,
        50995805,
        50997361,
        50996028,
        50997739,
        50996852,
        50995553,
        50997926,
        50999392,
        50998041,
        50998523,
        50995550,
        50997058,
        50998534,
        50996289,
        50998598,
        50996171,
        51001021,
        50997209,
        50995533,
        50997787,
        50996119,
        50996737,
        50999986,
        50997200,
        50999337,
        50997648,
        50996562,
        50998692,
        50997416,
        50996174,
        50998739,
        50998805,
        50997753,
        50996339,
        50996081,
        50998791,
        50996291,
        50996712,
        50995586,
        50997367,
        50995506,
        50996239,
        50996407,
        50999258,
        50996187,
        50997126,
        50997313,
        50996162,
        50996108,
        51000205,
        50998811,
        50998194,
        50999962,
        50997581,
        50996313,
        50995988,
        50998117,
        50998233,
        50996258,
        50997307,
        50996599,
        50999575,
        50996228,
        50996266,
        51001447,
        50998056,
        50999741,
        50998860,
        50996197,
        50996753,
        50996257,
        50996167,
        50996833,
        50998559,
        50996073,
        50996768,
        50995554,
        50995856,
        50995644,
        50996118,
        50996182,
        50996138,
        50996056,
        50995980,
        50996328,
        50995909,
        50998240,
        51001302,
        50997237,
        50996148,
        50995748,
        50996783,
        50995939,
        50996204,
        51000047,
        51001720,
        50996701,
        50995904,
        50999172,
        50998577,
        50995793,
        51000105,
        50996124,
        50998147,
        50997380,
        50996576,
        50999997,
        50998856,
        50997449,
        50996472,
        50997007,
        50997559,
        50996703,
        50997613,
        50999696,
        50999276,
        50996109,
        50996023,
        50998416,
        50997811,
        50997193,
        50997010,
        50996096,
        51000639,
        50997804,
        50999175,
        50999106,
        50996541,
        50997005,
        50995978,
        50995687,
        50999378,
        50998668,
        50997132,
        50997401,
        50998885,
        50997601,
        50996690,
        50997050,
        50996168,
        50997735,
        50997951,
        50997315,
        50997414,
        50997222,
        50996591,
        50997400,
        50995800,
        50997441,
        50996522,
        50998774,
        50996411,
        50997298,
        50998001,
        50996253,
        51001210,
        50998027,
        50996696,
        50997760,
        50997357,
        50997069,
        50999263,
        50997740,
        50996126,
        50995953,
        50996144,
        50999637,
        50996545,
        50999140,
        50996426,
        50997302,
        50996782,
        50996876,
        50996359,
        50996104,
        50995979,
        50996853,
        50996996,
        50996032,
        50997484,
        50996035,
        50998124,
        50997598,
        50996523,
        50996192,
        50996340,
        50996718,
        50996549,
        50996306,
        50997425,
        50996529,
        50996527,
        50995981,
        50998751,
        50996730,
        50997053,
        50995724,
        50996141,
        50998301,
        50995903,
        50995834,
        50998614,
        50997323,
        50998190,
        50998152,
        50996921,
        50997939,
        51000972,
        50996398,
        50996003,
        50996276,
        50995910,
        50995908,
        50995895,
        50997970,
        50995850,
        50998139
      ],
      "score": 1110,
      "text": "System card: <a href=\"https:&#x2F;&#x2F;assets.claude.com&#x2F;7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf\" rel=\"nofollow\">https:&#x2F;&#x2F;assets.claude.com&#x2F;7996e9381a207d0a7254bfc3aa6d8a39cb...</a>",
      "time": 1797881762,
      "title": "Opus 5.6 and Sonnet 5.6",
      "type": "story",
      "url": "https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6"
    },
    {
      "by": "hoodied",
      "descendants": 2,
      "id": 51002442,
      "kids": [
        51002504
      ],
      "score": 20,
      "time": 1797919514,
      "title": "Claude won't finish an XSS audit on my own website without \"Defense Access\"",
      "type": "story",
      "url": "https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27"
    },
    {
      "by": "acossta",
      "descendants": 49,
      "id": 50999634,
      "kids": [
        51000477,
        51000963,
        51000252,
        51000420,
        51000566,
        51001809,
        51000650,
        51000749,
        51000150,
        51002009,
        51000968,
        51000815,
        51002201,
        51000169,
        51001046,
        51000676,
        51000441
      ],
      "score": 291,
      "time": 1797898179,
      "title": "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you",
      "type": "story",
      "url": "https://simonwillison.net/2026/Dec/21/claude-5-6/"
    },
    {
      "by": "MonLiH",
      "descendants": 233,
      "id": 50996047,
      "kids": [
        51001361,
        50999257,
        50997644,
        50998575,
        50998404,
        50999799,
        50997582,
        51000537,
        51000909,
        50998198,
        50997379,
        51000640,
        51000668,
        51001512,
        50999192,
        50997565,
        50997554,
        50997157,
        50999909,
        50998984,
        50998709,
        50999262,
        51001752,
        50997674,
        50997820,
        50998773,
        50997806,
        50997164,
        50997870,
        50998826,
        50997634,
        50997890,
        50997813,
        50998501,
        51001427,
        50999498,
        50998011,
        50998213,
        50999598,
        50997659,
        51000261,
        51000012,
        50999038,
        50997635,
        50998246,
        51002137,
        50998344,
        51000711,
        50998036,
        51002352,
        51000948,
        50998846,
        51001325,
        50997516,
        50998212,
        50999951,
        51001521,
        51001517,
        50998358,
        51001562,
        50997404,
        51001061,
        50997862,
        50998143,
        50997348,
        50997272,
        50998520,
        51001194,
        50999194,
        50999620,
        50999612,
        50998940,
        50999027,
        50998591,
        50999792,
        50997927,
        51000516,
        51002518,
        51001618,
        51000985,
        50999745,
        50997556,
        50998713,
        50998457,
        50998369,
        50998025,
        50997846
      ],
      "score": 626,
      "text": "See also <a href=\"https:&#x2F;&#x2F;www.jonat.li&#x2F;writing&#x2F;share-your-traces\" rel=\"nofollow\">https:&#x2F;&#x2F;www.jonat.li&#x2F;writing&#x2F;share-your-traces</a>",
      "time": 1797882757,
      "title": "Upload your agent logs to accelerate open-source LLM research",
      "type": "story",
      "url": "https://commontraces.org/"
    },
    {
      "by": "epsteingpt",
      "descendants": 28,
      "id": 51000903,
      "kids": [
        51002433,
        51001822,
        51002139,
        51001550,
        51001358,
        51002213,
        51001591,
        51001897,
        51001604
      ],
      "score": 212,
      "text": "Ran this gist verbatim for my family tree: https:&#x2F;&#x2F;gist.github.com&#x2F;steveruizok&#x2F;9741dbc3726334adbc037f7316aa1914<p>&quot;Opus 5.6&#x27;s safeguards stopped the response above&quot;",
      "time": 1797906342,
      "title": "Anthropic and Opus 5.6 safeguards block researching your own family tree",
      "type": "story"
    },
    {
      "by": "warthog",
      "descendants": 218,
      "id": 50993391,
      "kids": [
        50994891,
        50993726,
        50994275,
        50993904,
        50996787,
        50997560,
        50999639,
        50997719,
        50998755,
        50993658,
        50993689,
        50994065,
        50999245,
        50996797,
        50999152,
        50996798,
        50995330,
        50999325,
        50997261,
        50996655,
        50994678,
        50998844,
        50996438,
        50995743,
        50998521,
        50993982,
        50998635,
        50997205,
        50993948,
        50996623,
        50994384,
        50994365,
        50999117,
        51000571,
        50995404,
        50994530,
        50994351,
        51002252,
        50993744,
        50994293,
        50997698,
        50993895,
        50993971,
        50993856,
        50994773,
        50994009,
        50993991,
        50998547,
        50996155,
        50993746,
        50995057,
        50994884,
        50993702,
        50996788,
        50993929,
        50996615,
        50995490,
        50995524,
        50993749,
        50994489,
        50994535,
        50993812,
        50995425,
        50994902,
        50994405,
        50994240,
        50993756,
        50998756,
        50997092,
        50993828,
        50994279,
        50994201,
        50994486
      ],
      "score": 769,
      "time": 1797872756,
      "title": "Pi Roam",
      "type": "story",
      "url": "https://pi.dev/roam"
    },
    {
      "by": "janmo",
      "descendants": 11,
      "id": 50987780,
      "kids": [
        51002227,
        51001632,
        51002506,
        50991532,
        51001722,
        51002492,
        51002270
      ],
      "score": 73,
      "text": "This is a project I started building in mid 2025 and I believe could be of interest for people building stock related apps or do backtesting on EU and UK stock market data.\nUnder MiFIR and the older MiFID II rules stock exchanges in the EU and the UK are required to publish free of charge post-trade stock data. One example here: dmd.lseg.com&#x2F;dmd&#x2F;TurquoiseUKPost-TradeDocuments<p>The catch is that the data is typically available only for two business days (the minimum required) and is distributed as unstandardised CSV or JSON files.<p>This API is intended to enable easier stock price and transaction recovery, including for dates back to September 2025.<p>ESMA, the European Securities and Markets Authority, confirmed to me that the data can be used and redistributed freely as long as no fee is charged for it. This is why the API is completely free. Gaining an indirect commercial benefit is allowed, so for example you can display the data or its derivatives freely on a website while generating revenue through ads or upsells.",
      "time": 1797843301,
      "title": "Show HN: Free EU stock prices API thanks to EU reg. MiFID II",
      "type": "story",
      "url": "https://sparcero.com/apis/eu-uk-exchanges/"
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
      "title": "I want to write good documentation, how do I become a better technical writer?",
      "url": null,
      "score": 80,
      "comments": 40,
      "tags": [
        "ask",
        "practices"
      ],
      "id": "ptiq4n"
    },
    {
      "title": "Working on Servo and improving the web platform for everyone",
      "url": "https://blogs.igalia.com/mrego/working-on-servo-and-improving-the-web-platform-for-everyone/",
      "score": 82,
      "comments": 12,
      "tags": [
        "browsers"
      ],
      "id": "widi4g"
    },
    {
      "title": "Lockfree Programming: A Mental Model (2023)",
      "url": "https://xorvoid.com/lockfree_programming_a_mental_model.html",
      "score": 25,
      "comments": 3,
      "tags": [
        "compsci",
        "performance"
      ],
      "id": "raco1t"
    },
    {
      "title": "Apple has a private CSS property to add Liquid Glass effects to web content",
      "url": "https://alastair.is/apple-has-a-private-css-property-to-add-liquid-glass-effects-to-web-content/",
      "score": 20,
      "comments": 0,
      "tags": [
        "css"
      ],
      "id": "xl2iuk"
    },
    {
      "title": "The Death of Flash",
      "url": "https://www.selfawaresoup.com/notes/2026/12/21/the-death-of-flash/",
      "score": 15,
      "comments": 3,
      "tags": [
        "web"
      ],
      "id": "e5wpnr"
    },
    {
      "title": "Guix deployed on Top-500 supercomputer Adastra",
      "url": "https://hpc.guix.info/blog/2026/12/guix-deployed-on-top-500-supercomputer-adastra/",
      "score": 47,
      "comments": 6,
      "tags": [
        "nix"
      ],
      "id": "vz2uyr"
    },
    {
      "title": "How well does your favorite database simplify a WHERE filter?",
      "url": "https://theconsensus.dev/p/2026/12/13/databases-dont-simplify-where-filters.html?focus=1",
      "score": 18,
      "comments": 3,
      "tags": [
        "databases"
      ],
      "id": "fi3g6k"
    },
    {
      "title": "More Permissive Assignment Expression Grammar",
      "url": "https://ziglang.org/devlog/2026/?2026-12-21#2026-12-21",
      "score": 9,
      "comments": 0,
      "tags": [
        "zig"
      ],
      "id": "ipqvkv"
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
      "forks": 3503,
      "added_stars": 25257,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11142,
      "added_stars": 7051,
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
      "forks": 7705,
      "added_stars": 15040,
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
      "forks": 6796,
      "added_stars": 13616,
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
      "forks": 24596,
      "added_stars": 12731,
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
      "forks": 1387,
      "added_stars": 9265,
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
      "forks": 9996,
      "added_stars": 9911,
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
      "forks": 2509,
      "added_stars": 2386,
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
      "forks": 7961,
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
      "forks": 2206,
      "added_stars": 1900,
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
      "forks": 2404,
      "added_stars": 5297,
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
      "forks": 481,
      "added_stars": 618,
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
      "forks": 62975,
      "added_stars": 11315,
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
      "forks": 2679,
      "added_stars": 2714,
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
      "forks": 3828,
      "added_stars": 5378,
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
      "forks": 17455,
      "added_stars": 14549,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6652,
      "added_stars": 11626,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "3,899+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7726,
      "added_stars": 3445,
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
      "author": "ayghri",
      "repo": "i-have-adhd",
      "avatar": "https://github.com/ayghri.png",
      "repo_link": "https://github.com/ayghri/i-have-adhd",
      "desc": "A skill to stop your coding agent from burying the answer. ADHD-friendly output.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3977,
      "added_stars": 5693,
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
      "forks": 13164,
      "added_stars": 70792,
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
      "forks": 17976,
      "added_stars": 39454,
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
      "forks": 2941,
      "added_stars": 9011,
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
      "forks": 1658,
      "added_stars": 7539,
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
      "forks": 10484,
      "added_stars": 24240,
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
      "forks": 1630,
      "added_stars": 9464,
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
      "forks": 751,
      "added_stars": 4414,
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
      "forks": 11619,
      "added_stars": 17562,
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
      "forks": 7436,
      "added_stars": 4538,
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
      "forks": 7272,
      "added_stars": 2547,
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
      "forks": 14692,
      "added_stars": 5198,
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
      "forks": 3584,
      "added_stars": 4176,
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
      "author": "vercel-labs",
      "repo": "skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/skills",
      "desc": "The open agent skills tool - npx skills",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4037,
      "added_stars": 4364,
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
      "forks": 1800,
      "added_stars": 1759,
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
      "forks": 1605,
      "added_stars": 6508,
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
          "username": "dengliu",
          "href": "https://github.com/dengliu",
          "avatar": "https://avatars.githubusercontent.com/u/5108773"
        },
        {
          "username": "audichuang",
          "href": "https://github.com/audichuang",
          "avatar": "https://avatars.githubusercontent.com/u/72485427"
        },
        {
          "username": "arookieofc",
          "href": "https://github.com/arookieofc",
          "avatar": "https://avatars.githubusercontent.com/u/47634756"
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
      "forks": 6478,
      "added_stars": 3028,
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
      "forks": 2069,
      "added_stars": 979,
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
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1639,
      "added_stars": 805,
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
      "author": "alexgreensh",
      "repo": "anidoodle",
      "avatar": "https://github.com/alexgreensh.png",
      "repo_link": "https://github.com/alexgreensh/anidoodle",
      "desc": "Art and animation, written as code. Illustrations, loops, interactive web art, launch-videos and scored films in dozens of styles, identical on every render.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 306,
      "added_stars": 1413,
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
      "author": "upstash",
      "repo": "context7",
      "avatar": "https://github.com/upstash.png",
      "repo_link": "https://github.com/upstash/context7",
      "desc": "Context7 Platform -- Up-to-date docs for AI agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3429,
      "added_stars": 1704,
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
      "author": "a2ui-project",
      "repo": "a2ui",
      "avatar": "https://github.com/a2ui-project.png",
      "repo_link": "https://github.com/a2ui-project/a2ui",
      "desc": "Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1592,
      "added_stars": 2327,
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
      "reactions": 130,
      "comments": 28,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 99,
      "comments": 58,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Auditing encrypted VPC traffic with VPC Flow Logs encryption_details and jq",
      "description": "Control-plane checks - like auditing Private Google Access settings, firewall rules, or Cloud NAT...",
      "url": "https://dev.to/googlecloud/auditing-encrypted-vpc-traffic-with-vpc-flow-logs-encryptiondetails-and-jq-5flm",
      "tags": "googlecloud, networking, security, observability",
      "reactions": 6,
      "comments": 4,
      "reading_time": 7,
      "author": "zachs"
    },
    {
      "title": "One llama.cpp Commit Makes Gemma 4 E2B Read Prompts 2.59x Faster on an Intel Iris Xe",
      "description": "Gemma 4 E2B on the Iris Xe GPU inside a Core i5-1340P laptop, on an October and a December build of llama.cpp. Prompt reading goes from 387 to 1,166 tokens a second, and one Gemma 4 commit accounts for most of it. Replies stay near 20 tokens a second on the GPU and the CPU, and a speculative drafter helps with code.",
      "url": "https://dev.to/gde/one-llamacpp-commit-makes-gemma-4-e2b-read-prompts-259x-faster-on-an-intel-iris-xe-15g7",
      "tags": "gemma, vulkan, llm, llamacpp",
      "reactions": 15,
      "comments": 3,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 39,
      "comments": 73,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "Before Blaming a Docker Sandbox Policy, Count the Requests That Arrived",
      "description": "The client reported that it could not reach the receipt service. The service's counter stayed at one....",
      "url": "https://dev.to/gde/before-blaming-a-docker-sandbox-policy-count-the-requests-that-arrived-1n62",
      "tags": "containers, docker, devops, testing",
      "reactions": 18,
      "comments": 7,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Meme Monday",
      "description": "Meme Monday!  Today's cover image comes from the last thread.  DEV is an inclusive space! Humor in...",
      "url": "https://dev.to/ben/meme-monday-278h",
      "tags": "discuss, jokes, watercooler",
      "reactions": 42,
      "comments": 13,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Benchmarking Gemini Decisions API on Othello and Chess Against Token Generation",
      "description": "Can zero-output-token AI compete in 60 games? Speed, cost, strength, and thinking-cap traps        ...",
      "url": "https://dev.to/gde/benchmarking-gemini-decisions-api-on-othello-and-chess-against-token-generation-57g8",
      "tags": "gemini, ai, python, softwareengineering",
      "reactions": 17,
      "comments": 3,
      "reading_time": 22,
      "author": "tanaike"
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
      "title": "Can Modern Web Guidance Improve a Booking Dialog?",
      "description": "In Chrome, the confirmation dialog opened on Cancel, closed on Escape, and returned focus to its...",
      "url": "https://dev.to/gde/can-modern-web-guidance-improve-a-booking-dialog-5947",
      "tags": "webdev, a11y, ai, testing",
      "reactions": 27,
      "comments": 14,
      "reading_time": 4,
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
      "title": "We Understand Our Systems Less Than We Think",
      "description": "Here's a little experiment for our next design review. Someone asks, \"Do we all know how login works...",
      "url": "https://dev.to/kate_astrid/we-understand-our-systems-less-than-we-think-49em",
      "tags": "discuss, programming, productivity, career",
      "reactions": 16,
      "comments": 18,
      "reading_time": 4,
      "author": "kate_astrid"
    },
    {
      "title": "58% of people say checking AI's work takes longer than doing it. Here's how I make checking cheap.",
      "description": "A new EY survey says most people expect checking AI agents' work to cost more than doing it themselves. The fix isn't a better model. It's...",
      "url": "https://dev.to/manthanbhatt/58-of-people-say-checking-ais-work-takes-longer-than-doing-it-heres-how-i-make-checking-cheap-ib0",
      "tags": "ai, productivity, startup, webdev",
      "reactions": 1,
      "comments": 1,
      "reading_time": 5,
      "author": "manthanbhatt"
    },
    {
      "title": "LocalSanta - Claw for Toy Drives",
      "description": "What it does   I built ToyDrive Dispatch as my opportunity to try OpenClaw — and I wanted to...",
      "url": "https://dev.to/forkedroads/localsanta-claw-for-toy-drives-111",
      "tags": "agents, automation, productivity, openclawchallenge",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "forkedroads"
    },
    {
      "title": "The Excel Formula Gives ¥3 Million. Why Did Two AI Models Report ¥6 Million?",
      "description": "I needed December’s sales. Company A brought in ¥1 million and Company B brought in ¥2 million. The...",
      "url": "https://dev.to/uehara/the-excel-formula-gives-y3-million-why-did-two-ai-models-report-y6-million-2bal",
      "tags": "ai, excel, python, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "uehara"
    },
    {
      "title": "I Was Paying $200.98/mo for 10 AI Subscriptions. $110.32 of It Was Overlap.",
      "description": "10 AI subscriptions cost $200.98/mo — $110.32 of it overlap. How to map duplicated AI tools, build a slim stack and compare plan vs API pay-as-you-go — in your browser.",
      "url": "https://dev.to/ohtoson/i-was-paying-20098mo-for-10-ai-subscriptions-11032-of-it-was-overlap-2geo",
      "tags": "ai, saas, productivity, tools",
      "reactions": 5,
      "comments": 1,
      "reading_time": 8,
      "author": "ohtoson"
    },
    {
      "title": "The review layer has one more seat than the diagram shows",
      "description": "The three-role split answers \"who reviews\". It does not answer what happens when the reviewers...",
      "url": "https://dev.to/3loveljw2/the-review-layer-has-one-more-seat-than-the-diagram-shows-337m",
      "tags": "ai, opensource, productivity, discuss",
      "reactions": 0,
      "comments": 1,
      "reading_time": 3,
      "author": "3loveljw2"
    },
    {
      "title": "DriftWatch: Giving AI Agents an Organisational Radar with OpenClaw",
      "description": "This is a submission for the OpenClaw Challenge: Round 2.            DriftWatch: Giving AI Agents an...",
      "url": "https://dev.to/ujja/driftwatch-giving-ai-agents-an-organisational-radar-with-openclaw-4hc",
      "tags": "openclawchallenge, openclaw, productivity, product",
      "reactions": 6,
      "comments": 11,
      "reading_time": 10,
      "author": "ujja"
    },
    {
      "title": "Scope creep is not extra work",
      "description": "Scope creep is not extra work. It is extra work nobody priced.  That definition matters because it...",
      "url": "https://dev.to/depk/scope-creep-is-not-extra-work-2hak",
      "tags": "freelance, business, career, productivity",
      "reactions": 0,
      "comments": 1,
      "reading_time": 4,
      "author": "depk"
    },
    {
      "title": "Your Client Is 21 Days Late. Here's the Exact Email to Send — and the Late Interest Math Behind It",
      "description": "21 days overdue = $27.62 in late interest on a $4,800 invoice. How to track unpaid invoices, compute simple daily late interest and send a 4-stage escalation email — locally.",
      "url": "https://dev.to/ohtoson/your-client-is-21-days-late-heres-the-exact-email-to-send-and-the-late-interest-math-behind-it-2ncd",
      "tags": "freelance, finance, productivity, invoicing",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "ohtoson"
    },
    {
      "title": "I built PhoneTidy so ordinary people can remove pre-installed Android apps",
      "description": "Every new Android phone ships with a pile of apps you never asked for, and long-pressing them doesn't...",
      "url": "https://dev.to/phonetidy/i-built-phonetidy-so-ordinary-people-can-remove-pre-installed-android-apps-5b9j",
      "tags": "android, showdev, tools, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 1,
      "author": "phonetidy"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

