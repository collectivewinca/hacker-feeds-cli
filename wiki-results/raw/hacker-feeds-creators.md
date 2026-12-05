# Hacker Feeds Outcomes - Creators

Generated on: 2026-12-05 06:24:48 UTC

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
      "reactions": 82,
      "comments": 44,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Congrats to November's MLH x DEV Writing Challenge Winner!",
      "description": "November's MLH x DEV Writing Challenge is a wrap! This is our way of celebrating MLH hackers who take...",
      "url": "https://dev.to/devteam/congrats-to-novembers-mlh-x-dev-writing-challenge-winner-293e",
      "tags": "devchallenge, mlhacks, hackathon",
      "reactions": 63,
      "comments": 7,
      "reading_time": 1,
      "author": "heyitsjem"
    },
    {
      "title": "Her AI Studio's year-end fundraiser is live, and we'd love your help!",
      "description": "Back in June, @jenlooper announced a new nonprofit called Her AI Studio. I left a comment saying I'd...",
      "url": "https://dev.to/heraistudio/her-ai-studios-year-end-fundraiser-is-live-and-wed-love-your-help-25ha",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 65,
      "comments": 3,
      "reading_time": 2,
      "author": "jess"
    },
    {
      "title": "Has an AI Agent Ever Deleted Your Data? Tell Us What Happened",
      "description": "Hi friends! 👋  Raise your hand if an AI agent has ever done something to your data that made your...",
      "url": "https://dev.to/codenewbie/has-an-ai-agent-ever-deleted-your-data-tell-us-what-happened-4j9a",
      "tags": "codenewbie, ai, beginners, database",
      "reactions": 20,
      "comments": 2,
      "reading_time": 3,
      "author": "lolocoding"
    },
    {
      "title": "Long Contexts on Constrained Deployments: Gemma 4 E2B on a 4 GB GTX 1650 Ti",
      "description": "A 4 GB GTX 1650 Ti runs Gemma 4 E2B as accurately as an 8 GB RTX 3050, and on both cards E2B finds about one hidden code in eight in a 127k-token document. The 4 GB card takes 27 minutes to read it.",
      "url": "https://dev.to/gde/long-contexts-on-constrained-deployments-gemma-4-e2b-on-a-4-gb-gtx-1650-ti-34mj",
      "tags": "gemma, llm, benchmark, ai",
      "reactions": 12,
      "comments": 3,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Scaling PyTorch Across Cloud TPU Slices & Pods: SimpleFSDP, DTensor TP, Pallas RDMA & vLLM (Part 5)",
      "description": "Scale native PyTorch across Cloud TPU slices (ICI) and multi-slice pods (DCN) with tpu_dist, topology_aware_mesh, @spmd_safe, SimpleFSDP + DTensor Tensor Parallelism (0 graph breaks!), 4-device verified Pallas RDMA, GKE JobSet recipes, and vllm-torchtpu serving.",
      "url": "https://dev.to/gde/scaling-pytorch-across-cloud-tpu-slices-pods-simplefsdp-dtensor-tp-pallas-rdma-vllm-part-5-38gc",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 11,
      "comments": 1,
      "reading_time": 8,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "Pre-Train Transformers & Fine-Tune HuggingFace LLMs with LoRA on Native PyTorch TPUs (Part 2)",
      "description": "Pre-train a modern Causal Transformer from scratch with activation checkpointing, 10.2x lower HBM chunked cross-entropy, and SingleTraceTrainer (AdamW & Muon), then fine-tune Qwen3-0.6B with native PyTorch PEFT LoRA at 20,511 tok/s on Colab TPU.",
      "url": "https://dev.to/gde/pre-train-transformers-fine-tune-huggingface-llms-with-lora-on-native-pytorch-tpus-part-2-16fj",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 9,
      "comments": 0,
      "reading_time": 8,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "Run Any PyTorch LLM Natively on Google TPUs: A Zero-to-Hero Guide to TorchTPU (Part 1)",
      "description": "Run standard PyTorch and HuggingFace LLMs directly on Google Cloud TPUs using TorchTPU (torch.device('tpu')) with zero JAX wrappers. Includes execution mode benchmarks, MXU precision parity, bounded dynamism, and 36x faster StaticCache decoding on Colab TPU.",
      "url": "https://dev.to/gde/run-any-pytorch-llm-natively-on-google-tpus-a-zero-to-hero-guide-to-torchtpu-part-1-3hj7",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 9,
      "comments": 0,
      "reading_time": 10,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "FlashAttention on TPUs (splash_sdpa), Custom Verified Pallas Kernels & XProf in TorchTPU (Part 4)",
      "description": "Eliminate O(S^2) attention HBM bottlenecks on Google TPUs with torch.tpu.ops.splash_sdpa (6.39x faster at 4K, 1.2 GiB vs OOM at 8K), author custom differentiable Pallas kernels verified with pallas.verifier.verify, control 6-pass MXU float32 precision, and capture XProf hardware traces.",
      "url": "https://dev.to/gde/flashattention-on-tpus-splashsdpa-custom-verified-pallas-kernels-xprof-in-torchtpu-part-4-44ki",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 9,
      "comments": 0,
      "reading_time": 8,
      "author": "ahmed_elnaggar"
    },
    {
      "title": "Post-Training Alignment (DPO) & Live Online GRPO Reinforcement Learning on TPUs with TorchTPU (Part 3)",
      "description": "Run static-shape compiled Direct Preference Optimization (DPO) and live online Group Relative Policy Optimization (GRPO) RL on a single 16 GiB Colab TPU (0.0% -> 96.9% math accuracy, 0 recompiles), plus Disaggregated TPU Pod RL with VeRL + vllm-torchtpu + TorchTitan.",
      "url": "https://dev.to/gde/post-training-alignment-dpo-live-online-grpo-reinforcement-learning-on-tpus-with-torchtpu-part-p27",
      "tags": "machinelearning, pytorch, python, tutorial",
      "reactions": 8,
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
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 3582,
      "added_stars": 98,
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
          "username": "edgardmessias",
          "href": "https://github.com/edgardmessias",
          "avatar": "https://avatars.githubusercontent.com/u/1530997"
        },
        {
          "username": "jlucaso1",
          "href": "https://github.com/jlucaso1",
          "avatar": "https://avatars.githubusercontent.com/u/55464917"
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
      "forks": 11978,
      "added_stars": 45,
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
      "author": "elviscjn-cjn",
      "repo": "antigravity-context-viewer",
      "avatar": "https://github.com/elviscjn-cjn.png",
      "repo_link": "https://github.com/elviscjn-cjn/antigravity-context-viewer",
      "desc": "Antigravity 上下文查看器 · 上下文监控 · 模型额度 · 自动切号 · 速度对比 · 用量热力图 · 费用参考 · 下一句预测 · 原生设置 · 更新自愈 · 免改盘汉化 · 免 TUN · CLI | Antigravity Context Viewer · Context Meter · Model Quota · Auto Switch · Speed · Heatmap · Cost · Next-Prompt · Native Settings · Auto-Recover · Patch-Free i18n · CLI",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 180,
      "added_stars": 934,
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
          "username": "Tswatery",
          "href": "https://github.com/Tswatery",
          "avatar": "https://avatars.githubusercontent.com/u/83320725"
        },
        {
          "username": "x1051445024",
          "href": "https://github.com/x1051445024",
          "avatar": "https://avatars.githubusercontent.com/u/186909410"
        },
        {
          "username": "kyrie21z",
          "href": "https://github.com/kyrie21z",
          "avatar": "https://avatars.githubusercontent.com/u/176404210"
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
      "forks": 37160,
      "added_stars": 791,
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
      "forks": 2530,
      "added_stars": 456,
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
      "author": "DietrichGebert",
      "repo": "ponytail",
      "avatar": "https://github.com/DietrichGebert.png",
      "repo_link": "https://github.com/DietrichGebert/ponytail",
      "desc": "Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 11791,
      "added_stars": 5076,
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
      "author": "sandeco",
      "repo": "reversa",
      "avatar": "https://github.com/sandeco.png",
      "repo_link": "https://github.com/sandeco/reversa",
      "desc": "Transform legacy systems into executable specifications for AI coding agents",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 527,
      "added_stars": 139,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sandeco",
          "href": "https://github.com/sandeco",
          "avatar": "https://avatars.githubusercontent.com/u/3765602"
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
      "forks": 9672,
      "added_stars": 41,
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
      "author": "prettier",
      "repo": "prettier",
      "avatar": "https://github.com/prettier.png",
      "repo_link": "https://github.com/prettier/prettier",
      "desc": "Prettier is an opinionated code formatter.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5072,
      "added_stars": 52,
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
      "title": "Her AI Studio's year-end fundraiser is live, and we'd love your help!",
      "description": "Back in June, @jenlooper announced a new nonprofit called Her AI Studio. I left a comment saying I'd...",
      "url": "https://dev.to/heraistudio/her-ai-studios-year-end-fundraiser-is-live-and-wed-love-your-help-25ha",
      "tags": "ai, womenintech, arduino, community",
      "reactions": 65,
      "comments": 3,
      "reading_time": 2,
      "author": "jess"
    },
    {
      "title": "Has an AI Agent Ever Deleted Your Data? Tell Us What Happened",
      "description": "Hi friends! 👋  Raise your hand if an AI agent has ever done something to your data that made your...",
      "url": "https://dev.to/codenewbie/has-an-ai-agent-ever-deleted-your-data-tell-us-what-happened-4j9a",
      "tags": "codenewbie, ai, beginners, database",
      "reactions": 20,
      "comments": 2,
      "reading_time": 3,
      "author": "lolocoding"
    },
    {
      "title": "I built a VS Code extension to replace paid AI coding agents by exploiting free chatbots 😈",
      "description": "Here's a simplified look at what happens behind the scenes when an AI agent works:   You type a...",
      "url": "https://dev.to/necoz/i-built-a-vs-code-extension-to-replace-paid-ai-coding-agents-by-exploiting-free-chatbots-366d",
      "tags": "ai, opensource, productivity, agents",
      "reactions": 93,
      "comments": 81,
      "reading_time": 3,
      "author": "effessdev"
    },
    {
      "title": "Long Contexts on Constrained Deployments: Gemma 4 E2B on a 4 GB GTX 1650 Ti",
      "description": "A 4 GB GTX 1650 Ti runs Gemma 4 E2B as accurately as an 8 GB RTX 3050, and on both cards E2B finds about one hidden code in eight in a 127k-token document. The 4 GB card takes 27 minutes to read it.",
      "url": "https://dev.to/gde/long-contexts-on-constrained-deployments-gemma-4-e2b-on-a-4-gb-gtx-1650-ti-34mj",
      "tags": "gemma, llm, benchmark, ai",
      "reactions": 12,
      "comments": 3,
      "reading_time": 10,
      "author": "xbill"
    },
    {
      "title": "Before AI, we made our slop by hand: a brief museum tour",
      "description": "Some complaints about AI-generated code come with a remarkably flattering account of what came...",
      "url": "https://dev.to/copyleftdev/before-ai-we-made-our-slop-by-hand-a-brief-museum-tour-3blh",
      "tags": "ai, programming, webdev, discuss",
      "reactions": 11,
      "comments": 0,
      "reading_time": 5,
      "author": "copyleftdev"
    },
    {
      "title": "Do I need a laptop with a lot of RAM in 2026?",
      "description": "Right now, I am on an 11th Gen Intel i5 Dell laptop with Intel Iris Xe graphics and 16GB of RAM. I...",
      "url": "https://dev.to/dannwaneri/do-i-need-a-laptop-with-a-lot-of-ram-in-2026-2nc3",
      "tags": "ai, cloud, hardware, productivity",
      "reactions": 22,
      "comments": 10,
      "reading_time": 3,
      "author": "dannwaneri"
    },
    {
      "title": "I let my coding agents decide without me, and judged them afterwards",
      "description": "On a Monday evening in October, I rejected a decision one of my coding agents had taken, because I...",
      "url": "https://dev.to/dsiacci/i-let-my-coding-agents-decide-without-me-and-judged-them-afterwards-c38",
      "tags": "ai, agents, devops, discuss",
      "reactions": 8,
      "comments": 15,
      "reading_time": 5,
      "author": "dsiacci"
    },
    {
      "title": "Human in the Loop Breaks at the Fiftieth Approval",
      "description": "Every AI governance plan ends with \"and a person approves it\". Here's why approval prompts stop working, and eight rules for approvals people actually read.",
      "url": "https://dev.to/steve-o/human-in-the-loop-breaks-at-the-fiftieth-approval-2i71",
      "tags": "ai, security, discuss, productivity",
      "reactions": 2,
      "comments": 8,
      "reading_time": 10,
      "author": "steve-o"
    },
    {
      "title": "A Successful Tool Call Can Still Miss the UI Deadline",
      "description": "An agent renames an event. The tool returns success. A background refresh eventually displays the new...",
      "url": "https://dev.to/gde/a-successful-tool-call-can-still-miss-the-ui-deadline-2nob",
      "tags": "ai, sre, testing, typescript",
      "reactions": 6,
      "comments": 0,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Build and monitor native iOS app in React and TypeScript with NitroUI and Measure",
      "description": "More mobile apps now run AI on the phone itself, for things like private meeting notes, receipts...",
      "url": "https://dev.to/studio1hq/build-and-monitor-native-ios-app-in-react-and-typescript-with-nitroui-and-measure-46ch",
      "tags": "ai, ios, mobile, react",
      "reactions": 7,
      "comments": 0,
      "reading_time": 9,
      "author": "astrodevil"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "maplet",
      "descendants": 175,
      "id": 50768834,
      "kids": [
        50769368,
        50769312,
        50769462,
        50769238,
        50769737,
        50769293,
        50770810,
        50770650,
        50770616,
        50769222,
        50770195,
        50770059,
        50770645,
        50769247,
        50769244,
        50770556,
        50770552,
        50769309,
        50769348,
        50770813,
        50769399,
        50770383,
        50769817,
        50769570,
        50769248,
        50770242,
        50770787,
        50769993,
        50769263,
        50769672,
        50769858,
        50769533,
        50769471,
        50770872,
        50769112,
        50769290,
        50770111,
        50769487,
        50769445,
        50769164,
        50770496,
        50769475,
        50770318,
        50769818,
        50769860,
        50769965,
        50769218,
        50770363,
        50769721,
        50769407,
        50769950,
        50769864,
        50769401,
        50769477,
        50769386,
        50769261,
        50769275,
        50769192,
        50769262,
        50769854,
        50769682,
        50770828,
        50770175,
        50769549,
        50769264
      ],
      "score": 424,
      "time": 1796430762,
      "title": "My OpenAI Dot made a discovery without me asking",
      "type": "story",
      "url": "https://echo.ls/dots-cwc/"
    },
    {
      "by": "tukHelix",
      "descendants": 7,
      "id": 50770294,
      "kids": [
        50770831,
        50770681,
        50770649
      ],
      "score": 36,
      "time": 1796445293,
      "title": "What broke when I enabled PQC for Git and SSH",
      "type": "story",
      "url": "https://nordlenord.github.io/my-shared-notes/?id=f86ed9e6f4ac17225617717a5a14255f"
    },
    {
      "by": "xhevahir",
      "descendants": 83,
      "id": 50769342,
      "kids": [
        50769370,
        50769508,
        50770017,
        50770416,
        50769470,
        50769616,
        50770144,
        50769410,
        50769695
      ],
      "score": 151,
      "text": "<a href=\"https:&#x2F;&#x2F;github.com&#x2F;openai&#x2F;math&#x2F;tree&#x2F;main&#x2F;preprints&#x2F;Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026\" rel=\"nofollow\">https:&#x2F;&#x2F;github.com&#x2F;openai&#x2F;math&#x2F;tree&#x2F;main&#x2F;preprints&#x2F;Exotic-fo...</a>",
      "time": 1796435773,
      "title": "OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]",
      "type": "story",
      "url": "https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf"
    },
    {
      "by": "cbeuw",
      "descendants": 586,
      "id": 50762585,
      "kids": [
        50766811,
        50763208,
        50765772,
        50764573,
        50763523,
        50769694,
        50763365,
        50763173,
        50763238,
        50764429,
        50767155,
        50770582,
        50763631,
        50763052,
        50762914,
        50764255,
        50764846,
        50769359,
        50763976,
        50767526,
        50765677,
        50767528,
        50763964,
        50763418,
        50769732,
        50764535,
        50765778,
        50764100,
        50763925,
        50763584,
        50768147,
        50768931,
        50764788,
        50763888,
        50769021,
        50764526,
        50763546,
        50765767,
        50764410,
        50770716,
        50762994,
        50763396,
        50764208,
        50763177,
        50763721,
        50767097,
        50767936,
        50766699,
        50768092,
        50767700,
        50763267,
        50763409,
        50763374,
        50763389,
        50763737,
        50769245,
        50764957,
        50766975,
        50768615,
        50765068,
        50764866,
        50763822,
        50768096,
        50764319,
        50764270,
        50768151,
        50768098,
        50763363,
        50763551,
        50763975,
        50768439,
        50763329,
        50765843,
        50762901,
        50768430,
        50763471,
        50767085
      ],
      "score": 848,
      "time": 1796400011,
      "title": "Did AI rediscover a cryptographic attack NSA had known since 2015?",
      "type": "story",
      "url": "https://an.dywa.ng/ecc.html"
    },
    {
      "by": "zdw",
      "descendants": 2,
      "id": 50770393,
      "kids": [
        50770733
      ],
      "score": 24,
      "time": 1796446369,
      "title": "BetterSPICE is a free, open-source SPICE circuit simulator",
      "type": "story",
      "url": "https://bspicesim.com/"
    },
    {
      "by": "lumpa",
      "descendants": 82,
      "id": 50767789,
      "kids": [
        50769909,
        50770752,
        50768203,
        50768158,
        50769335,
        50768094,
        50768462,
        50768275,
        50768677,
        50768248,
        50768503,
        50769056,
        50770694,
        50768207,
        50769149,
        50770107,
        50770331,
        50769403,
        50769582,
        50769333,
        50768625,
        50769039,
        50768208,
        50770310,
        50768798,
        50769981
      ],
      "score": 210,
      "time": 1796423331,
      "title": "How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519",
      "type": "story",
      "url": "https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys"
    },
    {
      "by": "auraham",
      "descendants": 39,
      "id": 50769304,
      "kids": [
        50770408,
        50769668,
        50769680,
        50769485,
        50769499,
        50770575,
        50769556,
        50769573,
        50769382,
        50769427,
        50769575,
        50769515,
        50770418,
        50769976,
        50769495,
        50769567,
        50770457,
        50770500,
        50770315,
        50770319,
        50769385
      ],
      "score": 82,
      "time": 1796435321,
      "title": "Tinybrowser: A browser running directly in the browser",
      "type": "story",
      "url": "https://tinybrowser.ericc.ch/"
    },
    {
      "by": "shinryuu",
      "descendants": 19,
      "id": 50767519,
      "kids": [
        50769210,
        50769479,
        50767241,
        50770068,
        50767523,
        50768570
      ],
      "score": 142,
      "text": "<a href=\"https:&#x2F;&#x2F;archive.ph&#x2F;vNsW4\" rel=\"nofollow\">https:&#x2F;&#x2F;archive.ph&#x2F;vNsW4</a>",
      "time": 1796421684,
      "title": "OpenAI's matrix multiplication paper solved a harder problem in computer science",
      "type": "story",
      "url": "https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/"
    },
    {
      "by": "rachelshu",
      "descendants": 331,
      "id": 50764235,
      "kids": [
        50764582,
        50765123,
        50765581,
        50768729,
        50765079,
        50766385,
        50768476,
        50770636,
        50765850,
        50766682,
        50765428,
        50764739,
        50767588,
        50765739,
        50768052,
        50767748,
        50770344,
        50768179,
        50768039,
        50768812,
        50768533,
        50768986,
        50768055,
        50767451,
        50767995,
        50767650,
        50770083,
        50765668,
        50767539,
        50768242,
        50764554,
        50765599,
        50764615,
        50764601,
        50764719,
        50767475,
        50764765,
        50768619,
        50766566,
        50764715,
        50765598,
        50766591,
        50768941,
        50766917,
        50764969,
        50765956,
        50767107,
        50765524,
        50765549,
        50766952,
        50769610,
        50767865,
        50767381,
        50766643,
        50766166,
        50767350,
        50766343,
        50768402,
        50765339,
        50767274,
        50765340,
        50766253,
        50765868,
        50765673,
        50764320
      ],
      "score": 438,
      "time": 1796406534,
      "title": "Into which trinitarian heresy hath ye fallen?",
      "type": "story",
      "url": "https://blesswrong.com"
    },
    {
      "by": "kls0e",
      "descendants": 167,
      "id": 50762368,
      "kids": [
        50762998,
        50764541,
        50762889,
        50764229,
        50763203,
        50768210,
        50763147,
        50770652,
        50766026,
        50768252,
        50765582,
        50763909,
        50766898,
        50764065,
        50768642,
        50763519,
        50764002,
        50765642,
        50763098,
        50763300,
        50763814,
        50767545,
        50766614,
        50762789,
        50763753,
        50768727,
        50763379,
        50770166,
        50764377,
        50766575,
        50763460,
        50767479,
        50762387,
        50765563,
        50765969,
        50768044,
        50769230,
        50764887,
        50764352,
        50764157,
        50762855,
        50768355,
        50763979,
        50764793,
        50762965
      ],
      "score": 476,
      "time": 1796399069,
      "title": "CleanYourTV: Remove Ads and Bloat from Android TV and Google TV",
      "type": "story",
      "url": "https://cleanyour.tv"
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
      "by": "maplet",
      "descendants": 175,
      "id": 50768834,
      "kids": [
        50769368,
        50769312,
        50769462,
        50769238,
        50769737,
        50769293,
        50770810,
        50770650,
        50770616,
        50769222,
        50770195,
        50770059,
        50770645,
        50769247,
        50769244,
        50770556,
        50770552,
        50769309,
        50769348,
        50770813,
        50769399,
        50770383,
        50769817,
        50769570,
        50769248,
        50770242,
        50770787,
        50769993,
        50769263,
        50769672,
        50769858,
        50769533,
        50769471,
        50770872,
        50769112,
        50769290,
        50770111,
        50769487,
        50769445,
        50769164,
        50770496,
        50769475,
        50770318,
        50769818,
        50769860,
        50769965,
        50769218,
        50770363,
        50769721,
        50769407,
        50769950,
        50769864,
        50769401,
        50769477,
        50769386,
        50769261,
        50769275,
        50769192,
        50769262,
        50769854,
        50769682,
        50770828,
        50770175,
        50769549,
        50769264
      ],
      "score": 424,
      "time": 1796430762,
      "title": "My OpenAI Dot made a discovery without me asking",
      "type": "story",
      "url": "https://echo.ls/dots-cwc/"
    },
    {
      "by": "tukHelix",
      "descendants": 7,
      "id": 50770294,
      "kids": [
        50770831,
        50770681,
        50770649
      ],
      "score": 36,
      "time": 1796445293,
      "title": "What broke when I enabled PQC for Git and SSH",
      "type": "story",
      "url": "https://nordlenord.github.io/my-shared-notes/?id=f86ed9e6f4ac17225617717a5a14255f"
    },
    {
      "by": "xhevahir",
      "descendants": 83,
      "id": 50769342,
      "kids": [
        50769370,
        50769508,
        50770017,
        50770416,
        50769470,
        50769616,
        50770144,
        50769410,
        50769695
      ],
      "score": 151,
      "text": "<a href=\"https:&#x2F;&#x2F;github.com&#x2F;openai&#x2F;math&#x2F;tree&#x2F;main&#x2F;preprints&#x2F;Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026\" rel=\"nofollow\">https:&#x2F;&#x2F;github.com&#x2F;openai&#x2F;math&#x2F;tree&#x2F;main&#x2F;preprints&#x2F;Exotic-fo...</a>",
      "time": 1796435773,
      "title": "OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]",
      "type": "story",
      "url": "https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf"
    },
    {
      "by": "cbeuw",
      "descendants": 586,
      "id": 50762585,
      "kids": [
        50766811,
        50763208,
        50765772,
        50764573,
        50763523,
        50769694,
        50763365,
        50763173,
        50763238,
        50764429,
        50767155,
        50770582,
        50763631,
        50763052,
        50762914,
        50764255,
        50764846,
        50769359,
        50763976,
        50767526,
        50765677,
        50767528,
        50763964,
        50763418,
        50769732,
        50764535,
        50765778,
        50764100,
        50763925,
        50763584,
        50768147,
        50768931,
        50764788,
        50763888,
        50769021,
        50764526,
        50763546,
        50765767,
        50764410,
        50770716,
        50762994,
        50763396,
        50764208,
        50763177,
        50763721,
        50767097,
        50767936,
        50766699,
        50768092,
        50767700,
        50763267,
        50763409,
        50763374,
        50763389,
        50763737,
        50769245,
        50764957,
        50766975,
        50768615,
        50765068,
        50764866,
        50763822,
        50768096,
        50764319,
        50764270,
        50768151,
        50768098,
        50763363,
        50763551,
        50763975,
        50768439,
        50763329,
        50765843,
        50762901,
        50768430,
        50763471,
        50767085
      ],
      "score": 848,
      "time": 1796400011,
      "title": "Did AI rediscover a cryptographic attack NSA had known since 2015?",
      "type": "story",
      "url": "https://an.dywa.ng/ecc.html"
    },
    {
      "by": "zdw",
      "descendants": 2,
      "id": 50770393,
      "kids": [
        50770733
      ],
      "score": 24,
      "time": 1796446369,
      "title": "BetterSPICE is a free, open-source SPICE circuit simulator",
      "type": "story",
      "url": "https://bspicesim.com/"
    },
    {
      "by": "lumpa",
      "descendants": 82,
      "id": 50767789,
      "kids": [
        50769909,
        50770752,
        50768203,
        50768158,
        50769335,
        50768094,
        50768462,
        50768275,
        50768677,
        50768248,
        50768503,
        50769056,
        50770694,
        50768207,
        50769149,
        50770107,
        50770331,
        50769403,
        50769582,
        50769333,
        50768625,
        50769039,
        50768208,
        50770310,
        50768798,
        50769981
      ],
      "score": 210,
      "time": 1796423331,
      "title": "How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519",
      "type": "story",
      "url": "https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys"
    },
    {
      "by": "auraham",
      "descendants": 39,
      "id": 50769304,
      "kids": [
        50770408,
        50769668,
        50769680,
        50769485,
        50769499,
        50770575,
        50769556,
        50769573,
        50769382,
        50769427,
        50769575,
        50769515,
        50770418,
        50769976,
        50769495,
        50769567,
        50770457,
        50770500,
        50770315,
        50770319,
        50769385
      ],
      "score": 82,
      "time": 1796435321,
      "title": "Tinybrowser: A browser running directly in the browser",
      "type": "story",
      "url": "https://tinybrowser.ericc.ch/"
    },
    {
      "by": "shinryuu",
      "descendants": 19,
      "id": 50767519,
      "kids": [
        50769210,
        50769479,
        50767241,
        50770068,
        50767523,
        50768570
      ],
      "score": 142,
      "text": "<a href=\"https:&#x2F;&#x2F;archive.ph&#x2F;vNsW4\" rel=\"nofollow\">https:&#x2F;&#x2F;archive.ph&#x2F;vNsW4</a>",
      "time": 1796421684,
      "title": "OpenAI's matrix multiplication paper solved a harder problem in computer science",
      "type": "story",
      "url": "https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/"
    },
    {
      "by": "rachelshu",
      "descendants": 331,
      "id": 50764235,
      "kids": [
        50764582,
        50765123,
        50765581,
        50768729,
        50765079,
        50766385,
        50768476,
        50770636,
        50765850,
        50766682,
        50765428,
        50764739,
        50767588,
        50765739,
        50768052,
        50767748,
        50770344,
        50768179,
        50768039,
        50768812,
        50768533,
        50768986,
        50768055,
        50767451,
        50767995,
        50767650,
        50770083,
        50765668,
        50767539,
        50768242,
        50764554,
        50765599,
        50764615,
        50764601,
        50764719,
        50767475,
        50764765,
        50768619,
        50766566,
        50764715,
        50765598,
        50766591,
        50768941,
        50766917,
        50764969,
        50765956,
        50767107,
        50765524,
        50765549,
        50766952,
        50769610,
        50767865,
        50767381,
        50766643,
        50766166,
        50767350,
        50766343,
        50768402,
        50765339,
        50767274,
        50765340,
        50766253,
        50765868,
        50765673,
        50764320
      ],
      "score": 438,
      "time": 1796406534,
      "title": "Into which trinitarian heresy hath ye fallen?",
      "type": "story",
      "url": "https://blesswrong.com"
    },
    {
      "by": "kls0e",
      "descendants": 167,
      "id": 50762368,
      "kids": [
        50762998,
        50764541,
        50762889,
        50764229,
        50763203,
        50768210,
        50763147,
        50770652,
        50766026,
        50768252,
        50765582,
        50763909,
        50766898,
        50764065,
        50768642,
        50763519,
        50764002,
        50765642,
        50763098,
        50763300,
        50763814,
        50767545,
        50766614,
        50762789,
        50763753,
        50768727,
        50763379,
        50770166,
        50764377,
        50766575,
        50763460,
        50767479,
        50762387,
        50765563,
        50765969,
        50768044,
        50769230,
        50764887,
        50764352,
        50764157,
        50762855,
        50768355,
        50763979,
        50764793,
        50762965
      ],
      "score": 476,
      "time": 1796399069,
      "title": "CleanYourTV: Remove Ads and Bloat from Android TV and Google TV",
      "type": "story",
      "url": "https://cleanyour.tv"
    },
    {
      "by": "speckx",
      "descendants": 192,
      "id": 50764475,
      "kids": [
        50766152,
        50765439,
        50764980,
        50765710,
        50765636,
        50768744,
        50766530,
        50765041,
        50766375,
        50766342,
        50764626,
        50764996,
        50766282,
        50764959,
        50764651,
        50765024,
        50766165,
        50765015,
        50770220,
        50765616,
        50764850,
        50767556,
        50764799,
        50768021,
        50770427,
        50769984,
        50765845,
        50765076
      ],
      "score": 340,
      "time": 1796407399,
      "title": "Claude still falls for old jailbreak exploits",
      "type": "story",
      "url": "https://spectrum.ieee.org/anthropic-ipo-security"
    },
    {
      "by": "todsacerdoti",
      "descendants": 13,
      "id": 50748207,
      "kids": [
        50770634,
        50748488,
        50770372,
        50770317,
        50770724,
        50770459,
        50770389
      ],
      "score": 30,
      "time": 1796315115,
      "title": "The Demise of Deno",
      "type": "story",
      "url": "https://kitsonkelly.com/posts/demise-of-deno"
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
      "title": "Post-Quantum GitHub SSH",
      "url": "https://bauer.codes/post/2026/12/post-quantum-github-ssh/",
      "score": 65,
      "comments": 13,
      "tags": [
        "security"
      ],
      "id": "xibh7v"
    },
    {
      "title": "ASCII Validation from 2.5 to 114 GB/s with SIMD",
      "url": "https://modulovalue.com/blog/vectorizing-ascii-decoding/",
      "score": 6,
      "comments": 6,
      "tags": [
        "performance"
      ],
      "id": "1xfdnt"
    },
    {
      "title": "An OS with no threads - The Actor Model",
      "url": "https://www.timdbg.com/posts/dbgos-actor-model/",
      "score": 36,
      "comments": 21,
      "tags": [
        "compsci",
        "osdev",
        "rust"
      ],
      "id": "kr9sku"
    },
    {
      "title": "Package Conflict Management and Build System Documentation",
      "url": "https://ziglang.org/devlog/2026/#2026-12-04",
      "score": 13,
      "comments": 0,
      "tags": [
        "zig"
      ],
      "id": "m0ralg"
    },
    {
      "title": "The future of Lume",
      "url": "https://lume.land/blog/posts/lume-4/",
      "score": 8,
      "comments": 4,
      "tags": [
        "nodejs",
        "web"
      ],
      "id": "nbq8tf"
    },
    {
      "title": "Rex is now available to everyone",
      "url": "https://www.superlogical.com/updates/rex-available-to-everyone",
      "score": 85,
      "comments": 107,
      "tags": [
        "release"
      ],
      "id": "hfgpx2"
    },
    {
      "title": "Wax: A User-Friendly Syntax for WebAssembly",
      "url": "https://tarides.com/blog/2026-11-26-wax/",
      "score": 67,
      "comments": 10,
      "tags": [
        "wasm"
      ],
      "id": "qdmolf"
    },
    {
      "title": "What are you doing this weekend?",
      "url": "",
      "score": 16,
      "comments": 36,
      "tags": [
        "ask",
        "programming"
      ],
      "id": "igmf3e"
    },
    {
      "title": "Easy Anti-Cheat for Linux v2 Brings Fortnite to Linux in Beta",
      "url": "https://onlineservices.epicgames.com/news/eac-linux-v2-brings-fortnite-to-linux-in-beta",
      "score": 4,
      "comments": 5,
      "tags": [
        "security"
      ],
      "id": "3uef4o"
    },
    {
      "title": "luaj, an implementation of Lua for JVM/J2ME",
      "url": "http://luaj.org/luaj/3.0/README.html",
      "score": 8,
      "comments": 0,
      "tags": [
        "compilers",
        "java",
        "lua",
        "mobile"
      ],
      "id": "ynzpcm"
    }
  ]
}
```

