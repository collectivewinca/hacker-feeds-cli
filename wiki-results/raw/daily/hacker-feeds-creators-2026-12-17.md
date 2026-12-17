# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-17 06:24:18 UTC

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
      "title": "What Happens When 1,000 People Show Up?",
      "description": "Hi friends! 👋   Episode 2 of the CodeNewbie Podcast is out 🎉 and this one answers a question I hear...",
      "url": "https://dev.to/codenewbie/what-happens-when-1000-people-show-up-1a5m",
      "tags": "codenewbie, webperf, podcast, beginners",
      "reactions": 29,
      "comments": 2,
      "reading_time": 5,
      "author": "lolocoding"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-3d91",
      "tags": "top7, discuss",
      "reactions": 90,
      "comments": 16,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Exploring Decision Models, Part 2: Testing Gemini Decision 2",
      "description": "Google's new Gemini Decision 2 is faster on small to medium tasks and unlocks new use cases that failed on Decision 1.",
      "url": "https://dev.to/googleai/exploring-decision-models-part-2-testing-gemini-decision-2-j47",
      "tags": "ai, googlecloud, gemini, agents",
      "reactions": 20,
      "comments": 2,
      "reading_time": 4,
      "author": "patrickjohnkelly"
    },
    {
      "title": "Join the OpenClaw Challenge: Round 2! $5,000 in Requesty Credits and an NVIDIA DGX Spark up for grabs!",
      "description": "We're excited to announce our newest challenge with OpenClaw!  Running through December 23, the...",
      "url": "https://dev.to/devteam/join-the-openclaw-challenge-round-2-5000-in-requesty-credits-and-an-nvidia-dgx-spark-up-for-4o2c",
      "tags": "devchallenge, openclawchallenge, ai, openclaw",
      "reactions": 70,
      "comments": 1,
      "reading_time": 7,
      "author": "heyitsjem"
    },
    {
      "title": "Twenty Runs per Case: Evaluating the Agents of an ADK Research Loop With adk eval",
      "description": "Evalsets for the researcher, judge and content builder of Google's multi-agent codelab, run 20 times per case on google-adk 2.16.1, with every count computed in code and a 95% range on every pass rate.",
      "url": "https://dev.to/gde/twenty-runs-per-case-evaluating-the-agents-of-an-adk-research-loop-with-adk-eval-5eid",
      "tags": "adk, gemini, python, ai",
      "reactions": 19,
      "comments": 11,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Welcome Thread - v406",
      "description": "Leave a comment below to introduce yourself! You can talk about what brought you here, what you're...",
      "url": "https://dev.to/devteam/welcome-thread-v406-4a3b",
      "tags": "welcome",
      "reactions": 32,
      "comments": 45,
      "reading_time": 1,
      "author": "sloan"
    },
    {
      "title": "No Flights Found, or Did One Search Source Never Answer?",
      "description": "Two flight searches produced the same empty array. In one, both catalogs had answered and found...",
      "url": "https://dev.to/gde/no-flights-found-or-did-one-search-source-never-answer-3ne2",
      "tags": "testing, ai, typescript, webdev",
      "reactions": 24,
      "comments": 8,
      "reading_time": 3,
      "author": "raju_dandigam"
    },
    {
      "title": "Co-Researching Chemo Neuropathy for My Family with Gemini and Antigravity",
      "description": "Using AI swarms and physics simulation to find practical chemo-care choices    Before my family...",
      "url": "https://dev.to/gde/co-researching-chemo-neuropathy-for-my-family-with-gemini-and-antigravity-24o6",
      "tags": "ai, gemini, antigravity, science",
      "reactions": 16,
      "comments": 6,
      "reading_time": 78,
      "author": "tanaike"
    },
    {
      "title": "A multicloud control tower for AI agents: Backstage, AGNTCY and auto-discovery",
      "description": "AI agents appear in many places at once. We find them from the root of each cloud, publish them to a federated AGNTCY directory, and govern them from Backstage with Git as the desired state: four planes, one control tower, across Google Cloud and Azure.",
      "url": "https://dev.to/gde/a-multicloud-control-tower-for-ai-agents-backstage-agntcy-and-auto-discovery-12dn",
      "tags": "googlecloud, azure, ai, architecture",
      "reactions": 16,
      "comments": 1,
      "reading_time": 15,
      "author": "migas_moreno"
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
      "author": "mksglu",
      "repo": "context-mode",
      "avatar": "https://github.com/mksglu.png",
      "repo_link": "https://github.com/mksglu/context-mode",
      "desc": "Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2761,
      "added_stars": 6499,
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
      "forks": 12582,
      "added_stars": 7014,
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
      "author": "openai",
      "repo": "plugins",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/plugins",
      "desc": "OpenAI Plugins",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1282,
      "added_stars": 907,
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
      "author": "tt-a1i",
      "repo": "archify",
      "avatar": "https://github.com/tt-a1i.png",
      "repo_link": "https://github.com/tt-a1i/archify",
      "desc": "Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 7626,
      "added_stars": 4780,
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
      "forks": 6066,
      "added_stars": 4808,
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
          "username": "Dante-dan",
          "href": "https://github.com/Dante-dan",
          "avatar": "https://avatars.githubusercontent.com/u/19773791"
        },
        {
          "username": "tunnabri-ops",
          "href": "https://github.com/tunnabri-ops",
          "avatar": "https://avatars.githubusercontent.com/u/244954025"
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
      "forks": 3796,
      "added_stars": 664,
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
      "forks": 38742,
      "added_stars": 149,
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
      "author": "jackwener",
      "repo": "OpenCLI",
      "avatar": "https://github.com/jackwener.png",
      "repo_link": "https://github.com/jackwener/OpenCLI",
      "desc": "Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3258,
      "added_stars": 567,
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
      "author": "projectdiscovery",
      "repo": "nuclei-templates",
      "avatar": "https://github.com/projectdiscovery.png",
      "repo_link": "https://github.com/projectdiscovery/nuclei-templates",
      "desc": "Community curated list of templates for the nuclei engine to find security vulnerabilities.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3852,
      "added_stars": 78,
      "builtBy": [
        {
          "username": "actions-user",
          "href": "https://github.com/actions-user",
          "avatar": "https://avatars.githubusercontent.com/u/65916846"
        },
        {
          "username": "DhiyaneshGeek",
          "href": "https://github.com/DhiyaneshGeek",
          "avatar": "https://avatars.githubusercontent.com/u/24750220"
        },
        {
          "username": "princechaddha",
          "href": "https://github.com/princechaddha",
          "avatar": "https://avatars.githubusercontent.com/u/16654365"
        },
        {
          "username": "ritikchaddha",
          "href": "https://github.com/ritikchaddha",
          "avatar": "https://avatars.githubusercontent.com/u/44563978"
        },
        {
          "username": "ehsandeep",
          "href": "https://github.com/ehsandeep",
          "avatar": "https://avatars.githubusercontent.com/u/8293321"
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
      "forks": 584,
      "added_stars": 556,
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
      "author": "citrolabs",
      "repo": "ego-lite",
      "avatar": "https://github.com/citrolabs.png",
      "repo_link": "https://github.com/citrolabs/ego-lite",
      "desc": "The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1592,
      "added_stars": 1256,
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
      "title": "Will MCP Apps Kill the Web? Let's Find Out (Live Demo🚀)",
      "description": "Will nobody use browsers anymore, with pieces of websites popping up inside our conversations with...",
      "url": "https://dev.to/sylwia-lask/will-mcp-apps-kill-the-web-lets-find-out-live-demo-1dp2",
      "tags": "ai, mcp, agents, webdev",
      "reactions": 97,
      "comments": 70,
      "reading_time": 9,
      "author": "sylwia-lask"
    },
    {
      "title": "I Tested 40 Prompt Injection Attacks on My AWS AI SRE. 12 Worked. Then I Fixed It.",
      "description": "The Well-Architected review skill found one hole in my read-only AI SRE on AWS. I attacked it live, fixed it and measured the result: steered root causes went from 12/40 to 0/40, with no latency cost.",
      "url": "https://dev.to/aws-builders/i-tested-40-prompt-injection-attacks-on-my-aws-ai-sre-12-worked-then-i-fixed-it-1ojl",
      "tags": "aws, security, ai, devops",
      "reactions": 48,
      "comments": 58,
      "reading_time": 5,
      "author": "sarvar_04"
    },
    {
      "title": "I Trapped an AI Agent in a Dungeon. Every Decision Costs Tokens. 🏰",
      "description": "A pixel-art dungeon, an autonomous AI agent, and a 30,000-token budget. How Sentry helped me uncover a hidden memory problem, reduce token usage by 31.6%, and discover an unexpected prompt-caching tradeoff.",
      "url": "https://dev.to/holasoymalva/i-trapped-an-ai-agent-in-a-dungeon-every-decision-costs-tokens-18h7",
      "tags": "devchallenge, sentrychallenge, ai, opensource",
      "reactions": 16,
      "comments": 6,
      "reading_time": 12,
      "author": "holasoymalva"
    },
    {
      "title": "The Third Cup: Less Is More",
      "description": "When Every Fix Adds Another Rule, Perhaps It's Time to Let Something Go.     Lena arrived earlier...",
      "url": "https://dev.to/thethirdcup/the-third-cup-less-is-more-2005",
      "tags": "discuss, ai, programming, writing",
      "reactions": 28,
      "comments": 4,
      "reading_time": 11,
      "author": "xulingfeng"
    },
    {
      "title": "Exploring Decision Models, Part 2: Testing Gemini Decision 2",
      "description": "Google's new Gemini Decision 2 is faster on small to medium tasks and unlocks new use cases that failed on Decision 1.",
      "url": "https://dev.to/googleai/exploring-decision-models-part-2-testing-gemini-decision-2-j47",
      "tags": "ai, googlecloud, gemini, agents",
      "reactions": 20,
      "comments": 2,
      "reading_time": 4,
      "author": "patrickjohnkelly"
    },
    {
      "title": "Join the OpenClaw Challenge: Round 2! $5,000 in Requesty Credits and an NVIDIA DGX Spark up for grabs!",
      "description": "We're excited to announce our newest challenge with OpenClaw!  Running through December 23, the...",
      "url": "https://dev.to/devteam/join-the-openclaw-challenge-round-2-5000-in-requesty-credits-and-an-nvidia-dgx-spark-up-for-4o2c",
      "tags": "devchallenge, openclawchallenge, ai, openclaw",
      "reactions": 70,
      "comments": 1,
      "reading_time": 7,
      "author": "heyitsjem"
    },
    {
      "title": "How to Make ANY Free Chatbot Work With Your Multi-File Codebase",
      "description": "Every developer using free-tier chatbots runs into the same problem. You open ChatGPT, Claude, or...",
      "url": "https://dev.to/reptclip/how-to-make-any-free-chatbot-work-with-your-multi-file-codebase-1h5n",
      "tags": "ai, productivity, programming, tutorial",
      "reactions": 36,
      "comments": 6,
      "reading_time": 2,
      "author": "effessdev"
    },
    {
      "title": "Twenty Runs per Case: Evaluating the Agents of an ADK Research Loop With adk eval",
      "description": "Evalsets for the researcher, judge and content builder of Google's multi-agent codelab, run 20 times per case on google-adk 2.16.1, with every count computed in code and a 95% range on every pass rate.",
      "url": "https://dev.to/gde/twenty-runs-per-case-evaluating-the-agents-of-an-adk-research-loop-with-adk-eval-5eid",
      "tags": "adk, gemini, python, ai",
      "reactions": 19,
      "comments": 11,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Nobody Orders the Documentation ☕",
      "description": "First time in here. I have been reading from the window for a few weeks, and today I finally came in...",
      "url": "https://dev.to/thethirdcup/nobody-orders-the-documentation-1m1o",
      "tags": "discuss, ai, devops, documentation",
      "reactions": 49,
      "comments": 12,
      "reading_time": 4,
      "author": "ndcodes"
    },
    {
      "title": "Our AI Classifier Caught Every Malicious Operator. It Also Caught Every Honest One",
      "description": "For most of the project, the numbers made us happy. Our classifier could look at what an AI agent did...",
      "url": "https://dev.to/ayush_singh321/our-ai-classifier-caught-every-malicious-operator-it-also-caught-every-honest-one-41m0",
      "tags": "ai, security, discuss, agents",
      "reactions": 46,
      "comments": 116,
      "reading_time": 6,
      "author": "ayush_singh321"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "slopinthebag",
      "descendants": 422,
      "id": 50927980,
      "kids": [
        50929229,
        50929681,
        50929103,
        50929598,
        50928831,
        50928892,
        50929088,
        50928578,
        50928187,
        50929328,
        50929914,
        50928165,
        50930497,
        50931013,
        50930194,
        50929194,
        50928973,
        50929949,
        50930451,
        50929881,
        50928163,
        50929540,
        50929039,
        50930638,
        50929874,
        50930699,
        50929140,
        50930462,
        50930062,
        50929926,
        50929725,
        50929837,
        50928026,
        50929618,
        50930498,
        50930111,
        50928918,
        50930812,
        50930468,
        50930029,
        50930803,
        50928773,
        50929127,
        50930788,
        50931243,
        50931060,
        50929566,
        50931242,
        50929007,
        50929799,
        50929884,
        50930491,
        50930535,
        50929982,
        50930144,
        50928566,
        50928650,
        50929141,
        50929461,
        50930633,
        50928893,
        50931134,
        50930830,
        50929581,
        50928924,
        50929916,
        50930721,
        50931084,
        50930687,
        50930906,
        50928115,
        50929059,
        50929785,
        50928912,
        50929958,
        50929239,
        50930912,
        50930715,
        50929285,
        50929332,
        50928798,
        50930148,
        50928750,
        50928934,
        50928774
      ],
      "score": 1045,
      "text": "According to the Canadian Civil Liberties Association, the bill lets the government order any digital service–your messaging apps, smart home devices, your laptop or your phone–to build surveillance tools into their products without judicial authorization, and companies could be forced to track every single person’s location, who they interacted with, and what apps they use, and keep it all for up to 6 months. No judicial authorization is required, and these obligations can be imposed in secret.<p>This comes on the same day the government advises citizens to keep cash and supplies on hand in case AI-driven cyberattacks infiltrate and take out critical businesses and infrastructure. As a response, Canadian VPN provider Windscribe announced they are not complying and pulling out of Canada.<p>The bill was opposed by all opposing parties in Canada’s legislature.<p><a href=\"https:&#x2F;&#x2F;ccla.org&#x2F;take-action&#x2F;civil-liberties-alerts&#x2F;bill-c-22-lawful-access-threatens-your-privacy-and-security&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;ccla.org&#x2F;take-action&#x2F;civil-liberties-alerts&#x2F;bill-c-2...</a><p><a href=\"https:&#x2F;&#x2F;windscribe.com&#x2F;blog&#x2F;windscribe-is-leaving-canada&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;windscribe.com&#x2F;blog&#x2F;windscribe-is-leaving-canada&#x2F;</a>",
      "time": 1797464686,
      "title": "Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving",
      "type": "story"
    },
    {
      "by": "jarboot",
      "descendants": 683,
      "id": 50924202,
      "kids": [
        50924751,
        50926728,
        50925357,
        50927239,
        50927425,
        50924530,
        50927619,
        50924886,
        50931439,
        50924648,
        50931284,
        50924241,
        50924585,
        50925212,
        50926755,
        50928671,
        50925335,
        50925076,
        50924786,
        50924907,
        50926845,
        50925927,
        50924708,
        50924877,
        50926004,
        50924651,
        50924826,
        50924793,
        50925962,
        50926672,
        50925550,
        50927178,
        50928846,
        50925508,
        50925574,
        50928125,
        50930527,
        50929521,
        50925960,
        50925312,
        50928197,
        50925030,
        50924680,
        50925482,
        50929846,
        50930372,
        50926726,
        50929608,
        50931459,
        50927633,
        50929154,
        50924754,
        50925881,
        50925018,
        50929753,
        50924777,
        50929671,
        50926660,
        50925240,
        50926503,
        50925669,
        50925271,
        50928381,
        50925274,
        50926338,
        50924734,
        50924688,
        50928003,
        50925077,
        50924810,
        50927078,
        50927774,
        50929857,
        50929899,
        50929454,
        50925307,
        50925148,
        50925359,
        50925523,
        50924681,
        50929153,
        50926494,
        50929959,
        50924711,
        50927527,
        50926202,
        50927289,
        50926601,
        50926776,
        50925235,
        50924744,
        50927827,
        50928529,
        50925601,
        50927340,
        50924789,
        50925492,
        50926069,
        50931465,
        50931348,
        50928134,
        50925197,
        50924841,
        50925070,
        50925242,
        50925978,
        50924704,
        50925100,
        50925910,
        50925075,
        50926046,
        50926685,
        50925582,
        50927278,
        50927384,
        50930964,
        50929243,
        50927932,
        50927973,
        50927677,
        50927842,
        50925232,
        50924732,
        50926185,
        50925899,
        50927228,
        50926598,
        50927895,
        50925922,
        50925920,
        50929661,
        50925759,
        50925594,
        50928069,
        50925324,
        50927149,
        50927079,
        50926270,
        50928053,
        50927398,
        50925348,
        50925308,
        50925772,
        50925807,
        50924893,
        50927495,
        50924845,
        50928793,
        50926808,
        50926862,
        50925181,
        50924775,
        50928959,
        50927542,
        50928910,
        50925578,
        50927476,
        50926920,
        50926696,
        50927804,
        50926120,
        50925705,
        50925226,
        50924962,
        50925246,
        50926534,
        50925961,
        50925277,
        50926275,
        50924863,
        50928323,
        50927310,
        50927675,
        50925615,
        50924203,
        50927380,
        50928611,
        50924766,
        50926005,
        50925939,
        50927906,
        50925267,
        50924707,
        50925453,
        50925173,
        50924935,
        50925361,
        50924950,
        50925345,
        50924512
      ],
      "score": 2786,
      "time": 1797447520,
      "title": "The end of Anna's Archive",
      "type": "story",
      "url": "https://annas-archive.gl/"
    },
    {
      "by": "sega_sai",
      "descendants": 86,
      "id": 50930674,
      "kids": [
        50931458,
        50931507,
        50931527,
        50931229,
        50931473,
        50931125,
        50931143,
        50931094,
        50931205,
        50931364,
        50931478,
        50931309,
        50931181,
        50931575,
        50931258,
        50931263,
        50931549,
        50931396,
        50931166,
        50931470,
        50931444,
        50931521,
        50931103,
        50931306,
        50931165,
        50931107
      ],
      "score": 132,
      "time": 1797481249,
      "title": "Condemn Alpöge and Anthropic's anti-scientific behavior",
      "type": "story",
      "url": "https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/"
    },
    {
      "by": "todsacerdoti",
      "descendants": 269,
      "id": 50925154,
      "kids": [
        50931562,
        50927381,
        50925819,
        50931539,
        50930819,
        50926673,
        50927630,
        50925917,
        50926777,
        50930611,
        50927039,
        50927488,
        50930967,
        50927509,
        50926981,
        50926531,
        50926751,
        50927312,
        50928318,
        50928198,
        50926789,
        50926973,
        50931580,
        50925924,
        50930879,
        50927477,
        50930867,
        50927905,
        50926646,
        50925736,
        50926840,
        50927404,
        50930920,
        50926546,
        50928490,
        50927002,
        50929396,
        50927594,
        50925497,
        50929638,
        50926200,
        50927040,
        50925911,
        50925901
      ],
      "score": 951,
      "time": 1797451105,
      "title": "Own Your Phone",
      "type": "story",
      "url": "https://www.ownyourphone.org/"
    },
    {
      "by": "MarcScott",
      "descendants": 100,
      "id": 50928210,
      "kids": [
        50929675,
        50929415,
        50930261,
        50931583,
        50929054,
        50929743,
        50930145,
        50928974,
        50930291,
        50930425,
        50930206,
        50931419,
        50930157,
        50929147,
        50929653,
        50929489,
        50931100,
        50929481,
        50930005,
        50930397,
        50930044,
        50930220,
        50928923
      ],
      "score": 285,
      "text": "<a href=\"https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap\" rel=\"nofollow\">https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap</a>",
      "time": 1797465872,
      "title": "Linux privilege escalation on every kernel from v4.20",
      "type": "story",
      "url": "https://seclists.org/oss-sec/2026/q4/1214"
    },
    {
      "by": "sdko",
      "descendants": 37,
      "id": 50926931,
      "kids": [
        50931317,
        50931505,
        50929709,
        50930016,
        50930257,
        50931387,
        50929983,
        50927691,
        50927492,
        50930343
      ],
      "score": 279,
      "time": 1797458748,
      "title": "Windscribe Is Leaving Canada",
      "type": "story",
      "url": "https://windscribe.com/blog/windscribe-is-leaving-canada/"
    },
    {
      "by": "kev009",
      "descendants": 1,
      "id": 50900902,
      "kids": [
        50931535
      ],
      "score": 22,
      "time": 1797308448,
      "title": "FreeBSD 15.2 Release",
      "type": "story",
      "url": "https://www.freebsd.org/releases/15.2R/relnotes/"
    },
    {
      "by": "wondersky",
      "descendants": 17,
      "id": 50928992,
      "kids": [
        50929906,
        50929561,
        50929825,
        50930197,
        50930503,
        50929603,
        50930496,
        50929861,
        50929654,
        50929503,
        50929647
      ],
      "score": 121,
      "time": 1797469928,
      "title": "PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'",
      "type": "story",
      "url": "https://www.pgbouncer.org/changelog.html#pgbouncer-126x"
    },
    {
      "by": "MrFinch",
      "descendants": 117,
      "id": 50924548,
      "kids": [
        50926242,
        50926880,
        50926284,
        50926775,
        50925585,
        50928493,
        50925723,
        50930622,
        50928179,
        50929574,
        50927536,
        50926827,
        50925337,
        50925198,
        50929050,
        50929972,
        50929974,
        50925664,
        50930513,
        50925788,
        50925533,
        50925633,
        50926619
      ],
      "score": 405,
      "time": 1797448780,
      "title": "Tapping Don't Allow did not stop an app from accessing camera in iOS",
      "type": "story",
      "url": "https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/"
    },
    {
      "by": "pmandelstein",
      "descendants": 49,
      "id": 50927560,
      "kids": [
        50931605,
        50928824,
        50931567,
        50930663,
        50931531,
        50931410,
        50928133,
        50930207,
        50929080,
        50930158,
        50928430,
        50929737,
        50930057,
        50928470,
        50928514,
        50928640,
        50929087,
        50927936,
        50929300,
        50929629,
        50927931,
        50928914,
        50930049,
        50929475,
        50928864,
        50929541,
        50929086,
        50928670,
        50929529,
        50928916,
        50930178,
        50927561,
        50930214,
        50930528,
        50928533,
        50930004,
        50930558,
        50928709
      ],
      "score": 228,
      "text": "Hi HN. I&#x27;m 80. Over a long life I&#x27;ve been a tailor, co-founded The Farm community in Tennessee and The Book Publishing Company, and spent six decades practicing Zen in Suzuki Roshi&#x27;s lineage. I&#x27;m not a programmer. I built this over a few months on my iPad, by talking it through with Claude.<p>The idea is simple: bring a real question, choose up to ten voices from 79 (the Buddha, Jesus, Marcus Aurelius, Hannah Arendt, Freud, Mary Oliver, a hospice nurse, your grandmother…) or add your own favorite, and they answer together, nodding to or gently differing with each other. You can ask a follow-up, have one voice &quot;tell me more,&quot; or sum up the table: where the voices agree, where they differ, and one thing to carry with you.<p>The replies are imagined by AI from each person&#x27;s real teachings and way of speaking. They&#x27;re not quotes, and the site says so. I think of it as an invitation to go and read the real words.<p>Under the hood it&#x27;s one HTML page on GitHub Pages, with a small Cloudflare Worker that calls Claude. There are no accounts, no ads and nothing stored. It&#x27;s free; I cover the AI costs as a gift.<p>The few people I&#x27;ve shown it to have found it fun, and sometimes moving. I&#x27;d love to hear what you&#x27;d ask it, who&#x27;s missing from the table, and where it falls short.",
      "time": 1797462145,
      "title": "Show HN: I'm 80 and built a wisdom playground with AI",
      "type": "story",
      "url": "https://wisdomtable.ai/"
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
      "by": "slopinthebag",
      "descendants": 422,
      "id": 50927980,
      "kids": [
        50929229,
        50929681,
        50929103,
        50929598,
        50928831,
        50928892,
        50929088,
        50928578,
        50928187,
        50929328,
        50929914,
        50928165,
        50930497,
        50931013,
        50930194,
        50929194,
        50928973,
        50929949,
        50930451,
        50929881,
        50928163,
        50929540,
        50929039,
        50930638,
        50929874,
        50930699,
        50929140,
        50930462,
        50930062,
        50929926,
        50929725,
        50929837,
        50928026,
        50929618,
        50930498,
        50930111,
        50928918,
        50930812,
        50930468,
        50930029,
        50930803,
        50928773,
        50929127,
        50930788,
        50931243,
        50931060,
        50929566,
        50931242,
        50929007,
        50929799,
        50929884,
        50930491,
        50930535,
        50929982,
        50930144,
        50928566,
        50928650,
        50929141,
        50929461,
        50930633,
        50928893,
        50931134,
        50930830,
        50929581,
        50928924,
        50929916,
        50930721,
        50931084,
        50930687,
        50930906,
        50928115,
        50929059,
        50929785,
        50928912,
        50929958,
        50929239,
        50930912,
        50930715,
        50929285,
        50929332,
        50928798,
        50930148,
        50928750,
        50928934,
        50928774
      ],
      "score": 1045,
      "text": "According to the Canadian Civil Liberties Association, the bill lets the government order any digital service–your messaging apps, smart home devices, your laptop or your phone–to build surveillance tools into their products without judicial authorization, and companies could be forced to track every single person’s location, who they interacted with, and what apps they use, and keep it all for up to 6 months. No judicial authorization is required, and these obligations can be imposed in secret.<p>This comes on the same day the government advises citizens to keep cash and supplies on hand in case AI-driven cyberattacks infiltrate and take out critical businesses and infrastructure. As a response, Canadian VPN provider Windscribe announced they are not complying and pulling out of Canada.<p>The bill was opposed by all opposing parties in Canada’s legislature.<p><a href=\"https:&#x2F;&#x2F;ccla.org&#x2F;take-action&#x2F;civil-liberties-alerts&#x2F;bill-c-22-lawful-access-threatens-your-privacy-and-security&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;ccla.org&#x2F;take-action&#x2F;civil-liberties-alerts&#x2F;bill-c-2...</a><p><a href=\"https:&#x2F;&#x2F;windscribe.com&#x2F;blog&#x2F;windscribe-is-leaving-canada&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;windscribe.com&#x2F;blog&#x2F;windscribe-is-leaving-canada&#x2F;</a>",
      "time": 1797464686,
      "title": "Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving",
      "type": "story"
    },
    {
      "by": "jarboot",
      "descendants": 683,
      "id": 50924202,
      "kids": [
        50924751,
        50926728,
        50925357,
        50927239,
        50927425,
        50924530,
        50927619,
        50924886,
        50931439,
        50924648,
        50931284,
        50924241,
        50924585,
        50925212,
        50926755,
        50928671,
        50925335,
        50925076,
        50924786,
        50924907,
        50926845,
        50925927,
        50924708,
        50924877,
        50926004,
        50924651,
        50924826,
        50924793,
        50925962,
        50926672,
        50925550,
        50927178,
        50928846,
        50925508,
        50925574,
        50928125,
        50930527,
        50929521,
        50925960,
        50925312,
        50928197,
        50925030,
        50924680,
        50925482,
        50929846,
        50930372,
        50926726,
        50929608,
        50931459,
        50927633,
        50929154,
        50924754,
        50925881,
        50925018,
        50929753,
        50924777,
        50929671,
        50926660,
        50925240,
        50926503,
        50925669,
        50925271,
        50928381,
        50925274,
        50926338,
        50924734,
        50924688,
        50928003,
        50925077,
        50924810,
        50927078,
        50927774,
        50929857,
        50929899,
        50929454,
        50925307,
        50925148,
        50925359,
        50925523,
        50924681,
        50929153,
        50926494,
        50929959,
        50924711,
        50927527,
        50926202,
        50927289,
        50926601,
        50926776,
        50925235,
        50924744,
        50927827,
        50928529,
        50925601,
        50927340,
        50924789,
        50925492,
        50926069,
        50931465,
        50931348,
        50928134,
        50925197,
        50924841,
        50925070,
        50925242,
        50925978,
        50924704,
        50925100,
        50925910,
        50925075,
        50926046,
        50926685,
        50925582,
        50927278,
        50927384,
        50930964,
        50929243,
        50927932,
        50927973,
        50927677,
        50927842,
        50925232,
        50924732,
        50926185,
        50925899,
        50927228,
        50926598,
        50927895,
        50925922,
        50925920,
        50929661,
        50925759,
        50925594,
        50928069,
        50925324,
        50927149,
        50927079,
        50926270,
        50928053,
        50927398,
        50925348,
        50925308,
        50925772,
        50925807,
        50924893,
        50927495,
        50924845,
        50928793,
        50926808,
        50926862,
        50925181,
        50924775,
        50928959,
        50927542,
        50928910,
        50925578,
        50927476,
        50926920,
        50926696,
        50927804,
        50926120,
        50925705,
        50925226,
        50924962,
        50925246,
        50926534,
        50925961,
        50925277,
        50926275,
        50924863,
        50928323,
        50927310,
        50927675,
        50925615,
        50924203,
        50927380,
        50928611,
        50924766,
        50926005,
        50925939,
        50927906,
        50925267,
        50924707,
        50925453,
        50925173,
        50924935,
        50925361,
        50924950,
        50925345,
        50924512
      ],
      "score": 2786,
      "time": 1797447520,
      "title": "The end of Anna's Archive",
      "type": "story",
      "url": "https://annas-archive.gl/"
    },
    {
      "by": "sega_sai",
      "descendants": 86,
      "id": 50930674,
      "kids": [
        50931458,
        50931507,
        50931527,
        50931229,
        50931473,
        50931125,
        50931143,
        50931094,
        50931205,
        50931364,
        50931478,
        50931309,
        50931181,
        50931575,
        50931258,
        50931263,
        50931549,
        50931396,
        50931166,
        50931470,
        50931444,
        50931521,
        50931103,
        50931306,
        50931165,
        50931107
      ],
      "score": 132,
      "time": 1797481249,
      "title": "Condemn Alpöge and Anthropic's anti-scientific behavior",
      "type": "story",
      "url": "https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/"
    },
    {
      "by": "todsacerdoti",
      "descendants": 269,
      "id": 50925154,
      "kids": [
        50931562,
        50927381,
        50925819,
        50931539,
        50930819,
        50926673,
        50927630,
        50925917,
        50926777,
        50930611,
        50927039,
        50927488,
        50930967,
        50927509,
        50926981,
        50926531,
        50926751,
        50927312,
        50928318,
        50928198,
        50926789,
        50926973,
        50931580,
        50925924,
        50930879,
        50927477,
        50930867,
        50927905,
        50926646,
        50925736,
        50926840,
        50927404,
        50930920,
        50926546,
        50928490,
        50927002,
        50929396,
        50927594,
        50925497,
        50929638,
        50926200,
        50927040,
        50925911,
        50925901
      ],
      "score": 951,
      "time": 1797451105,
      "title": "Own Your Phone",
      "type": "story",
      "url": "https://www.ownyourphone.org/"
    },
    {
      "by": "MarcScott",
      "descendants": 100,
      "id": 50928210,
      "kids": [
        50929675,
        50929415,
        50930261,
        50931583,
        50929054,
        50929743,
        50930145,
        50928974,
        50930291,
        50930425,
        50930206,
        50931419,
        50930157,
        50929147,
        50929653,
        50929489,
        50931100,
        50929481,
        50930005,
        50930397,
        50930044,
        50930220,
        50928923
      ],
      "score": 285,
      "text": "<a href=\"https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap\" rel=\"nofollow\">https:&#x2F;&#x2F;agus.red&#x2F;DirtyWrap</a>",
      "time": 1797465872,
      "title": "Linux privilege escalation on every kernel from v4.20",
      "type": "story",
      "url": "https://seclists.org/oss-sec/2026/q4/1214"
    },
    {
      "by": "sdko",
      "descendants": 37,
      "id": 50926931,
      "kids": [
        50931317,
        50931505,
        50929709,
        50930016,
        50930257,
        50931387,
        50929983,
        50927691,
        50927492,
        50930343
      ],
      "score": 279,
      "time": 1797458748,
      "title": "Windscribe Is Leaving Canada",
      "type": "story",
      "url": "https://windscribe.com/blog/windscribe-is-leaving-canada/"
    },
    {
      "by": "kev009",
      "descendants": 1,
      "id": 50900902,
      "kids": [
        50931535
      ],
      "score": 22,
      "time": 1797308448,
      "title": "FreeBSD 15.2 Release",
      "type": "story",
      "url": "https://www.freebsd.org/releases/15.2R/relnotes/"
    },
    {
      "by": "wondersky",
      "descendants": 17,
      "id": 50928992,
      "kids": [
        50929906,
        50929561,
        50929825,
        50930197,
        50930503,
        50929603,
        50930496,
        50929861,
        50929654,
        50929503,
        50929647
      ],
      "score": 121,
      "time": 1797469928,
      "title": "PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'",
      "type": "story",
      "url": "https://www.pgbouncer.org/changelog.html#pgbouncer-126x"
    },
    {
      "by": "MrFinch",
      "descendants": 117,
      "id": 50924548,
      "kids": [
        50926242,
        50926880,
        50926284,
        50926775,
        50925585,
        50928493,
        50925723,
        50930622,
        50928179,
        50929574,
        50927536,
        50926827,
        50925337,
        50925198,
        50929050,
        50929972,
        50929974,
        50925664,
        50930513,
        50925788,
        50925533,
        50925633,
        50926619
      ],
      "score": 405,
      "time": 1797448780,
      "title": "Tapping Don't Allow did not stop an app from accessing camera in iOS",
      "type": "story",
      "url": "https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/"
    },
    {
      "by": "pmandelstein",
      "descendants": 49,
      "id": 50927560,
      "kids": [
        50931605,
        50928824,
        50931567,
        50930663,
        50931531,
        50931410,
        50928133,
        50930207,
        50929080,
        50930158,
        50928430,
        50929737,
        50930057,
        50928470,
        50928514,
        50928640,
        50929087,
        50927936,
        50929300,
        50929629,
        50927931,
        50928914,
        50930049,
        50929475,
        50928864,
        50929541,
        50929086,
        50928670,
        50929529,
        50928916,
        50930178,
        50927561,
        50930214,
        50930528,
        50928533,
        50930004,
        50930558,
        50928709
      ],
      "score": 228,
      "text": "Hi HN. I&#x27;m 80. Over a long life I&#x27;ve been a tailor, co-founded The Farm community in Tennessee and The Book Publishing Company, and spent six decades practicing Zen in Suzuki Roshi&#x27;s lineage. I&#x27;m not a programmer. I built this over a few months on my iPad, by talking it through with Claude.<p>The idea is simple: bring a real question, choose up to ten voices from 79 (the Buddha, Jesus, Marcus Aurelius, Hannah Arendt, Freud, Mary Oliver, a hospice nurse, your grandmother…) or add your own favorite, and they answer together, nodding to or gently differing with each other. You can ask a follow-up, have one voice &quot;tell me more,&quot; or sum up the table: where the voices agree, where they differ, and one thing to carry with you.<p>The replies are imagined by AI from each person&#x27;s real teachings and way of speaking. They&#x27;re not quotes, and the site says so. I think of it as an invitation to go and read the real words.<p>Under the hood it&#x27;s one HTML page on GitHub Pages, with a small Cloudflare Worker that calls Claude. There are no accounts, no ads and nothing stored. It&#x27;s free; I cover the AI costs as a gift.<p>The few people I&#x27;ve shown it to have found it fun, and sometimes moving. I&#x27;d love to hear what you&#x27;d ask it, who&#x27;s missing from the table, and where it falls short.",
      "time": 1797462145,
      "title": "Show HN: I'm 80 and built a wisdom playground with AI",
      "type": "story",
      "url": "https://wisdomtable.ai/"
    },
    {
      "by": "acossta",
      "descendants": 110,
      "id": 50925298,
      "kids": [
        50926363,
        50927897,
        50925889,
        50925589,
        50927407,
        50926173,
        50926285,
        50928409,
        50926171,
        50926132,
        50926264,
        50925930,
        50925888,
        50926049,
        50928739,
        50927769,
        50925900,
        50930166,
        50926016,
        50928609,
        50926044,
        50931120,
        50926883,
        50927212,
        50926062,
        50926648,
        50929763,
        50926487,
        50928178,
        50925938,
        50925674,
        50927785,
        50930577,
        50930604
      ],
      "score": 281,
      "time": 1797451645,
      "title": "Gemini Live 1 and Gemini Live Duplex 1",
      "type": "story",
      "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/"
    },
    {
      "by": "wondersky",
      "descendants": 85,
      "id": 50923985,
      "kids": [
        50926441,
        50926842,
        50926379,
        50925887,
        50925350,
        50924689,
        50926454,
        50924952,
        50928981,
        50927043,
        50928680,
        50926513,
        50927169,
        50927735,
        50928904,
        50931515,
        50925180,
        50928728,
        50928799,
        50928348,
        50924931,
        50927185,
        50926626,
        50931259,
        50929545,
        50925001,
        50927191,
        50927755,
        50925017
      ],
      "score": 324,
      "time": 1797446747,
      "title": "Redis confirms breach: 8.4 MB of backups from 26 customer databases taken",
      "type": "story",
      "url": "https://redis.io/blog/security-incident-redis-development-systems-122026/"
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
      "title": "Internet Friends",
      "url": "https://xkcd.com/3338/",
      "score": 274,
      "comments": 53,
      "tags": [
        "culture"
      ],
      "id": "zxir67"
    },
    {
      "title": "Feed readers have design issues",
      "url": "https://dynomight.net/feed-readers/",
      "score": 27,
      "comments": 14,
      "tags": [
        "design"
      ],
      "id": "0tev1o"
    },
    {
      "title": "Some final thoughts for the students in my grad PL class",
      "url": "https://decomposition.al/blog/2026/12/15/some-final-thoughts-for-the-students-in-my-grad-pl-class/",
      "score": 73,
      "comments": 6,
      "tags": [
        "plt"
      ],
      "id": "hsidpk"
    },
    {
      "title": "Own Your Phone initiative",
      "url": "https://www.ownyourphone.org/",
      "score": 51,
      "comments": 1,
      "tags": [
        "android",
        "hardware",
        "law",
        "security"
      ],
      "id": "m1joiz"
    },
    {
      "title": "Even old CPUs are fast. Stop assuming cryptography is expensive",
      "url": "https://xpil.eu/even-old-cpus-are-fast-stop-assuming-cryptography-is-expensive/",
      "score": 52,
      "comments": 28,
      "tags": [
        "cryptography"
      ],
      "id": "bxzaiy"
    },
    {
      "title": "The end of Anna's Archive",
      "url": "https://annas-archive.gl/",
      "score": 21,
      "comments": 1,
      "tags": [
        "culture"
      ],
      "id": "mpr6jg"
    },
    {
      "title": "X.Org Server 26.1 Released (First Major In Five Years)",
      "url": "https://www.phoronix.com/news/X.Org-Server-26.1",
      "score": 18,
      "comments": 0,
      "tags": [
        "linux"
      ],
      "id": "magmwz"
    },
    {
      "title": "CVE-2026-145930 \"Dirty Wrap\": Linux privilege escalation on every kernel from v4.20 (2018) to v7.4-rc6",
      "url": "https://seclists.org/oss-sec/2026/q4/1214",
      "score": 15,
      "comments": 0,
      "tags": [
        "linux",
        "security"
      ],
      "id": "vimp76"
    },
    {
      "title": "Decoupling the Unix Dynamic Linker from the C Library",
      "url": "https://arxiv.org/abs/2612.23815",
      "score": 17,
      "comments": 12,
      "tags": [
        "unix"
      ],
      "id": "r92lhn"
    },
    {
      "title": "Termina: a lightweight Warp-style terminal",
      "url": "https://lyra-website.avrame.workers.dev/blog/termina/",
      "score": 10,
      "comments": 0,
      "tags": [
        "programming",
        "show"
      ],
      "id": "nn74rz"
    }
  ]
}
```

