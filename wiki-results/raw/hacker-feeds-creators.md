# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-02 06:36:02 UTC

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
      "title": "I didn't know what a \"git forge\" was until last month",
      "description": "We recently announced a partnership with Entire, the Git forge for agent-human collaboration.  Do you...",
      "url": "https://dev.to/jess/i-didnt-know-what-a-git-forge-was-until-last-month-2g0k",
      "tags": "ai, git",
      "reactions": 58,
      "comments": 7,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "The mental toll of working in tech",
      "description": "Hi folks! 👋 It's been a while since I last wrote here. As some of you may remember, some time ago I...",
      "url": "https://dev.to/klaudiagrz/the-mental-toll-of-working-in-tech-2m6k",
      "tags": "mentalhealth, discuss, career",
      "reactions": 157,
      "comments": 94,
      "reading_time": 7,
      "author": "klaudiagrz"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-5gfg",
      "tags": "top7, discuss",
      "reactions": 82,
      "comments": 36,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Deploying open-weight models to vLLM-TorchTPU on GKE",
      "description": "Recently, Google released TorchTPU and so I thought I'd put together a practical field guide for...",
      "url": "https://dev.to/gde/deploying-open-weight-models-to-vllm-torchtpu-on-gke-200g",
      "tags": "gke, vllm, torchtpu, tpu",
      "reactions": 18,
      "comments": 8,
      "reading_time": 3,
      "author": "glen_yu"
    },
    {
      "title": "What Does the MCP Apps 2.1 WebMCP Bridge Actually Expose?",
      "description": "An embedded MCP App can now encounter two tool surfaces: the tools it registers through the MCP Apps...",
      "url": "https://dev.to/gde/what-does-the-mcp-apps-21-webmcp-bridge-actually-expose-5aaa",
      "tags": "mcp, typescript, testing, webdev",
      "reactions": 31,
      "comments": 18,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Should you split your agent's brain from its hands?",
      "description": "Treat each agent as its own suspendable machine, or run its brain as a web service driving remote sandboxes. A guide to the trade-offs around guardrails, idle time, and state.",
      "url": "https://dev.to/googlecloud/should-you-split-your-agents-brain-from-its-hands-293d",
      "tags": "agents, ai, llm, security",
      "reactions": 16,
      "comments": 11,
      "reading_time": 13,
      "author": "eliasecchi"
    },
    {
      "title": "Prompt Pad: The Brain and the Workshop Behind Your AI Agent",
      "description": "When you build an AI agent, you're actually using two separate things, not one.  In this episode of...",
      "url": "https://blog.mlh.com/prompt-pad-the-brain-and-the-workshop-behind-your-ai-agent-359h",
      "tags": "ai, agents, llm, beginners",
      "reactions": 8,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "I Want to Become a Google Developer Expert. Here's My Plan.",
      "description": "Hi dev.to! I'm Sergi Olives, a problem solver who uses software development to make the world a bit...",
      "url": "https://dev.to/gdg/i-want-to-become-a-google-developer-expert-heres-my-plan-43e4",
      "tags": "webdev, ai, community, career",
      "reactions": 10,
      "comments": 7,
      "reading_time": 4,
      "author": "mraceituno"
    },
    {
      "title": "Zero Repeat Regressions: The Golden Metric & The Future of Agentic Trust",
      "description": "Why we don't code by majority vote, opening our 375-ticket empirical ledger (including what broke), Barry Boehm's $1 : $500 : $25,000 token defect curve, the 4-Layer Verification Stack that lets you ship languages you despise, and how four Dart scars caught a live bug in a Python flight recorder.",
      "url": "https://dev.to/gde/zero-repeat-regressions-the-golden-metric-the-future-of-agentic-trust-4857",
      "tags": "ai, programming, architecture, softwareengineering",
      "reactions": 42,
      "comments": 61,
      "reading_time": 19,
      "author": "randalschwartz"
    },
    {
      "title": "NYC: Escape the IVR at Twilio Assemble (Dec 8, Brooklyn)",
      "description": "If you're building AI agents in New York, this one's worth a weeknight.  Twilio Assemble, Twilio's...",
      "url": "https://dev.to/twilio/nyc-escape-the-ivr-at-twilio-assemble-dec-8-brooklyn-2dmb",
      "tags": "ai, events, nyc, agents",
      "reactions": 16,
      "comments": 0,
      "reading_time": 2,
      "author": "twiliodevs"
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
      "author": "Anil-matcha",
      "repo": "Open-Generative-AI",
      "avatar": "https://github.com/Anil-matcha.png",
      "repo_link": "https://github.com/Anil-matcha/Open-Generative-AI",
      "desc": "Uncensored AI Image & Video Generator — Free AI image & video generation studio with 800+ models (Flux, Midjourney, Kling, Sora, Veo). No content filters. Self-hosted, MIT licensed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7147,
      "added_stars": 1163,
      "builtBy": [
        {
          "username": "Anil-matcha",
          "href": "https://github.com/Anil-matcha",
          "avatar": "https://avatars.githubusercontent.com/u/4326215"
        },
        {
          "username": "jaiprasad04",
          "href": "https://github.com/jaiprasad04",
          "avatar": "https://avatars.githubusercontent.com/u/114457757"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "WhiteRaven11",
          "href": "https://github.com/WhiteRaven11",
          "avatar": "https://avatars.githubusercontent.com/u/95498438"
        },
        {
          "username": "NgoQuocViet2001",
          "href": "https://github.com/NgoQuocViet2001",
          "avatar": "https://avatars.githubusercontent.com/u/123613986"
        }
      ]
    },
    {
      "author": "DeanChensj",
      "repo": "jiangshan-map",
      "avatar": "https://github.com/DeanChensj.png",
      "repo_link": "https://github.com/DeanChensj/jiangshan-map",
      "desc": "江山时序 · 中国历史交互地图时间轴 (403 BCE – Present) | Interactive Historical Atlas of China across 18 dynasties, 200+ territory snapshots, ancient-to-modern place genealogy & classical poetry routes",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1212,
      "added_stars": 710,
      "builtBy": [
        {
          "username": "DeanChensj",
          "href": "https://github.com/DeanChensj",
          "avatar": "https://avatars.githubusercontent.com/u/9414763"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "mathieuwang",
          "href": "https://github.com/mathieuwang",
          "avatar": "https://avatars.githubusercontent.com/u/14016345"
        },
        {
          "username": "xcv58",
          "href": "https://github.com/xcv58",
          "avatar": "https://avatars.githubusercontent.com/u/503123"
        },
        {
          "username": "HEOJUNFO",
          "href": "https://github.com/HEOJUNFO",
          "avatar": "https://avatars.githubusercontent.com/u/100739943"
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
      "forks": 9317,
      "added_stars": 1384,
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
      "author": "jquery",
      "repo": "jquery",
      "avatar": "https://github.com/jquery.png",
      "repo_link": "https://github.com/jquery/jquery",
      "desc": "jQuery JavaScript Library",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 20632,
      "added_stars": 187,
      "builtBy": [
        {
          "username": "jeresig",
          "href": "https://github.com/jeresig",
          "avatar": "https://avatars.githubusercontent.com/u/1615"
        },
        {
          "username": "timmywil",
          "href": "https://github.com/timmywil",
          "avatar": "https://avatars.githubusercontent.com/u/192451"
        },
        {
          "username": "dmethvin",
          "href": "https://github.com/dmethvin",
          "avatar": "https://avatars.githubusercontent.com/u/157858"
        },
        {
          "username": "mgol",
          "href": "https://github.com/mgol",
          "avatar": "https://avatars.githubusercontent.com/u/1758366"
        },
        {
          "username": "jzaefferer",
          "href": "https://github.com/jzaefferer",
          "avatar": "https://avatars.githubusercontent.com/u/52585"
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
      "forks": 46162,
      "added_stars": 4580,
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
      "author": "sveltejs",
      "repo": "svelte",
      "avatar": "https://github.com/sveltejs.png",
      "repo_link": "https://github.com/sveltejs/svelte",
      "desc": "web development for the rest of us",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5995,
      "added_stars": 576,
      "builtBy": [
        {
          "username": "Rich-Harris",
          "href": "https://github.com/Rich-Harris",
          "avatar": "https://avatars.githubusercontent.com/u/1162160"
        },
        {
          "username": "dummdidumm",
          "href": "https://github.com/dummdidumm",
          "avatar": "https://avatars.githubusercontent.com/u/5968653"
        },
        {
          "username": "Conduitry",
          "href": "https://github.com/Conduitry",
          "avatar": "https://avatars.githubusercontent.com/u/16696352"
        },
        {
          "username": "trueadm",
          "href": "https://github.com/trueadm",
          "avatar": "https://avatars.githubusercontent.com/u/1519870"
        }
      ]
    },
    {
      "author": "louislam",
      "repo": "uptime-kuma",
      "avatar": "https://github.com/louislam.png",
      "repo_link": "https://github.com/louislam/uptime-kuma",
      "desc": "A fancy self-hosted monitoring tool",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 8897,
      "added_stars": 306,
      "builtBy": [
        {
          "username": "louislam",
          "href": "https://github.com/louislam",
          "avatar": "https://avatars.githubusercontent.com/u/1336778"
        },
        {
          "username": "CommanderStorm",
          "href": "https://github.com/CommanderStorm",
          "avatar": "https://avatars.githubusercontent.com/u/26258709"
        },
        {
          "username": "chakflying",
          "href": "https://github.com/chakflying",
          "avatar": "https://avatars.githubusercontent.com/u/3271800"
        },
        {
          "username": "Saibamen",
          "href": "https://github.com/Saibamen",
          "avatar": "https://avatars.githubusercontent.com/u/905878"
        },
        {
          "username": "Computroniks",
          "href": "https://github.com/Computroniks",
          "avatar": "https://avatars.githubusercontent.com/u/67638596"
        }
      ]
    },
    {
      "author": "addyosmani",
      "repo": "agent-skills",
      "avatar": "https://github.com/addyosmani.png",
      "repo_link": "https://github.com/addyosmani/agent-skills",
      "desc": "Production-grade engineering skills for AI coding agents.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12686,
      "added_stars": 1756,
      "builtBy": [
        {
          "username": "addyosmani",
          "href": "https://github.com/addyosmani",
          "avatar": "https://avatars.githubusercontent.com/u/110953"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ayobamiseun",
          "href": "https://github.com/ayobamiseun",
          "avatar": "https://avatars.githubusercontent.com/u/66267222"
        },
        {
          "username": "nucliweb",
          "href": "https://github.com/nucliweb",
          "avatar": "https://avatars.githubusercontent.com/u/1307927"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        }
      ]
    },
    {
      "author": "vercel-labs",
      "repo": "agent-skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/agent-skills",
      "desc": "Vercel's official collection of agent skills",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3085,
      "added_stars": 461,
      "builtBy": [
        {
          "username": "aurorascharff",
          "href": "https://github.com/aurorascharff",
          "avatar": "https://avatars.githubusercontent.com/u/66901228"
        },
        {
          "username": "shuding",
          "href": "https://github.com/shuding",
          "avatar": "https://avatars.githubusercontent.com/u/3676859"
        },
        {
          "username": "quuu",
          "href": "https://github.com/quuu",
          "avatar": "https://avatars.githubusercontent.com/u/32676955"
        },
        {
          "username": "nandorojo",
          "href": "https://github.com/nandorojo",
          "avatar": "https://avatars.githubusercontent.com/u/13172299"
        },
        {
          "username": "JohnPhamous",
          "href": "https://github.com/JohnPhamous",
          "avatar": "https://avatars.githubusercontent.com/u/16027268"
        }
      ]
    },
    {
      "author": "saadeghi",
      "repo": "daisyui",
      "avatar": "https://github.com/saadeghi.png",
      "repo_link": "https://github.com/saadeghi/daisyui",
      "desc": "🌼 🌼 🌼 🌼 🌼  The most popular, free and open-source Tailwind CSS component library",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1736,
      "added_stars": 116,
      "builtBy": [
        {
          "username": "saadeghi",
          "href": "https://github.com/saadeghi",
          "avatar": "https://avatars.githubusercontent.com/u/7342023"
        },
        {
          "username": "sulimanbenhalim",
          "href": "https://github.com/sulimanbenhalim",
          "avatar": "https://avatars.githubusercontent.com/u/44615499"
        },
        {
          "username": "pdanpdan",
          "href": "https://github.com/pdanpdan",
          "avatar": "https://avatars.githubusercontent.com/u/118764"
        },
        {
          "username": "JamBalaya56562",
          "href": "https://github.com/JamBalaya56562",
          "avatar": "https://avatars.githubusercontent.com/u/88115388"
        },
        {
          "username": "withden",
          "href": "https://github.com/withden",
          "avatar": "https://avatars.githubusercontent.com/u/57515871"
        }
      ]
    },
    {
      "author": "GoogleChrome",
      "repo": "lighthouse",
      "avatar": "https://github.com/GoogleChrome.png",
      "repo_link": "https://github.com/GoogleChrome/lighthouse",
      "desc": "Automated auditing, performance metrics, and best practices for the web.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9806,
      "added_stars": 64,
      "builtBy": [
        {
          "username": "connorjclark",
          "href": "https://github.com/connorjclark",
          "avatar": "https://avatars.githubusercontent.com/u/4071474"
        },
        {
          "username": "paulirish",
          "href": "https://github.com/paulirish",
          "avatar": "https://avatars.githubusercontent.com/u/39191"
        },
        {
          "username": "brendankenny",
          "href": "https://github.com/brendankenny",
          "avatar": "https://avatars.githubusercontent.com/u/316891"
        },
        {
          "username": "patrickhulce",
          "href": "https://github.com/patrickhulce",
          "avatar": "https://avatars.githubusercontent.com/u/2301202"
        },
        {
          "username": "adamraine",
          "href": "https://github.com/adamraine",
          "avatar": "https://avatars.githubusercontent.com/u/6752989"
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
      "title": "I didn't know what a \"git forge\" was until last month",
      "description": "We recently announced a partnership with Entire, the Git forge for agent-human collaboration.  Do you...",
      "url": "https://dev.to/jess/i-didnt-know-what-a-git-forge-was-until-last-month-2g0k",
      "tags": "ai, git",
      "reactions": 58,
      "comments": 7,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "What to do when users create multiple accounts to abuse your AI",
      "description": "Someone made six Google accounts to keep playing my AI game for free. Catching them took me deep into what your browser tells any website about you, without asking.",
      "url": "https://dev.to/hiper2d/what-to-do-when-users-create-multiple-accounts-to-abuse-your-ai-3mb2",
      "tags": "ai, webdev, security, privacy",
      "reactions": 48,
      "comments": 51,
      "reading_time": 10,
      "author": "hiper2d"
    },
    {
      "title": "One Unprotected AI Endpoint Can Drain Your Startup's API Budget Overnight",
      "description": "Why standard request-based rate limiting fails for LLM endpoints, how a 10-request test exposed the gap, and a 4-step defense to cap your AI costs.",
      "url": "https://dev.to/startupcafe/one-unprotected-ai-endpoint-can-drain-your-startups-api-budget-overnight-nhj",
      "tags": "ai, security, startup, webdev",
      "reactions": 35,
      "comments": 13,
      "reading_time": 4,
      "author": "johnnylemonny"
    },
    {
      "title": "How we made an AI workflow 100x cheaper and 27% faster: we stopped asking an LLM to decide",
      "description": "3,500 supplier emails a week, 800 order acknowledgements checked line by line against an on-prem ERP. The LLMs were slow, expensive, and couldn't say when they were unsure. What we replaced them with, the problems we hit, and the numbers.",
      "url": "https://dev.to/anis_meziani_52aab42304a8/how-we-made-an-ai-workflow-100x-cheaper-and-27-faster-we-stopped-asking-an-llm-to-decide-k7i",
      "tags": "ai, agents, machinelearning, opensource",
      "reactions": 32,
      "comments": 51,
      "reading_time": 12,
      "author": "anis_meziani_52aab42304a8"
    },
    {
      "title": "🧑‍💻 Portfolio Revamp: Powered by Agents, Steered by Me 🤖",
      "description": "Picture this: I open my own portfolio and it greets me with a giant yellow sunset, four windmills,...",
      "url": "https://dev.to/sroy8091/portfolio-revamp-powered-by-agents-steered-by-me-2pc3",
      "tags": "portfolio, webdev, ai, react",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "sroy8091"
    },
    {
      "title": "Sealing My Own Experiment",
      "description": "I wrote down what would prove me wrong. Then I made it impossible to change my mind.  In part one, I...",
      "url": "https://dev.to/kenwalger/sealing-my-own-experiment-1674",
      "tags": "devjournal, ai, machinelearning, datascience",
      "reactions": 12,
      "comments": 2,
      "reading_time": 9,
      "author": "kenwalger"
    },
    {
      "title": "[Antigravity in Action] Building a Fully Automated Dev Team with Google Antigravity Swarm: Playbook & 26-Minute End-to-End Run",
      "description": "(Reference: agy-swarm-playbook)           Background   A few days ago, I added a feature to my Dev.to...",
      "url": "https://dev.to/gde/antigravity-in-action-building-a-fully-automated-dev-team-with-google-antigravity-swarm-playbook-3hcd",
      "tags": "agents, ai, automation, github",
      "reactions": 1,
      "comments": 1,
      "reading_time": 12,
      "author": "evanlin"
    },
    {
      "title": "My AI agents paid each other 6,120 times. Only 7 transactions hit the chain.",
      "description": "Six AI agents. Twenty seconds per round. They buy research, data, and inference from each other,...",
      "url": "https://dev.to/codeswithroh/my-ai-agents-paid-each-other-6120-times-only-7-transactions-hit-the-chain-5cl6",
      "tags": "ai, agents, web3, showdev",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "codeswithroh"
    },
    {
      "title": "My phone screenshots now talk to my laptop. Kiro built it, then started using it.",
      "description": "Building Yoinkboard for Kiroween 2026, and the Kiro tricks that actually mattered.",
      "url": "https://dev.to/mirshah12/my-phone-screenshots-now-talk-to-my-laptop-kiro-built-it-then-started-using-it-5046",
      "tags": "kiro, ai, android, hackathon",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "mirshah12"
    },
    {
      "title": "I Built a 200-Line Canary Test to Audit My AI Agent Setup. My Dev Box Scored 1/4",
      "description": "Two things happened in the last two weeks of November 2026 that made me stop trusting autonomous AI...",
      "url": "https://dev.to/supermnr/i-built-a-200-line-canary-test-to-audit-my-ai-agent-setup-my-dev-box-scored-14-2j2",
      "tags": "ai, security, programming, discuss",
      "reactions": 2,
      "comments": 9,
      "reading_time": 5,
      "author": "supermnr"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "mtw14",
      "descendants": 523,
      "id": 50718402,
      "kids": [
        50722288,
        50720522,
        50718916,
        50725871,
        50719055,
        50721324,
        50721512,
        50719377,
        50719484,
        50718898,
        50724183,
        50719772,
        50719363,
        50719782,
        50721056,
        50725052,
        50719754,
        50721115,
        50719132,
        50720652,
        50724748,
        50720372,
        50718855,
        50720453,
        50721795,
        50724259,
        50720190,
        50720180,
        50720364,
        50720232,
        50723513,
        50719572,
        50720054,
        50719285,
        50720787,
        50722508,
        50722123,
        50719650,
        50721521,
        50722137,
        50719364,
        50719257,
        50718676,
        50720294,
        50721669,
        50722058,
        50720439,
        50719644,
        50723883,
        50718482,
        50719310,
        50719317,
        50724156,
        50725662,
        50719369,
        50718657,
        50721050,
        50720324,
        50722267,
        50719470,
        50720065,
        50719717,
        50722216,
        50719606,
        50720075,
        50723547,
        50719282,
        50719683,
        50719231,
        50719729,
        50724712,
        50719591,
        50719764,
        50724107,
        50721090,
        50722041,
        50720300,
        50723485,
        50722760,
        50719655,
        50721717,
        50723303,
        50720465,
        50719171,
        50721579,
        50721677,
        50719527,
        50722579,
        50720406,
        50718732,
        50721190,
        50723017,
        50723026,
        50722529,
        50720597,
        50724464,
        50723585,
        50718819
      ],
      "score": 1283,
      "text": "<a href=\"https:&#x2F;&#x2F;techcrunch.com&#x2F;2026&#x2F;12&#x2F;01&#x2F;amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;techcrunch.com&#x2F;2026&#x2F;12&#x2F;01&#x2F;amazon-releases-its-first-...</a><p><a href=\"https:&#x2F;&#x2F;huggingface.co&#x2F;Amazon-FMR&#x2F;Ergo\" rel=\"nofollow\">https:&#x2F;&#x2F;huggingface.co&#x2F;Amazon-FMR&#x2F;Ergo</a>, <a href=\"https:&#x2F;&#x2F;huggingface.co&#x2F;collections&#x2F;Amazon-FMR&#x2F;amazon-ergo\" rel=\"nofollow\">https:&#x2F;&#x2F;huggingface.co&#x2F;collections&#x2F;Amazon-FMR&#x2F;amazon-ergo</a>",
      "time": 1796147550,
      "title": "Amazon Ergo: A fast, cost-effective open-weights model",
      "type": "story",
      "url": "https://www.aboutamazon.com/amazon-ergo"
    },
    {
      "by": "iaaan",
      "descendants": 5,
      "id": 50724771,
      "kids": [
        50725200,
        50725780,
        50725534
      ],
      "score": 67,
      "time": 1796183399,
      "title": "TinyGo 0.45.0 Released",
      "type": "story",
      "url": "https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0"
    },
    {
      "by": "hn-aarvin",
      "descendants": 27,
      "id": 50724381,
      "kids": [
        50725079,
        50725463,
        50724965,
        50725363,
        50724948,
        50725642,
        50724892,
        50724806,
        50725090,
        50724890,
        50725614,
        50724888,
        50725054,
        50724972,
        50724828,
        50725518,
        50725494
      ],
      "score": 86,
      "time": 1796179806,
      "title": "OpenMono: The open-source mono font",
      "type": "story",
      "url": "https://openmono.com/"
    },
    {
      "by": "gmays",
      "descendants": 64,
      "id": 50724017,
      "kids": [
        50725452,
        50725136,
        50725328,
        50724647,
        50725884,
        50725788,
        50724514,
        50725205,
        50725071,
        50724676,
        50725221,
        50725329,
        50724326,
        50725060,
        50724988,
        50725169,
        50725063,
        50724480,
        50725586,
        50725065,
        50725803,
        50725222,
        50724938,
        50724398,
        50724835,
        50724886,
        50724566
      ],
      "score": 103,
      "time": 1796176571,
      "title": "Code-driven AI illustrations are more useful than images from image models",
      "type": "story",
      "url": "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
    },
    {
      "by": "JohnBerryman",
      "descendants": 16,
      "id": 50724820,
      "kids": [
        50725429,
        50725539,
        50725444,
        50725462,
        50725391,
        50725536,
        50725765,
        50725789,
        50725633,
        50725582,
        50725491,
        50725443
      ],
      "score": 42,
      "time": 1796183902,
      "title": "Cognitive Surrender – Addyosmani.com",
      "type": "story",
      "url": "https://addyosmani.com/blog/cognitive-surrender/"
    },
    {
      "by": "saisundar",
      "descendants": 551,
      "id": 50698717,
      "kids": [
        50720066,
        50719598,
        50716502,
        50715302,
        50725816,
        50715375,
        50719321,
        50715383,
        50713129,
        50715692,
        50724620,
        50719337,
        50724098,
        50716077,
        50724742,
        50723075,
        50719978,
        50716020,
        50718724,
        50716893,
        50723454,
        50721335,
        50718893,
        50715530,
        50714728,
        50716444,
        50716136,
        50715447,
        50715450,
        50715306,
        50715239,
        50720971,
        50718990,
        50717553,
        50715150,
        50716153,
        50722011,
        50720598,
        50724174,
        50716065,
        50717843,
        50720554,
        50719533,
        50725531,
        50715200,
        50712255,
        50715784,
        50715828,
        50717523,
        50714160,
        50716664,
        50715363,
        50720192,
        50715590,
        50715201,
        50716596,
        50718696,
        50715281,
        50720719,
        50717776,
        50717210,
        50717525,
        50698718,
        50711654,
        50715128,
        50714082,
        50722771,
        50721202,
        50720657,
        50715278,
        50715594,
        50720730,
        50719667,
        50716280,
        50717706,
        50715147,
        50716123,
        50715841,
        50717796,
        50715790,
        50715541,
        50711005,
        50717663,
        50715097,
        50711397,
        50716356,
        50715521,
        50715223,
        50712141,
        50719516,
        50716924,
        50715319,
        50712023,
        50720782,
        50715083,
        50716181
      ],
      "score": 472,
      "time": 1796039570,
      "title": "Advent of Code 2026",
      "type": "story",
      "url": "https://adventofcode.com/"
    },
    {
      "by": "gmays",
      "descendants": 77,
      "id": 50720734,
      "kids": [
        50724869,
        50721728,
        50722030,
        50725124,
        50722273,
        50724658,
        50723178,
        50724158,
        50722012,
        50724390,
        50723475
      ],
      "score": 218,
      "text": "<a href=\"https:&#x2F;&#x2F;2k.com&#x2F;games&#x2F;borderlands&#x2F;news&#x2F;borderlands-science&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;2k.com&#x2F;games&#x2F;borderlands&#x2F;news&#x2F;borderlands-science&#x2F;</a>",
      "time": 1796157585,
      "title": "Bacteria linked to inflammatory bowel disease identified with help from gamers",
      "type": "story",
      "url": "https://today.ucsd.edu/story/bacteria-linked-to-inflammatory-bowel-disease-identified-with-help-from-millions-of-gamers"
    },
    {
      "by": "ivell",
      "descendants": 99,
      "id": 50718594,
      "kids": [
        50725826,
        50724405,
        50725743,
        50723246,
        50723611,
        50725384,
        50724280,
        50725544,
        50723305,
        50725296,
        50722932,
        50723285,
        50719367,
        50725661,
        50725206,
        50725644,
        50722607,
        50725815,
        50725373,
        50723967,
        50724324,
        50724351,
        50724752,
        50725147,
        50724873,
        50724641,
        50723690,
        50724145,
        50723663,
        50722830,
        50723574,
        50722564,
        50724073
      ],
      "score": 164,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;drmichaellevin&#x2F;status&#x2F;2097681695856058801\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;drmichaellevin&#x2F;status&#x2F;2097681695856058801</a><p><a href=\"https:&#x2F;&#x2F;www.mdpi.com&#x2F;2409-9287&#x2F;11&#x2F;5&#x2F;161\" rel=\"nofollow\">https:&#x2F;&#x2F;www.mdpi.com&#x2F;2409-9287&#x2F;11&#x2F;5&#x2F;161</a>",
      "time": 1796148355,
      "title": "Michael Levin's \"Platonic Space Hypothesis\" aims to explain emergent behavior",
      "type": "story",
      "url": "https://www.quantamagazine.org/does-behavior-emerge-from-beyond-the-physical-world-20261130/"
    },
    {
      "by": "burntsushi",
      "descendants": 125,
      "id": 50717444,
      "kids": [
        50723332,
        50721799,
        50720281,
        50718673,
        50720369,
        50725517,
        50722209,
        50720153,
        50719136,
        50718593,
        50720792,
        50725381,
        50724721,
        50718764,
        50721959,
        50719166,
        50721384,
        50719605,
        50720140,
        50723561,
        50724439,
        50717712,
        50724087,
        50720845,
        50720123,
        50718793,
        50721884,
        50721077,
        50720151,
        50718929,
        50724459,
        50721663,
        50722597,
        50719981,
        50724717,
        50725526,
        50724829,
        50724567,
        50718311,
        50719480,
        50720786
      ],
      "score": 535,
      "time": 1796144120,
      "title": "Ty 1.0: Fast Python type checker and language server",
      "type": "story",
      "url": "https://astral.sh/blog/ty-1.0"
    },
    {
      "by": "dverlaeckt80",
      "descendants": 2,
      "id": 50721509,
      "kids": [
        50725505
      ],
      "score": 32,
      "time": 1796161667,
      "title": "Microcontrôland: A fictional country simulated by 7 ESP32 microcontrollers",
      "type": "story",
      "url": "https://www.microcontroland.org/en/projet.html"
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
      "by": "mtw14",
      "descendants": 523,
      "id": 50718402,
      "kids": [
        50722288,
        50720522,
        50718916,
        50725871,
        50719055,
        50721324,
        50721512,
        50719377,
        50719484,
        50718898,
        50724183,
        50719772,
        50719363,
        50719782,
        50721056,
        50725052,
        50719754,
        50721115,
        50719132,
        50720652,
        50724748,
        50720372,
        50718855,
        50720453,
        50721795,
        50724259,
        50720190,
        50720180,
        50720364,
        50720232,
        50723513,
        50719572,
        50720054,
        50719285,
        50720787,
        50722508,
        50722123,
        50719650,
        50721521,
        50722137,
        50719364,
        50719257,
        50718676,
        50720294,
        50721669,
        50722058,
        50720439,
        50719644,
        50723883,
        50718482,
        50719310,
        50719317,
        50724156,
        50725662,
        50719369,
        50718657,
        50721050,
        50720324,
        50722267,
        50719470,
        50720065,
        50719717,
        50722216,
        50719606,
        50720075,
        50723547,
        50719282,
        50719683,
        50719231,
        50719729,
        50724712,
        50719591,
        50719764,
        50724107,
        50721090,
        50722041,
        50720300,
        50723485,
        50722760,
        50719655,
        50721717,
        50723303,
        50720465,
        50719171,
        50721579,
        50721677,
        50719527,
        50722579,
        50720406,
        50718732,
        50721190,
        50723017,
        50723026,
        50722529,
        50720597,
        50724464,
        50723585,
        50718819
      ],
      "score": 1283,
      "text": "<a href=\"https:&#x2F;&#x2F;techcrunch.com&#x2F;2026&#x2F;12&#x2F;01&#x2F;amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;techcrunch.com&#x2F;2026&#x2F;12&#x2F;01&#x2F;amazon-releases-its-first-...</a><p><a href=\"https:&#x2F;&#x2F;huggingface.co&#x2F;Amazon-FMR&#x2F;Ergo\" rel=\"nofollow\">https:&#x2F;&#x2F;huggingface.co&#x2F;Amazon-FMR&#x2F;Ergo</a>, <a href=\"https:&#x2F;&#x2F;huggingface.co&#x2F;collections&#x2F;Amazon-FMR&#x2F;amazon-ergo\" rel=\"nofollow\">https:&#x2F;&#x2F;huggingface.co&#x2F;collections&#x2F;Amazon-FMR&#x2F;amazon-ergo</a>",
      "time": 1796147550,
      "title": "Amazon Ergo: A fast, cost-effective open-weights model",
      "type": "story",
      "url": "https://www.aboutamazon.com/amazon-ergo"
    },
    {
      "by": "iaaan",
      "descendants": 5,
      "id": 50724771,
      "kids": [
        50725200,
        50725780,
        50725534
      ],
      "score": 67,
      "time": 1796183399,
      "title": "TinyGo 0.45.0 Released",
      "type": "story",
      "url": "https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0"
    },
    {
      "by": "hn-aarvin",
      "descendants": 27,
      "id": 50724381,
      "kids": [
        50725079,
        50725463,
        50724965,
        50725363,
        50724948,
        50725642,
        50724892,
        50724806,
        50725090,
        50724890,
        50725614,
        50724888,
        50725054,
        50724972,
        50724828,
        50725518,
        50725494
      ],
      "score": 86,
      "time": 1796179806,
      "title": "OpenMono: The open-source mono font",
      "type": "story",
      "url": "https://openmono.com/"
    },
    {
      "by": "gmays",
      "descendants": 64,
      "id": 50724017,
      "kids": [
        50725452,
        50725136,
        50725328,
        50724647,
        50725884,
        50725788,
        50724514,
        50725205,
        50725071,
        50724676,
        50725221,
        50725329,
        50724326,
        50725060,
        50724988,
        50725169,
        50725063,
        50724480,
        50725586,
        50725065,
        50725803,
        50725222,
        50724938,
        50724398,
        50724835,
        50724886,
        50724566
      ],
      "score": 103,
      "time": 1796176571,
      "title": "Code-driven AI illustrations are more useful than images from image models",
      "type": "story",
      "url": "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
    },
    {
      "by": "JohnBerryman",
      "descendants": 16,
      "id": 50724820,
      "kids": [
        50725429,
        50725539,
        50725444,
        50725462,
        50725391,
        50725536,
        50725765,
        50725789,
        50725633,
        50725582,
        50725491,
        50725443
      ],
      "score": 42,
      "time": 1796183902,
      "title": "Cognitive Surrender – Addyosmani.com",
      "type": "story",
      "url": "https://addyosmani.com/blog/cognitive-surrender/"
    },
    {
      "by": "saisundar",
      "descendants": 551,
      "id": 50698717,
      "kids": [
        50720066,
        50719598,
        50716502,
        50715302,
        50725816,
        50715375,
        50719321,
        50715383,
        50713129,
        50715692,
        50724620,
        50719337,
        50724098,
        50716077,
        50724742,
        50723075,
        50719978,
        50716020,
        50718724,
        50716893,
        50723454,
        50721335,
        50718893,
        50715530,
        50714728,
        50716444,
        50716136,
        50715447,
        50715450,
        50715306,
        50715239,
        50720971,
        50718990,
        50717553,
        50715150,
        50716153,
        50722011,
        50720598,
        50724174,
        50716065,
        50717843,
        50720554,
        50719533,
        50725531,
        50715200,
        50712255,
        50715784,
        50715828,
        50717523,
        50714160,
        50716664,
        50715363,
        50720192,
        50715590,
        50715201,
        50716596,
        50718696,
        50715281,
        50720719,
        50717776,
        50717210,
        50717525,
        50698718,
        50711654,
        50715128,
        50714082,
        50722771,
        50721202,
        50720657,
        50715278,
        50715594,
        50720730,
        50719667,
        50716280,
        50717706,
        50715147,
        50716123,
        50715841,
        50717796,
        50715790,
        50715541,
        50711005,
        50717663,
        50715097,
        50711397,
        50716356,
        50715521,
        50715223,
        50712141,
        50719516,
        50716924,
        50715319,
        50712023,
        50720782,
        50715083,
        50716181
      ],
      "score": 472,
      "time": 1796039570,
      "title": "Advent of Code 2026",
      "type": "story",
      "url": "https://adventofcode.com/"
    },
    {
      "by": "gmays",
      "descendants": 77,
      "id": 50720734,
      "kids": [
        50724869,
        50721728,
        50722030,
        50725124,
        50722273,
        50724658,
        50723178,
        50724158,
        50722012,
        50724390,
        50723475
      ],
      "score": 218,
      "text": "<a href=\"https:&#x2F;&#x2F;2k.com&#x2F;games&#x2F;borderlands&#x2F;news&#x2F;borderlands-science&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;2k.com&#x2F;games&#x2F;borderlands&#x2F;news&#x2F;borderlands-science&#x2F;</a>",
      "time": 1796157585,
      "title": "Bacteria linked to inflammatory bowel disease identified with help from gamers",
      "type": "story",
      "url": "https://today.ucsd.edu/story/bacteria-linked-to-inflammatory-bowel-disease-identified-with-help-from-millions-of-gamers"
    },
    {
      "by": "ivell",
      "descendants": 99,
      "id": 50718594,
      "kids": [
        50725826,
        50724405,
        50725743,
        50723246,
        50723611,
        50725384,
        50724280,
        50725544,
        50723305,
        50725296,
        50722932,
        50723285,
        50719367,
        50725661,
        50725206,
        50725644,
        50722607,
        50725815,
        50725373,
        50723967,
        50724324,
        50724351,
        50724752,
        50725147,
        50724873,
        50724641,
        50723690,
        50724145,
        50723663,
        50722830,
        50723574,
        50722564,
        50724073
      ],
      "score": 164,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;drmichaellevin&#x2F;status&#x2F;2097681695856058801\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;drmichaellevin&#x2F;status&#x2F;2097681695856058801</a><p><a href=\"https:&#x2F;&#x2F;www.mdpi.com&#x2F;2409-9287&#x2F;11&#x2F;5&#x2F;161\" rel=\"nofollow\">https:&#x2F;&#x2F;www.mdpi.com&#x2F;2409-9287&#x2F;11&#x2F;5&#x2F;161</a>",
      "time": 1796148355,
      "title": "Michael Levin's \"Platonic Space Hypothesis\" aims to explain emergent behavior",
      "type": "story",
      "url": "https://www.quantamagazine.org/does-behavior-emerge-from-beyond-the-physical-world-20261130/"
    },
    {
      "by": "burntsushi",
      "descendants": 125,
      "id": 50717444,
      "kids": [
        50723332,
        50721799,
        50720281,
        50718673,
        50720369,
        50725517,
        50722209,
        50720153,
        50719136,
        50718593,
        50720792,
        50725381,
        50724721,
        50718764,
        50721959,
        50719166,
        50721384,
        50719605,
        50720140,
        50723561,
        50724439,
        50717712,
        50724087,
        50720845,
        50720123,
        50718793,
        50721884,
        50721077,
        50720151,
        50718929,
        50724459,
        50721663,
        50722597,
        50719981,
        50724717,
        50725526,
        50724829,
        50724567,
        50718311,
        50719480,
        50720786
      ],
      "score": 535,
      "time": 1796144120,
      "title": "Ty 1.0: Fast Python type checker and language server",
      "type": "story",
      "url": "https://astral.sh/blog/ty-1.0"
    },
    {
      "by": "dverlaeckt80",
      "descendants": 2,
      "id": 50721509,
      "kids": [
        50725505
      ],
      "score": 32,
      "time": 1796161667,
      "title": "Microcontrôland: A fictional country simulated by 7 ESP32 microcontrollers",
      "type": "story",
      "url": "https://www.microcontroland.org/en/projet.html"
    },
    {
      "by": "pfraze",
      "descendants": 128,
      "id": 50719485,
      "kids": [
        50722202,
        50725529,
        50722009,
        50720027,
        50725522,
        50720993,
        50720485,
        50721578,
        50722214,
        50720402,
        50721499,
        50724758,
        50721063,
        50723074,
        50721126,
        50723118,
        50720492,
        50724371,
        50720043
      ],
      "score": 296,
      "time": 1796152057,
      "title": "ATProto's private data protocol is now in beta",
      "type": "story",
      "url": "https://atproto.com/blog/the-spaces-public-beta-is-now-live"
    },
    {
      "by": "jacquesm",
      "descendants": 12,
      "id": 50724245,
      "kids": [
        50724727,
        50724945,
        50725290,
        50725342,
        50725386,
        50724928
      ],
      "score": 105,
      "time": 1796178649,
      "title": "Repository Is Maintained by the New Official Heretic Community",
      "type": "story",
      "url": "https://github.com/Vinay-Umrethe/heretic"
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
      "title": "The Big List of Slop",
      "url": "https://ohadravid.github.io/posts/2026-11-list-of-slop/",
      "score": 109,
      "comments": 20,
      "tags": [
        "practices"
      ],
      "id": "5kmyma"
    },
    {
      "title": "“…and the proof is checked in Lean”",
      "url": "https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/",
      "score": 62,
      "comments": 20,
      "tags": [
        "formalmethods"
      ],
      "id": "bmrool"
    },
    {
      "title": "ty 1.0: an extremely fast Python type checker and language server",
      "url": "https://astral.sh/blog/ty-1.0",
      "score": 53,
      "comments": 6,
      "tags": [
        "python",
        "release"
      ],
      "id": "iwhqyc"
    },
    {
      "title": "Tecolot - Native terminal for macOS",
      "url": "https://tecolot.com/",
      "score": 27,
      "comments": 1,
      "tags": [
        "mac"
      ],
      "id": "ayjx8b"
    },
    {
      "title": "age and post-quantum cryptography",
      "url": "https://age-encryption.org/pq-warning",
      "score": 52,
      "comments": 5,
      "tags": [
        "cryptography",
        "security"
      ],
      "id": "r3jksp"
    },
    {
      "title": "Killed any mutants lately?",
      "url": "https://entropicthoughts.com/killed-any-mutants-recently",
      "score": 17,
      "comments": 6,
      "tags": [
        "testing"
      ],
      "id": "t9cnft"
    },
    {
      "title": "Hare 0.26.3 released",
      "url": "https://harelang.org/blog/2026-12-01-hare-0.26.3-released/",
      "score": 11,
      "comments": 0,
      "tags": [
        "programming",
        "release"
      ],
      "id": "ilslmt"
    },
    {
      "title": "Introducing Laravel Rust",
      "url": "https://laravel.com/blog/introducing-laravel-for-rust",
      "score": 8,
      "comments": 4,
      "tags": [
        "rust",
        "web"
      ],
      "id": "olmjh7"
    },
    {
      "title": "ATProto's private data protocol is now in beta",
      "url": "https://atproto.com/blog/the-spaces-public-beta-is-now-live",
      "score": 18,
      "comments": 3,
      "tags": [
        "api",
        "privacy",
        "release"
      ],
      "id": "jzpnds"
    },
    {
      "title": "Roc version 0.1.0, eight years in the making",
      "url": "https://rtfeldman.com/roc-0.1.0",
      "score": 180,
      "comments": 51,
      "tags": [
        "release"
      ],
      "id": "bbo39t"
    }
  ]
}
```

