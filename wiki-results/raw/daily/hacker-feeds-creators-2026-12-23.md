# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-23 06:25:51 UTC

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
      "title": "I'm going on parental leave",
      "description": "I'll be offline for a couple of months starting any day now. The rest of the team will be picking up...",
      "url": "https://dev.to/ben/im-going-on-parental-leave-41kg",
      "tags": "devjournal, news, watercooler, sideprojects",
      "reactions": 154,
      "comments": 38,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-g57",
      "tags": "top7, discuss",
      "reactions": 60,
      "comments": 18,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "What the Hack? Students on What They Really Learn at Hackathons",
      "description": "What do you actually get out of a hackathon? Students answer that question best.  This fall, Darin...",
      "url": "https://blog.mlh.com/what-the-hack-students-on-what-they-really-learn-at-hackathons-21ka",
      "tags": "hackathon, career",
      "reactions": 5,
      "comments": 1,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 46,
      "comments": 88,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "Auditing encrypted VPC traffic with VPC Flow Logs encryption_details and jq",
      "description": "Control-plane checks - like auditing Private Google Access settings, firewall rules, or Cloud NAT...",
      "url": "https://dev.to/googlecloud/auditing-encrypted-vpc-traffic-with-vpc-flow-logs-encryptiondetails-and-jq-5flm",
      "tags": "googlecloud, networking, security, observability",
      "reactions": 7,
      "comments": 4,
      "reading_time": 7,
      "author": "zachs"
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
      "title": "One llama.cpp Commit Makes Gemma 4 E2B Read Prompts 2.59x Faster on an Intel Iris Xe",
      "description": "Gemma 4 E2B on the Iris Xe GPU inside a Core i5-1340P laptop, on an October and a December build of llama.cpp. Prompt reading goes from 387 to 1,166 tokens a second, and one Gemma 4 commit accounts for most of it. Replies stay near 20 tokens a second on the GPU and the CPU, and a speculative drafter helps with code.",
      "url": "https://dev.to/gde/one-llamacpp-commit-makes-gemma-4-e2b-read-prompts-259x-faster-on-an-intel-iris-xe-15g7",
      "tags": "gemma, vulkan, llm, llamacpp",
      "reactions": 16,
      "comments": 7,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 104,
      "comments": 63,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Before Blaming a Docker Sandbox Policy, Count the Requests That Arrived",
      "description": "The client reported that it could not reach the receipt service. The service's counter stayed at one....",
      "url": "https://dev.to/gde/before-blaming-a-docker-sandbox-policy-count-the-requests-that-arrived-1n62",
      "tags": "containers, docker, devops, testing",
      "reactions": 20,
      "comments": 18,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Meme Monday",
      "description": "Meme Monday!  Today's cover image comes from the last thread.  DEV is an inclusive space! Humor in...",
      "url": "https://dev.to/ben/meme-monday-278h",
      "tags": "discuss, jokes, watercooler",
      "reactions": 47,
      "comments": 14,
      "reading_time": 1,
      "author": "ben"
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
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1500,
      "added_stars": 3920,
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
      "author": "kingcharleslzy-ai",
      "repo": "dsh-purge",
      "avatar": "https://github.com/kingcharleslzy-ai.png",
      "repo_link": "https://github.com/kingcharleslzy-ai/dsh-purge",
      "desc": "dsh-purge Community · DeepSeek Harness 社区维护版：宿主兼容、状态诊断、提示词管理、更新与本机备份回滚。基于小杨 / YuJunZhiXue 的 dsh-purge。",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 6284,
      "added_stars": 2492,
      "builtBy": [
        {
          "username": "kingcharleslzy-ai",
          "href": "https://github.com/kingcharleslzy-ai",
          "avatar": "https://avatars.githubusercontent.com/u/260348840"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "AkiraNyx",
          "href": "https://github.com/AkiraNyx",
          "avatar": "https://avatars.githubusercontent.com/u/176532870"
        },
        {
          "username": "xinspark",
          "href": "https://github.com/xinspark",
          "avatar": "https://avatars.githubusercontent.com/u/109896752"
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
      "forks": 2895,
      "added_stars": 2916,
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
      "added_stars": 455,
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
      "forks": 383,
      "added_stars": 1160,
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
      "author": "maboloshi",
      "repo": "github-chinese",
      "avatar": "https://github.com/maboloshi.png",
      "repo_link": "https://github.com/maboloshi/github-chinese",
      "desc": "GitHub 汉化插件，GitHub 中文化界面。 (GitHub Translation To Chinese)",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2289,
      "added_stars": 1106,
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
      "author": "InukaAsith",
      "repo": "TwinDesk",
      "avatar": "https://github.com/InukaAsith.png",
      "repo_link": "https://github.com/InukaAsith/TwinDesk",
      "desc": "All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 652,
      "added_stars": 1057,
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
      "author": "Javis603",
      "repo": "token-monitor",
      "avatar": "https://github.com/Javis603.png",
      "repo_link": "https://github.com/Javis603/token-monitor",
      "desc": "Local-first desktop app with multi-device sync. Track token usage, costs, limits, and sessions across 59+ AI coding tools — Claude Code, Codex, Cursor, OpenCode, Antigravity, OpenClaw, and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 467,
      "added_stars": 505,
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
      "author": "citrolabs",
      "repo": "ego-lite",
      "avatar": "https://github.com/citrolabs.png",
      "repo_link": "https://github.com/citrolabs/ego-lite",
      "desc": "The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1669,
      "added_stars": 1292,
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
      "author": "nodejs",
      "repo": "node",
      "avatar": "https://github.com/nodejs.png",
      "repo_link": "https://github.com/nodejs/node",
      "desc": "Node.js JavaScript runtime ✨🐢🚀✨",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37589,
      "added_stars": 281,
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
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37444,
      "added_stars": 856,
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
      "title": "I gave an AI agent delete rights in my AWS account. It went for prod 6 times.",
      "description": "An AWS cleanup agent on Amazon Nova Pro and Strands, traced with Sentry from model call to EC2 API and checked against CloudTrail.",
      "url": "https://dev.to/sarvar_04/i-gave-an-ai-agent-delete-rights-in-my-aws-account-it-went-for-prod-6-times-15d0",
      "tags": "devchallenge, sentrychallenge, ai, discuss",
      "reactions": 37,
      "comments": 40,
      "reading_time": 11,
      "author": "sarvar_04"
    },
    {
      "title": "12,000 Reactions to Deleting It: What Went Wrong With Anthropic's New Language",
      "description": "59,151 files. 13,271,239 lines. All deleted, zero added.  That is pull request #27 on Anthropic's...",
      "url": "https://dev.to/varshithvhegde/12000-reactions-to-deleting-it-what-went-wrong-with-anthropics-new-language-54h",
      "tags": "ai, webdev, programming, opensource",
      "reactions": 45,
      "comments": 38,
      "reading_time": 4,
      "author": "varshithvhegde"
    },
    {
      "title": "Your AI Gift Agent Trusts the Product Page. That's the Vulnerability.",
      "description": "A hidden div, a 24-line test, and the trust boundary I forgot to build between product data and my agent's instructions.",
      "url": "https://dev.to/johnnylemonny/your-ai-gift-agent-trusts-the-product-page-thats-the-vulnerability-5f0o",
      "tags": "ai, security, llm, python",
      "reactions": 22,
      "comments": 26,
      "reading_time": 4,
      "author": "johnnylemonny"
    },
    {
      "title": "My phone felt the microwave running. My agent read the numbers and said it didn't know.",
      "description": "This is a submission for the Sentry Agent Tracing Challenge  I put my phone on the microwave's shelf,...",
      "url": "https://dev.to/kakeroth/my-phone-felt-the-microwave-running-my-agent-read-the-numbers-and-said-it-didnt-know-4a1c",
      "tags": "devchallenge, sentrychallenge, ai, python",
      "reactions": 36,
      "comments": 32,
      "reading_time": 16,
      "author": "kakeroth"
    },
    {
      "title": "The year my side projects met: 2026 in review",
      "description": "Fifteen years ago I wrote a Mario game for the browser. This November I played it again. The game was...",
      "url": "https://dev.to/florianrappl/the-year-my-side-projects-met-2026-in-review-58f3",
      "tags": "opensource, dotnet, ai, webdev",
      "reactions": 12,
      "comments": 10,
      "reading_time": 13,
      "author": "florianrappl"
    },
    {
      "title": "Can you prove why your AI declined a customer?",
      "description": "If your product uses AI to make a decision about a person, write down why it made that decision at...",
      "url": "https://dev.to/startupcafe/can-you-prove-why-your-ai-declined-a-customer-2p00",
      "tags": "discuss, ai, programming, startup",
      "reactions": 134,
      "comments": 205,
      "reading_time": 4,
      "author": "ndcodes"
    },
    {
      "title": "I run four agents from four files. Here is every line of the setup.",
      "description": "The complete tech-lead, developer, qa and documenter files, the setup commands, and the first ticket to run.",
      "url": "https://dev.to/shubham399/i-run-four-agents-from-four-files-here-is-every-line-of-the-setup-56og",
      "tags": "ai, agents, claudecode, programming",
      "reactions": 6,
      "comments": 5,
      "reading_time": 14,
      "author": "shubham399"
    },
    {
      "title": "ReptClip got a browser extension. No more Ctrl+C & Ctrl+V. 🦎",
      "description": "So quick context if you've never heard of ReptClip: it's a VS Code extension I've been building that...",
      "url": "https://dev.to/reptclip/reptclip-got-a-browser-extension-no-more-ctrlc-ctrlv-57ib",
      "tags": "ai, productivity, programming, opensource",
      "reactions": 61,
      "comments": 40,
      "reading_time": 2,
      "author": "effessdev"
    },
    {
      "title": "I gave OpenClaw a broken checkout and took away its shell",
      "description": "This is a submission for the OpenClaw Challenge: Round 2.           What it does   Checkout needs 86...",
      "url": "https://dev.to/holasoymalva/i-gave-openclaw-a-broken-checkout-and-took-away-its-shell-eie",
      "tags": "openclawchallenge, openclaw, devchallenge, ai",
      "reactions": 12,
      "comments": 1,
      "reading_time": 4,
      "author": "holasoymalva"
    },
    {
      "title": "I pre-registered three attacks on my own AI judge. Here's what survived.",
      "description": "Yesterday I did something products almost never do in public: I registered the attacks before running...",
      "url": "https://dev.to/debatora/i-pre-registered-three-attacks-on-my-own-ai-judge-heres-what-survived-53d2",
      "tags": "ai, gamedev, debate, product",
      "reactions": 1,
      "comments": 23,
      "reading_time": 5,
      "author": "debatora"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "BOOSTERHIDROGEN",
      "descendants": 1,
      "id": 51018472,
      "kids": [
        51018743
      ],
      "score": 70,
      "time": 1798001061,
      "title": "UTM 5 brings snapshots and disposable VMs to Apple Virtualization",
      "type": "story",
      "url": "https://github.com/utmapp/UTM/releases/tag/v5.0.8"
    },
    {
      "by": "iamronaldo",
      "descendants": 717,
      "id": 51012156,
      "kids": [
        51013184,
        51013943,
        51014298,
        51014632,
        51012290,
        51012180,
        51012254,
        51018412,
        51012419,
        51012333,
        51014454,
        51013357,
        51019019,
        51016535,
        51014653,
        51012934,
        51012280,
        51012471,
        51012579,
        51014614,
        51015564,
        51013917,
        51013431,
        51018517,
        51012582,
        51012322,
        51015565,
        51012868,
        51012196,
        51015112,
        51012336,
        51018085,
        51018156,
        51013111,
        51014054,
        51012423,
        51013059,
        51018089,
        51013265,
        51012202,
        51014373,
        51013454,
        51019050,
        51018679,
        51018081,
        51015482,
        51016808,
        51016699,
        51012739,
        51014998,
        51014417,
        51015803,
        51013581,
        51013248,
        51012219,
        51012852,
        51012235,
        51015229,
        51014063,
        51013630,
        51016928,
        51012285,
        51014685,
        51012758,
        51018174,
        51018019,
        51013238,
        51012528,
        51017535,
        51014038,
        51013705,
        51018030,
        51013652,
        51018050,
        51015149,
        51014414,
        51014201,
        51017790,
        51013623,
        51013828,
        51012926,
        51013115,
        51013321
      ],
      "score": 1329,
      "text": "<a href=\"https:&#x2F;&#x2F;www.bbc.com&#x2F;news&#x2F;live&#x2F;c6y9948vyq7xt\" rel=\"nofollow\">https:&#x2F;&#x2F;www.bbc.com&#x2F;news&#x2F;live&#x2F;c6y9948vyq7xt</a><p><a href=\"https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;12&#x2F;21&#x2F;science&#x2F;live-news&#x2F;spacex-starship-flight-16-double-catch-attempt\" rel=\"nofollow\">https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;12&#x2F;21&#x2F;science&#x2F;live-news&#x2F;spacex-star...</a><p><i>Starship Flight 16</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50997451\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50997451</a> (135 comments)",
      "time": 1797968786,
      "title": "Starship Caught",
      "type": "story",
      "url": "https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt"
    },
    {
      "by": "surprisetalk",
      "descendants": 81,
      "id": 51008888,
      "kids": [
        51013462,
        51019127,
        51018161,
        51013478,
        51012962,
        51018623,
        51018683,
        51016622,
        51014840,
        51016681,
        51013826,
        51013366,
        51013874,
        51018371,
        51015327,
        51018991,
        51019000,
        51016866,
        51015595,
        51014709,
        51016955,
        51015233,
        51012726,
        51016606,
        51018689,
        51017286,
        51014016,
        51017889,
        51015500
      ],
      "score": 692,
      "text": "Friendly reminder: You can influence what appears on the HN frontpage.<p>Use the &quot;upvote&quot; triangle button next to any story to boost its points. The &#x2F;newest page is the best place to catch stories early.<p>[0] <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;newest\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;newest</a><p>There are no &quot;downvote&quot; buttons on stories, but you can promote content that you personally prefer.<p>If there are no interesting stories on &#x2F;newest, consider sharing some on &#x2F;submit.<p>[1] <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;submit\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;submit</a>",
      "time": 1797956161,
      "title": "Tell HN: Upvote interesting stories on /newest",
      "type": "story"
    },
    {
      "by": "notfried",
      "descendants": 280,
      "id": 51008586,
      "kids": [
        51011033,
        51009538,
        51009745,
        51009290,
        51008863,
        51010246,
        51009185,
        51010494,
        51010030,
        51009369,
        51009519,
        51009710,
        51009416,
        51009345,
        51011792,
        51014775,
        51010190,
        51009566,
        51011526,
        51009344,
        51014115,
        51014145,
        51011522,
        51009736,
        51016222,
        51010018,
        51011045,
        51011272,
        51009930,
        51017727,
        51009403,
        51014160,
        51009169,
        51011738,
        51012641,
        51010368,
        51010168,
        51010429,
        51010289,
        51009646,
        51018513,
        51010892,
        51009952,
        51010027,
        51009749,
        51009385,
        51018277,
        51012737,
        51013079,
        51010673,
        51010003,
        51009340,
        51009429
      ],
      "score": 1427,
      "time": 1797955089,
      "title": "Mistral Discovery: Frontier AI in the hands of scientists",
      "type": "story",
      "url": "https://mistral.ai/news/mistral-discovery/"
    },
    {
      "by": "Seattle3503",
      "descendants": 193,
      "id": 51012951,
      "kids": [
        51013427,
        51018301,
        51013164,
        51013406,
        51013441,
        51016393,
        51014989,
        51013351,
        51013872,
        51013207,
        51014818,
        51013965,
        51015673,
        51014290,
        51015571,
        51015552,
        51016396,
        51018210,
        51015799,
        51013290,
        51015670,
        51017858,
        51015952,
        51017202,
        51017029,
        51017650,
        51016284,
        51013163,
        51014338,
        51014496,
        51014970,
        51013276,
        51013220,
        51013778,
        51017303,
        51017893,
        51013250,
        51018299,
        51015515,
        51015363,
        51016424,
        51017203,
        51016652,
        51015634,
        51014244,
        51015117,
        51015052,
        51015567,
        51013939,
        51017338,
        51013785,
        51013718,
        51013192,
        51013479,
        51013173,
        51016961,
        51015679,
        51015912,
        51013301
      ],
      "score": 433,
      "time": 1797971611,
      "title": "OpenRouter Introduces \"Verified ZDR\"",
      "type": "story",
      "url": "https://openrouter.ai/blog/announcements/verified-zdr/"
    },
    {
      "by": "brushfoot",
      "descendants": 32,
      "id": 51016411,
      "kids": [
        51017216,
        51016583,
        51017892,
        51017927,
        51017441,
        51017980,
        51017192,
        51016654,
        51018686,
        51016864,
        51017835,
        51016784,
        51016976,
        51017495,
        51017481,
        51017503
      ],
      "score": 357,
      "text": "On December 8, the page said:<p>&gt; What sets us apart is we do not train large language models (LLMs) ourselves, so customers never need to worry that their data is used to train LLMs.<p><a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261208220914&#x2F;https:&#x2F;&#x2F;www.cloudflare.com&#x2F;trust-hub&#x2F;responsible-ai&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261208220914&#x2F;https:&#x2F;&#x2F;www.cloud...</a><p>By December 15 (the next archive.org snapshot), that sentence had been removed.<p><a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261215162727&#x2F;https:&#x2F;&#x2F;www.cloudflare.com&#x2F;trust-hub&#x2F;responsible-ai&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261215162727&#x2F;https:&#x2F;&#x2F;www.cloud...</a><p>Does anyone know what LLMs they&#x27;re now training on customers&#x27; data?",
      "time": 1797985683,
      "title": "Cloudflare's Responsible AI page stops saying they don't train LLMs on your data",
      "type": "story"
    },
    {
      "by": "perks_12",
      "descendants": 54,
      "id": 51014479,
      "kids": [
        51017115,
        51018739,
        51015895,
        51015899,
        51018295,
        51015651,
        51015427,
        51015509,
        51015774,
        51017083,
        51016925
      ],
      "score": 240,
      "time": 1797976953,
      "title": "Mistral launching new Max-Tier: $1.8k in Vibe usage",
      "type": "story",
      "url": "https://mistral.ai/pricing/"
    },
    {
      "by": "hn_acker",
      "descendants": 99,
      "id": 50998293,
      "kids": [
        51013305,
        51014008,
        51013110,
        51017750,
        51013490,
        51012973,
        51017105
      ],
      "score": 401,
      "text": "See also <a href=\"https:&#x2F;&#x2F;blog.archive.org&#x2F;2026&#x2F;12&#x2F;21&#x2F;internet-archive-welcomes-governor-hochuls-veto-of-stealth-crawler-legislation&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;blog.archive.org&#x2F;2026&#x2F;12&#x2F;21&#x2F;internet-archive-welcome...</a>",
      "time": 1797891096,
      "title": "New York governor vetoes threat to the open web",
      "type": "story",
      "url": "https://www.eff.org/deeplinks/2026/12/victory-ny-gov-hochul-vetoes-threat-open-web"
    },
    {
      "by": "todsacerdoti",
      "descendants": 14,
      "id": 50984879,
      "kids": [
        51019112,
        51018967,
        50985084,
        51018831,
        50985643,
        51018878,
        51019022,
        51018798,
        51019006
      ],
      "score": 37,
      "time": 1797822302,
      "title": "We're probably looking at the end of running \"stable versions\"",
      "type": "story",
      "url": "https://utcc.utoronto.ca/~cks/space/blog/sysadmin/StableVersionsLikelyNoMore"
    },
    {
      "by": "iamronaldo",
      "descendants": 124,
      "id": 51017091,
      "kids": [
        51017518,
        51017461,
        51018435,
        51018401,
        51019118,
        51017639,
        51017236,
        51017747,
        51017408,
        51017556,
        51019086,
        51017627,
        51018293,
        51017752,
        51017581,
        51017634,
        51017672,
        51017238,
        51017681,
        51017169,
        51017366,
        51017391,
        51017700,
        51018131,
        51017459,
        51017782,
        51017374,
        51017386,
        51017962,
        51018688,
        51018784,
        51018507,
        51017217,
        51018726,
        51018187,
        51017335,
        51018372,
        51018369,
        51017569,
        51017167,
        51017649,
        51017663,
        51018306,
        51017792,
        51017903,
        51017715
      ],
      "score": 481,
      "time": 1797990163,
      "title": "Clint Eastwood has died",
      "type": "story",
      "url": "https://www.nytimes.com/2026/12/22/movies/clint-eastwood-dead.html"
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
      "by": "BOOSTERHIDROGEN",
      "descendants": 1,
      "id": 51018472,
      "kids": [
        51018743
      ],
      "score": 70,
      "time": 1798001061,
      "title": "UTM 5 brings snapshots and disposable VMs to Apple Virtualization",
      "type": "story",
      "url": "https://github.com/utmapp/UTM/releases/tag/v5.0.8"
    },
    {
      "by": "iamronaldo",
      "descendants": 717,
      "id": 51012156,
      "kids": [
        51013184,
        51013943,
        51014298,
        51014632,
        51012290,
        51012180,
        51012254,
        51018412,
        51012419,
        51012333,
        51014454,
        51013357,
        51019019,
        51016535,
        51014653,
        51012934,
        51012280,
        51012471,
        51012579,
        51014614,
        51015564,
        51013917,
        51013431,
        51018517,
        51012582,
        51012322,
        51015565,
        51012868,
        51012196,
        51015112,
        51012336,
        51018085,
        51018156,
        51013111,
        51014054,
        51012423,
        51013059,
        51018089,
        51013265,
        51012202,
        51014373,
        51013454,
        51019050,
        51018679,
        51018081,
        51015482,
        51016808,
        51016699,
        51012739,
        51014998,
        51014417,
        51015803,
        51013581,
        51013248,
        51012219,
        51012852,
        51012235,
        51015229,
        51014063,
        51013630,
        51016928,
        51012285,
        51014685,
        51012758,
        51018174,
        51018019,
        51013238,
        51012528,
        51017535,
        51014038,
        51013705,
        51018030,
        51013652,
        51018050,
        51015149,
        51014414,
        51014201,
        51017790,
        51013623,
        51013828,
        51012926,
        51013115,
        51013321
      ],
      "score": 1329,
      "text": "<a href=\"https:&#x2F;&#x2F;www.bbc.com&#x2F;news&#x2F;live&#x2F;c6y9948vyq7xt\" rel=\"nofollow\">https:&#x2F;&#x2F;www.bbc.com&#x2F;news&#x2F;live&#x2F;c6y9948vyq7xt</a><p><a href=\"https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;12&#x2F;21&#x2F;science&#x2F;live-news&#x2F;spacex-starship-flight-16-double-catch-attempt\" rel=\"nofollow\">https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;12&#x2F;21&#x2F;science&#x2F;live-news&#x2F;spacex-star...</a><p><i>Starship Flight 16</i> - <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50997451\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50997451</a> (135 comments)",
      "time": 1797968786,
      "title": "Starship Caught",
      "type": "story",
      "url": "https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt"
    },
    {
      "by": "surprisetalk",
      "descendants": 81,
      "id": 51008888,
      "kids": [
        51013462,
        51019127,
        51018161,
        51013478,
        51012962,
        51018623,
        51018683,
        51016622,
        51014840,
        51016681,
        51013826,
        51013366,
        51013874,
        51018371,
        51015327,
        51018991,
        51019000,
        51016866,
        51015595,
        51014709,
        51016955,
        51015233,
        51012726,
        51016606,
        51018689,
        51017286,
        51014016,
        51017889,
        51015500
      ],
      "score": 692,
      "text": "Friendly reminder: You can influence what appears on the HN frontpage.<p>Use the &quot;upvote&quot; triangle button next to any story to boost its points. The &#x2F;newest page is the best place to catch stories early.<p>[0] <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;newest\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;newest</a><p>There are no &quot;downvote&quot; buttons on stories, but you can promote content that you personally prefer.<p>If there are no interesting stories on &#x2F;newest, consider sharing some on &#x2F;submit.<p>[1] <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;submit\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;submit</a>",
      "time": 1797956161,
      "title": "Tell HN: Upvote interesting stories on /newest",
      "type": "story"
    },
    {
      "by": "notfried",
      "descendants": 280,
      "id": 51008586,
      "kids": [
        51011033,
        51009538,
        51009745,
        51009290,
        51008863,
        51010246,
        51009185,
        51010494,
        51010030,
        51009369,
        51009519,
        51009710,
        51009416,
        51009345,
        51011792,
        51014775,
        51010190,
        51009566,
        51011526,
        51009344,
        51014115,
        51014145,
        51011522,
        51009736,
        51016222,
        51010018,
        51011045,
        51011272,
        51009930,
        51017727,
        51009403,
        51014160,
        51009169,
        51011738,
        51012641,
        51010368,
        51010168,
        51010429,
        51010289,
        51009646,
        51018513,
        51010892,
        51009952,
        51010027,
        51009749,
        51009385,
        51018277,
        51012737,
        51013079,
        51010673,
        51010003,
        51009340,
        51009429
      ],
      "score": 1427,
      "time": 1797955089,
      "title": "Mistral Discovery: Frontier AI in the hands of scientists",
      "type": "story",
      "url": "https://mistral.ai/news/mistral-discovery/"
    },
    {
      "by": "Seattle3503",
      "descendants": 193,
      "id": 51012951,
      "kids": [
        51013427,
        51018301,
        51013164,
        51013406,
        51013441,
        51016393,
        51014989,
        51013351,
        51013872,
        51013207,
        51014818,
        51013965,
        51015673,
        51014290,
        51015571,
        51015552,
        51016396,
        51018210,
        51015799,
        51013290,
        51015670,
        51017858,
        51015952,
        51017202,
        51017029,
        51017650,
        51016284,
        51013163,
        51014338,
        51014496,
        51014970,
        51013276,
        51013220,
        51013778,
        51017303,
        51017893,
        51013250,
        51018299,
        51015515,
        51015363,
        51016424,
        51017203,
        51016652,
        51015634,
        51014244,
        51015117,
        51015052,
        51015567,
        51013939,
        51017338,
        51013785,
        51013718,
        51013192,
        51013479,
        51013173,
        51016961,
        51015679,
        51015912,
        51013301
      ],
      "score": 433,
      "time": 1797971611,
      "title": "OpenRouter Introduces \"Verified ZDR\"",
      "type": "story",
      "url": "https://openrouter.ai/blog/announcements/verified-zdr/"
    },
    {
      "by": "brushfoot",
      "descendants": 32,
      "id": 51016411,
      "kids": [
        51017216,
        51016583,
        51017892,
        51017927,
        51017441,
        51017980,
        51017192,
        51016654,
        51018686,
        51016864,
        51017835,
        51016784,
        51016976,
        51017495,
        51017481,
        51017503
      ],
      "score": 357,
      "text": "On December 8, the page said:<p>&gt; What sets us apart is we do not train large language models (LLMs) ourselves, so customers never need to worry that their data is used to train LLMs.<p><a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261208220914&#x2F;https:&#x2F;&#x2F;www.cloudflare.com&#x2F;trust-hub&#x2F;responsible-ai&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261208220914&#x2F;https:&#x2F;&#x2F;www.cloud...</a><p>By December 15 (the next archive.org snapshot), that sentence had been removed.<p><a href=\"https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261215162727&#x2F;https:&#x2F;&#x2F;www.cloudflare.com&#x2F;trust-hub&#x2F;responsible-ai&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;web.archive.org&#x2F;web&#x2F;20261215162727&#x2F;https:&#x2F;&#x2F;www.cloud...</a><p>Does anyone know what LLMs they&#x27;re now training on customers&#x27; data?",
      "time": 1797985683,
      "title": "Cloudflare's Responsible AI page stops saying they don't train LLMs on your data",
      "type": "story"
    },
    {
      "by": "perks_12",
      "descendants": 54,
      "id": 51014479,
      "kids": [
        51017115,
        51018739,
        51015895,
        51015899,
        51018295,
        51015651,
        51015427,
        51015509,
        51015774,
        51017083,
        51016925
      ],
      "score": 240,
      "time": 1797976953,
      "title": "Mistral launching new Max-Tier: $1.8k in Vibe usage",
      "type": "story",
      "url": "https://mistral.ai/pricing/"
    },
    {
      "by": "hn_acker",
      "descendants": 99,
      "id": 50998293,
      "kids": [
        51013305,
        51014008,
        51013110,
        51017750,
        51013490,
        51012973,
        51017105
      ],
      "score": 401,
      "text": "See also <a href=\"https:&#x2F;&#x2F;blog.archive.org&#x2F;2026&#x2F;12&#x2F;21&#x2F;internet-archive-welcomes-governor-hochuls-veto-of-stealth-crawler-legislation&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;blog.archive.org&#x2F;2026&#x2F;12&#x2F;21&#x2F;internet-archive-welcome...</a>",
      "time": 1797891096,
      "title": "New York governor vetoes threat to the open web",
      "type": "story",
      "url": "https://www.eff.org/deeplinks/2026/12/victory-ny-gov-hochul-vetoes-threat-open-web"
    },
    {
      "by": "todsacerdoti",
      "descendants": 14,
      "id": 50984879,
      "kids": [
        51019112,
        51018967,
        50985084,
        51018831,
        50985643,
        51018878,
        51019022,
        51018798,
        51019006
      ],
      "score": 37,
      "time": 1797822302,
      "title": "We're probably looking at the end of running \"stable versions\"",
      "type": "story",
      "url": "https://utcc.utoronto.ca/~cks/space/blog/sysadmin/StableVersionsLikelyNoMore"
    },
    {
      "by": "iamronaldo",
      "descendants": 124,
      "id": 51017091,
      "kids": [
        51017518,
        51017461,
        51018435,
        51018401,
        51019118,
        51017639,
        51017236,
        51017747,
        51017408,
        51017556,
        51019086,
        51017627,
        51018293,
        51017752,
        51017581,
        51017634,
        51017672,
        51017238,
        51017681,
        51017169,
        51017366,
        51017391,
        51017700,
        51018131,
        51017459,
        51017782,
        51017374,
        51017386,
        51017962,
        51018688,
        51018784,
        51018507,
        51017217,
        51018726,
        51018187,
        51017335,
        51018372,
        51018369,
        51017569,
        51017167,
        51017649,
        51017663,
        51018306,
        51017792,
        51017903,
        51017715
      ],
      "score": 481,
      "time": 1797990163,
      "title": "Clint Eastwood has died",
      "type": "story",
      "url": "https://www.nytimes.com/2026/12/22/movies/clint-eastwood-dead.html"
    },
    {
      "by": "xnx",
      "descendants": 158,
      "id": 51012173,
      "kids": [
        51014214,
        51016295,
        51017420,
        51015942,
        51018668,
        51018064,
        51017409,
        51013870,
        51014910,
        51013647,
        51018561,
        51015612,
        51014275,
        51014738,
        51017077,
        51015953,
        51017967,
        51015410,
        51013334,
        51018144,
        51016678,
        51017368,
        51016414,
        51014107,
        51016165,
        51013932,
        51016193,
        51014638,
        51014721,
        51015023,
        51015475,
        51018008,
        51015397,
        51015746
      ],
      "score": 354,
      "time": 1797968855,
      "title": "Google got Gemini back to the frontier",
      "type": "story",
      "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/"
    },
    {
      "by": "gmays",
      "descendants": 24,
      "id": 51017768,
      "kids": [
        51018233,
        51019076,
        51019151,
        51018637,
        51018586,
        51018890,
        51018849
      ],
      "score": 66,
      "time": 1797994749,
      "title": "The bitter lesson is still upon us",
      "type": "story",
      "url": "https://plicara.ai/essays/bitter-lesson-still-upon-us/"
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
      "title": "The Rising Cost of Securing hyper",
      "url": "https://seanmonstar.com/blog/rising-cost-of-hyper-security/",
      "score": 69,
      "comments": 16,
      "tags": [
        "rust",
        "security"
      ],
      "id": "pejtxv"
    },
    {
      "title": "AI in programming languages theory: a position paper",
      "url": "https://www.irif.fr/~scherer/ai/position-paper/ai-position-paper.pdf",
      "score": 45,
      "comments": 24,
      "tags": [
        "ai",
        "pdf",
        "plt"
      ],
      "id": "azcrgi"
    },
    {
      "title": "Spritely Goblins v0.19.0: End-to-end encrypted relays",
      "url": "https://spritely.institute/news/spritely-goblins-v0-19-0-end-to-end-encrypted-relays.html",
      "score": 27,
      "comments": 2,
      "tags": [
        "networking"
      ],
      "id": "ykqvgb"
    },
    {
      "title": "Apple has a private CSS property to add Liquid Glass effects to web content",
      "url": "https://alastair.is/apple-has-a-private-css-property-to-add-liquid-glass-effects-to-web-content/",
      "score": 83,
      "comments": 23,
      "tags": [
        "css"
      ],
      "id": "xl2iuk"
    },
    {
      "title": "Investigating Pangram's false positives and building my own AI detector",
      "url": "https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/",
      "score": 38,
      "comments": 9,
      "tags": [
        "ai"
      ],
      "id": "efuanp"
    },
    {
      "title": "why c can get away with incomplete arrays being a \"real type\" but hare can't",
      "url": "https://sebsite.pw/w/20260910-incompletearrays.html",
      "score": 2,
      "comments": 1,
      "tags": [
        "c",
        "plt"
      ],
      "id": "ydk2zi"
    },
    {
      "title": "Farewell ETAOIN SHRDLU – The last day of hot metal typesetting at the NYT (1978)",
      "url": "https://vimeo.com/127605643",
      "score": 16,
      "comments": 2,
      "tags": [
        "historical"
      ],
      "id": "c3miur"
    },
    {
      "title": "The Joy of Missing Out",
      "url": "https://luminousmen.com/post/the-joy-of-missing-out/",
      "score": 40,
      "comments": 11,
      "tags": [
        "philosophy"
      ],
      "id": "givqzm"
    },
    {
      "title": "Executable PNGs for bare-metal Piet programs",
      "url": "https://goliath32.com/blog/piet.html",
      "score": 3,
      "comments": 0,
      "tags": [
        "art",
        "osdev"
      ],
      "id": "zlmtd2"
    },
    {
      "title": "2027 will be a pivotal year for Rust",
      "url": "https://smallcultfollowing.com/babysteps/blog/2026/12/21/reflecting-on-2026/",
      "score": 12,
      "comments": 19,
      "tags": [
        "rust"
      ],
      "id": "mywfba"
    }
  ]
}
```

