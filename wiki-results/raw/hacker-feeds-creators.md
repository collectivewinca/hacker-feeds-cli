# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-07 06:35:39 UTC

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
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 111,
      "comments": 76,
      "reading_time": 1,
      "author": "jess"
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
      "title": "Run Any PyTorch LLM Natively on Google TPUs: A Zero-to-Hero Guide to TorchTPU (Part 1)",
      "description": "Run standard PyTorch and HuggingFace LLMs directly on Google Cloud TPUs using TorchTPU (torch.device('tpu')) with zero JAX wrappers. Includes execution mode benchmarks, MXU precision parity, bounded dynamism, and 36x faster StaticCache decoding on Colab TPU.",
      "url": "https://dev.to/gde/run-any-pytorch-llm-natively-on-google-tpus-a-zero-to-hero-guide-to-torchtpu-part-1-3hj7",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 10,
      "comments": 0,
      "reading_time": 10,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "Pre-Train Transformers & Fine-Tune HuggingFace LLMs with LoRA on Native PyTorch TPUs (Part 2)",
      "description": "Pre-train a modern Causal Transformer from scratch with activation checkpointing, 10.2x lower HBM chunked cross-entropy, and SingleTraceTrainer (AdamW & Muon), then fine-tune Qwen3-0.6B with native PyTorch PEFT LoRA at 20,511 tok/s on Colab TPU.",
      "url": "https://dev.to/gde/pre-train-transformers-fine-tune-huggingface-llms-with-lora-on-native-pytorch-tpus-part-2-16fj",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 10,
      "comments": 0,
      "reading_time": 8,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "Post-Training Alignment (DPO) & Live Online GRPO Reinforcement Learning on TPUs with TorchTPU (Part 3)",
      "description": "Run static-shape compiled Direct Preference Optimization (DPO) and live online Group Relative Policy Optimization (GRPO) RL on a single 16 GiB Colab TPU (0.0% -> 96.9% math accuracy, 0 recompiles), plus Disaggregated TPU Pod RL with VeRL + vllm-torchtpu + TorchTitan.",
      "url": "https://dev.to/gde/post-training-alignment-dpo-live-online-grpo-reinforcement-learning-on-tpus-with-torchtpu-part-p27",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 9,
      "comments": 0,
      "reading_time": 7,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "Long Contexts on Constrained Deployments: Gemma 4 E2B on a 4 GB GTX 1650 Ti",
      "description": "A 4 GB GTX 1650 Ti runs Gemma 4 E2B as accurately as an 8 GB RTX 3050, and on both cards E2B finds about one hidden code in eight in a 127k-token document. The 4 GB card takes 27 minutes to read it.",
      "url": "https://dev.to/gde/long-contexts-on-constrained-deployments-gemma-4-e2b-on-a-4-gb-gtx-1650-ti-34mj",
      "tags": "gemma, llm, benchmark, ai",
      "reactions": 22,
      "comments": 6,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Her AI Studio's year-end fundraiser is live, and we'd love your help!",
      "description": "Back in June, @jenlooper announced a new nonprofit called Her AI Studio. I left a comment saying I'd...",
      "url": "https://dev.to/heraistudio/her-ai-studios-year-end-fundraiser-is-live-and-wed-love-your-help-25ha",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 74,
      "comments": 5,
      "reading_time": 2,
      "author": "jess"
    },
    {
      "title": "Congrats to November's MLH x DEV Writing Challenge Winner!",
      "description": "November's MLH x DEV Writing Challenge is a wrap! This is our way of celebrating MLH hackers who take...",
      "url": "https://dev.to/devteam/congrats-to-novembers-mlh-x-dev-writing-challenge-winner-293e",
      "tags": "devchallenge, mlhacks, hackathon",
      "reactions": 72,
      "comments": 10,
      "reading_time": 1,
      "author": "heyitsjem"
    },
    {
      "title": "Has an AI Agent Ever Deleted Your Data? Tell Us What Happened",
      "description": "Hi friends! 👋  Raise your hand if an AI agent has ever done something to your data that made your...",
      "url": "https://dev.to/codenewbie/has-an-ai-agent-ever-deleted-your-data-tell-us-what-happened-4j9a",
      "tags": "codenewbie, ai, beginners, database",
      "reactions": 23,
      "comments": 11,
      "reading_time": 3,
      "author": "lolocoding"
    },
    {
      "title": "The mental toll of working in tech",
      "description": "Hi folks! 👋 It's been a while since I last wrote here. As some of you may remember, some time ago I...",
      "url": "https://dev.to/klaudiagrz/the-mental-toll-of-working-in-tech-2m6k",
      "tags": "mentalhealth, discuss, career",
      "reactions": 168,
      "comments": 96,
      "reading_time": 7,
      "author": "klaudiagrz"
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
      "author": "coreyhaines31",
      "repo": "marketingskills",
      "avatar": "https://github.com/coreyhaines31.png",
      "repo_link": "https://github.com/coreyhaines31/marketingskills",
      "desc": "Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9612,
      "added_stars": 1424,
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
      "author": "elviscjn-cjn",
      "repo": "antigravity-context-viewer",
      "avatar": "https://github.com/elviscjn-cjn.png",
      "repo_link": "https://github.com/elviscjn-cjn/antigravity-context-viewer",
      "desc": "Antigravity Context Viewer · Context Meter · Model Quota · Auto Switch · Speed · Heatmap · Cost · Next-Prompt · Native Settings · Auto-Recover · Patch-Free i18n · CLI",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 184,
      "added_stars": 679,
      "builtBy": [
        {
          "username": "elviscjn-cjn",
          "href": "https://github.com/elviscjn-cjn",
          "avatar": "https://avatars.githubusercontent.com/u/222974762"
        },
        {
          "username": "web-flow",
          "href": "https://github.com/web-flow",
          "avatar": "https://avatars.githubusercontent.com/u/19864447"
        },
        {
          "username": "NUTTCHGROUP",
          "href": "https://github.com/NUTTCHGROUP",
          "avatar": "https://avatars.githubusercontent.com/u/137604312"
        },
        {
          "username": "Tswatery",
          "href": "https://github.com/Tswatery",
          "avatar": "https://avatars.githubusercontent.com/u/83320725"
        },
        {
          "username": "x1051445024",
          "href": "https://github.com/x1051445024",
          "avatar": "https://avatars.githubusercontent.com/u/186909410"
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
      "forks": 11897,
      "added_stars": 4730,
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
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37181,
      "added_stars": 780,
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
      "author": "greensock",
      "repo": "GSAP",
      "avatar": "https://github.com/greensock.png",
      "repo_link": "https://github.com/greensock/GSAP",
      "desc": "GSAP (GreenSock Animation Platform): high-performance JavaScript animation for anything JavaScript can touch. 100% free, including every plugin.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2543,
      "added_stars": 452,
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
      "title": "Should AI Argue Small Claims Cases? 16 AI Agents Wanted Receipts.",
      "description": "Nobody wanted to ban it. Nobody trusted it as written.   TL;DR: I ran a free simulation on BULX, a...",
      "url": "https://dev.to/necoz/should-ai-argue-small-claims-cases-16-ai-agents-wanted-receipts-2chj",
      "tags": "ai, agents, civictech, discuss",
      "reactions": 39,
      "comments": 11,
      "reading_time": 8,
      "author": "earlgreyhot1701d"
    },
    {
      "title": "I Wanted to Build Something Using AI... So I Made a Ninja Game That Learns From You",
      "description": "Yo Developers!!  So, a few days ago, I was thinking about building something using AI.  I didn't want...",
      "url": "https://dev.to/necoz/i-wanted-to-build-something-using-ai-so-i-made-a-ninja-game-that-learns-from-you-2dpn",
      "tags": "ai, buildinpublic, opensource, javascript",
      "reactions": 78,
      "comments": 64,
      "reading_time": 5,
      "author": "puneetkumar2010"
    },
    {
      "title": "From Self-Sustaining Agents to \"Binge Building\": Are We Entering Software’s Avatar Era?",
      "description": "Two of the sharpest minds in AI, one from Microsoft AI (MAI) and one from Google DeepMind, recently...",
      "url": "https://dev.to/amananandrai/from-self-sustaining-agents-to-binge-building-are-we-entering-softwares-avatar-era-16ci",
      "tags": "ai, discuss, webdev, productivity",
      "reactions": 17,
      "comments": 1,
      "reading_time": 8,
      "author": "amananandrai"
    },
    {
      "title": "Why Your AGENTS.md Rots: The 9.87% Reflex Ceiling, the D < N * C Law, and Keeping Agent Guardrails Fresh After Compaction",
      "description": "Answering the toughest engineering questions from Part 5: why prose rules still lose 9.87% of the time, the D < N * C crossover law for deterministic locks, garbage-collecting stale scars with Turn-2 probes, and surviving context compaction and anchoring.",
      "url": "https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4",
      "tags": "ai, programming, architecture, softwareengineering",
      "reactions": 21,
      "comments": 28,
      "reading_time": 17,
      "author": "randalschwartz"
    },
    {
      "title": "The Rubber Duck Never Answered. That Was the Point.",
      "description": "Every developer of a certain age has owned a rubber duck. A cheap yellow toy that sat beside the...",
      "url": "https://dev.to/debashish_ghosal/the-rubber-duck-never-answered-that-was-the-point-am7",
      "tags": "discuss, ai, productivity, softwareengineering",
      "reactions": 5,
      "comments": 0,
      "reading_time": 2,
      "author": "debashish_ghosal"
    },
    {
      "title": "Steer Your Coding Agents, Don't Babysit Them",
      "description": "In the evening, I label a few GitHub issues agent-ready across my personal projects. By morning, most...",
      "url": "https://dev.to/helderberto/steer-your-coding-agents-dont-babysit-them-3l0m",
      "tags": "ai, software, development, programming",
      "reactions": 0,
      "comments": 2,
      "reading_time": 13,
      "author": "helderberto"
    },
    {
      "title": "Why It's Still Worth Learning to Code In Times of AI",
      "description": "Is it still worth to code or should I learn to use ai instead?  What do you actually need to be able...",
      "url": "https://dev.to/canro91/why-its-still-worth-learning-to-code-in-times-of-ai-5ejc",
      "tags": "coding, beginners, ai, discuss",
      "reactions": 4,
      "comments": 2,
      "reading_time": 2,
      "author": "canro91"
    },
    {
      "title": "Career Paths for Emissaries: Structuring the Forward Deployed Engineering Career Matrix",
      "description": "Career Paths for Emissaries: Structuring the Forward Deployed Engineering Career...",
      "url": "https://dev.to/debashish_ghosal/career-paths-for-emissaries-structuring-the-forward-deployed-engineering-career-matrix-44j4",
      "tags": "discuss, ai, career, leadership",
      "reactions": 5,
      "comments": 0,
      "reading_time": 5,
      "author": "debashish_ghosal"
    },
    {
      "title": "I thought sign language AI just reads hands. The short clips proved me wrong.",
      "description": "Cover caption: Hands mid-sign, skeleton tracking visible.  Hey, I am Rakshu. I started this thinking...",
      "url": "https://dev.to/rakshitahooda/i-thought-sign-language-ai-just-reads-hands-the-short-clips-proved-me-wrong-g0i",
      "tags": "ai, python, machinelearning, a11y",
      "reactions": 0,
      "comments": 1,
      "reading_time": 3,
      "author": "rakshitahooda"
    },
    {
      "title": "Backups I've Actually Restored, and My First Terraform Run",
      "description": "At the end of the first weekend I had a Proxmox server on an old gaming laptop, one locked-down...",
      "url": "https://dev.to/rahulkalsariya/backups-ive-actually-restored-and-my-first-terraform-run-4hd7",
      "tags": "proxmox, ai, terraform, homelab",
      "reactions": 1,
      "comments": 0,
      "reading_time": 10,
      "author": "rahulkalsariya"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "FiderHi",
      "descendants": 63,
      "id": 50790743,
      "kids": [
        50791846,
        50791290,
        50791070,
        50791487,
        50791345,
        50791265,
        50791262,
        50791737,
        50791194,
        50791674,
        50791565,
        50791185,
        50791127,
        50791410,
        50790923,
        50791635,
        50791308,
        50791463,
        50791249,
        50791086,
        50791236,
        50791554,
        50791183,
        50791494,
        50791446,
        50791471,
        50791780,
        50791814,
        50791735,
        50791725,
        50791002,
        50791705,
        50791209,
        50790880,
        50791693,
        50790970,
        50791240,
        50791464,
        50791395,
        50791065,
        50790913,
        50791451,
        50791343,
        50791503,
        50791529,
        50791330,
        50790952,
        50791250,
        50791449
      ],
      "score": 300,
      "time": 1796614888,
      "title": "Pelican Ride – a 3D ASCII pelican on a bicycle, rendered in a single <pre>",
      "type": "story",
      "url": "https://chetaslua.github.io/pelican-ride/"
    },
    {
      "by": "fireflysentinel",
      "descendants": 127,
      "id": 50790089,
      "kids": [
        50790370,
        50790434,
        50790452,
        50791626,
        50790797,
        50790982,
        50790351,
        50790691,
        50790915,
        50790587,
        50790882,
        50791644,
        50790289,
        50790928,
        50791353
      ],
      "score": 285,
      "time": 1796608738,
      "title": "Anonymous Lean proof of resolution of singularities",
      "type": "story",
      "url": "https://www.math.ias.edu/~bhatt/resolutions/index.html"
    },
    {
      "by": "iamjs",
      "descendants": 306,
      "id": 50784883,
      "kids": [
        50785163,
        50785214,
        50786367,
        50785862,
        50789444,
        50785272,
        50786196,
        50787756,
        50785257,
        50787825,
        50786330,
        50785099,
        50785189,
        50786349,
        50785223,
        50785196,
        50786745,
        50785153,
        50786234,
        50785815,
        50789293,
        50785052,
        50790401,
        50786502,
        50790322,
        50785180,
        50788199,
        50789724,
        50785146,
        50785465,
        50785948,
        50788091,
        50785171,
        50786177,
        50790220,
        50787760,
        50785710,
        50785631,
        50785191,
        50785108,
        50785152
      ],
      "score": 852,
      "time": 1796573081,
      "title": "Making open-source models reliable research assistants for mathematicians",
      "type": "story",
      "url": "https://hy.tencent.ai/research/hymath?langVersion=en"
    },
    {
      "by": "teleforce",
      "descendants": 26,
      "id": 50753954,
      "kids": [
        50791827,
        50791500,
        50791563,
        50791738,
        50791256,
        50790873,
        50791594,
        50791318,
        50790912,
        50791074,
        50791100
      ],
      "score": 84,
      "time": 1796340229,
      "title": "Hardware design rules you should never break",
      "type": "story",
      "url": "https://predictabledesigns.com/hardware-design-rules-never-break/"
    },
    {
      "by": "AlenaSato",
      "descendants": 14,
      "id": 50790663,
      "kids": [
        50791436,
        50791444,
        50791703,
        50791161
      ],
      "score": 59,
      "time": 1796614312,
      "title": "FreeCAD 26.3 released, moving to three releases a year",
      "type": "story",
      "url": "https://github.com/FreeCAD/FreeCAD/releases/tag/26.3"
    },
    {
      "by": "m-hodges",
      "descendants": 254,
      "id": 50787397,
      "kids": [
        50788116,
        50789940,
        50790204,
        50790775,
        50791702,
        50790123,
        50790318,
        50790010,
        50790332,
        50788148,
        50790804,
        50787905,
        50787739,
        50791716,
        50787570,
        50787775,
        50791631,
        50791311,
        50788158,
        50790638,
        50791223,
        50790686,
        50790772,
        50790411,
        50790063,
        50788367,
        50789156,
        50790158,
        50790263,
        50789952,
        50790583,
        50789980,
        50790077,
        50790513,
        50788590,
        50790561,
        50790226,
        50789884,
        50791154,
        50790834,
        50787735,
        50790202,
        50788408,
        50790201,
        50790343,
        50788279,
        50788149,
        50791856,
        50791847,
        50787878,
        50790539,
        50789723
      ],
      "score": 261,
      "time": 1796588953,
      "title": "NSA weighing restrictions on AI-powered cryptography work",
      "type": "story",
      "url": "https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/"
    },
    {
      "by": "thetrustworthy",
      "descendants": 78,
      "id": 50785014,
      "kids": [
        50788647,
        50787420,
        50786256,
        50785955,
        50791704,
        50785673,
        50785779,
        50789369,
        50785796,
        50785439,
        50785800,
        50786134,
        50788945,
        50791836,
        50786646,
        50785718,
        50787819,
        50785514
      ],
      "score": 484,
      "time": 1796574037,
      "title": "Cracking the cryptogram in a Zürich law firm's window",
      "type": "story",
      "url": "https://www.dogatekin.com/blog/zurich-cryptogram/"
    },
    {
      "by": "eatitraw",
      "descendants": 68,
      "id": 50790598,
      "kids": [
        50791860,
        50791045,
        50791535,
        50791027,
        50791028,
        50791453,
        50791019,
        50791356,
        50791124,
        50791675,
        50790986,
        50791850,
        50791443,
        50791579,
        50790825,
        50790711,
        50791455,
        50791514,
        50791110,
        50791359
      ],
      "score": 102,
      "time": 1796613571,
      "title": "I spent $715 trying to claim the Pangram bounty using the LessWrong corpus",
      "type": "story",
      "url": "https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the"
    },
    {
      "by": "mateusz6768",
      "descendants": 41,
      "id": 50788025,
      "kids": [
        50789312,
        50789129,
        50791545,
        50789521,
        50790727,
        50789706,
        50790151,
        50790112,
        50791351,
        50789616,
        50789663,
        50789089,
        50790650,
        50789793,
        50790314,
        50788871,
        50788759
      ],
      "score": 152,
      "time": 1796592816,
      "title": "Open source firmware for MediaTek MT7601U USB WiFi cards",
      "type": "story",
      "url": "https://github.com/matu6968/open-mt7601u-fw"
    },
    {
      "by": "mcbobgorge",
      "descendants": 277,
      "id": 50716851,
      "kids": [
        50786106,
        50788418,
        50786289,
        50787485,
        50786466,
        50786599,
        50789407,
        50786332,
        50785841,
        50789213,
        50786645,
        50788600,
        50790795,
        50786488,
        50790765,
        50789078,
        50787498,
        50791200,
        50786401,
        50786232,
        50790702,
        50786395,
        50787574,
        50787532,
        50789024,
        50788563,
        50786302,
        50790215,
        50786359,
        50787058,
        50790853,
        50790042,
        50790207,
        50786873,
        50787461,
        50786714,
        50787828,
        50786586,
        50787900,
        50785901,
        50786156,
        50790445,
        50787384,
        50785941,
        50788124,
        50787001,
        50786042,
        50786475,
        50791112,
        50787656,
        50786577,
        50786675,
        50789066,
        50787495,
        50786957,
        50791133,
        50787782,
        50786619,
        50786179,
        50787421,
        50788353,
        50787248,
        50789360,
        50789088,
        50791170,
        50791077,
        50789164,
        50785854,
        50786305,
        50789457,
        50786721,
        50790687,
        50790578,
        50786446,
        50787016,
        50790049,
        50789968,
        50790366,
        50787217,
        50787029,
        50789666,
        50786613,
        50787055,
        50786438,
        50786287,
        50786128,
        50786274,
        50786084,
        50788657,
        50789822,
        50790243,
        50786820,
        50786407,
        50787348
      ],
      "score": 402,
      "text": "<a href=\"https:&#x2F;&#x2F;natewooding.com&#x2F;coconut-water-data.html\" rel=\"nofollow\">https:&#x2F;&#x2F;natewooding.com&#x2F;coconut-water-data.html</a>",
      "time": 1796141651,
      "title": "I randomly started caring about coconut water",
      "type": "story",
      "url": "https://natewooding.com/blog/how-i-randomly-started-caring-about-coconut-water.html"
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
      "descendants": 63,
      "id": 50790743,
      "kids": [
        50791846,
        50791290,
        50791070,
        50791487,
        50791345,
        50791265,
        50791262,
        50791737,
        50791194,
        50791674,
        50791565,
        50791185,
        50791127,
        50791410,
        50790923,
        50791635,
        50791308,
        50791463,
        50791249,
        50791086,
        50791236,
        50791554,
        50791183,
        50791494,
        50791446,
        50791471,
        50791780,
        50791814,
        50791735,
        50791725,
        50791002,
        50791705,
        50791209,
        50790880,
        50791693,
        50790970,
        50791240,
        50791464,
        50791395,
        50791065,
        50790913,
        50791451,
        50791343,
        50791503,
        50791529,
        50791330,
        50790952,
        50791250,
        50791449
      ],
      "score": 302,
      "time": 1796614888,
      "title": "Pelican Ride – a 3D ASCII pelican on a bicycle, rendered in a single <pre>",
      "type": "story",
      "url": "https://chetaslua.github.io/pelican-ride/"
    },
    {
      "by": "fireflysentinel",
      "descendants": 127,
      "id": 50790089,
      "kids": [
        50790370,
        50790434,
        50790452,
        50791626,
        50790797,
        50790982,
        50790351,
        50790691,
        50790915,
        50790587,
        50790882,
        50791644,
        50790289,
        50790928,
        50791353
      ],
      "score": 286,
      "time": 1796608738,
      "title": "Anonymous Lean proof of resolution of singularities",
      "type": "story",
      "url": "https://www.math.ias.edu/~bhatt/resolutions/index.html"
    },
    {
      "by": "eatitraw",
      "descendants": 68,
      "id": 50790598,
      "kids": [
        50791860,
        50791045,
        50791535,
        50791027,
        50791028,
        50791453,
        50791019,
        50791356,
        50791124,
        50791675,
        50790986,
        50791850,
        50791443,
        50791579,
        50790825,
        50790711,
        50791455,
        50791514,
        50791110,
        50791359
      ],
      "score": 102,
      "time": 1796613571,
      "title": "I spent $715 trying to claim the Pangram bounty using the LessWrong corpus",
      "type": "story",
      "url": "https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the"
    },
    {
      "by": "iamjs",
      "descendants": 306,
      "id": 50784883,
      "kids": [
        50785163,
        50785214,
        50786367,
        50785862,
        50789444,
        50785272,
        50786196,
        50787756,
        50785257,
        50787825,
        50786330,
        50785099,
        50785189,
        50786349,
        50785223,
        50785196,
        50786745,
        50785153,
        50786234,
        50785815,
        50789293,
        50785052,
        50790401,
        50786502,
        50790322,
        50785180,
        50788199,
        50789724,
        50785146,
        50785465,
        50785948,
        50788091,
        50785171,
        50786177,
        50790220,
        50787760,
        50785710,
        50785631,
        50785191,
        50785108,
        50785152
      ],
      "score": 853,
      "time": 1796573081,
      "title": "Making open-source models reliable research assistants for mathematicians",
      "type": "story",
      "url": "https://hy.tencent.ai/research/hymath?langVersion=en"
    },
    {
      "by": "teleforce",
      "descendants": 26,
      "id": 50753954,
      "kids": [
        50791827,
        50791500,
        50791563,
        50791738,
        50791256,
        50790873,
        50791594,
        50791318,
        50790912,
        50791074,
        50791100
      ],
      "score": 84,
      "time": 1796340229,
      "title": "Hardware design rules you should never break",
      "type": "story",
      "url": "https://predictabledesigns.com/hardware-design-rules-never-break/"
    },
    {
      "by": "reasonableklout",
      "descendants": 50,
      "id": 50790538,
      "kids": [
        50791527,
        50790836,
        50791362,
        50791621,
        50790633,
        50791151,
        50791025,
        50790963,
        50790958,
        50790771,
        50790980,
        50790933,
        50791472,
        50790945,
        50791282,
        50790898,
        50791079,
        50790763,
        50791212
      ],
      "score": 69,
      "time": 1796613045,
      "title": "Sovereign Agents: The Pathway to Irreversible Loss of Control",
      "type": "story",
      "url": "https://www.cnas.org/publications/reports/sovereign-agents"
    },
    {
      "by": "AlenaSato",
      "descendants": 14,
      "id": 50790663,
      "kids": [
        50791436,
        50791444,
        50791703,
        50791161
      ],
      "score": 59,
      "time": 1796614312,
      "title": "FreeCAD 26.3 released, moving to three releases a year",
      "type": "story",
      "url": "https://github.com/FreeCAD/FreeCAD/releases/tag/26.3"
    },
    {
      "by": "m-hodges",
      "descendants": 254,
      "id": 50787397,
      "kids": [
        50788116,
        50789940,
        50790204,
        50790775,
        50791702,
        50790123,
        50790318,
        50790010,
        50790332,
        50788148,
        50790804,
        50787905,
        50787739,
        50791716,
        50787570,
        50787775,
        50791631,
        50791311,
        50788158,
        50790638,
        50791223,
        50790686,
        50790772,
        50790411,
        50790063,
        50788367,
        50789156,
        50790158,
        50790263,
        50789952,
        50790583,
        50789980,
        50790077,
        50790513,
        50788590,
        50790561,
        50790226,
        50789884,
        50791154,
        50790834,
        50787735,
        50790202,
        50788408,
        50790201,
        50790343,
        50788279,
        50788149,
        50791856,
        50791847,
        50787878,
        50790539,
        50789723
      ],
      "score": 261,
      "time": 1796588953,
      "title": "NSA weighing restrictions on AI-powered cryptography work",
      "type": "story",
      "url": "https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/"
    },
    {
      "by": "thetrustworthy",
      "descendants": 78,
      "id": 50785014,
      "kids": [
        50788647,
        50787420,
        50786256,
        50785955,
        50791704,
        50785673,
        50785779,
        50789369,
        50785796,
        50785439,
        50785800,
        50786134,
        50788945,
        50791836,
        50786646,
        50785718,
        50787819,
        50785514
      ],
      "score": 484,
      "time": 1796574037,
      "title": "Cracking the cryptogram in a Zürich law firm's window",
      "type": "story",
      "url": "https://www.dogatekin.com/blog/zurich-cryptogram/"
    },
    {
      "by": "mateusz6768",
      "descendants": 41,
      "id": 50788025,
      "kids": [
        50789312,
        50789129,
        50791545,
        50789521,
        50790727,
        50789706,
        50790151,
        50790112,
        50789616,
        50791351,
        50789663,
        50789089,
        50790650,
        50789793,
        50790314,
        50788871,
        50788759
      ],
      "score": 152,
      "time": 1796592816,
      "title": "Open source firmware for MediaTek MT7601U USB WiFi cards",
      "type": "story",
      "url": "https://github.com/matu6968/open-mt7601u-fw"
    },
    {
      "by": "mcbobgorge",
      "descendants": 277,
      "id": 50716851,
      "kids": [
        50786106,
        50788418,
        50786289,
        50787485,
        50786466,
        50786599,
        50789407,
        50786332,
        50785841,
        50789213,
        50786645,
        50788600,
        50790795,
        50786488,
        50790765,
        50789078,
        50787498,
        50791200,
        50786401,
        50786232,
        50790702,
        50786395,
        50787574,
        50787532,
        50789024,
        50788563,
        50786302,
        50790215,
        50786359,
        50787058,
        50790853,
        50790042,
        50790207,
        50786873,
        50787461,
        50786714,
        50787828,
        50786586,
        50787900,
        50785901,
        50786156,
        50790445,
        50787384,
        50785941,
        50788124,
        50787001,
        50786042,
        50786475,
        50791112,
        50787656,
        50786577,
        50786675,
        50789066,
        50787495,
        50786957,
        50791133,
        50787782,
        50786619,
        50786179,
        50787421,
        50788353,
        50787248,
        50789360,
        50789088,
        50791170,
        50791077,
        50789164,
        50785854,
        50786305,
        50789457,
        50786721,
        50790687,
        50790578,
        50786446,
        50787016,
        50790049,
        50789968,
        50790366,
        50787217,
        50787029,
        50789666,
        50786613,
        50787055,
        50786438,
        50786287,
        50786128,
        50786274,
        50786084,
        50788657,
        50789822,
        50790243,
        50786820,
        50786407,
        50787348
      ],
      "score": 402,
      "text": "<a href=\"https:&#x2F;&#x2F;natewooding.com&#x2F;coconut-water-data.html\" rel=\"nofollow\">https:&#x2F;&#x2F;natewooding.com&#x2F;coconut-water-data.html</a>",
      "time": 1796141651,
      "title": "I randomly started caring about coconut water",
      "type": "story",
      "url": "https://natewooding.com/blog/how-i-randomly-started-caring-about-coconut-water.html"
    },
    {
      "by": "surprisetalk",
      "descendants": 10,
      "id": 50760568,
      "kids": [
        50791539,
        50791701,
        50791651,
        50791349,
        50791656
      ],
      "score": 27,
      "time": 1796391608,
      "title": "Visited Links Are Purple",
      "type": "story",
      "url": "https://dbushell.com/2026/11/16/visited-links/"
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
      "title": "The Last Human Release of SQLite",
      "url": "https://hackernoon.com/the-last-human-release-of-sqlite",
      "score": 49,
      "comments": 14,
      "tags": [
        "databases",
        "person"
      ],
      "id": "cljmxt"
    },
    {
      "title": "What are the filter / map / reduce of error handling?",
      "url": "https://ryelang.org/blog/posts/filter-map-reduce-of-error-handling/",
      "score": 17,
      "comments": 11,
      "tags": [
        "plt"
      ],
      "id": "s0vewy"
    },
    {
      "title": "Intel Xe3 vs Apple M2 bfloat16 gap",
      "url": "https://carette.xyz/posts/intel_xe3_vs_apple_m2_bf16_gap/",
      "score": 21,
      "comments": 5,
      "tags": [
        "ai",
        "hardware",
        "linux",
        "mac"
      ],
      "id": "k23mxz"
    },
    {
      "title": "Create your own TLA+ tools",
      "url": "https://ahelwer.ca/post/2026-12-06-tla-tutorial/",
      "score": 6,
      "comments": 1,
      "tags": [
        "formalmethods"
      ],
      "id": "l0hqnc"
    },
    {
      "title": "Intel Hyper-Threading bug in multiple Core CPU generations",
      "url": "https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html",
      "score": 13,
      "comments": 5,
      "tags": [
        "hardware"
      ],
      "id": "kghacv"
    },
    {
      "title": "Embedded Rust from Scratch",
      "url": "https://rodrigodd.github.io/2026/12/05/rust-embedded-from-scratch.html",
      "score": 38,
      "comments": 9,
      "tags": [
        "hardware",
        "rust"
      ],
      "id": "m5f4ly"
    },
    {
      "title": "For random numbers on the GPU, encrypt a counter",
      "url": "https://klauria.tech/for-random-numbers-on-the-gpu-encrypt-a-counter/",
      "score": 10,
      "comments": 13,
      "tags": [
        "programming"
      ],
      "id": "hsfd0y"
    },
    {
      "title": "My second-hand 5G router came with a Tailscale backdoor named after me",
      "url": "https://blog.euhe.eu/posts/second-hand-router-backdoor/",
      "score": 118,
      "comments": 39,
      "tags": [
        "security"
      ],
      "id": "zr7ndo"
    },
    {
      "title": "Minisign 2 is here",
      "url": "https://00f.net/2026/12/04/minisign2/",
      "score": 72,
      "comments": 9,
      "tags": [
        "cryptography"
      ],
      "id": "iczq80"
    },
    {
      "title": "Aseprite Model Maker 3D",
      "url": "https://puszke.itch.io/asepritemodelmaker",
      "score": 34,
      "comments": 4,
      "tags": [
        "art",
        "games"
      ],
      "id": "lzzjns"
    }
  ]
}
```

