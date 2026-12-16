# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-16 06:23:49 UTC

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
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 69,
      "comments": 16,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "How Do You Diagnose a Headless Cypress Session That Never Reaches a Test?",
      "description": "Cypress accepted my command to run a broken spec. The command exited with code zero. A moment later...",
      "url": "https://dev.to/gde/how-do-you-diagnose-a-headless-cypress-session-that-never-reaches-a-test-43d3",
      "tags": "cypress, testing, webdev, debugging",
      "reactions": 15,
      "comments": 7,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Help us Develop a Resource List API for Developers!",
      "description": "This is a re-upload since there were issues on dev.to when publishing. To those who are trying to...",
      "url": "https://dev.to/devengers/help-us-develop-a-resource-list-api-for-developers-16hm",
      "tags": "discuss, community, api, opensource",
      "reactions": 75,
      "comments": 22,
      "reading_time": 2,
      "author": "francistrdev"
    },
    {
      "title": "music monday",
      "description": "Let's make our mondays a little more magical with music! 🎶 Sometimes a song can brighten our day,...",
      "url": "https://dev.to/necoz/music-monday-3ifp",
      "tags": "music, neocz",
      "reactions": 64,
      "comments": 39,
      "reading_time": 1,
      "author": "star123"
    },
    {
      "title": "State of Software Development 2026: Should We Still Write Code for Humans?",
      "description": "For most of my career, the most important testing document in a project wasn't a test. It was a...",
      "url": "https://dev.to/gde/state-of-software-development-2026-should-we-still-write-code-for-humans-31n5",
      "tags": "architecture, softwaredevelopment, softwareengineering, testing",
      "reactions": 17,
      "comments": 3,
      "reading_time": 17,
      "author": "kulaone"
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
      "title": "DungeonVault: Protecting the D&D Oracle with AlloyDB and MCP Toolbox",
      "description": "How to protect a Gemini on Vertex AI assistant against cross-player data leaks by combining AlloyDB for PostgreSQL Parameterized Secure Views and MCP…",
      "url": "https://dev.to/gde/dungeonvault-protecting-the-dd-oracle-with-alloydb-and-mcp-toolbox-474j",
      "tags": "ai, security, postgres, googlecloud",
      "reactions": 17,
      "comments": 5,
      "reading_time": 7,
      "author": "laura_morillo"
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
      "title": "Trace One Agent Decision Back to Two Independent Events",
      "description": "A flight changes gates. Separately, a travel policy changes who needs assistance. One decision...",
      "url": "https://dev.to/gde/trace-one-agent-decision-back-to-two-independent-events-2loe",
      "tags": "observability, opentelemetry, typescript, ai",
      "reactions": 26,
      "comments": 21,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "With Thinking On, Gemma 4 E2B Reads Diagrams Like E4B on an 8 GB GPU",
      "description": "With thinking on, Gemma 4 E2B answered 348 of 500 AI2D diagram questions on an 8 GB RTX 3050, against 235 with it off and level with E4B's 346. The 12B gains on charts, 318 against 285, but on diagrams it thought until the limit on 106 questions.",
      "url": "https://dev.to/gde/with-thinking-on-gemma-4-e2b-reads-diagrams-like-e4b-on-an-8-gb-gpu-52c0",
      "tags": "gemma, llm, vision, reasoning",
      "reactions": 22,
      "comments": 9,
      "reading_time": 8,
      "author": "xbill"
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
      "author": "mksglu",
      "repo": "context-mode",
      "avatar": "https://github.com/mksglu.png",
      "repo_link": "https://github.com/mksglu/context-mode",
      "desc": "Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2733,
      "added_stars": 5826,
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
      "forks": 12714,
      "added_stars": 6805,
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
      "forks": 7628,
      "added_stars": 4680,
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
      "author": "jackwener",
      "repo": "OpenCLI",
      "avatar": "https://github.com/jackwener.png",
      "repo_link": "https://github.com/jackwener/OpenCLI",
      "desc": "Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3272,
      "added_stars": 803,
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
      "author": "serhii-londar",
      "repo": "open-source-mac-os-apps",
      "avatar": "https://github.com/serhii-londar.png",
      "repo_link": "https://github.com/serhii-londar/open-source-mac-os-apps",
      "desc": "🚀 Awesome list of open source applications for macOS. https://serhii-londar.github.io/open-source-mac-os-apps https://t.me/s/opensourcemacosapps",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3775,
      "added_stars": 660,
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
      "author": "cloudflare",
      "repo": "security-audit-skill",
      "avatar": "https://github.com/cloudflare.png",
      "repo_link": "https://github.com/cloudflare/security-audit-skill",
      "desc": "A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 6249,
      "added_stars": 4728,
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
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "forks": 1586,
      "added_stars": 1273,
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
      "forks": 3851,
      "added_stars": 79,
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
      "author": "coreyhaines31",
      "repo": "marketingskills",
      "avatar": "https://github.com/coreyhaines31.png",
      "repo_link": "https://github.com/coreyhaines31/marketingskills",
      "desc": "Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9950,
      "added_stars": 1367,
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
      "author": "affaan-m",
      "repo": "ECC",
      "avatar": "https://github.com/affaan-m.png",
      "repo_link": "https://github.com/affaan-m/ECC",
      "desc": "The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 47327,
      "added_stars": 4280,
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
      "author": "InukaAsith",
      "repo": "TwinDesk",
      "avatar": "https://github.com/InukaAsith.png",
      "repo_link": "https://github.com/InukaAsith/TwinDesk",
      "desc": "All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 575,
      "added_stars": 527,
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
      "author": "microsoft",
      "repo": "Web-Dev-For-Beginners",
      "avatar": "https://github.com/microsoft.png",
      "repo_link": "https://github.com/microsoft/Web-Dev-For-Beginners",
      "desc": "24 Lessons, 12 Weeks, Get Started as a Web Developer",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 16258,
      "added_stars": 120,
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
      "author": "is-a-dev",
      "repo": "register",
      "avatar": "https://github.com/is-a-dev.png",
      "repo_link": "https://github.com/is-a-dev/register",
      "desc": "Grab your own sweet-looking '.is-a.dev' subdomain.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 38626,
      "added_stars": 151,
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
      "author": "OpenWhispr",
      "repo": "openwhispr",
      "avatar": "https://github.com/OpenWhispr.png",
      "repo_link": "https://github.com/OpenWhispr/openwhispr",
      "desc": "Voice-to-text dictation app with local (Nvidia Parakeet/Whisper) and cloud models (BYOK). Privacy-first and available cross-platform.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1786,
      "added_stars": 676,
      "builtBy": [
        {
          "username": "gabrielste1n",
          "href": "https://github.com/gabrielste1n",
          "avatar": "https://avatars.githubusercontent.com/u/11309189"
        },
        {
          "username": "Chadpiha",
          "href": "https://github.com/Chadpiha",
          "avatar": "https://avatars.githubusercontent.com/u/48052303"
        },
        {
          "username": "boseq",
          "href": "https://github.com/boseq",
          "avatar": "https://avatars.githubusercontent.com/u/307062491"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "xAlcahest",
          "href": "https://github.com/xAlcahest",
          "avatar": "https://avatars.githubusercontent.com/u/62606476"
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
      "title": "I Tested 40 Prompt Injection Attacks on My AWS AI SRE. 12 Worked. Then I Fixed It.",
      "description": "The Well-Architected review skill found one hole in my read-only AI SRE on AWS. I attacked it live, fixed it and measured the result: steered root causes went from 12/40 to 0/40, with no latency cost.",
      "url": "https://dev.to/aws-builders/i-tested-40-prompt-injection-attacks-on-my-aws-ai-sre-12-worked-then-i-fixed-it-1ojl",
      "tags": "aws, security, ai, devops",
      "reactions": 26,
      "comments": 34,
      "reading_time": 5,
      "author": "sarvar_04"
    },
    {
      "title": "Our AI Classifier Caught Every Malicious Operator. It Also Caught Every Honest One",
      "description": "For most of the project, the numbers made us happy. Our classifier could look at what an AI agent did...",
      "url": "https://dev.to/ayush_singh321/our-ai-classifier-caught-every-malicious-operator-it-also-caught-every-honest-one-41m0",
      "tags": "ai, security, discuss, agents",
      "reactions": 30,
      "comments": 53,
      "reading_time": 6,
      "author": "ayush_singh321"
    },
    {
      "title": "I Just Wanted a Browser Translator That Felt Right ☕",
      "description": "An AI did most of the coding. I brought the ideas, tried each version, and kept asking for one more...",
      "url": "https://dev.to/thethirdcup/i-just-wanted-a-browser-translator-that-felt-right-4dki",
      "tags": "discuss, ai, programming, testing",
      "reactions": 97,
      "comments": 67,
      "reading_time": 8,
      "author": "xulingfeng"
    },
    {
      "title": "Works as Designed: Discarding Too Much of a CSS Rule",
      "description": "It was another \"today I relearned\" moment when I rediscovered what I should have known already, and...",
      "url": "https://dev.to/ingosteinke/works-as-designed-discarding-too-much-of-a-css-rule-3e3o",
      "tags": "webdev, todayilearned, css, ai",
      "reactions": 31,
      "comments": 6,
      "reading_time": 5,
      "author": "ingosteinke"
    },
    {
      "title": "Why my documenter agent starts from the diff, then checks its own draft",
      "description": "How the documenter agent writes docs only after QA passes, updates every doc the change touches, checks its own draft against the code, and cleans the prose.",
      "url": "https://dev.to/shubham399/why-my-documenter-agent-starts-from-the-diff-then-checks-its-own-draft-3pbm",
      "tags": "ai, agents, documentation, automation",
      "reactions": 9,
      "comments": 18,
      "reading_time": 7,
      "author": "shubham399"
    },
    {
      "title": "The Third Cup: My AI Fixed the Test by Skipping It",
      "description": "Sometimes the easiest way to make a warning disappear is to turn off the warning—not fix the...",
      "url": "https://dev.to/thethirdcup/the-third-cup-my-ai-fixed-the-test-by-skipping-it-51o5",
      "tags": "ai, programming, beginners, discuss",
      "reactions": 63,
      "comments": 60,
      "reading_time": 8,
      "author": "acatnigh"
    },
    {
      "title": "The Job Listing Was Fake. The Interviewer Was AI. The Scam Was Real",
      "description": "She applied for a real job at a real company. The listing looked real. The recruiter sounded real....",
      "url": "https://dev.to/faraz_farhan_83ed23a154a2/the-job-listing-was-fake-the-interviewer-was-ai-the-scam-was-real-80e",
      "tags": "ai, cybersecurity, jobs, scams",
      "reactions": 4,
      "comments": 2,
      "reading_time": 6,
      "author": "faraz_farhan_83ed23a154a2"
    },
    {
      "title": "I Investigated My Rising LLM Costs and Found That My AI Judge's Pass Rate Had Halved",
      "description": "A production investigation into evaluation drift: why a decision model's pass rate fell from 88.8% to 44.3% before a model upgrade, and what that means for LLM observability.",
      "url": "https://dev.to/enjoydarts/i-investigated-my-rising-llm-costs-and-found-that-my-ai-judges-pass-rate-had-halved-2c0a",
      "tags": "ai, llm, observability, mcp",
      "reactions": 6,
      "comments": 49,
      "reading_time": 11,
      "author": "enjoydarts"
    },
    {
      "title": "Building a Software Factory: Full Tutorial",
      "description": "An AI software factory is a setup where several AI coding agents work through a queue of tickets at...",
      "url": "https://dev.to/studio1hq/building-a-software-factory-full-tutorial-36kd",
      "tags": "ai, python, langchain, tutorial",
      "reactions": 22,
      "comments": 3,
      "reading_time": 16,
      "author": "shivamkatare"
    },
    {
      "title": "The Scope Line Didn't Stop the Widening. It Made the Widening Returnable.",
      "description": "Done means: totals.py rounds half-cents the same way the invoice does. May touch: billing/totals.py....",
      "url": "https://dev.to/aheadkit/the-scope-line-didnt-stop-the-widening-it-made-the-widening-returnable-182f",
      "tags": "ai, programming, discuss, productivity",
      "reactions": 0,
      "comments": 3,
      "reading_time": 3,
      "author": "aheadkit"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "zdw",
      "descendants": 93,
      "id": 50912948,
      "kids": [
        50913173,
        50913005,
        50914141,
        50914814,
        50914837,
        50914990,
        50914796,
        50914113,
        50914457,
        50914300,
        50913220,
        50915540,
        50913253,
        50913748,
        50914226,
        50913993,
        50914815,
        50913806,
        50913527,
        50914657
      ],
      "score": 473,
      "time": 1797380819,
      "title": "Rtings discovers TV firmware mentioning their name, used to cheat during testing [video]",
      "type": "story",
      "url": "https://www.youtube.com/watch?v=1Lka-hNXP74"
    },
    {
      "by": "edent",
      "descendants": 1038,
      "id": 50906571,
      "kids": [
        50914256,
        50914819,
        50907894,
        50915334,
        50909450,
        50907035,
        50907277,
        50908322,
        50907267,
        50914438,
        50911338,
        50907026,
        50906895,
        50906722,
        50906931,
        50910241,
        50908313,
        50907636,
        50907926,
        50908128,
        50906808,
        50912618,
        50913765,
        50909597,
        50910493,
        50912018,
        50908682,
        50908551,
        50908782,
        50910851,
        50910741,
        50907074,
        50909874,
        50908154,
        50907581,
        50910518,
        50910337,
        50911774,
        50914671,
        50910985,
        50910428,
        50906834,
        50908604,
        50908064,
        50908587,
        50915650,
        50908557,
        50906930,
        50907051,
        50906886,
        50914477,
        50907172,
        50909883,
        50913096,
        50906811,
        50909239,
        50908876,
        50913871,
        50909688,
        50910124,
        50914035,
        50911159,
        50908712,
        50909527,
        50906822,
        50914654,
        50914092,
        50910576,
        50912529,
        50908570,
        50911793,
        50907368,
        50913169,
        50911196,
        50914725,
        50906756,
        50914121,
        50908120,
        50909039,
        50909107,
        50912927,
        50912756,
        50907480,
        50907173,
        50910233,
        50909599,
        50906924,
        50911195,
        50910872,
        50906830,
        50909159,
        50908881,
        50907821,
        50906843,
        50909097,
        50908844,
        50907453,
        50912225,
        50908263,
        50909310,
        50914020,
        50910710,
        50909349,
        50912147,
        50912061,
        50906970,
        50912790,
        50912643,
        50910463,
        50913105,
        50907831,
        50910065,
        50906796,
        50906945,
        50906761
      ],
      "score": 2005,
      "time": 1797350612,
      "title": "Researcher releases iOS zero-day after no response from Apple",
      "type": "story",
      "url": "https://github.com/lostfnm/hotd0g"
    },
    {
      "by": "notfried",
      "descendants": 69,
      "id": 50914441,
      "kids": [
        50915088,
        50915426,
        50915537,
        50915479,
        50915601,
        50915147,
        50914821,
        50915009,
        50915459,
        50915256,
        50914909,
        50914536
      ],
      "score": 112,
      "time": 1797391599,
      "title": "AI attack tools are making margin calls on tech debt",
      "type": "story",
      "url": "https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/"
    },
    {
      "by": "aghuang",
      "descendants": 283,
      "id": 50909348,
      "kids": [
        50909862,
        50910160,
        50909603,
        50910473,
        50915420,
        50915557,
        50915560,
        50912167,
        50909778,
        50910262,
        50910810,
        50909777,
        50913742,
        50914262,
        50910286,
        50909694,
        50913840,
        50911486,
        50909580,
        50911484,
        50909504,
        50912175,
        50913423,
        50909734,
        50910863,
        50909587,
        50913170,
        50910526,
        50911687,
        50911190,
        50912617,
        50912610,
        50910244,
        50912726,
        50914791,
        50914617,
        50912318,
        50912439,
        50911869,
        50910474,
        50911546,
        50910134,
        50914607,
        50914430,
        50911956,
        50910698,
        50912569,
        50912512,
        50909818,
        50911603,
        50913124,
        50910636,
        50910605,
        50910268,
        50913371,
        50910059,
        50910294,
        50914603,
        50914163,
        50914339,
        50911495,
        50912134,
        50909898,
        50910628,
        50909703,
        50909868
      ],
      "score": 745,
      "time": 1797362076,
      "title": "OpenPilot 1.0",
      "type": "story",
      "url": "https://blog.comma.ai/openpilot1.0/"
    },
    {
      "by": "sklargh",
      "descendants": 103,
      "id": 50910525,
      "kids": [
        50910931,
        50913313,
        50911526,
        50910964,
        50910845,
        50910911,
        50912241,
        50910886,
        50911678,
        50910893,
        50911241,
        50911029,
        50910878,
        50912447,
        50914176,
        50911444,
        50912750,
        50912853,
        50911300,
        50911503,
        50912905,
        50910849,
        50910864
      ],
      "score": 361,
      "time": 1797367724,
      "title": "Privacy and Security Notice: Health100 Personal Health Records Privacy Policy",
      "type": "story",
      "url": "https://www.health100.com/phr_privacy_policy"
    },
    {
      "by": "ravenical",
      "descendants": 96,
      "id": 50911482,
      "kids": [
        50913270,
        50914710,
        50914132,
        50913004,
        50914956,
        50913405,
        50913382,
        50914858,
        50912067,
        50913610,
        50912558,
        50911751,
        50911899,
        50912431,
        50913743,
        50914208,
        50914105,
        50914249,
        50912024,
        50914153,
        50912328,
        50912619,
        50914738,
        50912095,
        50912455,
        50912276,
        50913312
      ],
      "score": 332,
      "text": "<a href=\"https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;evaluations&#x2F;artificial-analysis-decision-index\" rel=\"nofollow\">https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;evaluations&#x2F;artificial-analysi...</a>",
      "time": 1797372440,
      "title": "Gemini Decision 2",
      "type": "story",
      "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/"
    },
    {
      "by": "fzliu",
      "descendants": 36,
      "id": 50913660,
      "kids": [
        50915363,
        50914138,
        50914929,
        50915564,
        50914899,
        50914608,
        50915007,
        50914375,
        50914580,
        50914887,
        50914707,
        50915338,
        50915089,
        50914158,
        50914579,
        50914072,
        50914009,
        50914695,
        50914963,
        50914761,
        50915241,
        50914523
      ],
      "score": 92,
      "time": 1797385332,
      "title": "Way faster lossless compression with LLMs",
      "type": "story",
      "url": "https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/"
    },
    {
      "by": "ankitg12",
      "descendants": 4,
      "id": 50900295,
      "kids": [
        50915605,
        50915370,
        50915610
      ],
      "score": 24,
      "time": 1797302899,
      "title": "The 'magical' Shell history: Atuin",
      "type": "story",
      "url": "https://swissmakers.ch/en/shell-history-atuin/"
    },
    {
      "by": "blueSky1989",
      "descendants": 239,
      "id": 50913048,
      "kids": [
        50913590,
        50913494,
        50913362,
        50913885,
        50913482,
        50914037,
        50913480,
        50914046,
        50913709,
        50913340,
        50913940,
        50914043,
        50913757,
        50913602,
        50913679,
        50913654,
        50913528,
        50913435,
        50913677,
        50914025,
        50915086,
        50913404,
        50914548,
        50913942,
        50913516,
        50913558,
        50913573,
        50913859,
        50914267,
        50913702,
        50913712,
        50913932,
        50913902,
        50914002,
        50913576,
        50914352,
        50913996,
        50913964,
        50913644,
        50913551,
        50915197,
        50913731,
        50915200,
        50914777,
        50913179,
        50913968,
        50913518,
        50913439
      ],
      "score": 628,
      "text": "<a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261216004833&#x2F;https:&#x2F;&#x2F;openintelligence.foundation&#x2F;protect-open-models&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261216004833&#x2F;https:&#x2F;&#x2F;openintel...</a>",
      "time": 1797381417,
      "title": "We call upon Congress to protect open source and open-weight A.I.",
      "type": "story",
      "url": "https://openintelligence.foundation/protect-open-models/"
    },
    {
      "by": "vedanshbhartia",
      "descendants": 9,
      "id": 50914594,
      "kids": [
        50915327,
        50915371,
        50914805
      ],
      "score": 25,
      "time": 1797392904,
      "title": "Elliptic Curve Discrete Logarithms in L[1/2] Time",
      "type": "story",
      "url": "https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026"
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
      "by": "zdw",
      "descendants": 93,
      "id": 50912948,
      "kids": [
        50913173,
        50913005,
        50914141,
        50914814,
        50914837,
        50914990,
        50914796,
        50914113,
        50914457,
        50914300,
        50913220,
        50915540,
        50913253,
        50913748,
        50914226,
        50913993,
        50914815,
        50913806,
        50913527,
        50914657
      ],
      "score": 473,
      "time": 1797380819,
      "title": "Rtings discovers TV firmware mentioning their name, used to cheat during testing [video]",
      "type": "story",
      "url": "https://www.youtube.com/watch?v=1Lka-hNXP74"
    },
    {
      "by": "edent",
      "descendants": 1038,
      "id": 50906571,
      "kids": [
        50914256,
        50914819,
        50907894,
        50915334,
        50909450,
        50907035,
        50907277,
        50908322,
        50907267,
        50914438,
        50911338,
        50907026,
        50906895,
        50906722,
        50906931,
        50910241,
        50908313,
        50907636,
        50907926,
        50908128,
        50906808,
        50912618,
        50913765,
        50909597,
        50910493,
        50912018,
        50908682,
        50908551,
        50908782,
        50910851,
        50910741,
        50907074,
        50909874,
        50908154,
        50907581,
        50910518,
        50910337,
        50911774,
        50914671,
        50910985,
        50910428,
        50906834,
        50908604,
        50908064,
        50908587,
        50915650,
        50908557,
        50906930,
        50907051,
        50906886,
        50914477,
        50907172,
        50909883,
        50913096,
        50906811,
        50909239,
        50908876,
        50913871,
        50909688,
        50910124,
        50914035,
        50911159,
        50908712,
        50909527,
        50906822,
        50914654,
        50914092,
        50910576,
        50912529,
        50908570,
        50911793,
        50907368,
        50913169,
        50911196,
        50914725,
        50906756,
        50914121,
        50908120,
        50909039,
        50909107,
        50912927,
        50912756,
        50907480,
        50907173,
        50910233,
        50909599,
        50906924,
        50911195,
        50910872,
        50906830,
        50909159,
        50908881,
        50907821,
        50906843,
        50909097,
        50908844,
        50907453,
        50912225,
        50908263,
        50909310,
        50914020,
        50910710,
        50909349,
        50912147,
        50912061,
        50906970,
        50912790,
        50912643,
        50910463,
        50913105,
        50907831,
        50910065,
        50906796,
        50906945,
        50906761
      ],
      "score": 2005,
      "time": 1797350612,
      "title": "Researcher releases iOS zero-day after no response from Apple",
      "type": "story",
      "url": "https://github.com/lostfnm/hotd0g"
    },
    {
      "by": "notfried",
      "descendants": 69,
      "id": 50914441,
      "kids": [
        50915088,
        50915426,
        50915537,
        50915479,
        50915601,
        50915147,
        50914821,
        50915009,
        50915459,
        50915256,
        50914909,
        50914536
      ],
      "score": 112,
      "time": 1797391599,
      "title": "AI attack tools are making margin calls on tech debt",
      "type": "story",
      "url": "https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/"
    },
    {
      "by": "aghuang",
      "descendants": 283,
      "id": 50909348,
      "kids": [
        50909862,
        50910160,
        50909603,
        50910473,
        50915420,
        50915557,
        50915560,
        50912167,
        50909778,
        50910262,
        50910810,
        50909777,
        50913742,
        50914262,
        50910286,
        50909694,
        50913840,
        50911486,
        50909580,
        50911484,
        50909504,
        50912175,
        50913423,
        50909734,
        50910863,
        50909587,
        50913170,
        50910526,
        50911687,
        50911190,
        50912617,
        50912610,
        50910244,
        50912726,
        50914791,
        50914617,
        50912318,
        50912439,
        50911869,
        50910474,
        50911546,
        50910134,
        50914607,
        50914430,
        50911956,
        50910698,
        50912569,
        50912512,
        50909818,
        50911603,
        50913124,
        50910636,
        50910605,
        50910268,
        50913371,
        50910059,
        50910294,
        50914603,
        50914163,
        50914339,
        50911495,
        50912134,
        50909898,
        50910628,
        50909703,
        50909868
      ],
      "score": 745,
      "time": 1797362076,
      "title": "OpenPilot 1.0",
      "type": "story",
      "url": "https://blog.comma.ai/openpilot1.0/"
    },
    {
      "by": "sklargh",
      "descendants": 103,
      "id": 50910525,
      "kids": [
        50910931,
        50913313,
        50911526,
        50910964,
        50910845,
        50910911,
        50912241,
        50910886,
        50911678,
        50910893,
        50911241,
        50911029,
        50910878,
        50912447,
        50914176,
        50911444,
        50912750,
        50912853,
        50911300,
        50911503,
        50912905,
        50910849,
        50910864
      ],
      "score": 361,
      "time": 1797367724,
      "title": "Privacy and Security Notice: Health100 Personal Health Records Privacy Policy",
      "type": "story",
      "url": "https://www.health100.com/phr_privacy_policy"
    },
    {
      "by": "ravenical",
      "descendants": 96,
      "id": 50911482,
      "kids": [
        50913270,
        50914710,
        50914132,
        50913004,
        50914956,
        50913405,
        50913382,
        50914858,
        50912067,
        50913610,
        50912558,
        50911751,
        50911899,
        50912431,
        50913743,
        50914208,
        50914105,
        50914249,
        50912024,
        50914153,
        50912328,
        50912619,
        50914738,
        50912095,
        50912455,
        50912276,
        50913312
      ],
      "score": 332,
      "text": "<a href=\"https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;evaluations&#x2F;artificial-analysis-decision-index\" rel=\"nofollow\">https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;evaluations&#x2F;artificial-analysi...</a>",
      "time": 1797372440,
      "title": "Gemini Decision 2",
      "type": "story",
      "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/"
    },
    {
      "by": "fzliu",
      "descendants": 36,
      "id": 50913660,
      "kids": [
        50915363,
        50914138,
        50914929,
        50915564,
        50914899,
        50914608,
        50915007,
        50914375,
        50914580,
        50914887,
        50914707,
        50915338,
        50915089,
        50914158,
        50914579,
        50914072,
        50914009,
        50914695,
        50914963,
        50914761,
        50915241,
        50914523
      ],
      "score": 92,
      "time": 1797385332,
      "title": "Way faster lossless compression with LLMs",
      "type": "story",
      "url": "https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/"
    },
    {
      "by": "ankitg12",
      "descendants": 4,
      "id": 50900295,
      "kids": [
        50915605,
        50915370,
        50915610
      ],
      "score": 24,
      "time": 1797302899,
      "title": "The 'magical' Shell history: Atuin",
      "type": "story",
      "url": "https://swissmakers.ch/en/shell-history-atuin/"
    },
    {
      "by": "blueSky1989",
      "descendants": 239,
      "id": 50913048,
      "kids": [
        50913590,
        50913494,
        50913362,
        50913885,
        50913482,
        50914037,
        50913480,
        50914046,
        50913709,
        50913340,
        50913940,
        50914043,
        50913757,
        50913602,
        50913679,
        50913654,
        50913528,
        50913435,
        50913677,
        50914025,
        50915086,
        50913404,
        50914548,
        50913942,
        50913516,
        50913558,
        50913573,
        50913859,
        50914267,
        50913702,
        50913712,
        50913932,
        50913902,
        50914002,
        50913576,
        50914352,
        50913996,
        50913964,
        50913644,
        50913551,
        50915197,
        50913731,
        50915200,
        50914777,
        50913179,
        50913968,
        50913518,
        50913439
      ],
      "score": 628,
      "text": "<a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261216004833&#x2F;https:&#x2F;&#x2F;openintelligence.foundation&#x2F;protect-open-models&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261216004833&#x2F;https:&#x2F;&#x2F;openintel...</a>",
      "time": 1797381417,
      "title": "We call upon Congress to protect open source and open-weight A.I.",
      "type": "story",
      "url": "https://openintelligence.foundation/protect-open-models/"
    },
    {
      "by": "vedanshbhartia",
      "descendants": 9,
      "id": 50914594,
      "kids": [
        50915327,
        50915371,
        50914805
      ],
      "score": 25,
      "time": 1797392904,
      "title": "Elliptic Curve Discrete Logarithms in L[1/2] Time",
      "type": "story",
      "url": "https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026"
    },
    {
      "by": "1sairajbalaji",
      "descendants": 3,
      "id": 50914988,
      "kids": [
        50915551,
        50915072,
        50915554,
        50915512,
        50915376
      ],
      "score": 16,
      "text": "hey everyone, I built this tryin to explore different ways of devices communicating with each other. The webapp uses near ultrasonic waves to carry information between devices, it runs entirely in your browser wiht no extra hardware or installation. Once loaded you can turn off ble, wifi, data etc to test it between your devices for ex your laptop and your phone. It might take a bit extra time since transfer of information is slow. I have gotten a max range of 20 metres outdoors. it is fully open source. <a href=\"https:&#x2F;&#x2F;github.com&#x2F;sparkyniner&#x2F;undertone\" rel=\"nofollow\">https:&#x2F;&#x2F;github.com&#x2F;sparkyniner&#x2F;undertone</a>",
      "time": 1797396223,
      "title": "Show HN: Undertone – Offline encrypted messaging using near-ultrasonic sound",
      "type": "story",
      "url": "https://sparkyniner.github.io/undertone/"
    },
    {
      "by": "canucker2016",
      "descendants": 2,
      "id": 50869955,
      "kids": [
        50870285,
        50870082
      ],
      "score": 16,
      "time": 1797111497,
      "title": "Al Leong, 'Most Killed Man in Hollywood,' Dies at 74",
      "type": "story",
      "url": "https://www.usatoday.com/story/entertainment/movies/2026/12/12/al-leong-lethal-weapon-death/93209494007/"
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
      "title": "MNT Research: AI Policy",
      "url": "https://mntre.com/media/reform_md/2026-12-12-mnt-ai-policy.html",
      "score": 109,
      "comments": 46,
      "tags": [
        "practices"
      ],
      "id": "jtfdpl"
    },
    {
      "title": "NeonTerm - A new terminal emulator for DOS, with support for Unicode",
      "url": "https://luke8086.dev/neonterm/",
      "score": 18,
      "comments": 10,
      "tags": [
        "retrocomputing",
        "unix"
      ],
      "id": "palqwk"
    },
    {
      "title": "The Apparent End Of The Road For Oracle VirtualBox",
      "url": "https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End",
      "score": 108,
      "comments": 38,
      "tags": [
        "virtualization"
      ],
      "id": "wmzyo6"
    },
    {
      "title": "Go Contributions in the LLM Era",
      "url": "https://go.dev/blog/llm-era",
      "score": 120,
      "comments": 33,
      "tags": [
        "go"
      ],
      "id": "3dxee8"
    },
    {
      "title": "building a query system",
      "url": "https://bal-e.org/speed/krabby/2026/building-a-query-system/",
      "score": 24,
      "comments": 1,
      "tags": [
        "compilers",
        "rust"
      ],
      "id": "yoxodf"
    },
    {
      "title": "FreeBSD 15.2",
      "url": "https://www.freebsd.org/releases/15.2R/relnotes/",
      "score": 34,
      "comments": 1,
      "tags": [
        "freebsd",
        "release"
      ],
      "id": "1djqez"
    },
    {
      "title": "I Already Had OpenSSH",
      "url": "https://it-notes.dragas.net/2026/12/14/i-already-had-openssh/",
      "score": 38,
      "comments": 6,
      "tags": [
        "devops"
      ],
      "id": "ag8brs"
    },
    {
      "title": "Has TV firmware been optimised to illegitimately pass reviewer tests?",
      "url": "https://www.youtube.com/watch?v=1Lka-hNXP74",
      "score": 25,
      "comments": 6,
      "tags": [
        "reversing",
        "video"
      ],
      "id": "wagqkp"
    },
    {
      "title": "Open Source, Inc: The World's Largest Company Doesn't Even Exist",
      "url": "https://maevyn.codes/open-source-inc",
      "score": 5,
      "comments": 0,
      "tags": [
        "finance",
        "philosophy"
      ],
      "id": "l8tuyr"
    },
    {
      "title": "T+973 by p01",
      "url": "http://www.p01.org/T%2B973/",
      "score": 13,
      "comments": 1,
      "tags": [
        "graphics",
        "javascript",
        "web"
      ],
      "id": "dm2el7"
    }
  ]
}
```

