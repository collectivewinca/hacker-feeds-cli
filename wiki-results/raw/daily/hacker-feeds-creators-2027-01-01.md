# Hacker Feeds Outcomes - Creators

Generated on: 2027-01-01 06:25:54 UTC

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
      "title": "Our 10th Year, and a New Home: DEV's 2026 in Review 🎉",
      "description": "2026 marked DEV's 10th anniversary. The first posts went up on this site in January 2016, and over a...",
      "url": "https://dev.to/devteam/our-10th-year-and-a-new-home-devs-2026-in-review-2lhb",
      "tags": "devto, community, discuss, devchallenge",
      "reactions": 111,
      "comments": 18,
      "reading_time": 7,
      "author": "jess"
    },
    {
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 53,
      "comments": 74,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "When Should a Local Agent Test Write MLflow Feedback?",
      "description": "A “preview only” button should prepare a message without sending it. Suppose your test records each...",
      "url": "https://dev.to/gde/when-should-a-local-agent-test-write-mlflow-feedback-18kc",
      "tags": "typescript, testing, observability, mlflow",
      "reactions": 12,
      "comments": 4,
      "reading_time": 5,
      "author": "raju_dandigam"
    },
    {
      "title": "A Rust GPU Driver Against NVIDIA's Own: Gemma 4 on an RTX 3050, Side by Side",
      "description": "nvdriver, a clean-room Rust kernel driver, served Gemma 4 E2B at the same speed as NVIDIA's own driver on an RTX 3050, with identical answers. One llama.cpp flag added 12% on both. A memory clock offset added 3%.",
      "url": "https://dev.to/gde/a-rust-gpu-driver-against-nvidias-own-gemma-4-on-an-rtx-3050-side-by-side-57lj",
      "tags": "gemma, nvidia, rust, llamacpp",
      "reactions": 18,
      "comments": 3,
      "reading_time": 9,
      "author": "xbill"
    },
    {
      "title": "Prompt Pad: How AI Actually Writes a Response",
      "description": "When you send a prompt, AI doesn't write its answer all at once. It builds it piece by piece.  In...",
      "url": "https://blog.mlh.com/prompt-pad-how-ai-actually-writes-a-response-50da",
      "tags": "ai, llm, beginners, gemini",
      "reactions": 8,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "A Local Decision Model on the Intel Xe GPU You Already Have",
      "description": "Gemma 4 E2B answers three fixed-choice questions about a support ticket in half a second on a laptop's Intel Iris Xe GPU, by reading the probabilities of the allowed answers through llama.cpp. The answers match the ones it writes as JSON, 4.8x sooner, and the same server runs a tool-using agent with a LoRA adapter switched on per request.",
      "url": "https://dev.to/gde/a-local-decision-model-on-the-intel-xe-gpu-you-already-have-ml1",
      "tags": "gemma, llm, vulkan, agents",
      "reactions": 13,
      "comments": 0,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "A Clean MLflow Preview Can Still Hide the Original Input",
      "description": "Read the request preview on two MLflow traces. The first says “support request.” The second says...",
      "url": "https://dev.to/gde/a-clean-mlflow-preview-can-still-hide-the-original-input-921",
      "tags": "typescript, mlflow, observability, testing",
      "reactions": 14,
      "comments": 5,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "I Evolved Prompts on Google Cloud, and a Single Reflection Did Just as Well",
      "description": "I spent about $60 testing evolutionary algorithms on Gemini prompts (in both English and Portuguese)....",
      "url": "https://dev.to/gde/i-evolved-prompts-on-google-cloud-and-a-single-reflection-did-just-as-well-3mb5",
      "tags": "ai, googlecloud, gemini, tutorial",
      "reactions": 32,
      "comments": 36,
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
      "title": "Join the DEV New Year Challenge! $1,000 in Prizes Across TEN Winners. Submissions Due January 17. 🎉",
      "description": "As 2026 comes to a close, we want to celebrate the year with the people who made it what it was: you!...",
      "url": "https://dev.to/devteam/join-the-dev-new-year-challenge-look-back-at-2026-and-ahead-to-2027-3jo3",
      "tags": "devchallenge, newyearchallenge, ai, webdev",
      "reactions": 108,
      "comments": 21,
      "reading_time": 6,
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
      "forks": 760,
      "added_stars": 3219,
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
      "author": "HKUDS",
      "repo": "AI-Trader",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/AI-Trader",
      "desc": "AI-Trader: From Trading Agents to Financial Intelligence. Build autonomous trading agents. Explore collective intelligence. Verify financial reasoning.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3579,
      "added_stars": 186,
      "builtBy": [
        {
          "username": "TianyuFan0504",
          "href": "https://github.com/TianyuFan0504",
          "avatar": "https://avatars.githubusercontent.com/u/87062283"
        },
        {
          "username": "chaohuang-ai",
          "href": "https://github.com/chaohuang-ai",
          "avatar": "https://avatars.githubusercontent.com/u/204865953"
        },
        {
          "username": "Dennis-yxchen",
          "href": "https://github.com/Dennis-yxchen",
          "avatar": "https://avatars.githubusercontent.com/u/99672513"
        },
        {
          "username": "Hoder-zyf",
          "href": "https://github.com/Hoder-zyf",
          "avatar": "https://avatars.githubusercontent.com/u/73508057"
        },
        {
          "username": "yuh-yang",
          "href": "https://github.com/yuh-yang",
          "avatar": "https://avatars.githubusercontent.com/u/43330997"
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
      "forks": 1837,
      "added_stars": 7817,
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
      "author": "rorygallagher2024",
      "repo": "glasshouse",
      "avatar": "https://github.com/rorygallagher2024.png",
      "repo_link": "https://github.com/rorygallagher2024/glasshouse",
      "desc": "Take control of your rooted LG webOS TV. A lightweight, privacy-focused toolkit with custom launchers and screensavers, ad and telemetry blocking, remote remapping, IPTV, system monitoring and deep Home Assistant integration. Runs directly on the TV.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 263,
      "added_stars": 325,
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
          "username": "grzegorz914",
          "href": "https://github.com/grzegorz914",
          "avatar": "https://avatars.githubusercontent.com/u/28867813"
        },
        {
          "username": "Bigdazza18",
          "href": "https://github.com/Bigdazza18",
          "avatar": "https://avatars.githubusercontent.com/u/34869624"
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
      "forks": 960,
      "added_stars": 225,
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
      "author": "MyLuxy",
      "repo": "overdrive",
      "avatar": "https://github.com/MyLuxy.png",
      "repo_link": "https://github.com/MyLuxy/overdrive",
      "desc": "Overdrive, a PS5 homebrew game store with 3,000+ games.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 341,
      "added_stars": 290,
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
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37689,
      "added_stars": 1169,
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
      "author": "InukaAsith",
      "repo": "TwinDesk",
      "avatar": "https://github.com/InukaAsith.png",
      "repo_link": "https://github.com/InukaAsith/TwinDesk",
      "desc": "All your computers and your phone/iPhone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux , Android, Web and ios / ipados . Free and open source. No account, no cloud, and no shared network needed.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 739,
      "added_stars": 968,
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
      "author": "coreyhaines31",
      "repo": "marketingskills",
      "avatar": "https://github.com/coreyhaines31.png",
      "repo_link": "https://github.com/coreyhaines31/marketingskills",
      "desc": "Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 10545,
      "added_stars": 2127,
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
          "username": "ampagent",
          "href": "https://github.com/ampagent",
          "avatar": "https://avatars.githubusercontent.com/u/289058786"
        },
        {
          "username": "aaronbeashel",
          "href": "https://github.com/aaronbeashel",
          "avatar": "https://avatars.githubusercontent.com/u/93219218"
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
      "forks": 48409,
      "added_stars": 5193,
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
      "author": "jaisurya-dev-art",
      "repo": "rigby2d",
      "avatar": "https://github.com/jaisurya-dev-art.png",
      "repo_link": "https://github.com/jaisurya-dev-art/rigby2d",
      "desc": "Open-source 2D skeletal animation editor for games and film. AutoRig layered PSDs, animate with meshes, IK and physics, lip-sync from audio, render video, export JSON/.skel. JavaScript, Rust, Godot, Unity and more runtimes. Built-in MCP server for AI assistants. Docs: rigby2d.com/docs",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 101,
      "added_stars": 144,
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
      "author": "hexgrad",
      "repo": "kokoro",
      "avatar": "https://github.com/hexgrad.png",
      "repo_link": "https://github.com/hexgrad/kokoro",
      "desc": "https://hf.co/hexgrad/Kokoro-82M",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1333,
      "added_stars": 279,
      "builtBy": [
        {
          "username": "hexgrad",
          "href": "https://github.com/hexgrad",
          "avatar": "https://avatars.githubusercontent.com/u/166769057"
        },
        {
          "username": "xenova",
          "href": "https://github.com/xenova",
          "avatar": "https://avatars.githubusercontent.com/u/26504141"
        },
        {
          "username": "remsky",
          "href": "https://github.com/remsky",
          "avatar": "https://avatars.githubusercontent.com/u/25017870"
        },
        {
          "username": "ArEnSc",
          "href": "https://github.com/ArEnSc",
          "avatar": "https://avatars.githubusercontent.com/u/6252325"
        },
        {
          "username": "alesaccoia",
          "href": "https://github.com/alesaccoia",
          "avatar": "https://avatars.githubusercontent.com/u/1385023"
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
      "title": "I rebuilt India's monuments in three.js with Claude Opus 5.6, and now they have weather",
      "description": "Claude Opus 5.6 dropped, and my feed filled up with 3D scenes. Realistic-looking ones, made with...",
      "url": "https://dev.to/amananandrai/i-rebuilt-indias-monuments-in-threejs-with-claude-opus-56-and-now-they-have-weather-enp",
      "tags": "threejs, javascript, ai, showdev",
      "reactions": 37,
      "comments": 25,
      "reading_time": 6,
      "author": "amananandrai"
    },
    {
      "title": "changelog-bot v1.0.0 Is Here!! 🎉🤖",
      "description": "After more than a year of development, changelog-bot v1.0.0 is finally here!!! 🚀                     ...",
      "url": "https://dev.to/necoz/changelog-bot-v100-is-here-1gcl",
      "tags": "opensource, githubactions, cli, ai",
      "reactions": 113,
      "comments": 75,
      "reading_time": 6,
      "author": "nyaomaru"
    },
    {
      "title": "The newest Claude is on AWS. If your data stays in the UK, you want the older one",
      "description": "Claude Opus 5.6 and Sonnet 5.6 are now on Amazon Bedrock, the AWS service for calling AI models. If...",
      "url": "https://dev.to/ndcodes/the-newest-claude-is-on-aws-if-your-data-stays-in-the-uk-you-want-the-older-one-4cgc",
      "tags": "aws, ai, discuss, cloud",
      "reactions": 45,
      "comments": 19,
      "reading_time": 2,
      "author": "ndcodes"
    },
    {
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 53,
      "comments": 74,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "I never believed in portfolios. Then I saw a clay frog.",
      "description": "This is about a clay frog, but it starts with me failing to watch TV.  It was one of those nights...",
      "url": "https://dev.to/supriya-kotturu/i-never-believed-in-portfolios-then-i-saw-a-clay-frog-fml",
      "tags": "webdev, ai, showdev, beginners",
      "reactions": 5,
      "comments": 9,
      "reading_time": 8,
      "author": "supriya-kotturu"
    },
    {
      "title": "Prompt Pad: How AI Actually Writes a Response",
      "description": "When you send a prompt, AI doesn't write its answer all at once. It builds it piece by piece.  In...",
      "url": "https://blog.mlh.com/prompt-pad-how-ai-actually-writes-a-response-50da",
      "tags": "ai, llm, beginners, gemini",
      "reactions": 8,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    },
    {
      "title": "My agent retrained itself on its own mistakes. Its gate rejected the new model.",
      "description": "I built an agent that retrains itself on its own mistakes. Then I gave it a rule: a new model only...",
      "url": "https://dev.to/mzee04/my-agent-retrained-itself-on-its-own-mistakes-its-gate-rejected-the-new-model-2hco",
      "tags": "ai, machinelearning, python, testing",
      "reactions": 15,
      "comments": 36,
      "reading_time": 2,
      "author": "mzee04"
    },
    {
      "title": "DEV Gave Me a One Year Badge. I Made Some for You.",
      "description": "A thank you to the people in my comments, and to DEV for creating this space. Also, one bot.   TL;DR:...",
      "url": "https://dev.to/earlgreyhot1701d/dev-gave-me-a-one-year-badge-i-made-some-for-you-ce7",
      "tags": "ai, community, discuss, buildinpublic",
      "reactions": 126,
      "comments": 70,
      "reading_time": 9,
      "author": "earlgreyhot1701d"
    },
    {
      "title": "Reflecting on 2026: The Adventures of Blink",
      "description": "Hey friends!  Today's the last day of 2026, and... it's been a weird year, hasn't it?  I thought I'd...",
      "url": "https://dev.to/linkbenjamin/reflecting-on-2026-the-adventures-of-blink-1fgn",
      "tags": "yearinreview, ai, development, career",
      "reactions": 2,
      "comments": 0,
      "reading_time": 5,
      "author": "linkbenjamin"
    },
    {
      "title": "A log the logged process can edit is just a suggestion",
      "description": "An audit row only counts as evidence if the process it describes cannot reach it. Field by field, what a row needs so a stranger can check it six months later.",
      "url": "https://dev.to/galagent/a-log-the-logged-process-can-edit-is-just-a-suggestion-4nol",
      "tags": "security, ai, programming, architecture",
      "reactions": 1,
      "comments": 10,
      "reading_time": 4,
      "author": "galagent"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "rzk",
      "descendants": 30,
      "id": 51137492,
      "kids": [
        51143443,
        51137614,
        51143423,
        51143394,
        51143067,
        51143470,
        51143098
      ],
      "score": 193,
      "time": 1798744742,
      "title": "The Last Shelf – A Project to Decentralize Anna's Archive",
      "type": "story",
      "url": "https://thelastshelf.org/"
    },
    {
      "by": "jasondavies",
      "descendants": 183,
      "id": 51136885,
      "kids": [
        51139740,
        51143498,
        51138019,
        51142602,
        51138264,
        51137847,
        51142810,
        51141169,
        51139404,
        51138855,
        51137802,
        51140865,
        51142130,
        51139342,
        51138162,
        51139778,
        51139519,
        51137916,
        51138483,
        51138966,
        51137587,
        51137873,
        51138436,
        51138399,
        51138958,
        51141488,
        51143409,
        51140277,
        51140070,
        51141752,
        51137859
      ],
      "score": 754,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;river_ai_inc&#x2F;status&#x2F;2138699338805301254\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;river_ai_inc&#x2F;status&#x2F;2138699338805301254</a>",
      "time": 1798742142,
      "title": "River-1-Base: 2.66T-parameter open-weight model",
      "type": "story",
      "url": "https://river.ai/river-1-base"
    },
    {
      "by": "momentmaker",
      "descendants": 0,
      "id": 51139122,
      "kids": [
        51143399
      ],
      "score": 45,
      "time": 1798753037,
      "title": "Squid reveal a different evolutionary route to complex nervous systems",
      "type": "story",
      "url": "https://scitechdaily.com/squid-are-breaking-the-rules-of-how-brains-grow/"
    },
    {
      "by": "Curiositry",
      "descendants": 4,
      "id": 51142878,
      "kids": [
        51143262,
        51143129
      ],
      "score": 31,
      "time": 1798777733,
      "title": "The Joy of Kintsugi",
      "type": "story",
      "url": "https://www.autodidacts.io/the-joy-of-kintsugi/"
    },
    {
      "by": "saikatsg",
      "descendants": 4,
      "id": 51136895,
      "kids": [
        51143516,
        51143282,
        51143460
      ],
      "score": 48,
      "time": 1798742168,
      "title": "Bliss lies on the other side of boredom",
      "type": "story",
      "url": "https://www.henrikkarlsson.xyz/p/boredom"
    },
    {
      "by": "saaaaaam",
      "descendants": 601,
      "id": 51134890,
      "kids": [
        51130552,
        51142488,
        51130197,
        51134291,
        51132581,
        51131465,
        51143371,
        51142474,
        51142391,
        51136786,
        51143293,
        51132788,
        51131429,
        51130618,
        51135309,
        51130622,
        51142628,
        51135310,
        51142714,
        51137422,
        51130564,
        51131047,
        51134207,
        51132139,
        51138829,
        51132070,
        51132197,
        51133920,
        51136462,
        51142299,
        51138223,
        51138245,
        51138411,
        51142243,
        51142698,
        51142508,
        51142416,
        51131531,
        51131957,
        51142103,
        51137087,
        51133835,
        51131021,
        51142713,
        51142657,
        51137575,
        51131444,
        51142598,
        51131598,
        51142549,
        51130820,
        51131790,
        51136949,
        51134562,
        51139704,
        51142343,
        51138027,
        51134891,
        51142188,
        51139859,
        51132691,
        51131269,
        51132425,
        51142398,
        51131543,
        51131962,
        51131718,
        51134708,
        51130912,
        51133573,
        51140691,
        51137465,
        51137427,
        51133503,
        51142678,
        51136347,
        51142427,
        51142523,
        51140447,
        51130638,
        51139177,
        51130931,
        51131844,
        51131725,
        51132491,
        51142525,
        51130886,
        51142560,
        51131415,
        51137303,
        51142845,
        51131640,
        51132068,
        51131372,
        51130636,
        51131058,
        51133387,
        51137981,
        51130656,
        51130723,
        51130933,
        51136999,
        51131365,
        51132597,
        51137470,
        51135314,
        51138024,
        51130704,
        51136470,
        51132533,
        51135615,
        51134077,
        51133919,
        51133854,
        51133789,
        51132553,
        51132193,
        51138542,
        51142500,
        51132032,
        51133381,
        51131223,
        51130717,
        51132742,
        51131160,
        51130860,
        51136585,
        51136453,
        51135387,
        51130650,
        51142699,
        51136013,
        51143047,
        51139914,
        51133334,
        51137400,
        51137066,
        51143016,
        51132644,
        51142221,
        51131480,
        51132646,
        51131935,
        51131905,
        51131303,
        51130713,
        51130567,
        51130691
      ],
      "score": 802,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;DavidRBellamy&#x2F;status&#x2F;2138458339247833340\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;DavidRBellamy&#x2F;status&#x2F;2138458339247833340</a><p><i>Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain</i>:<p><a href=\"https:&#x2F;&#x2F;www.tomshardware.com&#x2F;tech-industry&#x2F;cyber-security&#x2F;claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers\" rel=\"nofollow\">https:&#x2F;&#x2F;www.tomshardware.com&#x2F;tech-industry&#x2F;cyber-security&#x2F;cl...</a><p><i>Chat titles and location data erroneously shared with fraud prevention provider</i>:<p><a href=\"https:&#x2F;&#x2F;support.claude.com&#x2F;en&#x2F;articles&#x2F;19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider\" rel=\"nofollow\">https:&#x2F;&#x2F;support.claude.com&#x2F;en&#x2F;articles&#x2F;19350237-chat-titles-...</a>",
      "time": 1798734144,
      "title": "Claude Sift Beacon Evidence",
      "type": "story",
      "url": "https://github.com/DavidBellamy/claude-sift-beacon-evidence"
    },
    {
      "by": "davecheney",
      "descendants": 2,
      "id": 51124141,
      "kids": [
        51143376,
        51143503
      ],
      "score": 19,
      "time": 1798663454,
      "title": "TinyGo on a Macintosh Plus",
      "type": "story",
      "url": "https://dave.cheney.net/tinygo-m68k/"
    },
    {
      "by": "downbad_",
      "descendants": 20,
      "id": 51133319,
      "kids": [
        51143322,
        51143345,
        51143169,
        51143286,
        51143416,
        51143369,
        51143155,
        51143440,
        51143132
      ],
      "score": 51,
      "time": 1798727765,
      "title": "Brain scans show children with ADHD fall into 2 opposite neurological profiles",
      "type": "story",
      "url": "https://www.sciencealert.com/brain-scans-suggest-children-with-adhd-actually-fall-into-2-opposite-neurological-profiles"
    },
    {
      "by": "holler",
      "descendants": 50,
      "id": 51137210,
      "kids": [
        51143563,
        51137611,
        51143117,
        51138481,
        51143035,
        51143074,
        51143154,
        51143126,
        51138549,
        51143367,
        51143059,
        51136307,
        51143454,
        51142907,
        51143424,
        51143352,
        51143246,
        51143479,
        51141967,
        51142887
      ],
      "score": 62,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;Tesla&#x2F;status&#x2F;2138675713834365309\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;Tesla&#x2F;status&#x2F;2138675713834365309</a>",
      "time": 1798743602,
      "title": "Optimus Gen 3 plays soccer [video]",
      "type": "story",
      "url": "https://www.youtube.com/watch?v=QdqXwaX1sqg"
    },
    {
      "by": "whythismatters",
      "descendants": 41,
      "id": 51139625,
      "kids": [
        51141200,
        51140554,
        51140658,
        51139947,
        51140076,
        51139856,
        51140934,
        51140192,
        51141553,
        51141444,
        51140336,
        51142978,
        51140745,
        51140014
      ],
      "score": 143,
      "text": "The list is at <a href=\"https:&#x2F;&#x2F;historyproblems.com&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;historyproblems.com&#x2F;</a>",
      "time": 1798756114,
      "title": "Open Problems in History",
      "type": "story",
      "url": "https://historyproblems.com/about"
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
Request error: Request failed with status code 404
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
      "by": "rzk",
      "descendants": 30,
      "id": 51137492,
      "kids": [
        51143443,
        51137614,
        51143423,
        51143394,
        51143067,
        51143470,
        51143098
      ],
      "score": 193,
      "time": 1798744742,
      "title": "The Last Shelf – A Project to Decentralize Anna's Archive",
      "type": "story",
      "url": "https://thelastshelf.org/"
    },
    {
      "by": "jasondavies",
      "descendants": 183,
      "id": 51136885,
      "kids": [
        51139740,
        51143498,
        51138019,
        51142602,
        51138264,
        51137847,
        51142810,
        51141169,
        51139404,
        51138855,
        51137802,
        51140865,
        51142130,
        51139342,
        51138162,
        51139778,
        51139519,
        51137916,
        51138483,
        51138966,
        51137587,
        51137873,
        51138436,
        51138399,
        51138958,
        51141488,
        51143409,
        51140277,
        51140070,
        51141752,
        51137859
      ],
      "score": 754,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;river_ai_inc&#x2F;status&#x2F;2138699338805301254\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;river_ai_inc&#x2F;status&#x2F;2138699338805301254</a>",
      "time": 1798742142,
      "title": "River-1-Base: 2.66T-parameter open-weight model",
      "type": "story",
      "url": "https://river.ai/river-1-base"
    },
    {
      "by": "momentmaker",
      "descendants": 0,
      "id": 51139122,
      "kids": [
        51143399
      ],
      "score": 45,
      "time": 1798753037,
      "title": "Squid reveal a different evolutionary route to complex nervous systems",
      "type": "story",
      "url": "https://scitechdaily.com/squid-are-breaking-the-rules-of-how-brains-grow/"
    },
    {
      "by": "Curiositry",
      "descendants": 4,
      "id": 51142878,
      "kids": [
        51143262,
        51143129
      ],
      "score": 31,
      "time": 1798777733,
      "title": "The Joy of Kintsugi",
      "type": "story",
      "url": "https://www.autodidacts.io/the-joy-of-kintsugi/"
    },
    {
      "by": "saikatsg",
      "descendants": 4,
      "id": 51136895,
      "kids": [
        51143516,
        51143282,
        51143460
      ],
      "score": 48,
      "time": 1798742168,
      "title": "Bliss lies on the other side of boredom",
      "type": "story",
      "url": "https://www.henrikkarlsson.xyz/p/boredom"
    },
    {
      "by": "saaaaaam",
      "descendants": 601,
      "id": 51134890,
      "kids": [
        51130552,
        51142488,
        51130197,
        51134291,
        51132581,
        51131465,
        51143371,
        51142474,
        51142391,
        51136786,
        51143293,
        51132788,
        51131429,
        51130618,
        51135309,
        51130622,
        51142628,
        51135310,
        51142714,
        51137422,
        51130564,
        51131047,
        51134207,
        51132139,
        51138829,
        51132070,
        51132197,
        51133920,
        51136462,
        51142299,
        51138223,
        51138245,
        51138411,
        51142243,
        51142698,
        51142508,
        51142416,
        51131531,
        51131957,
        51142103,
        51137087,
        51133835,
        51131021,
        51142713,
        51142657,
        51137575,
        51131444,
        51142598,
        51131598,
        51142549,
        51130820,
        51131790,
        51136949,
        51134562,
        51139704,
        51142343,
        51138027,
        51134891,
        51142188,
        51139859,
        51132691,
        51131269,
        51132425,
        51142398,
        51131543,
        51131962,
        51131718,
        51134708,
        51130912,
        51133573,
        51140691,
        51137465,
        51137427,
        51133503,
        51142678,
        51136347,
        51142427,
        51142523,
        51140447,
        51130638,
        51139177,
        51130931,
        51131844,
        51131725,
        51132491,
        51142525,
        51130886,
        51142560,
        51131415,
        51137303,
        51142845,
        51131640,
        51132068,
        51131372,
        51130636,
        51131058,
        51133387,
        51137981,
        51130656,
        51130723,
        51130933,
        51136999,
        51131365,
        51132597,
        51137470,
        51135314,
        51138024,
        51130704,
        51136470,
        51132533,
        51135615,
        51134077,
        51133919,
        51133854,
        51133789,
        51132553,
        51132193,
        51138542,
        51142500,
        51132032,
        51133381,
        51131223,
        51130717,
        51132742,
        51131160,
        51130860,
        51136585,
        51136453,
        51135387,
        51130650,
        51142699,
        51136013,
        51143047,
        51139914,
        51133334,
        51137400,
        51137066,
        51143016,
        51132644,
        51142221,
        51131480,
        51132646,
        51131935,
        51131905,
        51131303,
        51130713,
        51130567,
        51130691
      ],
      "score": 802,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;DavidRBellamy&#x2F;status&#x2F;2138458339247833340\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;DavidRBellamy&#x2F;status&#x2F;2138458339247833340</a><p><i>Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain</i>:<p><a href=\"https:&#x2F;&#x2F;www.tomshardware.com&#x2F;tech-industry&#x2F;cyber-security&#x2F;claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers\" rel=\"nofollow\">https:&#x2F;&#x2F;www.tomshardware.com&#x2F;tech-industry&#x2F;cyber-security&#x2F;cl...</a><p><i>Chat titles and location data erroneously shared with fraud prevention provider</i>:<p><a href=\"https:&#x2F;&#x2F;support.claude.com&#x2F;en&#x2F;articles&#x2F;19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider\" rel=\"nofollow\">https:&#x2F;&#x2F;support.claude.com&#x2F;en&#x2F;articles&#x2F;19350237-chat-titles-...</a>",
      "time": 1798734144,
      "title": "Claude Sift Beacon Evidence",
      "type": "story",
      "url": "https://github.com/DavidBellamy/claude-sift-beacon-evidence"
    },
    {
      "by": "davecheney",
      "descendants": 2,
      "id": 51124141,
      "kids": [
        51143376,
        51143503
      ],
      "score": 19,
      "time": 1798663454,
      "title": "TinyGo on a Macintosh Plus",
      "type": "story",
      "url": "https://dave.cheney.net/tinygo-m68k/"
    },
    {
      "by": "downbad_",
      "descendants": 20,
      "id": 51133319,
      "kids": [
        51143322,
        51143345,
        51143169,
        51143286,
        51143416,
        51143369,
        51143155,
        51143440,
        51143132
      ],
      "score": 51,
      "time": 1798727765,
      "title": "Brain scans show children with ADHD fall into 2 opposite neurological profiles",
      "type": "story",
      "url": "https://www.sciencealert.com/brain-scans-suggest-children-with-adhd-actually-fall-into-2-opposite-neurological-profiles"
    },
    {
      "by": "holler",
      "descendants": 50,
      "id": 51137210,
      "kids": [
        51143563,
        51137611,
        51143117,
        51138481,
        51143035,
        51143074,
        51143154,
        51143126,
        51138549,
        51143367,
        51143059,
        51136307,
        51143454,
        51142907,
        51143424,
        51143352,
        51143246,
        51143479,
        51141967,
        51142887
      ],
      "score": 62,
      "text": "<a href=\"https:&#x2F;&#x2F;x.com&#x2F;Tesla&#x2F;status&#x2F;2138675713834365309\" rel=\"nofollow\">https:&#x2F;&#x2F;x.com&#x2F;Tesla&#x2F;status&#x2F;2138675713834365309</a>",
      "time": 1798743602,
      "title": "Optimus Gen 3 plays soccer [video]",
      "type": "story",
      "url": "https://www.youtube.com/watch?v=QdqXwaX1sqg"
    },
    {
      "by": "whythismatters",
      "descendants": 41,
      "id": 51139625,
      "kids": [
        51141200,
        51140554,
        51140658,
        51139947,
        51140076,
        51139856,
        51140934,
        51140192,
        51141553,
        51141444,
        51140336,
        51142978,
        51140745,
        51140014
      ],
      "score": 143,
      "text": "The list is at <a href=\"https:&#x2F;&#x2F;historyproblems.com&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;historyproblems.com&#x2F;</a>",
      "time": 1798756114,
      "title": "Open Problems in History",
      "type": "story",
      "url": "https://historyproblems.com/about"
    },
    {
      "by": "photofold3d",
      "descendants": 0,
      "id": 51143447,
      "kids": [
        51143448
      ],
      "score": 4,
      "text": "Hey Hacker News community, I just thought I&#x27;d share a fun project with you guys that I made for myself.<p>Try me here: <a href=\"https:&#x2F;&#x2F;henrygetz.github.io&#x2F;PhotoBomb3D&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;henrygetz.github.io&#x2F;PhotoBomb3D&#x2F;</a><p>I&#x27;ve always loved making origami water bombs, and so for Christmas this year at a white elephant gift exchange, I used AI to turn a friend of mine&#x27;s head into a cube map, and then an origami water bomb. Since nothing online had a high-quality, easy way to do this, I applied agentic engineering to create a solution.<p>I also made this project out of curiosity to see how well AI can do at understanding 3D objects like origami. It took a fair amount of time iterating with Antigravity and Gemini 4 Hydrogen Xhigh, running asynchronously for a combined 30 hours between check-ins. The orchestrator model I used was Gemini 4 Neon High, which also did a very good job giving design feedback and critique.<p>I included the cube map generation prompt in here as well because it actually took a fair amount of iteration to get right. I also added Minecraft block and head integration for fun, along with some folding animations in case you&#x27;ve never made one of these before, so it&#x27;s really easy. In addition, I added the ability for it to project out from HDRIs and textures of things like planets. It easily supports visualizing texture changes and seeing how they will look on the final folded model, which I found incredibly helpful for my own use case.<p>I&#x27;m really happy with how it turned out on both desktop and mobile. I hope it&#x27;s helpful and interesting to you, and I would love any comments or feedback you guys have!<p>Happy folding!<p>(yes this is a new account post, sorry! I&#x27;ve read a lot of posts and things in the past years, just never had a reason to create an account)",
      "time": 1798783227,
      "title": "Show HN: PhotoBomb3D – Print any image and fold it into a 3D cube",
      "type": "story",
      "url": "https://henrygetz.github.io/PhotoBomb3D/"
    },
    {
      "by": "jdoliner",
      "descendants": 630,
      "id": 51138528,
      "kids": [
        51138973,
        51139126,
        51138749,
        51138647,
        51138717,
        51140300,
        51138609,
        51140532,
        51139566,
        51140322,
        51143439,
        51138620,
        51138608,
        51138775,
        51138606,
        51138802,
        51139099,
        51138712,
        51139156,
        51138764,
        51138695,
        51140311,
        51139009,
        51143202,
        51138826,
        51143037,
        51139898,
        51138793,
        51138631,
        51139835,
        51141786,
        51143344,
        51140169,
        51139230,
        51141092,
        51139000,
        51139244,
        51138905,
        51139824,
        51138846,
        51142259,
        51139655,
        51141703,
        51138692,
        51140303,
        51140150,
        51138927,
        51138823,
        51138693,
        51138641,
        51138672,
        51138871,
        51138710,
        51138998,
        51138732,
        51140257,
        51140174,
        51138684,
        51141699,
        51138818,
        51140639,
        51140720,
        51139142,
        51139023,
        51138842,
        51139102,
        51141616,
        51140893,
        51140106,
        51138805,
        51139644,
        51139487,
        51138930,
        51138868,
        51138820,
        51138603,
        51139426,
        51143241,
        51138698,
        51139448,
        51139939,
        51142727,
        51139710,
        51139234,
        51142769,
        51142490,
        51138961,
        51142060,
        51142421,
        51139075,
        51139198,
        51139362,
        51138895,
        51138919,
        51139092,
        51138887,
        51139384,
        51140436
      ],
      "score": 884,
      "time": 1798749819,
      "title": "Grok 5",
      "type": "story",
      "url": "https://spacexsi.com/news/grok-5"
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
      "title": "I send HTML email, and you probably should, too",
      "url": "https://roblillack.net/write-html-email",
      "score": 40,
      "comments": 40,
      "tags": [
        "a11y",
        "email",
        "unix"
      ],
      "id": "xgv2np"
    },
    {
      "title": "The Mac I Want is Linux",
      "url": "https://ignorethecode.net/blog/2026/12/30/the_mac_i_want_is_linux/",
      "score": 31,
      "comments": 9,
      "tags": [
        "linux",
        "mac"
      ],
      "id": "ejjfrn"
    },
    {
      "title": "NetBSD with hardware 3d acceleration is working on the Wii U",
      "url": "https://mstdn.ca/@jmcneill/117878391142282560",
      "score": 31,
      "comments": 1,
      "tags": [
        "graphics",
        "netbsd"
      ],
      "id": "3lymhc"
    },
    {
      "title": "Sysadmins: Just use RSA-4096 and stop caring",
      "url": "https://just-use-rsa-4096-and-stop-caring.com/",
      "score": 31,
      "comments": 17,
      "tags": [
        "cryptography",
        "security"
      ],
      "id": "qudndk"
    },
    {
      "title": "Building a tiny proof checker",
      "url": "https://bernsteinbear.com/blog/tiny-proof/",
      "score": 34,
      "comments": 0,
      "tags": [
        "formalmethods"
      ],
      "id": "yapdmp"
    },
    {
      "title": "Please Do Not Install Code Generated By LLMs Into GNU Packages",
      "url": "https://www.gnu.org/philosophy/tentative-no-llm-code.html",
      "score": 47,
      "comments": 22,
      "tags": [
        "law"
      ],
      "id": "0fidy2"
    },
    {
      "title": "The Contract Is the DRM, or, That One Time I Was an Expert Witness",
      "url": "https://zyghost.com/articles/expert-witness.html",
      "score": 10,
      "comments": 3,
      "tags": [
        "compilers",
        "javascript",
        "law"
      ],
      "id": "z0phqc"
    },
    {
      "title": "ChatGPT Desktop uploads local code with training and analytics off",
      "url": "https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass",
      "score": 20,
      "comments": 4,
      "tags": [
        "security"
      ],
      "id": "wmwpyr"
    },
    {
      "title": "Maybe We're All A Bit Liable?",
      "url": "https://leejo.github.io/2026/12/31/liability/",
      "score": 28,
      "comments": 4,
      "tags": [
        "security"
      ],
      "id": "0sdx8h"
    },
    {
      "title": "Lobsters Interview with Doug Moen",
      "url": "https://alexalejandre.com/interviews/doug-moen/",
      "score": 25,
      "comments": 6,
      "tags": [
        "interview",
        "person"
      ],
      "id": "szojpw"
    }
  ]
}
```

