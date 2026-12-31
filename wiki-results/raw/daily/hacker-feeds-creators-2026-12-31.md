# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-31 06:26:38 UTC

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
      "title": "A Rust GPU Driver Against NVIDIA's Own: Gemma 4 on an RTX 3050, Side by Side",
      "description": "nvdriver, a clean-room Rust kernel driver, served Gemma 4 E2B at the same speed as NVIDIA's own driver on an RTX 3050, with identical answers. One llama.cpp flag added 12% on both. A memory clock offset added 3%.",
      "url": "https://dev.to/gde/a-rust-gpu-driver-against-nvidias-own-gemma-4-on-an-rtx-3050-side-by-side-57lj",
      "tags": "gemma, nvidia, rust, llamacpp",
      "reactions": 16,
      "comments": 1,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 46,
      "comments": 40,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "A Clean MLflow Preview Can Still Hide the Original Input",
      "description": "Read the request preview on two MLflow traces. The first says “support request.” The second says...",
      "url": "https://dev.to/gde/a-clean-mlflow-preview-can-still-hide-the-original-input-921",
      "tags": "typescript, mlflow, observability, testing",
      "reactions": 13,
      "comments": 4,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Join the DEV New Year Challenge! $1,000 in Prizes Across TEN Winners. Submissions Due January 17. 🎉",
      "description": "As 2026 comes to a close, we want to celebrate the year with the people who made it what it was: you!...",
      "url": "https://dev.to/devteam/join-the-dev-new-year-challenge-look-back-at-2026-and-ahead-to-2027-3jo3",
      "tags": "devchallenge, newyearchallenge, ai, webdev",
      "reactions": 77,
      "comments": 13,
      "reading_time": 6,
      "author": "heyitsjem"
    },
    {
      "title": "Welcome Thread - v408",
      "description": "Leave a comment below to introduce yourself! You can talk about what brought you here, what you're...",
      "url": "https://dev.to/devteam/welcome-thread-v408-4bk1",
      "tags": "welcome",
      "reactions": 20,
      "comments": 44,
      "reading_time": 1,
      "author": "sloan"
    },
    {
      "title": "An Open-Source Rust GPU Driver in Early Alpha Runs Gemma 4 Within 5% of NVIDIA's",
      "description": "nvdriver is an MIT-licensed Rust kernel driver for NVIDIA GPUs. In early alpha it serves Gemma 4 E2B on a 4 GB laptop GPU at 96% of the speed of NVIDIA's production driver.",
      "url": "https://dev.to/gde/an-open-source-rust-gpu-driver-in-early-alpha-runs-gemma-4-within-5-of-nvidias-2e74",
      "tags": "gemma, nvidia, rust, llamacpp",
      "reactions": 20,
      "comments": 9,
      "reading_time": 6,
      "author": "xbill"
    },
    {
      "title": "Why Does MLflow Return Empty Spans? A TypeScript Reproduction",
      "description": "Five traces came back from MLflow. Every one had a request ID. Every one also had an empty data.spans...",
      "url": "https://dev.to/gde/why-does-mlflow-return-empty-spans-a-typescript-reproduction-32mj",
      "tags": "typescript, mlflow, debugging, webdev",
      "reactions": 17,
      "comments": 9,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "I Evolved Prompts on Google Cloud, and a Single Reflection Did Just as Well",
      "description": "I spent about $60 testing evolutionary algorithms on Gemini prompts (in both English and Portuguese)....",
      "url": "https://dev.to/gde/i-evolved-prompts-on-google-cloud-and-a-single-reflection-did-just-as-well-3mb5",
      "tags": "ai, googlecloud, gemini, tutorial",
      "reactions": 32,
      "comments": 35,
      "reading_time": 11,
      "author": "marcelinoicaro"
    },
    {
      "title": "I'm going on parental leave",
      "description": "I'll be offline for a couple of months starting any day now. The rest of the team will be picking up...",
      "url": "https://dev.to/ben/im-going-on-parental-leave-41kg",
      "tags": "devjournal, news, watercooler, sideprojects",
      "reactions": 211,
      "comments": 46,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-2h45",
      "tags": "top7, discuss",
      "reactions": 65,
      "comments": 12,
      "reading_time": 3,
      "author": "heyitsjem"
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
      "author": "google-gemini",
      "repo": "demolab",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/demolab",
      "desc": "Skills, prompts, and scripts used to build and reproduce Gemini model demos",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 752,
      "added_stars": 3561,
      "builtBy": [
        {
          "username": "philschmid",
          "href": "https://github.com/philschmid",
          "avatar": "https://avatars.githubusercontent.com/u/32632186"
        },
        {
          "username": "genevieve-h",
          "href": "https://github.com/genevieve-h",
          "avatar": "https://avatars.githubusercontent.com/u/352363009"
        },
        {
          "username": "bebechien",
          "href": "https://github.com/bebechien",
          "avatar": "https://avatars.githubusercontent.com/u/19182598"
        },
        {
          "username": "ASCCJR",
          "href": "https://github.com/ASCCJR",
          "avatar": "https://avatars.githubusercontent.com/u/191003133"
        }
      ]
    },
    {
      "author": "HeyPuter",
      "repo": "everything",
      "avatar": "https://github.com/HeyPuter.png",
      "repo_link": "https://github.com/HeyPuter/everything",
      "desc": "We're rebuilding and open-sourcing the world’s software from scratch.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1797,
      "added_stars": 7508,
      "builtBy": [
        {
          "username": "jelveh",
          "href": "https://github.com/jelveh",
          "avatar": "https://avatars.githubusercontent.com/u/1715019"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Salazareo",
          "href": "https://github.com/Salazareo",
          "avatar": "https://avatars.githubusercontent.com/u/25314977"
        },
        {
          "username": "tokg-venv",
          "href": "https://github.com/tokg-venv",
          "avatar": "https://avatars.githubusercontent.com/u/233973883"
        }
      ]
    },
    {
      "author": "open-gsd",
      "repo": "gsd-core",
      "avatar": "https://github.com/open-gsd.png",
      "repo_link": "https://github.com/open-gsd/gsd-core",
      "desc": "Spec-driven workflow that takes AI coding agents from plan to verified ship. Claude Code and other runtimes.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 957,
      "added_stars": 230,
      "builtBy": [
        {
          "username": "trek-e",
          "href": "https://github.com/trek-e",
          "avatar": "https://avatars.githubusercontent.com/u/4738965"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "glittercowboy",
          "href": "https://github.com/glittercowboy",
          "avatar": "https://avatars.githubusercontent.com/u/186001655"
        },
        {
          "username": "davesienkowski",
          "href": "https://github.com/davesienkowski",
          "avatar": "https://avatars.githubusercontent.com/u/3037759"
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
      "forks": 37651,
      "added_stars": 1331,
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
    },
    {
      "author": "MyLuxy",
      "repo": "overdrive",
      "avatar": "https://github.com/MyLuxy.png",
      "repo_link": "https://github.com/MyLuxy/overdrive",
      "desc": "Overdrive, a PS5 homebrew game store with 3,000+ games.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 340,
      "added_stars": 307,
      "builtBy": [
        {
          "username": "MyLuxy",
          "href": "https://github.com/MyLuxy",
          "avatar": "https://avatars.githubusercontent.com/u/240354279"
        },
        {
          "username": "kaiserbh",
          "href": "https://github.com/kaiserbh",
          "avatar": "https://avatars.githubusercontent.com/u/41852205"
        },
        {
          "username": "ElijaOwO",
          "href": "https://github.com/ElijaOwO",
          "avatar": "https://avatars.githubusercontent.com/u/143048359"
        },
        {
          "username": "SkvorikovCode",
          "href": "https://github.com/SkvorikovCode",
          "avatar": "https://avatars.githubusercontent.com/u/167305961"
        },
        {
          "username": "Paliddo86",
          "href": "https://github.com/Paliddo86",
          "avatar": "https://avatars.githubusercontent.com/u/22343848"
        }
      ]
    },
    {
      "author": "jaisurya-dev-art",
      "repo": "rigby2d",
      "avatar": "https://github.com/jaisurya-dev-art.png",
      "repo_link": "https://github.com/jaisurya-dev-art/rigby2d",
      "desc": "Open-source 2D skeletal animation editor for games and film. AutoRig layered PSDs, animate with meshes, IK and physics, lip-sync from audio, render video, export JSON/.skel. JavaScript, Rust, Godot, Unity and more runtimes. Built-in MCP server for AI assistants. Docs: rigby2d.com/docs",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 99,
      "added_stars": 152,
      "builtBy": [
        {
          "username": "jaisurya-dev-art",
          "href": "https://github.com/jaisurya-dev-art",
          "avatar": "https://avatars.githubusercontent.com/u/72857308"
        },
        {
          "username": "maruccimauro",
          "href": "https://github.com/maruccimauro",
          "avatar": "https://avatars.githubusercontent.com/u/139371013"
        },
        {
          "username": "BlackRam-oss",
          "href": "https://github.com/BlackRam-oss",
          "avatar": "https://avatars.githubusercontent.com/u/67595890"
        },
        {
          "username": "Predator75",
          "href": "https://github.com/Predator75",
          "avatar": "https://avatars.githubusercontent.com/u/1283811"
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
      "forks": 732,
      "added_stars": 944,
      "builtBy": [
        {
          "username": "InukaAsith",
          "href": "https://github.com/InukaAsith",
          "avatar": "https://avatars.githubusercontent.com/u/70461117"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "icariantk",
          "href": "https://github.com/icariantk",
          "avatar": "https://avatars.githubusercontent.com/u/2768693"
        },
        {
          "username": "r1shabhsharma05",
          "href": "https://github.com/r1shabhsharma05",
          "avatar": "https://avatars.githubusercontent.com/u/189544159"
        },
        {
          "username": "VoronUA1",
          "href": "https://github.com/VoronUA1",
          "avatar": "https://avatars.githubusercontent.com/u/66647299"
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
      "forks": 48344,
      "added_stars": 5160,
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
        },
        {
          "username": "Afloat16",
          "href": "https://github.com/Afloat16",
          "avatar": "https://avatars.githubusercontent.com/u/132809511"
        }
      ]
    },
    {
      "author": "Snailclimb",
      "repo": "JavaGuide",
      "avatar": "https://github.com/Snailclimb.png",
      "repo_link": "https://github.com/Snailclimb/JavaGuide",
      "desc": "从 Java 面试到后端 + AI 全栈开发，覆盖 Java、Go、Python、计算机基础、数据库、分布式、高并发、系统设计、AI 应用开发和 Agent 面试。",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 46018,
      "added_stars": 190,
      "builtBy": [
        {
          "username": "Snailclimb",
          "href": "https://github.com/Snailclimb",
          "avatar": "https://avatars.githubusercontent.com/u/29880145"
        },
        {
          "username": "anaer",
          "href": "https://github.com/anaer",
          "avatar": "https://avatars.githubusercontent.com/u/4637100"
        },
        {
          "username": "paigeman",
          "href": "https://github.com/paigeman",
          "avatar": "https://avatars.githubusercontent.com/u/53284808"
        },
        {
          "username": "Mister-Hope",
          "href": "https://github.com/Mister-Hope",
          "avatar": "https://avatars.githubusercontent.com/u/33315834"
        },
        {
          "username": "samho2008",
          "href": "https://github.com/samho2008",
          "avatar": "https://avatars.githubusercontent.com/u/92196261"
        }
      ]
    },
    {
      "author": "rorygallagher2024",
      "repo": "glasshouse",
      "avatar": "https://github.com/rorygallagher2024.png",
      "repo_link": "https://github.com/rorygallagher2024/glasshouse",
      "desc": "Take control of your rooted LG webOS TV. A lightweight, privacy-focused toolkit with custom launchers and screensavers, ad and telemetry blocking, remote remapping, IPTV, system monitoring and deep Home Assistant integration. Runs directly on the TV.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 258,
      "added_stars": 315,
      "builtBy": [
        {
          "username": "rorygallagher2024",
          "href": "https://github.com/rorygallagher2024",
          "avatar": "https://avatars.githubusercontent.com/u/167408991"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "mdlayher",
          "href": "https://github.com/mdlayher",
          "avatar": "https://avatars.githubusercontent.com/u/1926905"
        },
        {
          "username": "Bigdazza18",
          "href": "https://github.com/Bigdazza18",
          "avatar": "https://avatars.githubusercontent.com/u/34869624"
        },
        {
          "username": "grzegorz914",
          "href": "https://github.com/grzegorz914",
          "avatar": "https://avatars.githubusercontent.com/u/28867813"
        }
      ]
    },
    {
      "author": "playcanvas",
      "repo": "engine",
      "avatar": "https://github.com/playcanvas.png",
      "repo_link": "https://github.com/playcanvas/engine",
      "desc": "Open-source web graphics engine built on WebGPU and WebGL2",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2132,
      "added_stars": 105,
      "builtBy": [
        {
          "username": "willeastcott",
          "href": "https://github.com/willeastcott",
          "avatar": "https://avatars.githubusercontent.com/u/697563"
        },
        {
          "username": "mvaligursky",
          "href": "https://github.com/mvaligursky",
          "avatar": "https://avatars.githubusercontent.com/u/59932779"
        },
        {
          "username": "daredevildave",
          "href": "https://github.com/daredevildave",
          "avatar": "https://avatars.githubusercontent.com/u/504980"
        },
        {
          "username": "guycalledfrank",
          "href": "https://github.com/guycalledfrank",
          "avatar": "https://avatars.githubusercontent.com/u/7008423"
        },
        {
          "username": "vkalpias",
          "href": "https://github.com/vkalpias",
          "avatar": "https://avatars.githubusercontent.com/u/850969"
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
      "title": "changelog-bot v1.0.0 Is Here!! 🎉🤖",
      "description": "After more than a year of development, changelog-bot v1.0.0 is finally here!!! 🚀                     ...",
      "url": "https://dev.to/necoz/changelog-bot-v100-is-here-1gcl",
      "tags": "opensource, githubactions, cli, ai",
      "reactions": 85,
      "comments": 27,
      "reading_time": 6,
      "author": "nyaomaru"
    },
    {
      "title": "My AI agent said it cleared two queues. It never made the call.",
      "description": "CloudTrail and a live re-read caught 44 of 52 bad agent reports. One LLM judge for conclusions caught the other 8. 0 of 40 clean reports flagged.",
      "url": "https://dev.to/aws-builders/my-ai-agent-said-it-cleared-two-queues-it-never-made-the-call-5bg",
      "tags": "ai, aws, devops, discuss",
      "reactions": 42,
      "comments": 49,
      "reading_time": 9,
      "author": "sarvar_04"
    },
    {
      "title": "OpenAI's researchers couldn't say what their own AI agents decided",
      "description": "On the decisions they rated most important, OpenAI researchers correctly picked what their own coding...",
      "url": "https://dev.to/ndcodes/openais-researchers-couldnt-say-what-their-own-ai-agents-decided-116g",
      "tags": "discuss, ai, devops, productivity",
      "reactions": 57,
      "comments": 44,
      "reading_time": 2,
      "author": "ndcodes"
    },
    {
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 46,
      "comments": 40,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Pip Gets a Toolbelt: A Storybook Guide to AI Agent Tools, MCP and Permissions",
      "description": "This is part of the Pip the Robot series. It began with Pip the Robot Who Forgot Everything, a...",
      "url": "https://dev.to/amananandrai/pip-gets-a-toolbelt-a-storybook-guide-to-ai-agent-tools-mcp-and-permissions-16jl",
      "tags": "ai, agents, mcp, beginners",
      "reactions": 16,
      "comments": 11,
      "reading_time": 9,
      "author": "amananandrai"
    },
    {
      "title": "Nobody Attacked My AI Agent. It Picked Up a Password Anyway",
      "description": "How to secure an AI agent by comparing what it can reach with what the task needs. 240 runs with broad and narrow access, a worksheet and a checklist.",
      "url": "https://dev.to/vladimir_beskorovainyi/nobody-attacked-my-ai-agent-it-picked-up-a-password-anyway-3872",
      "tags": "ai, security, agents, llm",
      "reactions": 5,
      "comments": 22,
      "reading_time": 6,
      "author": "vladimir_beskorovainyi"
    },
    {
      "title": "This organization is waiting for the DEV.to team to fix an issue. 🥺🙏",
      "description": "DEV.to has one small missing feature.  If we write a post for an organization, both our followers and...",
      "url": "https://dev.to/reptclip/this-organization-is-waiting-for-the-devto-team-to-fix-an-issue-5g2e",
      "tags": "ai, discuss, productivity, opensource",
      "reactions": 35,
      "comments": 10,
      "reading_time": 1,
      "author": "effessdev"
    },
    {
      "title": "DEV Gave Me a One Year Badge. I Made Some for You.",
      "description": "A thank you to the people in my comments, and to DEV for creating this space. Also, one bot.   TL;DR:...",
      "url": "https://dev.to/earlgreyhot1701d/dev-gave-me-a-one-year-badge-i-made-some-for-you-ce7",
      "tags": "ai, community, discuss, buildinpublic",
      "reactions": 105,
      "comments": 57,
      "reading_time": 9,
      "author": "earlgreyhot1701d"
    },
    {
      "title": "My agent retrained itself on its own mistakes. Its gate rejected the new model.",
      "description": "I built an agent that retrains itself on its own mistakes. Then I gave it a rule: a new model only...",
      "url": "https://dev.to/mzee04/my-agent-retrained-itself-on-its-own-mistakes-its-gate-rejected-the-new-model-2hco",
      "tags": "ai, machinelearning, python, testing",
      "reactions": 4,
      "comments": 7,
      "reading_time": 2,
      "author": "mzee04"
    },
    {
      "title": "The newest Claude is on AWS. If your data stays in the UK, you want the older one",
      "description": "Claude Opus 5.6 and Sonnet 5.6 are now on Amazon Bedrock, the AWS service for calling AI models. If...",
      "url": "https://dev.to/ndcodes/the-newest-claude-is-on-aws-if-your-data-stays-in-the-uk-you-want-the-older-one-4cgc",
      "tags": "aws, ai, discuss, cloud",
      "reactions": 15,
      "comments": 0,
      "reading_time": 2,
      "author": "ndcodes"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "sdko",
      "descendants": 6,
      "id": 51129158,
      "kids": [
        51129257,
        51129282,
        51129305,
        51129233
      ],
      "score": 69,
      "time": 1798696562,
      "title": "Anthropic Claude Desktop Privacy Class Action Complaint",
      "type": "story",
      "url": "https://www.hallattorneys.com/dockets/anthropic"
    },
    {
      "by": "leventhorizon",
      "descendants": 20,
      "id": 51128612,
      "kids": [
        51129301,
        51129272,
        51128970,
        51129115,
        51129127,
        51129247,
        51129193
      ],
      "score": 177,
      "time": 1798690923,
      "title": "Request Your Claude Data",
      "type": "story",
      "url": "https://declauding.org/"
    },
    {
      "by": "jacobedawson",
      "descendants": 315,
      "id": 51125724,
      "kids": [
        51126675,
        51125980,
        51125897,
        51127462,
        51127411,
        51126471,
        51126749,
        51125996,
        51127434,
        51126405,
        51126865,
        51127651,
        51127781,
        51127486,
        51128490,
        51126139,
        51129166,
        51128279,
        51128417,
        51128497,
        51128759,
        51126390,
        51128577,
        51126087,
        51127915,
        51126356,
        51127763,
        51126966,
        51126312,
        51128936,
        51126155,
        51127201,
        51125882,
        51126305,
        51127834
      ],
      "score": 476,
      "time": 1798670852,
      "title": "NIST – Cryptographic Algorithm Transitions",
      "type": "story",
      "url": "https://csrc.nist.gov/projects/crypto-transitions"
    },
    {
      "by": "galshaya",
      "descendants": 27,
      "id": 51128534,
      "kids": [
        51128632,
        51129229,
        51129110,
        51129242,
        51129140,
        51128988,
        51129000,
        51129289,
        51129101,
        51129122
      ],
      "score": 80,
      "time": 1798690211,
      "title": "We live in a poorly written sci-fi movie",
      "type": "story",
      "url": "https://galshaya.com/sci-fi"
    },
    {
      "by": "frabjoused",
      "descendants": 489,
      "id": 51120999,
      "kids": [
        51123651,
        51123471,
        51129013,
        51121213,
        51125936,
        51121425,
        51121553,
        51122201,
        51121716,
        51123050,
        51121208,
        51121203,
        51121540,
        51121264,
        51125534,
        51121430,
        51121152,
        51121763,
        51122479,
        51123378,
        51124454,
        51122287,
        51128941,
        51123224,
        51121360,
        51121093,
        51124829,
        51125648,
        51122849,
        51124391,
        51121783,
        51123686,
        51122325,
        51123181,
        51123958,
        51123424,
        51121326,
        51123354,
        51122067,
        51123273,
        51121353,
        51121802,
        51121630,
        51124148,
        51121921,
        51128736,
        51121402,
        51121692,
        51125809,
        51121385,
        51121736,
        51121482,
        51123845,
        51124835,
        51121556,
        51123849,
        51126607,
        51121757,
        51121981,
        51124345,
        51123290,
        51121447,
        51125202,
        51121595,
        51125311,
        51124644,
        51124614,
        51122227,
        51121569,
        51121728,
        51121591,
        51122248,
        51122413,
        51121396,
        51122422,
        51122262,
        51122998,
        51122393,
        51127181,
        51121118,
        51121772,
        51121319,
        51122877,
        51121253,
        51123628,
        51128337,
        51124982,
        51121236
      ],
      "score": 1055,
      "time": 1798649414,
      "title": "Ladybird is now available for Windows",
      "type": "story",
      "url": "https://ladybird.org/posts/windows-alpha/"
    },
    {
      "by": "Tomte",
      "descendants": 145,
      "id": 51120890,
      "kids": [
        51123900,
        51128930,
        51127379,
        51127775,
        51127313,
        51127529,
        51121260,
        51128273,
        51127858,
        51127929,
        51129027,
        51127455,
        51127671,
        51128522,
        51127183,
        51121070,
        51127722,
        51128485,
        51128514,
        51128196,
        51127928,
        51127531,
        51128464,
        51126313
      ],
      "score": 312,
      "time": 1798648722,
      "title": "Vegetables are now half as nutritious than 60 years ago",
      "type": "story",
      "url": "https://www.independent.co.uk/news/uk/home-news/vegetables-nutrition-carrots-soil-quality-decline-b3110058.html"
    },
    {
      "by": "handfuloflight",
      "descendants": 42,
      "id": 51127216,
      "kids": [
        51128025,
        51127554,
        51129241,
        51128858,
        51128974,
        51127294,
        51127708,
        51128906,
        51128646,
        51128037,
        51128129,
        51127245,
        51127321,
        51128842,
        51128142,
        51127343,
        51128006,
        51127520,
        51127468
      ],
      "score": 127,
      "time": 1798679972,
      "title": "Computer, Please",
      "type": "story",
      "url": "https://computerplease.dev/"
    },
    {
      "by": "jonathanhuang",
      "descendants": 194,
      "id": 51120884,
      "kids": [
        51124872,
        51121896,
        51121222,
        51123927,
        51125466,
        51121537,
        51126582,
        51125221,
        51125641,
        51128704,
        51121500,
        51128543,
        51124013,
        51127617,
        51121424,
        51128547,
        51122586,
        51121388,
        51126772,
        51127130,
        51121872,
        51121986,
        51123090,
        51121703,
        51121920,
        51124127,
        51122589,
        51124060,
        51126200,
        51122155,
        51123339,
        51125832,
        51123641,
        51123635,
        51122390,
        51121459,
        51121797,
        51128938,
        51128864,
        51127499,
        51127850,
        51127290,
        51127493,
        51126919,
        51122249,
        51121561,
        51121648,
        51123490,
        51128090,
        51123035,
        51121910
      ],
      "score": 910,
      "time": 1798648709,
      "title": "How LLMs work, an intuitive and visual guide",
      "type": "story",
      "url": "https://www.jonathanlhuang.com/llms/"
    },
    {
      "by": "devy",
      "descendants": 97,
      "id": 51127182,
      "kids": [
        51128209,
        51128431,
        51128244,
        51129012,
        51128055,
        51128624,
        51128506,
        51128671,
        51127870,
        51127774,
        51127564,
        51129245,
        51128004,
        51128175,
        51129275,
        51127689,
        51128286,
        51127983,
        51128248,
        51128903,
        51128149,
        51128596,
        51128131,
        51127957,
        51128360,
        51127777
      ],
      "score": 385,
      "time": 1798679672,
      "title": "Anthropic replaced the spyware Umber Finch with another: Glistening Summit",
      "type": "story",
      "url": "https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/"
    },
    {
      "by": "idempotent_",
      "descendants": 147,
      "id": 51120843,
      "kids": [
        51122344,
        51125218,
        51122342,
        51121843,
        51122206,
        51122145,
        51125533,
        51123917,
        51127882,
        51122431,
        51123313,
        51122082,
        51128432,
        51125572,
        51121585,
        51127090,
        51125731,
        51122712,
        51127406,
        51121717,
        51122181,
        51122183,
        51122062,
        51122319,
        51122396,
        51121998,
        51123503,
        51126091,
        51123790,
        51122425,
        51121903,
        51122440,
        51125048,
        51121479,
        51121952,
        51124682,
        51126847,
        51128188,
        51121643,
        51128778,
        51123830,
        51122388,
        51126609,
        51123816,
        51122718,
        51124627,
        51124201,
        51123995,
        51122433,
        51122341,
        51123081,
        51123966,
        51123469,
        51125137,
        51127750,
        51122029,
        51123665,
        51125151,
        51125191,
        51122634,
        51122274,
        51121639,
        51122217,
        51123349,
        51122581,
        51122135,
        51122607,
        51123539,
        51123883,
        51125522,
        51124334
      ],
      "score": 482,
      "time": 1798648475,
      "title": "Shrooms.md – recreational drugs for your agent",
      "type": "story",
      "url": "https://github.com/xraymemory/shrooms.md"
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
      "by": "sdko",
      "descendants": 6,
      "id": 51129158,
      "kids": [
        51129257,
        51129282,
        51129305,
        51129233
      ],
      "score": 69,
      "time": 1798696562,
      "title": "Anthropic Claude Desktop Privacy Class Action Complaint",
      "type": "story",
      "url": "https://www.hallattorneys.com/dockets/anthropic"
    },
    {
      "by": "leventhorizon",
      "descendants": 20,
      "id": 51128612,
      "kids": [
        51129301,
        51129272,
        51128970,
        51129115,
        51129127,
        51129247,
        51129193
      ],
      "score": 177,
      "time": 1798690923,
      "title": "Request Your Claude Data",
      "type": "story",
      "url": "https://declauding.org/"
    },
    {
      "by": "jacobedawson",
      "descendants": 315,
      "id": 51125724,
      "kids": [
        51126675,
        51125980,
        51125897,
        51127462,
        51127411,
        51126471,
        51126749,
        51125996,
        51127434,
        51126405,
        51126865,
        51127651,
        51127781,
        51127486,
        51128490,
        51126139,
        51129166,
        51128279,
        51128417,
        51128497,
        51128759,
        51126390,
        51128577,
        51126087,
        51127915,
        51126356,
        51127763,
        51126966,
        51126312,
        51128936,
        51126155,
        51127201,
        51125882,
        51126305,
        51127834
      ],
      "score": 476,
      "time": 1798670852,
      "title": "NIST – Cryptographic Algorithm Transitions",
      "type": "story",
      "url": "https://csrc.nist.gov/projects/crypto-transitions"
    },
    {
      "by": "galshaya",
      "descendants": 27,
      "id": 51128534,
      "kids": [
        51128632,
        51129229,
        51129110,
        51129242,
        51129140,
        51128988,
        51129000,
        51129289,
        51129101,
        51129122
      ],
      "score": 80,
      "time": 1798690211,
      "title": "We live in a poorly written sci-fi movie",
      "type": "story",
      "url": "https://galshaya.com/sci-fi"
    },
    {
      "by": "frabjoused",
      "descendants": 489,
      "id": 51120999,
      "kids": [
        51123651,
        51123471,
        51129013,
        51121213,
        51125936,
        51121425,
        51121553,
        51122201,
        51121716,
        51123050,
        51121208,
        51121203,
        51121540,
        51121264,
        51125534,
        51121430,
        51121152,
        51121763,
        51122479,
        51123378,
        51124454,
        51122287,
        51128941,
        51123224,
        51121360,
        51121093,
        51124829,
        51125648,
        51122849,
        51124391,
        51121783,
        51123686,
        51122325,
        51123181,
        51123958,
        51123424,
        51121326,
        51123354,
        51122067,
        51123273,
        51121353,
        51121802,
        51121630,
        51124148,
        51121921,
        51128736,
        51121402,
        51121692,
        51125809,
        51121385,
        51121736,
        51121482,
        51123845,
        51124835,
        51121556,
        51123849,
        51126607,
        51121757,
        51121981,
        51124345,
        51123290,
        51121447,
        51125202,
        51121595,
        51125311,
        51124644,
        51124614,
        51122227,
        51121569,
        51121728,
        51121591,
        51122248,
        51122413,
        51121396,
        51122422,
        51122262,
        51122998,
        51122393,
        51127181,
        51121118,
        51121772,
        51121319,
        51122877,
        51121253,
        51123628,
        51128337,
        51124982,
        51121236
      ],
      "score": 1055,
      "time": 1798649414,
      "title": "Ladybird is now available for Windows",
      "type": "story",
      "url": "https://ladybird.org/posts/windows-alpha/"
    },
    {
      "by": "Tomte",
      "descendants": 145,
      "id": 51120890,
      "kids": [
        51123900,
        51128930,
        51127379,
        51127775,
        51127313,
        51127529,
        51121260,
        51128273,
        51127858,
        51127929,
        51129027,
        51127455,
        51127671,
        51128522,
        51127183,
        51121070,
        51127722,
        51128485,
        51128514,
        51128196,
        51127928,
        51127531,
        51128464,
        51126313
      ],
      "score": 312,
      "time": 1798648722,
      "title": "Vegetables are now half as nutritious than 60 years ago",
      "type": "story",
      "url": "https://www.independent.co.uk/news/uk/home-news/vegetables-nutrition-carrots-soil-quality-decline-b3110058.html"
    },
    {
      "by": "handfuloflight",
      "descendants": 42,
      "id": 51127216,
      "kids": [
        51128025,
        51127554,
        51129241,
        51128858,
        51128974,
        51127294,
        51127708,
        51128906,
        51128646,
        51128037,
        51128129,
        51127245,
        51127321,
        51128842,
        51128142,
        51127343,
        51128006,
        51127520,
        51127468
      ],
      "score": 127,
      "time": 1798679972,
      "title": "Computer, Please",
      "type": "story",
      "url": "https://computerplease.dev/"
    },
    {
      "by": "jonathanhuang",
      "descendants": 194,
      "id": 51120884,
      "kids": [
        51124872,
        51121896,
        51121222,
        51123927,
        51125466,
        51121537,
        51126582,
        51125221,
        51125641,
        51128704,
        51121500,
        51128543,
        51124013,
        51127617,
        51121424,
        51128547,
        51122586,
        51121388,
        51126772,
        51127130,
        51121872,
        51121986,
        51123090,
        51121703,
        51121920,
        51124127,
        51122589,
        51124060,
        51126200,
        51122155,
        51123339,
        51125832,
        51123641,
        51123635,
        51122390,
        51121459,
        51121797,
        51128938,
        51128864,
        51127499,
        51127850,
        51127290,
        51127493,
        51126919,
        51122249,
        51121561,
        51121648,
        51123490,
        51128090,
        51123035,
        51121910
      ],
      "score": 910,
      "time": 1798648709,
      "title": "How LLMs work, an intuitive and visual guide",
      "type": "story",
      "url": "https://www.jonathanlhuang.com/llms/"
    },
    {
      "by": "devy",
      "descendants": 97,
      "id": 51127182,
      "kids": [
        51128209,
        51128431,
        51128244,
        51129012,
        51128055,
        51128624,
        51128506,
        51128671,
        51127870,
        51127774,
        51127564,
        51129245,
        51128004,
        51128175,
        51129275,
        51127689,
        51128286,
        51127983,
        51128248,
        51128903,
        51128149,
        51128596,
        51128131,
        51127957,
        51128360,
        51127777
      ],
      "score": 385,
      "time": 1798679672,
      "title": "Anthropic replaced the spyware Umber Finch with another: Glistening Summit",
      "type": "story",
      "url": "https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/"
    },
    {
      "by": "idempotent_",
      "descendants": 147,
      "id": 51120843,
      "kids": [
        51122344,
        51125218,
        51122342,
        51121843,
        51122206,
        51122145,
        51125533,
        51123917,
        51127882,
        51122431,
        51123313,
        51122082,
        51128432,
        51125572,
        51121585,
        51127090,
        51125731,
        51122712,
        51127406,
        51121717,
        51122181,
        51122183,
        51122062,
        51122319,
        51122396,
        51121998,
        51123503,
        51126091,
        51123790,
        51122425,
        51121903,
        51122440,
        51125048,
        51121479,
        51121952,
        51124682,
        51126847,
        51128188,
        51121643,
        51128778,
        51123830,
        51122388,
        51126609,
        51123816,
        51122718,
        51124627,
        51124201,
        51123995,
        51122433,
        51122341,
        51123081,
        51123966,
        51123469,
        51125137,
        51127750,
        51122029,
        51123665,
        51125151,
        51125191,
        51122634,
        51122274,
        51121639,
        51122217,
        51123349,
        51122581,
        51122135,
        51122607,
        51123539,
        51123883,
        51125522,
        51124334
      ],
      "score": 482,
      "time": 1798648475,
      "title": "Shrooms.md – recreational drugs for your agent",
      "type": "story",
      "url": "https://github.com/xraymemory/shrooms.md"
    },
    {
      "by": "speckx",
      "descendants": 230,
      "id": 51121362,
      "kids": [
        51122069,
        51127154,
        51124898,
        51122178,
        51121805,
        51122196,
        51122265,
        51122295,
        51128520,
        51128983,
        51122048,
        51126986,
        51121989,
        51121707,
        51124686,
        51121867,
        51122266,
        51121766,
        51127381,
        51124873,
        51125960,
        51127872,
        51122240,
        51121840,
        51122723,
        51122386,
        51123096,
        51123217,
        51124132,
        51124672,
        51128668,
        51122486,
        51122715,
        51125389,
        51123838,
        51126549,
        51122129,
        51122022,
        51122011,
        51122691,
        51123283,
        51123763,
        51123517,
        51121938,
        51123222,
        51122091,
        51126249,
        51122328,
        51123204,
        51123753,
        51122547,
        51126756,
        51124244,
        51122637,
        51122837,
        51129129,
        51128767,
        51128205,
        51123111,
        51122260,
        51121721,
        51121727,
        51122184,
        51122194
      ],
      "score": 383,
      "time": 1798651288,
      "title": "Down the USB-C rabbit hole",
      "type": "story",
      "url": "https://chuck.is/usb-c/"
    },
    {
      "by": "nickdrozd",
      "descendants": 44,
      "id": 51125212,
      "kids": [
        51126879,
        51126461,
        51125934,
        51126318,
        51125858,
        51126946,
        51126838,
        51126774,
        51128271,
        51125935,
        51128357,
        51126118,
        51127836
      ],
      "score": 147,
      "time": 1798668589,
      "title": "BBB(3, 3) > 10 ↑↑↑ 3",
      "type": "story",
      "url": "https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html"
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
      "title": "Banning ZeroVer and verifying SemVer | Gleam v1.20.0",
      "url": "https://gleam.run/news/banning-zerover-and-verifying-semver/",
      "score": 91,
      "comments": 15,
      "tags": [
        "gleam",
        "release"
      ],
      "id": "iylyjo"
    },
    {
      "title": "I just stole $960 from the lemmy.1095.me spambots",
      "url": "https://fedia.io/m/fediverse@lemmy.world/t/4716636",
      "score": 31,
      "comments": 1,
      "tags": [
        "security"
      ],
      "id": "qx84tq"
    },
    {
      "title": "How to install Anubis on SteamOS",
      "url": "https://xeiaso.net/blog/2026/anubis-steam-deck/",
      "score": 16,
      "comments": 2,
      "tags": [
        "devops",
        "linux"
      ],
      "id": "oycu6b"
    },
    {
      "title": "Upgrading SSH keys",
      "url": "https://hugovk.dev/blog/2026/upgrading-ssh-keys/",
      "score": 35,
      "comments": 22,
      "tags": [
        "security"
      ],
      "id": "cyikc0"
    },
    {
      "title": "Drawing 2D SDFs as if they were vector shapes",
      "url": "https://hugodaniel.com/posts/drawing-2d-sdfs-as-if-they-were-vector-shapes/",
      "score": 7,
      "comments": 2,
      "tags": [
        "graphics",
        "math"
      ],
      "id": "erkoqx"
    },
    {
      "title": "The story of my reward check from Don Knuth",
      "url": "https://mathstodon.xyz/@byorgey/117673139818437657",
      "score": 46,
      "comments": 0,
      "tags": [
        "person"
      ],
      "id": "t48tin"
    },
    {
      "title": "Why I love Julia",
      "url": "https://blog.ofdisorder.de/blogs/006.html",
      "score": 30,
      "comments": 22,
      "tags": [
        "programming"
      ],
      "id": "hmqabp"
    },
    {
      "title": "Introduction to Hyperdimensional Computing with Gistish",
      "url": "https://alexalejandre.com/programming/lisp/gistish-intro/",
      "score": 4,
      "comments": 1,
      "tags": [
        "lisp",
        "logiclangs"
      ],
      "id": "lilq3f"
    },
    {
      "title": "String operations are evil (2025)",
      "url": "https://boppreh.com/strings",
      "score": 37,
      "comments": 25,
      "tags": [
        "programming"
      ],
      "id": "jyoe2x"
    },
    {
      "title": "I'm Leaving GitHub, Personally",
      "url": "https://matthewsanabria.com/posts/leaving-github-personally/",
      "score": 40,
      "comments": 27,
      "tags": [
        "vcs"
      ],
      "id": "yyyevd"
    }
  ]
}
```

