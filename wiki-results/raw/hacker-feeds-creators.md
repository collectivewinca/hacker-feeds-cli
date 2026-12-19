# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-19 06:21:54 UTC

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
      "title": "What was your win this week?!",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-4nn1",
      "tags": "weeklyretro",
      "reactions": 82,
      "comments": 37,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "The ADK Hello World on a Cloud TPU VM, Next to Gemma 4",
      "description": "The ADK 2.x hello world agent runs on the host CPU of a Cloud TPU v5e-1 and calls Gemma 4 E2B on vLLM at 127.0.0.1. Scored by code over 200 sessions, it answers right 200 times in 200, at 1.27 seconds per question.",
      "url": "https://dev.to/gde/the-adk-hello-world-on-a-cloud-tpu-vm-next-to-gemma-4-5b9b",
      "tags": "gemma, adk, tpu, vllm",
      "reactions": 12,
      "comments": 0,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "Postgres Is Healthy. Can My Agent Use Its Database Yet?",
      "description": "PostgreSQL said it was accepting connections. My first query immediately failed with relation...",
      "url": "https://dev.to/gde/postgres-is-healthy-can-my-agent-use-its-database-yet-3133",
      "tags": "testing, docker, postgres, devops",
      "reactions": 18,
      "comments": 5,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Managed Kafka disaster recovery across regions: one address, one approval, every confirmed message delivered",
      "description": "Two Managed Kafka clusters in two regions, MirrorMaker 2 between them, a Kafka proxy in front of the clients and a workflow that asks a human before anything changes. 81,297 confirmed messages, 100% delivered.",
      "url": "https://dev.to/gde/managed-kafka-disaster-recovery-across-regions-one-address-one-approval-every-confirmed-message-14bb",
      "tags": "googlecloud, kafka, devops, architecture",
      "reactions": 15,
      "comments": 6,
      "reading_time": 16,
      "author": "migas_moreno"
    },
    {
      "title": "How SynthID hides a watermark in AI text (and why it skips code)",
      "description": "A couple of years ago you could catch AI images by counting fingers. Models got better, and people...",
      "url": "https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d",
      "tags": "ai, gemini, machinelearning, python",
      "reactions": 32,
      "comments": 9,
      "reading_time": 7,
      "author": "annthurium"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 99,
      "comments": 17,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Agents CLI 2.0 alpha: CLI for coding agents, Command Center for humans",
      "description": "Your coding agent drives Agents CLI in the terminal. Agent Command Center in 2.0 alpha shows you the same runs, traces, and evals, so you control the loop.",
      "url": "https://dev.to/googlecloud/agents-cli-20-alpha-cli-for-coding-agents-command-center-for-humans-1maf",
      "tags": "agents, ai, cli, opensource",
      "reactions": 7,
      "comments": 1,
      "reading_time": 9,
      "author": "eliasecchi"
    },
    {
      "title": "Gemini 4 Helium Against Neon, Hydrogen, Carbon, Argon, Flash and Gemma: Same Scores, Smallest Bill",
      "description": "Gemini 4 Helium through the Gemini API on GSM8K, BFCL and all 30 AIME 2025 problems, beside the seven Gemini and Gemma models measured before. It scores level with every Gemini 4 model, costs a quarter of Neon on short problems and a third on hard ones, and answers hard problems faster than Neon on every one.",
      "url": "https://dev.to/gde/gemini-4-helium-against-neon-hydrogen-carbon-argon-flash-and-gemma-same-scores-smallest-bill-2o8l",
      "tags": "gemini, gemma, benchmark, ai",
      "reactions": 14,
      "comments": 0,
      "reading_time": 8,
      "author": "xbill"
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
      "title": "How to generate a parallax game with Gemini Nano Banana and Antigravity",
      "description": "Building a 16-bit parallax game using Gemini Nano Banana 3 SVG layering and Google Antigravity.",
      "url": "https://dev.to/googleai/how-to-generate-a-parallax-game-with-gemini-nano-banana-and-antigravity-5djg",
      "tags": "gemini, antigravity, nanobanana, gamedev",
      "reactions": 15,
      "comments": 1,
      "reading_time": 17,
      "author": "picardparis"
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
      "forks": 2805,
      "added_stars": 6346,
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
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1418,
      "added_stars": 3250,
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
      "author": "DietrichGebert",
      "repo": "ponytail",
      "avatar": "https://github.com/DietrichGebert.png",
      "repo_link": "https://github.com/DietrichGebert/ponytail",
      "desc": "Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12709,
      "added_stars": 7072,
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
      "forks": 7692,
      "added_stars": 4421,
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
      "author": "cloudflare",
      "repo": "security-audit-skill",
      "avatar": "https://github.com/cloudflare.png",
      "repo_link": "https://github.com/cloudflare/security-audit-skill",
      "desc": "A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 6115,
      "added_stars": 4118,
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
          "username": "tunnabri-ops",
          "href": "https://github.com/tunnabri-ops",
          "avatar": "https://avatars.githubusercontent.com/u/244954025"
        },
        {
          "username": "Dante-dan",
          "href": "https://github.com/Dante-dan",
          "avatar": "https://avatars.githubusercontent.com/u/19773791"
        }
      ]
    },
    {
      "author": "amElnagdy",
      "repo": "delegate-skills",
      "avatar": "https://github.com/amElnagdy.png",
      "repo_link": "https://github.com/amElnagdy/delegate-skills",
      "desc": "Delegate a coding task to a separate coding agent CLI, review the diff, land the commit yourself — one per implementer.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 238,
      "added_stars": 142,
      "builtBy": [
        {
          "username": "amElnagdy",
          "href": "https://github.com/amElnagdy",
          "avatar": "https://avatars.githubusercontent.com/u/7650147"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "h-zahran",
          "href": "https://github.com/h-zahran",
          "avatar": "https://avatars.githubusercontent.com/u/39742364"
        },
        {
          "username": "ElDEEB21",
          "href": "https://github.com/ElDEEB21",
          "avatar": "https://avatars.githubusercontent.com/u/116762512"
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
      "forks": 3825,
      "added_stars": 186,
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
      "author": "is-a-dev",
      "repo": "register",
      "avatar": "https://github.com/is-a-dev.png",
      "repo_link": "https://github.com/is-a-dev/register",
      "desc": "Grab your own sweet-looking '.is-a.dev' subdomain.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 39010,
      "added_stars": 138,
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
      "author": "juliangarnier",
      "repo": "anime",
      "avatar": "https://github.com/juliangarnier.png",
      "repo_link": "https://github.com/juliangarnier/anime",
      "desc": "JavaScript animation engine",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5198,
      "added_stars": 472,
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
      "author": "mozilla-firefox",
      "repo": "firefox",
      "avatar": "https://github.com/mozilla-firefox.png",
      "repo_link": "https://github.com/mozilla-firefox/firefox",
      "desc": "The official repository of Mozilla's Firefox web browser.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1942,
      "added_stars": 95,
      "builtBy": [
        {
          "username": "moz-wptsync-bot",
          "href": "https://github.com/moz-wptsync-bot",
          "avatar": "https://avatars.githubusercontent.com/u/32546304"
        },
        {
          "username": "emilio",
          "href": "https://github.com/emilio",
          "avatar": "https://avatars.githubusercontent.com/u/1323194"
        },
        {
          "username": "mfromanmoz",
          "href": "https://github.com/mfromanmoz",
          "avatar": "https://avatars.githubusercontent.com/u/88160594"
        },
        {
          "username": "bzbarsky",
          "href": "https://github.com/bzbarsky",
          "avatar": "https://avatars.githubusercontent.com/u/1457979"
        },
        {
          "username": "glandium",
          "href": "https://github.com/glandium",
          "avatar": "https://avatars.githubusercontent.com/u/1038527"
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
      "forks": 2261,
      "added_stars": 977,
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
      "author": "poteto",
      "repo": "hiring-without-whiteboards",
      "avatar": "https://github.com/poteto.png",
      "repo_link": "https://github.com/poteto/hiring-without-whiteboards",
      "desc": "⭐️ Companies that don't have a broken hiring process",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 4034,
      "added_stars": 336,
      "builtBy": [
        {
          "username": "poteto",
          "href": "https://github.com/poteto",
          "avatar": "https://avatars.githubusercontent.com/u/1390709"
        },
        {
          "username": "desjardinsalec",
          "href": "https://github.com/desjardinsalec",
          "avatar": "https://avatars.githubusercontent.com/u/147104355"
        },
        {
          "username": "abdusabri",
          "href": "https://github.com/abdusabri",
          "avatar": "https://avatars.githubusercontent.com/u/25670682"
        },
        {
          "username": "theflippedbit",
          "href": "https://github.com/theflippedbit",
          "avatar": "https://avatars.githubusercontent.com/u/7685578"
        }
      ]
    },
    {
      "author": "T-Auto",
      "repo": "dsh-ops",
      "avatar": "https://github.com/T-Auto.png",
      "repo_link": "https://github.com/T-Auto/dsh-ops",
      "desc": "A toolkit for low-level operations in DSH, designed to reduce token usage and task execution time / DSH 底层操作工具插件，旨在减少 Token 消耗与任务耗时",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 259,
      "added_stars": 282,
      "builtBy": [
        {
          "username": "T-Auto",
          "href": "https://github.com/T-Auto",
          "avatar": "https://avatars.githubusercontent.com/u/183904010"
        },
        {
          "username": "Nicholas023",
          "href": "https://github.com/Nicholas023",
          "avatar": "https://avatars.githubusercontent.com/u/318966379"
        },
        {
          "username": "Haoming9527",
          "href": "https://github.com/Haoming9527",
          "avatar": "https://avatars.githubusercontent.com/u/167516473"
        },
        {
          "username": "Thatgfsj-little",
          "href": "https://github.com/Thatgfsj-little",
          "avatar": "https://avatars.githubusercontent.com/u/365150631"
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
      "title": "AI Agent Guardrails: The Café's New Barista Did Exactly What It Was Told",
      "description": "By 6 AM, Pip had finished every job on the list. No queue. No pending orders. No complaints.  No...",
      "url": "https://dev.to/thethirdcup/ai-agent-guardrails-the-cafes-new-barista-did-exactly-what-it-was-told-430",
      "tags": "ai, security, testing, discuss",
      "reactions": 59,
      "comments": 20,
      "reading_time": 7,
      "author": "shubhradev"
    },
    {
      "title": "Will MCP Apps Kill the Web? Let's Find Out (Live Demo🚀)",
      "description": "Will nobody use browsers anymore, with pieces of websites popping up inside our conversations with...",
      "url": "https://dev.to/sylwia-lask/will-mcp-apps-kill-the-web-lets-find-out-live-demo-1dp2",
      "tags": "ai, mcp, agents, webdev",
      "reactions": 156,
      "comments": 146,
      "reading_time": 9,
      "author": "sylwia-lask"
    },
    {
      "title": "Your Type Is Not Your Contract",
      "description": "What type systems guarantee, what they don't, and why the distinction matters.  Here is a Java method...",
      "url": "https://dev.to/kenwalger/your-type-is-not-your-contract-5c4j",
      "tags": "typescript, programming, architecture, ai",
      "reactions": 26,
      "comments": 38,
      "reading_time": 10,
      "author": "kenwalger"
    },
    {
      "title": "Execution Is Cheap Now. Attention Isn't.",
      "description": "I'm more productive with AI, but I'm noticing it also adds more context switching in my day....",
      "url": "https://dev.to/dannwaneri/execution-is-cheap-now-attention-isnt-5dgl",
      "tags": "discuss, ai, productivity, programming",
      "reactions": 56,
      "comments": 24,
      "reading_time": 2,
      "author": "dannwaneri"
    },
    {
      "title": "My agent's PR passed every test. A human still found the bug.",
      "description": "For the last month I've been contributing to open source with a coding agent doing most of the...",
      "url": "https://dev.to/kidkender/my-agents-pr-passed-every-test-a-human-still-found-the-bug-2jom",
      "tags": "ai, testing, opensource, discuss",
      "reactions": 17,
      "comments": 19,
      "reading_time": 5,
      "author": "kidkender"
    },
    {
      "title": "1 in 5 MCP Registry entries installs an older version than the newest release",
      "description": "When an MCP client installs a server from the official MCP Registry, it gets the exact package...",
      "url": "https://dev.to/jackhole/1-in-5-mcp-registry-entries-installs-an-older-version-than-the-newest-release-o9c",
      "tags": "mcp, security, opensource, ai",
      "reactions": 15,
      "comments": 51,
      "reading_time": 3,
      "author": "jackhole"
    },
    {
      "title": "Code Review in the Age of Coding Agents: Reviewing Code Without Looking at a Single Line of Code",
      "description": "There is a curious thing about code reviews: we spend a lot of time reviewing things that are easy to...",
      "url": "https://dev.to/remojansen/code-review-in-the-age-of-coding-agents-reviewing-code-without-looking-at-a-single-line-of-code-368b",
      "tags": "ai, agents, softwareengineering, discuss",
      "reactions": 14,
      "comments": 11,
      "reading_time": 14,
      "author": "remojansen"
    },
    {
      "title": "How SynthID hides a watermark in AI text (and why it skips code)",
      "description": "A couple of years ago you could catch AI images by counting fingers. Models got better, and people...",
      "url": "https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d",
      "tags": "ai, gemini, machinelearning, python",
      "reactions": 32,
      "comments": 9,
      "reading_time": 7,
      "author": "annthurium"
    },
    {
      "title": "Agents CLI 2.0 alpha: CLI for coding agents, Command Center for humans",
      "description": "Your coding agent drives Agents CLI in the terminal. Agent Command Center in 2.0 alpha shows you the same runs, traces, and evals, so you control the loop.",
      "url": "https://dev.to/googlecloud/agents-cli-20-alpha-cli-for-coding-agents-command-center-for-humans-1maf",
      "tags": "agents, ai, cli, opensource",
      "reactions": 7,
      "comments": 1,
      "reading_time": 9,
      "author": "eliasecchi"
    },
    {
      "title": "Introducing Cometflow IDE — An Open-Source AI Development Workspace Built for Developers",
      "description": "From developers, for developers.  What if developers could use different AI models in one clean...",
      "url": "https://dev.to/necoz/introducing-cometflow-ide-an-open-source-ai-development-workspace-built-for-developers-5490",
      "tags": "ai, programming, discuss",
      "reactions": 33,
      "comments": 2,
      "reading_time": 2,
      "author": "pratyush_ranjan_roul"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "surprisetalk",
      "descendants": 308,
      "id": 50960304,
      "kids": [
        50961543,
        50961866,
        50961574,
        50961833,
        50961246,
        50961506,
        50962118,
        50961690,
        50960765,
        50960653,
        50962135,
        50961348,
        50961581,
        50960970,
        50960495,
        50960621,
        50960847,
        50961751,
        50960698,
        50960891,
        50961895,
        50960513,
        50961628,
        50961567,
        50961788,
        50960920,
        50961552,
        50961302,
        50960756,
        50960829,
        50962154,
        50961141,
        50961531,
        50962157,
        50962131,
        50961116,
        50960616,
        50961576,
        50960703,
        50962129,
        50961522,
        50962095,
        50961693,
        50960818,
        50962026,
        50961700,
        50960799,
        50961829,
        50961715,
        50961245,
        50961805,
        50961760,
        50961894,
        50960646,
        50961488,
        50961424,
        50961648,
        50962038,
        50961575,
        50960671,
        50962050,
        50961529,
        50961813,
        50960730,
        50961645,
        50961711,
        50961811,
        50961888,
        50960784,
        50961549,
        50961713,
        50961041,
        50960522,
        50961646,
        50961165,
        50960773,
        50961585,
        50962078,
        50960614,
        50961497,
        50961827,
        50961617,
        50961951,
        50960782,
        50960557,
        50961730,
        50960564,
        50960779,
        50960658,
        50961741,
        50961874,
        50960696,
        50962073,
        50961458,
        50961677,
        50961661,
        50960838,
        50961662,
        50961640,
        50961885,
        50960930,
        50961309,
        50960954,
        50961624,
        50961494,
        50961987,
        50960960,
        50961672,
        50961656,
        50960842,
        50960508
      ],
      "score": 340,
      "time": 1797644719,
      "title": "Expanding our safeguards on AI research",
      "type": "story",
      "url": "https://www.anthropic.com/news/expanding-safeguards-ai-research"
    },
    {
      "by": "rendx",
      "descendants": 295,
      "id": 50955002,
      "kids": [
        50956543,
        50958787,
        50959894,
        50955291,
        50961184,
        50955229,
        50955154,
        50955451,
        50955744,
        50955540,
        50956039,
        50961620,
        50957178,
        50956019,
        50955363,
        50955426,
        50955907,
        50955811,
        50955460,
        50958044,
        50958186,
        50959234,
        50957759,
        50959087,
        50962098,
        50959333,
        50957262,
        50956004,
        50955901,
        50957326,
        50958021,
        50957045,
        50959790,
        50958426,
        50957186,
        50955163,
        50957103,
        50955436,
        50955433,
        50955762,
        50955981,
        50956278,
        50955048,
        50956602,
        50955247,
        50955437
      ],
      "score": 1017,
      "time": 1797617161,
      "title": "Anna's Archive Torrent Swarm Triage",
      "type": "story",
      "url": "https://project-elyx.github.io/ATor/"
    },
    {
      "by": "giancarlostoro",
      "descendants": 139,
      "id": 50957517,
      "kids": [
        50960161,
        50958026,
        50959305,
        50958017,
        50961452,
        50959471,
        50959063,
        50958075,
        50958447,
        50958506,
        50958550,
        50958992,
        50960398,
        50958497,
        50959664,
        50959626,
        50957756,
        50958617,
        50959151,
        50959678,
        50960220,
        50959677,
        50957705,
        50960984,
        50959692,
        50961612,
        50960724,
        50958349,
        50957969,
        50958090,
        50958409,
        50958333,
        50961439,
        50958906,
        50959220,
        50960496
      ],
      "score": 448,
      "text": "<a href=\"https:&#x2F;&#x2F;huggingface.co&#x2F;meta-models&#x2F;Muse-Glimmer-1.5-30B\" rel=\"nofollow\">https:&#x2F;&#x2F;huggingface.co&#x2F;meta-models&#x2F;Muse-Glimmer-1.5-30B</a>",
      "time": 1797629094,
      "title": "Muse Glimmer 1.5",
      "type": "story",
      "url": "https://dev.meta.ai/models/muse-glimmer"
    },
    {
      "by": "cwaffles",
      "descendants": 82,
      "id": 50960211,
      "kids": [
        50961034,
        50960760,
        50960231,
        50961208,
        50960624,
        50961312,
        50961244,
        50960342,
        50960526,
        50960507,
        50960957,
        50960989,
        50961651,
        50960281
      ],
      "score": 141,
      "time": 1797643904,
      "title": "Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook",
      "type": "story",
      "url": "https://weirdware.io/aurora/cyberpunk-performance.html"
    },
    {
      "by": "qwertyforce",
      "descendants": 37,
      "id": 50960937,
      "kids": [
        50961406,
        50961085,
        50961256,
        50961191,
        50961795,
        50961202,
        50962008,
        50961879,
        50961278,
        50961461,
        50961238,
        50961339,
        50961475,
        50961313,
        50962137,
        50961092,
        50961846,
        50961038,
        50961728,
        50961862
      ],
      "score": 133,
      "text": "in the wake of anthropic&#x27;s restrictions on pretraining research, i am curious, how can one help improve open models?",
      "time": 1797649638,
      "title": "Ask HN: How can one help improve open models?",
      "type": "story"
    },
    {
      "by": "MadrasThorn",
      "descendants": 91,
      "id": 50957204,
      "kids": [
        50957396,
        50957436,
        50961264,
        50959409,
        50959101,
        50960706,
        50958845,
        50957956,
        50957797,
        50957777,
        50957429,
        50957875,
        50958344,
        50960476,
        50960370,
        50958904
      ],
      "score": 233,
      "time": 1797627416,
      "title": "Redis confirms GitHub breach: Hijacked accounts hit signing key",
      "type": "story",
      "url": "https://knoxcall.com/blog/article/redis-github-breach-package-signing-key"
    },
    {
      "by": "techteach00",
      "descendants": 15,
      "id": 50914222,
      "kids": [
        50961538,
        50962028,
        50961375,
        50961863,
        50961237,
        50961570,
        50961915,
        50961878,
        50961980,
        50914503
      ],
      "score": 47,
      "time": 1797389779,
      "title": "1970s Houseplants",
      "type": "story",
      "url": "https://www.goretro.com/2015/09/its-jungle-in-there-invasion-of-1970s.html"
    },
    {
      "by": "V3sr",
      "descendants": 85,
      "id": 50956530,
      "kids": [
        50957952,
        50960697,
        50961968,
        50957238,
        50957316,
        50957062,
        50957610,
        50957298,
        50959709,
        50959628,
        50957242,
        50957648,
        50957524,
        50959070,
        50957891,
        50957022,
        50961397,
        50959311,
        50957359,
        50960188,
        50957549,
        50962039,
        50956533,
        50961729,
        50961012,
        50957484,
        50959967,
        50957848,
        50959673
      ],
      "score": 264,
      "time": 1797623838,
      "title": "Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)",
      "type": "story",
      "url": "https://github.com/V3sr/chonk.cpp"
    },
    {
      "by": "aghuang",
      "descendants": 192,
      "id": 50957123,
      "kids": [
        50957883,
        50957988,
        50957576,
        50957741,
        50962108,
        50961411,
        50959995,
        50958253,
        50959186,
        50959003,
        50957595,
        50960525,
        50957943,
        50959720,
        50958863,
        50957643,
        50960968,
        50957823,
        50958926,
        50958893,
        50957499,
        50957450,
        50957523,
        50958114,
        50961162,
        50961155,
        50957949,
        50958314,
        50957683,
        50957602,
        50958395,
        50957688,
        50957641,
        50957510,
        50957870,
        50959393,
        50959904,
        50957845,
        50957479,
        50958270,
        50957541,
        50959287,
        50957716,
        50957533,
        50959583,
        50958027,
        50960720,
        50958073
      ],
      "score": 299,
      "time": 1797627026,
      "title": "New versions of CockroachDB are going to be closed source",
      "type": "story",
      "url": "https://www.cockroachlabs.com/blog/source-code-protection/"
    },
    {
      "by": "modulovalue",
      "descendants": 94,
      "id": 50958822,
      "kids": [
        50959538,
        50959386,
        50959895,
        50959801,
        50961979,
        50960450,
        50961114,
        50959756,
        50959302,
        50960147,
        50961267,
        50959575,
        50961824,
        50961175,
        50961528,
        50960355,
        50959401,
        50961290,
        50960757,
        50961065,
        50959655,
        50960728,
        50960440,
        50960058,
        50960899,
        50961444,
        50959839,
        50959283
      ],
      "score": 401,
      "time": 1797635844,
      "title": "Three bugs in Anthropic's verified Rattle parser",
      "type": "story",
      "url": "https://modulovalue.com/blog/bugs-in-a-verified-parser/"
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
      "by": "surprisetalk",
      "descendants": 308,
      "id": 50960304,
      "kids": [
        50961543,
        50961866,
        50961574,
        50961833,
        50961246,
        50961506,
        50962118,
        50961690,
        50960765,
        50960653,
        50962135,
        50961348,
        50961581,
        50960970,
        50960495,
        50960621,
        50960847,
        50961751,
        50960698,
        50960891,
        50961895,
        50960513,
        50961628,
        50961567,
        50961788,
        50960920,
        50961552,
        50961302,
        50960756,
        50960829,
        50962154,
        50961141,
        50961531,
        50962157,
        50962131,
        50961116,
        50960616,
        50961576,
        50960703,
        50962129,
        50961522,
        50962095,
        50961693,
        50960818,
        50962026,
        50961700,
        50960799,
        50961829,
        50961715,
        50961245,
        50961805,
        50961760,
        50961894,
        50960646,
        50961488,
        50961424,
        50961648,
        50962038,
        50961575,
        50960671,
        50962050,
        50961529,
        50961813,
        50960730,
        50961645,
        50961711,
        50961811,
        50961888,
        50960784,
        50961549,
        50961713,
        50961041,
        50960522,
        50961646,
        50961165,
        50960773,
        50961585,
        50962078,
        50960614,
        50961497,
        50961827,
        50961617,
        50961951,
        50960782,
        50960557,
        50961730,
        50960564,
        50960779,
        50960658,
        50961741,
        50961874,
        50960696,
        50962073,
        50961458,
        50961677,
        50961661,
        50960838,
        50961662,
        50961640,
        50961885,
        50960930,
        50961309,
        50960954,
        50961624,
        50961494,
        50961987,
        50960960,
        50961672,
        50961656,
        50960842,
        50960508
      ],
      "score": 340,
      "time": 1797644719,
      "title": "Expanding our safeguards on AI research",
      "type": "story",
      "url": "https://www.anthropic.com/news/expanding-safeguards-ai-research"
    },
    {
      "by": "rendx",
      "descendants": 295,
      "id": 50955002,
      "kids": [
        50956543,
        50958787,
        50959894,
        50955291,
        50961184,
        50955229,
        50955154,
        50955451,
        50955744,
        50955540,
        50956039,
        50961620,
        50957178,
        50956019,
        50955363,
        50955426,
        50955907,
        50955811,
        50955460,
        50958044,
        50958186,
        50959234,
        50957759,
        50959087,
        50962098,
        50959333,
        50957262,
        50956004,
        50955901,
        50957326,
        50958021,
        50957045,
        50959790,
        50958426,
        50957186,
        50955163,
        50957103,
        50955436,
        50955433,
        50955762,
        50955981,
        50956278,
        50955048,
        50956602,
        50955247,
        50955437
      ],
      "score": 1017,
      "time": 1797617161,
      "title": "Anna's Archive Torrent Swarm Triage",
      "type": "story",
      "url": "https://project-elyx.github.io/ATor/"
    },
    {
      "by": "giancarlostoro",
      "descendants": 139,
      "id": 50957517,
      "kids": [
        50960161,
        50958026,
        50959305,
        50958017,
        50961452,
        50959471,
        50959063,
        50958075,
        50958447,
        50958506,
        50958550,
        50958992,
        50960398,
        50958497,
        50959664,
        50959626,
        50957756,
        50958617,
        50959151,
        50959678,
        50960220,
        50959677,
        50957705,
        50960984,
        50959692,
        50961612,
        50960724,
        50958349,
        50957969,
        50958090,
        50958409,
        50958333,
        50961439,
        50958906,
        50959220,
        50960496
      ],
      "score": 448,
      "text": "<a href=\"https:&#x2F;&#x2F;huggingface.co&#x2F;meta-models&#x2F;Muse-Glimmer-1.5-30B\" rel=\"nofollow\">https:&#x2F;&#x2F;huggingface.co&#x2F;meta-models&#x2F;Muse-Glimmer-1.5-30B</a>",
      "time": 1797629094,
      "title": "Muse Glimmer 1.5",
      "type": "story",
      "url": "https://dev.meta.ai/models/muse-glimmer"
    },
    {
      "by": "cwaffles",
      "descendants": 82,
      "id": 50960211,
      "kids": [
        50961034,
        50960760,
        50960231,
        50961208,
        50960624,
        50961312,
        50961244,
        50960342,
        50960526,
        50960507,
        50960957,
        50960989,
        50961651,
        50960281
      ],
      "score": 141,
      "time": 1797643904,
      "title": "Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook",
      "type": "story",
      "url": "https://weirdware.io/aurora/cyberpunk-performance.html"
    },
    {
      "by": "qwertyforce",
      "descendants": 37,
      "id": 50960937,
      "kids": [
        50961406,
        50961085,
        50961256,
        50961191,
        50961795,
        50961202,
        50962008,
        50961879,
        50961278,
        50961461,
        50961238,
        50961339,
        50961475,
        50961313,
        50962137,
        50961092,
        50961846,
        50961038,
        50961728,
        50961862
      ],
      "score": 133,
      "text": "in the wake of anthropic&#x27;s restrictions on pretraining research, i am curious, how can one help improve open models?",
      "time": 1797649638,
      "title": "Ask HN: How can one help improve open models?",
      "type": "story"
    },
    {
      "by": "MadrasThorn",
      "descendants": 91,
      "id": 50957204,
      "kids": [
        50957396,
        50957436,
        50961264,
        50959409,
        50959101,
        50960706,
        50958845,
        50957956,
        50957797,
        50957777,
        50957429,
        50957875,
        50958344,
        50960476,
        50960370,
        50958904
      ],
      "score": 233,
      "time": 1797627416,
      "title": "Redis confirms GitHub breach: Hijacked accounts hit signing key",
      "type": "story",
      "url": "https://knoxcall.com/blog/article/redis-github-breach-package-signing-key"
    },
    {
      "by": "techteach00",
      "descendants": 15,
      "id": 50914222,
      "kids": [
        50961538,
        50962028,
        50961375,
        50961863,
        50961237,
        50961570,
        50961915,
        50961878,
        50961980,
        50914503
      ],
      "score": 47,
      "time": 1797389779,
      "title": "1970s Houseplants",
      "type": "story",
      "url": "https://www.goretro.com/2015/09/its-jungle-in-there-invasion-of-1970s.html"
    },
    {
      "by": "V3sr",
      "descendants": 85,
      "id": 50956530,
      "kids": [
        50957952,
        50960697,
        50961968,
        50957238,
        50957316,
        50957062,
        50957610,
        50957298,
        50959709,
        50959628,
        50957242,
        50957648,
        50957524,
        50959070,
        50957891,
        50957022,
        50961397,
        50959311,
        50957359,
        50960188,
        50957549,
        50962039,
        50956533,
        50961729,
        50961012,
        50957484,
        50959967,
        50957848,
        50959673
      ],
      "score": 264,
      "time": 1797623838,
      "title": "Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)",
      "type": "story",
      "url": "https://github.com/V3sr/chonk.cpp"
    },
    {
      "by": "aghuang",
      "descendants": 192,
      "id": 50957123,
      "kids": [
        50957883,
        50957988,
        50957576,
        50957741,
        50962108,
        50961411,
        50959995,
        50958253,
        50959186,
        50959003,
        50957595,
        50960525,
        50957943,
        50959720,
        50958863,
        50957643,
        50960968,
        50957823,
        50958926,
        50958893,
        50957499,
        50957450,
        50957523,
        50958114,
        50961162,
        50961155,
        50957949,
        50958314,
        50957683,
        50957602,
        50958395,
        50957688,
        50957641,
        50957510,
        50957870,
        50959393,
        50959904,
        50957845,
        50957479,
        50958270,
        50957541,
        50959287,
        50957716,
        50957533,
        50959583,
        50958027,
        50960720,
        50958073
      ],
      "score": 299,
      "time": 1797627026,
      "title": "New versions of CockroachDB are going to be closed source",
      "type": "story",
      "url": "https://www.cockroachlabs.com/blog/source-code-protection/"
    },
    {
      "by": "modulovalue",
      "descendants": 94,
      "id": 50958822,
      "kids": [
        50959538,
        50959386,
        50959895,
        50959801,
        50961979,
        50960450,
        50961114,
        50959756,
        50959302,
        50960147,
        50961267,
        50959575,
        50961824,
        50961175,
        50961528,
        50960355,
        50959401,
        50961290,
        50960757,
        50961065,
        50959655,
        50960728,
        50960440,
        50960058,
        50960899,
        50961444,
        50959839,
        50959283
      ],
      "score": 401,
      "time": 1797635844,
      "title": "Three bugs in Anthropic's verified Rattle parser",
      "type": "story",
      "url": "https://modulovalue.com/blog/bugs-in-a-verified-parser/"
    },
    {
      "by": "rendx",
      "descendants": 18,
      "id": 50954980,
      "kids": [
        50961280,
        50956803,
        50956989,
        50960039,
        50956899,
        50956820,
        50957269,
        50954986
      ],
      "score": 261,
      "text": "<i>&quot;Swarmholler is a local search engine for books and papers. It builds SQLite indexes from Anna’s Archive database dumps and other catalogs. You can search them offline from a browser or terminal.<p>When you pick a file, Swarmholler can look up which torrent contains it, fetch the pieces it needs, and check the result against the catalog hash. For papers with a DOI, it can also look for an open-access PDF via OpenAlex.&quot;</i>",
      "time": 1797617076,
      "title": "Swarmholler: Search Anna's Archive and other book and paper catalogs offline",
      "type": "story",
      "url": "https://github.com/emberian/swarmholler"
    },
    {
      "by": "colejohnson66",
      "descendants": 36,
      "id": 50956647,
      "kids": [
        50960926,
        50959744,
        50961521,
        50958710,
        50958520,
        50960481,
        50961650,
        50959934,
        50961817,
        50958138,
        50960210,
        50959681,
        50959909,
        50960774,
        50961126,
        50959042,
        50959470,
        50958587,
        50960605,
        50960554,
        50960224,
        50959580
      ],
      "score": 230,
      "time": 1797624409,
      "title": "Bongo Cat",
      "type": "story",
      "url": "https://bongo.cat/"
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
      "title": "The irony behind Anna's Archive shutdown",
      "url": "https://carette.xyz/posts/money_vs_justice/",
      "score": 152,
      "comments": 17,
      "tags": [
        "culture"
      ],
      "id": "iqgmqg"
    },
    {
      "title": "Three bugs in Anthropic's verified Rattle parser",
      "url": "https://modulovalue.com/blog/bugs-in-a-verified-parser/",
      "score": 28,
      "comments": 7,
      "tags": [
        "compilers",
        "programming"
      ],
      "id": "22yiyc"
    },
    {
      "title": "What code looks like when you're blind",
      "url": "https://quin.fyi/posts/what-code-looks-like.html",
      "score": 33,
      "comments": 4,
      "tags": [
        "a11y"
      ],
      "id": "tqjdmp"
    },
    {
      "title": "The ADHD simulator",
      "url": "https://www.straitstimes.com/multimedia/graphics/2026/12/how-adhd-feels/index.html",
      "score": 57,
      "comments": 22,
      "tags": [
        "cogsci"
      ],
      "id": "2epvs0"
    },
    {
      "title": "Git prepares for its 3.0 release",
      "url": "https://lwn.net/SubscriberLink/1113183/274435b7696666a2/",
      "score": 24,
      "comments": 14,
      "tags": [
        "vcs"
      ],
      "id": "irw4qu"
    },
    {
      "title": "Magnolia, a free post-quantum CA operated in Europe",
      "url": "https://blog.magnolia-ca.eu/hello/",
      "score": 202,
      "comments": 25,
      "tags": [
        "cryptography",
        "merkle-trees",
        "web"
      ],
      "id": "bkiyn5"
    },
    {
      "title": "Using a Terminal Built in 1983 Showed Me systemd Is Hooking Into bash To Silently Reveal Machine Information",
      "url": "https://changelog.complete.org/archives/45354-using-a-terminal-built-in-1983-showed-me-systemd-is-hooking-into-bash-to-silently-reveal-machine-information",
      "score": 39,
      "comments": 20,
      "tags": [
        "systemd"
      ],
      "id": "xqvw36"
    },
    {
      "title": "8 years with Gleam",
      "url": "https://crowdhailer.me/2026-12-17/8-years-with-gleam/",
      "score": 52,
      "comments": 3,
      "tags": [
        "gleam"
      ],
      "id": "rhejhq"
    },
    {
      "title": "What are you doing this weekend?",
      "url": "",
      "score": 17,
      "comments": 26,
      "tags": [
        "ask",
        "programming"
      ],
      "id": "rdx7ps"
    },
    {
      "title": "It took me 13 years to build a successor to Excel VBA",
      "url": "https://www.xlwings.org/blog/it-took-me-13-years-to-build-a-vba-successor",
      "score": 6,
      "comments": 0,
      "tags": [
        "python",
        "wasm"
      ],
      "id": "dwawx9"
    }
  ]
}
```

