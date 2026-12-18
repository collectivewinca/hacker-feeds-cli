# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-18 06:23:49 UTC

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
      "forks": 2783,
      "added_stars": 6461,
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
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1356,
      "added_stars": 2209,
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
      "author": "DietrichGebert",
      "repo": "ponytail",
      "avatar": "https://github.com/DietrichGebert.png",
      "repo_link": "https://github.com/DietrichGebert/ponytail",
      "desc": "Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12644,
      "added_stars": 7133,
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
      "forks": 7667,
      "added_stars": 4605,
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
      "forks": 6090,
      "added_stars": 4492,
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
          "username": "tunnabri-ops",
          "href": "https://github.com/tunnabri-ops",
          "avatar": "https://avatars.githubusercontent.com/u/244954025"
        },
        {
          "username": "Dante-dan",
          "href": "https://github.com/Dante-dan",
          "avatar": "https://avatars.githubusercontent.com/u/19773791"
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
      "forks": 3808,
      "added_stars": 436,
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
      "forks": 38875,
      "added_stars": 143,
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
      "author": "juliangarnier",
      "repo": "anime",
      "avatar": "https://github.com/juliangarnier.png",
      "repo_link": "https://github.com/juliangarnier/anime",
      "desc": "JavaScript animation engine",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5193,
      "added_stars": 429,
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
      "author": "InukaAsith",
      "repo": "TwinDesk",
      "avatar": "https://github.com/InukaAsith.png",
      "repo_link": "https://github.com/InukaAsith/TwinDesk",
      "desc": "All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 586,
      "added_stars": 530,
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
      "author": "mozilla-firefox",
      "repo": "firefox",
      "avatar": "https://github.com/mozilla-firefox.png",
      "repo_link": "https://github.com/mozilla-firefox/firefox",
      "desc": "The official repository of Mozilla's Firefox web browser.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1943,
      "added_stars": 91,
      "builtBy": [
        {
          "username": "moz-wptsync-bot",
          "href": "https://github.com/moz-wptsync-bot",
          "avatar": "https://avatars.githubusercontent.com/u/32546304"
        },
        {
          "username": "emilio",
          "href": "https://github.com/emilio",
          "avatar": "https://avatars.githubusercontent.com/u/1323194"
        },
        {
          "username": "mfromanmoz",
          "href": "https://github.com/mfromanmoz",
          "avatar": "https://avatars.githubusercontent.com/u/88160594"
        },
        {
          "username": "bzbarsky",
          "href": "https://github.com/bzbarsky",
          "avatar": "https://avatars.githubusercontent.com/u/1457979"
        },
        {
          "username": "glandium",
          "href": "https://github.com/glandium",
          "avatar": "https://avatars.githubusercontent.com/u/1038527"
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
      "forks": 1602,
      "added_stars": 1156,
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
      "forks": 3857,
      "added_stars": 55,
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
      "by": "so-cal-schemer",
      "descendants": 26,
      "id": 50947153,
      "kids": [
        50947355,
        50947325,
        50947430,
        50947481,
        50947577,
        50947512,
        50947409,
        50947622,
        50947413,
        50947604,
        50947521,
        50947470,
        50947448,
        50947403,
        50947476,
        50947558,
        50947417
      ],
      "score": 95,
      "text": "Previously: <i>Show HN: Meet.hn – Meet the Hacker News community in your city</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=41539125\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=41539125</a> - Sept 2024 (372 comments)",
      "time": 1797569730,
      "title": "The Hacker News community in your city",
      "type": "story",
      "url": "https://meet.hn"
    },
    {
      "by": "terramex",
      "descendants": 317,
      "id": 50940325,
      "kids": [
        50940616,
        50942112,
        50939210,
        50943839,
        50942137,
        50944576,
        50938589,
        50939587,
        50941843,
        50939524,
        50940581,
        50940197,
        50938419,
        50942983,
        50939000,
        50942069,
        50941769,
        50938128,
        50938436,
        50943869,
        50942531,
        50939603,
        50940385,
        50943973,
        50939669,
        50940832,
        50944082,
        50943870,
        50943202,
        50946467,
        50940850,
        50944878,
        50943525,
        50943636,
        50938051,
        50940288,
        50942091,
        50940675,
        50941329,
        50946703,
        50942068,
        50942742,
        50940383,
        50938615,
        50945416,
        50939440,
        50939743,
        50938155,
        50944122,
        50943212,
        50941483,
        50938826,
        50946896,
        50946529,
        50945882,
        50945843,
        50938817,
        50941741,
        50939948,
        50947313,
        50947308,
        50939447,
        50941212,
        50938849,
        50943472,
        50938003,
        50941392
      ],
      "score": 1189,
      "time": 1797532437,
      "title": "Mistral 5 Nano and Flash",
      "type": "story",
      "url": "https://mistral.ai/news/mistral-5/"
    },
    {
      "by": "laurex",
      "descendants": 393,
      "id": 50936183,
      "kids": [
        50937964,
        50936784,
        50945575,
        50940028,
        50939431,
        50936773,
        50937160,
        50938844,
        50942079,
        50937935,
        50946023,
        50938489,
        50942104,
        50939575,
        50947341,
        50940852,
        50946721,
        50940242,
        50936303,
        50937936,
        50940726,
        50938343,
        50941251,
        50942418,
        50943942,
        50937855,
        50945058,
        50936692,
        50938957,
        50937978,
        50936524,
        50936873,
        50936556,
        50936859,
        50936297,
        50947340,
        50940919,
        50939649,
        50947281,
        50937650,
        50946110,
        50941640,
        50943227,
        50937981,
        50943075,
        50945570,
        50943644,
        50938985,
        50947024,
        50946504,
        50938471,
        50937659,
        50937559,
        50943970,
        50941377,
        50940102,
        50945027,
        50939583,
        50936959,
        50939907,
        50940098,
        50939301,
        50944983,
        50938647,
        50938851,
        50942048,
        50947110,
        50946571,
        50937579,
        50943991,
        50937533,
        50942135,
        50936962,
        50937804,
        50938932,
        50936803
      ],
      "score": 1412,
      "text": "See also <a href=\"https:&#x2F;&#x2F;www.michaelgeist.ca&#x2F;2026&#x2F;12&#x2F;lawful-access-vs-cyber-security-how-bill-c-22-creates-the-data-target-the-governments-own-threat-assessment-warns-about&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;www.michaelgeist.ca&#x2F;2026&#x2F;12&#x2F;lawful-access-vs-cyber-s...</a><p>Related ongoing threads:<p><i>Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50927980\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50927980</a><p><i>Windscribe Is Leaving Canada</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50926931\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50926931</a>",
      "time": 1797517492,
      "title": "Bill C-22's passage is a generational mistake",
      "type": "story",
      "url": "https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake"
    },
    {
      "by": "bigwhite",
      "descendants": 4,
      "id": 50947359,
      "kids": [
        50947641,
        50947575
      ],
      "score": 20,
      "time": 1797571804,
      "title": "Open-source ~30 MB Go alternative to OpenAI Skydive",
      "type": "story",
      "url": "https://github.com/web-casa/divemakeup"
    },
    {
      "by": "nreece",
      "descendants": 92,
      "id": 50931799,
      "kids": [
        50946694,
        50946085,
        50946358,
        50947527,
        50945856,
        50946776,
        50945977,
        50947415,
        50947379,
        50931899,
        50946958,
        50947290,
        50945766,
        50946144,
        50946437,
        50945846,
        50945767,
        50946988,
        50946140,
        50935099,
        50946247,
        50946041
      ],
      "score": 201,
      "time": 1797489756,
      "title": "Gmail \"Send as\" for third-party accounts is staying",
      "type": "story",
      "url": "https://support.google.com/mail/answer/17101213?hl=en"
    },
    {
      "by": "wondersky",
      "descendants": 516,
      "id": 50936753,
      "kids": [
        50939556,
        50939179,
        50938889,
        50938193,
        50937059,
        50941982,
        50937508,
        50947468,
        50939514,
        50938023,
        50937293,
        50939068,
        50937486,
        50946093,
        50937029,
        50941235,
        50940697,
        50944032,
        50946813,
        50938653,
        50940684,
        50939515,
        50938148,
        50937466,
        50938399,
        50943173,
        50938209,
        50939909,
        50939239,
        50942805,
        50938621,
        50938211,
        50940394,
        50938311,
        50939562,
        50937316,
        50938884,
        50940603,
        50937686,
        50943273,
        50937388,
        50937694,
        50938532,
        50939551,
        50937784,
        50941444,
        50939077,
        50940649,
        50940231,
        50937473,
        50938135,
        50937565,
        50937209,
        50937186,
        50940037,
        50937521,
        50938096,
        50937396,
        50941474,
        50944257,
        50939244,
        50941285,
        50938543,
        50937755,
        50942712,
        50937410,
        50942039,
        50937794,
        50940054,
        50938534,
        50945613,
        50937528,
        50941422,
        50937649,
        50940176,
        50939577,
        50939465,
        50939092,
        50942613,
        50940426,
        50947284,
        50946090,
        50945714,
        50946732,
        50939927,
        50939600,
        50940180,
        50938718,
        50938780,
        50937634,
        50941742,
        50940367,
        50938248,
        50938854,
        50938923,
        50937920,
        50937518,
        50946554,
        50937988,
        50940687,
        50937318
      ],
      "score": 888,
      "time": 1797519666,
      "title": "Goodbye Electron: Native desktop and web on Rune",
      "type": "story",
      "url": "https://opencode.ai/changelog/v2.6.0"
    },
    {
      "by": "mahmoudimus",
      "descendants": 99,
      "id": 50942394,
      "kids": [
        50946391,
        50944753,
        50943096,
        50945232,
        50943348,
        50942899,
        50943940,
        50944970,
        50942835,
        50944324,
        50943822,
        50944206,
        50943667,
        50943185,
        50942953,
        50943236,
        50947636,
        50943041,
        50943346,
        50943289,
        50942826,
        50946960,
        50944963,
        50943419
      ],
      "score": 331,
      "text": "<a href=\"https:&#x2F;&#x2F;cert.europa.eu&#x2F;publications&#x2F;security-advisories&#x2F;2026-029\" rel=\"nofollow\">https:&#x2F;&#x2F;cert.europa.eu&#x2F;publications&#x2F;security-advisories&#x2F;2026...</a>",
      "time": 1797540295,
      "title": "Keycloak authentication bypass/account takeover vulnerability",
      "type": "story",
      "url": "https://nvd.nist.gov/vuln/detail/cve-2026-127227"
    },
    {
      "by": "bergie",
      "descendants": 493,
      "id": 50924121,
      "kids": [
        50939175,
        50929371,
        50946908,
        50926936,
        50942621,
        50928769,
        50928588,
        50943454,
        50927878,
        50943432,
        50946913,
        50929474,
        50945597,
        50933134,
        50934467,
        50927038,
        50925485,
        50933445,
        50925903,
        50941776,
        50926283,
        50942186,
        50947499,
        50933213,
        50947177,
        50924214,
        50943504,
        50947551,
        50945101,
        50929291,
        50947485,
        50946661,
        50943884,
        50947513,
        50931482,
        50947579,
        50946855,
        50945631,
        50926012,
        50943521,
        50946060,
        50947546,
        50936819,
        50942975,
        50926570,
        50935941,
        50946087,
        50947249,
        50947311,
        50928230,
        50926512,
        50944171,
        50942655,
        50942829,
        50945729,
        50945909,
        50942812,
        50930605,
        50946503,
        50947467,
        50942161,
        50930066,
        50926733,
        50945628,
        50945016,
        50945470,
        50943542,
        50943028,
        50946572,
        50935922,
        50942410,
        50924799,
        50925535,
        50929731,
        50925710,
        50945134,
        50925380,
        50929431,
        50946513,
        50947016,
        50933398,
        50945702,
        50943573,
        50945512,
        50929336,
        50933156,
        50929787,
        50947654,
        50929660,
        50947371,
        50947534,
        50931805,
        50927175,
        50945701,
        50946614,
        50945386,
        50946323,
        50925855,
        50930933,
        50947461,
        50928692,
        50946337,
        50947449,
        50939904,
        50943311,
        50944715,
        50943562,
        50944066,
        50941836,
        50940360,
        50933222,
        50933388,
        50943001,
        50936124,
        50933852,
        50943691,
        50943436,
        50931859,
        50945203,
        50927650,
        50939958,
        50942534,
        50926319,
        50930452,
        50925050,
        50929602,
        50927270,
        50942775,
        50927352,
        50943350,
        50945960,
        50926720,
        50945359,
        50945325,
        50944250,
        50927386,
        50933962,
        50943337,
        50945994,
        50943097,
        50930260,
        50942264,
        50942064,
        50942040,
        50945142,
        50931692,
        50946751,
        50925511,
        50928947,
        50930090,
        50937875,
        50924838,
        50929839,
        50945743,
        50930680,
        50929809,
        50944941,
        50944121,
        50942698,
        50944228,
        50934655,
        50929987,
        50931014,
        50944404,
        50947015,
        50947234,
        50945001,
        50945335,
        50936533,
        50945351,
        50943536,
        50928139,
        50934697
      ],
      "score": 2417,
      "text": "Related: <i>Reflections on xkcd&#x27;s “Internet Friends”</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50931374\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50931374</a>",
      "time": 1797447227,
      "title": "Internet Friends",
      "type": "story",
      "url": "https://xkcd.com/3338/"
    },
    {
      "by": "frozenseven",
      "descendants": 87,
      "id": 50945279,
      "kids": [
        50945669,
        50945848,
        50945428,
        50945573,
        50946005,
        50947007,
        50945485,
        50947182,
        50947222,
        50946629,
        50946643,
        50945562,
        50945605,
        50947076,
        50945534,
        50946502,
        50945972,
        50945563,
        50946543,
        50945800,
        50945686,
        50945664,
        50945579,
        50945540
      ],
      "score": 119,
      "time": 1797554019,
      "title": "Mathocalypse Tracker",
      "type": "story",
      "url": "https://defensesindepth.bio/mathocalypse-tracker/"
    },
    {
      "by": "matt_d",
      "descendants": 11,
      "id": 50946331,
      "kids": [
        50947299,
        50947246,
        50947184
      ],
      "score": 45,
      "time": 1797562429,
      "title": "Formally Verifying Signal's Security at the Machine-Code Level",
      "type": "story",
      "url": "https://arxiv.org/abs/2612.26424"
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
      "title": "Magnolia, a free post-quantum CA operated in Europe",
      "url": "https://blog.magnolia-ca.eu/hello/",
      "score": 116,
      "comments": 7,
      "tags": [
        "cryptography",
        "merkle-trees",
        "web"
      ],
      "id": "bkiyn5"
    },
    {
      "title": "Former VirtualBox Developers Looking At Creating A Fork",
      "url": "https://www.phoronix.com/news/VirtualBox-Fork-Likely",
      "score": 38,
      "comments": 8,
      "tags": [
        "linux",
        "virtualization"
      ],
      "id": "356p4z"
    },
    {
      "title": "Introducing HTC, The Haskell Typechecker",
      "url": "https://artingh.com/posts/introducing-htc/index.html",
      "score": 63,
      "comments": 0,
      "tags": [
        "haskell"
      ],
      "id": "epyska"
    },
    {
      "title": "Internet Friends",
      "url": "https://xkcd.com/3338/",
      "score": 629,
      "comments": 113,
      "tags": [
        "culture"
      ],
      "id": "zxir67"
    },
    {
      "title": "Offpunk, an offline-first command-line browser",
      "url": "https://offpunk.net/index.html",
      "score": 21,
      "comments": 3,
      "tags": [
        "browsers"
      ],
      "id": "q7ksw3"
    },
    {
      "title": "Devine Lu Linvega - Computers in Amber | Øredev 2026",
      "url": "https://www.youtube.com/watch?v=LctBimd4ewk",
      "score": 34,
      "comments": 0,
      "tags": [
        "games",
        "retrocomputing",
        "video"
      ],
      "id": "5dlyjb"
    },
    {
      "title": "Feed readers have design issues",
      "url": "https://dynomight.net/feed-readers/",
      "score": 64,
      "comments": 30,
      "tags": [
        "design"
      ],
      "id": "0tev1o"
    },
    {
      "title": "The end of Anna's Archive",
      "url": "https://annas-archive.gl/",
      "score": 198,
      "comments": 24,
      "tags": [
        "culture"
      ],
      "id": "mpr6jg"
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
      "forks": 3629,
      "added_stars": 31430,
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
      "forks": 7733,
      "added_stars": 17109,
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
      "forks": 6832,
      "added_stars": 15649,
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
      "forks": 10116,
      "added_stars": 6440,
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
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24485,
      "added_stars": 13113,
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
      "forks": 10066,
      "added_stars": 11949,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1335,
      "added_stars": 9967,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7915,
      "added_stars": 5009,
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
      "forks": 2478,
      "added_stars": 2306,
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
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2312,
      "added_stars": 5587,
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
      "author": "openai",
      "repo": "skills",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/skills",
      "desc": "Skills Catalog for Codex",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2179,
      "added_stars": 1744,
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
      "forks": 6516,
      "added_stars": 11858,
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
      "forks": 2626,
      "added_stars": 2799,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 17305,
      "added_stars": 14702,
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
      "forks": 476,
      "added_stars": 588,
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
      "forks": 3720,
      "added_stars": 4995,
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
      "forks": 1617,
      "added_stars": 4314,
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
      "forks": 2172,
      "added_stars": 6734,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 62568,
      "added_stars": 10985,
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
      "author": "yt-dlp",
      "repo": "yt-dlp",
      "avatar": "https://github.com/yt-dlp.png",
      "repo_link": "https://github.com/yt-dlp/yt-dlp",
      "desc": "A feature-rich command-line audio/video downloader",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 19214,
      "added_stars": 8219,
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
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1804,
      "added_stars": 8556,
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
      "forks": 17475,
      "added_stars": 40810,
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
      "forks": 2962,
      "added_stars": 9261,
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
      "forks": 12455,
      "added_stars": 64558,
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
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10223,
      "added_stars": 24248,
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
      "author": "firecrawl",
      "repo": "firecrawl",
      "avatar": "https://github.com/firecrawl.png",
      "repo_link": "https://github.com/firecrawl/firecrawl",
      "desc": "Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11654,
      "added_stars": 19625,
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
      "author": "arjun988",
      "repo": "blender-skills",
      "avatar": "https://github.com/arjun988.png",
      "repo_link": "https://github.com/arjun988/blender-skills",
      "desc": "94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 711,
      "added_stars": 4375,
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
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1611,
      "added_stars": 9109,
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
      "forks": 7224,
      "added_stars": 2558,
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
      "forks": 7334,
      "added_stars": 4068,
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
      "forks": 3975,
      "added_stars": 4370,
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
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14625,
      "added_stars": 4799,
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
      "forks": 3534,
      "added_stars": 4267,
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
      "author": "tashfeenahmed",
      "repo": "freellmapi",
      "avatar": "https://github.com/tashfeenahmed.png",
      "repo_link": "https://github.com/tashfeenahmed/freellmapi",
      "desc": "10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10055,
      "added_stars": 12930,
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
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6441,
      "added_stars": 2867,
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
      "author": "backnotprop",
      "repo": "plannotator",
      "avatar": "https://github.com/backnotprop.png",
      "repo_link": "https://github.com/backnotprop/plannotator",
      "desc": "The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1416,
      "added_stars": 4665,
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
      "author": "a2ui-project",
      "repo": "a2ui",
      "avatar": "https://github.com/a2ui-project.png",
      "repo_link": "https://github.com/a2ui-project/a2ui",
      "desc": "Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1586,
      "added_stars": 2365,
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
      "author": "MiniMax-AI",
      "repo": "minimax-code",
      "avatar": "https://github.com/MiniMax-AI.png",
      "repo_link": "https://github.com/MiniMax-AI/minimax-code",
      "desc": "MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 443,
      "added_stars": 1517,
      "builtBy": [
        {
          "username": "hetaoBackend",
          "href": "https://github.com/hetaoBackend",
          "avatar": "https://avatars.githubusercontent.com/u/45447813"
        },
        {
          "username": "SaladDay",
          "href": "https://github.com/SaladDay",
          "avatar": "https://avatars.githubusercontent.com/u/92240037"
        },
        {
          "username": "yujiachen-y",
          "href": "https://github.com/yujiachen-y",
          "avatar": "https://avatars.githubusercontent.com/u/28509046"
        },
        {
          "username": "1anZhang",
          "href": "https://github.com/1anZhang",
          "avatar": "https://avatars.githubusercontent.com/u/7406491"
        },
        {
          "username": "zephyr-fallow",
          "href": "https://github.com/zephyr-fallow",
          "avatar": "https://avatars.githubusercontent.com/u/283546196"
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
      "forks": 2065,
      "added_stars": 977,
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
      "title": "How SynthID hides a watermark in AI text (and why it skips code)",
      "description": "A couple of years ago you could catch AI images by counting fingers. Models got better, and people...",
      "url": "https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d",
      "tags": "ai, gemini, machinelearning, python",
      "reactions": 15,
      "comments": 3,
      "reading_time": 7,
      "author": "annthurium"
    },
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
      "title": "Does a Second Gemini Agent Improve Travel Disruption Triage?",
      "description": "A 45-minute delay should trigger an alert in my synthetic travel policy. A 44-minute delay should...",
      "url": "https://dev.to/gde/does-a-second-gemini-agent-improve-travel-disruption-triage-72e",
      "tags": "ai, gemini, testing, typescript",
      "reactions": 24,
      "comments": 9,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 91,
      "comments": 17,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "How to generate a parallax game with Gemini Nano Banana and Antigravity",
      "description": "Building a 16-bit parallax game using Gemini Nano Banana 3 SVG layering and Google Antigravity.",
      "url": "https://dev.to/googleai/how-to-generate-a-parallax-game-with-gemini-nano-banana-and-antigravity-5djg",
      "tags": "gemini, antigravity, nanobanana, gamedev",
      "reactions": 11,
      "comments": 1,
      "reading_time": 17,
      "author": "picardparis"
    },
    {
      "title": "No Flights Found, or Did One Search Source Never Answer?",
      "description": "Two flight searches produced the same empty array. In one, both catalogs had answered and found...",
      "url": "https://dev.to/gde/no-flights-found-or-did-one-search-source-never-answer-3ne2",
      "tags": "testing, ai, typescript, webdev",
      "reactions": 29,
      "comments": 35,
      "reading_time": 3,
      "author": "raju_dandigam"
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
      "title": "Twenty Runs per Case: Evaluating the Agents of an ADK Research Loop With adk eval",
      "description": "Evalsets for the researcher, judge and content builder of Google's multi-agent codelab, run 20 times per case on google-adk 2.16.1, with every count computed in code and a 95% range on every pass rate.",
      "url": "https://dev.to/gde/twenty-runs-per-case-evaluating-the-agents-of-an-adk-research-loop-with-adk-eval-5eid",
      "tags": "adk, gemini, python, ai",
      "reactions": 24,
      "comments": 15,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Gemini Decision 2 vs Gemini Decision 1: Same Price, Sharper Answers",
      "description": "Gemini Decision 2 replaces Decision 1 on the Gemini Decisions API at the same price. Six benchmark runs per model on 48 labelled support tickets, a 1 to 100 question latency test, new confidence cutoffs, and an ADK agent switched over and tested in the terminal and the web UI.",
      "url": "https://dev.to/gde/gemini-decision-2-vs-gemini-decision-1-same-price-sharper-answers-124j",
      "tags": "gemini, adk, ai, machinelearning",
      "reactions": 30,
      "comments": 4,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "Co-Researching Chemo Neuropathy for My Family with Gemini and Antigravity",
      "description": "Using AI swarms and physics simulation to find practical chemo-care choices    Before my family...",
      "url": "https://dev.to/gde/co-researching-chemo-neuropathy-for-my-family-with-gemini-and-antigravity-24o6",
      "tags": "ai, gemini, antigravity, science",
      "reactions": 16,
      "comments": 7,
      "reading_time": 78,
      "author": "tanaike"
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
      "reactions": 58,
      "comments": 9,
      "reading_time": 2,
      "author": "effessdev"
    },
    {
      "title": "What Is Agentic AI? I Tested Agents at Three Levels of Access",
      "description": "What agentic AI is, how it differs from a chatbot, the levels of access an agent can have and what I measured at each, up to a local OpenAI Skydive al",
      "url": "https://dev.to/vladimir_beskorovainyi/what-is-agentic-ai-i-tested-agents-at-three-levels-of-access-26og",
      "tags": "ai, llm, machinelearning, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "vladimir_beskorovainyi"
    },
    {
      "title": "Building a 100% Client-Side Bulk PDF Generator in the Browser (No Server, No Uploads)",
      "description": "Every month I invoice a handful of clients from a spreadsheet. Every free \"CSV to invoice PDF\" tool I...",
      "url": "https://dev.to/alexkim_builds/building-a-100-client-side-bulk-pdf-generator-in-the-browser-no-server-no-uploads-2kf0",
      "tags": "webdev, javascript, productivity, showdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "alexkim_builds"
    },
    {
      "title": "Daily Paper: a family newspaper press for OpenClaw",
      "description": "This is a submission for the OpenClaw Challenge: Round 2.  #openclawchallenge           Daily Paper:...",
      "url": "https://dev.to/robert_anderson/daily-paper-a-family-newspaper-press-for-openclaw-4pc9",
      "tags": "openclawchallenge, ai, productivity, family",
      "reactions": 0,
      "comments": 0,
      "reading_time": 7,
      "author": "robert_anderson"
    },
    {
      "title": "Your Deployment Finished. Who Owns the First Hour?",
      "description": "The last green check arrives at 4:59. The developer leaves the release channel and support starts...",
      "url": "https://dev.to/umeramindurrani/your-deployment-finished-who-owns-the-first-hour-2jn6",
      "tags": "devops, productivity",
      "reactions": 0,
      "comments": 1,
      "reading_time": 1,
      "author": "umeramindurrani"
    },
    {
      "title": "How I Built Remock Single-Handedly: A Global CBT Exam & Practice Platform (Next.js 16, React 19 & Dual-Gateway Checkout)",
      "description": "Most exam-prep platforms fall into one of two traps: either they charge $100–$400+ USD for basic...",
      "url": "https://dev.to/ashish_kumar_919e42d004cc/how-i-built-remock-single-handedly-a-global-cbt-exam-practice-platform-nextjs-16-react-19--262g",
      "tags": "webdev, nextjs, ai, productivity",
      "reactions": 3,
      "comments": 0,
      "reading_time": 4,
      "author": "ashish_kumar_919e42d004cc"
    },
    {
      "title": "OpenAI Skydive Alternative: I Fixed One Line and My Local Agent Passed 20 of 24 Runs",
      "description": "What OpenAI Skydive is, its open-source alternatives, and my test of NanoSkydive with Qwen3-VL 8B on a Mac mini, where a one-line fix took 6 of 24 run",
      "url": "https://dev.to/vladimir_beskorovainyi/openai-skydive-alternative-i-fixed-one-line-and-my-local-agent-passed-20-of-24-runs-51c5",
      "tags": "ai, llm, productivity, machinelearning",
      "reactions": 0,
      "comments": 0,
      "reading_time": 10,
      "author": "vladimir_beskorovainyi"
    },
    {
      "title": "How I test an AI or n8n workflow on a real week of work before anyone relies on it",
      "description": "When a small team or solo founder asks me to automate a recurring task with AI or n8n, the build is...",
      "url": "https://dev.to/darshanasomani/how-i-test-an-ai-or-n8n-workflow-on-a-real-week-of-work-before-anyone-relies-on-it-4b52",
      "tags": "productivity, ai, automation, n8n",
      "reactions": 0,
      "comments": 1,
      "reading_time": 4,
      "author": "darshanasomani"
    },
    {
      "title": "How to share memory across Claude Code, Codex, and other AI agents",
      "description": "If you use AI coding agents every day, you have probably had this moment.  You switch from your work...",
      "url": "https://dev.to/phoebe_49/how-to-share-memory-across-claude-code-codex-and-other-ai-agents-4m35",
      "tags": "ai, productivity, devtools, opensource",
      "reactions": 1,
      "comments": 1,
      "reading_time": 4,
      "author": "phoebe_49"
    },
    {
      "title": "Practical Guide to OpenAI Codex CLI in 2026: AGENTS.md, Context Discipline & Multi-Provider Setup",
      "description": "Moving from copy-pasting code snippets in a browser to running OpenAI Codex CLI directly inside a...",
      "url": "https://dev.to/haoran_xv/practical-guide-to-openai-codex-cli-in-2026-agentsmd-context-discipline-multi-provider-setup-2nmb",
      "tags": "aicodexprodwebdevuctivitai, codex, productivity, webdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "haoran_xv"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

