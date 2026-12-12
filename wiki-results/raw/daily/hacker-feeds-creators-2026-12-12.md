# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-12 06:29:13 UTC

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
      "title": "You don't have to want to be a developer to build something anymore 🛠️",
      "description": "Hi friends!   A few weeks ago, I shared that the podcast I learned to code with is back. That I used...",
      "url": "https://dev.to/codenewbie/you-dont-have-to-want-to-be-a-developer-to-build-something-anymore-10ac",
      "tags": "vibecoding, ai, discuss, beginners",
      "reactions": 46,
      "comments": 11,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Congrats to the Presage SmartSpectra SDK Challenge Winners!",
      "description": "We are excited to announce the winners of the Presage SmartSpectra SDK Challenge!  We asked you to...",
      "url": "https://dev.to/devteam/congrats-to-the-presage-smartspectra-sdk-challenge-winners-563b",
      "tags": "presagechallenge, devchallenge, ai",
      "reactions": 58,
      "comments": 11,
      "reading_time": 5,
      "author": "heyitsjem"
    },
    {
      "title": "Gemma 4 E2B on an Intel Iris Xe Laptop at Every Power Profile",
      "description": "Gemma 4 E2B on the Iris Xe GPU and the CPU of a Core i7-1360P laptop, through llama.cpp, under the low-power, balanced and performance platform profiles, three passes each. The GPU reads prompts of 64 tokens or more 1.81x to 4.01x faster than the CPU; the two generate level at balanced and performance; at low-power the GPU's speed follows the clock it holds.",
      "url": "https://dev.to/gde/gemma-4-e2b-on-an-intel-iris-xe-laptop-at-every-power-profile-1lo2",
      "tags": "gemma, intel, vulkan, llm",
      "reactions": 11,
      "comments": 2,
      "reading_time": 13,
      "author": "xbill"
    },
    {
      "title": "Prompt Pad: Build an AI Tricorder with Gemma on the Arduino UNO Q",
      "description": "In our first long-form episode of Prompt Pad, @rosendo_pili turns the UNO Q into a tricorder. It runs...",
      "url": "https://blog.mlh.com/prompt-pad-build-an-ai-tricorder-with-gemma-on-the-arduino-uno-q-20md",
      "tags": "arduino, ai, gemma, opensource",
      "reactions": 5,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 250,
      "comments": 120,
      "reading_time": 8,
      "author": "hemapriya_kanagala"
    },
    {
      "title": "Which Parts of a WebMCP Tool Schema Reach Gemini?",
      "description": "My WebMCP tool declared that a route could be a string or a number. In the object prepared for one...",
      "url": "https://dev.to/gde/which-parts-of-a-webmcp-tool-schema-reach-gemini-3j8i",
      "tags": "webdev, ai, typescript, testing",
      "reactions": 15,
      "comments": 6,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Muse as Brain: Thin-Brain + Home-Hands Architecture and Token Economics",
      "description": "Subtitle: Why keeping your cloud AI assistant thin—and offloading execution to isolated workstation...",
      "url": "https://dev.to/gde/muse-as-brain-thin-brain-home-hands-architecture-and-token-economics-l2e",
      "tags": "ai, agents, google, programming",
      "reactions": 11,
      "comments": 5,
      "reading_time": 6,
      "author": "jimmyliao"
    },
    {
      "title": "Developer tool discovery is happening inside the agent",
      "description": "How is agentic coding changing how developers discover tools?",
      "url": "https://blog.mlh.com/developer-tool-discovery-is-happening-inside-the-agent-1p73",
      "tags": "devrel, ai, marketing",
      "reactions": 36,
      "comments": 2,
      "reading_time": 3,
      "author": "matthewrevell"
    },
    {
      "title": "What was your win this week??",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-l95",
      "tags": "weeklyretro",
      "reactions": 61,
      "comments": 54,
      "reading_time": 1,
      "author": "jess"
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
      "author": "jackwener",
      "repo": "OpenCLI",
      "avatar": "https://github.com/jackwener.png",
      "repo_link": "https://github.com/jackwener/OpenCLI",
      "desc": "Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3331,
      "added_stars": 1558,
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
      "author": "mksglu",
      "repo": "context-mode",
      "avatar": "https://github.com/mksglu.png",
      "repo_link": "https://github.com/mksglu/context-mode",
      "desc": "Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2503,
      "added_stars": 1630,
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
      "forks": 7482,
      "added_stars": 4660,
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
      "author": "prettier",
      "repo": "prettier",
      "avatar": "https://github.com/prettier.png",
      "repo_link": "https://github.com/prettier/prettier",
      "desc": "Prettier is an opinionated code formatter.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5114,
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
      "author": "affaan-m",
      "repo": "ECC",
      "avatar": "https://github.com/affaan-m.png",
      "repo_link": "https://github.com/affaan-m/ECC",
      "desc": "The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 47046,
      "added_stars": 5131,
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
      "forks": 9806,
      "added_stars": 1518,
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
      "author": "serhii-londar",
      "repo": "open-source-mac-os-apps",
      "avatar": "https://github.com/serhii-londar.png",
      "repo_link": "https://github.com/serhii-londar/open-source-mac-os-apps",
      "desc": "🚀 Awesome list of open source applications for macOS. https://serhii-londar.github.io/open-source-mac-os-apps https://t.me/s/opensourcemacosapps",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3707,
      "added_stars": 607,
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
      "author": "eslint",
      "repo": "eslint",
      "avatar": "https://github.com/eslint.png",
      "repo_link": "https://github.com/eslint/eslint",
      "desc": "Find and fix problems in your JavaScript code.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5220,
      "added_stars": 65,
      "builtBy": [
        {
          "username": "nzakas",
          "href": "https://github.com/nzakas",
          "avatar": "https://avatars.githubusercontent.com/u/38546"
        },
        {
          "username": "mdjermanovic",
          "href": "https://github.com/mdjermanovic",
          "avatar": "https://avatars.githubusercontent.com/u/44349756"
        },
        {
          "username": "ilyavolodin",
          "href": "https://github.com/ilyavolodin",
          "avatar": "https://avatars.githubusercontent.com/u/1380062"
        },
        {
          "username": "not-an-aardvark",
          "href": "https://github.com/not-an-aardvark",
          "avatar": "https://avatars.githubusercontent.com/u/11638619"
        },
        {
          "username": "mysticatea",
          "href": "https://github.com/mysticatea",
          "avatar": "https://avatars.githubusercontent.com/u/1937871"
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
      "forks": 11980,
      "added_stars": 39,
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
      "author": "projectdiscovery",
      "repo": "nuclei-templates",
      "avatar": "https://github.com/projectdiscovery.png",
      "repo_link": "https://github.com/projectdiscovery/nuclei-templates",
      "desc": "Community curated list of templates for the nuclei engine to find security vulnerabilities.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3832,
      "added_stars": 62,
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
- Fetching feeds...
{
  "source": "devto",
  "tag": "ai",
  "sort": "top",
  "items": [
    {
      "title": "More Tests, Less Confidence: Unit Testing in the AI Age",
      "description": "Recently, I've seen a few posts about unit testing in the AI age, and I've also spoken with several...",
      "url": "https://dev.to/gramli/more-tests-less-confidence-unit-testing-in-the-ai-age-40gp",
      "tags": "ai, testing, programming, discuss",
      "reactions": 97,
      "comments": 100,
      "reading_time": 8,
      "author": "gramli"
    },
    {
      "title": "You don't have to want to be a developer to build something anymore 🛠️",
      "description": "Hi friends!   A few weeks ago, I shared that the podcast I learned to code with is back. That I used...",
      "url": "https://dev.to/codenewbie/you-dont-have-to-want-to-be-a-developer-to-build-something-anymore-10ac",
      "tags": "vibecoding, ai, discuss, beginners",
      "reactions": 46,
      "comments": 11,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Be Honest: How Much of Your Code Did AI Write in 2026? (I Asked a Room Full of Developers First)",
      "description": "Last week I went to a tech meetup in London. You know the type. Free pizza, lanyards, a talk you half...",
      "url": "https://dev.to/maame-codes/be-honest-how-much-of-your-code-did-ai-write-in-2026-i-asked-a-room-full-of-developers-first-58n1",
      "tags": "discuss, ai, career, watercooler",
      "reactions": 169,
      "comments": 242,
      "reading_time": 3,
      "author": "maame-codes"
    },
    {
      "title": "The Main Challenges in Evaluating AI Agent Performance",
      "description": "The Main Challenges in Evaluating AI Agent Performance   A benchmark score is not a...",
      "url": "https://dev.to/kami_butt_69b922ade8de012/the-main-challenges-in-evaluating-ai-agent-performance-4c4e",
      "tags": "ai, agents, machinelearning, tutorial",
      "reactions": 1,
      "comments": 28,
      "reading_time": 3,
      "author": "kami_butt_69b922ade8de012"
    },
    {
      "title": "Losing a Hackathon Is Cheap: Study the Winners",
      "description": "On December 10, the winners of the Presage SmartSpectra SDK Challenge were announced, and let's just...",
      "url": "https://dev.to/dannwaneri/losing-a-hackathon-is-cheap-study-the-winners-25ig",
      "tags": "hackathon, ai, devjournal, career",
      "reactions": 42,
      "comments": 19,
      "reading_time": 4,
      "author": "dannwaneri"
    },
    {
      "title": "Congrats to the Presage SmartSpectra SDK Challenge Winners!",
      "description": "We are excited to announce the winners of the Presage SmartSpectra SDK Challenge!  We asked you to...",
      "url": "https://dev.to/devteam/congrats-to-the-presage-smartspectra-sdk-challenge-winners-563b",
      "tags": "presagechallenge, devchallenge, ai",
      "reactions": 58,
      "comments": 11,
      "reading_time": 5,
      "author": "heyitsjem"
    },
    {
      "title": "The 36 Stratagems: Beyond the Final Page",
      "description": "The 36 Stratagems: Beyond the Final Page   An invitation from The Third Cup to readers who...",
      "url": "https://dev.to/thethirdcup/the-36-stratagems-beyond-the-final-page-1cg0",
      "tags": "discuss, programming, ai, writing",
      "reactions": 107,
      "comments": 49,
      "reading_time": 5,
      "author": "xulingfeng"
    },
    {
      "title": "Tracing a Four-Agent ADK Course Creator Across Cloud Run With Sentry",
      "description": "A Google ADK researcher, judge, content builder and orchestrator talk over A2A on Cloud Run. Sentry Agent Tracing shows every model call, token and dollar in one trace, and the traces showed what to fix.",
      "url": "https://dev.to/xbill/tracing-a-four-agent-adk-course-creator-across-cloud-run-with-sentry-k3j",
      "tags": "devchallenge, sentrychallenge, adk, ai",
      "reactions": 2,
      "comments": 0,
      "reading_time": 15,
      "author": "xbill"
    },
    {
      "title": "Prompt Pad: Build an AI Tricorder with Gemma on the Arduino UNO Q",
      "description": "In our first long-form episode of Prompt Pad, @rosendo_pili turns the UNO Q into a tricorder. It runs...",
      "url": "https://blog.mlh.com/prompt-pad-build-an-ai-tricorder-with-gemma-on-the-arduino-uno-q-20md",
      "tags": "arduino, ai, gemma, opensource",
      "reactions": 5,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "Apple's free on-device model as a Strands agent backend: CLI, Python and Rust",
      "description": "macOS 27 ships fm serve, a local server for Apple's on-device model. It speaks the Chat Completions...",
      "url": "https://dev.to/aws-heroes/apples-free-on-device-model-as-a-strands-agent-backend-cli-python-and-rust-19i3",
      "tags": "llm, ai, agents, rust",
      "reactions": 7,
      "comments": 2,
      "reading_time": 7,
      "author": "vivek-aws"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "sfkgtbor",
      "descendants": 731,
      "id": 50857431,
      "kids": [
        50857598,
        50859757,
        50860519,
        50858621,
        50857606,
        50859835,
        50859527,
        50859982,
        50859302,
        50858936,
        50857566,
        50857704,
        50862425,
        50859686,
        50857729,
        50858083,
        50862435,
        50859938,
        50857906,
        50862577,
        50857516,
        50862682,
        50857891,
        50859927,
        50857962,
        50857522,
        50859494,
        50860707,
        50858405,
        50857574,
        50858757,
        50858647,
        50862608,
        50858710,
        50857490,
        50858670,
        50859608,
        50857696,
        50862188,
        50859931,
        50862357,
        50858161,
        50862869,
        50859741,
        50859777,
        50859291,
        50859448,
        50860173,
        50857615,
        50861539,
        50859510,
        50858680,
        50858202,
        50858132,
        50861821,
        50860148,
        50858115,
        50860334,
        50859657,
        50860107,
        50861209,
        50857943,
        50858649,
        50858844,
        50857511,
        50860150,
        50858458,
        50862400,
        50857738,
        50860375,
        50858667,
        50857699,
        50858692,
        50857774,
        50858729,
        50857572,
        50859148,
        50857695,
        50858067,
        50858477,
        50857936,
        50857822,
        50859130,
        50858711,
        50860695,
        50860238,
        50857793,
        50862139,
        50858849,
        50859279,
        50857688,
        50857868,
        50858039,
        50858549,
        50860962,
        50861413,
        50858351,
        50857636,
        50861412,
        50857514,
        50857619,
        50857923,
        50857922,
        50857660,
        50859138,
        50857932,
        50858146,
        50862147,
        50858407,
        50857887,
        50859356,
        50858409,
        50857555,
        50857560,
        50861990,
        50858573,
        50862125,
        50861052,
        50857519,
        50858214,
        50858480,
        50859801,
        50859256,
        50858880,
        50858811,
        50858654,
        50858553,
        50858311,
        50858155,
        50857955,
        50857717,
        50858330,
        50857548,
        50858778,
        50857524,
        50861889,
        50862445,
        50858029,
        50862593,
        50861897,
        50857933,
        50862120,
        50857638,
        50857963,
        50858074,
        50859076,
        50858820,
        50860108,
        50857884,
        50858436,
        50858780,
        50857520,
        50858222
      ],
      "score": 1317,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;ArtificialAnlys&#x2F;status&#x2F;2131467792155312418\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;ArtificialAnlys&#x2F;status&#x2F;2131467792155312418</a>",
      "time": 1797015468,
      "title": "GPT-6.3 Astra",
      "type": "story",
      "url": "https://openai.com/index/introducing-gpt-6-3-astra/"
    },
    {
      "by": "rowbin",
      "descendants": 49,
      "id": 50860580,
      "kids": [
        50861276,
        50861598,
        50861523,
        50862942,
        50862219,
        50862838,
        50861529,
        50861026,
        50860913,
        50861003,
        50863062,
        50862480,
        50861619,
        50862919,
        50862846,
        50861094,
        50861965,
        50860928,
        50862197,
        50861767,
        50860921,
        50861535,
        50862486,
        50861898,
        50861467
      ],
      "score": 229,
      "time": 1797030641,
      "title": "Cosmopolitan v5.0",
      "type": "story",
      "url": "https://github.com/jart/cosmopolitan/releases/tag/5.0.0"
    },
    {
      "by": "tilt",
      "descendants": 144,
      "id": 50859578,
      "kids": [
        50863122,
        50859935,
        50860929,
        50863082,
        50861131,
        50861814,
        50860572,
        50862064,
        50859840,
        50861621,
        50860596,
        50860266,
        50860652,
        50861781,
        50861669,
        50862294,
        50862010,
        50861549,
        50861365,
        50861787,
        50861219,
        50860884,
        50861681,
        50860001,
        50860729,
        50860630,
        50862652,
        50860214,
        50860545,
        50859966,
        50859989,
        50860621,
        50860233,
        50860964,
        50860021,
        50860739,
        50862438,
        50860129,
        50860899,
        50860856,
        50861294,
        50861293,
        50859972,
        50861114,
        50862713,
        50862325,
        50862225,
        50861801,
        50862262,
        50862605,
        50859959,
        50860368,
        50859823,
        50861312
      ],
      "score": 317,
      "time": 1797024776,
      "title": "Portable Markdown – A PDF Alternative",
      "type": "story",
      "url": "https://portablemarkdown.com"
    },
    {
      "by": "simedw",
      "descendants": 47,
      "id": 50838363,
      "kids": [
        50862737,
        50861421,
        50860904,
        50862749,
        50862571,
        50861001,
        50850763,
        50862683,
        50861725,
        50861780,
        50862917,
        50860848,
        50838620,
        50861332,
        50862407,
        50862059,
        50862462,
        50861284,
        50863066,
        50861792,
        50862215,
        50839879,
        50860952,
        50861846,
        50862387,
        50838416,
        50861578,
        50862790,
        50862558,
        50862841,
        50862472,
        50862592,
        50861527,
        50853561,
        50862250,
        50861012
      ],
      "score": 193,
      "text": "Hi, built a retro game console where my kids can place NFC tokens onto the console to &quot;login&quot; and pick games. My first time 3D printing, a very cool experience.",
      "time": 1796911473,
      "title": "Show HN: I built a retro game console for my kids",
      "type": "story",
      "url": "https://simedw.com/2026/12/10/skiva-retro-console/"
    },
    {
      "by": "RachelF",
      "descendants": 37,
      "id": 50859662,
      "kids": [
        50862523,
        50860559,
        50862756,
        50862194,
        50860762,
        50861028,
        50862229,
        50861806,
        50860028,
        50862447,
        50861906,
        50862746,
        50862420,
        50862361,
        50862152,
        50861008,
        50862893,
        50861999,
        50862807,
        50861359
      ],
      "score": 243,
      "time": 1797025253,
      "title": "Detecting unreported random number generation in scientific papers",
      "type": "story",
      "url": "https://moreisdifferent.blog/p/detecting-random-number-generator"
    },
    {
      "by": "jdjxicndkso",
      "descendants": 35,
      "id": 50861500,
      "kids": [
        50862641,
        50862395,
        50862631,
        50862068,
        50862768,
        50862490,
        50862200,
        50862034,
        50862941,
        50863009,
        50863092,
        50862451,
        50863056,
        50862786,
        50862312,
        50862286,
        50862058
      ],
      "score": 132,
      "time": 1797037744,
      "title": "How Diplomats See the World",
      "type": "story",
      "url": "https://asteriskmag.com/issues/15/how-diplomats-see-the-world"
    },
    {
      "by": "sourdecor",
      "descendants": 68,
      "id": 50857365,
      "kids": [
        50858393,
        50858679,
        50860672,
        50859722,
        50858057,
        50862800,
        50861245,
        50860054,
        50860955,
        50859283,
        50858133,
        50858770,
        50861926,
        50861193,
        50859272,
        50861282,
        50858352,
        50858259,
        50858092,
        50860370,
        50860466,
        50858900,
        50859626
      ],
      "score": 349,
      "time": 1797015220,
      "title": "Jank is being renamed to ClojureNative",
      "type": "story",
      "url": "https://jank-lang.org/blog/2026-12-11-clojurenative/"
    },
    {
      "by": "bear_with_me",
      "descendants": 15,
      "id": 50860741,
      "kids": [
        50862802,
        50863030,
        50862112,
        50862684
      ],
      "score": 76,
      "time": 1797031567,
      "title": "TensorFlow Enters Maintenance Mode",
      "type": "story",
      "url": "https://developers.googleblog.com/whats-new-in-tensorflow-222/"
    },
    {
      "by": "lioeters",
      "descendants": 44,
      "id": 50859459,
      "kids": [
        50862678,
        50862073,
        50861612,
        50862968,
        50860226,
        50862708,
        50860419,
        50861142,
        50859536,
        50862925,
        50860489,
        50862332,
        50860477,
        50862963,
        50860740
      ],
      "score": 166,
      "time": 1797024204,
      "title": "A kind thing more people should do",
      "type": "story",
      "url": "https://unturnedhovel.bearblog.dev/a-really-kind-thing-more-people-should-do/"
    },
    {
      "by": "louwrentius",
      "descendants": 54,
      "id": 50825488,
      "kids": [
        50863116,
        50862273,
        50862423,
        50862508,
        50862122,
        50862471,
        50862191,
        50862562,
        50863028,
        50862123,
        50862518,
        50862379,
        50861994,
        50862466
      ],
      "score": 51,
      "time": 1796836673,
      "title": "I Upgraded My Home Network to 10 Gb/s for 8 Gb/s Internet",
      "type": "story",
      "url": "https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html"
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
      "by": "sfkgtbor",
      "descendants": 731,
      "id": 50857431,
      "kids": [
        50857598,
        50859757,
        50860519,
        50858621,
        50857606,
        50859835,
        50859527,
        50859982,
        50859302,
        50858936,
        50857566,
        50857704,
        50862425,
        50859686,
        50857729,
        50858083,
        50862435,
        50859938,
        50857906,
        50862577,
        50857516,
        50862682,
        50857891,
        50859927,
        50857962,
        50857522,
        50859494,
        50860707,
        50858405,
        50857574,
        50858757,
        50858647,
        50862608,
        50858710,
        50857490,
        50858670,
        50859608,
        50857696,
        50862188,
        50859931,
        50862357,
        50858161,
        50862869,
        50859741,
        50859777,
        50859291,
        50859448,
        50860173,
        50857615,
        50861539,
        50859510,
        50858680,
        50858202,
        50858132,
        50861821,
        50860148,
        50858115,
        50860334,
        50859657,
        50860107,
        50861209,
        50857943,
        50858649,
        50858844,
        50857511,
        50860150,
        50858458,
        50862400,
        50857738,
        50860375,
        50858667,
        50857699,
        50858692,
        50857774,
        50858729,
        50857572,
        50859148,
        50857695,
        50858067,
        50858477,
        50857936,
        50857822,
        50859130,
        50858711,
        50860695,
        50860238,
        50857793,
        50862139,
        50858849,
        50859279,
        50857688,
        50857868,
        50858039,
        50858549,
        50860962,
        50861413,
        50858351,
        50857636,
        50861412,
        50857514,
        50857619,
        50857923,
        50857922,
        50857660,
        50859138,
        50857932,
        50858146,
        50862147,
        50858407,
        50857887,
        50859356,
        50858409,
        50857555,
        50857560,
        50861990,
        50858573,
        50862125,
        50861052,
        50857519,
        50858214,
        50858480,
        50859801,
        50859256,
        50858880,
        50858811,
        50858654,
        50858553,
        50858311,
        50858155,
        50857955,
        50857717,
        50858330,
        50857548,
        50858778,
        50857524,
        50861889,
        50862445,
        50858029,
        50862593,
        50861897,
        50857933,
        50862120,
        50857638,
        50857963,
        50858074,
        50859076,
        50858820,
        50860108,
        50857884,
        50858436,
        50858780,
        50857520,
        50858222
      ],
      "score": 1317,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;ArtificialAnlys&#x2F;status&#x2F;2131467792155312418\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;ArtificialAnlys&#x2F;status&#x2F;2131467792155312418</a>",
      "time": 1797015468,
      "title": "GPT-6.3 Astra",
      "type": "story",
      "url": "https://openai.com/index/introducing-gpt-6-3-astra/"
    },
    {
      "by": "rowbin",
      "descendants": 49,
      "id": 50860580,
      "kids": [
        50861276,
        50861598,
        50861523,
        50862942,
        50862219,
        50862838,
        50861529,
        50861026,
        50860913,
        50861003,
        50863062,
        50862480,
        50861619,
        50862919,
        50862846,
        50861094,
        50861965,
        50860928,
        50862197,
        50861767,
        50860921,
        50861535,
        50862486,
        50861898,
        50861467
      ],
      "score": 229,
      "time": 1797030641,
      "title": "Cosmopolitan v5.0",
      "type": "story",
      "url": "https://github.com/jart/cosmopolitan/releases/tag/5.0.0"
    },
    {
      "by": "tilt",
      "descendants": 144,
      "id": 50859578,
      "kids": [
        50863122,
        50859935,
        50860929,
        50863082,
        50861131,
        50861814,
        50860572,
        50862064,
        50859840,
        50861621,
        50860596,
        50860266,
        50860652,
        50861781,
        50861669,
        50862294,
        50862010,
        50861549,
        50861365,
        50861787,
        50861219,
        50860884,
        50861681,
        50860001,
        50860729,
        50860630,
        50862652,
        50860214,
        50860545,
        50859966,
        50859989,
        50860621,
        50860233,
        50860964,
        50860021,
        50860739,
        50862438,
        50860129,
        50860899,
        50860856,
        50861294,
        50861293,
        50859972,
        50861114,
        50862713,
        50862325,
        50862225,
        50861801,
        50862262,
        50862605,
        50859959,
        50860368,
        50859823,
        50861312
      ],
      "score": 317,
      "time": 1797024776,
      "title": "Portable Markdown – A PDF Alternative",
      "type": "story",
      "url": "https://portablemarkdown.com"
    },
    {
      "by": "simedw",
      "descendants": 47,
      "id": 50838363,
      "kids": [
        50862737,
        50861421,
        50860904,
        50862749,
        50862571,
        50861001,
        50850763,
        50862683,
        50861725,
        50861780,
        50862917,
        50860848,
        50838620,
        50861332,
        50862407,
        50862059,
        50862462,
        50861284,
        50863066,
        50861792,
        50862215,
        50839879,
        50860952,
        50861846,
        50862387,
        50838416,
        50861578,
        50862790,
        50862558,
        50862841,
        50862472,
        50862592,
        50861527,
        50853561,
        50862250,
        50861012
      ],
      "score": 193,
      "text": "Hi, built a retro game console where my kids can place NFC tokens onto the console to &quot;login&quot; and pick games. My first time 3D printing, a very cool experience.",
      "time": 1796911473,
      "title": "Show HN: I built a retro game console for my kids",
      "type": "story",
      "url": "https://simedw.com/2026/12/10/skiva-retro-console/"
    },
    {
      "by": "RachelF",
      "descendants": 37,
      "id": 50859662,
      "kids": [
        50862523,
        50860559,
        50862756,
        50862194,
        50860762,
        50861028,
        50862229,
        50861806,
        50860028,
        50862447,
        50861906,
        50862746,
        50862420,
        50862361,
        50862152,
        50861008,
        50862893,
        50861999,
        50862807,
        50861359
      ],
      "score": 243,
      "time": 1797025253,
      "title": "Detecting unreported random number generation in scientific papers",
      "type": "story",
      "url": "https://moreisdifferent.blog/p/detecting-random-number-generator"
    },
    {
      "by": "jdjxicndkso",
      "descendants": 35,
      "id": 50861500,
      "kids": [
        50862641,
        50862395,
        50862631,
        50862068,
        50862768,
        50862490,
        50862200,
        50862034,
        50862941,
        50863009,
        50863092,
        50862451,
        50863056,
        50862786,
        50862312,
        50862286,
        50862058
      ],
      "score": 132,
      "time": 1797037744,
      "title": "How Diplomats See the World",
      "type": "story",
      "url": "https://asteriskmag.com/issues/15/how-diplomats-see-the-world"
    },
    {
      "by": "sourdecor",
      "descendants": 68,
      "id": 50857365,
      "kids": [
        50858393,
        50858679,
        50860672,
        50859722,
        50858057,
        50862800,
        50861245,
        50860054,
        50860955,
        50859283,
        50858133,
        50858770,
        50861926,
        50861193,
        50859272,
        50861282,
        50858352,
        50858259,
        50858092,
        50860370,
        50860466,
        50858900,
        50859626
      ],
      "score": 349,
      "time": 1797015220,
      "title": "Jank is being renamed to ClojureNative",
      "type": "story",
      "url": "https://jank-lang.org/blog/2026-12-11-clojurenative/"
    },
    {
      "by": "bear_with_me",
      "descendants": 15,
      "id": 50860741,
      "kids": [
        50862802,
        50863030,
        50862112,
        50862684
      ],
      "score": 76,
      "time": 1797031567,
      "title": "TensorFlow Enters Maintenance Mode",
      "type": "story",
      "url": "https://developers.googleblog.com/whats-new-in-tensorflow-222/"
    },
    {
      "by": "lioeters",
      "descendants": 44,
      "id": 50859459,
      "kids": [
        50862678,
        50862073,
        50861612,
        50862968,
        50860226,
        50862708,
        50860419,
        50861142,
        50859536,
        50862925,
        50860489,
        50862332,
        50860477,
        50862963,
        50860740
      ],
      "score": 167,
      "time": 1797024204,
      "title": "A kind thing more people should do",
      "type": "story",
      "url": "https://unturnedhovel.bearblog.dev/a-really-kind-thing-more-people-should-do/"
    },
    {
      "by": "louwrentius",
      "descendants": 54,
      "id": 50825488,
      "kids": [
        50863116,
        50862273,
        50862423,
        50862508,
        50862122,
        50862471,
        50862191,
        50862562,
        50863028,
        50862123,
        50862518,
        50862379,
        50861994,
        50862466
      ],
      "score": 51,
      "time": 1796836673,
      "title": "I Upgraded My Home Network to 10 Gb/s for 8 Gb/s Internet",
      "type": "story",
      "url": "https://louwrentius.com/i-upgraded-my-home-network-to-10-gbs-for-8-gbs-internet.html"
    },
    {
      "by": "baursha",
      "descendants": 15,
      "id": 50861666,
      "kids": [
        50862837,
        50862945,
        50861724,
        50862718,
        50862404,
        50862178
      ],
      "score": 42,
      "time": 1797039276,
      "title": "Show HN: AI Era: an open timeline of artificial intelligence since 1700",
      "type": "story",
      "url": "https://eraofai.org/"
    },
    {
      "by": "andreynering",
      "descendants": 129,
      "id": 50856699,
      "kids": [
        50857304,
        50857395,
        50857472,
        50858988,
        50860606,
        50858290,
        50862126,
        50859166,
        50857269,
        50857280,
        50857360,
        50860364,
        50858950,
        50860831,
        50858622,
        50858157,
        50857113,
        50857321,
        50857775,
        50859624,
        50856873,
        50858494,
        50858516,
        50861921,
        50861533,
        50861704,
        50861848,
        50858097,
        50857937,
        50858865,
        50857843,
        50860272
      ],
      "score": 212,
      "text": "<a href=\"https:&#x2F;&#x2F;github.com&#x2F;charmbracelet&#x2F;crush\" rel=\"nofollow\">https:&#x2F;&#x2F;github.com&#x2F;charmbracelet&#x2F;crush</a>",
      "time": 1797012342,
      "title": "Crush v1.0",
      "type": "story",
      "url": "https://github.com/charmbracelet/crush/releases/tag/v1.0.0"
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
      "title": "jank is being renamed to ClojureNative",
      "url": "https://jank-lang.org/blog/2026-12-11-clojurenative/",
      "score": 98,
      "comments": 8,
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
      "score": 22,
      "comments": 2,
      "tags": [
        "science"
      ],
      "id": "jcvm3y"
    },
    {
      "title": "1.111B Class .xyz domains",
      "url": "https://gowtham.dev/blog/1-111-class.html",
      "score": 38,
      "comments": 15,
      "tags": [
        "networking",
        "web"
      ],
      "id": "w2b0wx"
    },
    {
      "title": "Sony's Camera BootROM Backdoor",
      "url": "https://www.da.vidbuchanan.co.uk/blog/sony-backdoor.html",
      "score": 16,
      "comments": 4,
      "tags": [
        "reversing",
        "security"
      ],
      "id": "ziszxd"
    },
    {
      "title": "Servo 0.9.0 (or November in Servo)",
      "url": "https://servo.org/blog/2026/12/11/servo-0.9.0-release/",
      "score": 65,
      "comments": 1,
      "tags": [
        "browsers",
        "release",
        "rust"
      ],
      "id": "9jz5ix"
    },
    {
      "title": "Why write engineering blog posts?",
      "url": "https://writethatblog.substack.com/p/why-write-engineering-blog-posts",
      "score": 25,
      "comments": 7,
      "tags": [
        "practices"
      ],
      "id": "pcvlmi"
    },
    {
      "title": "Zellij: Our position on Rex and Superlogical",
      "url": "https://zellij.dev/news/rex-closed-source",
      "score": 18,
      "comments": 1,
      "tags": [
        "culture"
      ],
      "id": "bmza6p"
    },
    {
      "title": "An Agreement with André, and What's Next",
      "url": "https://rubycentral.org/news/an-agreement-and-whats-next/",
      "score": 6,
      "comments": 2,
      "tags": [
        "ruby"
      ],
      "id": "xhcahz"
    },
    {
      "title": "Inko 0.22.0 released",
      "url": "https://inko-lang.org/news/inko-0-22-0-released/",
      "score": 19,
      "comments": 7,
      "tags": [
        "plt",
        "release"
      ],
      "id": "b6ajw0"
    },
    {
      "title": "A Statement from Cryptography Researchers",
      "url": "https://cryptography-letter.ai/",
      "score": 24,
      "comments": 0,
      "tags": [
        "ai",
        "cryptography"
      ],
      "id": "qtl2h5"
    }
  ]
}
```

