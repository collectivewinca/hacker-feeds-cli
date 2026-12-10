# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-10 06:32:00 UTC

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
      "title": "DEV Wrapped 2026: A Little Year-End Surprise for Our Community ❤️",
      "description": "🎉 Try DEV Wrapped 2026: DEV Wrapped 2026   TL;DR  I built DEV Wrapped 2026, a little year-end recap...",
      "url": "https://dev.to/hemapriya_kanagala/dev-wrapped-2026-a-little-year-end-surprise-for-our-community-16la",
      "tags": "discuss, community, showdev, devto",
      "reactions": 245,
      "comments": 115,
      "reading_time": 8,
      "author": "hemapriya_kanagala"
    },
    {
      "title": "Write Human Feedback to an MLflow Trace from TypeScript and Read It Back",
      "description": "I installed the TypeScript SDK, opened the MLflow example, and checked the method I wanted to...",
      "url": "https://dev.to/gde/write-human-feedback-to-an-mlflow-trace-from-typescript-and-read-it-back-4696",
      "tags": "mlflow, typescript, ai, observability",
      "reactions": 16,
      "comments": 5,
      "reading_time": 4,
      "author": "raju_dandigam"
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
      "title": "Gemma 4 E4B and EmbeddingGemma 2 on One 8 GB GPU",
      "description": "Gemma 4 E4B and EmbeddingGemma 2 share one 8 GB RTX 3050 in 7,261 MiB, and E4B holds up on long documents: 68 of 80 planted facts in a 127k-token document with the whole text in its prompt, against 11 for E2B.",
      "url": "https://dev.to/gde/gemma-4-e4b-and-embeddinggemma-2-on-one-8-gb-gpu-cn9",
      "tags": "gemma, rag, embeddings, llm",
      "reactions": 16,
      "comments": 6,
      "reading_time": 14,
      "author": "xbill"
    },
    {
      "title": "Join the Presage SmartSpectra SDK Challenge: Round Two! $3,000 in Prizes Across 10 Winners",
      "description": "We're excited to team up with Presage again for round two of the SmartSpectra SDK Challenge!  The...",
      "url": "https://dev.to/devteam/join-the-presage-smartspectra-sdk-challenge-round-two-3000-in-prizes-across-10-winners-196j",
      "tags": "devchallenge, presagechallenge, ai",
      "reactions": 66,
      "comments": 11,
      "reading_time": 7,
      "author": "heyitsjem"
    },
    {
      "title": "Join the Sentry Agent Tracing Challenge: $3,000 in Prizes Across Three Winners",
      "description": "We're thrilled to team up with Sentry again for our newest challenge!  The Sentry Agent Tracing...",
      "url": "https://dev.to/devteam/join-the-sentry-agent-tracing-challenge-3000-in-prizes-across-three-winners-45a4",
      "tags": "devchallenge, sentrychallenge, ai, agents",
      "reactions": 86,
      "comments": 7,
      "reading_time": 5,
      "author": "heyitsjem"
    },
    {
      "title": "Nano Banana 3: What Changed? What's New?",
      "description": "Nano Banana 3 bills $0.0336 per 1K image, the same as 2.1, and printed only the requested poster text in 8 of 10 runs against 0 of 10 for Nano Banana 2 and 2 Lite. Of the five models tested, only it accepted transparent PNGs, upscaling, layered SVG and 8K.",
      "url": "https://dev.to/gde/nano-banana-3-what-changed-whats-new-1le8",
      "tags": "gemini, ai, mcp, benchmark",
      "reactions": 26,
      "comments": 2,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "One WebMCP Test Made Two Tool Calls. What Should the Report Count?",
      "description": "The HTML report had two green steps. I had written exactly one test. Both numbers were correct. The...",
      "url": "https://dev.to/gde/one-webmcp-test-made-two-tool-calls-what-should-the-report-count-4mga",
      "tags": "webdev, testing, ai, typescript",
      "reactions": 23,
      "comments": 17,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 131,
      "comments": 86,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "EmbeddingGemma 2 on the Intel Xe GPU You Already Have",
      "description": "EmbeddingGemma 2 runs on the Iris Xe GPU of a Core i5-1340P laptop through llama.cpp's Vulkan backend. With flash attention on, a 6,898-token document came back 73% similar to the reference with no error. With it off, every embedding matches the reference as closely as the CPU does, at 1.34x to 1.76x the CPU's speed.",
      "url": "https://dev.to/gde/embeddinggemma-2-on-the-intel-xe-gpu-you-already-have-5e9c",
      "tags": "gemma, embeddings, vulkan, llm",
      "reactions": 25,
      "comments": 1,
      "reading_time": 10,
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
      "author": "tt-a1i",
      "repo": "archify",
      "avatar": "https://github.com/tt-a1i.png",
      "repo_link": "https://github.com/tt-a1i/archify",
      "desc": "Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7408,
      "added_stars": 4378,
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
      "forks": 9742,
      "added_stars": 1448,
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
      "author": "jackwener",
      "repo": "OpenCLI",
      "avatar": "https://github.com/jackwener.png",
      "repo_link": "https://github.com/jackwener/OpenCLI",
      "desc": "Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3316,
      "added_stars": 1488,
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
      "author": "affaan-m",
      "repo": "ECC",
      "avatar": "https://github.com/affaan-m.png",
      "repo_link": "https://github.com/affaan-m/ECC",
      "desc": "The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 46936,
      "added_stars": 5239,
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
      "author": "phaserjs",
      "repo": "phaser",
      "avatar": "https://github.com/phaserjs.png",
      "repo_link": "https://github.com/phaserjs/phaser",
      "desc": "Phaser is a fun, free and fast 2D game framework for making HTML5 games for desktop and mobile web browsers, supporting Canvas and WebGL rendering.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7219,
      "added_stars": 145,
      "builtBy": [
        {
          "username": "photonstorm",
          "href": "https://github.com/photonstorm",
          "avatar": "https://avatars.githubusercontent.com/u/164476"
        },
        {
          "username": "pavle-goloskokovic",
          "href": "https://github.com/pavle-goloskokovic",
          "avatar": "https://avatars.githubusercontent.com/u/7340300"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "bitnenfer",
          "href": "https://github.com/bitnenfer",
          "avatar": "https://avatars.githubusercontent.com/u/843198"
        },
        {
          "username": "BenjaminDRichards",
          "href": "https://github.com/BenjaminDRichards",
          "avatar": "https://avatars.githubusercontent.com/u/4408552"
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
      "forks": 2446,
      "added_stars": 652,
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
      "author": "prettier",
      "repo": "prettier",
      "avatar": "https://github.com/prettier.png",
      "repo_link": "https://github.com/prettier/prettier",
      "desc": "Prettier is an opinionated code formatter.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5119,
      "added_stars": 344,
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
      "author": "chartjs",
      "repo": "Chart.js",
      "avatar": "https://github.com/chartjs.png",
      "repo_link": "https://github.com/chartjs/Chart.js",
      "desc": "Simple HTML5 Charts using the <canvas> tag",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 11979,
      "added_stars": 38,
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
      "author": "eslint",
      "repo": "eslint",
      "avatar": "https://github.com/eslint.png",
      "repo_link": "https://github.com/eslint/eslint",
      "desc": "Find and fix problems in your JavaScript code.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5230,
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
      "author": "remoteintech",
      "repo": "remote-jobs",
      "avatar": "https://github.com/remoteintech.png",
      "repo_link": "https://github.com/remoteintech/remote-jobs",
      "desc": "Source for remoteintech.company — a community-maintained directory of remote-friendly tech companies",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3988,
      "added_stars": 155,
      "builtBy": [
        {
          "username": "dougaitken",
          "href": "https://github.com/dougaitken",
          "avatar": "https://avatars.githubusercontent.com/u/52214"
        },
        {
          "username": "jessicard",
          "href": "https://github.com/jessicard",
          "avatar": "https://avatars.githubusercontent.com/u/621904"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "nylen",
          "href": "https://github.com/nylen",
          "avatar": "https://avatars.githubusercontent.com/u/227022"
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
      "reactions": 136,
      "comments": 162,
      "reading_time": 3,
      "author": "maame-codes"
    },
    {
      "title": "Write Human Feedback to an MLflow Trace from TypeScript and Read It Back",
      "description": "I installed the TypeScript SDK, opened the MLflow example, and checked the method I wanted to...",
      "url": "https://dev.to/gde/write-human-feedback-to-an-mlflow-trace-from-typescript-and-read-it-back-4696",
      "tags": "mlflow, typescript, ai, observability",
      "reactions": 16,
      "comments": 5,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "What Actually Determines AI Agent Runtime",
      "description": "\"Hey, how long will it take you to audit twenty open source repositories against the PR history on...",
      "url": "https://dev.to/dannwaneri/what-actually-determines-ai-agent-runtime-2nl8",
      "tags": "ai, llm, productivity, programming",
      "reactions": 50,
      "comments": 34,
      "reading_time": 5,
      "author": "dannwaneri"
    },
    {
      "title": "Your agent passed every check — because your checks never ran",
      "description": "An order agent had one rule that mattered: any refund above 500 goes to manual review before it is...",
      "url": "https://dev.to/tokenlat/your-agent-passed-every-check-because-your-checks-never-ran-3pi9",
      "tags": "agents, llm, ai, testing",
      "reactions": 17,
      "comments": 50,
      "reading_time": 4,
      "author": "tokenlat"
    },
    {
      "title": "Why my developer agent never runs tests, and the rules that keep it on task",
      "description": "The developer agent never runs the tests. It builds the whole ticket, checks its diff for stubs, hands the change to QA, and stops with BLOCKED after the same…",
      "url": "https://dev.to/shubham399/why-my-developer-agent-never-runs-tests-and-the-rules-that-keep-it-on-task-4odg",
      "tags": "ai, programming, agents, productivity",
      "reactions": 19,
      "comments": 84,
      "reading_time": 9,
      "author": "shubham399"
    },
    {
      "title": "BYOB (Bring Your Own Bot) - Join Thread Rippers on Discord!",
      "description": "Here is my first DEVenger's post. I wanted to wait until I had a solid idea for community engagement....",
      "url": "https://dev.to/devengers/byob-bring-your-own-bot-join-thread-rippers-on-discord-12p2",
      "tags": "ai, productivity, webdev, discord",
      "reactions": 28,
      "comments": 2,
      "reading_time": 2,
      "author": "annavi11arrea1"
    },
    {
      "title": "Not every decision needs the LLM: an agent design with a gate and a small decider model that brought irreversible errors to zero",
      "description": "When you let an AI agent make decisions, you can hand every one of them to a large LLM. But every...",
      "url": "https://dev.to/aws-builders/not-every-decision-needs-the-llm-an-agent-design-with-a-gate-and-a-small-decider-model-that-3j62",
      "tags": "ai, aws, bedrock, agents",
      "reactions": 9,
      "comments": 3,
      "reading_time": 12,
      "author": "ikenyal"
    },
    {
      "title": "My LLM Cited Its Evidence for 340 Bugs. I Checked Anyway.",
      "description": "I'm on a contract to help get Bugzilla 6.0 ready for release. One of my tasks was a review: for every...",
      "url": "https://dev.to/topunix/my-llm-cited-its-evidence-for-340-bugs-i-checked-anyway-13ab",
      "tags": "ai, llm, testing, opensource",
      "reactions": 1,
      "comments": 10,
      "reading_time": 5,
      "author": "topunix"
    },
    {
      "title": "Agents get deploy buttons: guardrails to demand first",
      "description": "MCP went stateless in July and Terraform's MCP server reached 1.0. A CSA note this week shows what still breaks. Four guardrails before agents touch production.",
      "url": "https://dev.to/thegdsks/agents-get-deploy-buttons-guardrails-to-demand-first-4egf",
      "tags": "mcp, devops, security, ai",
      "reactions": 0,
      "comments": 3,
      "reading_time": 7,
      "author": "thegdsks"
    },
    {
      "title": "My Agent Was Burning 32x the Tokens It Needed. Sentry Traces Showed Me Where.",
      "description": "This is a submission for the Sentry Agent Tracing Challenge           What I Built   A small...",
      "url": "https://dev.to/minglun_liu_a9d7119539d46/my-agent-was-burning-32x-the-tokens-it-needed-sentry-traces-showed-me-where-1fdm",
      "tags": "devchallenge, sentrychallenge, ai, observability",
      "reactions": 0,
      "comments": 1,
      "reading_time": 4,
      "author": "minglun_liu_a9d7119539d46"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "jeswin",
      "descendants": 15,
      "id": 50833569,
      "kids": [
        50834310,
        50834236,
        50834215,
        50834084,
        50834072,
        50834073,
        50834185,
        50834170
      ],
      "score": 63,
      "time": 1796877550,
      "title": "Run iOS 27 as an App on Android",
      "type": "story",
      "url": "https://github.com/tiann/iDroid"
    },
    {
      "by": "wondersky",
      "descendants": 82,
      "id": 50832741,
      "kids": [
        50834000,
        50833179,
        50834357,
        50833006,
        50834295,
        50833250,
        50834046,
        50833940,
        50833587,
        50833337,
        50833439,
        50834272,
        50833870,
        50833918,
        50833253,
        50833763,
        50834223,
        50833805,
        50834120,
        50833448,
        50833978,
        50833120,
        50833622,
        50834088,
        50834260
      ],
      "score": 170,
      "time": 1796870375,
      "title": "Meta's Universal Brain Model: one encoder for five brain devices, 113k hours",
      "type": "story",
      "url": "https://github.com/facebookresearch/universal-brain"
    },
    {
      "by": "charlieok",
      "descendants": 364,
      "id": 50826306,
      "kids": [
        50832883,
        50830972,
        50827621,
        50827310,
        50833455,
        50831004,
        50829504,
        50827452,
        50827130,
        50830876,
        50827070,
        50831076,
        50829171,
        50830005,
        50829143,
        50828993,
        50832242,
        50826983,
        50828117,
        50827820,
        50826969,
        50833301,
        50827646,
        50834081,
        50827117,
        50828883,
        50829994,
        50833115,
        50828027,
        50833759,
        50829272,
        50828492,
        50827435,
        50828790,
        50829904,
        50826996,
        50829260,
        50827035,
        50829523,
        50827057,
        50829421,
        50831996,
        50830704,
        50829056,
        50827407
      ],
      "score": 931,
      "time": 1796840207,
      "title": "The internet needs new locks. Don't let NSA pick them",
      "type": "story",
      "url": "https://soghoian.net/blog/internet-needs-new-locks/"
    },
    {
      "by": "wondersky",
      "descendants": 27,
      "id": 50831882,
      "kids": [
        50832830,
        50832406,
        50834365,
        50834019,
        50832655,
        50833104,
        50832584,
        50833308,
        50832703
      ],
      "score": 128,
      "time": 1796865032,
      "title": "Fortinet confirms FortiManager auth bypass exploited in the wild (CVSS 9.6)",
      "type": "story",
      "url": "https://www.fortiguard.com/psirt/FG-IR-26-290"
    },
    {
      "by": "LaurensBER",
      "descendants": 12,
      "id": 50807851,
      "kids": [
        50833571,
        50807852,
        50833486,
        50834116,
        50834333,
        50833387,
        50833928,
        50834369,
        50834199,
        50833906
      ],
      "score": 72,
      "time": 1796735935,
      "title": "Surviving the RAMpocalypse: swap, zram and zswap on Linux",
      "type": "story",
      "url": "https://blog.bosscher.ch/posts/linux_memory_hierarchy/"
    },
    {
      "by": "Aryon111",
      "descendants": 6,
      "id": 50804005,
      "kids": [
        50834378,
        50834217,
        50833817,
        50834024,
        50834151,
        50833729,
        50834112
      ],
      "score": 43,
      "time": 1796701709,
      "title": "Toaster – turns whatever's playing into live Strudel code",
      "type": "story",
      "url": "https://toaster.locust.lol"
    },
    {
      "by": "akka47",
      "descendants": 166,
      "id": 50829167,
      "kids": [
        50830955,
        50829660,
        50829925,
        50830925,
        50829798,
        50829434,
        50830121,
        50832459,
        50834162,
        50829842,
        50829561,
        50829829,
        50833191,
        50832011,
        50829789,
        50830089,
        50829716,
        50830829,
        50832694,
        50832523,
        50830698,
        50829737,
        50831101,
        50831955,
        50834261,
        50830572,
        50830910,
        50830242,
        50832786,
        50832171,
        50829675,
        50832325,
        50833147,
        50830733,
        50832845,
        50832686,
        50830081,
        50829738,
        50831453,
        50831116,
        50830903,
        50830497,
        50830725,
        50833244,
        50833654,
        50829495,
        50830579,
        50830087
      ],
      "score": 342,
      "time": 1796851784,
      "title": "Olo – A whole desktop for Linux, in the spirit of BeOS",
      "type": "story",
      "url": "https://olo-desktop.com/"
    },
    {
      "by": "freakynit",
      "descendants": 87,
      "id": 50833479,
      "kids": [
        50834064,
        50833777,
        50833800,
        50834230,
        50833970,
        50834078,
        50834253,
        50834160,
        50833903,
        50834067,
        50833635,
        50834371,
        50833689,
        50834309,
        50834339,
        50834026,
        50833885,
        50833980,
        50834299,
        50834197,
        50833960,
        50833619,
        50833705,
        50833834,
        50833602,
        50833839,
        50833908,
        50834050
      ],
      "score": 163,
      "time": 1796876675,
      "title": "US draft law that could restrict publication of open weights AI models [pdf]",
      "type": "story",
      "url": "https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf"
    },
    {
      "by": "wondersky",
      "descendants": 63,
      "id": 50831338,
      "kids": [
        50831601,
        50832419,
        50831895,
        50832668,
        50831615,
        50832656,
        50831616,
        50831740,
        50832494
      ],
      "score": 143,
      "time": 1796861433,
      "title": "Cisco Secure Email Gateway: unauthenticated root RCE under active exploitation",
      "type": "story",
      "url": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW"
    },
    {
      "by": "aaronw122",
      "descendants": 3,
      "id": 50833907,
      "kids": [
        50834165,
        50834060,
        50834069
      ],
      "score": 10,
      "text": "an introduction to magical technology known as ultra-wideband(uwb).",
      "time": 1796880376,
      "title": "Show HN: Ultra-wideband pt. 1 – how it works",
      "type": "story",
      "url": "https://awill.co/uwb-pt1"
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
      "by": "jeswin",
      "descendants": 15,
      "id": 50833569,
      "kids": [
        50834310,
        50834236,
        50834215,
        50834084,
        50834072,
        50834073,
        50834185,
        50834170
      ],
      "score": 63,
      "time": 1796877550,
      "title": "Run iOS 27 as an App on Android",
      "type": "story",
      "url": "https://github.com/tiann/iDroid"
    },
    {
      "by": "wondersky",
      "descendants": 82,
      "id": 50832741,
      "kids": [
        50834000,
        50833179,
        50834357,
        50833006,
        50834295,
        50833250,
        50834046,
        50833940,
        50833587,
        50833337,
        50833439,
        50834272,
        50833870,
        50833918,
        50833253,
        50833763,
        50834223,
        50833805,
        50834120,
        50833448,
        50833978,
        50833120,
        50833622,
        50834088,
        50834260
      ],
      "score": 170,
      "time": 1796870375,
      "title": "Meta's Universal Brain Model: one encoder for five brain devices, 113k hours",
      "type": "story",
      "url": "https://github.com/facebookresearch/universal-brain"
    },
    {
      "by": "charlieok",
      "descendants": 364,
      "id": 50826306,
      "kids": [
        50832883,
        50830972,
        50827621,
        50827310,
        50833455,
        50831004,
        50829504,
        50827452,
        50827130,
        50830876,
        50827070,
        50831076,
        50829171,
        50830005,
        50829143,
        50828993,
        50832242,
        50826983,
        50828117,
        50827820,
        50826969,
        50833301,
        50827646,
        50834081,
        50827117,
        50828883,
        50829994,
        50833115,
        50828027,
        50833759,
        50829272,
        50828492,
        50827435,
        50828790,
        50829904,
        50826996,
        50829260,
        50827035,
        50829523,
        50827057,
        50829421,
        50831996,
        50830704,
        50829056,
        50827407
      ],
      "score": 931,
      "time": 1796840207,
      "title": "The internet needs new locks. Don't let NSA pick them",
      "type": "story",
      "url": "https://soghoian.net/blog/internet-needs-new-locks/"
    },
    {
      "by": "wondersky",
      "descendants": 27,
      "id": 50831882,
      "kids": [
        50832830,
        50832406,
        50834365,
        50834019,
        50832655,
        50833104,
        50832584,
        50833308,
        50832703
      ],
      "score": 128,
      "time": 1796865032,
      "title": "Fortinet confirms FortiManager auth bypass exploited in the wild (CVSS 9.6)",
      "type": "story",
      "url": "https://www.fortiguard.com/psirt/FG-IR-26-290"
    },
    {
      "by": "LaurensBER",
      "descendants": 12,
      "id": 50807851,
      "kids": [
        50833571,
        50807852,
        50833486,
        50834116,
        50834333,
        50833387,
        50833928,
        50834369,
        50834199,
        50833906
      ],
      "score": 72,
      "time": 1796735935,
      "title": "Surviving the RAMpocalypse: swap, zram and zswap on Linux",
      "type": "story",
      "url": "https://blog.bosscher.ch/posts/linux_memory_hierarchy/"
    },
    {
      "by": "Aryon111",
      "descendants": 6,
      "id": 50804005,
      "kids": [
        50834378,
        50834217,
        50833817,
        50834024,
        50834151,
        50833729,
        50834112
      ],
      "score": 43,
      "time": 1796701709,
      "title": "Toaster – turns whatever's playing into live Strudel code",
      "type": "story",
      "url": "https://toaster.locust.lol"
    },
    {
      "by": "akka47",
      "descendants": 166,
      "id": 50829167,
      "kids": [
        50830955,
        50829660,
        50829925,
        50830925,
        50829798,
        50829434,
        50830121,
        50832459,
        50834162,
        50829842,
        50829561,
        50829829,
        50833191,
        50832011,
        50829789,
        50830089,
        50829716,
        50830829,
        50832694,
        50832523,
        50830698,
        50829737,
        50831101,
        50831955,
        50834261,
        50830572,
        50830910,
        50830242,
        50832786,
        50832171,
        50829675,
        50832325,
        50833147,
        50830733,
        50832845,
        50832686,
        50830081,
        50829738,
        50831453,
        50831116,
        50830903,
        50830497,
        50830725,
        50833244,
        50833654,
        50829495,
        50830579,
        50830087
      ],
      "score": 342,
      "time": 1796851784,
      "title": "Olo – A whole desktop for Linux, in the spirit of BeOS",
      "type": "story",
      "url": "https://olo-desktop.com/"
    },
    {
      "by": "freakynit",
      "descendants": 87,
      "id": 50833479,
      "kids": [
        50834064,
        50833777,
        50833800,
        50834230,
        50833970,
        50834078,
        50834253,
        50834160,
        50833903,
        50834067,
        50833635,
        50834371,
        50833689,
        50834309,
        50834339,
        50834026,
        50833885,
        50833980,
        50834299,
        50834197,
        50833960,
        50833619,
        50833705,
        50833834,
        50833602,
        50833839,
        50833908,
        50834050
      ],
      "score": 163,
      "time": 1796876675,
      "title": "US draft law that could restrict publication of open weights AI models [pdf]",
      "type": "story",
      "url": "https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf"
    },
    {
      "by": "wondersky",
      "descendants": 63,
      "id": 50831338,
      "kids": [
        50831601,
        50832419,
        50831895,
        50832668,
        50831615,
        50832656,
        50831616,
        50831740,
        50832494
      ],
      "score": 143,
      "time": 1796861433,
      "title": "Cisco Secure Email Gateway: unauthenticated root RCE under active exploitation",
      "type": "story",
      "url": "https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW"
    },
    {
      "by": "aaronw122",
      "descendants": 3,
      "id": 50833907,
      "kids": [
        50834165,
        50834060,
        50834069
      ],
      "score": 10,
      "text": "an introduction to magical technology known as ultra-wideband(uwb).",
      "time": 1796880376,
      "title": "Show HN: Ultra-wideband pt. 1 – how it works",
      "type": "story",
      "url": "https://awill.co/uwb-pt1"
    },
    {
      "by": "testemailfordg2",
      "descendants": 73,
      "id": 50828804,
      "kids": [
        50834363,
        50833789,
        50828927,
        50831162,
        50833180,
        50832695,
        50832810,
        50832588,
        50832514,
        50831127,
        50831936,
        50833030,
        50831908,
        50832559,
        50831291,
        50832205,
        50832377,
        50834103,
        50828805
      ],
      "score": 180,
      "time": 1796850184,
      "title": ".NET Framework flaw lets unauthenticated attackers run code",
      "type": "story",
      "url": "https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce"
    },
    {
      "by": "goatley",
      "descendants": 173,
      "id": 50823377,
      "kids": [
        50824751,
        50825462,
        50824211,
        50824894,
        50824169,
        50825562,
        50827782,
        50824266,
        50825725,
        50824441,
        50824997,
        50827593,
        50827036,
        50827422,
        50828594,
        50824627,
        50824519,
        50832304,
        50824498,
        50824259,
        50823768,
        50824245,
        50824088,
        50827776,
        50826709,
        50824543,
        50824304,
        50823993,
        50833886,
        50826652,
        50824344,
        50826283,
        50824287,
        50831059,
        50824331,
        50824381,
        50824242,
        50830179,
        50824571,
        50824002,
        50827945,
        50825205,
        50824067,
        50833059,
        50833494,
        50833510,
        50823622,
        50828441,
        50827487,
        50831276,
        50824986,
        50825172,
        50824091,
        50824596
      ],
      "score": 527,
      "time": 1796828398,
      "title": "Theta – A foundation model trained on neural network weights directly",
      "type": "story",
      "url": "https://weightspacelabs.ai/theta/"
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
      "title": "Proofs for free",
      "url": "https://elm-lang.org/news/proofs-for-free",
      "score": 63,
      "comments": 22,
      "tags": [
        "programming"
      ],
      "id": "rdrc21"
    },
    {
      "title": "Neovim 0.13: Multicursor, Remote-SSH, vim.async",
      "url": "https://neovim.io/news/release-0.13/",
      "score": 41,
      "comments": 7,
      "tags": [
        "editors"
      ],
      "id": "caqnj4"
    },
    {
      "title": "What is your personal infosec setup?",
      "url": "",
      "score": 37,
      "comments": 56,
      "tags": [
        "ask",
        "security"
      ],
      "id": "l9iu1f"
    },
    {
      "title": "Lobsters NYC Meetup on the 11th of December",
      "url": "",
      "score": 16,
      "comments": 4,
      "tags": [
        "event"
      ],
      "id": "s51rmb"
    },
    {
      "title": "Building a home wifi router",
      "url": "https://www.youtube.com/watch?v=XJ351LOvpf0",
      "score": 14,
      "comments": 1,
      "tags": [
        "networking",
        "video"
      ],
      "id": "jp9nh6"
    },
    {
      "title": "Installing NetBSD 11.1 on a HP Jornada 680 in 2026",
      "url": "https://journal.bsd.cafe/2026/12/09/installing-netbsd-11-1-on-a-hp-jornada-680-in-2026/",
      "score": 23,
      "comments": 10,
      "tags": [
        "netbsd",
        "retrocomputing"
      ],
      "id": "vsm96n"
    },
    {
      "title": "Managing Ubuntu desktops",
      "url": "https://dataswamp.org/~solene/2026-12-09-bivouac-ubuntu-desktops-as-code.html",
      "score": 12,
      "comments": 8,
      "tags": [
        "linux"
      ],
      "id": "pwlb3c"
    },
    {
      "title": "Why UUIDs won't protect your secrets",
      "url": "https://alexsci.com/blog/uuids-and-idor/",
      "score": 8,
      "comments": 1,
      "tags": [
        "security"
      ],
      "id": "ficuzz"
    },
    {
      "title": "This Month in Redox - November 2026",
      "url": "https://www.redox-os.org/news/this-month-261130/",
      "score": 4,
      "comments": 1,
      "tags": [
        "osdev",
        "rust"
      ],
      "id": "ojdbod"
    },
    {
      "title": "Systems & Specs",
      "url": "https://people.csail.mit.edu/rachit/post/specs/",
      "score": 7,
      "comments": 0,
      "tags": [
        "formalmethods"
      ],
      "id": "fsmvdh"
    }
  ]
}
```

