# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-17 06:24:18 UTC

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
      "forks": 2761,
      "added_stars": 6499,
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
      "forks": 12582,
      "added_stars": 7014,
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
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1282,
      "added_stars": 907,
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
      "author": "tt-a1i",
      "repo": "archify",
      "avatar": "https://github.com/tt-a1i.png",
      "repo_link": "https://github.com/tt-a1i/archify",
      "desc": "Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7626,
      "added_stars": 4780,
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
      "author": "cloudflare",
      "repo": "security-audit-skill",
      "avatar": "https://github.com/cloudflare.png",
      "repo_link": "https://github.com/cloudflare/security-audit-skill",
      "desc": "A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 6066,
      "added_stars": 4808,
      "builtBy": [
        {
          "username": "literally-dan",
          "href": "https://github.com/literally-dan",
          "avatar": "https://avatars.githubusercontent.com/u/9935415"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "izakali",
          "href": "https://github.com/izakali",
          "avatar": "https://avatars.githubusercontent.com/u/120389544"
        },
        {
          "username": "Dante-dan",
          "href": "https://github.com/Dante-dan",
          "avatar": "https://avatars.githubusercontent.com/u/19773791"
        },
        {
          "username": "tunnabri-ops",
          "href": "https://github.com/tunnabri-ops",
          "avatar": "https://avatars.githubusercontent.com/u/244954025"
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
      "forks": 3796,
      "added_stars": 664,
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
      "author": "is-a-dev",
      "repo": "register",
      "avatar": "https://github.com/is-a-dev.png",
      "repo_link": "https://github.com/is-a-dev/register",
      "desc": "Grab your own sweet-looking '.is-a.dev' subdomain.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 38742,
      "added_stars": 149,
      "builtBy": [
        {
          "username": "DEV-DIBSTER",
          "href": "https://github.com/DEV-DIBSTER",
          "avatar": "https://avatars.githubusercontent.com/u/76603072"
        },
        {
          "username": "STICKnoLOGIC",
          "href": "https://github.com/STICKnoLOGIC",
          "avatar": "https://avatars.githubusercontent.com/u/65322242"
        },
        {
          "username": "iostpa",
          "href": "https://github.com/iostpa",
          "avatar": "https://avatars.githubusercontent.com/u/69630113"
        },
        {
          "username": "wdhdev",
          "href": "https://github.com/wdhdev",
          "avatar": "https://avatars.githubusercontent.com/u/87287585"
        },
        {
          "username": "orangci",
          "href": "https://github.com/orangci",
          "avatar": "https://avatars.githubusercontent.com/u/90866414"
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
      "forks": 3258,
      "added_stars": 567,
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
      "author": "projectdiscovery",
      "repo": "nuclei-templates",
      "avatar": "https://github.com/projectdiscovery.png",
      "repo_link": "https://github.com/projectdiscovery/nuclei-templates",
      "desc": "Community curated list of templates for the nuclei engine to find security vulnerabilities.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3852,
      "added_stars": 78,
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
      "author": "InukaAsith",
      "repo": "TwinDesk",
      "avatar": "https://github.com/InukaAsith.png",
      "repo_link": "https://github.com/InukaAsith/TwinDesk",
      "desc": "All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 584,
      "added_stars": 556,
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
      "author": "citrolabs",
      "repo": "ego-lite",
      "avatar": "https://github.com/citrolabs.png",
      "repo_link": "https://github.com/citrolabs/ego-lite",
      "desc": "The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1592,
      "added_stars": 1256,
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
      "by": "slopinthebag",
      "descendants": 422,
      "id": 50927980,
      "kids": [
        50929229,
        50929681,
        50929103,
        50929598,
        50928831,
        50928892,
        50929088,
        50928578,
        50928187,
        50929328,
        50929914,
        50928165,
        50930497,
        50931013,
        50930194,
        50929194,
        50928973,
        50929949,
        50930451,
        50929881,
        50928163,
        50929540,
        50929039,
        50930638,
        50929874,
        50930699,
        50929140,
        50930462,
        50930062,
        50929926,
        50929725,
        50929837,
        50928026,
        50929618,
        50930498,
        50930111,
        50928918,
        50930812,
        50930468,
        50930029,
        50930803,
        50928773,
        50929127,
        50930788,
        50931243,
        50931060,
        50929566,
        50931242,
        50929007,
        50929799,
        50929884,
        50930633,
        50930491,
        50930535,
        50929982,
        50930144,
        50928566,
        50928650,
        50929141,
        50929461,
        50928893,
        50931134,
        50930830,
        50929581,
        50928924,
        50929916,
        50930721,
        50931084,
        50930687,
        50930906,
        50928115,
        50929059,
        50929785,
        50928912,
        50929958,
        50929239,
        50930912,
        50930715,
        50929285,
        50929332,
        50928798,
        50930148,
        50928750,
        50928934,
        50928774
      ],
      "score": 1046,
      "text": "According to the Canadian Civil Liberties Association, the bill lets the government order any digital service–your messaging apps, smart home devices, your laptop or your phone–to build surveillance tools into their products without judicial authorization, and companies could be forced to track every single person’s location, who they interacted with, and what apps they use, and keep it all for up to 6 months. No judicial authorization is required, and these obligations can be imposed in secret.<p>This comes on the same day the government advises citizens to keep cash and supplies on hand in case AI-driven cyberattacks infiltrate and take out critical businesses and infrastructure. As a response, Canadian VPN provider Windscribe announced they are not complying and pulling out of Canada.<p>The bill was opposed by all opposing parties in Canada’s legislature.<p><a href=\"https:&#x2F;&#x2F;ccla.org&#x2F;take-action&#x2F;civil-liberties-alerts&#x2F;bill-c-22-lawful-access-threatens-your-privacy-and-security&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;ccla.org&#x2F;take-action&#x2F;civil-liberties-alerts&#x2F;bill-c-2...</a><p><a href=\"https:&#x2F;&#x2F;windscribe.com&#x2F;blog&#x2F;windscribe-is-leaving-canada&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;windscribe.com&#x2F;blog&#x2F;windscribe-is-leaving-canada&#x2F;</a>",
      "time": 1797464686,
      "title": "Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving",
      "type": "story"
    },
    {
      "by": "jarboot",
      "descendants": 683,
      "id": 50924202,
      "kids": [
        50924751,
        50926728,
        50925357,
        50927239,
        50927425,
        50924530,
        50927619,
        50924886,
        50931439,
        50924648,
        50931284,
        50924241,
        50924585,
        50925212,
        50926755,
        50928671,
        50925335,
        50925076,
        50924786,
        50924907,
        50926845,
        50925927,
        50924708,
        50924877,
        50926004,
        50924651,
        50924826,
        50924793,
        50925962,
        50926672,
        50925550,
        50927178,
        50928846,
        50925508,
        50925574,
        50928125,
        50930527,
        50929521,
        50925960,
        50925312,
        50928197,
        50925030,
        50924680,
        50925482,
        50929846,
        50930372,
        50926726,
        50929608,
        50931459,
        50927633,
        50929154,
        50924754,
        50925881,
        50925018,
        50929753,
        50924777,
        50929671,
        50926660,
        50925240,
        50926503,
        50925669,
        50925271,
        50928381,
        50925274,
        50926338,
        50924734,
        50924688,
        50928003,
        50925077,
        50924810,
        50927078,
        50927774,
        50929857,
        50929899,
        50929454,
        50925307,
        50925148,
        50925359,
        50925523,
        50924681,
        50929153,
        50926494,
        50929959,
        50924711,
        50927527,
        50926202,
        50927289,
        50926601,
        50926776,
        50925235,
        50924744,
        50927827,
        50928529,
        50925601,
        50927340,
        50924789,
        50925492,
        50926069,
        50931465,
        50931348,
        50928134,
        50925197,
        50924841,
        50925070,
        50925242,
        50925978,
        50924704,
        50925100,
        50925910,
        50925075,
        50926046,
        50926685,
        50925582,
        50927278,
        50927384,
        50930964,
        50929243,
        50927932,
        50927973,
        50927677,
        50927842,
        50925232,
        50924732,
        50926185,
        50925899,
        50927228,
        50926598,
        50927895,
        50925922,
        50925920,
        50929661,
        50925759,
        50925594,
        50928069,
        50925324,
        50927149,
        50927079,
        50926270,
        50928053,
        50927398,
        50925348,
        50925308,
        50925772,
        50925807,
        50924893,
        50927495,
        50924845,
        50928793,
        50926808,
        50926862,
        50925181,
        50924775,
        50928959,
        50927542,
        50928910,
        50925578,
        50927476,
        50926920,
        50926696,
        50927804,
        50926120,
        50925705,
        50925226,
        50924962,
        50925246,
        50926534,
        50925961,
        50925277,
        50926275,
        50924863,
        50928323,
        50927310,
        50927675,
        50925615,
        50924203,
        50927380,
        50928611,
        50924766,
        50926005,
        50925939,
        50927906,
        50925267,
        50924707,
        50925453,
        50925173,
        50924935,
        50925361,
        50924950,
        50925345,
        50924512
      ],
      "score": 2786,
      "time": 1797447520,
      "title": "The end of Anna's Archive",
      "type": "story",
      "url": "https://annas-archive.gl/"
    },
    {
      "by": "sega_sai",
      "descendants": 86,
      "id": 50930674,
      "kids": [
        50931458,
        50931507,
        50931527,
        50931229,
        50931473,
        50931125,
        50931143,
        50931094,
        50931205,
        50931364,
        50931478,
        50931309,
        50931181,
        50931575,
        50931258,
        50931263,
        50931549,
        50931396,
        50931166,
        50931470,
        50931444,
        50931521,
        50931103,
        50931306,
        50931165,
        50931107
      ],
      "score": 132,
      "time": 1797481249,
      "title": "Condemn Alpöge and Anthropic's anti-scientific behavior",
      "type": "story",
      "url": "https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/"
    },
    {
      "by": "todsacerdoti",
      "descendants": 269,
      "id": 50925154,
      "kids": [
        50931562,
        50927381,
        50925819,
        50931539,
        50930819,
        50926673,
        50927630,
        50925917,
        50926777,
        50930611,
        50927039,
        50927488,
        50930967,
        50927509,
        50926981,
        50926531,
        50926751,
        50927312,
        50928318,
        50928198,
        50926789,
        50926973,
        50931580,
        50925924,
        50930879,
        50927477,
        50930867,
        50927905,
        50926646,
        50925736,
        50926840,
        50927404,
        50930920,
        50926546,
        50928490,
        50927002,
        50929396,
        50927594,
        50925497,
        50929638,
        50926200,
        50927040,
        50925911,
        50925901
      ],
      "score": 953,
      "time": 1797451105,
      "title": "Own Your Phone",
      "type": "story",
      "url": "https://www.ownyourphone.org/"
    },
    {
      "by": "MarcScott",
      "descendants": 100,
      "id": 50928210,
      "kids": [
        50929675,
        50929415,
        50930261,
        50929054,
        50929743,
        50930145,
        50928974,
        50931583,
        50930291,
        50930425,
        50930206,
        50931419,
        50930157,
        50929147,
        50929653,
        50929489,
        50931100,
        50929481,
        50930005,
        50930397,
        50930044,
        50930220,
        50928923
      ],
      "score": 287,
      "text": "<a href=\"https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap\" rel=\"nofollow\">https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap</a>",
      "time": 1797465872,
      "title": "Linux privilege escalation on every kernel from v4.20",
      "type": "story",
      "url": "https://seclists.org/oss-sec/2026/q4/1214"
    },
    {
      "by": "sdko",
      "descendants": 37,
      "id": 50926931,
      "kids": [
        50931317,
        50931505,
        50929709,
        50930016,
        50930257,
        50931387,
        50929983,
        50927691,
        50927492,
        50930343
      ],
      "score": 279,
      "time": 1797458748,
      "title": "Windscribe Is Leaving Canada",
      "type": "story",
      "url": "https://windscribe.com/blog/windscribe-is-leaving-canada/"
    },
    {
      "by": "kev009",
      "descendants": 1,
      "id": 50900902,
      "kids": [
        50931535
      ],
      "score": 22,
      "time": 1797308448,
      "title": "FreeBSD 15.2 Release",
      "type": "story",
      "url": "https://www.freebsd.org/releases/15.2R/relnotes/"
    },
    {
      "by": "wondersky",
      "descendants": 17,
      "id": 50928992,
      "kids": [
        50929906,
        50929561,
        50929825,
        50930197,
        50930503,
        50929603,
        50930496,
        50929861,
        50929654,
        50929503,
        50929647
      ],
      "score": 121,
      "time": 1797469928,
      "title": "PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'",
      "type": "story",
      "url": "https://www.pgbouncer.org/changelog.html#pgbouncer-126x"
    },
    {
      "by": "MrFinch",
      "descendants": 117,
      "id": 50924548,
      "kids": [
        50926242,
        50926880,
        50926284,
        50926775,
        50925585,
        50928493,
        50925723,
        50930622,
        50928179,
        50929574,
        50927536,
        50926827,
        50925337,
        50925198,
        50929050,
        50929972,
        50929974,
        50925664,
        50930513,
        50925788,
        50925533,
        50925633,
        50926619
      ],
      "score": 405,
      "time": 1797448780,
      "title": "Tapping Don't Allow did not stop an app from accessing camera in iOS",
      "type": "story",
      "url": "https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/"
    },
    {
      "by": "pmandelstein",
      "descendants": 49,
      "id": 50927560,
      "kids": [
        50931605,
        50928824,
        50931567,
        50930663,
        50931531,
        50931410,
        50928133,
        50930207,
        50929080,
        50930158,
        50928430,
        50929737,
        50930057,
        50928470,
        50928514,
        50928640,
        50929087,
        50927936,
        50929300,
        50929629,
        50927931,
        50928914,
        50930049,
        50929475,
        50928864,
        50929541,
        50929086,
        50928670,
        50929529,
        50928916,
        50930178,
        50927561,
        50930214,
        50930528,
        50928533,
        50930004,
        50930558,
        50928709
      ],
      "score": 228,
      "text": "Hi HN. I&#x27;m 80. Over a long life I&#x27;ve been a tailor, co-founded The Farm community in Tennessee and The Book Publishing Company, and spent six decades practicing Zen in Suzuki Roshi&#x27;s lineage. I&#x27;m not a programmer. I built this over a few months on my iPad, by talking it through with Claude.<p>The idea is simple: bring a real question, choose up to ten voices from 79 (the Buddha, Jesus, Marcus Aurelius, Hannah Arendt, Freud, Mary Oliver, a hospice nurse, your grandmother…) or add your own favorite, and they answer together, nodding to or gently differing with each other. You can ask a follow-up, have one voice &quot;tell me more,&quot; or sum up the table: where the voices agree, where they differ, and one thing to carry with you.<p>The replies are imagined by AI from each person&#x27;s real teachings and way of speaking. They&#x27;re not quotes, and the site says so. I think of it as an invitation to go and read the real words.<p>Under the hood it&#x27;s one HTML page on GitHub Pages, with a small Cloudflare Worker that calls Claude. There are no accounts, no ads and nothing stored. It&#x27;s free; I cover the AI costs as a gift.<p>The few people I&#x27;ve shown it to have found it fun, and sometimes moving. I&#x27;d love to hear what you&#x27;d ask it, who&#x27;s missing from the table, and where it falls short.",
      "time": 1797462145,
      "title": "Show HN: I'm 80 and built a wisdom playground with AI",
      "type": "story",
      "url": "https://wisdomtable.ai/"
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
      "title": "Internet Friends",
      "url": "https://xkcd.com/3338/",
      "score": 274,
      "comments": 53,
      "tags": [
        "culture"
      ],
      "id": "zxir67"
    },
    {
      "title": "Feed readers have design issues",
      "url": "https://dynomight.net/feed-readers/",
      "score": 27,
      "comments": 14,
      "tags": [
        "design"
      ],
      "id": "0tev1o"
    },
    {
      "title": "Some final thoughts for the students in my grad PL class",
      "url": "https://decomposition.al/blog/2026/12/15/some-final-thoughts-for-the-students-in-my-grad-pl-class/",
      "score": 73,
      "comments": 6,
      "tags": [
        "plt"
      ],
      "id": "hsidpk"
    },
    {
      "title": "Own Your Phone initiative",
      "url": "https://www.ownyourphone.org/",
      "score": 51,
      "comments": 1,
      "tags": [
        "android",
        "hardware",
        "law",
        "security"
      ],
      "id": "m1joiz"
    },
    {
      "title": "Even old CPUs are fast. Stop assuming cryptography is expensive",
      "url": "https://xpil.eu/even-old-cpus-are-fast-stop-assuming-cryptography-is-expensive/",
      "score": 52,
      "comments": 28,
      "tags": [
        "cryptography"
      ],
      "id": "bxzaiy"
    },
    {
      "title": "The end of Anna's Archive",
      "url": "https://annas-archive.gl/",
      "score": 21,
      "comments": 1,
      "tags": [
        "culture"
      ],
      "id": "mpr6jg"
    },
    {
      "title": "X.Org Server 26.1 Released (First Major In Five Years)",
      "url": "https://www.phoronix.com/news/X.Org-Server-26.1",
      "score": 18,
      "comments": 0,
      "tags": [
        "linux"
      ],
      "id": "magmwz"
    },
    {
      "title": "CVE-2026-145930 \"Dirty Wrap\": Linux privilege escalation on every kernel from v4.20 (2018) to v7.4-rc6",
      "url": "https://seclists.org/oss-sec/2026/q4/1214",
      "score": 15,
      "comments": 0,
      "tags": [
        "linux",
        "security"
      ],
      "id": "vimp76"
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
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 87 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3621,
      "added_stars": 32234,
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
      "forks": 7702,
      "added_stars": 17534,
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
      "forks": 6812,
      "added_stars": 15566,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10014,
      "added_stars": 6845,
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
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10054,
      "added_stars": 12011,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24451,
      "added_stars": 13539,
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
      "forks": 1318,
      "added_stars": 11066,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2290,
      "added_stars": 5924,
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
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7903,
      "added_stars": 4979,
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
      "forks": 17280,
      "added_stars": 14748,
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
      "forks": 2616,
      "added_stars": 2851,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2175,
      "added_stars": 1695,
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
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6489,
      "added_stars": 11927,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2479,
      "added_stars": 2276,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 471,
      "added_stars": 548,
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
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3691,
      "added_stars": 4941,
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
      "author": "tradermonty",
      "repo": "claude-trading-skills",
      "avatar": "https://github.com/tradermonty.png",
      "repo_link": "https://github.com/tradermonty/claude-trading-skills",
      "desc": "Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1610,
      "added_stars": 5004,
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
      "author": "Jakeschincariol",
      "repo": "instagram-agent-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/instagram-agent-skill",
      "desc": "Thirteen Claude skills that run an Instagram account: Reels off 26 scored hook formulas, a viral research skill, a caption linter, and a humanizer. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2156,
      "added_stars": 6831,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Jakeschincariol",
          "href": "https://github.com/Jakeschincariol",
          "avatar": "https://avatars.githubusercontent.com/u/196724947"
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
      "forks": 19187,
      "added_stars": 8285,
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
      "author": "microsoft",
      "repo": "markitdown",
      "avatar": "https://github.com/microsoft.png",
      "repo_link": "https://github.com/microsoft/markitdown",
      "desc": "Python tool for converting files and office documents to Markdown.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 15519,
      "added_stars": 7097,
      "builtBy": [
        {
          "username": "afourney",
          "href": "https://github.com/afourney",
          "avatar": "https://avatars.githubusercontent.com/u/4017093"
        },
        {
          "username": "gagb",
          "href": "https://github.com/gagb",
          "avatar": "https://avatars.githubusercontent.com/u/13227607"
        },
        {
          "username": "sugatoray",
          "href": "https://github.com/sugatoray",
          "avatar": "https://avatars.githubusercontent.com/u/10201242"
        },
        {
          "username": "PetrAPConsulting",
          "href": "https://github.com/PetrAPConsulting",
          "avatar": "https://avatars.githubusercontent.com/u/173082609"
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
      "forks": 1802,
      "added_stars": 8828,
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
      "forks": 17325,
      "added_stars": 41063,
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
      "forks": 2948,
      "added_stars": 9125,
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 12237,
      "added_stars": 62548,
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
      "author": "firecrawl",
      "repo": "firecrawl",
      "avatar": "https://github.com/firecrawl.png",
      "repo_link": "https://github.com/firecrawl/firecrawl",
      "desc": "Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11634,
      "added_stars": 19601,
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
      "author": "arjun988",
      "repo": "blender-skills",
      "avatar": "https://github.com/arjun988.png",
      "repo_link": "https://github.com/arjun988/blender-skills",
      "desc": "94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 699,
      "added_stars": 4447,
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
      "desc": "Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10157,
      "added_stars": 23478,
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
      "forks": 1608,
      "added_stars": 8971,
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
      "author": "backnotprop",
      "repo": "plannotator",
      "avatar": "https://github.com/backnotprop.png",
      "repo_link": "https://github.com/backnotprop/plannotator",
      "desc": "The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1409,
      "added_stars": 5271,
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
          "username": "Raj1v",
          "href": "https://github.com/Raj1v",
          "avatar": "https://avatars.githubusercontent.com/u/2659756"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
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
      "forks": 7213,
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
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7312,
      "added_stars": 4012,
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
      "author": "vercel-labs",
      "repo": "skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/skills",
      "desc": "The open agent skills tool - npx skills",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3953,
      "added_stars": 4411,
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
      "author": "getpaseo",
      "repo": "paseo",
      "avatar": "https://github.com/getpaseo.png",
      "repo_link": "https://github.com/getpaseo/paseo",
      "desc": "Orchestrate multiple coding agents from desktop and mobile",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3520,
      "added_stars": 4253,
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
      "forks": 14604,
      "added_stars": 4658,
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
      "author": "tashfeenahmed",
      "repo": "freellmapi",
      "avatar": "https://github.com/tashfeenahmed.png",
      "repo_link": "https://github.com/tashfeenahmed/freellmapi",
      "desc": "10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9978,
      "added_stars": 13226,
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
      "forks": 3385,
      "added_stars": 1759,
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
      "author": "yc-software",
      "repo": "qm",
      "avatar": "https://github.com/yc-software.png",
      "repo_link": "https://github.com/yc-software/qm",
      "desc": "Multiplayer agent harness for teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2063,
      "added_stars": 978,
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
      "author": "a2ui-project",
      "repo": "a2ui",
      "avatar": "https://github.com/a2ui-project.png",
      "repo_link": "https://github.com/a2ui-project/a2ui",
      "desc": "Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1583,
      "added_stars": 2394,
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
      "title": "What Happens When 1,000 People Show Up?",
      "description": "Hi friends! 👋   Episode 2 of the CodeNewbie Podcast is out 🎉 and this one answers a question I hear...",
      "url": "https://dev.to/codenewbie/what-happens-when-1000-people-show-up-1a5m",
      "tags": "codenewbie, webperf, podcast, beginners",
      "reactions": 29,
      "comments": 2,
      "reading_time": 5,
      "author": "lolocoding"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 90,
      "comments": 16,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Exploring Decision Models, Part 2: Testing Gemini Decision 2",
      "description": "Google's new Gemini Decision 2 is faster on small to medium tasks and unlocks new use cases that failed on Decision 1.",
      "url": "https://dev.to/googleai/exploring-decision-models-part-2-testing-gemini-decision-2-j47",
      "tags": "ai, googlecloud, gemini, agents",
      "reactions": 20,
      "comments": 2,
      "reading_time": 4,
      "author": "patrickjohnkelly"
    },
    {
      "title": "Join the OpenClaw Challenge: Round 2! $5,000 in Requesty Credits and an NVIDIA DGX Spark up for grabs!",
      "description": "We're excited to announce our newest challenge with OpenClaw!  Running through December 23, the...",
      "url": "https://dev.to/devteam/join-the-openclaw-challenge-round-2-5000-in-requesty-credits-and-an-nvidia-dgx-spark-up-for-4o2c",
      "tags": "devchallenge, openclawchallenge, ai, openclaw",
      "reactions": 70,
      "comments": 1,
      "reading_time": 7,
      "author": "heyitsjem"
    },
    {
      "title": "Twenty Runs per Case: Evaluating the Agents of an ADK Research Loop With adk eval",
      "description": "Evalsets for the researcher, judge and content builder of Google's multi-agent codelab, run 20 times per case on google-adk 2.16.1, with every count computed in code and a 95% range on every pass rate.",
      "url": "https://dev.to/gde/twenty-runs-per-case-evaluating-the-agents-of-an-adk-research-loop-with-adk-eval-5eid",
      "tags": "adk, gemini, python, ai",
      "reactions": 19,
      "comments": 11,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Welcome Thread - v406",
      "description": "Leave a comment below to introduce yourself! You can talk about what brought you here, what you're...",
      "url": "https://dev.to/devteam/welcome-thread-v406-4a3b",
      "tags": "welcome",
      "reactions": 32,
      "comments": 45,
      "reading_time": 1,
      "author": "sloan"
    },
    {
      "title": "No Flights Found, or Did One Search Source Never Answer?",
      "description": "Two flight searches produced the same empty array. In one, both catalogs had answered and found...",
      "url": "https://dev.to/gde/no-flights-found-or-did-one-search-source-never-answer-3ne2",
      "tags": "testing, ai, typescript, webdev",
      "reactions": 24,
      "comments": 8,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Co-Researching Chemo Neuropathy for My Family with Gemini and Antigravity",
      "description": "Using AI swarms and physics simulation to find practical chemo-care choices    Before my family...",
      "url": "https://dev.to/gde/co-researching-chemo-neuropathy-for-my-family-with-gemini-and-antigravity-24o6",
      "tags": "ai, gemini, antigravity, science",
      "reactions": 16,
      "comments": 6,
      "reading_time": 78,
      "author": "tanaike"
    },
    {
      "title": "A multicloud control tower for AI agents: Backstage, AGNTCY and auto-discovery",
      "description": "AI agents appear in many places at once. We find them from the root of each cloud, publish them to a federated AGNTCY directory, and govern them from Backstage with Git as the desired state: four planes, one control tower, across Google Cloud and Azure.",
      "url": "https://dev.to/gde/a-multicloud-control-tower-for-ai-agents-backstage-agntcy-and-auto-discovery-12dn",
      "tags": "googlecloud, azure, ai, architecture",
      "reactions": 16,
      "comments": 1,
      "reading_time": 15,
      "author": "migas_moreno"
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
      "title": "How to Make ANY Free Chatbot Work With Your Multi-File Codebase",
      "description": "Every developer using free-tier chatbots runs into the same problem. You open ChatGPT, Claude, or...",
      "url": "https://dev.to/reptclip/how-to-make-any-free-chatbot-work-with-your-multi-file-codebase-1h5n",
      "tags": "ai, productivity, programming, tutorial",
      "reactions": 36,
      "comments": 6,
      "reading_time": 2,
      "author": "effessdev"
    },
    {
      "title": "Your Field Engineers Are Running a Free R&D Lab. Nobody's Collecting the Results.",
      "description": "The most valuable AI research in your company probably isn't happening in the platform group. It's...",
      "url": "https://dev.to/debashish_ghosal/your-field-engineers-are-running-a-free-rd-lab-nobodys-collecting-the-results-164a",
      "tags": "discuss, ai, softwareengineering, productivity",
      "reactions": 7,
      "comments": 0,
      "reading_time": 5,
      "author": "debashish_ghosal"
    },
    {
      "title": "Fast, good, cheap: can we finally pick all three?",
      "description": "Fast, good, cheap: pick two. It is usually said by someone who has just been asked for all three. The...",
      "url": "https://dev.to/cdbuckner/fast-good-cheap-can-we-finally-pick-all-three-4b6i",
      "tags": "ai, startup, productivity, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 15,
      "author": "cdbuckner"
    },
    {
      "title": "Tri-Mind Inbox Claw: an OpenClaw agent that ranks your opportunities and blocks the scams",
      "description": "This is a submission for the OpenClaw Challenge: Round 2.           What it does   My inbox mixes...",
      "url": "https://dev.to/omollohzack/tri-mind-inbox-claw-an-openclaw-agent-that-ranks-your-opportunities-and-blocks-the-scams-39hl",
      "tags": "openclawchallenge, ai, productivity, opensource",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "omollohzack"
    },
    {
      "title": "AI writes the code now. here's what still makes someone senior (from an SRE who runs agents all day)",
      "description": "writing code got cheap, judging it didn't. six habits with numbers from an SRE who works next to coding agents all day.",
      "url": "https://dev.to/fajarhide/ai-writes-the-code-now-heres-what-still-makes-someone-senior-from-an-sre-who-runs-agents-all-day-2l77",
      "tags": "ai, career, devops, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "fajarhide"
    },
    {
      "title": "How to Convert Bank Statement PDFs to Excel Locally in Browser RAM (0 Bytes Uploaded)",
      "description": "Every tax season, millions of freelancers, accountants, and small business owners do something...",
      "url": "https://dev.to/wrk0555/how-to-convert-bank-statement-pdfs-to-excel-locally-in-browser-ram-0-bytes-uploaded-1cp7",
      "tags": "webdev, privacy, javascript, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "wrk0555"
    },
    {
      "title": "Two AIs, One Notion Database — Agent Collaboration Without an Integration",
      "description": "Disclosure: No affiliate links in this post. There's nothing to sell you here — just a workflow that...",
      "url": "https://dev.to/_komachi-jp/two-ais-one-notion-database-agent-collaboration-without-an-integration-3o5e",
      "tags": "ai, productivity, buildinpublic, discuss",
      "reactions": 6,
      "comments": 0,
      "reading_time": 5,
      "author": "_komachi-jp"
    },
    {
      "title": "Building a Talking Virtual Assistant Prototype From a Single Avatar Image",
      "description": "Most virtual assistants look remarkably similar.  A small chat icon appears in the corner of a...",
      "url": "https://dev.to/_67f1d28fb6524be411d1f/building-a-talking-virtual-assistant-prototype-from-a-single-avatar-image-2j71",
      "tags": "ai, webdev, productivity, programming",
      "reactions": 5,
      "comments": 0,
      "reading_time": 15,
      "author": "_67f1d28fb6524be411d1f"
    },
    {
      "title": "Paste: an open-source, local-first clipboard manager for macOS",
      "description": "Copy a link, then a command, and the link is gone from the system clipboard. Paste is a native macOS...",
      "url": "https://dev.to/seerdeveloper/paste-an-open-source-local-first-clipboard-manager-for-macos-21ek",
      "tags": "opensource, macos, productivity, swift",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "seerdeveloper"
    },
    {
      "title": "claude-code-best-practice: a living map of agentic engineering",
      "description": "AI-assisted summary: I read the repository and its README, then wrote this overview. The project was...",
      "url": "https://dev.to/automatadotsale/claude-code-best-practice-a-living-map-of-agentic-engineering-1pme",
      "tags": "ai, llm, productivity, opensource",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "automatadotsale"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

