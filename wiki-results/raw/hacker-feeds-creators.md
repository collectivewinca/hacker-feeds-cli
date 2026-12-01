# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-01 06:36:34 UTC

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
      "title": "What Does the MCP Apps 2.1 WebMCP Bridge Actually Expose?",
      "description": "An embedded MCP App can now encounter two tool surfaces: the tools it registers through the MCP Apps...",
      "url": "https://dev.to/gde/what-does-the-mcp-apps-21-webmcp-bridge-actually-expose-5aaa",
      "tags": "mcp, typescript, testing, webdev",
      "reactions": 19,
      "comments": 15,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Deploying open-weight models to vLLM-TorchTPU on GKE",
      "description": "Recently, Google released TorchTPU and so I thought I'd put together a practical field guide for...",
      "url": "https://dev.to/gde/deploying-open-weight-models-to-vllm-torchtpu-on-gke-200g",
      "tags": "gke, vllm, torchtpu, tpu",
      "reactions": 10,
      "comments": 7,
      "reading_time": 3,
      "author": "glen_yu"
    },
    {
      "title": "Should you split your agent's brain from its hands?",
      "description": "Treat each agent as its own suspendable machine, or run its brain as a web service driving remote sandboxes. A guide to the trade-offs around guardrails, idle time, and state.",
      "url": "https://dev.to/googlecloud/should-you-split-your-agents-brain-from-its-hands-293d",
      "tags": "agents, ai, llm, security",
      "reactions": 8,
      "comments": 7,
      "reading_time": 13,
      "author": "eliasecchi"
    },
    {
      "title": "The mental toll of working in tech",
      "description": "Hi folks! 👋 It's been a while since I last wrote here. As some of you may remember, some time ago I...",
      "url": "https://dev.to/klaudiagrz/the-mental-toll-of-working-in-tech-2m6k",
      "tags": "mentalhealth, discuss, career",
      "reactions": 153,
      "comments": 91,
      "reading_time": 7,
      "author": "klaudiagrz"
    },
    {
      "title": "Zero Repeat Regressions: The Golden Metric & The Future of Agentic Trust",
      "description": "Why we don't code by majority vote, opening our 375-ticket empirical ledger (including what broke), Barry Boehm's $1 : $500 : $25,000 token defect curve, the 4-Layer Verification Stack that lets you ship languages you despise, and how four Dart scars caught a live bug in a Python flight recorder.",
      "url": "https://dev.to/gde/zero-repeat-regressions-the-golden-metric-the-future-of-agentic-trust-4857",
      "tags": "ai, programming, architecture, softwareengineering",
      "reactions": 32,
      "comments": 48,
      "reading_time": 19,
      "author": "randalschwartz"
    },
    {
      "title": "A Minimal WebMCP Demo in Chrome: Typed, Tested Headless, and Driven by an Agent",
      "description": "One static page registers four WebMCP tools. A type check, a headless Chrome test and Google's webmcp-evals smoke runner verify them with no model and no API key. Driven by webmcp-extension with Gemini, the agent made every expected tool call in 20 of 20 conversations and quoted the page's own count.",
      "url": "https://dev.to/gde/a-minimal-webmcp-demo-in-chrome-typed-tested-headless-and-driven-by-an-agent-109e",
      "tags": "webmcp, chrome, ai, webdev",
      "reactions": 24,
      "comments": 14,
      "reading_time": 11,
      "author": "xbill"
    },
    {
      "title": "Meme Monday",
      "description": "Meme Monday!  Today's cover image comes from the last thread.  DEV is an inclusive space! Humor in...",
      "url": "https://dev.to/ben/meme-monday-4f37",
      "tags": "discuss, watercooler, jokes",
      "reactions": 51,
      "comments": 27,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Nano Banana 2.1 or Nano Banana 2 Lite? Same Price per Image, Lite Twice as Fast",
      "description": "At 1K with minimal thinking, Nano Banana 2.1 and Nano Banana 2 Lite both bill $0.0336 per image. Lite returns in a median 4.15 seconds against 9.27. 2.1 printed only the requested text in 10 of 20 posters and maps, Lite in 1 of 20.",
      "url": "https://dev.to/gde/nano-banana-21-or-nano-banana-2-lite-same-price-per-image-lite-twice-as-fast-8a0",
      "tags": "gemini, ai, mcp, benchmark",
      "reactions": 19,
      "comments": 2,
      "reading_time": 8,
      "author": "xbill"
    },
    {
      "title": "An operator behind the agent: Entra ID sign-ins turned into five-minute tokens across Google Agent Platform and Microsoft Foundry",
      "description": "Contact-centre operators sign in with Entra ID and reach the same AI agents and services as customers. The gateway turns their Entra token into five-minute internal tokens with the same rules, and both gateways can cut a person off on every hop.",
      "url": "https://dev.to/gde/an-operator-behind-the-agent-entra-id-sign-ins-turned-into-five-minute-tokens-across-google-agent-5a2m",
      "tags": "googlecloud, azure, security, ai",
      "reactions": 15,
      "comments": 3,
      "reading_time": 12,
      "author": "migas_moreno"
    },
    {
      "title": "A WebMCP Tool Is Registered but Failing: Debug the Contract in Chrome",
      "description": "The agent finds the right tool. Chrome shows a registration. The application still returns...",
      "url": "https://dev.to/gde/a-webmcp-tool-is-registered-but-failing-debug-the-contract-in-chrome-187k",
      "tags": "mcp, debugging, playwright, webdev",
      "reactions": 22,
      "comments": 15,
      "reading_time": 4,
      "author": "raju_dandigam"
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
      "forks": 7108,
      "added_stars": 1134,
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
      "forks": 1207,
      "added_stars": 783,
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
      "forks": 9285,
      "added_stars": 1395,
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
      "added_stars": 172,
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
      "forks": 46068,
      "added_stars": 4376,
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
      "forks": 5990,
      "added_stars": 548,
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
      "forks": 8889,
      "added_stars": 304,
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
      "forks": 12660,
      "added_stars": 1725,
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
      "forks": 3076,
      "added_stars": 451,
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
      "forks": 1735,
      "added_stars": 125,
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
      "forks": 9804,
      "added_stars": 56,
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
      "title": "What to do when users create multiple accounts to abuse your AI",
      "description": "Someone made six Google accounts to keep playing my AI game for free. Catching them took me deep into what your browser tells any website about you, without asking.",
      "url": "https://dev.to/hiper2d/what-to-do-when-users-create-multiple-accounts-to-abuse-your-ai-3mb2",
      "tags": "ai, webdev, security, privacy",
      "reactions": 19,
      "comments": 11,
      "reading_time": 10,
      "author": "hiper2d"
    },
    {
      "title": "The Third Cup: Still Unfinished Things",
      "description": "A Young Visitor, an Old Story, and a Conversation That Continues.     It was a quiet Monday afternoon...",
      "url": "https://dev.to/thethirdcup/the-third-cup-still-unfinished-things-2fia",
      "tags": "discuss, career, programming, ai",
      "reactions": 97,
      "comments": 45,
      "reading_time": 6,
      "author": "xulingfeng"
    },
    {
      "title": "I let AI agents run my production site for 6 months. Here's everything they broke.",
      "description": "I'm a student and I run ryzenstudy.com on my own. Students at my university (AKTU) use it to download...",
      "url": "https://dev.to/rajan_nishad/i-let-ai-agents-run-my-production-site-for-6-months-heres-everything-they-broke-1mdh",
      "tags": "ai, discuss, webdev, productivity",
      "reactions": 9,
      "comments": 30,
      "reading_time": 5,
      "author": "rajan_nishad"
    },
    {
      "title": "LiteLLM Rust vs Bifrost: Which AI Gateway Can Handle Production Traffic?",
      "description": "LiteLLM Rust has entered the AI gateway conversation with some ambitious performance claims. But if...",
      "url": "https://dev.to/hadil/litellm-rust-vs-bifrost-which-ai-gateway-can-handle-production-traffic-50n0",
      "tags": "ai, llm, apigateway, rust",
      "reactions": 35,
      "comments": 11,
      "reading_time": 12,
      "author": "hadil"
    },
    {
      "title": "Should you split your agent's brain from its hands?",
      "description": "Treat each agent as its own suspendable machine, or run its brain as a web service driving remote sandboxes. A guide to the trade-offs around guardrails, idle time, and state.",
      "url": "https://dev.to/googlecloud/should-you-split-your-agents-brain-from-its-hands-293d",
      "tags": "agents, ai, llm, security",
      "reactions": 8,
      "comments": 7,
      "reading_time": 13,
      "author": "eliasecchi"
    },
    {
      "title": "I Built a Jury for Pull Requests: What Fly.io Sprites Taught Me About \"Tests Pass\"",
      "description": "\"Fixed weak password hashing. Unit and API tests pass. There is no performance impact.\"  Would you...",
      "url": "https://dev.to/singhamandeep007/i-built-a-jury-for-pull-requests-what-flyio-sprites-taught-me-about-tests-pass-103p",
      "tags": "ai, github, devops, typescript",
      "reactions": 9,
      "comments": 3,
      "reading_time": 4,
      "author": "singhamandeep007"
    },
    {
      "title": "Beyond the IDE: Installing & Running Google Cloud Data Agent Kit in the Antigravity App",
      "description": "The way data engineers, analysts, and developers work with cloud data is changing fast. For years,...",
      "url": "https://dev.to/gde/beyond-the-ide-installing-running-google-cloud-data-agent-kit-in-the-antigravity-app-2dhe",
      "tags": "googlecloud, ai, bigquery, antigravity",
      "reactions": 2,
      "comments": 0,
      "reading_time": 12,
      "author": "aryanirani123"
    },
    {
      "title": "How I'd Hire in the Age of AI | Coffee with Debbie #2",
      "description": "Hi everyone, and welcome to another episode of Coffee with Debbie. Grab your coffee and let's chat,...",
      "url": "https://dev.to/debs_obrien/how-id-hire-in-the-age-of-ai-coffee-with-debbie-2-ad8",
      "tags": "devrel, career, ai, hiring",
      "reactions": 2,
      "comments": 0,
      "reading_time": 10,
      "author": "debs_obrien"
    },
    {
      "title": "RAG Silent Failure: When Your Embedding Pipeline Reports Success But Isn't Searchable",
      "description": "The Bug   A document gets uploaded. Textract extracts the text, Claude classifies it and...",
      "url": "https://dev.to/sanjaypatoliya/rag-silent-failure-when-your-embedding-pipeline-reports-success-but-isnt-searchable-3ig8",
      "tags": "ai, aws, rag, python",
      "reactions": 1,
      "comments": 3,
      "reading_time": 6,
      "author": "sanjaypatoliya"
    },
    {
      "title": "I measured whether AI agents can find my 16 Apify Actors. The answer was 0 of 16.",
      "description": "I publish 16 pay-per-event Actors on the Apify Store (TikTok Shop, Google Ads Transparency, email...",
      "url": "https://dev.to/yeongjunyoo/i-measured-whether-ai-agents-can-find-my-16-apify-actors-the-answer-was-0-of-16-iko",
      "tags": "apify, mcp, webscraping, ai",
      "reactions": 1,
      "comments": 3,
      "reading_time": 3,
      "author": "yeongjunyoo"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "nwcs",
      "descendants": 286,
      "id": 50707834,
      "kids": [
        50709120,
        50708983,
        50711345,
        50708200,
        50708453,
        50709666,
        50711432,
        50707921,
        50710841,
        50709260,
        50711085,
        50710006,
        50708968,
        50709513,
        50710860,
        50708800,
        50709254,
        50709712,
        50711078,
        50711080,
        50710407,
        50708711,
        50711328,
        50710161,
        50711476,
        50708127,
        50708054,
        50707973,
        50708322,
        50708900,
        50708926,
        50710484,
        50708520,
        50710444,
        50708450,
        50708374,
        50709347,
        50708599,
        50710904,
        50710686,
        50708036,
        50711374,
        50708696,
        50708786,
        50708218,
        50710939,
        50708339,
        50708957,
        50711029,
        50708367,
        50710577,
        50708102,
        50710260,
        50710026,
        50709351,
        50708386,
        50708315,
        50707948,
        50708495,
        50709922,
        50707985,
        50711173,
        50708728,
        50708109
      ],
      "score": 514,
      "time": 1796079332,
      "title": "Initial Assessment of Anthropic's Findings on Lattice Cryptography",
      "type": "story",
      "url": "https://cirg.org/statements/1/"
    },
    {
      "by": "kartik147",
      "descendants": 217,
      "id": 50707866,
      "kids": [
        50711454,
        50708903,
        50708828,
        50710543,
        50708745,
        50711194,
        50708732,
        50709048,
        50709893,
        50710802,
        50710878,
        50710658,
        50709779,
        50709891,
        50708915,
        50709945,
        50710422,
        50708345,
        50709170,
        50710970,
        50709970,
        50710977,
        50710600,
        50709620,
        50709100,
        50710527,
        50710126,
        50709150,
        50710498,
        50709634,
        50708531,
        50709816,
        50709587,
        50711139,
        50709926,
        50708552
      ],
      "score": 345,
      "time": 1796079506,
      "title": "Best Buy will officially sell physical media in stores again",
      "type": "story",
      "url": "https://media4k.pages.dev/best-buy-will-officially-sell-physical-media-in-stores-again/"
    },
    {
      "by": "reddmachine",
      "descendants": 15,
      "id": 50710269,
      "kids": [
        50711405,
        50711337,
        50710943,
        50710666,
        50710715,
        50711329
      ],
      "score": 73,
      "time": 1796094538,
      "title": "Cloudflare Clairic System One Extraction Models Are Now Open-Weight",
      "type": "story",
      "url": "https://blog.cloudflare.com/open-clairic/"
    },
    {
      "by": "Skrillor",
      "descendants": 119,
      "id": 50707904,
      "kids": [
        50710330,
        50708570,
        50708104,
        50711205,
        50710613,
        50707955,
        50710339,
        50710475,
        50711283,
        50709002,
        50708146,
        50708514,
        50708702,
        50708716,
        50709971,
        50711449,
        50710167,
        50710528,
        50710520
      ],
      "score": 232,
      "time": 1796079642,
      "title": "Galactic quasi-polynomial quantum algorithms for integral and module lattices [pdf]",
      "type": "story",
      "url": "https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf"
    },
    {
      "by": "illidan1000",
      "descendants": 70,
      "id": 50709211,
      "kids": [
        50710764,
        50711422,
        50711293,
        50711441,
        50709949,
        50709916,
        50710593,
        50710521,
        50709224,
        50711004,
        50710930,
        50710487,
        50711150,
        50710465,
        50709877,
        50710013,
        50711225,
        50710787,
        50709917,
        50710684,
        50710367
      ],
      "score": 103,
      "time": 1796086251,
      "title": "Red heads are linked to a mutation that makes them resistant to anesthesia (2024)",
      "type": "story",
      "url": "https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia"
    },
    {
      "by": "Vxtzq",
      "descendants": 148,
      "id": 50705136,
      "kids": [
        50707156,
        50705624,
        50706683,
        50710791,
        50705599,
        50707443,
        50710440,
        50709964,
        50707722,
        50710734,
        50706560,
        50708687,
        50709727,
        50706236,
        50705817,
        50709281,
        50708031,
        50708071,
        50707627,
        50710833,
        50707574,
        50706584,
        50705595,
        50708434,
        50707485,
        50708092,
        50711424,
        50711362,
        50709754,
        50710676,
        50709416,
        50707328,
        50707483,
        50706522,
        50708101,
        50707989,
        50707668,
        50708138,
        50706813,
        50707140,
        50707341,
        50709300,
        50710101,
        50706248,
        50706470,
        50708860,
        50706992,
        50706151,
        50707523,
        50708316,
        50707794,
        50708885
      ],
      "score": 400,
      "time": 1796068081,
      "title": "CrowdGPT – A Collaboratively Trained AI",
      "type": "story",
      "url": "https://www.crowdgpt.net/"
    },
    {
      "by": "matanyall",
      "descendants": 86,
      "id": 50706614,
      "kids": [
        50708166,
        50707862,
        50709895,
        50711463,
        50708948,
        50708737,
        50710854,
        50707763,
        50707738,
        50707968,
        50710845,
        50709545,
        50707280,
        50707559,
        50710941,
        50709860,
        50711137,
        50709661,
        50707772,
        50710069,
        50708794,
        50711227,
        50709702,
        50707988
      ],
      "score": 205,
      "time": 1796073964,
      "title": "Usb2shell: Root on Linux from a USB Plug-In",
      "type": "story",
      "url": "https://usb2shell.com/"
    },
    {
      "by": "joshcsimmons",
      "descendants": 5,
      "id": 50686422,
      "kids": [
        50710531,
        50710345,
        50710210,
        50711285
      ],
      "score": 80,
      "time": 1795945816,
      "title": "Satmux: 3.6x faster inflight Wi-Fi via BBR TCP multiplexing",
      "type": "story",
      "url": "https://github.com/Th0rgal/satmux"
    },
    {
      "by": "ruslan5t",
      "descendants": 43,
      "id": 50708657,
      "kids": [
        50709998,
        50710661,
        50711315,
        50710506,
        50711201,
        50711277,
        50709995,
        50710343,
        50709777,
        50710213,
        50710319,
        50711075,
        50711102,
        50709407,
        50709132,
        50710951,
        50710016,
        50710329,
        50710080,
        50710051,
        50708862,
        50709089,
        50709171,
        50708682
      ],
      "score": 143,
      "time": 1796083271,
      "title": "Advent of Puzzles – An advent calendar with 25 logic puzzles",
      "type": "story",
      "url": "https://adventofpuzzles.io/"
    },
    {
      "by": "denysvitali",
      "descendants": 887,
      "id": 50699609,
      "kids": [
        50707765,
        50705118,
        50703151,
        50702956,
        50710524,
        50700064,
        50706540,
        50703334,
        50703254,
        50700795,
        50699894,
        50705666,
        50700106,
        50701247,
        50707585,
        50711026,
        50707922,
        50702906,
        50700020,
        50709788,
        50706657,
        50706044,
        50706899,
        50709625,
        50711164,
        50705832,
        50708011,
        50705870,
        50703139,
        50704569,
        50710554,
        50700171,
        50706631,
        50705330,
        50705471,
        50700128,
        50704728,
        50706949,
        50703107,
        50700607,
        50705158,
        50701687,
        50699789,
        50704601,
        50699763,
        50699880,
        50700181,
        50699730,
        50705044,
        50711333,
        50703492,
        50699762,
        50700026,
        50699783,
        50702361,
        50706025,
        50705500,
        50710271,
        50706104,
        50708607,
        50709617,
        50702449,
        50705990,
        50708720,
        50708593,
        50709140,
        50709525,
        50705095,
        50706008,
        50709619,
        50705108,
        50701979,
        50710637,
        50702976,
        50705450,
        50706060,
        50701017,
        50708736,
        50705726,
        50700156,
        50699912,
        50705784,
        50704873,
        50706197,
        50709963,
        50705312,
        50705220,
        50703166,
        50704692,
        50703297,
        50710149,
        50707329,
        50705305,
        50705719,
        50707533,
        50708135,
        50700145,
        50706174,
        50709434,
        50705834,
        50709464,
        50711350,
        50706880,
        50708930,
        50705049,
        50710490,
        50700049,
        50706549,
        50703157,
        50703179,
        50705039,
        50699740,
        50699726,
        50703201,
        50709840,
        50700310,
        50710266,
        50706325,
        50706076,
        50710125,
        50706957,
        50700452,
        50703134,
        50707083,
        50707210,
        50705583,
        50705357,
        50707203,
        50710110,
        50705339,
        50705089,
        50703159,
        50709854,
        50706823,
        50707497,
        50710300,
        50700129,
        50699764,
        50699738,
        50704651,
        50703121,
        50706711,
        50705050,
        50700261,
        50704809,
        50700009,
        50703131,
        50704597,
        50702904,
        50704814,
        50704732,
        50707176,
        50703152,
        50705060,
        50705335,
        50702910,
        50703089,
        50700069,
        50706988,
        50699684,
        50703088,
        50704912,
        50704502,
        50703112,
        50710779,
        50703108,
        50700928,
        50699702,
        50701038,
        50705700,
        50703768,
        50705787,
        50705141,
        50703226,
        50699838,
        50702967,
        50703225,
        50703199,
        50705841,
        50699712,
        50699975
      ],
      "score": 448,
      "text": "<a href=\"https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;11&#x2F;30&#x2F;tech&#x2F;anthropic-pause-ai-models-safety-concerns\" rel=\"nofollow\">https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;11&#x2F;30&#x2F;tech&#x2F;anthropic-pause-ai-model...</a>",
      "time": 1796045752,
      "title": "We Must Pace the Frontier, Part 2",
      "type": "story",
      "url": "https://darioamodei.com/post/we-must-pace-the-frontier-part-2"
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
      "by": "nwcs",
      "descendants": 286,
      "id": 50707834,
      "kids": [
        50709120,
        50708983,
        50711345,
        50708200,
        50708453,
        50709666,
        50711432,
        50707921,
        50710841,
        50709260,
        50711085,
        50710006,
        50708968,
        50709513,
        50710860,
        50708800,
        50709254,
        50709712,
        50711078,
        50711080,
        50710407,
        50708711,
        50711328,
        50710161,
        50711476,
        50708127,
        50708054,
        50707973,
        50708322,
        50708900,
        50708926,
        50710484,
        50708520,
        50710444,
        50708450,
        50708374,
        50709347,
        50708599,
        50710904,
        50710686,
        50708036,
        50711374,
        50708696,
        50708786,
        50708218,
        50710939,
        50708339,
        50708957,
        50711029,
        50708367,
        50710577,
        50708102,
        50710260,
        50710026,
        50709351,
        50708386,
        50708315,
        50707948,
        50708495,
        50709922,
        50707985,
        50711173,
        50708728,
        50708109
      ],
      "score": 514,
      "time": 1796079332,
      "title": "Initial Assessment of Anthropic's Findings on Lattice Cryptography",
      "type": "story",
      "url": "https://cirg.org/statements/1/"
    },
    {
      "by": "kartik147",
      "descendants": 217,
      "id": 50707866,
      "kids": [
        50711454,
        50708903,
        50708828,
        50710543,
        50708745,
        50711194,
        50708732,
        50709048,
        50709893,
        50710802,
        50710878,
        50710658,
        50709779,
        50709891,
        50708915,
        50709945,
        50710422,
        50708345,
        50709170,
        50710970,
        50709970,
        50710977,
        50710600,
        50709620,
        50709100,
        50710527,
        50710126,
        50709150,
        50710498,
        50709634,
        50708531,
        50709816,
        50709587,
        50711139,
        50709926,
        50708552
      ],
      "score": 345,
      "time": 1796079506,
      "title": "Best Buy will officially sell physical media in stores again",
      "type": "story",
      "url": "https://media4k.pages.dev/best-buy-will-officially-sell-physical-media-in-stores-again/"
    },
    {
      "by": "reddmachine",
      "descendants": 15,
      "id": 50710269,
      "kids": [
        50711405,
        50711337,
        50710943,
        50710666,
        50710715,
        50711329
      ],
      "score": 73,
      "time": 1796094538,
      "title": "Cloudflare Clairic System One Extraction Models Are Now Open-Weight",
      "type": "story",
      "url": "https://blog.cloudflare.com/open-clairic/"
    },
    {
      "by": "Skrillor",
      "descendants": 119,
      "id": 50707904,
      "kids": [
        50710330,
        50708570,
        50708104,
        50711205,
        50710613,
        50707955,
        50710339,
        50710475,
        50711283,
        50709002,
        50708146,
        50708514,
        50708702,
        50708716,
        50709971,
        50711449,
        50710167,
        50710528,
        50710520
      ],
      "score": 232,
      "time": 1796079642,
      "title": "Galactic quasi-polynomial quantum algorithms for integral and module lattices [pdf]",
      "type": "story",
      "url": "https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf"
    },
    {
      "by": "illidan1000",
      "descendants": 70,
      "id": 50709211,
      "kids": [
        50710764,
        50711422,
        50711293,
        50711441,
        50709949,
        50709916,
        50710593,
        50710521,
        50709224,
        50711004,
        50710930,
        50710487,
        50711150,
        50710465,
        50709877,
        50710013,
        50711225,
        50710787,
        50709917,
        50710684,
        50710367
      ],
      "score": 103,
      "time": 1796086251,
      "title": "Red heads are linked to a mutation that makes them resistant to anesthesia (2024)",
      "type": "story",
      "url": "https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia"
    },
    {
      "by": "Vxtzq",
      "descendants": 148,
      "id": 50705136,
      "kids": [
        50707156,
        50705624,
        50706683,
        50710791,
        50705599,
        50707443,
        50710440,
        50709964,
        50707722,
        50710734,
        50706560,
        50708687,
        50709727,
        50706236,
        50705817,
        50709281,
        50708031,
        50708071,
        50707627,
        50710833,
        50707574,
        50706584,
        50705595,
        50708434,
        50707485,
        50708092,
        50711424,
        50711362,
        50709754,
        50710676,
        50709416,
        50707328,
        50707483,
        50706522,
        50708101,
        50707989,
        50707668,
        50708138,
        50706813,
        50707140,
        50707341,
        50709300,
        50710101,
        50706248,
        50706470,
        50708860,
        50706992,
        50706151,
        50707523,
        50708316,
        50707794,
        50708885
      ],
      "score": 400,
      "time": 1796068081,
      "title": "CrowdGPT – A Collaboratively Trained AI",
      "type": "story",
      "url": "https://www.crowdgpt.net/"
    },
    {
      "by": "matanyall",
      "descendants": 86,
      "id": 50706614,
      "kids": [
        50708166,
        50707862,
        50709895,
        50711463,
        50708948,
        50708737,
        50710854,
        50707763,
        50707738,
        50707968,
        50710845,
        50709545,
        50707280,
        50707559,
        50710941,
        50709860,
        50711137,
        50709661,
        50707772,
        50710069,
        50708794,
        50711227,
        50709702,
        50707988
      ],
      "score": 205,
      "time": 1796073964,
      "title": "Usb2shell: Root on Linux from a USB Plug-In",
      "type": "story",
      "url": "https://usb2shell.com/"
    },
    {
      "by": "joshcsimmons",
      "descendants": 5,
      "id": 50686422,
      "kids": [
        50710531,
        50710345,
        50710210,
        50711285
      ],
      "score": 80,
      "time": 1795945816,
      "title": "Satmux: 3.6x faster inflight Wi-Fi via BBR TCP multiplexing",
      "type": "story",
      "url": "https://github.com/Th0rgal/satmux"
    },
    {
      "by": "ruslan5t",
      "descendants": 43,
      "id": 50708657,
      "kids": [
        50709998,
        50710661,
        50711315,
        50710506,
        50711201,
        50711277,
        50709995,
        50710343,
        50709777,
        50710213,
        50710319,
        50711075,
        50711102,
        50709407,
        50709132,
        50710951,
        50710016,
        50710329,
        50710080,
        50710051,
        50708862,
        50709089,
        50709171,
        50708682
      ],
      "score": 143,
      "time": 1796083271,
      "title": "Advent of Puzzles – An advent calendar with 25 logic puzzles",
      "type": "story",
      "url": "https://adventofpuzzles.io/"
    },
    {
      "by": "denysvitali",
      "descendants": 887,
      "id": 50699609,
      "kids": [
        50707765,
        50705118,
        50703151,
        50702956,
        50710524,
        50700064,
        50706540,
        50703334,
        50703254,
        50700795,
        50699894,
        50705666,
        50700106,
        50701247,
        50707585,
        50711026,
        50707922,
        50702906,
        50700020,
        50709788,
        50706657,
        50706044,
        50706899,
        50709625,
        50711164,
        50705832,
        50708011,
        50705870,
        50703139,
        50704569,
        50710554,
        50700171,
        50706631,
        50705330,
        50705471,
        50700128,
        50704728,
        50706949,
        50703107,
        50700607,
        50705158,
        50701687,
        50699789,
        50704601,
        50699763,
        50699880,
        50700181,
        50699730,
        50705044,
        50711333,
        50703492,
        50699762,
        50700026,
        50699783,
        50702361,
        50706025,
        50705500,
        50710271,
        50706104,
        50708607,
        50709617,
        50702449,
        50705990,
        50708720,
        50708593,
        50709140,
        50709525,
        50705095,
        50706008,
        50709619,
        50705108,
        50701979,
        50710637,
        50702976,
        50705450,
        50706060,
        50701017,
        50708736,
        50705726,
        50700156,
        50699912,
        50705784,
        50704873,
        50706197,
        50709963,
        50705312,
        50705220,
        50703166,
        50704692,
        50703297,
        50710149,
        50707329,
        50705305,
        50705719,
        50707533,
        50708135,
        50700145,
        50706174,
        50709434,
        50705834,
        50709464,
        50711350,
        50706880,
        50708930,
        50705049,
        50710490,
        50700049,
        50706549,
        50703157,
        50703179,
        50705039,
        50699740,
        50699726,
        50703201,
        50709840,
        50700310,
        50710266,
        50706325,
        50706076,
        50710125,
        50706957,
        50700452,
        50703134,
        50707083,
        50707210,
        50705583,
        50705357,
        50707203,
        50710110,
        50705339,
        50705089,
        50703159,
        50709854,
        50706823,
        50707497,
        50710300,
        50700129,
        50699764,
        50699738,
        50704651,
        50703121,
        50706711,
        50705050,
        50700261,
        50704809,
        50700009,
        50703131,
        50704597,
        50702904,
        50704814,
        50704732,
        50707176,
        50703152,
        50705060,
        50705335,
        50702910,
        50703089,
        50700069,
        50706988,
        50699684,
        50703088,
        50704912,
        50704502,
        50703112,
        50710779,
        50703108,
        50700928,
        50699702,
        50701038,
        50705700,
        50703768,
        50705787,
        50705141,
        50703226,
        50699838,
        50702967,
        50703225,
        50703199,
        50705841,
        50699712,
        50699975
      ],
      "score": 448,
      "text": "<a href=\"https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;11&#x2F;30&#x2F;tech&#x2F;anthropic-pause-ai-models-safety-concerns\" rel=\"nofollow\">https:&#x2F;&#x2F;www.cnn.com&#x2F;2026&#x2F;11&#x2F;30&#x2F;tech&#x2F;anthropic-pause-ai-model...</a>",
      "time": 1796045752,
      "title": "We Must Pace the Frontier, Part 2",
      "type": "story",
      "url": "https://darioamodei.com/post/we-must-pace-the-frontier-part-2"
    },
    {
      "by": "soheilpro",
      "descendants": 11,
      "id": 50709585,
      "kids": [
        50710204,
        50710889,
        50711030,
        50711297
      ],
      "score": 85,
      "time": 1796088871,
      "title": "Post-quantum cryptography is still safe",
      "type": "story",
      "url": "https://blog.cloudflare.com/pq-is-still-safe/"
    },
    {
      "by": "solyin",
      "descendants": 47,
      "id": 50707490,
      "kids": [
        50709696,
        50711217,
        50711240,
        50709207,
        50710061,
        50710357,
        50709967,
        50710566,
        50710143,
        50709385,
        50710585,
        50709264,
        50707491,
        50709817,
        50709461,
        50709495,
        50709675
      ],
      "score": 120,
      "time": 1796077639,
      "title": "Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second",
      "type": "story",
      "url": "https://bel.belfortlabs.com/"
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
      "title": "Roc version 0.1.0, eight years in the making",
      "url": "https://rtfeldman.com/roc-0.1.0",
      "score": 141,
      "comments": 42,
      "tags": [
        "release"
      ],
      "id": "bbo39t"
    },
    {
      "title": "Now It Can Be Told",
      "url": "https://scottaaronson.blog/?p=10405",
      "score": 29,
      "comments": 18,
      "tags": [
        "cryptography"
      ],
      "id": "jm6vtf"
    },
    {
      "title": "Advent of Code 2026",
      "url": "https://adventofcode.com/2026/",
      "score": 82,
      "comments": 27,
      "tags": [
        "event",
        "programming"
      ],
      "id": "ckfcg1"
    },
    {
      "title": "A Better UTF-8 Automaton",
      "url": "https://orlp.net/blog/utf8-dfa/",
      "score": 41,
      "comments": 3,
      "tags": [
        "c",
        "performance"
      ],
      "id": "mcodii"
    },
    {
      "title": "Carnegie Mellon's School of Computer Science is putting full classroom lectures from its faculty on YouTube for free",
      "url": "https://www.cs.cmu.edu/learn/index",
      "score": 39,
      "comments": 3,
      "tags": [
        "compsci",
        "education"
      ],
      "id": "nahfmq"
    },
    {
      "title": "Why I can't sell you a €1 email inbox",
      "url": "https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/",
      "score": 133,
      "comments": 28,
      "tags": [
        "email",
        "law"
      ],
      "id": "foohpo"
    },
    {
      "title": "Initial Assessment of Anthropic’s Findings on Lattice Cryptography",
      "url": "https://cirg.org/statements/1/",
      "score": 7,
      "comments": 6,
      "tags": [
        "cryptography"
      ],
      "id": "zoulel"
    },
    {
      "title": "Uncovering Hidden TCP Throttling in the Linux Kernel",
      "url": "https://www.cdn77.com/blog/debugging-nginx-linux-contribution",
      "score": 26,
      "comments": 2,
      "tags": [
        "linux",
        "networking"
      ],
      "id": "5tvkbt"
    },
    {
      "title": "“This message has been on the screen for almost two hours now.”",
      "url": "https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/",
      "score": 67,
      "comments": 13,
      "tags": [
        "historical"
      ],
      "id": "thxyni"
    },
    {
      "title": "Post-quantum cryptography is breaking government censors",
      "url": "https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors",
      "score": 141,
      "comments": 8,
      "tags": [
        "cryptography",
        "networking"
      ],
      "id": "jjotej"
    }
  ]
}
```

