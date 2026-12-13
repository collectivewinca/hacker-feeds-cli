# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-13 06:29:21 UTC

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
      "reactions": 49,
      "comments": 13,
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
      "title": "DuckDB, Meet Amazon Athena",
      "description": "\"The query you run locally today is the one your agent runs at scale tomorrow.\"   TL;DR: Amazon...",
      "url": "https://dev.to/aws/duckdb-meet-amazon-athena-2lj4",
      "tags": "data, duckdb, aws, athena",
      "reactions": 12,
      "comments": 0,
      "reading_time": 8,
      "author": "rowlandev"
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
      "title": "Which Parts of a WebMCP Tool Schema Reach Gemini?",
      "description": "My WebMCP tool declared that a route could be a string or a number. In the object prepared for one...",
      "url": "https://dev.to/gde/which-parts-of-a-webmcp-tool-schema-reach-gemini-3j8i",
      "tags": "webdev, ai, typescript, testing",
      "reactions": 22,
      "comments": 9,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Muse as Brain: Thin-Brain + Home-Hands Architecture and Token Economics",
      "description": "Subtitle: Why keeping your cloud AI assistant thin—and offloading execution to isolated workstation...",
      "url": "https://dev.to/gde/muse-as-brain-thin-brain-home-hands-architecture-and-token-economics-l2e",
      "tags": "ai, agents, google, programming",
      "reactions": 16,
      "comments": 5,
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
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 134,
      "comments": 88,
      "reading_time": 1,
      "author": "jess"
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
      "forks": 2766,
      "added_stars": 2655,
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
      "forks": 7525,
      "added_stars": 5224,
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
      "forks": 3267,
      "added_stars": 1509,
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
      "author": "coreyhaines31",
      "repo": "marketingskills",
      "avatar": "https://github.com/coreyhaines31.png",
      "repo_link": "https://github.com/coreyhaines31/marketingskills",
      "desc": "Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9838,
      "added_stars": 1454,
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
      "author": "prettier",
      "repo": "prettier",
      "avatar": "https://github.com/prettier.png",
      "repo_link": "https://github.com/prettier/prettier",
      "desc": "Prettier is an opinionated code formatter.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5084,
      "added_stars": 354,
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
      "forks": 3725,
      "added_stars": 627,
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
      "author": "affaan-m",
      "repo": "ECC",
      "avatar": "https://github.com/affaan-m.png",
      "repo_link": "https://github.com/affaan-m/ECC",
      "desc": "The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 47119,
      "added_stars": 5033,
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
      "author": "projectdiscovery",
      "repo": "nuclei-templates",
      "avatar": "https://github.com/projectdiscovery.png",
      "repo_link": "https://github.com/projectdiscovery/nuclei-templates",
      "desc": "Community curated list of templates for the nuclei engine to find security vulnerabilities.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3839,
      "added_stars": 65,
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
      "author": "is-a-dev",
      "repo": "register",
      "avatar": "https://github.com/is-a-dev.png",
      "repo_link": "https://github.com/is-a-dev/register",
      "desc": "Grab your own sweet-looking '.is-a.dev' subdomain.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 38227,
      "added_stars": 145,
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
      "author": "guoyue2010",
      "repo": "lxmusic-",
      "avatar": "https://github.com/guoyue2010.png",
      "repo_link": "https://github.com/guoyue2010/lxmusic-",
      "desc": "lxmusic(洛雪音乐)全网最新最全音源",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 369,
      "added_stars": 190,
      "builtBy": [
        {
          "username": "guoyue2010",
          "href": "https://github.com/guoyue2010",
          "avatar": "https://avatars.githubusercontent.com/u/177814058"
        },
        {
          "username": "Macrohard0001",
          "href": "https://github.com/Macrohard0001",
          "avatar": "https://avatars.githubusercontent.com/u/216808867"
        },
        {
          "username": "Miao-moe",
          "href": "https://github.com/Miao-moe",
          "avatar": "https://avatars.githubusercontent.com/u/108458240"
        },
        {
          "username": "Matthew-Harris-36",
          "href": "https://github.com/Matthew-Harris-36",
          "avatar": "https://avatars.githubusercontent.com/u/62049321"
        },
        {
          "username": "amd3600",
          "href": "https://github.com/amd3600",
          "avatar": "https://avatars.githubusercontent.com/u/307140120"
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
      "title": "I built a tool that reads Arabic freelance contracts, and the hard part was not the model",
      "description": "I don't have paid clients yet. I'm an AI engineer in Egypt, early in my career, and most work I see...",
      "url": "https://dev.to/ahmed_talaat/i-built-a-tool-that-reads-arabic-freelance-contracts-and-the-hard-part-was-not-the-model-34of",
      "tags": "ai, machinelearning, nlp, arabic",
      "reactions": 5,
      "comments": 38,
      "reading_time": 5,
      "author": "ahmed_talaat"
    },
    {
      "title": "NeurIPS 2026: 10 Papers Worth Your Time (and What the Conference Was Really About)",
      "description": "NeurIPS turned 40 this year, and it celebrated by getting bigger than ever. The 2026 edition ran...",
      "url": "https://dev.to/amananandrai/neurips-2026-10-papers-worth-your-time-and-what-the-conference-was-really-about-3mmk",
      "tags": "ai, machinelearning, deeplearning, research",
      "reactions": 16,
      "comments": 1,
      "reading_time": 13,
      "author": "amananandrai"
    },
    {
      "title": "More Tests, Less Confidence: Unit Testing in the AI Age",
      "description": "Recently, I've seen a few posts about unit testing in the AI age, and I've also spoken with several...",
      "url": "https://dev.to/gramli/more-tests-less-confidence-unit-testing-in-the-ai-age-40gp",
      "tags": "ai, testing, programming, discuss",
      "reactions": 110,
      "comments": 107,
      "reading_time": 8,
      "author": "gramli"
    },
    {
      "title": "Your refusal counter is right, and still lying to you",
      "description": "A guardrail that stops the wrong action and records it wrongly is worse than no guardrail, because...",
      "url": "https://dev.to/galagent/your-refusal-counter-is-right-and-still-lying-to-you-jk2",
      "tags": "testing, observability, ai, devops",
      "reactions": 2,
      "comments": 36,
      "reading_time": 4,
      "author": "galagent"
    },
    {
      "title": "Claude Code Auto Mode: why .claudeignore fails and how to lock it",
      "description": "What the viral Kindle DRM terminal screenshot actually shows, why Claude Code auto mode reads outside your repo, why .claudeignore has no effect, and the fix.",
      "url": "https://dev.to/axrisi/claude-code-auto-mode-why-claudeignore-fails-and-how-to-lock-it-2fl0",
      "tags": "ai, security, programming, devops",
      "reactions": 0,
      "comments": 1,
      "reading_time": 7,
      "author": "axrisi"
    },
    {
      "title": "My Guard Flagged 52 of 72 Honest Requests. It Didn't Know Who Was Asking",
      "description": "This is a submission for the Sentry Agent Tracing Challenge   TL;DR: I built a four-agent assistant...",
      "url": "https://dev.to/p0rt/my-guard-flagged-52-of-72-honest-requests-it-didnt-know-who-was-asking-1pmj",
      "tags": "devchallenge, sentrychallenge, ai, agents",
      "reactions": 3,
      "comments": 1,
      "reading_time": 20,
      "author": "p0rt"
    },
    {
      "title": "Before you trust an MCP server, run its tools on nothing",
      "description": "An MCP server is a witness. It tells your agent what happened, what exists, what a build did. You...",
      "url": "https://dev.to/galagent/before-you-trust-an-mcp-server-run-its-tools-on-nothing-3298",
      "tags": "mcp, ai, testing, agents",
      "reactions": 0,
      "comments": 20,
      "reading_time": 4,
      "author": "galagent"
    },
    {
      "title": "Day 2 of sharing projects I've made: I put an interview guide teleprompter in my MacBook's notch, say hello to \"Peeka\" 🦋",
      "description": "Day 2 of sharing projects I've made. Day 1 was PingBot, every AI account I own behind one door. Today...",
      "url": "https://dev.to/darshsoni/day-2-of-sharing-projects-ive-made-i-put-an-interview-guide-teleprompter-in-my-macbooks-notch-5009",
      "tags": "ai, buildinpublic, showdev, tools",
      "reactions": 7,
      "comments": 3,
      "reading_time": 6,
      "author": "darshsoni"
    },
    {
      "title": "Why my QA agent says INVALID when the tests pass, and what it caught",
      "description": "How the qa agent checks both the code and the tests, returns one of three verdicts, and why a one-line rule replaced its Sonnet reviewer.",
      "url": "https://dev.to/shubham399/why-my-qa-agent-says-invalid-when-the-tests-pass-and-what-it-caught-2p3f",
      "tags": "ai, testing, programming, automation",
      "reactions": 7,
      "comments": 1,
      "reading_time": 8,
      "author": "shubham399"
    },
    {
      "title": "The Null Test: before you trust a validator, run it on nothing",
      "description": "My last post was about a refusal counter that was arithmetically right and still lying, because its...",
      "url": "https://dev.to/galagent/the-null-test-before-you-trust-a-validator-run-it-on-nothing-5h0k",
      "tags": "testing, ai, observability, architecture",
      "reactions": 0,
      "comments": 14,
      "reading_time": 5,
      "author": "galagent"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "momentmaker",
      "descendants": 208,
      "id": 50870018,
      "kids": [
        50870483,
        50870424,
        50870890,
        50871022,
        50873208,
        50870480,
        50872974,
        50870660,
        50872498,
        50870775,
        50872176,
        50870489,
        50870475,
        50871001,
        50871233,
        50870723,
        50870894,
        50872543,
        50870983,
        50873094,
        50871477,
        50870940,
        50870446,
        50870720,
        50870523,
        50872429,
        50871762,
        50871843,
        50870401,
        50871840,
        50872171,
        50870651,
        50870468,
        50870148,
        50870566,
        50872648,
        50871529,
        50871749,
        50870939,
        50871119,
        50870351
      ],
      "score": 454,
      "time": 1797111888,
      "title": "I found re-used images in Alzheimer's papers",
      "type": "story",
      "url": "https://science.caseyhandmer.com/alzheimers/"
    },
    {
      "by": "pelican0",
      "descendants": 161,
      "id": 50870672,
      "kids": [
        50871644,
        50871476,
        50872496,
        50871771,
        50872292,
        50871859,
        50871606,
        50870673,
        50871596,
        50872642,
        50871262,
        50872054,
        50871544,
        50871697,
        50871999,
        50871215,
        50871460,
        50871376,
        50871243,
        50871362,
        50871253
      ],
      "score": 300,
      "time": 1797115726,
      "title": "OpenAI's proof of the Extended Riemann Hypothesis passes lean checks",
      "type": "story",
      "url": "https://math.mit.edu/~drew/erh/"
    },
    {
      "by": "rurban",
      "descendants": 4,
      "id": 50873078,
      "kids": [
        50873104
      ],
      "score": 21,
      "time": 1797139307,
      "title": "Memory safe C and C++, checked at compile time",
      "type": "story",
      "url": "https://safe-c-project.github.io/"
    },
    {
      "by": "asdfologist",
      "descendants": 496,
      "id": 50867875,
      "kids": [
        50868282,
        50870144,
        50867947,
        50867981,
        50869271,
        50867986,
        50868654,
        50868742,
        50870585,
        50869082,
        50868112,
        50867964,
        50869332,
        50870323,
        50868166,
        50868227,
        50868004,
        50868001,
        50868509,
        50867956,
        50869592,
        50867963,
        50869031,
        50871355,
        50867942,
        50868377,
        50868450,
        50868240,
        50870595,
        50870550,
        50871884,
        50868478,
        50871057,
        50868192,
        50868595,
        50868495,
        50868953,
        50869553,
        50868196,
        50868686,
        50868861,
        50868092,
        50869108,
        50868394,
        50868238,
        50868093,
        50868100
      ],
      "score": 531,
      "time": 1797099074,
      "title": "The abc conjecture [pdf]",
      "type": "story",
      "url": "https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf"
    },
    {
      "by": "flotwig",
      "descendants": 2,
      "id": 50872883,
      "kids": [
        50873111,
        50873060,
        50873090
      ],
      "score": 31,
      "time": 1797136495,
      "title": "Extracting Smart Home Device Firmware with Electromagnetic Fault Injection",
      "type": "story",
      "url": "https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md"
    },
    {
      "by": "gmays",
      "descendants": 8,
      "id": 50871717,
      "kids": [
        50873018,
        50872242,
        50872869
      ],
      "score": 61,
      "time": 1797123809,
      "title": "S-Transistors Reports 99.86% Pilot-Line Wafer Yield for Graphene Transistors",
      "type": "story",
      "url": "https://quantumcomputingreport.com/s-transistors-reports-99-86-pilot-line-wafer-yield-for-graphene-based-superconducting-transistors/"
    },
    {
      "by": "sandromaglione",
      "descendants": 41,
      "id": 50871407,
      "kids": [
        50871783,
        50871959,
        50873324,
        50872663,
        50871756,
        50872285,
        50873158,
        50872230,
        50872371,
        50872988,
        50872119,
        50873266,
        50872527,
        50872513,
        50873066,
        50872471,
        50872686,
        50872007,
        50872423,
        50871994,
        50872093
      ],
      "score": 136,
      "time": 1797121300,
      "title": "Installing PWA just became way easier",
      "type": "story",
      "url": "https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/"
    },
    {
      "by": "CircuitSeuss",
      "descendants": 8,
      "id": 50872367,
      "kids": [
        50873052,
        50873183,
        50873135,
        50873190
      ],
      "score": 35,
      "time": 1797130303,
      "title": "Where does P-256 live in a passport?",
      "type": "story",
      "url": "https://unmitigatedrisk.com/2026/12/where-does-p-256-live-in-a-passport/"
    },
    {
      "by": "cainxinth",
      "descendants": 78,
      "id": 50869171,
      "kids": [
        50870106,
        50873338,
        50871067,
        50870372,
        50872084,
        50873223,
        50872912,
        50871374,
        50871159,
        50871514,
        50872192,
        50871289,
        50871811,
        50873016,
        50873059,
        50870764,
        50870518,
        50870891,
        50873233,
        50871445,
        50870694,
        50870212,
        50872482,
        50870866,
        50873315,
        50870783,
        50871080,
        50870642,
        50870622,
        50870547,
        50871116,
        50870930,
        50871321,
        50870319,
        50871347,
        50871304
      ],
      "score": 225,
      "time": 1797106767,
      "title": "Cat Petting Simulator",
      "type": "story",
      "url": "https://pet-the-cat.pages.dev/"
    },
    {
      "by": "coconutrandom",
      "descendants": 62,
      "id": 50867196,
      "kids": [
        50867841,
        50870023,
        50869839,
        50867754,
        50870251,
        50867987,
        50867914,
        50868454,
        50869930,
        50869833,
        50867932,
        50868837,
        50870116,
        50869300,
        50870990,
        50868199,
        50869877,
        50869696,
        50869585,
        50869145,
        50869141,
        50870900,
        50868002,
        50867917
      ],
      "score": 319,
      "time": 1797094970,
      "title": "TableTop-Beamer: Atmospheric projection mapping for tabletop board games",
      "type": "story",
      "url": "https://github.com/McFredward/TableTop-Beamer"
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
      "by": "momentmaker",
      "descendants": 208,
      "id": 50870018,
      "kids": [
        50870483,
        50870424,
        50870890,
        50871022,
        50873208,
        50870480,
        50872974,
        50870660,
        50872498,
        50870775,
        50872176,
        50870489,
        50870475,
        50871001,
        50871233,
        50870723,
        50870894,
        50872543,
        50870983,
        50873094,
        50871477,
        50870940,
        50870446,
        50870720,
        50870523,
        50872429,
        50871762,
        50871843,
        50870401,
        50871840,
        50872171,
        50870651,
        50870468,
        50870148,
        50870566,
        50872648,
        50871529,
        50871749,
        50870939,
        50871119,
        50870351
      ],
      "score": 454,
      "time": 1797111888,
      "title": "I found re-used images in Alzheimer's papers",
      "type": "story",
      "url": "https://science.caseyhandmer.com/alzheimers/"
    },
    {
      "by": "pelican0",
      "descendants": 161,
      "id": 50870672,
      "kids": [
        50871644,
        50871476,
        50872496,
        50871771,
        50872292,
        50871859,
        50871606,
        50870673,
        50871596,
        50872642,
        50871262,
        50872054,
        50871544,
        50871697,
        50871999,
        50871215,
        50871460,
        50871376,
        50871243,
        50871362,
        50871253
      ],
      "score": 300,
      "time": 1797115726,
      "title": "OpenAI's proof of the Extended Riemann Hypothesis passes lean checks",
      "type": "story",
      "url": "https://math.mit.edu/~drew/erh/"
    },
    {
      "by": "rurban",
      "descendants": 4,
      "id": 50873078,
      "kids": [
        50873104
      ],
      "score": 22,
      "time": 1797139307,
      "title": "Memory safe C and C++, checked at compile time",
      "type": "story",
      "url": "https://safe-c-project.github.io/"
    },
    {
      "by": "asdfologist",
      "descendants": 496,
      "id": 50867875,
      "kids": [
        50868282,
        50870144,
        50867947,
        50867981,
        50869271,
        50867986,
        50868654,
        50868742,
        50870585,
        50869082,
        50868112,
        50867964,
        50869332,
        50870323,
        50868166,
        50868227,
        50868004,
        50868001,
        50868509,
        50867956,
        50869592,
        50867963,
        50869031,
        50871355,
        50867942,
        50868377,
        50868450,
        50868240,
        50870595,
        50870550,
        50871884,
        50868478,
        50871057,
        50868192,
        50868595,
        50868495,
        50868953,
        50869553,
        50868196,
        50868686,
        50868861,
        50868092,
        50869108,
        50868394,
        50868238,
        50868093,
        50868100
      ],
      "score": 531,
      "time": 1797099074,
      "title": "The abc conjecture [pdf]",
      "type": "story",
      "url": "https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf"
    },
    {
      "by": "flotwig",
      "descendants": 2,
      "id": 50872883,
      "kids": [
        50873111,
        50873060,
        50873090
      ],
      "score": 31,
      "time": 1797136495,
      "title": "Extracting Smart Home Device Firmware with Electromagnetic Fault Injection",
      "type": "story",
      "url": "https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md"
    },
    {
      "by": "gmays",
      "descendants": 8,
      "id": 50871717,
      "kids": [
        50873018,
        50872242,
        50872869
      ],
      "score": 61,
      "time": 1797123809,
      "title": "S-Transistors Reports 99.86% Pilot-Line Wafer Yield for Graphene Transistors",
      "type": "story",
      "url": "https://quantumcomputingreport.com/s-transistors-reports-99-86-pilot-line-wafer-yield-for-graphene-based-superconducting-transistors/"
    },
    {
      "by": "sandromaglione",
      "descendants": 41,
      "id": 50871407,
      "kids": [
        50871783,
        50871959,
        50873324,
        50872663,
        50871756,
        50872285,
        50873158,
        50872230,
        50872371,
        50872988,
        50872119,
        50873266,
        50872527,
        50872513,
        50873066,
        50872471,
        50872686,
        50872007,
        50872423,
        50871994,
        50872093
      ],
      "score": 136,
      "time": 1797121300,
      "title": "Installing PWA just became way easier",
      "type": "story",
      "url": "https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/"
    },
    {
      "by": "CircuitSeuss",
      "descendants": 8,
      "id": 50872367,
      "kids": [
        50873052,
        50873183,
        50873135,
        50873190
      ],
      "score": 35,
      "time": 1797130303,
      "title": "Where does P-256 live in a passport?",
      "type": "story",
      "url": "https://unmitigatedrisk.com/2026/12/where-does-p-256-live-in-a-passport/"
    },
    {
      "by": "cainxinth",
      "descendants": 78,
      "id": 50869171,
      "kids": [
        50870106,
        50873338,
        50871067,
        50870372,
        50872084,
        50873223,
        50872912,
        50871374,
        50871159,
        50871514,
        50872192,
        50871289,
        50871811,
        50873016,
        50873059,
        50870764,
        50870518,
        50870891,
        50873233,
        50871445,
        50870694,
        50870212,
        50872482,
        50870866,
        50873315,
        50870783,
        50871080,
        50870642,
        50870622,
        50870547,
        50871116,
        50870930,
        50871321,
        50870319,
        50871347,
        50871304
      ],
      "score": 225,
      "time": 1797106767,
      "title": "Cat Petting Simulator",
      "type": "story",
      "url": "https://pet-the-cat.pages.dev/"
    },
    {
      "by": "coconutrandom",
      "descendants": 62,
      "id": 50867196,
      "kids": [
        50867841,
        50870023,
        50869839,
        50867754,
        50870251,
        50867987,
        50867914,
        50868454,
        50869930,
        50869833,
        50867932,
        50868837,
        50870116,
        50869300,
        50870990,
        50868199,
        50869877,
        50869696,
        50869585,
        50869145,
        50869141,
        50870900,
        50868002,
        50867917
      ],
      "score": 319,
      "time": 1797094970,
      "title": "TableTop-Beamer: Atmospheric projection mapping for tabletop board games",
      "type": "story",
      "url": "https://github.com/McFredward/TableTop-Beamer"
    },
    {
      "by": "JojoFatsani",
      "descendants": 3,
      "id": 50872481,
      "kids": [
        50873126,
        50873030,
        50873150
      ],
      "score": 23,
      "time": 1797131506,
      "title": "SSH-only operating system for the Macintosh SE",
      "type": "story",
      "url": "https://tinkerdifferent.com/threads/i-wrote-an-ssh-only-operating-system-for-the-macintosh-se-no-mac-os-underneath.5766/"
    },
    {
      "by": "colinprince",
      "descendants": 7,
      "id": 50872467,
      "kids": [
        50872998,
        50873279,
        50873101,
        50873263,
        50872840
      ],
      "score": 23,
      "time": 1797131349,
      "title": "Unblockable Communication with Gravity [pdf]",
      "type": "story",
      "url": "https://arxiv.org/abs/2511.16710"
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
      "title": "We can do better than realloc",
      "url": "https://belkadan.com/blog/2026/12/realloc/",
      "score": 20,
      "comments": 3,
      "tags": [
        "rust"
      ],
      "id": "6cvngk"
    },
    {
      "title": "Skyrocketing hardware costs: What this means for the Wikimedia communities in 2027 and beyond",
      "url": "https://diff.wikimedia.org/2026/12/11/skyrocketing-hardware-costs-what-this-means-for-the-wikimedia-communities-in-2027-and-beyond/",
      "score": 36,
      "comments": 20,
      "tags": [
        "hardware",
        "web"
      ],
      "id": "z9qzw8"
    },
    {
      "title": "JXL Art Gallery – JPEG XL",
      "url": "https://jpegxl.info/art/",
      "score": 20,
      "comments": 0,
      "tags": [
        "art"
      ],
      "id": "sc7ltz"
    },
    {
      "title": "Miser: an economical Common Lisp",
      "url": "https://www.stylewarning.com/posts/miser/",
      "score": 22,
      "comments": 4,
      "tags": [
        "lisp"
      ],
      "id": "ya5mq2"
    },
    {
      "title": "jank is being renamed to ClojureNative",
      "url": "https://jank-lang.org/blog/2026-12-11-clojurenative/",
      "score": 138,
      "comments": 19,
      "tags": [
        "c++",
        "clojure",
        "compilers",
        "lisp",
        "plt"
      ],
      "id": "dghvwf"
    },
    {
      "title": "Hundreds of papers report randomly generated numbers as data",
      "url": "https://blacklight.science/posts/papers-report-rng-data",
      "score": 122,
      "comments": 13,
      "tags": [
        "science"
      ],
      "id": "jcvm3y"
    },
    {
      "title": "EmacsConf 2026",
      "url": "https://www.emacsconf.org/2026/",
      "score": 21,
      "comments": 0,
      "tags": [
        "emacs",
        "event"
      ],
      "id": "ocmtxq"
    },
    {
      "title": "An offline computer fed through a webcam data diode",
      "url": "https://dataswamp.org/~solene/2026-12-09-offline-computer-data-diode.html",
      "score": 16,
      "comments": 3,
      "tags": [
        "networking"
      ],
      "id": "3uabp6"
    },
    {
      "title": "Advent of NT 4",
      "url": "https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html",
      "score": 9,
      "comments": 1,
      "tags": [
        "programming"
      ],
      "id": "rqretg"
    },
    {
      "title": "Common Lisp data structures",
      "url": "https://scotto.me/blog/2026-12-12-common-lisp-data-structures-v2/",
      "score": 11,
      "comments": 0,
      "tags": [
        "lisp"
      ],
      "id": "3pawso"
    }
  ]
}
```

