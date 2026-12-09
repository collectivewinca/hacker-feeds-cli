# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-09 06:32:07 UTC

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
      "title": "Nano Banana is back, with everything you asked for and even more!",
      "description": "Every time I talk about Nano Banana on stage or scroll through your comments, I hear the same...",
      "url": "https://dev.to/googleai/nano-banana-is-back-with-everything-you-asked-for-and-even-more-3d6l",
      "tags": "gemini, nanobanana, ai, tutorial",
      "reactions": 30,
      "comments": 0,
      "reading_time": 18,
      "author": "giom_v"
    },
    {
      "title": "The latent heat of developer tools",
      "description": "Switching out parts in your developer stack can be expensive. Sure, agentic coding makes it faster...",
      "url": "https://blog.mlh.com/the-latent-heat-of-developer-tools-529b",
      "tags": "devtools, devrel, productivity, programming",
      "reactions": 32,
      "comments": 6,
      "reading_time": 5,
      "author": "matthewrevell"
    },
    {
      "title": "Rebuilding Amplify for a World Where Everybody Builds",
      "description": "The new Amplify makes it simpler to go from code to live on AWS.  I have worked on Amplify for the...",
      "url": "https://dev.to/aspittel/rebuilding-amplify-for-a-world-where-everybody-builds-1806",
      "tags": "frontend, ai, webdev, javascript",
      "reactions": 22,
      "comments": 3,
      "reading_time": 5,
      "author": "aspittel"
    },
    {
      "title": "Reuse, Recreate, or Clone? Give Each Browser AI Task the Right Session",
      "description": "Two event briefs pass through the same browser AI feature. The first mentions a venue and date. The...",
      "url": "https://dev.to/gde/reuse-recreate-or-clone-give-each-browser-ai-task-the-right-session-5a5k",
      "tags": "ai, webdev, typescript, performance",
      "reactions": 27,
      "comments": 32,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-540d",
      "tags": "top7, discuss",
      "reactions": 64,
      "comments": 12,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Agents on Constrained Deployments: Gemma 4 E2B on a 4 GB GTX 1650 Ti",
      "description": "Gemma 4 E2B on a 4 GB laptop GTX 1650 Ti answered the same tool-calling tasks as on an 8 GB RTX 3050, level in five of six settings. Thinking on with a new conversation per task reached 322 of 500, against 323 on the 3050, at 2.03x the time.",
      "url": "https://dev.to/gde/agents-on-constrained-deployments-gemma-4-e2b-on-a-4-gb-gtx-1650-ti-3h7k",
      "tags": "gemma, llm, agents, ai",
      "reactions": 21,
      "comments": 0,
      "reading_time": 12,
      "author": "xbill"
    },
    {
      "title": "Why Your AGENTS.md Rots: The 9.87% Reflex Ceiling, the D < N * C Law, and Keeping Agent Guardrails Fresh After Compaction",
      "description": "Answering the toughest engineering questions from Part 5: why prose rules still lose 9.87% of the time, the D < N * C crossover law for deterministic locks, garbage-collecting stale scars with Turn-2 probes, and surviving context compaction and anchoring.",
      "url": "https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4",
      "tags": "ai, programming, architecture, softwareengineering",
      "reactions": 39,
      "comments": 80,
      "reading_time": 17,
      "author": "randalschwartz"
    },
    {
      "title": "Gemma 4 E2B on an Intel Iris Xe Laptop: Vulkan, SYCL, OpenVINO or the CPU?",
      "description": "llama.cpp has three ways onto an Intel integrated GPU: Vulkan, SYCL and OpenVINO. On a Core i5-1335U laptop with 8 GiB of RAM, Vulkan and OpenVINO read prompts at about 360 tokens a second and generate at about 20.7, SYCL trails both. Serve on Vulkan: across three 13th-generation laptops the GPU reads prompts 3.66x to 5.22x faster than the CPU and generates at 0.77x to 1.18x the CPU's speed.",
      "url": "https://dev.to/gde/gemma-4-e2b-on-an-intel-iris-xe-laptop-vulkan-sycl-openvino-or-the-cpu-437f",
      "tags": "gemma, intel, vulkan, llm",
      "reactions": 19,
      "comments": 0,
      "reading_time": 15,
      "author": "xbill"
    },
    {
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 129,
      "comments": 83,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "GKE across two regions: two failover layers, each with its own job",
      "description": "A multi-cluster Gateway for traffic from clients, Istio ambient multi-cluster for traffic between services. Each layer measured on its own, then together with a database failover, a zone loss and a region with no nodes.",
      "url": "https://dev.to/gde/gke-across-two-regions-two-failover-layers-each-with-its-own-job-21km",
      "tags": "googlecloud, kubernetes, devops, architecture",
      "reactions": 15,
      "comments": 0,
      "reading_time": 17,
      "author": "migas_moreno"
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
      "author": "tt-a1i",
      "repo": "archify",
      "avatar": "https://github.com/tt-a1i.png",
      "repo_link": "https://github.com/tt-a1i/archify",
      "desc": "Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7377,
      "added_stars": 4283,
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
      "author": "coreyhaines31",
      "repo": "marketingskills",
      "avatar": "https://github.com/coreyhaines31.png",
      "repo_link": "https://github.com/coreyhaines31/marketingskills",
      "desc": "Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9703,
      "added_stars": 1484,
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
          "username": "aaronbeashel",
          "href": "https://github.com/aaronbeashel",
          "avatar": "https://avatars.githubusercontent.com/u/93219218"
        },
        {
          "username": "FekyBaz",
          "href": "https://github.com/FekyBaz",
          "avatar": "https://avatars.githubusercontent.com/u/97516177"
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
      "forks": 46822,
      "added_stars": 5277,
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
      "author": "eslint",
      "repo": "eslint",
      "avatar": "https://github.com/eslint.png",
      "repo_link": "https://github.com/eslint/eslint",
      "desc": "Find and fix problems in your JavaScript code.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5229,
      "added_stars": 71,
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
      "author": "greensock",
      "repo": "GSAP",
      "avatar": "https://github.com/greensock.png",
      "repo_link": "https://github.com/greensock/GSAP",
      "desc": "GSAP (GreenSock Animation Platform): high-performance JavaScript animation for anything JavaScript can touch. 100% free, including every plugin.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2550,
      "added_stars": 420,
      "builtBy": [
        {
          "username": "jackdoyle",
          "href": "https://github.com/jackdoyle",
          "avatar": "https://avatars.githubusercontent.com/u/2389714"
        },
        {
          "username": "PeterDaveHello",
          "href": "https://github.com/PeterDaveHello",
          "avatar": "https://avatars.githubusercontent.com/u/3691490"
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
      "forks": 3302,
      "added_stars": 1143,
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
      "author": "yuaotian",
      "repo": "antigravity-proxy",
      "avatar": "https://github.com/yuaotian.png",
      "repo_link": "https://github.com/yuaotian/antigravity-proxy",
      "desc": "🚀 Transparent proxy injector for Antigravity. Force SOCKS5/HTTP proxy without TUN mode on Windows. | 专为 Antigravity 打造的免 TUN 强制代理工具，支持 DLL 注入与进程流量劫持。",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 418,
      "added_stars": 483,
      "builtBy": [
        {
          "username": "yuaotian",
          "href": "https://github.com/yuaotian",
          "avatar": "https://avatars.githubusercontent.com/u/50616060"
        },
        {
          "username": "Thankyou-Cheems",
          "href": "https://github.com/Thankyou-Cheems",
          "avatar": "https://avatars.githubusercontent.com/u/78412531"
        },
        {
          "username": "Sacilave",
          "href": "https://github.com/Sacilave",
          "avatar": "https://avatars.githubusercontent.com/u/68949948"
        },
        {
          "username": "GarGarfie",
          "href": "https://github.com/GarGarfie",
          "avatar": "https://avatars.githubusercontent.com/u/38947768"
        }
      ]
    },
    {
      "author": "michael-denyer",
      "repo": "pstack-claude",
      "avatar": "https://github.com/michael-denyer.png",
      "repo_link": "https://github.com/michael-denyer/pstack-claude",
      "desc": "Antigravity, Claude Code, Codex, Copilot, DeepSeek Harness, Gemini, Grok Build, Kimi Code, MiniMax Code, Muse, OMP, OpenCode, Pi, Prime Agent, etc versions of Poteto's pstack. Rigorous agent workflows with Cursor primitives translated for other harnesses.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 526,
      "added_stars": 293,
      "builtBy": [
        {
          "username": "michael-denyer",
          "href": "https://github.com/michael-denyer",
          "avatar": "https://avatars.githubusercontent.com/u/97485362"
        },
        {
          "username": "EthanYoQ",
          "href": "https://github.com/EthanYoQ",
          "avatar": "https://avatars.githubusercontent.com/u/257484394"
        },
        {
          "username": "xinlihhh",
          "href": "https://github.com/xinlihhh",
          "avatar": "https://avatars.githubusercontent.com/u/55299417"
        },
        {
          "username": "donbeave",
          "href": "https://github.com/donbeave",
          "avatar": "https://avatars.githubusercontent.com/u/139017"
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
      "title": "Be Honest: How Much of Your Code Did AI Write in 2026? (I Asked a Room Full of Developers First)",
      "description": "Last week I went to a tech meetup in London. You know the type. Free pizza, lanyards, a talk you half...",
      "url": "https://dev.to/maame-codes/be-honest-how-much-of-your-code-did-ai-write-in-2026-i-asked-a-room-full-of-developers-first-58n1",
      "tags": "discuss, ai, career, watercooler",
      "reactions": 114,
      "comments": 82,
      "reading_time": 3,
      "author": "maame-codes"
    },
    {
      "title": "The Third Cup: 30 Seconds to Write, 3 Hours to Debug",
      "description": "Everyone says anyone can code now. Nobody talks about what happens 20 minutes later, when the app...",
      "url": "https://dev.to/thethirdcup/the-third-cup-30-seconds-to-write-3-hours-to-debug-32om",
      "tags": "discuss, ai, productivity, beginners",
      "reactions": 62,
      "comments": 50,
      "reading_time": 5,
      "author": "acatnigh"
    },
    {
      "title": "Why my developer agent never runs tests, and the rules that keep it on task",
      "description": "The developer agent never runs the tests. It builds the whole ticket, checks its diff for stubs, hands the change to QA, and stops with BLOCKED after the same…",
      "url": "https://dev.to/shubham399/why-my-developer-agent-never-runs-tests-and-the-rules-that-keep-it-on-task-4odg",
      "tags": "ai, programming, agents, productivity",
      "reactions": 3,
      "comments": 6,
      "reading_time": 9,
      "author": "shubham399"
    },
    {
      "title": "What's the One Thing You Never Let AI Touch in Your Codebase?",
      "description": "Let's play a game. 🎮 Imagine your AI assistant has full access to your repo. It's fast, it's...",
      "url": "https://dev.to/harsh2644/whats-the-one-thing-you-never-let-ai-touch-in-your-codebase-ken",
      "tags": "discuss, ai, programming, career",
      "reactions": 38,
      "comments": 57,
      "reading_time": 4,
      "author": "harsh2644"
    },
    {
      "title": "32 security fixes landed in the MCP reference servers. Check which version your agent actually runs",
      "description": "On December 5, the Model Context Protocol project shipped release v2.7.0 of its reference servers....",
      "url": "https://dev.to/redliolabs/32-security-fixes-landed-in-the-mcp-reference-servers-check-which-version-your-agent-actually-runs-cmo",
      "tags": "mcp, security, ai, node",
      "reactions": 1,
      "comments": 5,
      "reading_time": 5,
      "author": "redliolabs"
    },
    {
      "title": "The conversation is the attack surface. At re:Invent it was the feature.",
      "description": "What you'll get out of this   In about 6 minutes, you'll walk away with:    What it was like...",
      "url": "https://dev.to/trcollinson/the-conversation-is-the-attack-surface-at-reinvent-it-was-the-feature-2ggd",
      "tags": "aws, ai, security, devops",
      "reactions": 2,
      "comments": 12,
      "reading_time": 6,
      "author": "trcollinson"
    },
    {
      "title": "2 Database Mistakes in AI-Generated Code, Measured in SSMS",
      "description": "AI coding assistants write SQL that works. The problem is that it works on a test table with 15 rows,...",
      "url": "https://dev.to/alfat_dev/2-database-mistakes-in-ai-generated-code-measured-in-ssms-p2b",
      "tags": "sqlserver, ai, database, performance",
      "reactions": 5,
      "comments": 0,
      "reading_time": 4,
      "author": "alfat_dev"
    },
    {
      "title": "The cache key was right. The tenant was not in it.",
      "description": "The product is a reporting tool. Customers build dashboards, save reports, and get them by email...",
      "url": "https://dev.to/hackboxvicky/the-cache-key-was-right-the-tenant-was-not-in-it-27ia",
      "tags": "security, ai, webdev, testing",
      "reactions": 0,
      "comments": 1,
      "reading_time": 7,
      "author": "hackboxvicky"
    },
    {
      "title": "NVIDIA's fiscal 2024 EPS is $11.93 in one SEC filing and $1.19 in the next",
      "description": "I was checking what an agent should say when someone asks for NVIDIA's diluted EPS in fiscal 2024....",
      "url": "https://dev.to/shai_solomon_7ef3aea6e943/nvidias-fiscal-2024-eps-is-1193-in-one-sec-filing-and-119-in-the-next-1bap",
      "tags": "ai, api, fintech, datascience",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "shai_solomon_7ef3aea6e943"
    },
    {
      "title": "Steering AI agents in practice: where it runs, the exact command, and the human gate",
      "description": "The last part, and the concrete one: one git worktree per task, the real claude -p command with a budget cap, criteria ticked only with a test, a three-colour queue, and only a human merges. With my real numbers: 22 of 25, and a $0.95 cap that stopped a run at $0.96.",
      "url": "https://dev.to/butterngo/steering-ai-agents-in-practice-where-it-runs-the-exact-command-and-the-human-gate-3kc8",
      "tags": "ai, llm, agents, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "butterngo"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "droidjj",
      "descendants": 56,
      "id": 50818064,
      "kids": [
        50818670,
        50818184,
        50818647,
        50818459,
        50818233,
        50818086,
        50818510,
        50818208,
        50818540,
        50818788,
        50818364,
        50818673,
        50818498,
        50818240,
        50819087,
        50818205,
        50818215,
        50818481
      ],
      "score": 178,
      "time": 1796787024,
      "title": "Anneal – Formal verification for Rust programs in Lean 4",
      "type": "story",
      "url": "https://github.com/google/anneal"
    },
    {
      "by": "ollin",
      "descendants": 479,
      "id": 50810966,
      "kids": [
        50811205,
        50812110,
        50811996,
        50811215,
        50812346,
        50811533,
        50811304,
        50811675,
        50811542,
        50816842,
        50811535,
        50811111,
        50818330,
        50812424,
        50812111,
        50817015,
        50813686,
        50813478,
        50811520,
        50816341,
        50813499,
        50816520,
        50813580,
        50812668,
        50812064,
        50814629,
        50818902,
        50814226,
        50815350,
        50815571,
        50815403,
        50816286,
        50816701,
        50811101,
        50812880,
        50811960,
        50813593,
        50816479,
        50813840,
        50814060,
        50811146,
        50813370,
        50814162,
        50811193,
        50811295,
        50811222,
        50813932,
        50811167,
        50815773,
        50815020,
        50812442,
        50811284,
        50813821,
        50812163,
        50817845,
        50814428,
        50813200,
        50811810,
        50811366,
        50811319,
        50811088,
        50812618,
        50811513,
        50811065,
        50812161,
        50817559,
        50811317,
        50818499,
        50818797,
        50813094,
        50811280,
        50811494,
        50814227,
        50816249,
        50812944,
        50812472,
        50811759,
        50812233,
        50811862,
        50811125
      ],
      "score": 975,
      "time": 1796749435,
      "title": "Nano Banana 3",
      "type": "story",
      "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
    },
    {
      "by": "greenchair",
      "descendants": 15,
      "id": 50778583,
      "kids": [
        50819035,
        50818938,
        50818980,
        50818924,
        50819156,
        50818852,
        50819014,
        50819140
      ],
      "score": 39,
      "time": 1796509719,
      "title": "Windows Subsystem for macOS",
      "type": "story",
      "url": "https://github.com/mxhm11cr/WSM"
    },
    {
      "by": "tech234a",
      "descendants": 12,
      "id": 50771154,
      "kids": [
        50818339,
        50818379,
        50818880,
        50818543
      ],
      "score": 81,
      "time": 1796455602,
      "title": "Chrome switched config signing from P-256 to hybrid post-quantum MLDSA and P-256",
      "type": "story",
      "url": "https://twitter.com/paulmillr/status/2129049156719427881"
    },
    {
      "by": "tptacek",
      "descendants": 110,
      "id": 50813672,
      "kids": [
        50817008,
        50816123,
        50818930,
        50816836,
        50818004,
        50817517,
        50815187,
        50818414,
        50816487,
        50814744,
        50814861,
        50816537,
        50813906,
        50816079,
        50816596,
        50815190,
        50814870,
        50814924,
        50818962,
        50817690,
        50815686,
        50817158,
        50817216,
        50816961,
        50817920,
        50814954,
        50818308,
        50815604,
        50818945,
        50815881
      ],
      "score": 300,
      "time": 1796759850,
      "title": "Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad",
      "type": "story",
      "url": "https://web.eecs.umich.edu/~paulgrub/essay.html"
    },
    {
      "by": "encyclopedism",
      "descendants": 542,
      "id": 50809071,
      "kids": [
        50817539,
        50815185,
        50810384,
        50809857,
        50818856,
        50809601,
        50809552,
        50818971,
        50810276,
        50810294,
        50816427,
        50810886,
        50816169,
        50810770,
        50812691,
        50809536,
        50812802,
        50812959,
        50810270,
        50813900,
        50809542,
        50811981,
        50810946,
        50813063,
        50810990,
        50810233,
        50818991,
        50814735,
        50809884,
        50809834,
        50814604,
        50810134,
        50815351,
        50814893,
        50816928,
        50810172,
        50811470,
        50809813,
        50814621,
        50809633,
        50809531,
        50816564,
        50810073,
        50817292,
        50814342,
        50809788,
        50810705,
        50809670,
        50809927,
        50810870,
        50815702,
        50809796
      ],
      "score": 794,
      "time": 1796741333,
      "title": "On Donald Knuth’s lecture “Claude and The Art of Computer Programming”",
      "type": "story",
      "url": "https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end"
    },
    {
      "by": "lnivlac",
      "descendants": 88,
      "id": 50813095,
      "kids": [
        50814371,
        50814045,
        50814573,
        50815302,
        50817161,
        50817067,
        50816534,
        50815163,
        50813408,
        50815279,
        50814078,
        50816236,
        50815878,
        50816480,
        50815485,
        50816130,
        50813497,
        50813428,
        50813779,
        50815591,
        50814343
      ],
      "score": 364,
      "time": 1796757550,
      "title": "Vega",
      "type": "story",
      "url": "https://www.nianticspatial.com/blog/vega"
    },
    {
      "by": "vinhnx",
      "descendants": 141,
      "id": 50810899,
      "kids": [
        50813561,
        50811850,
        50814578,
        50813032,
        50813123,
        50812628,
        50812633,
        50817800,
        50812741,
        50814635,
        50815242,
        50818387,
        50812946,
        50812408,
        50814251,
        50818130,
        50815344,
        50813401,
        50815613,
        50812360,
        50816232,
        50813219,
        50812102,
        50813958,
        50818584,
        50818378,
        50815096,
        50812448,
        50811757
      ],
      "score": 401,
      "time": 1796749216,
      "title": "State of AI, 2026",
      "type": "story",
      "url": "https://openrouter.ai/state-of-ai/2026"
    },
    {
      "by": "bryanrasmussen",
      "descendants": 4,
      "id": 50782476,
      "kids": [
        50818829,
        50819031
      ],
      "score": 45,
      "time": 1796550205,
      "title": "Lapis Lazuli Found in Japan for First Time in Niigata",
      "type": "story",
      "url": "https://japan-forward.com/lapis-lazuli-niigata-itoigawa-first-discovery/"
    },
    {
      "by": "mr_person",
      "descendants": 0,
      "id": 50818260,
      "kids": [
        50818886
      ],
      "score": 15,
      "time": 1796789102,
      "title": "Daemonless.io: Over 160 native FreeBSD OCI containers",
      "type": "story",
      "url": "https://daemonless.io/"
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
      "by": "droidjj",
      "descendants": 56,
      "id": 50818064,
      "kids": [
        50818670,
        50818184,
        50818647,
        50818459,
        50818233,
        50818086,
        50818510,
        50818208,
        50818540,
        50818788,
        50818364,
        50818673,
        50818498,
        50818240,
        50819087,
        50818205,
        50818215,
        50818481
      ],
      "score": 178,
      "time": 1796787024,
      "title": "Anneal – Formal verification for Rust programs in Lean 4",
      "type": "story",
      "url": "https://github.com/google/anneal"
    },
    {
      "by": "ollin",
      "descendants": 479,
      "id": 50810966,
      "kids": [
        50811205,
        50812110,
        50811996,
        50811215,
        50812346,
        50811533,
        50811304,
        50811675,
        50811542,
        50816842,
        50811535,
        50811111,
        50818330,
        50812424,
        50812111,
        50817015,
        50813686,
        50813478,
        50811520,
        50816341,
        50813499,
        50816520,
        50813580,
        50812668,
        50812064,
        50814629,
        50818902,
        50814226,
        50815350,
        50815571,
        50815403,
        50816286,
        50816701,
        50811101,
        50812880,
        50811960,
        50813593,
        50816479,
        50813840,
        50814060,
        50811146,
        50813370,
        50814162,
        50811193,
        50811295,
        50811222,
        50813932,
        50811167,
        50815773,
        50815020,
        50812442,
        50811284,
        50813821,
        50812163,
        50817845,
        50814428,
        50813200,
        50811810,
        50811366,
        50811319,
        50811088,
        50812618,
        50811513,
        50811065,
        50812161,
        50817559,
        50811317,
        50818499,
        50818797,
        50813094,
        50811280,
        50811494,
        50814227,
        50816249,
        50812944,
        50812472,
        50811759,
        50812233,
        50811862,
        50811125
      ],
      "score": 975,
      "time": 1796749435,
      "title": "Nano Banana 3",
      "type": "story",
      "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
    },
    {
      "by": "greenchair",
      "descendants": 15,
      "id": 50778583,
      "kids": [
        50819035,
        50818938,
        50818980,
        50818924,
        50819156,
        50818852,
        50819014,
        50819140
      ],
      "score": 39,
      "time": 1796509719,
      "title": "Windows Subsystem for macOS",
      "type": "story",
      "url": "https://github.com/mxhm11cr/WSM"
    },
    {
      "by": "tech234a",
      "descendants": 12,
      "id": 50771154,
      "kids": [
        50818339,
        50818379,
        50818880,
        50818543
      ],
      "score": 81,
      "time": 1796455602,
      "title": "Chrome switched config signing from P-256 to hybrid post-quantum MLDSA and P-256",
      "type": "story",
      "url": "https://twitter.com/paulmillr/status/2129049156719427881"
    },
    {
      "by": "tptacek",
      "descendants": 110,
      "id": 50813672,
      "kids": [
        50817008,
        50816123,
        50818930,
        50816836,
        50818004,
        50817517,
        50815187,
        50818414,
        50816487,
        50814744,
        50814861,
        50816537,
        50813906,
        50816079,
        50816596,
        50815190,
        50814870,
        50814924,
        50818962,
        50817690,
        50815686,
        50817158,
        50817216,
        50816961,
        50817920,
        50814954,
        50818308,
        50815604,
        50818945,
        50815881
      ],
      "score": 300,
      "time": 1796759850,
      "title": "Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad",
      "type": "story",
      "url": "https://web.eecs.umich.edu/~paulgrub/essay.html"
    },
    {
      "by": "encyclopedism",
      "descendants": 542,
      "id": 50809071,
      "kids": [
        50817539,
        50815185,
        50810384,
        50809857,
        50818856,
        50809601,
        50809552,
        50818971,
        50810276,
        50810294,
        50816427,
        50810886,
        50816169,
        50810770,
        50812691,
        50809536,
        50812802,
        50812959,
        50810270,
        50813900,
        50809542,
        50811981,
        50810946,
        50813063,
        50810990,
        50810233,
        50818991,
        50814735,
        50809884,
        50809834,
        50814604,
        50810134,
        50815351,
        50814893,
        50816928,
        50810172,
        50811470,
        50809813,
        50814621,
        50809633,
        50809531,
        50816564,
        50810073,
        50817292,
        50814342,
        50809788,
        50810705,
        50809670,
        50809927,
        50810870,
        50815702,
        50809796
      ],
      "score": 794,
      "time": 1796741333,
      "title": "On Donald Knuth’s lecture “Claude and The Art of Computer Programming”",
      "type": "story",
      "url": "https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end"
    },
    {
      "by": "lnivlac",
      "descendants": 88,
      "id": 50813095,
      "kids": [
        50814371,
        50814045,
        50814573,
        50815302,
        50817161,
        50817067,
        50816534,
        50815163,
        50813408,
        50815279,
        50814078,
        50816236,
        50815878,
        50816480,
        50815485,
        50816130,
        50813497,
        50813428,
        50813779,
        50815591,
        50814343
      ],
      "score": 364,
      "time": 1796757550,
      "title": "Vega",
      "type": "story",
      "url": "https://www.nianticspatial.com/blog/vega"
    },
    {
      "by": "vinhnx",
      "descendants": 141,
      "id": 50810899,
      "kids": [
        50813561,
        50811850,
        50814578,
        50813032,
        50813123,
        50812628,
        50812633,
        50817800,
        50812741,
        50814635,
        50815242,
        50818387,
        50812946,
        50812408,
        50814251,
        50818130,
        50815344,
        50813401,
        50815613,
        50812360,
        50816232,
        50813219,
        50812102,
        50813958,
        50818584,
        50818378,
        50815096,
        50812448,
        50811757
      ],
      "score": 401,
      "time": 1796749216,
      "title": "State of AI, 2026",
      "type": "story",
      "url": "https://openrouter.ai/state-of-ai/2026"
    },
    {
      "by": "bryanrasmussen",
      "descendants": 4,
      "id": 50782476,
      "kids": [
        50818829,
        50819031
      ],
      "score": 45,
      "time": 1796550205,
      "title": "Lapis Lazuli Found in Japan for First Time in Niigata",
      "type": "story",
      "url": "https://japan-forward.com/lapis-lazuli-niigata-itoigawa-first-discovery/"
    },
    {
      "by": "mr_person",
      "descendants": 0,
      "id": 50818260,
      "kids": [
        50818886
      ],
      "score": 15,
      "time": 1796789102,
      "title": "Daemonless.io: Over 160 native FreeBSD OCI containers",
      "type": "story",
      "url": "https://daemonless.io/"
    },
    {
      "by": "Brajeshwar",
      "descendants": 105,
      "id": 50773150,
      "kids": [
        50818314,
        50818881,
        50814808,
        50817105,
        50814659,
        50815670,
        50814542,
        50815410,
        50818031,
        50817438,
        50816883
      ],
      "score": 143,
      "time": 1796476258,
      "title": "Why did big pharmaceutical companies abandon antibiotics?",
      "type": "story",
      "url": "https://www.construction-physics.com/p/why-did-big-pharmaceutical-companies"
    },
    {
      "by": "mpweiher",
      "descendants": 311,
      "id": 50806994,
      "kids": [
        50810460,
        50807306,
        50816221,
        50817376,
        50815649,
        50813525,
        50807258,
        50818629,
        50815898,
        50807240,
        50807699,
        50813167,
        50814374,
        50807266,
        50817450,
        50818020,
        50818645,
        50807275,
        50807252,
        50807384,
        50812915,
        50816983,
        50817378,
        50812855,
        50807611,
        50815632,
        50807881,
        50807459,
        50807664,
        50808576,
        50816484,
        50807282,
        50807386,
        50809685,
        50807424,
        50813148,
        50810085,
        50813907,
        50815066,
        50807412,
        50807294,
        50812559,
        50807564,
        50807544,
        50807533,
        50814416,
        50808491,
        50807372,
        50815343,
        50807269,
        50817192,
        50814856,
        50814102,
        50816270,
        50807590,
        50816560,
        50815574,
        50807287,
        50809490,
        50807562,
        50807554,
        50807472,
        50807260,
        50814822,
        50813315,
        50818987,
        50818620,
        50818406,
        50818402,
        50818292,
        50815531,
        50814510,
        50817599,
        50817296,
        50817147,
        50807488,
        50807806,
        50807310,
        50807249,
        50818427,
        50807417,
        50815674,
        50807242,
        50807446
      ],
      "score": 326,
      "time": 1796730209,
      "title": "Local LLM development is here?",
      "type": "story",
      "url": "https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/"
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
      "title": "Zig, C, Rust and Go: Which One for Which Job",
      "url": "https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/",
      "score": 31,
      "comments": 16,
      "tags": [
        "c",
        "go",
        "rust",
        "zig"
      ],
      "id": "3z3qdb"
    },
    {
      "title": "Making rustc faster with TPDE",
      "url": "https://technop.org/blog/tpde/",
      "score": 19,
      "comments": 3,
      "tags": [
        "performance",
        "rust"
      ],
      "id": "xtgdzi"
    },
    {
      "title": "Who compiled the compiler? Verifying the OCaml bootstrap",
      "url": "https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/",
      "score": 23,
      "comments": 0,
      "tags": [
        "ml",
        "plt"
      ],
      "id": "nx1gyj"
    },
    {
      "title": "Formatting code blocks in HTML",
      "url": "https://ratfactor.com/cards/html-code-blocks",
      "score": 16,
      "comments": 10,
      "tags": [
        "browsers",
        "web"
      ],
      "id": "1uvn7d"
    },
    {
      "title": "Anneal : Formal verification for Rust programs in Lean 4",
      "url": "https://anneal.rs/",
      "score": 14,
      "comments": 9,
      "tags": [
        "formalmethods"
      ],
      "id": "kyccuk"
    },
    {
      "title": "An open letter to web framework authors",
      "url": "https://open-letter-web-devs.stardustdb.com/",
      "score": 10,
      "comments": 9,
      "tags": [
        "performance",
        "web"
      ],
      "id": "cghdnp"
    },
    {
      "title": "Gödel’s letter to von Neumann (1956)",
      "url": "https://www.cs.cmu.edu/~cdm/resources/GoedelvonNeumann.pdf",
      "score": 40,
      "comments": 19,
      "tags": [
        "math",
        "pdf"
      ],
      "id": "7v6byd"
    },
    {
      "title": "Inside the Intel 8087 chip: logarithm algorithms",
      "url": "http://www.righto.com/2026/12/intel-8087-logarithm-microcode.html",
      "score": 11,
      "comments": 0,
      "tags": [
        "hardware",
        "historical",
        "reversing"
      ],
      "id": "g2hqby"
    },
    {
      "title": "The Tech Stack for My First Book",
      "url": "https://refactoringenglish.com/blog/tech-stack-first-book/",
      "score": 55,
      "comments": 28,
      "tags": [
        "programming"
      ],
      "id": "kffzv8"
    },
    {
      "title": "Finding a zero-day RCE in Zoom's custom video codec",
      "url": "https://mrbruh.com/zoom/",
      "score": 34,
      "comments": 3,
      "tags": [
        "security"
      ],
      "id": "8fy0mt"
    }
  ]
}
```

