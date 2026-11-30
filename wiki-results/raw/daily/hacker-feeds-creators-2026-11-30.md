# Hacker Feeds Outcomes - Creators

Generated on: 2026-11-30 06:36:50 UTC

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
      "title": "The mental toll of working in tech",
      "description": "Hi folks! 👋 It's been a while since I last wrote here. As some of you may remember, some time ago I...",
      "url": "https://dev.to/klaudiagrz/the-mental-toll-of-working-in-tech-2m6k",
      "tags": "mentalhealth, discuss, career",
      "reactions": 132,
      "comments": 76,
      "reading_time": 7,
      "author": "klaudiagrz"
    },
    {
      "title": "What was your win this week!?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-h3d",
      "tags": "weeklyretro",
      "reactions": 94,
      "comments": 54,
      "reading_time": 1,
      "author": "jess"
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
      "title": "NYC: Escape the IVR at Twilio Assemble (Dec 8, Brooklyn)",
      "description": "If you're building AI agents in New York, this one's worth a weeknight.  Twilio Assemble, Twilio's...",
      "url": "https://dev.to/twilio/nyc-escape-the-ivr-at-twilio-assemble-dec-8-brooklyn-2dmb",
      "tags": "ai, events, nyc, agents",
      "reactions": 16,
      "comments": 0,
      "reading_time": 2,
      "author": "twiliodevs"
    },
    {
      "title": "Major League Hacking and SpaceXSI Come Together to Support the Next Generation of Builders",
      "description": "This initiative  will give thousands of students in the Major League Hacking (MLH) community access...",
      "url": "https://blog.mlh.com/major-league-hacking-and-spacexsi-come-together-to-support-the-next-generation-of-builders-feh",
      "tags": "ai, hackathon, grok, news",
      "reactions": 34,
      "comments": 1,
      "reading_time": 2,
      "author": "mlhacks"
    },
    {
      "title": "Tell us your story, and we might read it on the CodeNewbie Podcast 🎙️",
      "description": "Hi! I’m Lauren 👩🏼‍💻, the new host of the CodeNewbie Podcast, and I’d love to hear your...",
      "url": "https://dev.to/codenewbie/tell-us-your-story-and-we-might-read-it-on-the-codenewbie-podcast-2840",
      "tags": "codenewbie, ai, beginners, codenewbiestory",
      "reactions": 76,
      "comments": 48,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Home Office Nightmare",
      "description": "I Constantly Try to Survive Reality  Maybe that's why I built an entire universe, including a...",
      "url": "https://dev.to/thethirdcup/home-office-nightmare-2ja0",
      "tags": "discuss, mentalhealth, productivity",
      "reactions": 61,
      "comments": 12,
      "reading_time": 2,
      "author": "pengeszikra"
    },
    {
      "title": "Fast multimodal control flow with the Gemini Decisions API",
      "description": "Generative models write text for people to read. When your app only needs to pick a tool or route a...",
      "url": "https://dev.to/philschmid/fast-multimodal-control-flow-with-the-gemini-decisions-api-533b",
      "tags": "ai, api, gemini, llm",
      "reactions": 0,
      "comments": 0,
      "reading_time": 1,
      "author": "philschmid"
    },
    {
      "title": "E2B, E4B or 12B? On an 8 GB RTX 3050, Serve Gemma 4 E4B",
      "description": "The 12B is the largest Gemma 4 that fits on an 8 GB RTX 3050 and the most accurate with thinking off. E4B is the one to serve: with thinking on and Google's sampling settings it matched the 12B on the first 157 GSM8K problems, 153 each, in 0.55 hours against 0.96, with the full context on the card. At temperature 0 the 12B with thinking on loops.",
      "url": "https://dev.to/gde/e2b-e4b-or-12b-on-an-8-gb-rtx-3050-serve-gemma-4-e4b-1eji",
      "tags": "gemma, llm, benchmark, ai",
      "reactions": 27,
      "comments": 5,
      "reading_time": 14,
      "author": "xbill"
    },
    {
      "title": "How did you end up in tech, and are you staying?",
      "description": "Last week you showed me where you code. This week I want to know how you ended up there in the first...",
      "url": "https://dev.to/maame-codes/how-did-you-end-up-in-tech-and-are-you-staying-4l9b",
      "tags": "discuss, career, beginners, watercooler",
      "reactions": 167,
      "comments": 77,
      "reading_time": 3,
      "author": "maame-codes"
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
      "forks": 7066,
      "added_stars": 1200,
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
      "forks": 1200,
      "added_stars": 862,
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
      "forks": 9264,
      "added_stars": 1391,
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
      "forks": 20635,
      "added_stars": 156,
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
      "forks": 45980,
      "added_stars": 4277,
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
      "added_stars": 574,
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
      "forks": 8900,
      "added_stars": 309,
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
      "forks": 12635,
      "added_stars": 1681,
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
      "forks": 3071,
      "added_stars": 441,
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
      "forks": 1734,
      "added_stars": 140,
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
      "added_stars": 57,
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
      "title": "Formal Verification, Pac-Man, and Me: 1 + 1 = 2. Until It's 255.",
      "description": "Math says always. Code says until it doesn't.   TL;DR: I read a WIRED story about using math to prove...",
      "url": "https://dev.to/necoz/formal-verification-pac-man-and-me-1-1-2-until-its-255-55e5",
      "tags": "ai, discuss, programming, beginners",
      "reactions": 41,
      "comments": 22,
      "reading_time": 8,
      "author": "earlgreyhot1701d"
    },
    {
      "title": "A Minimal WebMCP Demo in Chrome: Typed, Tested Headless, and Driven by an Agent",
      "description": "One static page registers four WebMCP tools. A type check, a headless Chrome test and Google's webmcp-evals smoke runner verify them with no model and no API key. Driven by webmcp-extension with Gemini, the agent made every expected tool call in 20 of 20 conversations and quoted the page's own count.",
      "url": "https://dev.to/gde/a-minimal-webmcp-demo-in-chrome-typed-tested-headless-and-driven-by-an-agent-109e",
      "tags": "webmcp, chrome, ai, webdev",
      "reactions": 4,
      "comments": 1,
      "reading_time": 11,
      "author": "xbill"
    },
    {
      "title": "No model grades the model. Then who grades the gate?",
      "description": "Sarvar Nadaf built a gate that rejects an AI agent's pull request when the agent cannot prove the...",
      "url": "https://dev.to/nikolai_38/no-model-grades-the-model-then-who-grades-the-gate-i2c",
      "tags": "ai, agents, testing, discuss",
      "reactions": 4,
      "comments": 7,
      "reading_time": 3,
      "author": "nikolai_38"
    },
    {
      "title": "An operator behind the agent: Entra ID sign-ins turned into five-minute tokens across Google Agent Platform and Microsoft Foundry",
      "description": "Contact-centre operators sign in with Entra ID and reach the same AI agents and services as customers. The gateway turns their Entra token into five-minute internal tokens with the same rules, and both gateways can cut a person off on every hop.",
      "url": "https://dev.to/gde/an-operator-behind-the-agent-entra-id-sign-ins-turned-into-five-minute-tokens-across-google-agent-5a2m",
      "tags": "googlecloud, azure, security, ai",
      "reactions": 3,
      "comments": 1,
      "reading_time": 12,
      "author": "migas_moreno"
    },
    {
      "title": "Your git diff says it is safe. Why I built Athena v1.4.0 to check the callers, verify AI edits, and roll back failures bit-for-bit",
      "description": "GitHub: https://github.com/aaryanrwt/athena  Every developer has seen a clean git diff break...",
      "url": "https://dev.to/aaryanrwt/your-git-diff-says-it-is-safe-why-i-built-athena-v140-to-check-the-callers-verify-ai-edits-and-50o0",
      "tags": "opensource, ai, python, git",
      "reactions": 5,
      "comments": 0,
      "reading_time": 3,
      "author": "aaryanrwt"
    },
    {
      "title": "The Uncanny Valley of the Stand-Up",
      "description": "Every morning at 9:02, seven grown adults turn on their cameras and perform a small theatrical ritual...",
      "url": "https://dev.to/debashish_ghosal/the-uncanny-valley-of-the-stand-up-2344",
      "tags": "discuss, ai, career, productivity",
      "reactions": 6,
      "comments": 0,
      "reading_time": 2,
      "author": "debashish_ghosal"
    },
    {
      "title": "I let AI agents run my production site for 6 months. Here's everything they broke.",
      "description": "I'm a student and I run ryzenstudy.com on my own. Students at my university (AKTU) use it to download...",
      "url": "https://dev.to/rajan_nishad/i-let-ai-agents-run-my-production-site-for-6-months-heres-everything-they-broke-1mdh",
      "tags": "ai, discuss, webdev, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "rajan_nishad"
    },
    {
      "title": "Stop Babysitting Claude Code: Approve Its Commands From Your Mac Menu Bar",
      "description": "You ask Claude Code to fix a bug. You switch to your browser while it works. Ten minutes later you...",
      "url": "https://dev.to/kristan_009/stop-babysitting-claude-code-approve-its-commands-from-your-mac-menu-bar-2e22",
      "tags": "ai, xamarin, productivity, opensource",
      "reactions": 1,
      "comments": 1,
      "reading_time": 4,
      "author": "kristan_009"
    },
    {
      "title": "AI Agents Won't Run Your Business Until They Know What's in Your Head",
      "description": "I've been running automated workflows for a few months now. At first, the agents felt almost...",
      "url": "https://dev.to/rolltok/ai-agents-wont-run-your-business-until-they-know-whats-in-your-head-2o5p",
      "tags": "ai, webdev, api, agents",
      "reactions": 1,
      "comments": 0,
      "reading_time": 6,
      "author": "rolltok"
    },
    {
      "title": "Our evidence gate leaked the secret it was built to protect",
      "description": "We built Hisaab (हिसाब, \"the accounts\"). It's an overnight clerk for household bills: it reads the...",
      "url": "https://dev.to/downie_da/our-evidence-gate-leaked-the-secret-it-was-built-to-protect-kog",
      "tags": "ai, security, agents, hackathon",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "downie_da"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "multifasciatus",
      "descendants": 41,
      "id": 50695539,
      "kids": [
        50696169,
        50696156,
        50696028,
        50696012,
        50695952,
        50695853,
        50696291,
        50695879,
        50696365,
        50695810,
        50696132,
        50695881,
        50696019,
        50696117,
        50696053,
        50696056,
        50695751
      ],
      "score": 102,
      "time": 1796010588,
      "title": "Sudoku's Hidden Rule",
      "type": "story",
      "url": "https://cyrusjavan.com/posts/solving-with-uniqueness/"
    },
    {
      "by": "nhatcher",
      "descendants": 119,
      "id": 50693649,
      "kids": [
        50694039,
        50694319,
        50694346,
        50694366,
        50695719,
        50694652,
        50695533,
        50694710,
        50694823,
        50694195,
        50695409,
        50694830,
        50696072,
        50695156,
        50693956,
        50694365,
        50695101,
        50695480,
        50695671,
        50693650,
        50694342,
        50694658,
        50694519
      ],
      "score": 276,
      "text": "<a href=\"https:&#x2F;&#x2F;www.scientificamerican.com&#x2F;article&#x2F;amateur-astronomers-and-ai-spot-a-potential-dwarf-planet&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;www.scientificamerican.com&#x2F;article&#x2F;amateur-astronome...</a>",
      "time": 1795995577,
      "title": "Claude and I found a dwarf planet candidate",
      "type": "story",
      "url": "https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate"
    },
    {
      "by": "mfiguiere",
      "descendants": 87,
      "id": 50693569,
      "kids": [
        50696414,
        50694698,
        50694305,
        50694755,
        50695771,
        50694378,
        50694095,
        50696060,
        50695457,
        50695060,
        50694923,
        50695078,
        50694688,
        50694895
      ],
      "score": 202,
      "time": 1795995108,
      "title": "Post-quantum encryption adoption",
      "type": "story",
      "url": "https://radar.cloudflare.com/post-quantum"
    },
    {
      "by": "fanf2",
      "descendants": 0,
      "id": 50676130,
      "score": 12,
      "time": 1795858929,
      "title": "The state of Rust allocators in 2026: stabilised",
      "type": "story",
      "url": "https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/"
    },
    {
      "by": "illidan1000",
      "descendants": 71,
      "id": 50693701,
      "kids": [
        50695216,
        50695857,
        50696316,
        50695692,
        50696052,
        50695735,
        50695573,
        50695470,
        50695614
      ],
      "score": 115,
      "time": 1795995762,
      "title": "Ozempic indirectly boosts fertility, causing surprise pregnancies",
      "type": "story",
      "url": "https://health.clevelandclinic.org/ozempic-babies"
    },
    {
      "by": "madflojo",
      "descendants": 88,
      "id": 50689816,
      "kids": [
        50690226,
        50694461,
        50690731,
        50690290,
        50693629,
        50690475,
        50690495,
        50693119,
        50694956,
        50690863,
        50692396,
        50690614,
        50694414,
        50694152,
        50690803,
        50692061,
        50694400,
        50691867,
        50693144,
        50692409,
        50690173,
        50691015,
        50691362,
        50692530,
        50691238,
        50690269,
        50690243,
        50690843,
        50696432,
        50694657,
        50695698,
        50695284,
        50693470,
        50694690,
        50691555,
        50690312,
        50691687,
        50691456,
        50690399
      ],
      "score": 367,
      "time": 1795971774,
      "title": "If you want failover to work well, use it often",
      "type": "story",
      "url": "https://bencane.com/posts/2026-11-25-failover-often/"
    },
    {
      "by": "ingve",
      "descendants": 48,
      "id": 50693617,
      "kids": [
        50694162,
        50696293,
        50694870,
        50695270,
        50694139,
        50694924,
        50695009,
        50695310,
        50694885,
        50694031,
        50696082,
        50696352,
        50694284,
        50695972,
        50695165,
        50694066,
        50693841,
        50695463,
        50695289,
        50694869,
        50694856,
        50695376
      ],
      "score": 116,
      "time": 1795995379,
      "title": "Self-hosted software development factory",
      "type": "story",
      "url": "https://kudmitry.com/articles/self-hosted-software-development-factory/"
    },
    {
      "by": "hermitdev",
      "descendants": 1,
      "id": 50673375,
      "kids": [
        50696047
      ],
      "score": 13,
      "time": 1795828110,
      "title": "Historic Great Lakes Bulker Departs for Boneyard",
      "type": "story",
      "url": "https://maritime-executive.com/article/historic-great-lakes-bulker-set-to-depart-for-boneyard"
    },
    {
      "by": "hackthemack",
      "descendants": 22,
      "id": 50693623,
      "kids": [
        50694742,
        50693895,
        50694546,
        50695036,
        50694155,
        50694721,
        50696447
      ],
      "score": 75,
      "time": 1795995414,
      "title": "Cyanobacterium can adapt to simulated Martian conditions",
      "type": "story",
      "url": "https://bioengineer.org/simulated-martian-conditions-reshape-cyanobacterial-growth-and-lipid-metabolism-for-space-missions/"
    },
    {
      "by": "umerf",
      "descendants": 10,
      "id": 50694650,
      "kids": [
        50695185,
        50695873,
        50695269,
        50695946,
        50695370,
        50695541,
        50696303
      ],
      "score": 52,
      "time": 1796002811,
      "title": "Lessons from Charlie Munger's Harvard School Commencement Speech",
      "type": "story",
      "url": "https://www.umr.io/blog/charlie-munger-harvard-speech"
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
      "by": "multifasciatus",
      "descendants": 41,
      "id": 50695539,
      "kids": [
        50696169,
        50696156,
        50696028,
        50696012,
        50695952,
        50695853,
        50696291,
        50695879,
        50696365,
        50695810,
        50696132,
        50695881,
        50696019,
        50696117,
        50696053,
        50696056,
        50695751
      ],
      "score": 102,
      "time": 1796010588,
      "title": "Sudoku's Hidden Rule",
      "type": "story",
      "url": "https://cyrusjavan.com/posts/solving-with-uniqueness/"
    },
    {
      "by": "nhatcher",
      "descendants": 119,
      "id": 50693649,
      "kids": [
        50694039,
        50694319,
        50694346,
        50694366,
        50695719,
        50694652,
        50695533,
        50694710,
        50694823,
        50694195,
        50695409,
        50694830,
        50696072,
        50695156,
        50693956,
        50694365,
        50695101,
        50695480,
        50695671,
        50693650,
        50694342,
        50694658,
        50694519
      ],
      "score": 276,
      "text": "<a href=\"https:&#x2F;&#x2F;www.scientificamerican.com&#x2F;article&#x2F;amateur-astronomers-and-ai-spot-a-potential-dwarf-planet&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;www.scientificamerican.com&#x2F;article&#x2F;amateur-astronome...</a>",
      "time": 1795995577,
      "title": "Claude and I found a dwarf planet candidate",
      "type": "story",
      "url": "https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate"
    },
    {
      "by": "mfiguiere",
      "descendants": 87,
      "id": 50693569,
      "kids": [
        50696414,
        50694698,
        50694305,
        50694755,
        50695771,
        50694378,
        50694095,
        50696060,
        50695457,
        50695060,
        50694923,
        50695078,
        50694688,
        50694895
      ],
      "score": 202,
      "time": 1795995108,
      "title": "Post-quantum encryption adoption",
      "type": "story",
      "url": "https://radar.cloudflare.com/post-quantum"
    },
    {
      "by": "fanf2",
      "descendants": 0,
      "id": 50676130,
      "score": 12,
      "time": 1795858929,
      "title": "The state of Rust allocators in 2026: stabilised",
      "type": "story",
      "url": "https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/"
    },
    {
      "by": "illidan1000",
      "descendants": 71,
      "id": 50693701,
      "kids": [
        50695216,
        50695857,
        50696316,
        50695692,
        50696052,
        50695735,
        50695573,
        50695470,
        50695614
      ],
      "score": 115,
      "time": 1795995762,
      "title": "Ozempic indirectly boosts fertility, causing surprise pregnancies",
      "type": "story",
      "url": "https://health.clevelandclinic.org/ozempic-babies"
    },
    {
      "by": "madflojo",
      "descendants": 88,
      "id": 50689816,
      "kids": [
        50690226,
        50694461,
        50690731,
        50690290,
        50693629,
        50690475,
        50690495,
        50693119,
        50694956,
        50690863,
        50692396,
        50690614,
        50694414,
        50694152,
        50690803,
        50692061,
        50694400,
        50691867,
        50693144,
        50692409,
        50690173,
        50691015,
        50691362,
        50692530,
        50691238,
        50690269,
        50690243,
        50690843,
        50696432,
        50694657,
        50695698,
        50695284,
        50693470,
        50694690,
        50691555,
        50690312,
        50691687,
        50691456,
        50690399
      ],
      "score": 367,
      "time": 1795971774,
      "title": "If you want failover to work well, use it often",
      "type": "story",
      "url": "https://bencane.com/posts/2026-11-25-failover-often/"
    },
    {
      "by": "ingve",
      "descendants": 48,
      "id": 50693617,
      "kids": [
        50694162,
        50696293,
        50694870,
        50695270,
        50694139,
        50694924,
        50695009,
        50695310,
        50694885,
        50694031,
        50696082,
        50696352,
        50694284,
        50695972,
        50695165,
        50694066,
        50693841,
        50695463,
        50695289,
        50694869,
        50694856,
        50695376
      ],
      "score": 116,
      "time": 1795995379,
      "title": "Self-hosted software development factory",
      "type": "story",
      "url": "https://kudmitry.com/articles/self-hosted-software-development-factory/"
    },
    {
      "by": "hermitdev",
      "descendants": 1,
      "id": 50673375,
      "kids": [
        50696047
      ],
      "score": 13,
      "time": 1795828110,
      "title": "Historic Great Lakes Bulker Departs for Boneyard",
      "type": "story",
      "url": "https://maritime-executive.com/article/historic-great-lakes-bulker-set-to-depart-for-boneyard"
    },
    {
      "by": "hackthemack",
      "descendants": 22,
      "id": 50693623,
      "kids": [
        50694742,
        50693895,
        50694546,
        50695036,
        50694155,
        50694721,
        50696447
      ],
      "score": 75,
      "time": 1795995414,
      "title": "Cyanobacterium can adapt to simulated Martian conditions",
      "type": "story",
      "url": "https://bioengineer.org/simulated-martian-conditions-reshape-cyanobacterial-growth-and-lipid-metabolism-for-space-missions/"
    },
    {
      "by": "umerf",
      "descendants": 10,
      "id": 50694650,
      "kids": [
        50695185,
        50695873,
        50695269,
        50695946,
        50695370,
        50695541,
        50696303
      ],
      "score": 52,
      "time": 1796002811,
      "title": "Lessons from Charlie Munger's Harvard School Commencement Speech",
      "type": "story",
      "url": "https://www.umr.io/blog/charlie-munger-harvard-speech"
    },
    {
      "by": "hvp1621",
      "descendants": 71,
      "id": 50689903,
      "kids": [
        50690536,
        50690631,
        50690200,
        50690220,
        50690136,
        50691621,
        50692458,
        50690714,
        50690429,
        50690470,
        50690187,
        50692255,
        50690287,
        50690247,
        50691504,
        50690996,
        50690524,
        50690281,
        50690411,
        50696077
      ],
      "score": 217,
      "time": 1795972322,
      "title": "TrojanMaxxing: One-shotting VLM backdoors with weight-space programming",
      "type": "story",
      "url": "https://arxiv.org/abs/2611.27425"
    },
    {
      "by": "Sir_Twist",
      "descendants": 25,
      "id": 50669096,
      "kids": [
        50696337,
        50695723,
        50694928,
        50694576,
        50695594,
        50695769,
        50695308,
        50694935,
        50696161
      ],
      "score": 51,
      "time": 1795799251,
      "title": "How to Brew Solar Powered Coffee",
      "type": "story",
      "url": "https://solar.lowtechmagazine.com/2025/11/how-to-brew-solar-powered-coffee/"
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
      "title": "Post-quantum cryptography is breaking government censors",
      "url": "https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors",
      "score": 83,
      "comments": 3,
      "tags": [
        "cryptography",
        "networking"
      ],
      "id": "jjotej"
    },
    {
      "title": "Why I can't sell you a €1 email inbox",
      "url": "https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/",
      "score": 56,
      "comments": 8,
      "tags": [
        "email",
        "law"
      ],
      "id": "foohpo"
    },
    {
      "title": "Would you reconsider your Tufte CSS sidenotes?",
      "url": "https://kyo.iroiro.party/en/posts/why-not-tufte-css/",
      "score": 37,
      "comments": 8,
      "tags": [
        "a11y",
        "css",
        "design"
      ],
      "id": "i4igjb"
    },
    {
      "title": "A decades-old bug in Knuth's long division",
      "url": "https://kolja.rs/algorithm-d/",
      "score": 25,
      "comments": 1,
      "tags": [
        "art",
        "compsci",
        "math",
        "programming"
      ],
      "id": "jdzzdn"
    },
    {
      "title": "I wrote a (free) book on Quantum Computing for Software Engineers",
      "url": "https://leanpub.com/quantum-computing-for-software-engineers",
      "score": 25,
      "comments": 6,
      "tags": [
        "compsci"
      ],
      "id": "abzfxx"
    },
    {
      "title": "Gram 3.6.1 released",
      "url": "https://gram-editor.com/posts/release-3.6.1/",
      "score": 13,
      "comments": 1,
      "tags": [
        "editors",
        "release"
      ],
      "id": "6eokxr"
    },
    {
      "title": "I ported my Vulkan game engine to macOS in one day",
      "url": "https://gamesbymason.com/blog/2026/porting-nyc-to-macos/",
      "score": 14,
      "comments": 0,
      "tags": [
        "games",
        "zig"
      ],
      "id": "refvpj"
    },
    {
      "title": "Go proposal tracker",
      "url": "https://antonz.org/go-proposals/",
      "score": 28,
      "comments": 3,
      "tags": [
        "go"
      ],
      "id": "rrfyeb"
    },
    {
      "title": "Knuth: Moratorium on Bug Reports",
      "url": "https://www-cs-faculty.stanford.edu/~knuth/moratorium.html",
      "score": 93,
      "comments": 20,
      "tags": [
        "art"
      ],
      "id": "xkvuyy"
    },
    {
      "title": "A `fork(2)` in the road",
      "url": "https://brandur.org/fragments/fork-in-the-road",
      "score": 5,
      "comments": 4,
      "tags": [
        "databases"
      ],
      "id": "uxrpca"
    }
  ]
}
```

