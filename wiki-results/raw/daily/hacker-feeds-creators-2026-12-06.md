# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-06 06:24:41 UTC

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
      "reactions": 99,
      "comments": 60,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Her AI Studio's year-end fundraiser is live, and we'd love your help!",
      "description": "Back in June, @jenlooper announced a new nonprofit called Her AI Studio. I left a comment saying I'd...",
      "url": "https://dev.to/heraistudio/her-ai-studios-year-end-fundraiser-is-live-and-wed-love-your-help-25ha",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 73,
      "comments": 4,
      "reading_time": 2,
      "author": "jess"
    },
    {
      "title": "Congrats to November's MLH x DEV Writing Challenge Winner!",
      "description": "November's MLH x DEV Writing Challenge is a wrap! This is our way of celebrating MLH hackers who take...",
      "url": "https://dev.to/devteam/congrats-to-novembers-mlh-x-dev-writing-challenge-winner-293e",
      "tags": "devchallenge, mlhacks, hackathon",
      "reactions": 67,
      "comments": 7,
      "reading_time": 1,
      "author": "heyitsjem"
    },
    {
      "title": "Has an AI Agent Ever Deleted Your Data? Tell Us What Happened",
      "description": "Hi friends! 👋  Raise your hand if an AI agent has ever done something to your data that made your...",
      "url": "https://dev.to/codenewbie/has-an-ai-agent-ever-deleted-your-data-tell-us-what-happened-4j9a",
      "tags": "codenewbie, ai, beginners, database",
      "reactions": 23,
      "comments": 9,
      "reading_time": 3,
      "author": "lolocoding"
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
      "title": "Building AI Better and Building Better AI, One Cyberdeck at a Time",
      "description": "Hello, all! Been a while. There's a reason for that...I've been busy standing up a nonprofit! And...",
      "url": "https://dev.to/heraistudio/building-ai-better-and-building-better-ai-one-cyberdeck-at-a-time-1pnc",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 19,
      "comments": 1,
      "reading_time": 4,
      "author": "jenlooper"
    },
    {
      "title": "Take the DEV and MLH Developer Census for a chance to win a laptop 💻 🎊",
      "description": "We're bringing DEV and Major League Hacking (MLH) together for the Developer Census, and we're...",
      "url": "https://blog.mlh.com/take-the-dev-and-mlh-developer-census-for-a-chance-to-win-a-laptop-53k0",
      "tags": "discuss, data",
      "reactions": 17,
      "comments": 1,
      "reading_time": 3,
      "author": "matthewrevell"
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
      "author": "WhiskeySockets",
      "repo": "Baileys",
      "avatar": "https://github.com/WhiskeySockets.png",
      "repo_link": "https://github.com/WhiskeySockets/Baileys",
      "desc": "Socket-based TS/JavaScript API for WhatsApp Web",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3584,
      "added_stars": 112,
      "builtBy": [
        {
          "username": "adiwajshing",
          "href": "https://github.com/adiwajshing",
          "avatar": "https://avatars.githubusercontent.com/u/8328864"
        },
        {
          "username": "purpshell",
          "href": "https://github.com/purpshell",
          "avatar": "https://avatars.githubusercontent.com/u/52720753"
        },
        {
          "username": "jlucaso1",
          "href": "https://github.com/jlucaso1",
          "avatar": "https://avatars.githubusercontent.com/u/55464917"
        },
        {
          "username": "edgardmessias",
          "href": "https://github.com/edgardmessias",
          "avatar": "https://avatars.githubusercontent.com/u/1530997"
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
      "forks": 2536,
      "added_stars": 455,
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
      "author": "elviscjn-cjn",
      "repo": "antigravity-context-viewer",
      "avatar": "https://github.com/elviscjn-cjn.png",
      "repo_link": "https://github.com/elviscjn-cjn/antigravity-context-viewer",
      "desc": "Antigravity Context Viewer · Context Meter · Model Quota · Auto Switch · Speed · Heatmap · Cost · Next-Prompt · Native Settings · Auto-Recover · Patch-Free i18n · CLI",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 180,
      "added_stars": 781,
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
      "author": "yuaotian",
      "repo": "antigravity-proxy",
      "avatar": "https://github.com/yuaotian.png",
      "repo_link": "https://github.com/yuaotian/antigravity-proxy",
      "desc": "🚀 Transparent proxy injector for Antigravity. Force SOCKS5/HTTP proxy without TUN mode on Windows. | 专为 Antigravity 打造的免 TUN 强制代理工具，支持 DLL 注入与进程流量劫持。",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 416,
      "added_stars": 521,
      "builtBy": [
        {
          "username": "yuaotian",
          "href": "https://github.com/yuaotian",
          "avatar": "https://avatars.githubusercontent.com/u/50616060"
        },
        {
          "username": "Thankyou-Cheems",
          "href": "https://github.com/Thankyou-Cheems",
          "avatar": "https://avatars.githubusercontent.com/u/78412531"
        },
        {
          "username": "Sacilave",
          "href": "https://github.com/Sacilave",
          "avatar": "https://avatars.githubusercontent.com/u/68949948"
        },
        {
          "username": "xinxin8816",
          "href": "https://github.com/xinxin8816",
          "avatar": "https://avatars.githubusercontent.com/u/8501725"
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
      "forks": 11844,
      "added_stars": 4819,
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
      "forks": 37172,
      "added_stars": 798,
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
      "author": "coreyhaines31",
      "repo": "marketingskills",
      "avatar": "https://github.com/coreyhaines31.png",
      "repo_link": "https://github.com/coreyhaines31/marketingskills",
      "desc": "Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9563,
      "added_stars": 1433,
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
      "title": "Why Your AGENTS.md Rots: The 9.87% Reflex Ceiling, the D < N * C Law, and Keeping Agent Guardrails Fresh After Compaction",
      "description": "Answering the toughest engineering questions from Part 5: why prose rules still lose 9.87% of the time, the D < N * C crossover law for deterministic locks, garbage-collecting stale scars with Turn-2 probes, and surviving context compaction and anchoring.",
      "url": "https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4",
      "tags": "ai, programming, architecture, softwareengineering",
      "reactions": 15,
      "comments": 20,
      "reading_time": 17,
      "author": "randalschwartz"
    },
    {
      "title": "I Wanted to Build Something Using AI... So I Made a Ninja Game That Learns From You",
      "description": "Yo Developers!!  So, a few days ago, I was thinking about building something using AI.  I didn't want...",
      "url": "https://dev.to/necoz/i-wanted-to-build-something-using-ai-so-i-made-a-ninja-game-that-learns-from-you-2dpn",
      "tags": "ai, buildinpublic, opensource, javascript",
      "reactions": 55,
      "comments": 26,
      "reading_time": 5,
      "author": "puneetkumar2010"
    },
    {
      "title": "I built a VS Code extension to replace paid AI coding agents by exploiting free chatbots 😈",
      "description": "Here's a simplified look at what happens behind the scenes when an AI agent works:   You type a...",
      "url": "https://dev.to/necoz/i-built-a-vs-code-extension-to-replace-paid-ai-coding-agents-by-exploiting-free-chatbots-366d",
      "tags": "ai, opensource, productivity, agents",
      "reactions": 108,
      "comments": 106,
      "reading_time": 3,
      "author": "effessdev"
    },
    {
      "title": "Her AI Studio's year-end fundraiser is live, and we'd love your help!",
      "description": "Back in June, @jenlooper announced a new nonprofit called Her AI Studio. I left a comment saying I'd...",
      "url": "https://dev.to/heraistudio/her-ai-studios-year-end-fundraiser-is-live-and-wed-love-your-help-25ha",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 73,
      "comments": 4,
      "reading_time": 2,
      "author": "jess"
    },
    {
      "title": "Has an AI Agent Ever Deleted Your Data? Tell Us What Happened",
      "description": "Hi friends! 👋  Raise your hand if an AI agent has ever done something to your data that made your...",
      "url": "https://dev.to/codenewbie/has-an-ai-agent-ever-deleted-your-data-tell-us-what-happened-4j9a",
      "tags": "codenewbie, ai, beginners, database",
      "reactions": 23,
      "comments": 9,
      "reading_time": 3,
      "author": "lolocoding"
    },
    {
      "title": "One Research Loop on Three Native Agent Stacks: Google ADK, Strands and Microsoft Agent Framework Compared",
      "description": "The same researcher, judge and course builder loop on Google ADK with Gemini on Vertex AI, Strands with Nova 2 Lite on Bedrock, and Microsoft Agent Framework with Phi-4-mini on Azure AI Foundry. All three speak A2A 1.x, run from one repository on the python3 you already have, and take the same five topics end to end.",
      "url": "https://dev.to/aws-builders/one-research-loop-on-three-native-agent-stacks-google-adk-strands-and-microsoft-agent-framework-1479",
      "tags": "ai, agents, python, cloud",
      "reactions": 6,
      "comments": 0,
      "reading_time": 11,
      "author": "xbill"
    },
    {
      "title": "Claude Sonnet Thinks 6x Harder Than Haiku — and Hallucinated More Numbers Anyway",
      "description": "192 zero-search turns on claude.ai: fake bash tools, defensive amnesia, end_conversation...",
      "url": "https://dev.to/fgrandon/claude-sonnet-thinks-6x-harder-than-haiku-and-hallucinated-more-numbers-anyway-27k8",
      "tags": "ai, llm, engineering",
      "reactions": 1,
      "comments": 1,
      "reading_time": 10,
      "author": "fgrandon"
    },
    {
      "title": "The AI said it added one line. The branch had zero changes.",
      "description": "GitHub returned a 422 and refused to open the pull request. The branch had no commits on it. Yet the...",
      "url": "https://dev.to/uehara/the-ai-said-it-added-one-line-the-branch-had-zero-changes-1e98",
      "tags": "ai, aiagents, claudecode, git",
      "reactions": 3,
      "comments": 3,
      "reading_time": 9,
      "author": "uehara"
    },
    {
      "title": "A Python set in Your Tool List Can Break Prompt Caching on Every Restart",
      "description": "Python salts string hashes per process, so a set of tool names can reorder your prompt prefix. Reproduce it, then test the prefix with no API call.",
      "url": "https://dev.to/gabrielanhaia/a-python-set-in-your-tool-list-can-break-prompt-caching-on-every-restart-49n2",
      "tags": "python, ai, llm, testing",
      "reactions": 3,
      "comments": 3,
      "reading_time": 10,
      "author": "gabrielanhaia"
    },
    {
      "title": "Keep the model off the hot path: a 27B decision model in a game loop at 0.76 s",
      "description": "A bot made 1,512 moves in a Crazy Taxi shift and asked the model 197 times. The routing rule, the --parallel 1 flag and what to measure.",
      "url": "https://dev.to/inferencekey/keep-the-model-off-the-hot-path-a-27b-decision-model-in-a-game-loop-at-076-s-dl2",
      "tags": "ai, llm, gamedev, opensource",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "inferencekeydev"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "gmays",
      "descendants": 25,
      "id": 50780836,
      "kids": [
        50781446,
        50781191,
        50781243,
        50781009,
        50781267,
        50781277,
        50781127,
        50781395,
        50781174,
        50781329,
        50781385,
        50781249,
        50781242,
        50781176
      ],
      "score": 116,
      "time": 1796529836,
      "title": "MAI Transcribe 2.5: The new frontier of speech recognition",
      "type": "story",
      "url": "https://microsoft.ai/news/mai-transcribe-2-5/"
    },
    {
      "by": "aghuang",
      "descendants": 711,
      "id": 50775641,
      "kids": [
        50775928,
        50776242,
        50776089,
        50776808,
        50778148,
        50777571,
        50775965,
        50776421,
        50776300,
        50776748,
        50776968,
        50777771,
        50775940,
        50776001,
        50776870,
        50776207,
        50780811,
        50775807,
        50776264,
        50781107,
        50777725,
        50777437,
        50777096,
        50778428,
        50776534,
        50779466,
        50781158,
        50780234,
        50778015,
        50777219,
        50776668,
        50776445,
        50778907,
        50781152,
        50775966,
        50776352,
        50778963,
        50776311,
        50777456,
        50775861,
        50775694,
        50777744,
        50776062,
        50775887,
        50776310,
        50775862,
        50775830,
        50776018,
        50776025,
        50775899,
        50777028,
        50779863,
        50775813,
        50776491,
        50775811,
        50776423,
        50780797,
        50778836,
        50775865,
        50776624,
        50777897,
        50776214,
        50776942,
        50777582,
        50778112,
        50777885,
        50780106,
        50776959,
        50778159,
        50777357,
        50776871,
        50778800,
        50778386,
        50776705,
        50776728,
        50775879,
        50776058,
        50776643,
        50777321,
        50779807,
        50776687,
        50776570,
        50778227,
        50776134,
        50777433,
        50776289,
        50777332,
        50778627,
        50776042,
        50778491,
        50776878,
        50777758,
        50775761,
        50777418,
        50776105,
        50777818,
        50778263,
        50777186,
        50777555,
        50777438,
        50775839,
        50777131,
        50777784,
        50775660,
        50777125,
        50776007,
        50775937,
        50775934,
        50776121,
        50775871,
        50780731,
        50776565,
        50775875,
        50776306,
        50775819,
        50775691,
        50776816,
        50779387,
        50776312,
        50776209,
        50776022,
        50776067,
        50776003,
        50776327,
        50781413,
        50777444,
        50777473,
        50777460,
        50778519,
        50775868,
        50777233,
        50777191,
        50780592,
        50777228,
        50777226,
        50777198,
        50776195,
        50776543,
        50775872,
        50777195,
        50777208,
        50777222,
        50777223,
        50777213,
        50777187,
        50777209,
        50777215
      ],
      "score": 1039,
      "text": "<a href=\"https:&#x2F;&#x2F;openai.com&#x2F;index&#x2F;joint-statement-recent-advances-cryptography&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;openai.com&#x2F;index&#x2F;joint-statement-recent-advances-cry...</a>",
      "time": 1796491351,
      "title": "Joint statement from Anthropic and OpenAI on recent advances in cryptography",
      "type": "story",
      "url": "https://www.anthropic.com/news/joint-statement-cryptography"
    },
    {
      "by": "weeha",
      "descendants": 1,
      "id": 50781297,
      "kids": [
        50781468
      ],
      "score": 16,
      "time": 1796535438,
      "title": "OpenSSH adds support for composite ML-DSA 87 / ECDSA p384",
      "type": "story",
      "url": "https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94"
    },
    {
      "by": "rexbee",
      "descendants": 25,
      "id": 50780204,
      "kids": [
        50781216,
        50781111,
        50781371,
        50781290,
        50781341,
        50780882
      ],
      "score": 79,
      "time": 1796523252,
      "title": "Gaia unveils two-billion-star map of our galaxy and beyond",
      "type": "story",
      "url": "https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond"
    },
    {
      "by": "tosh",
      "descendants": 76,
      "id": 50779419,
      "kids": [
        50780303,
        50779783,
        50779949,
        50780543,
        50780338,
        50780039,
        50780070,
        50780955,
        50780448,
        50779594,
        50780665,
        50780855,
        50780332,
        50781058,
        50779876,
        50779980,
        50779661,
        50780817,
        50780317,
        50780341,
        50779637,
        50779715,
        50780657,
        50780024,
        50780814,
        50780208,
        50781421,
        50781348,
        50781047,
        50780832,
        50780777,
        50781014,
        50780845,
        50780263,
        50780377,
        50780295,
        50780691,
        50779888,
        50780645,
        50779894,
        50780825
      ],
      "score": 229,
      "time": 1796515588,
      "title": "The bitter lesson for agent memory",
      "type": "story",
      "url": "https://hatchery.build/blog/the-bitter-lesson-for-agent-memory"
    },
    {
      "by": "oleksg",
      "descendants": 38,
      "id": 50778976,
      "kids": [
        50780142,
        50780420,
        50780771,
        50780938,
        50780205,
        50780404,
        50781221,
        50780792,
        50780599,
        50781263,
        50781316,
        50780086,
        50780161,
        50781057,
        50781093,
        50780898,
        50780449,
        50780603
      ],
      "score": 132,
      "time": 1796512383,
      "title": "I gave Claude a $100 drone and some instructions",
      "type": "story",
      "url": "https://oleksgorpynich.com/blog/claude-drone"
    },
    {
      "by": "gregsadetsky",
      "descendants": 16,
      "id": 50780145,
      "kids": [
        50781439,
        50780310,
        50780602,
        50781319,
        50780490,
        50780361,
        50781118,
        50781068,
        50780389
      ],
      "score": 92,
      "time": 1796522592,
      "title": "Open Music Theory",
      "type": "story",
      "url": "https://viva.pressbooks.pub/openmusictheory/"
    },
    {
      "by": "starkparker",
      "descendants": 48,
      "id": 50778049,
      "kids": [
        50778749,
        50779710,
        50781074,
        50779422,
        50778617,
        50778450,
        50780044,
        50779649,
        50778829,
        50779480,
        50781109,
        50779428,
        50779506,
        50779264,
        50779287,
        50781368,
        50778489,
        50779484,
        50779652,
        50778528,
        50778984,
        50779541,
        50781365,
        50778527,
        50778485
      ],
      "score": 258,
      "time": 1796506311,
      "title": "OpenBridge, a modern standard for industrial UIs",
      "type": "story",
      "url": "https://www.openbridge.no"
    },
    {
      "by": "tomrod",
      "descendants": 2,
      "id": 50780294,
      "kids": [
        50780969,
        50781278
      ],
      "score": 48,
      "time": 1796524200,
      "title": "Plato's Key-a rotation and a global scale let an LLM use other's representations",
      "type": "story",
      "url": "https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key"
    },
    {
      "by": "tobr",
      "descendants": 1,
      "id": 50727227,
      "kids": [
        50781119
      ],
      "score": 25,
      "time": 1796205916,
      "title": "Two-Photon Mesoscope",
      "type": "story",
      "url": "https://github.com/benkrasnow/Two_photon_mesoscope"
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
      "by": "gmays",
      "descendants": 25,
      "id": 50780836,
      "kids": [
        50781446,
        50781191,
        50781243,
        50781009,
        50781267,
        50781277,
        50781127,
        50781395,
        50781174,
        50781329,
        50781385,
        50781249,
        50781242,
        50781176
      ],
      "score": 116,
      "time": 1796529836,
      "title": "MAI Transcribe 2.5: The new frontier of speech recognition",
      "type": "story",
      "url": "https://microsoft.ai/news/mai-transcribe-2-5/"
    },
    {
      "by": "aghuang",
      "descendants": 711,
      "id": 50775641,
      "kids": [
        50775928,
        50776242,
        50776089,
        50776808,
        50778148,
        50777571,
        50775965,
        50776421,
        50776300,
        50776748,
        50776968,
        50777771,
        50775940,
        50776001,
        50776870,
        50776207,
        50780811,
        50775807,
        50776264,
        50781107,
        50777725,
        50777437,
        50777096,
        50778428,
        50776534,
        50779466,
        50781158,
        50780234,
        50778015,
        50777219,
        50776668,
        50776445,
        50778907,
        50781152,
        50775966,
        50776352,
        50778963,
        50776311,
        50777456,
        50775861,
        50775694,
        50777744,
        50776062,
        50775887,
        50776310,
        50775862,
        50775830,
        50776018,
        50776025,
        50775899,
        50777028,
        50779863,
        50775813,
        50776491,
        50775811,
        50776423,
        50780797,
        50778836,
        50775865,
        50776624,
        50777897,
        50776214,
        50776942,
        50777582,
        50778112,
        50777885,
        50780106,
        50776959,
        50778159,
        50777357,
        50776871,
        50778800,
        50778386,
        50776705,
        50776728,
        50775879,
        50776058,
        50776643,
        50777321,
        50779807,
        50776687,
        50776570,
        50778227,
        50776134,
        50777433,
        50776289,
        50777332,
        50778627,
        50776042,
        50778491,
        50776878,
        50777758,
        50775761,
        50777418,
        50776105,
        50777818,
        50778263,
        50777186,
        50777555,
        50777438,
        50775839,
        50777131,
        50777784,
        50775660,
        50777125,
        50776007,
        50775937,
        50775934,
        50776121,
        50775871,
        50780731,
        50776565,
        50775875,
        50776306,
        50775819,
        50775691,
        50776816,
        50779387,
        50776312,
        50776209,
        50776022,
        50776067,
        50776003,
        50776327,
        50781413,
        50777444,
        50777473,
        50777460,
        50778519,
        50775868,
        50777233,
        50777191,
        50780592,
        50777228,
        50777226,
        50777198,
        50776195,
        50776543,
        50775872,
        50777195,
        50777208,
        50777222,
        50777223,
        50777213,
        50777187,
        50777209,
        50777215
      ],
      "score": 1039,
      "text": "<a href=\"https:&#x2F;&#x2F;openai.com&#x2F;index&#x2F;joint-statement-recent-advances-cryptography&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;openai.com&#x2F;index&#x2F;joint-statement-recent-advances-cry...</a>",
      "time": 1796491351,
      "title": "Joint statement from Anthropic and OpenAI on recent advances in cryptography",
      "type": "story",
      "url": "https://www.anthropic.com/news/joint-statement-cryptography"
    },
    {
      "by": "weeha",
      "descendants": 1,
      "id": 50781297,
      "kids": [
        50781468
      ],
      "score": 16,
      "time": 1796535438,
      "title": "OpenSSH adds support for composite ML-DSA 87 / ECDSA p384",
      "type": "story",
      "url": "https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94"
    },
    {
      "by": "rexbee",
      "descendants": 25,
      "id": 50780204,
      "kids": [
        50781216,
        50781111,
        50781371,
        50781290,
        50781341,
        50780882
      ],
      "score": 79,
      "time": 1796523252,
      "title": "Gaia unveils two-billion-star map of our galaxy and beyond",
      "type": "story",
      "url": "https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond"
    },
    {
      "by": "tosh",
      "descendants": 76,
      "id": 50779419,
      "kids": [
        50780303,
        50779783,
        50779949,
        50780543,
        50780338,
        50780039,
        50780070,
        50780955,
        50780448,
        50779594,
        50780665,
        50780855,
        50780332,
        50781058,
        50779876,
        50779980,
        50779661,
        50780817,
        50780317,
        50780341,
        50779637,
        50779715,
        50780657,
        50780024,
        50780814,
        50780208,
        50781421,
        50781348,
        50781047,
        50780832,
        50780777,
        50781014,
        50780845,
        50780263,
        50780377,
        50780295,
        50780691,
        50779888,
        50780645,
        50779894,
        50780825
      ],
      "score": 229,
      "time": 1796515588,
      "title": "The bitter lesson for agent memory",
      "type": "story",
      "url": "https://hatchery.build/blog/the-bitter-lesson-for-agent-memory"
    },
    {
      "by": "oleksg",
      "descendants": 38,
      "id": 50778976,
      "kids": [
        50780142,
        50780420,
        50780771,
        50780938,
        50780205,
        50780404,
        50781221,
        50780792,
        50780599,
        50781263,
        50781316,
        50780086,
        50780161,
        50781057,
        50781093,
        50780898,
        50780449,
        50780603
      ],
      "score": 132,
      "time": 1796512383,
      "title": "I gave Claude a $100 drone and some instructions",
      "type": "story",
      "url": "https://oleksgorpynich.com/blog/claude-drone"
    },
    {
      "by": "gregsadetsky",
      "descendants": 16,
      "id": 50780145,
      "kids": [
        50781439,
        50780310,
        50780602,
        50781319,
        50780490,
        50780361,
        50781118,
        50781068,
        50780389
      ],
      "score": 92,
      "time": 1796522592,
      "title": "Open Music Theory",
      "type": "story",
      "url": "https://viva.pressbooks.pub/openmusictheory/"
    },
    {
      "by": "starkparker",
      "descendants": 48,
      "id": 50778049,
      "kids": [
        50778749,
        50779710,
        50781074,
        50779422,
        50778617,
        50778450,
        50780044,
        50779649,
        50778829,
        50779480,
        50781109,
        50779428,
        50779506,
        50779264,
        50779287,
        50781368,
        50778489,
        50779484,
        50779652,
        50778528,
        50778984,
        50779541,
        50781365,
        50778527,
        50778485
      ],
      "score": 258,
      "time": 1796506311,
      "title": "OpenBridge, a modern standard for industrial UIs",
      "type": "story",
      "url": "https://www.openbridge.no"
    },
    {
      "by": "tomrod",
      "descendants": 2,
      "id": 50780294,
      "kids": [
        50780969,
        50781278
      ],
      "score": 48,
      "time": 1796524200,
      "title": "Plato's Key-a rotation and a global scale let an LLM use other's representations",
      "type": "story",
      "url": "https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key"
    },
    {
      "by": "tobr",
      "descendants": 1,
      "id": 50727227,
      "kids": [
        50781119
      ],
      "score": 25,
      "time": 1796205916,
      "title": "Two-Photon Mesoscope",
      "type": "story",
      "url": "https://github.com/benkrasnow/Two_photon_mesoscope"
    },
    {
      "by": "hochmartinez",
      "descendants": 30,
      "id": 50779630,
      "kids": [
        50780255,
        50779988,
        50780103,
        50780156,
        50780286,
        50780571,
        50781313,
        50779921,
        50780891,
        50780789,
        50780545,
        50780352
      ],
      "score": 102,
      "time": 1796517465,
      "title": "Linux 7.3 on a stock 4 MB Macintosh Plus",
      "type": "story",
      "url": "https://github.com/ActionRetro/nugget-linux"
    },
    {
      "by": "tingletech",
      "descendants": 1,
      "id": 50717499,
      "kids": [
        50781353
      ],
      "score": 47,
      "time": 1796144381,
      "title": "Unlimited SVG Works: Projection of Visual Worlds into SVG-Anything",
      "type": "story",
      "url": "https://github.com/baidu/Unlimited-SVG/"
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
      "title": "My second-hand 5G router came with a Tailscale backdoor named after me",
      "url": "https://blog.euhe.eu/posts/second-hand-router-backdoor/",
      "score": 76,
      "comments": 23,
      "tags": [
        "security"
      ],
      "id": "zr7ndo"
    },
    {
      "title": "Minisign 2 is here",
      "url": "https://00f.net/2026/12/04/minisign2/",
      "score": 35,
      "comments": 6,
      "tags": [
        "cryptography"
      ],
      "id": "iczq80"
    },
    {
      "title": "addEventListener discards duplicates",
      "url": "https://devblogs.microsoft.com/oldnewthing/20261204-32/?p=112926/",
      "score": 12,
      "comments": 3,
      "tags": [
        "javascript",
        "web"
      ],
      "id": "oxoqmc"
    },
    {
      "title": "Software purpose built for Nix",
      "url": "https://fzakaria.com/2026/12/04/software-purpose-built-for-nix",
      "score": 36,
      "comments": 8,
      "tags": [
        "nix"
      ],
      "id": "9brqxl"
    },
    {
      "title": "Snapshot tests in Gleam: smarter testing, less work",
      "url": "https://youtu.be/0eosFpn0ywo?is=CDIjpVUtGJiHU2DW",
      "score": 29,
      "comments": 0,
      "tags": [
        "gleam",
        "testing",
        "video"
      ],
      "id": "xeds0u"
    },
    {
      "title": "ASCII Validation from 2.5 to 114 GB/s with SIMD",
      "url": "https://modulovalue.com/blog/vectorizing-ascii-decoding/",
      "score": 22,
      "comments": 12,
      "tags": [
        "performance"
      ],
      "id": "1xfdnt"
    },
    {
      "title": "NixOS deployment tool Colmena 0.6.0 released",
      "url": "https://discourse.nixos.org/t/colmena-0-6-0-released/81681",
      "score": 6,
      "comments": 2,
      "tags": [
        "devops",
        "nix"
      ],
      "id": "z7o2fl"
    },
    {
      "title": "Metronomes in JavaScript (2019)",
      "url": "https://meowni.ca/posts/metronomes/",
      "score": 6,
      "comments": 2,
      "tags": [
        "javascript",
        "web"
      ],
      "id": "kywhgy"
    },
    {
      "title": "Aseprite Model Maker 3D",
      "url": "https://puszke.itch.io/asepritemodelmaker",
      "score": 1,
      "comments": 0,
      "tags": [
        "art",
        "games"
      ],
      "id": "lzzjns"
    },
    {
      "title": "Capitulation Address: Realise Software for Social Need",
      "url": "https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html",
      "score": 9,
      "comments": 0,
      "tags": [
        "culture"
      ],
      "id": "0ltzfu"
    }
  ]
}
```

