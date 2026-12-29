# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-29 06:25:36 UTC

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
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 19,
      "comments": 13,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Inside Google Antigravity's Google Cloud Plugin: 17 Official Skills That Turn AI Coding Agents into Safe Cloud Engineers",
      "description": "A deep engineering breakdown of all 17 skills inside Google Antigravity's Google Cloud plugin: Starter Tier onboarding, independent Firestore rules auditing, PostgreSQL, Maps, Workspace, and Cloud Run deployment.",
      "url": "https://dev.to/gde/inside-google-antigravitys-google-cloud-plugin-17-official-skills-that-turn-ai-coding-agents-into-gpm",
      "tags": "googlecloud, firebase, ai, antigravity",
      "reactions": 16,
      "comments": 8,
      "reading_time": 9,
      "author": "robinamirbahar"
    },
    {
      "title": "AI made Internet more accessible",
      "description": "Google AI Overview has been around for a while already. Most of the users read the AI summary at the...",
      "url": "https://dev.to/gdg/ai-made-internet-more-accessible-5dcd",
      "tags": "webdev, a11y, agents, webmcp",
      "reactions": 6,
      "comments": 0,
      "reading_time": 6,
      "author": "mraceituno"
    },
    {
      "title": "I'm going on parental leave",
      "description": "I'll be offline for a couple of months starting any day now. The rest of the team will be picking up...",
      "url": "https://dev.to/ben/im-going-on-parental-leave-41kg",
      "tags": "devjournal, news, watercooler, sideprojects",
      "reactions": 209,
      "comments": 46,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "What was your win this week!?",
      "description": "👋👋👋👋 For some of you this is a holiday week, and for plenty of others it's a regular work week....",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-550e",
      "tags": "weeklyretro",
      "reactions": 76,
      "comments": 45,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Why You Still Need to Understand Angular SSR in the Age of AI Agents",
      "description": "Let’s be honest: AI agents have gotten really good at writing code. Give an agent a prompt, and it...",
      "url": "https://dev.to/gde/why-you-still-need-to-understand-angular-ssr-in-the-age-of-ai-agents-479p",
      "tags": "angular, webdev, ssr, ai",
      "reactions": 16,
      "comments": 2,
      "reading_time": 6,
      "author": "wayne_gakuo"
    },
    {
      "title": "We're Using StoreString on the Wire Here",
      "description": "Why a sandbox-safe Smalltalk-80 #storeString subset with !-delimited chunk framing beats JSON for human-readable, crash-safe agent checkpoints and wire logs.",
      "url": "https://dev.to/gde/were-using-storestring-on-the-wire-here-1051",
      "tags": "smalltalk, ai, programming, opensource",
      "reactions": 20,
      "comments": 41,
      "reading_time": 6,
      "author": "randalschwartz"
    },
    {
      "title": "Your WebMCP Tool List Is Empty. Is It Too Early to Look?",
      "description": "Open a palette editor. Its sliders work. Ask for the page's tools a moment later and you find two:...",
      "url": "https://dev.to/gde/your-webmcp-tool-list-is-empty-is-it-too-early-to-look-n2h",
      "tags": "webdev, javascript, ai, testing",
      "reactions": 20,
      "comments": 14,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "How Many Times Should an AI Agent Loop? Run Two Rounds and Stop",
      "description": "A research agent and a critic can go round all day. Counting facts over 60 courses with Gemma 4 E2B on a laptop CPU, the second round adds something and the third almost nothing. What to set, what it costs in time, and what to check in the result.",
      "url": "https://dev.to/gde/how-many-times-should-an-ai-agent-loop-run-two-rounds-and-stop-5bb4",
      "tags": "gemma, adk, ai, agents",
      "reactions": 24,
      "comments": 35,
      "reading_time": 7,
      "author": "xbill"
    },
    {
      "title": "My Browser Tool Accepted 0%. The Preview Stayed at 75%.",
      "description": "Set a swatch preview to 60% opacity and it changes. Set it to 1% and it changes. Set it to 0% and the...",
      "url": "https://dev.to/gde/my-browser-tool-accepted-0-the-preview-stayed-at-75-4eil",
      "tags": "javascript, webdev, testing, ai",
      "reactions": 20,
      "comments": 22,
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
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37598,
      "added_stars": 1335,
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
      "author": "sveltejs",
      "repo": "svelte",
      "avatar": "https://github.com/sveltejs.png",
      "repo_link": "https://github.com/sveltejs/svelte",
      "desc": "web development for the rest of us",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5474,
      "added_stars": 403,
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
      "author": "google-gemini",
      "repo": "demolab",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/demolab",
      "desc": "Skills, prompts, and scripts used to build and reproduce Gemini model demos",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 727,
      "added_stars": 3496,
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
      "author": "mui",
      "repo": "material-ui",
      "avatar": "https://github.com/mui.png",
      "repo_link": "https://github.com/mui/material-ui",
      "desc": "Material UI: Comprehensive React component library that implements Google's Material Design. Free forever.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 32469,
      "added_stars": 108,
      "builtBy": [
        {
          "username": "oliviertassinari",
          "href": "https://github.com/oliviertassinari",
          "avatar": "https://avatars.githubusercontent.com/u/3165635"
        },
        {
          "username": "dmtrKovalenko",
          "href": "https://github.com/dmtrKovalenko",
          "avatar": "https://avatars.githubusercontent.com/u/16926049"
        },
        {
          "username": "eps1lon",
          "href": "https://github.com/eps1lon",
          "avatar": "https://avatars.githubusercontent.com/u/12292047"
        }
      ]
    },
    {
      "author": "webpack",
      "repo": "webpack",
      "avatar": "https://github.com/webpack.png",
      "repo_link": "https://github.com/webpack/webpack",
      "desc": "A bundler for javascript and friends. Packs many modules into a few bundled assets. Code Splitting allows for loading parts of the application on demand. Through \"loaders\", modules can be CommonJs, AMD, ES6 modules, CSS, Images, JSON, Coffeescript, LESS, ... and your custom stuff.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9515,
      "added_stars": 55,
      "builtBy": [
        {
          "username": "sokra",
          "href": "https://github.com/sokra",
          "avatar": "https://avatars.githubusercontent.com/u/1365881"
        },
        {
          "username": "alexander-akait",
          "href": "https://github.com/alexander-akait",
          "avatar": "https://avatars.githubusercontent.com/u/4567934"
        },
        {
          "username": "TheLarkInn",
          "href": "https://github.com/TheLarkInn",
          "avatar": "https://avatars.githubusercontent.com/u/3408176"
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
      "forks": 12081,
      "added_stars": 76,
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
      "author": "twbs",
      "repo": "bootstrap",
      "avatar": "https://github.com/twbs.png",
      "repo_link": "https://github.com/twbs/bootstrap",
      "desc": "The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 78570,
      "added_stars": 546,
      "builtBy": [
        {
          "username": "mdo",
          "href": "https://github.com/mdo",
          "avatar": "https://avatars.githubusercontent.com/u/98681"
        },
        {
          "username": "cvrebert",
          "href": "https://github.com/cvrebert",
          "avatar": "https://avatars.githubusercontent.com/u/419884"
        },
        {
          "username": "XhmikosR",
          "href": "https://github.com/XhmikosR",
          "avatar": "https://avatars.githubusercontent.com/u/349621"
        },
        {
          "username": "fat",
          "href": "https://github.com/fat",
          "avatar": "https://avatars.githubusercontent.com/u/169705"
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
      "forks": 1608,
      "added_stars": 4821,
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
      "author": "HiveForensics-AI",
      "repo": "knolo-core",
      "avatar": "https://github.com/HiveForensics-AI.png",
      "repo_link": "https://github.com/HiveForensics-AI/knolo-core",
      "desc": "The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 482,
      "added_stars": 263,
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
      "author": "greensock",
      "repo": "GSAP",
      "avatar": "https://github.com/greensock.png",
      "repo_link": "https://github.com/greensock/GSAP",
      "desc": "GSAP (GreenSock Animation Platform): high-performance JavaScript animation for anything JavaScript can touch. 100% free, including every plugin.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2716,
      "added_stars": 565,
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
      "author": "vercel",
      "repo": "next.js",
      "avatar": "https://github.com/vercel.png",
      "repo_link": "https://github.com/vercel/next.js",
      "desc": "The React Framework",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 32190,
      "added_stars": 302,
      "builtBy": [
        {
          "username": "ijjk",
          "href": "https://github.com/ijjk",
          "avatar": "https://avatars.githubusercontent.com/u/22380829"
        },
        {
          "username": "timneutkens",
          "href": "https://github.com/timneutkens",
          "avatar": "https://avatars.githubusercontent.com/u/6324199"
        },
        {
          "username": "sokra",
          "href": "https://github.com/sokra",
          "avatar": "https://avatars.githubusercontent.com/u/1365881"
        },
        {
          "username": "vercel-release-bot",
          "href": "https://github.com/vercel-release-bot",
          "avatar": "https://avatars.githubusercontent.com/u/88769842"
        },
        {
          "username": "huozhi",
          "href": "https://github.com/huozhi",
          "avatar": "https://avatars.githubusercontent.com/u/4800338"
        }
      ]
    },
    {
      "author": "fastify",
      "repo": "fastify",
      "avatar": "https://github.com/fastify.png",
      "repo_link": "https://github.com/fastify/fastify",
      "desc": "Fast and low overhead web framework, for Node.js",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3132,
      "added_stars": 70,
      "builtBy": [
        {
          "username": "mcollina",
          "href": "https://github.com/mcollina",
          "avatar": "https://avatars.githubusercontent.com/u/52195"
        },
        {
          "username": "delvedor",
          "href": "https://github.com/delvedor",
          "avatar": "https://avatars.githubusercontent.com/u/4865608"
        },
        {
          "username": "Eomm",
          "href": "https://github.com/Eomm",
          "avatar": "https://avatars.githubusercontent.com/u/11404065"
        },
        {
          "username": "Fdawgs",
          "href": "https://github.com/Fdawgs",
          "avatar": "https://avatars.githubusercontent.com/u/43814140"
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
      "forks": 5251,
      "added_stars": 135,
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
      "author": "open-gsd",
      "repo": "gsd-core",
      "avatar": "https://github.com/open-gsd.png",
      "repo_link": "https://github.com/open-gsd/gsd-core",
      "desc": "Spec-driven workflow that takes AI coding agents from plan to verified ship. Claude Code and other runtimes.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 950,
      "added_stars": 241,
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
      "author": "axios",
      "repo": "axios",
      "avatar": "https://github.com/axios.png",
      "repo_link": "https://github.com/axios/axios",
      "desc": "Promise based HTTP client for the browser and node.js",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12165,
      "added_stars": 195,
      "builtBy": [
        {
          "username": "jasonsaayman",
          "href": "https://github.com/jasonsaayman",
          "avatar": "https://avatars.githubusercontent.com/u/4814473"
        },
        {
          "username": "mzabriskie",
          "href": "https://github.com/mzabriskie",
          "avatar": "https://avatars.githubusercontent.com/u/199035"
        },
        {
          "username": "DigitalBrainJS",
          "href": "https://github.com/DigitalBrainJS",
          "avatar": "https://avatars.githubusercontent.com/u/12586868"
        },
        {
          "username": "nickuraltsev",
          "href": "https://github.com/nickuraltsev",
          "avatar": "https://avatars.githubusercontent.com/u/6316432"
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
      "title": "Over 400 comments fixed my AI audit record",
      "description": "Six months after an AI system makes a decision, someone will ask you to explain it. It might be a...",
      "url": "https://dev.to/startupcafe/over-400-comments-fixed-my-ai-audit-record-2en7",
      "tags": "ai, discuss, security, startup",
      "reactions": 69,
      "comments": 59,
      "reading_time": 6,
      "author": "ndcodes"
    },
    {
      "title": "⚔️ Arjuna vs Karna: Claude Fable 5.2 meets GPT-6.3 Astra",
      "description": "AI: MAHABHARAT            ⚔️ Arjuna vs Karna: Claude Fable 5.2 meets GPT-6.3...",
      "url": "https://dev.to/akhourianmolkumar/arjuna-vs-karna-claude-fable-52-meets-gpt-63-astra-38b2",
      "tags": "llm, ai, claude, openai",
      "reactions": 34,
      "comments": 117,
      "reading_time": 4,
      "author": "akhourianmolkumar"
    },
    {
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 19,
      "comments": 13,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "DEV Gave Me a One Year Badge. I Made Some for You.",
      "description": "A thank you to the people in my comments, and to DEV for creating this space. Also, one bot.   TL;DR:...",
      "url": "https://dev.to/earlgreyhot1701d/dev-gave-me-a-one-year-badge-i-made-some-for-you-ce7",
      "tags": "ai, community, discuss, buildinpublic",
      "reactions": 23,
      "comments": 4,
      "reading_time": 9,
      "author": "earlgreyhot1701d"
    },
    {
      "title": "Pip and the Two Truths: What an AI Agent Should Do When Its Memories Disagree",
      "description": "This is a sequel to Pip the Robot Who Forgot Everything, a storybook guide to agent memory. You can...",
      "url": "https://dev.to/amananandrai/pip-and-the-two-truths-what-an-ai-agent-should-do-when-its-memories-disagree-2c8g",
      "tags": "ai, agents, security, beginners",
      "reactions": 10,
      "comments": 4,
      "reading_time": 8,
      "author": "amananandrai"
    },
    {
      "title": "My agent scored all 10 jobs, then submitted an empty list. The status said success.",
      "description": "I have a small agent that scores freelance jobs for me. I send it 10 jobs, it reads my profile and...",
      "url": "https://dev.to/kidkender/my-agent-scored-all-10-jobs-then-submitted-an-empty-list-the-status-said-success-3al7",
      "tags": "ai, llm, agents, discuss",
      "reactions": 21,
      "comments": 65,
      "reading_time": 3,
      "author": "kidkender"
    },
    {
      "title": "Before You Let Your Agent Cook, Blow Its Mind",
      "description": "A coding agent writes a refund worker and a passing test. TLA+ finds a second $18 refund. Replay the counterexample and see what breaks the fix.",
      "url": "https://dev.to/copyleftdev/before-you-let-your-agent-cook-blow-its-mind-40e6",
      "tags": "ai, python, distributedsystems, formalmethods",
      "reactions": 4,
      "comments": 0,
      "reading_time": 7,
      "author": "copyleftdev"
    },
    {
      "title": "I Evolved Prompts on Google Cloud, and a Single Reflection Did Just as Well",
      "description": "I spent about $60 testing evolutionary algorithms on Gemini prompts (in both English and Portuguese)....",
      "url": "https://dev.to/gde/i-evolved-prompts-on-google-cloud-and-a-single-reflection-did-just-as-well-3mb5",
      "tags": "ai, googlecloud, gemini, tutorial",
      "reactions": 5,
      "comments": 5,
      "reading_time": 11,
      "author": "marcelinoicaro"
    },
    {
      "title": "One $120 approval, two refunds. Tracing the retry in Sentry",
      "description": "This is a submission for the Sentry Agent Tracing Challenge           What I Built   The first...",
      "url": "https://dev.to/gde/one-120-approval-two-refunds-tracing-the-retry-in-sentry-e4e",
      "tags": "devchallenge, sentrychallenge, typescript, ai",
      "reactions": 15,
      "comments": 18,
      "reading_time": 6,
      "author": "raju_dandigam"
    },
    {
      "title": "Stop Letting LLMs Generate HTML: Declarative GenUI with A2UI, ADK, and React",
      "description": "Hey folks,  How would you show the health of four services in a React application?  Probably with a...",
      "url": "https://dev.to/playfulprogramming/stop-letting-llms-generate-html-declarative-genui-with-a2ui-adk-and-react-5f1l",
      "tags": "a2ui, ai, react, typescript",
      "reactions": 1,
      "comments": 0,
      "reading_time": 9,
      "author": "puppo"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "matthieu_bl",
      "descendants": 228,
      "id": 51097445,
      "kids": [
        51098049,
        51099370,
        51098979,
        51097960,
        51098545,
        51098324,
        51099754,
        51098111,
        51098127,
        51098160,
        51098585,
        51098555,
        51099012,
        51097832,
        51098527,
        51098020,
        51099170,
        51099346,
        51098100,
        51099103,
        51099021,
        51097983,
        51098997,
        51097988,
        51099389,
        51098393,
        51097812,
        51098043,
        51099090,
        51099044,
        51097959,
        51099695,
        51097991,
        51099093,
        51097978,
        51097923,
        51097896,
        51099659,
        51099752,
        51099744,
        51097802,
        51097810,
        51099729,
        51098162,
        51097901,
        51099489,
        51099101,
        51099684,
        51097971,
        51099136,
        51099602,
        51099527,
        51098597,
        51099072,
        51098035,
        51099062,
        51099583,
        51098727,
        51097966,
        51098191,
        51099284,
        51098040,
        51098061,
        51097934,
        51098184,
        51099657,
        51098090,
        51099070,
        51097851,
        51098716,
        51098374,
        51097912,
        51099094,
        51099087,
        51099026,
        51099001,
        51099449,
        51098280,
        51098530,
        51098451,
        51097967,
        51097772,
        51098706,
        51098645,
        51098594,
        51098084,
        51098011
      ],
      "score": 334,
      "time": 1798507133,
      "title": "Removing a fraud prevention test from Claude",
      "type": "story",
      "url": "https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude"
    },
    {
      "by": "frostbyte64",
      "descendants": 4,
      "id": 51099356,
      "kids": [
        51099586,
        51099686,
        51099515,
        51099750,
        51099723,
        51099705
      ],
      "score": 32,
      "time": 1798522092,
      "title": "rm -rf /usr (2011)",
      "type": "story",
      "url": "https://github.com/MrMEEE/bumblebee-Old-and-abbandoned/issues/123"
    },
    {
      "by": "jaypatelani",
      "descendants": 13,
      "id": 51071582,
      "kids": [
        51099568,
        51099534,
        51099251,
        51099342,
        51099431,
        51099396
      ],
      "score": 45,
      "time": 1798358550,
      "title": "NetBSD: The operating system that refuses to retire",
      "type": "story",
      "url": "https://yespress.io/netbsd"
    },
    {
      "by": "jxmorris12",
      "descendants": 60,
      "id": 51097400,
      "kids": [
        51098871,
        51098838,
        51099112,
        51098870,
        51098828,
        51098360,
        51098578,
        51099530,
        51099425,
        51098484,
        51098232,
        51098470,
        51099278,
        51099167,
        51097973,
        51098322,
        51098247,
        51098770,
        51098842,
        51098456,
        51098511,
        51099042,
        51098750,
        51098336
      ],
      "score": 142,
      "time": 1798506830,
      "title": "Humane",
      "type": "story",
      "url": "https://www.yanirnulman.com/humane"
    },
    {
      "by": "_doctor_love",
      "descendants": 132,
      "id": 51090336,
      "kids": [
        51091623,
        51095551,
        51091319,
        51090743,
        51093426,
        51099416,
        51090492,
        51090835,
        51098570,
        51098844,
        51091423,
        51091575,
        51098762,
        51092947,
        51091970,
        51091236,
        51092070,
        51098860,
        51091189,
        51098618,
        51092159,
        51093771,
        51090783,
        51099254,
        51098584,
        51098198,
        51094271,
        51091176,
        51091042,
        51091315,
        51091322,
        51099262,
        51097839,
        51091489,
        51094363,
        51094594,
        51095102,
        51092934,
        51098751,
        51090640,
        51092695,
        51091824,
        51092269,
        51091282,
        51091396,
        51090924
      ],
      "score": 764,
      "time": 1798476769,
      "title": "Claymation with Three.js",
      "type": "story",
      "url": "https://github.com/fournarin/claymation"
    },
    {
      "by": "mmh0000",
      "descendants": 53,
      "id": 51097527,
      "kids": [
        51098994,
        51099371,
        51099118,
        51098732,
        51099091,
        51098335,
        51098486,
        51098583,
        51098670,
        51098865,
        51098315,
        51098512
      ],
      "score": 103,
      "time": 1798507804,
      "title": "OpenRouter for Uncensored Models",
      "type": "story",
      "url": "https://openuncensored.com"
    },
    {
      "by": "airhangerf15",
      "descendants": 233,
      "id": 51093131,
      "kids": [
        51094456,
        51099393,
        51094810,
        51095520,
        51099319,
        51096661,
        51095405,
        51096966,
        51098691,
        51095169,
        51096435,
        51096320,
        51095840,
        51093291,
        51095387,
        51096305,
        51096182,
        51093528,
        51097203,
        51099521,
        51095877,
        51097575,
        51095345,
        51094376,
        51094692,
        51095736,
        51096679,
        51095901,
        51095424,
        51095215,
        51096427
      ],
      "score": 458,
      "time": 1798487519,
      "title": "The Mind of a DeepSeek Engineer",
      "type": "story",
      "url": "https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer"
    },
    {
      "by": "ChrisArchitect",
      "descendants": 120,
      "id": 51092981,
      "kids": [
        51099813,
        51093192,
        51095012,
        51097039,
        51095756,
        51094787,
        51094254,
        51097285,
        51095537,
        51098523,
        51095775,
        51093145,
        51094142,
        51099483,
        51094610,
        51093887,
        51095887,
        51098248,
        51093654,
        51094740,
        51094631,
        51093325,
        51097844,
        51099019,
        51096820,
        51096984,
        51096942,
        51093971,
        51096456,
        51096897,
        51093398
      ],
      "score": 393,
      "time": 1798486772,
      "title": "What will enter the public domain in 2027?",
      "type": "story",
      "url": "https://publicdomainreview.org/features/entering-the-public-domain/2027/"
    },
    {
      "by": "geerlingguy",
      "descendants": 137,
      "id": 51090466,
      "kids": [
        51091210,
        51099812,
        51091732,
        51093045,
        51092100,
        51091163,
        51095909,
        51092657,
        51097434,
        51092856,
        51093615,
        51097100,
        51096513,
        51095536,
        51094756,
        51098677,
        51099740,
        51098826,
        51091720,
        51098207,
        51092903,
        51095739,
        51092233,
        51092827,
        51098801,
        51098129,
        51097054,
        51092962,
        51093518,
        51094489,
        51091726,
        51098102,
        51093381,
        51091871,
        51097388,
        51092673
      ],
      "score": 522,
      "time": 1798477254,
      "title": "Major breach of Ansible's official registry",
      "type": "story",
      "url": "https://lava.security/blog/ansible-galaxy-compromise"
    },
    {
      "by": "WaluigiBSOD",
      "descendants": 34,
      "id": 51095312,
      "kids": [
        51098118,
        51096981,
        51097223,
        51096750,
        51099068,
        51096799,
        51098337,
        51097803,
        51098058,
        51096755,
        51096208,
        51096253,
        51098138
      ],
      "score": 178,
      "time": 1798496002,
      "title": "The recovery of the Morris Worm's original source code, after 38 years",
      "type": "story",
      "url": "https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm"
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
      "by": "matthieu_bl",
      "descendants": 228,
      "id": 51097445,
      "kids": [
        51098049,
        51099370,
        51098979,
        51097960,
        51098545,
        51098324,
        51099754,
        51098111,
        51098127,
        51098160,
        51098585,
        51098555,
        51099012,
        51097832,
        51098527,
        51098020,
        51099170,
        51099346,
        51098100,
        51099103,
        51099021,
        51097983,
        51098997,
        51097988,
        51099389,
        51098393,
        51097812,
        51098043,
        51099090,
        51099044,
        51097959,
        51099695,
        51097991,
        51099093,
        51097978,
        51097923,
        51097896,
        51099659,
        51099752,
        51099744,
        51097802,
        51097810,
        51099729,
        51098162,
        51097901,
        51099489,
        51099101,
        51099684,
        51097971,
        51099136,
        51099602,
        51099527,
        51098597,
        51099072,
        51098035,
        51099062,
        51099583,
        51098727,
        51097966,
        51098191,
        51099284,
        51098040,
        51098061,
        51097934,
        51098184,
        51099657,
        51098090,
        51099070,
        51097851,
        51098716,
        51098374,
        51097912,
        51099094,
        51099087,
        51099026,
        51099001,
        51099449,
        51098280,
        51098530,
        51098451,
        51097967,
        51097772,
        51098706,
        51098645,
        51098594,
        51098084,
        51098011
      ],
      "score": 334,
      "time": 1798507133,
      "title": "Removing a fraud prevention test from Claude",
      "type": "story",
      "url": "https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude"
    },
    {
      "by": "frostbyte64",
      "descendants": 4,
      "id": 51099356,
      "kids": [
        51099586,
        51099686,
        51099515,
        51099750,
        51099723,
        51099705
      ],
      "score": 32,
      "time": 1798522092,
      "title": "rm -rf /usr (2011)",
      "type": "story",
      "url": "https://github.com/MrMEEE/bumblebee-Old-and-abbandoned/issues/123"
    },
    {
      "by": "jaypatelani",
      "descendants": 13,
      "id": 51071582,
      "kids": [
        51099568,
        51099534,
        51099251,
        51099342,
        51099431,
        51099396
      ],
      "score": 45,
      "time": 1798358550,
      "title": "NetBSD: The operating system that refuses to retire",
      "type": "story",
      "url": "https://yespress.io/netbsd"
    },
    {
      "by": "jxmorris12",
      "descendants": 60,
      "id": 51097400,
      "kids": [
        51098871,
        51098838,
        51099112,
        51098870,
        51098828,
        51098360,
        51098578,
        51099530,
        51099425,
        51098484,
        51098232,
        51098470,
        51099278,
        51099167,
        51097973,
        51098322,
        51098247,
        51098770,
        51098842,
        51098456,
        51098511,
        51099042,
        51098750,
        51098336
      ],
      "score": 142,
      "time": 1798506830,
      "title": "Humane",
      "type": "story",
      "url": "https://www.yanirnulman.com/humane"
    },
    {
      "by": "_doctor_love",
      "descendants": 132,
      "id": 51090336,
      "kids": [
        51091623,
        51095551,
        51091319,
        51090743,
        51093426,
        51099416,
        51090492,
        51090835,
        51098570,
        51098844,
        51091423,
        51091575,
        51098762,
        51092947,
        51091970,
        51091236,
        51092070,
        51098860,
        51091189,
        51098618,
        51092159,
        51093771,
        51090783,
        51099254,
        51098584,
        51098198,
        51094271,
        51091176,
        51091042,
        51091315,
        51091322,
        51099262,
        51097839,
        51091489,
        51094363,
        51094594,
        51095102,
        51092934,
        51098751,
        51090640,
        51092695,
        51091824,
        51092269,
        51091282,
        51091396,
        51090924
      ],
      "score": 764,
      "time": 1798476769,
      "title": "Claymation with Three.js",
      "type": "story",
      "url": "https://github.com/fournarin/claymation"
    },
    {
      "by": "mmh0000",
      "descendants": 53,
      "id": 51097527,
      "kids": [
        51098994,
        51099371,
        51099118,
        51098732,
        51099091,
        51098335,
        51098486,
        51098583,
        51098670,
        51098865,
        51098315,
        51098512
      ],
      "score": 103,
      "time": 1798507804,
      "title": "OpenRouter for Uncensored Models",
      "type": "story",
      "url": "https://openuncensored.com"
    },
    {
      "by": "airhangerf15",
      "descendants": 233,
      "id": 51093131,
      "kids": [
        51094456,
        51099393,
        51094810,
        51095520,
        51099319,
        51096661,
        51095405,
        51096966,
        51098691,
        51095169,
        51096435,
        51096320,
        51095840,
        51093291,
        51095387,
        51096305,
        51096182,
        51093528,
        51097203,
        51099521,
        51095877,
        51097575,
        51095345,
        51094376,
        51094692,
        51095736,
        51096679,
        51095901,
        51095424,
        51095215,
        51096427
      ],
      "score": 458,
      "time": 1798487519,
      "title": "The Mind of a DeepSeek Engineer",
      "type": "story",
      "url": "https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer"
    },
    {
      "by": "ChrisArchitect",
      "descendants": 120,
      "id": 51092981,
      "kids": [
        51099813,
        51093192,
        51095012,
        51097039,
        51095756,
        51094787,
        51094254,
        51097285,
        51095537,
        51098523,
        51095775,
        51093145,
        51094142,
        51099483,
        51094610,
        51093887,
        51095887,
        51098248,
        51093654,
        51094740,
        51094631,
        51093325,
        51097844,
        51099019,
        51096820,
        51096984,
        51096942,
        51093971,
        51096456,
        51096897,
        51093398
      ],
      "score": 393,
      "time": 1798486772,
      "title": "What will enter the public domain in 2027?",
      "type": "story",
      "url": "https://publicdomainreview.org/features/entering-the-public-domain/2027/"
    },
    {
      "by": "geerlingguy",
      "descendants": 137,
      "id": 51090466,
      "kids": [
        51091210,
        51099812,
        51091732,
        51093045,
        51092100,
        51091163,
        51095909,
        51092657,
        51097434,
        51092856,
        51093615,
        51097100,
        51096513,
        51095536,
        51094756,
        51098677,
        51099740,
        51098826,
        51091720,
        51098207,
        51092903,
        51095739,
        51092233,
        51092827,
        51098801,
        51098129,
        51097054,
        51092962,
        51093518,
        51094489,
        51091726,
        51098102,
        51093381,
        51091871,
        51097388,
        51092673
      ],
      "score": 522,
      "time": 1798477254,
      "title": "Major breach of Ansible's official registry",
      "type": "story",
      "url": "https://lava.security/blog/ansible-galaxy-compromise"
    },
    {
      "by": "WaluigiBSOD",
      "descendants": 34,
      "id": 51095312,
      "kids": [
        51098118,
        51096981,
        51097223,
        51096750,
        51099068,
        51096799,
        51098337,
        51097803,
        51098058,
        51096755,
        51096208,
        51096253,
        51098138
      ],
      "score": 178,
      "time": 1798496002,
      "title": "The recovery of the Morris Worm's original source code, after 38 years",
      "type": "story",
      "url": "https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm"
    },
    {
      "by": "hdjY28",
      "descendants": 335,
      "id": 51093837,
      "kids": [
        51098688,
        51096464,
        51095848,
        51096675,
        51094744,
        51095209,
        51095724,
        51099376,
        51096480,
        51099640,
        51094703,
        51095369,
        51098872,
        51095219,
        51098509,
        51096829,
        51094768,
        51095316,
        51094882,
        51097583,
        51095303,
        51096401,
        51098573,
        51095671,
        51096986,
        51094533,
        51098675,
        51095935,
        51095760,
        51095850,
        51097344,
        51094367,
        51094620,
        51097079,
        51094113,
        51097560,
        51097486,
        51096989,
        51095287,
        51096356,
        51096709,
        51096179,
        51094789,
        51094360,
        51095311,
        51095974,
        51097124,
        51094913,
        51094695,
        51095981,
        51097995,
        51097927,
        51094136,
        51094266,
        51095146,
        51095911,
        51097091,
        51096037,
        51096855,
        51094183,
        51096035,
        51094308,
        51095034,
        51094521,
        51097837,
        51095431,
        51096901,
        51094244,
        51095407,
        51095655,
        51095231,
        51095869,
        51096086,
        51094932,
        51094800,
        51094967,
        51095334,
        51094463,
        51096844,
        51094446,
        51096187,
        51095051,
        51095755,
        51094522,
        51094323,
        51096522
      ],
      "score": 1523,
      "time": 1798490167,
      "title": "Time to DeClaude",
      "type": "story",
      "url": "https://de-claude.net/"
    },
    {
      "by": "prototo3",
      "descendants": 301,
      "id": 51093851,
      "kids": [
        51095495,
        51094195,
        51097307,
        51096078,
        51094941,
        51099679,
        51093994,
        51094197,
        51095413,
        51099400,
        51094929,
        51095022,
        51094955,
        51095727,
        51096372,
        51096442,
        51094950,
        51094630,
        51094887,
        51094451,
        51094311,
        51094438,
        51094586,
        51097160,
        51095565,
        51094659,
        51096090,
        51094130,
        51097526,
        51097471,
        51095119,
        51094523,
        51094940,
        51094815,
        51096995,
        51098019,
        51097256,
        51097622,
        51098073,
        51095350
      ],
      "score": 859,
      "time": 1798490216,
      "title": "Check if Claude Desktop's hidden device check ran on your computer",
      "type": "story",
      "url": "https://github.com/LayoutXML/Umber-Finch-check"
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
      "title": "Insecure RSA Keys in China's Passport-issuing certificates",
      "url": "https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html",
      "score": 82,
      "comments": 16,
      "tags": [
        "cryptography",
        "security"
      ],
      "id": "tkka8h"
    },
    {
      "title": "Linux man-pages are no longer maintained due to lack of funding",
      "url": "https://lwn.net/ml/all/ay2sbs7hA4yy04_x%40devuan/",
      "score": 46,
      "comments": 7,
      "tags": [
        "linux"
      ],
      "id": "my0gqz"
    },
    {
      "title": "Why you can't just run a newer OS on your phone (or: Device trees considered harmful)",
      "url": "https://sporks.space/2026/12/28/why-you-cant-just-run-a-newer-os-on-your-phone-or-device-trees-considered-harmful/",
      "score": 39,
      "comments": 9,
      "tags": [
        "hardware",
        "osdev"
      ],
      "id": "fltubv"
    },
    {
      "title": "youre telling me a QR coded this?",
      "url": "https://media.ccc.de/v/40c3-2813-youre-telling-me-a-qr-coded-this",
      "score": 40,
      "comments": 6,
      "tags": [
        "art",
        "event",
        "video"
      ],
      "id": "wqjixk"
    },
    {
      "title": "Game of Trees moves into OpenBSD base, port removed",
      "url": "https://www.undeadly.org/cgi?action=article;sid=20261227194742",
      "score": 46,
      "comments": 10,
      "tags": [
        "openbsd",
        "vcs"
      ],
      "id": "v5nvh5"
    },
    {
      "title": "30 years on Linux, and where I'm going from there",
      "url": "https://chronicles.mad-scientist.club/tales/xxx/",
      "score": 54,
      "comments": 23,
      "tags": [
        "linux",
        "netbsd"
      ],
      "id": "fuaovk"
    },
    {
      "title": "OpenSSH: 10.7",
      "url": "https://www.openssh.org/releasenotes.html",
      "score": 29,
      "comments": 4,
      "tags": [
        "release"
      ],
      "id": "igzc2t"
    },
    {
      "title": "40c3 lobste.rs meetup",
      "url": "https://events.ccc.de/congress/2026/hub/en/event/lobsters-meetup/",
      "score": 31,
      "comments": 0,
      "tags": [
        "event"
      ],
      "id": "m9biid"
    },
    {
      "title": "The recovery of the Morris Worm's original source code, after 38 years",
      "url": "https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm",
      "score": 7,
      "comments": 1,
      "tags": [
        "historical",
        "networking",
        "security"
      ],
      "id": "gjg1w9"
    },
    {
      "title": "What are you doing this week?",
      "url": null,
      "score": 19,
      "comments": 30,
      "tags": [
        "ask",
        "programming"
      ],
      "id": "ylovdt"
    }
  ]
}
```

