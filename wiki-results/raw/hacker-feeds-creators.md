# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-04 06:26:49 UTC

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
      "title": "How I Turned Gemini Neon Into a Full Video Production Pipeline",
      "description": "Part of my job as a staff engineer at Google Cloud is creating content: videos, blogs, and...",
      "url": "https://dev.to/googleai/how-i-turned-gemini-neon-into-a-full-video-production-pipeline-2k85",
      "tags": "ai, googlecloud, gemini, agents",
      "reactions": 28,
      "comments": 3,
      "reading_time": 3,
      "author": "patrickjohnkelly"
    },
    {
      "title": "Do Better WebMCP Descriptions Improve Tool Selection? Build a Controlled Evaluation",
      "description": "A description such as “Prepare event” leaves several interpretations open. Does the tool read the...",
      "url": "https://dev.to/gde/do-better-webmcp-descriptions-improve-tool-selection-build-a-controlled-evaluation-10ai",
      "tags": "mcp, ai, testing, typescript",
      "reactions": 19,
      "comments": 17,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Building AI Better and Building Better AI, One Cyberdeck at a Time",
      "description": "Hello, all! Been a while. There's a reason for that...I've been busy standing up a nonprofit! And...",
      "url": "https://dev.to/heraistudio/building-ai-better-and-building-better-ai-one-cyberdeck-at-a-time-1pnc",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 11,
      "comments": 1,
      "reading_time": 4,
      "author": "jenlooper"
    },
    {
      "title": "Gemma 4 E2B on a Laptop's Integrated Radeon GPU with llama.cpp Vulkan and a Speculative Drafter",
      "description": "The GPU in an ordinary laptop can run a current language model. The integrated Vega-generation Radeon of a Ryzen 5 7530U, with a 2 GiB slice of 8 GiB of RAM and no official ROCm support, serves Gemma 4 E2B at about 30 tokens a second through llama.cpp Vulkan, and about 41 with a 2-token drafter, at GSM8K 0.90 and BFCL simple 0.92.",
      "url": "https://dev.to/gde/gemma-4-e2b-on-a-laptops-integrated-radeon-gpu-with-llamacpp-vulkan-and-a-speculative-drafter-nif",
      "tags": "gemma, vulkan, llm, amd",
      "reactions": 18,
      "comments": 0,
      "reading_time": 14,
      "author": "xbill"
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
      "title": "What Breaks After You Ship With AI?",
      "description": "Hi friends! 👋 I'm so excited! I've been counting down the days, and the first episode of the new...",
      "url": "https://dev.to/codenewbie/what-breaks-after-you-ship-with-ai-1bb6",
      "tags": "codenewbie, podcast, ai, beginners",
      "reactions": 21,
      "comments": 0,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Declarative WebMCP in React: Read the Form Before Updating State",
      "description": "React state and browser-managed form values do not always have the same owner. That becomes...",
      "url": "https://dev.to/gde/declarative-webmcp-in-react-read-the-form-before-updating-state-ogn",
      "tags": "mcp, react, typescript, webdev",
      "reactions": 24,
      "comments": 6,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Welcome Thread - v404",
      "description": "Leave a comment below to introduce yourself! You can talk about what brought you here, what you're...",
      "url": "https://dev.to/sloan/welcome-thread-v404-4kdh",
      "tags": "welcome",
      "reactions": 31,
      "comments": 151,
      "reading_time": 1,
      "author": "sloan"
    },
    {
      "title": "The mental toll of working in tech",
      "description": "Hi folks! 👋 It's been a while since I last wrote here. As some of you may remember, some time ago I...",
      "url": "https://dev.to/klaudiagrz/the-mental-toll-of-working-in-tech-2m6k",
      "tags": "mentalhealth, discuss, career",
      "reactions": 168,
      "comments": 95,
      "reading_time": 7,
      "author": "klaudiagrz"
    },
    {
      "title": "Gemma 4 as an Agent on an 8 GB GPU: E2B, E4B or 12B?",
      "description": "Gemma 4 12B, as served on an 8 GB RTX 3050, answered 485 of 500 tool-calling tasks. E4B needs thinking on to reach 435, at 2.19x the time; E2B misses most of them. For an agent on this card, serve the 12B with its drafter.",
      "url": "https://dev.to/gde/gemma-4-as-an-agent-on-an-8-gb-gpu-e2b-e4b-or-12b-4l8",
      "tags": "gemma, llm, agents, ai",
      "reactions": 24,
      "comments": 15,
      "reading_time": 12,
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
      "author": "Anil-matcha",
      "repo": "Open-Generative-AI",
      "avatar": "https://github.com/Anil-matcha.png",
      "repo_link": "https://github.com/Anil-matcha/Open-Generative-AI",
      "desc": "Uncensored AI Image & Video Generator — Free AI image & video generation studio with 800+ models (Flux, Midjourney, Kling, Sora, Veo). No content filters. Self-hosted, MIT licensed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7208,
      "added_stars": 1153,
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
      "forks": 1223,
      "added_stars": 600,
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
      "forks": 9493,
      "added_stars": 1420,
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
      "forks": 20637,
      "added_stars": 169,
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
      "forks": 46303,
      "added_stars": 4900,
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
      "forks": 5993,
      "added_stars": 513,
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
      "forks": 8906,
      "added_stars": 292,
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
      "forks": 12745,
      "added_stars": 1920,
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
      "forks": 3095,
      "added_stars": 463,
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
      "forks": 1738,
      "added_stars": 109,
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
      "added_stars": 86,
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
      "title": "How I Turned Gemini Neon Into a Full Video Production Pipeline",
      "description": "Part of my job as a staff engineer at Google Cloud is creating content: videos, blogs, and...",
      "url": "https://dev.to/googleai/how-i-turned-gemini-neon-into-a-full-video-production-pipeline-2k85",
      "tags": "ai, googlecloud, gemini, agents",
      "reactions": 28,
      "comments": 3,
      "reading_time": 3,
      "author": "patrickjohnkelly"
    },
    {
      "title": "What to do when users create multiple accounts to abuse your AI",
      "description": "Someone made six Google accounts to keep playing my AI game for free. Catching them took me deep into what your browser tells any website about you, without asking.",
      "url": "https://dev.to/hiper2d/what-to-do-when-users-create-multiple-accounts-to-abuse-your-ai-3mb2",
      "tags": "ai, webdev, security, privacy",
      "reactions": 80,
      "comments": 112,
      "reading_time": 10,
      "author": "hiper2d"
    },
    {
      "title": "Do Better WebMCP Descriptions Improve Tool Selection? Build a Controlled Evaluation",
      "description": "A description such as “Prepare event” leaves several interpretations open. Does the tool read the...",
      "url": "https://dev.to/gde/do-better-webmcp-descriptions-improve-tool-selection-build-a-controlled-evaluation-10ai",
      "tags": "mcp, ai, testing, typescript",
      "reactions": 19,
      "comments": 17,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Building AI Better and Building Better AI, One Cyberdeck at a Time",
      "description": "Hello, all! Been a while. There's a reason for that...I've been busy standing up a nonprofit! And...",
      "url": "https://dev.to/heraistudio/building-ai-better-and-building-better-ai-one-cyberdeck-at-a-time-1pnc",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 11,
      "comments": 1,
      "reading_time": 4,
      "author": "jenlooper"
    },
    {
      "title": "Catbot Skin Update and Performance Optimization 🪞",
      "description": "I had previously written a post about an attempt to create Catbot's fur by hand, and I was making...",
      "url": "https://dev.to/annavi11arrea1/catbot-skin-update-and-performance-optimization-1n5g",
      "tags": "ai, blender, claude, webdev",
      "reactions": 10,
      "comments": 2,
      "reading_time": 2,
      "author": "annavi11arrea1"
    },
    {
      "title": "Blunt Instrument, On Purpose: CodeNewbie's Podcast Has Me Thinking!",
      "description": "TL;DR: The CodeNewbie Podcast is back, and its season opener got me thinking about how differently...",
      "url": "https://dev.to/earlgreyhot1701d/blunt-instrument-on-purpose-codenewbies-podcast-has-me-thinking-1p1d",
      "tags": "ai, beginners, codenewbie, discuss",
      "reactions": 22,
      "comments": 4,
      "reading_time": 5,
      "author": "earlgreyhot1701d"
    },
    {
      "title": "My AI writes your health insurance appeal for 9 cents. Then a second AI grades its citations.",
      "description": "Your insurer can say no in one paragraph.  Saying no back takes a clinical policy, a medical...",
      "url": "https://dev.to/codeswithroh/my-ai-writes-your-health-insurance-appeal-for-9-cents-then-a-second-ai-grades-its-citations-45o4",
      "tags": "ai, showdev, nextjs, llm",
      "reactions": 5,
      "comments": 0,
      "reading_time": 6,
      "author": "codeswithroh"
    },
    {
      "title": "Try baymutt! An agent-native, zero-knowledge secret store.",
      "description": "Why traditional secret managers break down with parallel coding agents, and how baymutt fixes it with single-link asks, scoped expiring keys, and zero-knowledge encryption.",
      "url": "https://dev.to/ycmjason/try-baymutt-an-agent-native-zero-knowledge-secret-store-7o0",
      "tags": "ai, security, devtools, opensource",
      "reactions": 1,
      "comments": 0,
      "reading_time": 4,
      "author": "ycmjason"
    },
    {
      "title": "I Re-Saved 41 Traces With the Search Text In. Threshold 2 Still Doesn't Work",
      "description": "Threshold Flagged (was) Correct answers flagged (was) Of the 30, dropped     2 70 (93) 9...",
      "url": "https://dev.to/aheadkit/i-re-saved-41-traces-with-the-search-text-in-threshold-2-still-doesnt-work-8cj",
      "tags": "ai, agents, programming, testing",
      "reactions": 1,
      "comments": 2,
      "reading_time": 4,
      "author": "aheadkit"
    },
    {
      "title": "AI Just Scared the NSA Into Post-Quantum Cryptography",
      "description": "When eight of tech’s fiercest rivals publish the exact same warning on the exact same day, stop...",
      "url": "https://dev.to/unicodeveloper/ai-just-scared-the-nsa-into-post-quantum-cryptography-40hh",
      "tags": "ai, security, cryptography, webdev",
      "reactions": 9,
      "comments": 2,
      "reading_time": 12,
      "author": "unicodeveloper"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "FiderHi",
      "descendants": 2,
      "id": 50756380,
      "kids": [
        50757045,
        50756705,
        50756876,
        50756591,
        50756470
      ],
      "score": 56,
      "time": 1796357826,
      "title": "Memtest86 v9.10 adds NUMA support for multi-socket servers",
      "type": "story",
      "url": "https://github.com/memtest86plus/memtest86plus/releases/tag/v9.10"
    },
    {
      "by": "arwt",
      "descendants": 6,
      "id": 50756729,
      "kids": [
        50757141,
        50757108,
        50757044,
        50757114
      ],
      "score": 32,
      "time": 1796361416,
      "title": "Keeping HTTPS Connections Safe in Chrome",
      "type": "story",
      "url": "https://blog.google/security/keeping-https-connections-safe-in-chrome/"
    },
    {
      "by": "James_Stryker_D",
      "descendants": 209,
      "id": 50754860,
      "kids": [
        50756211,
        50755815,
        50756593,
        50755454,
        50755503,
        50755042,
        50757080,
        50756451,
        50755154,
        50755473,
        50756245,
        50755966,
        50756916,
        50755518,
        50755703,
        50756074,
        50756834,
        50755136,
        50756513,
        50755418,
        50757016,
        50756038,
        50756717,
        50755873,
        50756516,
        50756625,
        50756471,
        50755865,
        50755784,
        50755065,
        50755327,
        50755945,
        50756334,
        50756632,
        50755936,
        50755878,
        50755135,
        50754861,
        50755676,
        50756801,
        50755196,
        50755528,
        50755304,
        50755723,
        50755839,
        50756407,
        50755599,
        50756062,
        50755837,
        50755746,
        50755016,
        50757051,
        50756288,
        50755711,
        50755906,
        50756444,
        50756139,
        50755392,
        50755105,
        50755104,
        50756381,
        50755753,
        50755810,
        50755969,
        50755812,
        50756533,
        50756924,
        50755684,
        50755458,
        50755391,
        50755209,
        50755470,
        50755920,
        50755860,
        50754981
      ],
      "score": 367,
      "text": "Author here. I’m a career mechanical&#x2F;product-design engineer (23 years in hardware, first real software build) who left Big Tech in April to build a first-principles engineering physics engine solo with coding agents (LLMs formulate symbolic residual equations R(x) = 0), and an independent deterministic solver handles all the math and goal-seeking.<p>Across 1,000+ sessions, ~300k LOC, and a test suite ~75% the size of the product, the most surprising part was Week 2: newer frontier models obsoleted most of my 5-month, 89-step stateless pipeline, letting me refactor down to 15 steps and delete ~100k LOC while making the engine stronger across new domains.<p>Happy to answer technical questions on preventing architectural drift across 1,000+ agent sessions, solver&#x2F;LLM boundaries, or the 89→15 step rebuild.",
      "time": 1796345748,
      "title": "I quit big tech to build with AI",
      "type": "story",
      "url": "https://drawsolve.com/blog/building-with-ai"
    },
    {
      "by": "Philpax",
      "descendants": 89,
      "id": 50755448,
      "kids": [
        50755735,
        50755597,
        50756427,
        50756252,
        50755672,
        50755642,
        50756539,
        50755828,
        50756169,
        50755621,
        50756359,
        50755615,
        50756991,
        50756597,
        50756043,
        50756668,
        50756617,
        50755535,
        50755949,
        50756629,
        50756166,
        50756173,
        50756827,
        50755787,
        50756086
      ],
      "score": 466,
      "text": "<a href=\"https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;models&#x2F;qwen4-35b-a3b\" rel=\"nofollow\">https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;models&#x2F;qwen4-35b-a3b</a>",
      "time": 1796350332,
      "title": "Qwen4-35B-A3B",
      "type": "story",
      "url": "https://huggingface.co/Qwen/Qwen4-35B-A3B"
    },
    {
      "by": "ModelForge",
      "descendants": 487,
      "id": 50748168,
      "kids": [
        50749359,
        50748877,
        50749936,
        50750500,
        50751997,
        50748817,
        50749842,
        50750657,
        50753026,
        50749725,
        50748911,
        50756616,
        50750472,
        50749623,
        50748828,
        50748841,
        50752259,
        50754245,
        50753568,
        50754636,
        50752584,
        50755290,
        50755846,
        50754872,
        50750460,
        50749515,
        50752669,
        50750969,
        50750190,
        50754353,
        50756008,
        50748824,
        50757070,
        50749056,
        50755704,
        50750580,
        50749695,
        50749080,
        50750485,
        50754127,
        50753304,
        50750009,
        50748964,
        50749176,
        50753769,
        50751107,
        50750565,
        50749935,
        50748788,
        50749799,
        50750249,
        50751702,
        50749600,
        50749542,
        50753242,
        50750651,
        50749195,
        50749770,
        50749937,
        50749581,
        50749272,
        50748739
      ],
      "score": 608,
      "time": 1796314977,
      "title": "How far behind are open-weight models?",
      "type": "story",
      "url": "https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html"
    },
    {
      "by": "bobbitybobob",
      "descendants": 58,
      "id": 50751970,
      "kids": [
        50753354,
        50752557,
        50752344,
        50755217,
        50753079,
        50753361,
        50755868,
        50754338,
        50752952,
        50752527,
        50755226,
        50754956,
        50755421,
        50752332,
        50752569,
        50755975,
        50755017,
        50756167,
        50755187,
        50755564,
        50754373,
        50752431,
        50753575
      ],
      "score": 283,
      "time": 1796329854,
      "title": "Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090",
      "type": "story",
      "url": "https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090"
    },
    {
      "by": "kylebarron",
      "descendants": 269,
      "id": 50749139,
      "kids": [
        50750082,
        50751517,
        50756988,
        50750282,
        50749722,
        50749885,
        50751208,
        50756756,
        50750021,
        50750040,
        50752470,
        50751010,
        50751136,
        50751237,
        50753001,
        50752338,
        50752612,
        50755198,
        50756398,
        50755493,
        50753740,
        50751834,
        50753580,
        50749753,
        50751713,
        50750592,
        50749612,
        50752373,
        50749883,
        50753291,
        50752013,
        50749628,
        50755054,
        50756847,
        50750769,
        50750447,
        50751373,
        50750132,
        50750801,
        50756791,
        50753209,
        50751765,
        50749498,
        50750554,
        50751853,
        50755769,
        50750380,
        50751233,
        50756900,
        50750073,
        50751583,
        50754016,
        50750395,
        50753051,
        50750505,
        50751739,
        50750767,
        50752889,
        50749708,
        50752281,
        50752588,
        50750333,
        50751068,
        50749971,
        50749836,
        50754295,
        50752847,
        50749958,
        50752179,
        50750077,
        50750909,
        50753320,
        50751917,
        50751122,
        50752111,
        50749939,
        50749992,
        50750695,
        50751526,
        50752228,
        50751306,
        50751473,
        50751592,
        50750753,
        50750699,
        50750370,
        50751493,
        50750252,
        50751171,
        50754592,
        50750163,
        50750837
      ],
      "score": 784,
      "time": 1796318453,
      "title": "Rex is now available to everyone",
      "type": "story",
      "url": "https://www.superlogical.com/updates/rex-available-to-everyone"
    },
    {
      "by": "tatersolid",
      "descendants": 66,
      "id": 50750276,
      "kids": [
        50750704,
        50755333,
        50750610,
        50751641,
        50756018,
        50754692,
        50750842,
        50753028,
        50756877,
        50756262,
        50756384,
        50755974,
        50755390,
        50756322,
        50753803,
        50752345,
        50751318,
        50755617,
        50751506,
        50751337
      ],
      "score": 381,
      "time": 1796322542,
      "title": "Post-quantum key exchange in Tailscale v1.106",
      "type": "story",
      "url": "https://tailscale.com/blog/pqc-key-exchange"
    },
    {
      "by": "jupenur",
      "descendants": 420,
      "id": 50744609,
      "kids": [
        50744826,
        50749307,
        50744720,
        50744789,
        50749338,
        50745079,
        50752782,
        50750546,
        50748054,
        50745852,
        50744699,
        50750419,
        50749417,
        50748793,
        50751931,
        50746408,
        50744695,
        50744904,
        50747772,
        50748432,
        50745445,
        50750425,
        50749062,
        50750208,
        50744759,
        50745319,
        50747401,
        50746276,
        50744837,
        50745965,
        50744925,
        50746262,
        50746929,
        50746185,
        50749463,
        50756429,
        50748889,
        50748370,
        50744732,
        50751911,
        50744774,
        50747097,
        50751753,
        50747355,
        50747700,
        50753134,
        50744921,
        50748265,
        50750026,
        50744676,
        50746573,
        50744792,
        50745188,
        50745307,
        50749289,
        50747495,
        50744677,
        50746568,
        50752036,
        50744953,
        50752835,
        50744763,
        50744729,
        50750378,
        50748520,
        50744912,
        50749125,
        50748984,
        50746191,
        50747357,
        50746958
      ],
      "score": 802,
      "time": 1796300798,
      "title": "Cloudflare will be fully post-quantum in 2027",
      "type": "story",
      "url": "https://blog.cloudflare.com/project-quantum-leap/"
    },
    {
      "by": "cmrdporcupine",
      "descendants": 156,
      "id": 50747624,
      "kids": [
        50751910,
        50748813,
        50749355,
        50750192,
        50750088,
        50748680,
        50749034,
        50748746,
        50756127,
        50748719,
        50752347,
        50749764,
        50749606,
        50748857,
        50748908,
        50748791,
        50754394,
        50750383,
        50748909,
        50756976,
        50749014,
        50751364,
        50748963,
        50750051,
        50754893,
        50752886,
        50748727,
        50748862
      ],
      "score": 465,
      "time": 1796313154,
      "title": "MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model",
      "type": "story",
      "url": "https://github.com/MiniMax-AI/MiniMax-M4"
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
      "by": "FiderHi",
      "descendants": 2,
      "id": 50756380,
      "kids": [
        50757045,
        50756705,
        50756876,
        50756591,
        50756470
      ],
      "score": 56,
      "time": 1796357826,
      "title": "Memtest86 v9.10 adds NUMA support for multi-socket servers",
      "type": "story",
      "url": "https://github.com/memtest86plus/memtest86plus/releases/tag/v9.10"
    },
    {
      "by": "arwt",
      "descendants": 6,
      "id": 50756729,
      "kids": [
        50757141,
        50757108,
        50757044,
        50757114
      ],
      "score": 32,
      "time": 1796361416,
      "title": "Keeping HTTPS Connections Safe in Chrome",
      "type": "story",
      "url": "https://blog.google/security/keeping-https-connections-safe-in-chrome/"
    },
    {
      "by": "James_Stryker_D",
      "descendants": 209,
      "id": 50754860,
      "kids": [
        50756211,
        50755815,
        50756593,
        50755454,
        50755503,
        50755042,
        50757080,
        50756451,
        50755154,
        50755473,
        50756245,
        50755966,
        50756916,
        50755518,
        50755703,
        50756074,
        50756834,
        50755136,
        50756513,
        50755418,
        50757016,
        50756038,
        50756717,
        50755873,
        50756516,
        50756625,
        50756471,
        50755865,
        50755784,
        50755065,
        50755327,
        50755945,
        50756334,
        50756632,
        50755936,
        50755878,
        50755135,
        50754861,
        50755676,
        50756801,
        50755196,
        50755528,
        50755304,
        50755723,
        50755839,
        50756407,
        50755599,
        50756062,
        50755837,
        50755746,
        50755016,
        50757051,
        50756288,
        50755711,
        50755906,
        50756444,
        50756139,
        50755392,
        50755105,
        50755104,
        50756381,
        50755753,
        50755810,
        50755969,
        50755812,
        50756533,
        50756924,
        50755684,
        50755458,
        50755391,
        50755209,
        50755470,
        50755920,
        50755860,
        50754981
      ],
      "score": 367,
      "text": "Author here. I’m a career mechanical&#x2F;product-design engineer (23 years in hardware, first real software build) who left Big Tech in April to build a first-principles engineering physics engine solo with coding agents (LLMs formulate symbolic residual equations R(x) = 0), and an independent deterministic solver handles all the math and goal-seeking.<p>Across 1,000+ sessions, ~300k LOC, and a test suite ~75% the size of the product, the most surprising part was Week 2: newer frontier models obsoleted most of my 5-month, 89-step stateless pipeline, letting me refactor down to 15 steps and delete ~100k LOC while making the engine stronger across new domains.<p>Happy to answer technical questions on preventing architectural drift across 1,000+ agent sessions, solver&#x2F;LLM boundaries, or the 89→15 step rebuild.",
      "time": 1796345748,
      "title": "I quit big tech to build with AI",
      "type": "story",
      "url": "https://drawsolve.com/blog/building-with-ai"
    },
    {
      "by": "Philpax",
      "descendants": 89,
      "id": 50755448,
      "kids": [
        50755735,
        50755597,
        50756427,
        50756252,
        50755672,
        50755642,
        50756539,
        50755828,
        50756169,
        50755621,
        50756359,
        50755615,
        50756991,
        50756597,
        50756043,
        50756668,
        50756617,
        50755535,
        50755949,
        50756629,
        50756166,
        50756173,
        50756827,
        50755787,
        50756086
      ],
      "score": 466,
      "text": "<a href=\"https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;models&#x2F;qwen4-35b-a3b\" rel=\"nofollow\">https:&#x2F;&#x2F;artificialanalysis.ai&#x2F;models&#x2F;qwen4-35b-a3b</a>",
      "time": 1796350332,
      "title": "Qwen4-35B-A3B",
      "type": "story",
      "url": "https://huggingface.co/Qwen/Qwen4-35B-A3B"
    },
    {
      "by": "ModelForge",
      "descendants": 487,
      "id": 50748168,
      "kids": [
        50749359,
        50748877,
        50749936,
        50750500,
        50751997,
        50748817,
        50749842,
        50750657,
        50753026,
        50749725,
        50748911,
        50756616,
        50750472,
        50749623,
        50748828,
        50748841,
        50752259,
        50754245,
        50753568,
        50754636,
        50752584,
        50755290,
        50755846,
        50754872,
        50750460,
        50749515,
        50752669,
        50750969,
        50750190,
        50754353,
        50756008,
        50748824,
        50757070,
        50749056,
        50755704,
        50750580,
        50749695,
        50749080,
        50750485,
        50754127,
        50753304,
        50750009,
        50748964,
        50749176,
        50753769,
        50751107,
        50750565,
        50749935,
        50748788,
        50749799,
        50750249,
        50751702,
        50749600,
        50749542,
        50753242,
        50750651,
        50749195,
        50749770,
        50749937,
        50749581,
        50749272,
        50748739
      ],
      "score": 608,
      "time": 1796314977,
      "title": "How far behind are open-weight models?",
      "type": "story",
      "url": "https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html"
    },
    {
      "by": "bobbitybobob",
      "descendants": 58,
      "id": 50751970,
      "kids": [
        50753354,
        50752557,
        50752344,
        50755217,
        50753079,
        50753361,
        50755868,
        50754338,
        50752952,
        50752527,
        50755226,
        50754956,
        50755421,
        50752332,
        50752569,
        50755975,
        50755017,
        50756167,
        50755187,
        50755564,
        50754373,
        50752431,
        50753575
      ],
      "score": 283,
      "time": 1796329854,
      "title": "Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090",
      "type": "story",
      "url": "https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090"
    },
    {
      "by": "kylebarron",
      "descendants": 269,
      "id": 50749139,
      "kids": [
        50750082,
        50751517,
        50756988,
        50750282,
        50749722,
        50749885,
        50751208,
        50756756,
        50750021,
        50750040,
        50752470,
        50751010,
        50751136,
        50751237,
        50753001,
        50752338,
        50752612,
        50755198,
        50756398,
        50755493,
        50753740,
        50751834,
        50753580,
        50749753,
        50751713,
        50750592,
        50749612,
        50752373,
        50749883,
        50753291,
        50752013,
        50749628,
        50755054,
        50756847,
        50750769,
        50750447,
        50751373,
        50750132,
        50750801,
        50756791,
        50753209,
        50751765,
        50749498,
        50750554,
        50751853,
        50755769,
        50750380,
        50751233,
        50756900,
        50750073,
        50751583,
        50754016,
        50750395,
        50753051,
        50750505,
        50751739,
        50750767,
        50752889,
        50749708,
        50752281,
        50752588,
        50750333,
        50751068,
        50749971,
        50749836,
        50754295,
        50752847,
        50749958,
        50752179,
        50750077,
        50750909,
        50753320,
        50751917,
        50751122,
        50752111,
        50749939,
        50749992,
        50750695,
        50751526,
        50752228,
        50751306,
        50751473,
        50751592,
        50750753,
        50750699,
        50750370,
        50751493,
        50750252,
        50751171,
        50754592,
        50750163,
        50750837
      ],
      "score": 784,
      "time": 1796318453,
      "title": "Rex is now available to everyone",
      "type": "story",
      "url": "https://www.superlogical.com/updates/rex-available-to-everyone"
    },
    {
      "by": "tatersolid",
      "descendants": 66,
      "id": 50750276,
      "kids": [
        50750704,
        50755333,
        50750610,
        50751641,
        50756018,
        50754692,
        50750842,
        50753028,
        50756877,
        50756262,
        50756384,
        50755974,
        50755390,
        50756322,
        50753803,
        50752345,
        50751318,
        50755617,
        50751506,
        50751337
      ],
      "score": 381,
      "time": 1796322542,
      "title": "Post-quantum key exchange in Tailscale v1.106",
      "type": "story",
      "url": "https://tailscale.com/blog/pqc-key-exchange"
    },
    {
      "by": "jupenur",
      "descendants": 420,
      "id": 50744609,
      "kids": [
        50744826,
        50749307,
        50744720,
        50744789,
        50749338,
        50745079,
        50752782,
        50750546,
        50748054,
        50745852,
        50744699,
        50750419,
        50749417,
        50748793,
        50751931,
        50746408,
        50744695,
        50744904,
        50747772,
        50748432,
        50745445,
        50750425,
        50749062,
        50750208,
        50744759,
        50745319,
        50747401,
        50746276,
        50744837,
        50745965,
        50744925,
        50746262,
        50746929,
        50746185,
        50749463,
        50756429,
        50748889,
        50748370,
        50744732,
        50751911,
        50744774,
        50747097,
        50751753,
        50747355,
        50747700,
        50753134,
        50744921,
        50748265,
        50750026,
        50744676,
        50746573,
        50744792,
        50745188,
        50745307,
        50749289,
        50747495,
        50744677,
        50746568,
        50752036,
        50744953,
        50752835,
        50744763,
        50744729,
        50750378,
        50748520,
        50744912,
        50749125,
        50748984,
        50746191,
        50747357,
        50746958
      ],
      "score": 802,
      "time": 1796300798,
      "title": "Cloudflare will be fully post-quantum in 2027",
      "type": "story",
      "url": "https://blog.cloudflare.com/project-quantum-leap/"
    },
    {
      "by": "cmrdporcupine",
      "descendants": 156,
      "id": 50747624,
      "kids": [
        50751910,
        50748813,
        50749355,
        50750192,
        50750088,
        50748680,
        50749034,
        50748746,
        50756127,
        50748719,
        50752347,
        50749764,
        50749606,
        50748857,
        50748908,
        50748791,
        50754394,
        50750383,
        50748909,
        50756976,
        50749014,
        50751364,
        50748963,
        50750051,
        50754893,
        50752886,
        50748727,
        50748862
      ],
      "score": 465,
      "time": 1796313154,
      "title": "MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model",
      "type": "story",
      "url": "https://github.com/MiniMax-AI/MiniMax-M4"
    },
    {
      "by": "choult",
      "descendants": 130,
      "id": 50748433,
      "kids": [
        50751004,
        50756926,
        50749278,
        50750951,
        50750406,
        50749684,
        50749953,
        50750081,
        50753100,
        50752630,
        50751422,
        50750862,
        50754966,
        50753307,
        50748569,
        50749162,
        50748682,
        50749732,
        50750818,
        50748944,
        50749829,
        50749850,
        50749970,
        50750262,
        50749596,
        50750206,
        50749032,
        50755554,
        50755419,
        50748728,
        50749760,
        50752050,
        50749449,
        50749914,
        50749496,
        50750178,
        50750696,
        50749675,
        50755238,
        50748589,
        50748723,
        50748771,
        50751558,
        50749003,
        50749021,
        50748913,
        50750417,
        50751877,
        50751186,
        50749364,
        50749512,
        50749294,
        50748808
      ],
      "score": 418,
      "time": 1796315864,
      "title": "Laravel for COBOL",
      "type": "story",
      "url": "https://github.com/pihedy/laravel-cobol"
    },
    {
      "by": "ryan_j_naughton",
      "descendants": 62,
      "id": 50756365,
      "kids": [
        50757050,
        50756896,
        50756842,
        50756885,
        50756584,
        50756727,
        50756744,
        50756829,
        50756588,
        50757032,
        50756653,
        50756700,
        50756707,
        50756914,
        50756874,
        50756997
      ],
      "score": 79,
      "time": 1796357652,
      "title": "OpenAI Is Struggling to Raise Capital: \"Air has come out of the bubble\"",
      "type": "story",
      "url": "https://futurism.com/artificial-intelligence/openai-financial-trouble"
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
      "title": "Rex is now available to everyone",
      "url": "https://www.superlogical.com/updates/rex-available-to-everyone",
      "score": 50,
      "comments": 35,
      "tags": [
        "release"
      ],
      "id": "hfgpx2"
    },
    {
      "title": "1.1.1.1 is a palindrome",
      "url": "https://cachebag.sh/journal/palindrome/",
      "score": 47,
      "comments": 13,
      "tags": [
        "linux",
        "networking",
        "rust"
      ],
      "id": "fyhs2z"
    },
    {
      "title": "NixOS 26.11 released",
      "url": "https://nixos.org/blog/announcements/2026/nixos-2611/",
      "score": 79,
      "comments": 10,
      "tags": [
        "nix",
        "release"
      ],
      "id": "pqbxd3"
    },
    {
      "title": "An interactive reading of the leaked Windows XP source code",
      "url": "https://lr0.org/blog/p/winxp/",
      "score": 24,
      "comments": 5,
      "tags": [
        "historical",
        "windows"
      ],
      "id": "9evvol"
    },
    {
      "title": "The Demise of Deno",
      "url": "https://kitsonkelly.com/posts/demise-of-deno",
      "score": 20,
      "comments": 9,
      "tags": [
        "javascript"
      ],
      "id": "ikt7eo"
    },
    {
      "title": "I can’t type Hindustani into my terminal emulator, and that makes me very sad",
      "url": "https://ankursethi.com/blog/terminal-emulators-complex-scripts/",
      "score": 36,
      "comments": 2,
      "tags": [
        "a11y",
        "culture"
      ],
      "id": "o2hrj6"
    },
    {
      "title": "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security",
      "url": "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/",
      "score": 178,
      "comments": 109,
      "tags": [
        "cryptography",
        "security"
      ],
      "id": "ysw16u"
    },
    {
      "title": "Interview with Dov Alperin from Materialize on (streaming) databases",
      "url": "https://theconsensus.dev/p/2026/12/02/interview-with-dov-alperin-of-materialize.html?focus=1",
      "score": 10,
      "comments": 1,
      "tags": [
        "databases",
        "person"
      ],
      "id": "0niwef"
    },
    {
      "title": "How I almost found the eMudhra d=4 Private Key",
      "url": "https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html",
      "score": 13,
      "comments": 0,
      "tags": [
        "cryptography"
      ],
      "id": "rwi43l"
    },
    {
      "title": "I realized that Mitos looks like an appealing successor to Helix",
      "url": "https://ergaster.org/thoughts/mitos-helix-successor/",
      "score": 18,
      "comments": 7,
      "tags": [
        "editors"
      ],
      "id": "e17sb3"
    }
  ]
}
```

