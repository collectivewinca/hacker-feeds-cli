# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-20 06:22:53 UTC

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
      "reactions": 88,
      "comments": 49,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Gemini 4 Helium Against Neon, Hydrogen, Carbon, Argon, Flash and Gemma: Same Scores, Smallest Bill",
      "description": "Gemini 4 Helium through the Gemini API on GSM8K, BFCL and all 30 AIME 2025 problems, beside the seven Gemini and Gemma models measured before. It scores level with every Gemini 4 model, costs a quarter of Neon on short problems and a third on hard ones, and answers hard problems faster than Neon on every one.",
      "url": "https://dev.to/gde/gemini-4-helium-against-neon-hydrogen-carbon-argon-flash-and-gemma-same-scores-smallest-bill-2o8l",
      "tags": "gemini, gemma, benchmark, ai",
      "reactions": 19,
      "comments": 2,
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
      "title": "Postgres Is Healthy. Can My Agent Use Its Database Yet?",
      "description": "PostgreSQL said it was accepting connections. My first query immediately failed with relation...",
      "url": "https://dev.to/gde/postgres-is-healthy-can-my-agent-use-its-database-yet-3133",
      "tags": "testing, docker, postgres, devops",
      "reactions": 23,
      "comments": 8,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Managed Kafka disaster recovery across regions: one address, one approval, every confirmed message delivered",
      "description": "Two Managed Kafka clusters in two regions, MirrorMaker 2 between them, a Kafka proxy in front of the clients and a workflow that asks a human before anything changes. 81,297 confirmed messages, 100% delivered.",
      "url": "https://dev.to/gde/managed-kafka-disaster-recovery-across-regions-one-address-one-approval-every-confirmed-message-14bb",
      "tags": "googlecloud, kafka, devops, architecture",
      "reactions": 16,
      "comments": 7,
      "reading_time": 16,
      "author": "migas_moreno"
    },
    {
      "title": "How SynthID hides a watermark in AI text (and why it skips code)",
      "description": "A couple of years ago you could catch AI images by counting fingers. Models got better, and people...",
      "url": "https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d",
      "tags": "ai, gemini, machinelearning, python",
      "reactions": 39,
      "comments": 13,
      "reading_time": 7,
      "author": "annthurium"
    },
    {
      "title": "What Happens When 1,000 People Show Up?",
      "description": "Hi friends! 👋   Episode 2 of the CodeNewbie Podcast is out 🎉 and this one answers a question I hear...",
      "url": "https://dev.to/codenewbie/what-happens-when-1000-people-show-up-1a5m",
      "tags": "codenewbie, webperf, podcast, beginners",
      "reactions": 32,
      "comments": 3,
      "reading_time": 5,
      "author": "lolocoding"
    },
    {
      "title": "The ADK Hello World on a Cloud TPU VM, Next to Gemma 4",
      "description": "The ADK 2.x hello world agent runs on the host CPU of a Cloud TPU v5e-1 and calls Gemma 4 E2B on vLLM at 127.0.0.1. Scored by code over 200 sessions, it answers right 200 times in 200, at 1.27 seconds per question.",
      "url": "https://dev.to/gde/the-adk-hello-world-on-a-cloud-tpu-vm-next-to-gemma-4-5b9b",
      "tags": "gemma, adk, tpu, vllm",
      "reactions": 15,
      "comments": 1,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "Gemini Decision 2 vs Gemini Decision 1: Same Price, Sharper Answers",
      "description": "Gemini Decision 2 replaces Decision 1 on the Gemini Decisions API at the same price. Six benchmark runs per model on 48 labelled support tickets, a 1 to 100 question latency test, new confidence cutoffs, and an ADK agent switched over and tested in the terminal and the web UI.",
      "url": "https://dev.to/gde/gemini-decision-2-vs-gemini-decision-1-same-price-sharper-answers-124j",
      "tags": "gemini, adk, ai, machinelearning",
      "reactions": 32,
      "comments": 4,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "How Do You Diagnose a Headless Cypress Session That Never Reaches a Test?",
      "description": "Cypress accepted my command to run a broken spec. The command exited with code zero. A moment later...",
      "url": "https://dev.to/gde/how-do-you-diagnose-a-headless-cypress-session-that-never-reaches-a-test-43d3",
      "tags": "cypress, testing, webdev, debugging",
      "reactions": 22,
      "comments": 9,
      "reading_time": 3,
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
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1444,
      "added_stars": 3634,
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
      "author": "mksglu",
      "repo": "context-mode",
      "avatar": "https://github.com/mksglu.png",
      "repo_link": "https://github.com/mksglu/context-mode",
      "desc": "Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2833,
      "added_stars": 5515,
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
      "author": "DietrichGebert",
      "repo": "ponytail",
      "avatar": "https://github.com/DietrichGebert.png",
      "repo_link": "https://github.com/DietrichGebert/ponytail",
      "desc": "Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12763,
      "added_stars": 6668,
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
      "forks": 7728,
      "added_stars": 3866,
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
      "forks": 6140,
      "added_stars": 3042,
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
      "author": "juliangarnier",
      "repo": "anime",
      "avatar": "https://github.com/juliangarnier.png",
      "repo_link": "https://github.com/juliangarnier/anime",
      "desc": "JavaScript animation engine",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5202,
      "added_stars": 520,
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
      "author": "amElnagdy",
      "repo": "delegate-skills",
      "avatar": "https://github.com/amElnagdy.png",
      "repo_link": "https://github.com/amElnagdy/delegate-skills",
      "desc": "Delegate a coding task to a separate coding agent CLI, review the diff, land the commit yourself — one per implementer.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 239,
      "added_stars": 157,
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
      "author": "is-a-dev",
      "repo": "register",
      "avatar": "https://github.com/is-a-dev.png",
      "repo_link": "https://github.com/is-a-dev/register",
      "desc": "Grab your own sweet-looking '.is-a.dev' subdomain.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 39123,
      "added_stars": 100,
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
      "author": "HiveForensics-AI",
      "repo": "knolo-core",
      "avatar": "https://github.com/HiveForensics-AI.png",
      "repo_link": "https://github.com/HiveForensics-AI/knolo-core",
      "desc": "The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 283,
      "added_stars": 155,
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
      "forks": 2268,
      "added_stars": 1052,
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
      "author": "Javis603",
      "repo": "token-monitor",
      "avatar": "https://github.com/Javis603.png",
      "repo_link": "https://github.com/Javis603/token-monitor",
      "desc": "Local-first desktop app with multi-device sync. Track token usage, costs, limits, and sessions across 57+ AI coding tools — Claude Code, Codex, Cursor, OpenCode, Antigravity, OpenClaw, and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 454,
      "added_stars": 439,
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
      "author": "mozilla-firefox",
      "repo": "firefox",
      "avatar": "https://github.com/mozilla-firefox.png",
      "repo_link": "https://github.com/mozilla-firefox/firefox",
      "desc": "The official repository of Mozilla's Firefox web browser.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1950,
      "added_stars": 96,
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
      "title": "Can you prove why your AI declined a customer?",
      "description": "If your product uses AI to make a decision about a person, write down why it made that decision at...",
      "url": "https://dev.to/startupcafe/can-you-prove-why-your-ai-declined-a-customer-2p00",
      "tags": "discuss, ai, programming, startup",
      "reactions": 45,
      "comments": 32,
      "reading_time": 4,
      "author": "ndcodes"
    },
    {
      "title": "AI Agent Guardrails: The Café's New Barista Did Exactly What It Was Told",
      "description": "By 6 AM, Pip had finished every job on the list. No queue. No pending orders. No complaints.  No...",
      "url": "https://dev.to/thethirdcup/ai-agent-guardrails-the-cafes-new-barista-did-exactly-what-it-was-told-430",
      "tags": "ai, security, testing, discuss",
      "reactions": 82,
      "comments": 80,
      "reading_time": 7,
      "author": "shubhradev"
    },
    {
      "title": "Don't Copy My CLAUDE.md — Install the Synthetic Scars Sourdough Starter Kit Instead",
      "description": "Why copying someone else's static AI rules file rots on contact, and how a 10-second install of the Synthetic Scars Sourdough Starter Kit gives Antigravity, Claude Code, Codex, Cursor, and Gemini CLI a declarative Makefile DAG, an onboarding interview, and your own domain scars.",
      "url": "https://dev.to/gde/dont-copy-my-claudemd-install-the-synthetic-scars-sourdough-starter-kit-instead-4kdb",
      "tags": "ai, programming, productivity, softwareengineering",
      "reactions": 9,
      "comments": 16,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "Will MCP Apps Kill the Web? Let's Find Out (Live Demo🚀)",
      "description": "Will nobody use browsers anymore, with pieces of websites popping up inside our conversations with...",
      "url": "https://dev.to/sylwia-lask/will-mcp-apps-kill-the-web-lets-find-out-live-demo-1dp2",
      "tags": "ai, mcp, agents, webdev",
      "reactions": 170,
      "comments": 166,
      "reading_time": 9,
      "author": "sylwia-lask"
    },
    {
      "title": "To Ship or Not to Ship... Not Quite",
      "description": "A receipt and return tracker, built in one week.   TL;DR: Not Quite is a free receipt and return...",
      "url": "https://dev.to/earlgreyhot1701d/to-ship-or-not-to-ship-not-quite-g34",
      "tags": "ai, showdev, buildinpublic, antigravity",
      "reactions": 23,
      "comments": 3,
      "reading_time": 10,
      "author": "earlgreyhot1701d"
    },
    {
      "title": "I paid 25x for an AI reviewer. One written range rule did better.",
      "description": "My QA agent's reviewer cost $0.133 a run against $0.005 and still said PASS 7 times in 10 on tests that should fail. One written range rule made it INVALID 10…",
      "url": "https://dev.to/shubham399/i-paid-25x-for-an-ai-reviewer-one-written-range-rule-did-better-7ci",
      "tags": "ai, agents, llm, claudecode",
      "reactions": 11,
      "comments": 11,
      "reading_time": 9,
      "author": "shubham399"
    },
    {
      "title": "Offline SMS Buddy: Explaining Confusing SMS to Older Users, 100% On-Device",
      "description": "This is a submission for the Sentry Agent Tracing Challenge           What I Built   This project is...",
      "url": "https://dev.to/abhisekroy169/offline-sms-buddy-explaining-confusing-sms-to-older-users-100-on-device-15ej",
      "tags": "devchallenge, sentrychallenge, opensource, ai",
      "reactions": 7,
      "comments": 12,
      "reading_time": 5,
      "author": "abhisekroy169"
    },
    {
      "title": "Bringing NVIDIA Run:ai Control Plane Ideas to Docker Compose: Node Pools, Fair-Share Borrowing, 3-Layer Policies & Read-Only MCP",
      "description": "How we studied NVIDIA Run:ai's open-source Kubernetes control plane and adapted its best GPU efficiency, fair-share quota, 3-layer policy, async reporting, and read-only MCP/SRE skill patterns into Sarrera v1.16 — without needing Kubernetes.",
      "url": "https://dev.to/gde/bringing-nvidia-runai-control-plane-ideas-to-docker-compose-node-pools-fair-share-borrowing-51d2",
      "tags": "ai, devops, docker, opensource",
      "reactions": 8,
      "comments": 4,
      "reading_time": 7,
      "author": "marioezquerro"
    },
    {
      "title": "Which AI Coding Agent Should a Beginner Choose?",
      "description": "Every coding-agent vendor wants you to believe the choice is about raw power — whose model wins the...",
      "url": "https://dev.to/kami_butt_69b922ade8de012/which-ai-coding-agent-should-a-beginner-choose-27il",
      "tags": "ai, agents, programming, tutorial",
      "reactions": 1,
      "comments": 10,
      "reading_time": 3,
      "author": "kami_butt_69b922ade8de012"
    },
    {
      "title": "My Tamper-Evident Log Wasn't. Release Day Caught It.",
      "description": "My Tamper-Evident Log Wasn't. Release Day Caught It.   The entire point of a tamper-evident...",
      "url": "https://dev.to/debashish_ghosal/my-tamper-evident-log-wasnt-release-day-caught-it-109f",
      "tags": "discuss, ai, security, sdlc",
      "reactions": 15,
      "comments": 8,
      "reading_time": 4,
      "author": "debashish_ghosal"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "ethicsNotFound",
      "descendants": 83,
      "id": 50972876,
      "kids": [
        50973136,
        50973985,
        50973718,
        50973474,
        50973197,
        50973926,
        50973464,
        50973978,
        50973585,
        50973971,
        50973841,
        50973832,
        50973595,
        50973115,
        50973200,
        50973079,
        50973660,
        50973886,
        50973069,
        50973636,
        50973516,
        50973882,
        50973711,
        50973802,
        50973651,
        50973073,
        50973629,
        50973521,
        50973701,
        50973269,
        50973697,
        50973847
      ],
      "score": 201,
      "time": 1797734661,
      "title": "Cheapest/Fastest Uncensored DeepSeek v4.1 1214 Flash – 812 token/s",
      "type": "story",
      "url": "https://compute.cheap/models/deepseek-v4-1-flash"
    },
    {
      "by": "f6v",
      "descendants": 421,
      "id": 50968353,
      "kids": [
        50969940,
        50968657,
        50973436,
        50968992,
        50973950,
        50968851,
        50968903,
        50969821,
        50968678,
        50968955,
        50968798,
        50968768,
        50969995,
        50971893,
        50969157,
        50969175,
        50969990,
        50970348,
        50968929,
        50971807,
        50973614,
        50972892,
        50969557,
        50971239,
        50970323,
        50969983,
        50968796,
        50969403,
        50973432,
        50971277,
        50971885,
        50970265,
        50969843,
        50968842,
        50969271,
        50970566,
        50968485,
        50970377,
        50969970,
        50971418,
        50969189,
        50970057,
        50969153,
        50968461,
        50970358,
        50973879,
        50970031,
        50970922,
        50970320,
        50968748,
        50972449,
        50969504,
        50970689,
        50968824,
        50970205,
        50968529,
        50970007,
        50970399,
        50968978,
        50969478,
        50970923,
        50971121,
        50970588,
        50972096,
        50969161,
        50970430,
        50969447,
        50969332,
        50973643,
        50973881,
        50968763,
        50973815,
        50973975,
        50972655,
        50969061,
        50971385,
        50969296,
        50970446,
        50968621,
        50969078,
        50968658,
        50968710,
        50970798,
        50972742,
        50969591,
        50970646,
        50970241,
        50968592,
        50971187,
        50969146,
        50971934,
        50972486,
        50970799,
        50970346,
        50973528,
        50969141,
        50970767,
        50970012,
        50972601,
        50968756,
        50968822,
        50970690,
        50970735,
        50968605,
        50970268,
        50970791,
        50968916,
        50968813,
        50969949,
        50968954,
        50970549,
        50973458,
        50970506,
        50973213,
        50971023,
        50973328,
        50970850,
        50972394,
        50970592,
        50969318,
        50968967,
        50968862,
        50970494,
        50969257,
        50970468,
        50970899,
        50968792,
        50970403,
        50969395,
        50972231,
        50970425,
        50972121,
        50971176,
        50969417,
        50971815,
        50970789,
        50969997,
        50969793,
        50968629,
        50973274,
        50969764,
        50968809,
        50970251,
        50969285,
        50973893,
        50969390,
        50969045,
        50970999
      ],
      "score": 1313,
      "text": "I&#x27;m a postdoc and work in biomedical research. Our group focuses on computational analysis of human blood cells and we routinely train deep learning models on our data.<p>I&#x27;ve been using OpenAI and OpenCode for most of my code for some time now. Recently, we got a Claude For Science where scientific teams get a 100$ pro sub with a massive discount. It&#x27;s a very good deal and it worked great for about two months. Many people in our institute signed up for the same package as well.<p>The quality deteriorated massively couple days ago though. Opus 5.5 just refuses to touch any of my code with a stick. I only get a message saying the safeguards flagged my session and:<p>&gt; Details: [bio]<p>There&#x27;s no reason to flag the work from the biosafety perspective, of course. I&#x27;m simply analyzing steady-state data from healthy donors. I&#x27;ve also seen Opus 5.5 fail trying to research a grant proposal for me where I was asking for compute resources for developing a very generic bioinformatics tool.<p>What&#x27;s surprising is that Fable 5.2 continues to work (for now).<p>There&#x27;s no moral of the story, I&#x27;ve got zero loyalty to any of the AI providers and know they can stop working at any time.<p>tl;dr Opus 5.5 refuses to work on any of my &quot;machine learning for biology&quot; code.",
      "time": 1797704970,
      "title": "Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code",
      "type": "story"
    },
    {
      "by": "aghuang",
      "descendants": 151,
      "id": 50972208,
      "kids": [
        50973019,
        50972566,
        50972729,
        50972617,
        50973845,
        50972504,
        50972769,
        50972349,
        50972372,
        50972802,
        50972559,
        50972986,
        50972768,
        50972295,
        50973566,
        50972635,
        50972657,
        50972833,
        50972816,
        50973461,
        50972668,
        50973724,
        50972701,
        50973011,
        50973204,
        50973222,
        50972465,
        50972582,
        50973024,
        50972537,
        50972941,
        50972883,
        50972745
      ],
      "score": 188,
      "text": "<a href=\"https:&#x2F;&#x2F;github.com&#x2F;openai&#x2F;math&#x2F;tree&#x2F;82134501e62799757b9ca899d24403885c3dd1bf&#x2F;preprints&#x2F;The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026\" rel=\"nofollow\">https:&#x2F;&#x2F;github.com&#x2F;openai&#x2F;math&#x2F;tree&#x2F;82134501e62799757b9ca899...</a>",
      "time": 1797728355,
      "title": "The rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over Q",
      "type": "story",
      "url": "https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture"
    },
    {
      "by": "zdw",
      "descendants": 0,
      "id": 50973175,
      "score": 33,
      "time": 1797737773,
      "title": "AMD's Venice SoC: Navigating the Data Canals",
      "type": "story",
      "url": "https://chipsandcheese.com/p/amds-venice-soc-navigating-the-data"
    },
    {
      "by": "lukasschwab",
      "descendants": 290,
      "id": 50971112,
      "kids": [
        50972384,
        50971450,
        50973407,
        50971540,
        50971894,
        50973774,
        50972286,
        50973167,
        50971670,
        50971486,
        50971342,
        50973567,
        50972996,
        50973302,
        50973041,
        50972468,
        50971397,
        50973104,
        50972095,
        50972644,
        50971336,
        50973295,
        50971831,
        50972102,
        50973359,
        50971679,
        50971181,
        50971306,
        50972206,
        50973830,
        50972477,
        50971335,
        50973067,
        50971564,
        50972234,
        50972720,
        50972731,
        50971225,
        50971840,
        50972636,
        50971301,
        50972073,
        50973053,
        50971723,
        50971465,
        50971232,
        50971190,
        50972660,
        50972642,
        50972329,
        50972229,
        50972744,
        50971617,
        50972993,
        50972367,
        50972818,
        50973139,
        50973236
      ],
      "score": 640,
      "time": 1797720427,
      "title": "Don't pay Claude API rates",
      "type": "story",
      "url": "https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html"
    },
    {
      "by": "mwcampbell",
      "descendants": 39,
      "id": 50965110,
      "kids": [
        50972730,
        50972117,
        50971651,
        50970970,
        50970189,
        50970296,
        50972093,
        50970641,
        50972790,
        50971511,
        50970149,
        50971999,
        50971672,
        50970139,
        50972307,
        50972469,
        50970776,
        50972686,
        50970132,
        50973733,
        50972586,
        50973312,
        50970310,
        50972523,
        50970715,
        50970930,
        50970943,
        50971116
      ],
      "score": 303,
      "time": 1797689405,
      "title": "What code looks like when you're blind",
      "type": "story",
      "url": "https://quin.fyi/posts/what-code-looks-like.html"
    },
    {
      "by": "thunderbong",
      "descendants": 134,
      "id": 50961166,
      "kids": [
        50961541,
        50972210,
        50973836,
        50970727,
        50973849,
        50971476,
        50970461,
        50971020,
        50973029,
        50971127,
        50971804,
        50970563,
        50970875,
        50970772,
        50972956,
        50970786,
        50970384,
        50971328,
        50972738,
        50970483,
        50970873
      ],
      "score": 271,
      "time": 1797652115,
      "title": "Woman experienced 'hibernation-like' state in winter for more than 30 years",
      "type": "story",
      "url": "https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter"
    },
    {
      "by": "cookmeplox",
      "descendants": 72,
      "id": 50955613,
      "kids": [
        50973940,
        50970585,
        50970842,
        50972265,
        50970833,
        50973628,
        50971372,
        50970616,
        50971351,
        50970885,
        50971767,
        50973677,
        50970684,
        50971077,
        50972839,
        50970437,
        50970166,
        50971282,
        50972940,
        50970763,
        50972827,
        50972104,
        50972103,
        50971693,
        50971327,
        50973313,
        50971800,
        50973663,
        50970910,
        50970618,
        50972563,
        50970781
      ],
      "score": 239,
      "time": 1797619630,
      "title": "City Wikis could make the internet kinda fun again",
      "type": "story",
      "url": "https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again"
    },
    {
      "by": "jashkenas",
      "descendants": 127,
      "id": 50951469,
      "kids": [
        50970249,
        50968684,
        50972003,
        50972791,
        50962814,
        50971273,
        50952444,
        50973057,
        50970643,
        50968594,
        50968134,
        50971334,
        50970473,
        50971595,
        50970941,
        50971907,
        50971172,
        50972555,
        50971409,
        50973077,
        50972230,
        50967891,
        50972080
      ],
      "score": 233,
      "time": 1797601959,
      "title": "Notes from atop the A.I. summit",
      "type": "story",
      "url": "https://idlewords.com/2026/12/notes_from_atop_the_ai_summit.htm"
    },
    {
      "by": "redwood",
      "descendants": 1,
      "id": 50934922,
      "kids": [
        50973884
      ],
      "score": 14,
      "time": 1797511439,
      "title": "5k chariots: the largest chariot battle ever fought",
      "type": "story",
      "url": "https://en.wikipedia.org/wiki/Battle_of_Kadesh"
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
      "by": "ethicsNotFound",
      "descendants": 83,
      "id": 50972876,
      "kids": [
        50973136,
        50973985,
        50973718,
        50973474,
        50973197,
        50973926,
        50973464,
        50973978,
        50973585,
        50973971,
        50973841,
        50973832,
        50973595,
        50973115,
        50973200,
        50973079,
        50973660,
        50973886,
        50973069,
        50973636,
        50973516,
        50973882,
        50973711,
        50973802,
        50973651,
        50973073,
        50973629,
        50973521,
        50973701,
        50973269,
        50973697,
        50973847
      ],
      "score": 201,
      "time": 1797734661,
      "title": "Cheapest/Fastest Uncensored DeepSeek v4.1 1214 Flash – 812 token/s",
      "type": "story",
      "url": "https://compute.cheap/models/deepseek-v4-1-flash"
    },
    {
      "by": "f6v",
      "descendants": 421,
      "id": 50968353,
      "kids": [
        50969940,
        50968657,
        50973436,
        50968992,
        50973950,
        50968851,
        50968903,
        50969821,
        50968678,
        50968955,
        50968798,
        50968768,
        50969995,
        50971893,
        50969157,
        50969175,
        50969990,
        50970348,
        50968929,
        50971807,
        50973614,
        50972892,
        50969557,
        50971239,
        50970323,
        50969983,
        50968796,
        50969403,
        50973432,
        50971277,
        50971885,
        50970265,
        50969843,
        50968842,
        50969271,
        50970566,
        50968485,
        50970377,
        50969970,
        50971418,
        50969189,
        50970057,
        50969153,
        50968461,
        50970358,
        50973879,
        50970031,
        50970922,
        50970320,
        50968748,
        50972449,
        50969504,
        50970689,
        50968824,
        50970205,
        50968529,
        50970007,
        50970399,
        50968978,
        50969478,
        50970923,
        50971121,
        50970588,
        50972096,
        50969161,
        50970430,
        50969447,
        50969332,
        50973643,
        50973881,
        50968763,
        50973815,
        50973975,
        50972655,
        50969061,
        50971385,
        50969296,
        50970446,
        50968621,
        50969078,
        50968658,
        50968710,
        50970798,
        50972742,
        50969591,
        50970646,
        50970241,
        50968592,
        50971187,
        50969146,
        50971934,
        50972486,
        50970799,
        50970346,
        50973528,
        50969141,
        50970767,
        50970012,
        50972601,
        50968756,
        50968822,
        50970690,
        50970735,
        50968605,
        50970268,
        50970791,
        50968916,
        50968813,
        50969949,
        50968954,
        50970549,
        50973458,
        50970506,
        50973213,
        50971023,
        50973328,
        50970850,
        50972394,
        50970592,
        50969318,
        50968967,
        50968862,
        50970494,
        50969257,
        50970468,
        50970899,
        50968792,
        50970403,
        50969395,
        50972231,
        50970425,
        50972121,
        50971176,
        50969417,
        50971815,
        50970789,
        50969997,
        50969793,
        50968629,
        50973274,
        50969764,
        50968809,
        50970251,
        50969285,
        50973893,
        50969390,
        50969045,
        50970999
      ],
      "score": 1313,
      "text": "I&#x27;m a postdoc and work in biomedical research. Our group focuses on computational analysis of human blood cells and we routinely train deep learning models on our data.<p>I&#x27;ve been using OpenAI and OpenCode for most of my code for some time now. Recently, we got a Claude For Science where scientific teams get a 100$ pro sub with a massive discount. It&#x27;s a very good deal and it worked great for about two months. Many people in our institute signed up for the same package as well.<p>The quality deteriorated massively couple days ago though. Opus 5.5 just refuses to touch any of my code with a stick. I only get a message saying the safeguards flagged my session and:<p>&gt; Details: [bio]<p>There&#x27;s no reason to flag the work from the biosafety perspective, of course. I&#x27;m simply analyzing steady-state data from healthy donors. I&#x27;ve also seen Opus 5.5 fail trying to research a grant proposal for me where I was asking for compute resources for developing a very generic bioinformatics tool.<p>What&#x27;s surprising is that Fable 5.2 continues to work (for now).<p>There&#x27;s no moral of the story, I&#x27;ve got zero loyalty to any of the AI providers and know they can stop working at any time.<p>tl;dr Opus 5.5 refuses to work on any of my &quot;machine learning for biology&quot; code.",
      "time": 1797704970,
      "title": "Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code",
      "type": "story"
    },
    {
      "by": "aghuang",
      "descendants": 151,
      "id": 50972208,
      "kids": [
        50973019,
        50972566,
        50972729,
        50972617,
        50973845,
        50972504,
        50972769,
        50972349,
        50972372,
        50972802,
        50972559,
        50972986,
        50972768,
        50972295,
        50973566,
        50972635,
        50972657,
        50972833,
        50972816,
        50973461,
        50972668,
        50973724,
        50972701,
        50973011,
        50973204,
        50973222,
        50972465,
        50972582,
        50973024,
        50972537,
        50972941,
        50972883,
        50972745
      ],
      "score": 188,
      "text": "<a href=\"https:&#x2F;&#x2F;github.com&#x2F;openai&#x2F;math&#x2F;tree&#x2F;82134501e62799757b9ca899d24403885c3dd1bf&#x2F;preprints&#x2F;The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026\" rel=\"nofollow\">https:&#x2F;&#x2F;github.com&#x2F;openai&#x2F;math&#x2F;tree&#x2F;82134501e62799757b9ca899...</a>",
      "time": 1797728355,
      "title": "The rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over Q",
      "type": "story",
      "url": "https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture"
    },
    {
      "by": "zdw",
      "descendants": 0,
      "id": 50973175,
      "score": 33,
      "time": 1797737773,
      "title": "AMD's Venice SoC: Navigating the Data Canals",
      "type": "story",
      "url": "https://chipsandcheese.com/p/amds-venice-soc-navigating-the-data"
    },
    {
      "by": "lukasschwab",
      "descendants": 290,
      "id": 50971112,
      "kids": [
        50972384,
        50971450,
        50973407,
        50971540,
        50971894,
        50973774,
        50972286,
        50973167,
        50971670,
        50971486,
        50971342,
        50973567,
        50972996,
        50973302,
        50973041,
        50972468,
        50971397,
        50973104,
        50972095,
        50972644,
        50971336,
        50973295,
        50971831,
        50972102,
        50973359,
        50971679,
        50971181,
        50971306,
        50972206,
        50973830,
        50972477,
        50971335,
        50973067,
        50971564,
        50972234,
        50972720,
        50972731,
        50971225,
        50971840,
        50972636,
        50971301,
        50972073,
        50973053,
        50971723,
        50971465,
        50971232,
        50971190,
        50972660,
        50972642,
        50972329,
        50972229,
        50972744,
        50971617,
        50972993,
        50972367,
        50972818,
        50973139,
        50973236
      ],
      "score": 640,
      "time": 1797720427,
      "title": "Don't pay Claude API rates",
      "type": "story",
      "url": "https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html"
    },
    {
      "by": "mwcampbell",
      "descendants": 39,
      "id": 50965110,
      "kids": [
        50972730,
        50972117,
        50971651,
        50970970,
        50970189,
        50970296,
        50972093,
        50970641,
        50972790,
        50971511,
        50970149,
        50971999,
        50971672,
        50970139,
        50972307,
        50972469,
        50970776,
        50972686,
        50970132,
        50973733,
        50972586,
        50973312,
        50970310,
        50972523,
        50970715,
        50970930,
        50970943,
        50971116
      ],
      "score": 303,
      "time": 1797689405,
      "title": "What code looks like when you're blind",
      "type": "story",
      "url": "https://quin.fyi/posts/what-code-looks-like.html"
    },
    {
      "by": "thunderbong",
      "descendants": 134,
      "id": 50961166,
      "kids": [
        50961541,
        50972210,
        50973836,
        50970727,
        50973849,
        50971476,
        50970461,
        50971020,
        50973029,
        50971127,
        50971804,
        50970563,
        50970875,
        50970772,
        50972956,
        50970786,
        50970384,
        50971328,
        50972738,
        50970483,
        50970873
      ],
      "score": 271,
      "time": 1797652115,
      "title": "Woman experienced 'hibernation-like' state in winter for more than 30 years",
      "type": "story",
      "url": "https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter"
    },
    {
      "by": "cookmeplox",
      "descendants": 72,
      "id": 50955613,
      "kids": [
        50973940,
        50970585,
        50970842,
        50972265,
        50970833,
        50973628,
        50971372,
        50970616,
        50971351,
        50970885,
        50971767,
        50973677,
        50970684,
        50971077,
        50972839,
        50970437,
        50970166,
        50971282,
        50972940,
        50970763,
        50972827,
        50972104,
        50972103,
        50971693,
        50971327,
        50973313,
        50971800,
        50973663,
        50970910,
        50970618,
        50972563,
        50970781
      ],
      "score": 239,
      "time": 1797619630,
      "title": "City Wikis could make the internet kinda fun again",
      "type": "story",
      "url": "https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again"
    },
    {
      "by": "jashkenas",
      "descendants": 127,
      "id": 50951469,
      "kids": [
        50970249,
        50968684,
        50972003,
        50972791,
        50962814,
        50971273,
        50952444,
        50973057,
        50970643,
        50968594,
        50968134,
        50971334,
        50970473,
        50971595,
        50970941,
        50971907,
        50971172,
        50972555,
        50971409,
        50973077,
        50972230,
        50967891,
        50972080
      ],
      "score": 233,
      "time": 1797601959,
      "title": "Notes from atop the A.I. summit",
      "type": "story",
      "url": "https://idlewords.com/2026/12/notes_from_atop_the_ai_summit.htm"
    },
    {
      "by": "redwood",
      "descendants": 1,
      "id": 50934922,
      "kids": [
        50973884
      ],
      "score": 14,
      "time": 1797511439,
      "title": "5k chariots: the largest chariot battle ever fought",
      "type": "story",
      "url": "https://en.wikipedia.org/wiki/Battle_of_Kadesh"
    },
    {
      "by": "brian-bfz",
      "descendants": 42,
      "id": 50972693,
      "kids": [
        50973150,
        50973483,
        50972937,
        50973320,
        50972811,
        50973329,
        50973347,
        50973749,
        50972904,
        50973311,
        50973364,
        50973331,
        50973693,
        50973262,
        50972969,
        50972813,
        50972968,
        50973177,
        50973031,
        50973816,
        50972785,
        50973661,
        50973703,
        50972704,
        50973324,
        50973014,
        50972807,
        50973441,
        50972840,
        50972897,
        50973160,
        50973117,
        50973771,
        50972908,
        50972812,
        50973086,
        50973220,
        50972832
      ],
      "score": 226,
      "time": 1797732993,
      "title": "Claudnt: A chatbot that refuses every request",
      "type": "story",
      "url": "https://www.daniellitt.com/research-preview/"
    },
    {
      "by": "fauigerzigerk",
      "descendants": 768,
      "id": 50965083,
      "kids": [
        50967470,
        50966020,
        50968963,
        50969433,
        50965996,
        50966066,
        50966210,
        50968428,
        50972821,
        50969554,
        50967860,
        50965932,
        50967806,
        50966928,
        50973839,
        50968864,
        50966787,
        50965628,
        50966264,
        50968850,
        50965885,
        50969484,
        50965418,
        50970825,
        50967645,
        50966348,
        50969547,
        50966472,
        50970687,
        50973392,
        50969099,
        50967468,
        50965975,
        50968189,
        50967517,
        50968957,
        50967594,
        50969596,
        50966056,
        50966283,
        50965799,
        50970227,
        50966831,
        50966498,
        50966792,
        50970355,
        50967555,
        50965917,
        50968861,
        50972611,
        50971892,
        50966646,
        50968408,
        50969699,
        50966285,
        50965854,
        50968016,
        50966937,
        50967817,
        50966493,
        50973592,
        50969986,
        50966765,
        50966737,
        50969682,
        50967006,
        50969672,
        50971434,
        50971384,
        50973979,
        50969509,
        50966245,
        50966721,
        50965434,
        50966086,
        50973192,
        50966671,
        50966322,
        50965861,
        50973573,
        50966157,
        50965933,
        50966863,
        50969144,
        50965941,
        50966280,
        50965962,
        50966533,
        50965878,
        50965608,
        50970615,
        50968051,
        50968108,
        50966108,
        50967729,
        50966897,
        50966101,
        50965830,
        50968221,
        50965850,
        50965931,
        50966079,
        50965684,
        50969866,
        50967117,
        50967075,
        50971503,
        50967888,
        50966379,
        50970317,
        50968725,
        50965816,
        50971105,
        50966466,
        50965995,
        50966640,
        50967367,
        50966740,
        50970173,
        50968802,
        50967650,
        50965721,
        50968951,
        50970719,
        50968612,
        50969472,
        50966376,
        50967769,
        50967569,
        50969139,
        50969558,
        50972403,
        50966717,
        50965534,
        50969184,
        50967681,
        50967556,
        50967289,
        50967466,
        50966490,
        50967096,
        50968805,
        50966967,
        50968521,
        50966557,
        50966845,
        50968615,
        50968727,
        50973362,
        50967279,
        50966039,
        50969683,
        50967079,
        50969375
      ],
      "score": 2258,
      "text": "See also <a href=\"https:&#x2F;&#x2F;twitter.com&#x2F;ylecun&#x2F;status&#x2F;2134295429923676256\" rel=\"nofollow\">https:&#x2F;&#x2F;twitter.com&#x2F;ylecun&#x2F;status&#x2F;2134295429923676256</a>",
      "time": 1797689184,
      "title": "Anthropic is becoming one of the greatest threats to scientific freedom",
      "type": "story",
      "url": "https://twitter.com/mark_k/status/2134189805395120497"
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
      "title": "What code looks like when you're blind",
      "url": "https://quin.fyi/posts/what-code-looks-like.html",
      "score": 168,
      "comments": 38,
      "tags": [
        "a11y"
      ],
      "id": "tqjdmp"
    },
    {
      "title": "Are we over Electron yet?",
      "url": "https://areweoverelectronyet.com",
      "score": 28,
      "comments": 23,
      "tags": [
        "javascript",
        "web"
      ],
      "id": "pxroda"
    },
    {
      "title": "Three bugs in Anthropic's verified Rattle parser",
      "url": "https://modulovalue.com/blog/bugs-in-a-verified-parser/",
      "score": 93,
      "comments": 39,
      "tags": [
        "compilers",
        "formalmethods"
      ],
      "id": "22yiyc"
    },
    {
      "title": "Now you can change GNOME default terminal",
      "url": "https://blogs.gnome.org/ignapk/2026/12/07/flatpak-stf-finalizing-terminal-intent/",
      "score": 29,
      "comments": 9,
      "tags": [
        "linux"
      ],
      "id": "ix3r0y"
    },
    {
      "title": "Adobe Must Die",
      "url": "https://www.youtube.com/watch?v=5Xhs11FMI0w",
      "score": 8,
      "comments": 0,
      "tags": [
        "finance",
        "law",
        "video"
      ],
      "id": "r0swnt"
    },
    {
      "title": "Brilliant Computer Chip Diné Weaving",
      "url": "http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html",
      "score": 11,
      "comments": 0,
      "tags": [
        "art",
        "hardware",
        "historical"
      ],
      "id": "21rcfi"
    },
    {
      "title": "Nitrokey is now  FIDO Level 2 certified",
      "url": "https://www.nitrokey.com/blog/2026/nitrokey-3-firmware-v20",
      "score": 13,
      "comments": 1,
      "tags": [
        "cryptography",
        "hardware",
        "security"
      ],
      "id": "3miz8j"
    },
    {
      "title": "The irony behind Anna's Archive shutdown",
      "url": "https://carette.xyz/posts/money_vs_justice/",
      "score": 189,
      "comments": 24,
      "tags": [
        "culture"
      ],
      "id": "iqgmqg"
    },
    {
      "title": "Deploying a payphone on a tiny Pacific Island for fun and zero profit",
      "url": "https://nickvsnetworking.com/deploying-a-payphone-on-a-tiny-pacific-island-for-fun-and-zero-profit/",
      "score": 13,
      "comments": 0,
      "tags": [
        "networking"
      ],
      "id": "0tsgpr"
    },
    {
      "title": "Semantic Versioning is Dead",
      "url": "https://mike.daless.io/posts/2026/12/semantic-versioning-is-dead.html",
      "score": 9,
      "comments": 18,
      "tags": [
        "programming",
        "vcs"
      ],
      "id": "rzpbu5"
    }
  ]
}
```

