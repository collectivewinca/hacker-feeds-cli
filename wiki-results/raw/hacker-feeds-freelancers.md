# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-08 06:26:26 UTC

Runtime note: executed with NODE_OPTIONS=--require /tmp/hf-polyfill.js

## 1. Services to Pitch This Week

**Query:** What services can I pitch this week?

**Command:**
```bash
echo '[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set' ; node bin/main.js --json reddit -t smallbusiness -s top ; node bin/main.js --json github -s weekly -l javascript
```

**Output:**
```text
[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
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
      "forks": 7317,
      "added_stars": 3666,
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
      "forks": 9656,
      "added_stars": 1449,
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
      "author": "yuaotian",
      "repo": "antigravity-proxy",
      "avatar": "https://github.com/yuaotian.png",
      "repo_link": "https://github.com/yuaotian/antigravity-proxy",
      "desc": "🚀 Transparent proxy injector for Antigravity. Force SOCKS5/HTTP proxy without TUN mode on Windows. | 专为 Antigravity 打造的免 TUN 强制代理工具，支持 DLL 注入与进程流量劫持。",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 419,
      "added_stars": 498,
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
          "username": "GarGarfie",
          "href": "https://github.com/GarGarfie",
          "avatar": "https://avatars.githubusercontent.com/u/38947768"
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
      "forks": 185,
      "added_stars": 628,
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
    }
  ]
}
```

## 2. Founder Pain Points

**Query:** What pain points are founders talking about?

**Command:**
```bash
node bin/main.js --json reddit -t startups -s hot ; node bin/main.js --json news -t 10 ; node bin/main.js --json lobsters -s hottest -c 8
```

**Output:**
```text
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "wglb",
      "descendants": 87,
      "id": 50803268,
      "kids": [
        50803895,
        50803924,
        50803595,
        50804599,
        50804549,
        50803587,
        50803577,
        50803372,
        50804731,
        50803650,
        50803682,
        50804199,
        50804637,
        50804736,
        50804558,
        50803816,
        50803710,
        50803699,
        50804332,
        50804858,
        50803493,
        50804247,
        50803472,
        50804086,
        50803794,
        50804632,
        50803445
      ],
      "score": 177,
      "time": 1796694188,
      "title": "Allstate CEO: widespread tech outage was 'necessary' and done 'intentionally'",
      "type": "story",
      "url": "https://techcrunch.com/2026/12/07/allstate-ceo-says-widespread-tech-outage-was-necessary-and-done-intentionally/"
    },
    {
      "by": "acossta",
      "descendants": 121,
      "id": 50800677,
      "kids": [
        50801814,
        50800921,
        50802115,
        50803636,
        50802511,
        50801069,
        50801427,
        50804234,
        50801469,
        50803602,
        50802188,
        50803633,
        50803830,
        50804292,
        50804659,
        50801906,
        50802448,
        50803261,
        50801496,
        50802139,
        50803603,
        50802665,
        50802672,
        50801115,
        50802268
      ],
      "score": 530,
      "text": "<a href=\"https:&#x2F;&#x2F;agus.red&#x2F;writeups&#x2F;tcp-port-hijack&#x2F;\" rel=\"nofollow\">https:&#x2F;&#x2F;agus.red&#x2F;writeups&#x2F;tcp-port-hijack&#x2F;</a>",
      "time": 1796677586,
      "title": "Unprivileged users can hijack TCP ports on Linux kernels since 4.11",
      "type": "story",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/07/3"
    },
    {
      "by": "susam",
      "descendants": 90,
      "id": 50798828,
      "kids": [
        50804495,
        50800299,
        50803764,
        50799686,
        50804848,
        50800350,
        50800484,
        50804124,
        50804379,
        50800639,
        50800062,
        50801696,
        50801284,
        50803608,
        50800191,
        50802434,
        50802228,
        50802013,
        50799923,
        50803644,
        50802958,
        50798946,
        50800854,
        50800920,
        50800528,
        50800679,
        50801774,
        50799945,
        50801400,
        50801363,
        50800884,
        50800353,
        50799587,
        50799547,
        50800537,
        50800215,
        50800306,
        50799866,
        50803411,
        50799012,
        50799459,
        50804042,
        50801025,
        50802357,
        50803776,
        50800952,
        50800619,
        50801645,
        50800778,
        50800839,
        50800985,
        50803654,
        50802541,
        50801872,
        50800525,
        50801100
      ],
      "score": 846,
      "text": "Six years ago, the HN comment <a href=\"https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=22407624\">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=22407624</a> inspired me to sign up for a mathematics module at the Open University, Milton Keynes, United Kingdom.  I had a full-time job and had been away from formal education for 15 years.  I took up the study of mathematics as a hobby, without any particular plans to complete a degree.<p>One module led to another and earlier this year I completed my Master&#x27;s in Mathematics with Distinction.<p>I&#x27;ve written a blog post about my experience over these six years, including a very high-level overview of the topics I studied:<p><a href=\"https:&#x2F;&#x2F;susam.net&#x2F;msc-maths.html\" rel=\"nofollow\">https:&#x2F;&#x2F;susam.net&#x2F;msc-maths.html</a><p>Thank you, HN, and in particular @EliRivers, whose comment got me started on what turned out to be a very rewarding six-year hobby project!",
      "time": 1796669169,
      "title": "Thank You HN: Six Years of Mathematics",
      "type": "story"
    },
    {
      "by": "mtlynch",
      "descendants": 13,
      "id": 50803168,
      "kids": [
        50804771,
        50804560,
        50804759,
        50804819,
        50804690,
        50804197,
        50804462,
        50804068
      ],
      "score": 124,
      "time": 1796693575,
      "title": "Finding a zero-day RCE in Zoom's custom video codec",
      "type": "story",
      "url": "https://mrbruh.com/zoom/"
    },
    {
      "by": "dylanhouli",
      "descendants": 474,
      "id": 50797973,
      "kids": [
        50802174,
        50800133,
        50804921,
        50804934,
        50800977,
        50802505,
        50801689,
        50800942,
        50798465,
        50799284,
        50804740,
        50799523,
        50804913,
        50804818,
        50802097,
        50804734,
        50804638,
        50804419,
        50804330,
        50804035,
        50802527,
        50803851,
        50800850,
        50802010,
        50798260,
        50800029,
        50802743,
        50802380,
        50803914,
        50802378,
        50804458,
        50800573,
        50804254,
        50800026,
        50804210,
        50798437,
        50804161,
        50804257,
        50804805,
        50801480,
        50800600,
        50799970,
        50798354,
        50801173,
        50803597,
        50798413,
        50799907,
        50800868,
        50802314,
        50801862,
        50804017,
        50802872,
        50800962,
        50803999,
        50803840,
        50798425,
        50804114,
        50803448,
        50802594,
        50798637,
        50804434,
        50801766,
        50801987,
        50798214,
        50802054,
        50802474,
        50800094,
        50801223,
        50799054,
        50801000,
        50804439,
        50801574,
        50803936,
        50802584,
        50804151,
        50803670,
        50802715,
        50798475,
        50798608,
        50802595,
        50803676,
        50801790,
        50803086,
        50801874,
        50800769,
        50802655,
        50802250,
        50799843,
        50803531,
        50799041,
        50802430,
        50802359,
        50803071,
        50802229,
        50802365,
        50804603,
        50803426,
        50800247,
        50801270,
        50802922,
        50801089,
        50798448,
        50803128,
        50803864,
        50798747,
        50802383,
        50803509,
        50803432,
        50799975,
        50802101,
        50801058,
        50798723,
        50800836,
        50800987,
        50802625,
        50799832,
        50798394,
        50802829,
        50801010,
        50798317,
        50802514,
        50803334,
        50804568,
        50798664,
        50802289,
        50798498,
        50804764,
        50798310,
        50803931,
        50798173,
        50802442,
        50798359,
        50798196,
        50803638,
        50800986,
        50800840,
        50803884,
        50801029,
        50803315,
        50804064,
        50800893,
        50802427,
        50801983,
        50799940,
        50802754,
        50801017,
        50798905,
        50801532,
        50804246,
        50798449,
        50801980,
        50801937,
        50800540,
        50802853,
        50802037,
        50801373,
        50802795,
        50798506,
        50802537,
        50798440,
        50802581,
        50802352,
        50802901,
        50800081,
        50804362,
        50804863,
        50804325,
        50798482,
        50798381,
        50801550,
        50803313,
        50802638,
        50798724,
        50801537,
        50803443,
        50802429,
        50801955,
        50802201,
        50801323,
        50802207,
        50798687,
        50804148,
        50799909,
        50800343,
        50799034,
        50798375,
        50801947,
        50803972,
        50802498,
        50803959,
        50801210,
        50802141,
        50804403,
        50800616,
        50801397,
        50798100,
        50801209,
        50798614,
        50803525,
        50801742,
        50803784,
        50801241,
        50802662,
        50802493,
        50802240,
        50802149,
        50801489,
        50801858,
        50801811,
        50804153,
        50801534,
        50801450,
        50801440,
        50801327,
        50801314,
        50801298,
        50801251,
        50801091,
        50800423,
        50800382,
        50799997,
        50799886,
        50798427,
        50798348,
        50801171,
        50798231,
        50804494,
        50798123,
        50802173,
        50798274,
        50804922,
        50804862,
        50802416,
        50804762,
        50803860,
        50804661,
        50802046,
        50802124,
        50802209,
        50803265,
        50803158,
        50798976,
        50803600,
        50803515,
        50800097,
        50801428,
        50801791,
        50802222,
        50802980,
        50800027,
        50802674,
        50804636
      ],
      "score": 533,
      "text": "I spent the last 3 years or so and ~3.1k hours building a time tracker that I always wished existed.<p>I was proud of a small design for the timer I had put into the app, so I shared it on Reddit. Soon after, even though I had only really asked for feedback on the timer design, someone came into the thread and scoffed at the app taking me a few years to make, claiming they could &quot;clone it with AI&quot; in 25 minutes.<p>They came back 5 minutes later with said clone, and although it was extremely broken and I know from experience that its the last 10% of a project that really takes the most time, it got under my skin.<p>It also just has me thinking now that if AI continues developing at its current pace and _can_ eventually just one shot entire apps in a single day (which by the rate things are going, doesn&#x27;t seem all that far fetched when looking 5-10 years into the future) what&#x27;s the point in learning these things?<p>If someone like me is looking to build skills that they hope will be marketable in the future, what are we supposed to focus on now? How are we supposed to know what won&#x27;t just be made obsolete by a smarter computer?<p>The reason the time tracker I built took me so long is I did things wrong many times and had to go back and rebuild them. I learned about time zones, handling offline + syncing across devices, indexedDB, matching up state across tabs, web locks, lots of cool tech and it was all interesting and fun, but I was also hoping these skills I spent time on would contribute to a career down the road.<p>Now I&#x27;m not so sure. And I don&#x27;t know what to focus on next. I like learning, but I also need to make money to survive. Do I start a poop scooping business or something?<p>How am I supposed to know what to invest my time into career-wise when things are changing so quickly?",
      "time": 1796665056,
      "title": "Ask HN: Is learning a waste of time?",
      "type": "story"
    },
    {
      "by": "lnyan",
      "descendants": 10,
      "id": 50803387,
      "kids": [
        50804238,
        50804852,
        50804878,
        50804808,
        50804696,
        50803828,
        50804039
      ],
      "score": 72,
      "time": 1796695403,
      "title": "Neural Deformable Optimizer: a learned iterative solver for cloth simulation",
      "type": "story",
      "url": "https://zhoujingyu.com/nedo/"
    },
    {
      "by": "talboren",
      "descendants": 65,
      "id": 50800830,
      "kids": [
        50803735,
        50804074,
        50800912,
        50801404,
        50801277,
        50801572,
        50802972,
        50803811,
        50803327,
        50801996,
        50802055,
        50804387,
        50801170,
        50802855,
        50803498,
        50803362,
        50804486,
        50801253,
        50802533,
        50801378,
        50801864
      ],
      "score": 224,
      "time": 1796678441,
      "title": "21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets",
      "type": "story",
      "url": "https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/"
    },
    {
      "by": "haunter",
      "descendants": 34,
      "id": 50767286,
      "kids": [
        50804912,
        50804237,
        50804162,
        50804652,
        50804779,
        50804885,
        50804152,
        50804487,
        50804540,
        50804837
      ],
      "score": 38,
      "time": 1796420433,
      "title": "Real Tracks Are Becoming Too Expensive for Racing Games",
      "type": "story",
      "url": "https://www.thedrive.com/news/real-tracks-are-becoming-too-expensive-for-racing-games"
    },
    {
      "by": "nathanfig",
      "descendants": 289,
      "id": 50797510,
      "kids": [
        50800620,
        50800945,
        50798897,
        50798184,
        50798097,
        50804018,
        50799937,
        50800479,
        50798401,
        50801543,
        50800290,
        50798697,
        50801432,
        50801263,
        50799536,
        50799082,
        50800445,
        50798631,
        50800189,
        50798698,
        50800650,
        50801416,
        50799460,
        50799783,
        50801614,
        50800367,
        50802094,
        50804300,
        50802159,
        50800695,
        50802619,
        50804311,
        50798654,
        50801306,
        50800749,
        50799978,
        50798213,
        50799510,
        50799607,
        50799391,
        50801245,
        50803698,
        50801435,
        50800560,
        50799614,
        50798695,
        50804778,
        50802913,
        50802091,
        50798346,
        50798651,
        50799261,
        50800125,
        50797978,
        50799831,
        50799740,
        50798276
      ],
      "score": 513,
      "time": 1796662854,
      "title": "They are vibecoding in the field",
      "type": "story",
      "url": "https://fig.blue/posts/they-are-vibecoding-in-the-field/"
    },
    {
      "by": "handfuloflight",
      "descendants": 100,
      "id": 50799662,
      "kids": [
        50801003,
        50800331,
        50803318,
        50800863,
        50800397,
        50801528,
        50800450,
        50802688,
        50800234,
        50801426,
        50801973,
        50799731,
        50800682,
        50803930,
        50803552,
        50801159,
        50800340,
        50800313,
        50800065,
        50801433,
        50801842,
        50801424,
        50801126,
        50802569,
        50802024,
        50800107,
        50800116,
        50801088,
        50804841,
        50804562,
        50804323,
        50801792,
        50800821,
        50800119,
        50800900,
        50802782,
        50800263
      ],
      "score": 325,
      "time": 1796672994,
      "title": "Cohere Transcribe 2: Open-Weight Speech Recognition",
      "type": "story",
      "url": "https://cohere.com/blog/transcribe-2"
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
      "title": "Sans AI reads fine to AI. It doesn't read at all to me",
      "url": "https://xogium.me/sans-ai-reads-fine-to-ai",
      "score": 50,
      "comments": 23,
      "tags": [
        "a11y"
      ],
      "id": "zvdlk0"
    },
    {
      "title": "The Tech Stack for My First Book",
      "url": "https://refactoringenglish.com/blog/tech-stack-first-book/",
      "score": 20,
      "comments": 20,
      "tags": [
        "programming"
      ],
      "id": "kffzv8"
    },
    {
      "title": "Document Everything",
      "url": "https://gracefulliberty.com/articles/document-everything/",
      "score": 22,
      "comments": 9,
      "tags": [
        "practices"
      ],
      "id": "y9vqdq"
    },
    {
      "title": "Economics be damned",
      "url": "https://blog.happyfellow.dev/economics-be-damned/",
      "score": 25,
      "comments": 35,
      "tags": [
        "practices"
      ],
      "id": "umppdv"
    },
    {
      "title": "Yes, P-256 is probably cooked",
      "url": "https://www.int08h.com/post/how-cooked-are-your-keys/",
      "score": 32,
      "comments": 80,
      "tags": [
        "security"
      ],
      "id": "vjmkx5"
    },
    {
      "title": "Unprivileged Linux TCP port hijack (CVE-2026-143532)",
      "url": "https://agus.red/writeups/tcp-port-hijack/",
      "score": 11,
      "comments": 3,
      "tags": [
        "linux",
        "security"
      ],
      "id": "cwtdvk"
    },
    {
      "title": "Security incident follow-up",
      "url": "https://hex.pm/blog/security-incident-follow-up",
      "score": 26,
      "comments": 1,
      "tags": [
        "elixir",
        "erlang",
        "gleam",
        "security"
      ],
      "id": "kyajp0"
    },
    {
      "title": "Finding a zero-day RCE in Zoom's custom video codec",
      "url": "https://mrbruh.com/zoom/",
      "score": 9,
      "comments": 0,
      "tags": [
        "security"
      ],
      "id": "8fy0mt"
    }
  ]
}
```

## 3. Growing Tech Niches

**Query:** What tech niches are growing where clients may pay?

**Command:**
```bash
node bin/main.js --json github -s monthly -l python ; node bin/main.js --json github -s monthly -l typescript ; node bin/main.js --json devto -s top -c 10
```

**Output:**
```text
- Fetching feeds...
{
  "source": "github",
  "since": "monthly",
  "language": "python",
  "items": [
    {
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3447,
      "added_stars": 31033,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "elementalsouls",
          "href": "https://github.com/elementalsouls",
          "avatar": "https://avatars.githubusercontent.com/u/49252733"
        },
        {
          "username": "injectifytest",
          "href": "https://github.com/injectifytest",
          "avatar": "https://avatars.githubusercontent.com/u/66463177"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        }
      ]
    },
    {
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 24092,
      "added_stars": 17676,
      "builtBy": [
        {
          "username": "rlancemartin",
          "href": "https://github.com/rlancemartin",
          "avatar": "https://avatars.githubusercontent.com/u/122662504"
        },
        {
          "username": "klazuka",
          "href": "https://github.com/klazuka",
          "avatar": "https://avatars.githubusercontent.com/u/84525"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cj-ant",
          "href": "https://github.com/cj-ant",
          "avatar": "https://avatars.githubusercontent.com/u/286490957"
        },
        {
          "username": "ericharmeling",
          "href": "https://github.com/ericharmeling",
          "avatar": "https://avatars.githubusercontent.com/u/27286675"
        }
      ]
    },
    {
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7485,
      "added_stars": 15187,
      "builtBy": [
        {
          "username": "mvanhorn",
          "href": "https://github.com/mvanhorn",
          "avatar": "https://avatars.githubusercontent.com/u/455140"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "tmchow",
          "href": "https://github.com/tmchow",
          "avatar": "https://avatars.githubusercontent.com/u/517103"
        },
        {
          "username": "iliaal",
          "href": "https://github.com/iliaal",
          "avatar": "https://avatars.githubusercontent.com/u/158724"
        }
      ]
    },
    {
      "author": "HKUDS",
      "repo": "CLI-Anything",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/CLI-Anything",
      "desc": "\"CLI-Anything: Making ALL Software Agent-Native\" -- CLI-Hub: https://clianything.cc/",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6642,
      "added_stars": 13558,
      "builtBy": [
        {
          "username": "yuh-yang",
          "href": "https://github.com/yuh-yang",
          "avatar": "https://avatars.githubusercontent.com/u/43330997"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "AiMiDi",
          "href": "https://github.com/AiMiDi",
          "avatar": "https://avatars.githubusercontent.com/u/76622021"
        },
        {
          "username": "omerarslan0",
          "href": "https://github.com/omerarslan0",
          "avatar": "https://avatars.githubusercontent.com/u/76780961"
        },
        {
          "username": "hito0512",
          "href": "https://github.com/hito0512",
          "avatar": "https://avatars.githubusercontent.com/u/26110883"
        }
      ]
    },
    {
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 9161,
      "added_stars": 6560,
      "builtBy": [
        {
          "username": "p-e-w",
          "href": "https://github.com/p-e-w",
          "avatar": "https://avatars.githubusercontent.com/u/2702526"
        },
        {
          "username": "Vinay-Umrethe",
          "href": "https://github.com/Vinay-Umrethe",
          "avatar": "https://avatars.githubusercontent.com/u/175500353"
        },
        {
          "username": "anrp",
          "href": "https://github.com/anrp",
          "avatar": "https://avatars.githubusercontent.com/u/1325515"
        },
        {
          "username": "spikymoth",
          "href": "https://github.com/spikymoth",
          "avatar": "https://avatars.githubusercontent.com/u/133602907"
        }
      ]
    },
    {
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1151,
      "added_stars": 10248,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "kajisho5",
          "href": "https://github.com/kajisho5",
          "avatar": "https://avatars.githubusercontent.com/u/20648875"
        },
        {
          "username": "Ethereal49",
          "href": "https://github.com/Ethereal49",
          "avatar": "https://avatars.githubusercontent.com/u/128294874"
        }
      ]
    },
    {
      "author": "tradermonty",
      "repo": "claude-trading-skills",
      "avatar": "https://github.com/tradermonty.png",
      "repo_link": "https://github.com/tradermonty/claude-trading-skills",
      "desc": "Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1539,
      "added_stars": 6495,
      "builtBy": [
        {
          "username": "tradermonty",
          "href": "https://github.com/tradermonty",
          "avatar": "https://avatars.githubusercontent.com/u/205491838"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "pinewhite",
          "href": "https://github.com/pinewhite",
          "avatar": "https://avatars.githubusercontent.com/u/141511080"
        },
        {
          "username": "Max-Reisinger",
          "href": "https://github.com/Max-Reisinger",
          "avatar": "https://avatars.githubusercontent.com/u/84220930"
        }
      ]
    },
    {
      "author": "ZhuLinsen",
      "repo": "daily_stock_analysis",
      "avatar": "https://github.com/ZhuLinsen.png",
      "repo_link": "https://github.com/ZhuLinsen/daily_stock_analysis",
      "desc": "LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。 LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 59727,
      "added_stars": 9253,
      "builtBy": [
        {
          "username": "ZhuLinsen",
          "href": "https://github.com/ZhuLinsen",
          "avatar": "https://avatars.githubusercontent.com/u/42829555"
        },
        {
          "username": "massif-01",
          "href": "https://github.com/massif-01",
          "avatar": "https://avatars.githubusercontent.com/u/176381099"
        },
        {
          "username": "freesme",
          "href": "https://github.com/freesme",
          "avatar": "https://avatars.githubusercontent.com/u/56824280"
        },
        {
          "username": "Activer007",
          "href": "https://github.com/Activer007",
          "avatar": "https://avatars.githubusercontent.com/u/30621586"
        },
        {
          "username": "birdxs",
          "href": "https://github.com/birdxs",
          "avatar": "https://avatars.githubusercontent.com/u/36181736"
        }
      ]
    },
    {
      "author": "jingyaogong",
      "repo": "minimind",
      "avatar": "https://github.com/jingyaogong.png",
      "repo_link": "https://github.com/jingyaogong/minimind",
      "desc": "🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 9977,
      "added_stars": 11195,
      "builtBy": [
        {
          "username": "jingyaogong",
          "href": "https://github.com/jingyaogong",
          "avatar": "https://avatars.githubusercontent.com/u/62287848"
        },
        {
          "username": "iomgaa-ycz",
          "href": "https://github.com/iomgaa-ycz",
          "avatar": "https://avatars.githubusercontent.com/u/124225682"
        },
        {
          "username": "Linxiushen",
          "href": "https://github.com/Linxiushen",
          "avatar": "https://avatars.githubusercontent.com/u/142557582"
        },
        {
          "username": "basil-k-aji-dev",
          "href": "https://github.com/basil-k-aji-dev",
          "avatar": "https://avatars.githubusercontent.com/u/70605804"
        },
        {
          "username": "readlnh",
          "href": "https://github.com/readlnh",
          "avatar": "https://avatars.githubusercontent.com/u/16349082"
        }
      ]
    },
    {
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 16896,
      "added_stars": 14411,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "viettranx",
          "href": "https://github.com/viettranx",
          "avatar": "https://avatars.githubusercontent.com/u/3197896"
        },
        {
          "username": "mrgoonie",
          "href": "https://github.com/mrgoonie",
          "avatar": "https://avatars.githubusercontent.com/u/6857382"
        },
        {
          "username": "clark-cant",
          "href": "https://github.com/clark-cant",
          "avatar": "https://avatars.githubusercontent.com/u/127024890"
        },
        {
          "username": "ia-abatista",
          "href": "https://github.com/ia-abatista",
          "avatar": "https://avatars.githubusercontent.com/u/231322256"
        }
      ]
    },
    {
      "author": "NVIDIA",
      "repo": "auto-ontology",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/auto-ontology",
      "desc": "Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1804,
      "added_stars": 10038,
      "builtBy": [
        {
          "username": "DinaLaptii",
          "href": "https://github.com/DinaLaptii",
          "avatar": "https://avatars.githubusercontent.com/u/263323607"
        },
        {
          "username": "yuvalshkolar",
          "href": "https://github.com/yuvalshkolar",
          "avatar": "https://avatars.githubusercontent.com/u/21292702"
        },
        {
          "username": "liavnave",
          "href": "https://github.com/liavnave",
          "avatar": "https://avatars.githubusercontent.com/u/29655923"
        },
        {
          "username": "liofnv",
          "href": "https://github.com/liofnv",
          "avatar": "https://avatars.githubusercontent.com/u/263700388"
        },
        {
          "username": "ftatiana-nv",
          "href": "https://github.com/ftatiana-nv",
          "avatar": "https://avatars.githubusercontent.com/u/263323788"
        }
      ]
    },
    {
      "author": "sherlock-project",
      "repo": "sherlock",
      "avatar": "https://github.com/sherlock-project.png",
      "repo_link": "https://github.com/sherlock-project/sherlock",
      "desc": "Hunt down social media accounts by username across social networks",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 13806,
      "added_stars": 22614,
      "builtBy": [
        {
          "username": "sdushantha",
          "href": "https://github.com/sdushantha",
          "avatar": "https://avatars.githubusercontent.com/u/27065646"
        },
        {
          "username": "hoadlck",
          "href": "https://github.com/hoadlck",
          "avatar": "https://avatars.githubusercontent.com/u/1666888"
        },
        {
          "username": "ppfeister",
          "href": "https://github.com/ppfeister",
          "avatar": "https://avatars.githubusercontent.com/u/33327613"
        },
        {
          "username": "TheYahya",
          "href": "https://github.com/TheYahya",
          "avatar": "https://avatars.githubusercontent.com/u/15307244"
        },
        {
          "username": "Czechball",
          "href": "https://github.com/Czechball",
          "avatar": "https://avatars.githubusercontent.com/u/13371865"
        }
      ]
    },
    {
      "author": "blader",
      "repo": "humanizer",
      "avatar": "https://github.com/blader.png",
      "repo_link": "https://github.com/blader/humanizer",
      "desc": "Agent skill that removes signs of AI-generated writing from text",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6168,
      "added_stars": 12354,
      "builtBy": [
        {
          "username": "blader",
          "href": "https://github.com/blader",
          "avatar": "https://avatars.githubusercontent.com/u/1672"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "mvanhorn",
          "href": "https://github.com/mvanhorn",
          "avatar": "https://avatars.githubusercontent.com/u/455140"
        },
        {
          "username": "Scott-Emberson",
          "href": "https://github.com/Scott-Emberson",
          "avatar": "https://avatars.githubusercontent.com/u/8268155"
        },
        {
          "username": "warp-agent",
          "href": "https://github.com/warp-agent",
          "avatar": "https://avatars.githubusercontent.com/u/243858445"
        }
      ]
    },
    {
      "author": "Jakeschincariol",
      "repo": "instagram-agent-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/instagram-agent-skill",
      "desc": "Thirteen Claude skills that run an Instagram account: Reels off 26 scored hook formulas, a viral research skill, a caption linter, and a humanizer. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1964,
      "added_stars": 7307,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Jakeschincariol",
          "href": "https://github.com/Jakeschincariol",
          "avatar": "https://avatars.githubusercontent.com/u/196724947"
        }
      ]
    },
    {
      "author": "Jakeschincariol",
      "repo": "founder-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/founder-skill",
      "desc": "Eleven free Claude skills that test a business before you launch it: a board trained on Hormozi, Thiel and Jobs, a marketing director, a CFO, and a consumer panel of 100 buyer agents. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 799,
      "added_stars": 3554,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Jakeschincariol",
          "href": "https://github.com/Jakeschincariol",
          "avatar": "https://avatars.githubusercontent.com/u/196724947"
        }
      ]
    },
    {
      "author": "anthropics",
      "repo": "claude-quickstarts",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-quickstarts",
      "desc": "A collection of projects designed to help developers quickly get started with building deployable applications using the Claude API",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3640,
      "added_stars": 3094,
      "builtBy": [
        {
          "username": "cj-ant",
          "href": "https://github.com/cj-ant",
          "avatar": "https://avatars.githubusercontent.com/u/286490957"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "x5a",
          "href": "https://github.com/x5a",
          "avatar": "https://avatars.githubusercontent.com/u/4421754"
        },
        {
          "username": "alexalbertt",
          "href": "https://github.com/alexalbertt",
          "avatar": "https://avatars.githubusercontent.com/u/34638987"
        },
        {
          "username": "zealoushacker",
          "href": "https://github.com/zealoushacker",
          "avatar": "https://avatars.githubusercontent.com/u/346275"
        }
      ]
    },
    {
      "author": "ethanplusai",
      "repo": "sellbird",
      "avatar": "https://github.com/ethanplusai.png",
      "repo_link": "https://github.com/ethanplusai/sellbird",
      "desc": "Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1901,
      "added_stars": 4212,
      "builtBy": [
        {
          "username": "ethanplusai",
          "href": "https://github.com/ethanplusai",
          "avatar": "https://avatars.githubusercontent.com/u/249879463"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "gabrielaoimevbore-beep",
          "href": "https://github.com/gabrielaoimevbore-beep",
          "avatar": "https://avatars.githubusercontent.com/u/324858924"
        },
        {
          "username": "thekasyap",
          "href": "https://github.com/thekasyap",
          "avatar": "https://avatars.githubusercontent.com/u/113460291"
        },
        {
          "username": "xiaoheiai4719-collab",
          "href": "https://github.com/xiaoheiai4719-collab",
          "avatar": "https://avatars.githubusercontent.com/u/336808523"
        }
      ]
    },
    {
      "author": "ahujasid",
      "repo": "mcp-for-blender",
      "avatar": "https://github.com/ahujasid.png",
      "repo_link": "https://github.com/ahujasid/mcp-for-blender",
      "desc": "Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3493,
      "added_stars": 4321,
      "builtBy": [
        {
          "username": "ahujasid",
          "href": "https://github.com/ahujasid",
          "avatar": "https://avatars.githubusercontent.com/u/11807284"
        },
        {
          "username": "ElgoogUdiab",
          "href": "https://github.com/ElgoogUdiab",
          "avatar": "https://avatars.githubusercontent.com/u/28426666"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "siddikisahil47",
          "href": "https://github.com/siddikisahil47",
          "avatar": "https://avatars.githubusercontent.com/u/134954614"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        }
      ]
    },
    {
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2522,
      "added_stars": 2969,
      "builtBy": [
        {
          "username": "bradautomates",
          "href": "https://github.com/bradautomates",
          "avatar": "https://avatars.githubusercontent.com/u/186665980"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "PostHog",
      "repo": "posthog",
      "avatar": "https://github.com/PostHog.png",
      "repo_link": "https://github.com/PostHog/posthog",
      "desc": "🦔 PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3785,
      "added_stars": 823,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Gilbert09",
          "href": "https://github.com/Gilbert09",
          "avatar": "https://avatars.githubusercontent.com/u/1459269"
        },
        {
          "username": "pauldambra",
          "href": "https://github.com/pauldambra",
          "avatar": "https://avatars.githubusercontent.com/u/984817"
        }
      ]
    },
    {
      "author": "homeassistant-ai",
      "repo": "ha-mcp",
      "avatar": "https://github.com/homeassistant-ai.png",
      "repo_link": "https://github.com/homeassistant-ai/ha-mcp",
      "desc": "Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 489,
      "added_stars": 2894,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "kingpanther13",
          "href": "https://github.com/kingpanther13",
          "avatar": "https://avatars.githubusercontent.com/u/25392815"
        },
        {
          "username": "julienld",
          "href": "https://github.com/julienld",
          "avatar": "https://avatars.githubusercontent.com/u/3122659"
        }
      ]
    }
  ]
}
- Fetching feeds...
{
  "source": "github",
  "since": "monthly",
  "language": "typescript",
  "items": [
    {
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1806,
      "added_stars": 8521,
      "builtBy": [
        {
          "username": "JLXIA",
          "href": "https://github.com/JLXIA",
          "avatar": "https://avatars.githubusercontent.com/u/43076783"
        },
        {
          "username": "davideast",
          "href": "https://github.com/davideast",
          "avatar": "https://avatars.githubusercontent.com/u/4570265"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "Emp1500",
          "href": "https://github.com/Emp1500",
          "avatar": "https://avatars.githubusercontent.com/u/201552351"
        },
        {
          "username": "dalmaer",
          "href": "https://github.com/dalmaer",
          "avatar": "https://avatars.githubusercontent.com/u/4770"
        }
      ]
    },
    {
      "author": "backnotprop",
      "repo": "plannotator",
      "avatar": "https://github.com/backnotprop.png",
      "repo_link": "https://github.com/backnotprop/plannotator",
      "desc": "The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1405,
      "added_stars": 7015,
      "builtBy": [
        {
          "username": "backnotprop",
          "href": "https://github.com/backnotprop",
          "avatar": "https://avatars.githubusercontent.com/u/7244317"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Juupeee",
          "href": "https://github.com/Juupeee",
          "avatar": "https://avatars.githubusercontent.com/u/127651222"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "Raj1v",
          "href": "https://github.com/Raj1v",
          "avatar": "https://avatars.githubusercontent.com/u/2659756"
        }
      ]
    },
    {
      "author": "pingdotgg",
      "repo": "t3code",
      "avatar": "https://github.com/pingdotgg.png",
      "repo_link": "https://github.com/pingdotgg/t3code",
      "desc": "The best way to control Claude Code, Codex and more from any computer or phone",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 15876,
      "added_stars": 42034,
      "builtBy": [
        {
          "username": "juliusmarminge",
          "href": "https://github.com/juliusmarminge",
          "avatar": "https://avatars.githubusercontent.com/u/51714798"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "maria-rcks",
          "href": "https://github.com/maria-rcks",
          "avatar": "https://avatars.githubusercontent.com/u/254055478"
        },
        {
          "username": "t3dotgg",
          "href": "https://github.com/t3dotgg",
          "avatar": "https://avatars.githubusercontent.com/u/6751787"
        },
        {
          "username": "saphid",
          "href": "https://github.com/saphid",
          "avatar": "https://avatars.githubusercontent.com/u/4596216"
        }
      ]
    },
    {
      "author": "milind-soni",
      "repo": "OpenMausBot",
      "avatar": "https://github.com/milind-soni.png",
      "repo_link": "https://github.com/milind-soni/OpenMausBot",
      "desc": "Open-source Grok Bot alternative with a virtual machine that bots can use",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4455,
      "added_stars": 15264,
      "builtBy": [
        {
          "username": "milind-soni",
          "href": "https://github.com/milind-soni",
          "avatar": "https://avatars.githubusercontent.com/u/46266943"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "AdityaUmale",
          "href": "https://github.com/AdityaUmale",
          "avatar": "https://avatars.githubusercontent.com/u/146627237"
        },
        {
          "username": "aivsomkar",
          "href": "https://github.com/aivsomkar",
          "avatar": "https://avatars.githubusercontent.com/u/255997030"
        },
        {
          "username": "robinsonnblack",
          "href": "https://github.com/robinsonnblack",
          "avatar": "https://avatars.githubusercontent.com/u/331326017"
        }
      ]
    },
    {
      "author": "nightly-labs",
      "repo": "openbot",
      "avatar": "https://github.com/nightly-labs.png",
      "repo_link": "https://github.com/nightly-labs/openbot",
      "desc": "A local-first desktop workspace for persistent AI teammates. Run Codex, Claude, and Grok with dedicated workspaces, task queues, file sharing, browser control, and agent-to-agent collaboration.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1465,
      "added_stars": 8924,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Sniezka1927",
          "href": "https://github.com/Sniezka1927",
          "avatar": "https://avatars.githubusercontent.com/u/48182795"
        },
        {
          "username": "NorbertBodziony",
          "href": "https://github.com/NorbertBodziony",
          "avatar": "https://avatars.githubusercontent.com/u/38857779"
        },
        {
          "username": "nrb-dev",
          "href": "https://github.com/nrb-dev",
          "avatar": "https://avatars.githubusercontent.com/u/90916274"
        }
      ]
    },
    {
      "author": "cursor",
      "repo": "plugins",
      "avatar": "https://github.com/cursor.png",
      "repo_link": "https://github.com/cursor/plugins",
      "desc": "Cursor plugin specification and official plugins",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2693,
      "added_stars": 6752,
      "builtBy": [
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "poteto",
          "href": "https://github.com/poteto",
          "avatar": "https://avatars.githubusercontent.com/u/1390709"
        },
        {
          "username": "djiang-jq",
          "href": "https://github.com/djiang-jq",
          "avatar": "https://avatars.githubusercontent.com/u/257394719"
        },
        {
          "username": "minupalaniappan",
          "href": "https://github.com/minupalaniappan",
          "avatar": "https://avatars.githubusercontent.com/u/2145689"
        },
        {
          "username": "ericzakariasson",
          "href": "https://github.com/ericzakariasson",
          "avatar": "https://avatars.githubusercontent.com/u/25622412"
        }
      ]
    },
    {
      "author": "firecrawl",
      "repo": "firecrawl",
      "avatar": "https://github.com/firecrawl.png",
      "repo_link": "https://github.com/firecrawl/firecrawl",
      "desc": "Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11555,
      "added_stars": 19316,
      "builtBy": [
        {
          "username": "nickscamara",
          "href": "https://github.com/nickscamara",
          "avatar": "https://avatars.githubusercontent.com/u/20311743"
        },
        {
          "username": "mogery",
          "href": "https://github.com/mogery",
          "avatar": "https://avatars.githubusercontent.com/u/66118807"
        },
        {
          "username": "rafaelsideguide",
          "href": "https://github.com/rafaelsideguide",
          "avatar": "https://avatars.githubusercontent.com/u/150964962"
        },
        {
          "username": "abimaelmartell",
          "href": "https://github.com/abimaelmartell",
          "avatar": "https://avatars.githubusercontent.com/u/1450169"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "lobehub",
      "repo": "lobehub",
      "avatar": "https://github.com/lobehub.png",
      "repo_link": "https://github.com/lobehub/lobehub",
      "desc": "🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 16409,
      "added_stars": 2401,
      "builtBy": [
        {
          "username": "arvinxx",
          "href": "https://github.com/arvinxx",
          "avatar": "https://avatars.githubusercontent.com/u/28616219"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "semantic-release-bot",
          "href": "https://github.com/semantic-release-bot",
          "avatar": "https://avatars.githubusercontent.com/u/32174276"
        },
        {
          "username": "tjx666",
          "href": "https://github.com/tjx666",
          "avatar": "https://avatars.githubusercontent.com/u/41773861"
        }
      ]
    },
    {
      "author": "vercel-labs",
      "repo": "skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/skills",
      "desc": "The open agent skills tool - npx skills",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3813,
      "added_stars": 4360,
      "builtBy": [
        {
          "username": "quuu",
          "href": "https://github.com/quuu",
          "avatar": "https://avatars.githubusercontent.com/u/32676955"
        },
        {
          "username": "antfu",
          "href": "https://github.com/antfu",
          "avatar": "https://avatars.githubusercontent.com/u/11247099"
        },
        {
          "username": "antfubot",
          "href": "https://github.com/antfubot",
          "avatar": "https://avatars.githubusercontent.com/u/291667613"
        },
        {
          "username": "huozhi",
          "href": "https://github.com/huozhi",
          "avatar": "https://avatars.githubusercontent.com/u/4800338"
        }
      ]
    },
    {
      "author": "ag-ui-protocol",
      "repo": "ag-ui",
      "avatar": "https://github.com/ag-ui-protocol.png",
      "repo_link": "https://github.com/ag-ui-protocol/ag-ui",
      "desc": "AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2027,
      "added_stars": 5749,
      "builtBy": [
        {
          "username": "ranst91",
          "href": "https://github.com/ranst91",
          "avatar": "https://avatars.githubusercontent.com/u/11162004"
        },
        {
          "username": "contextablemark",
          "href": "https://github.com/contextablemark",
          "avatar": "https://avatars.githubusercontent.com/u/215433208"
        },
        {
          "username": "mme",
          "href": "https://github.com/mme",
          "avatar": "https://avatars.githubusercontent.com/u/247775"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "jpr5",
          "href": "https://github.com/jpr5",
          "avatar": "https://avatars.githubusercontent.com/u/86957"
        }
      ]
    },
    {
      "author": "microsoft",
      "repo": "playwright",
      "avatar": "https://github.com/microsoft.png",
      "repo_link": "https://github.com/microsoft/playwright",
      "desc": "Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7118,
      "added_stars": 2688,
      "builtBy": [
        {
          "username": "pavelfeldman",
          "href": "https://github.com/pavelfeldman",
          "avatar": "https://avatars.githubusercontent.com/u/883973"
        },
        {
          "username": "dgozman",
          "href": "https://github.com/dgozman",
          "avatar": "https://avatars.githubusercontent.com/u/9881434"
        },
        {
          "username": "yury-s",
          "href": "https://github.com/yury-s",
          "avatar": "https://avatars.githubusercontent.com/u/9798949"
        },
        {
          "username": "mxschmitt",
          "href": "https://github.com/mxschmitt",
          "avatar": "https://avatars.githubusercontent.com/u/17984549"
        },
        {
          "username": "aslushnikov",
          "href": "https://github.com/aslushnikov",
          "avatar": "https://avatars.githubusercontent.com/u/746130"
        }
      ]
    },
    {
      "author": "Vincentwei1021",
      "repo": "video-shotcraft",
      "avatar": "https://github.com/Vincentwei1021.png",
      "repo_link": "https://github.com/Vincentwei1021/video-shotcraft",
      "desc": "AI video skill for Claude Code & Codex — cinematic, editable product promos with Remotion: 124 shot recipe cards, 150 motion previews, beat sync, sound design, Motion Workbench & JianYing (CapCut CN) export.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2312,
      "added_stars": 8099,
      "builtBy": [
        {
          "username": "Vincentwei1021",
          "href": "https://github.com/Vincentwei1021",
          "avatar": "https://avatars.githubusercontent.com/u/18239147"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "skyzhao1223",
          "href": "https://github.com/skyzhao1223",
          "avatar": "https://avatars.githubusercontent.com/u/15373810"
        },
        {
          "username": "Nombah501",
          "href": "https://github.com/Nombah501",
          "avatar": "https://avatars.githubusercontent.com/u/184250974"
        }
      ]
    },
    {
      "author": "tashfeenahmed",
      "repo": "freellmapi",
      "avatar": "https://github.com/tashfeenahmed.png",
      "repo_link": "https://github.com/tashfeenahmed/freellmapi",
      "desc": "10.1 billion tokens per month. 87 free LLM providers. 1,313 free model endpoints. All behind one /v1 endpoint, plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9365,
      "added_stars": 14905,
      "builtBy": [
        {
          "username": "tashfeenahmed",
          "href": "https://github.com/tashfeenahmed",
          "avatar": "https://avatars.githubusercontent.com/u/9307356"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "suantea",
          "href": "https://github.com/suantea",
          "avatar": "https://avatars.githubusercontent.com/u/108558399"
        },
        {
          "username": "tashdroid",
          "href": "https://github.com/tashdroid",
          "avatar": "https://avatars.githubusercontent.com/u/319142293"
        },
        {
          "username": "OhOkThisIsFine",
          "href": "https://github.com/OhOkThisIsFine",
          "avatar": "https://avatars.githubusercontent.com/u/102485413"
        }
      ]
    },
    {
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 10543,
      "added_stars": 45210,
      "builtBy": [
        {
          "username": "nwparker",
          "href": "https://github.com/nwparker",
          "avatar": "https://avatars.githubusercontent.com/u/4138956"
        },
        {
          "username": "brennanb2025",
          "href": "https://github.com/brennanb2025",
          "avatar": "https://avatars.githubusercontent.com/u/79079362"
        },
        {
          "username": "AmethystLiang",
          "href": "https://github.com/AmethystLiang",
          "avatar": "https://avatars.githubusercontent.com/u/6427696"
        },
        {
          "username": "OrcaWin",
          "href": "https://github.com/OrcaWin",
          "avatar": "https://avatars.githubusercontent.com/u/293788423"
        },
        {
          "username": "Jinwoo-H",
          "href": "https://github.com/Jinwoo-H",
          "avatar": "https://avatars.githubusercontent.com/u/73622457"
        }
      ]
    },
    {
      "author": "CopilotKit",
      "repo": "OpenBot",
      "avatar": "https://github.com/CopilotKit.png",
      "repo_link": "https://github.com/CopilotKit/OpenBot",
      "desc": "The open, self-hostable alternative to closed AI bots. Production-ready, fully customizable, and plugs into every stack: any agent, any model, any tool.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1888,
      "added_stars": 4587,
      "builtBy": [
        {
          "username": "davidmckayv",
          "href": "https://github.com/davidmckayv",
          "avatar": "https://avatars.githubusercontent.com/u/1574202"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "guidovizoso",
          "href": "https://github.com/guidovizoso",
          "avatar": "https://avatars.githubusercontent.com/u/27702539"
        },
        {
          "username": "kevin9327",
          "href": "https://github.com/kevin9327",
          "avatar": "https://avatars.githubusercontent.com/u/5299031"
        }
      ]
    },
    {
      "author": "a2ui-project",
      "repo": "a2ui",
      "avatar": "https://github.com/a2ui-project.png",
      "repo_link": "https://github.com/a2ui-project/a2ui",
      "desc": "Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1558,
      "added_stars": 2523,
      "builtBy": [
        {
          "username": "gspencergoog",
          "href": "https://github.com/gspencergoog",
          "avatar": "https://avatars.githubusercontent.com/u/8867023"
        },
        {
          "username": "nan-yu",
          "href": "https://github.com/nan-yu",
          "avatar": "https://avatars.githubusercontent.com/u/57464258"
        },
        {
          "username": "jacobsimionato",
          "href": "https://github.com/jacobsimionato",
          "avatar": "https://avatars.githubusercontent.com/u/6869388"
        },
        {
          "username": "josemontespg",
          "href": "https://github.com/josemontespg",
          "avatar": "https://avatars.githubusercontent.com/u/64992551"
        }
      ]
    },
    {
      "author": "QwenLM",
      "repo": "qwen-code",
      "avatar": "https://github.com/QwenLM.png",
      "repo_link": "https://github.com/QwenLM/qwen-code",
      "desc": "An open-source AI coding agent that lives in your terminal.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3615,
      "added_stars": 2259,
      "builtBy": [
        {
          "username": "wenshao",
          "href": "https://github.com/wenshao",
          "avatar": "https://avatars.githubusercontent.com/u/1166785"
        },
        {
          "username": "qwencoder",
          "href": "https://github.com/qwencoder",
          "avatar": "https://avatars.githubusercontent.com/u/224605497"
        },
        {
          "username": "yiliang114",
          "href": "https://github.com/yiliang114",
          "avatar": "https://avatars.githubusercontent.com/u/11473889"
        },
        {
          "username": "tanzhenxin",
          "href": "https://github.com/tanzhenxin",
          "avatar": "https://avatars.githubusercontent.com/u/480123"
        },
        {
          "username": "doudouOUC",
          "href": "https://github.com/doudouOUC",
          "avatar": "https://avatars.githubusercontent.com/u/3007091"
        }
      ]
    },
    {
      "author": "Infisical",
      "repo": "infisical",
      "avatar": "https://github.com/Infisical.png",
      "repo_link": "https://github.com/Infisical/infisical",
      "desc": "Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2945,
      "added_stars": 2716,
      "builtBy": [
        {
          "username": "varonix0",
          "href": "https://github.com/varonix0",
          "avatar": "https://avatars.githubusercontent.com/u/62331820"
        },
        {
          "username": "maidul98",
          "href": "https://github.com/maidul98",
          "avatar": "https://avatars.githubusercontent.com/u/9300960"
        },
        {
          "username": "akhilmhdh",
          "href": "https://github.com/akhilmhdh",
          "avatar": "https://avatars.githubusercontent.com/u/31166322"
        },
        {
          "username": "scott-ray-wilson",
          "href": "https://github.com/scott-ray-wilson",
          "avatar": "https://avatars.githubusercontent.com/u/78768277"
        },
        {
          "username": "sheensantoscapadngan",
          "href": "https://github.com/sheensantoscapadngan",
          "avatar": "https://avatars.githubusercontent.com/u/65645666"
        }
      ]
    },
    {
      "author": "vitejs",
      "repo": "vite",
      "avatar": "https://github.com/vitejs.png",
      "repo_link": "https://github.com/vitejs/vite",
      "desc": "Next generation frontend tooling. It's fast!",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 9648,
      "added_stars": 988,
      "builtBy": [
        {
          "username": "sapphi-red",
          "href": "https://github.com/sapphi-red",
          "avatar": "https://avatars.githubusercontent.com/u/49056869"
        },
        {
          "username": "yyx990803",
          "href": "https://github.com/yyx990803",
          "avatar": "https://avatars.githubusercontent.com/u/499550"
        },
        {
          "username": "patak-cat",
          "href": "https://github.com/patak-cat",
          "avatar": "https://avatars.githubusercontent.com/u/583075"
        },
        {
          "username": "bluwy",
          "href": "https://github.com/bluwy",
          "avatar": "https://avatars.githubusercontent.com/u/34116392"
        }
      ]
    },
    {
      "author": "elie222",
      "repo": "rakazo",
      "avatar": "https://github.com/elie222.png",
      "repo_link": "https://github.com/elie222/rakazo",
      "desc": "Open-source Grok Bot alternative. Choose your own model and sandbox.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2004,
      "added_stars": 3935,
      "builtBy": [
        {
          "username": "elie222",
          "href": "https://github.com/elie222",
          "avatar": "https://avatars.githubusercontent.com/u/3090527"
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
          "username": "yxr-2025",
          "href": "https://github.com/yxr-2025",
          "avatar": "https://avatars.githubusercontent.com/u/226968270"
        },
        {
          "username": "zicochaos",
          "href": "https://github.com/zicochaos",
          "avatar": "https://avatars.githubusercontent.com/u/23367003"
        }
      ]
    },
    {
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1643,
      "added_stars": 5426,
      "builtBy": [
        {
          "username": "i-subham23",
          "href": "https://github.com/i-subham23",
          "avatar": "https://avatars.githubusercontent.com/u/173032156"
        },
        {
          "username": "AbhinRustagi",
          "href": "https://github.com/AbhinRustagi",
          "avatar": "https://avatars.githubusercontent.com/u/55152006"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ankit-thesys",
          "href": "https://github.com/ankit-thesys",
          "avatar": "https://avatars.githubusercontent.com/u/173031316"
        },
        {
          "username": "zahlekhan",
          "href": "https://github.com/zahlekhan",
          "avatar": "https://avatars.githubusercontent.com/u/27266434"
        }
      ]
    }
  ]
}
- Fetching feeds...
{
  "source": "devto",
  "tag": null,
  "sort": "top",
  "items": [
    {
      "title": "The latent heat of developer tools",
      "description": "Switching out parts in your developer stack can be expensive. Sure, agentic coding makes it faster...",
      "url": "https://blog.mlh.com/the-latent-heat-of-developer-tools-529b",
      "tags": "devtools, devrel, productivity, programming",
      "reactions": 26,
      "comments": 1,
      "reading_time": 5,
      "author": "matthewrevell"
    },
    {
      "title": "What was your win this week?",
      "description": "👋👋👋👋 Looking back on your week -- what was something you're proud of? All wins count -- big or small...",
      "url": "https://dev.to/devteam/what-was-your-win-this-week-2j2k",
      "tags": "weeklyretro",
      "reactions": 123,
      "comments": 80,
      "reading_time": 1,
      "author": "jess"
    },
    {
      "title": "Rebuilding Amplify for a World Where Everybody Builds",
      "description": "The new Amplify makes it simpler to go from code to live on AWS.  I have worked on Amplify for the...",
      "url": "https://dev.to/aspittel/rebuilding-amplify-for-a-world-where-everybody-builds-1806",
      "tags": "frontend, ai, webdev, javascript",
      "reactions": 21,
      "comments": 2,
      "reading_time": 5,
      "author": "aspittel"
    },
    {
      "title": "Reuse, Recreate, or Clone? Give Each Browser AI Task the Right Session",
      "description": "Two event briefs pass through the same browser AI feature. The first mentions a venue and date. The...",
      "url": "https://dev.to/gde/reuse-recreate-or-clone-give-each-browser-ai-task-the-right-session-5a5k",
      "tags": "ai, webdev, typescript, performance",
      "reactions": 21,
      "comments": 9,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "GKE across two regions: two failover layers, each with its own job",
      "description": "A multi-cluster Gateway for traffic from clients, Istio ambient multi-cluster for traffic between services. Each layer measured on its own, then together with a database failover, a zone loss and a region with no nodes.",
      "url": "https://dev.to/gde/gke-across-two-regions-two-failover-layers-each-with-its-own-job-21km",
      "tags": "googlecloud, kubernetes, devops, architecture",
      "reactions": 12,
      "comments": 0,
      "reading_time": 17,
      "author": "migas_moreno"
    },
    {
      "title": "Agents on Constrained Deployments: Gemma 4 E2B on a 4 GB GTX 1650 Ti",
      "description": "Gemma 4 E2B on a 4 GB laptop GTX 1650 Ti answered the same tool-calling tasks as on an 8 GB RTX 3050, level in five of six settings. Thinking on with a new conversation per task reached 322 of 500, against 323 on the 3050, at 2.03x the time.",
      "url": "https://dev.to/gde/agents-on-constrained-deployments-gemma-4-e2b-on-a-4-gb-gtx-1650-ti-3h7k",
      "tags": "gemma, llm, agents, ai",
      "reactions": 15,
      "comments": 0,
      "reading_time": 12,
      "author": "xbill"
    },
    {
      "title": "Meme Monday",
      "description": "Meme Monday!  Today's cover image comes from the last thread.  DEV is an inclusive space! Humor in...",
      "url": "https://dev.to/ben/meme-monday-29ng",
      "tags": "discuss, watercooler, jokes",
      "reactions": 55,
      "comments": 13,
      "reading_time": 1,
      "author": "ben"
    },
    {
      "title": "Why Your AGENTS.md Rots: The 9.87% Reflex Ceiling, the D < N * C Law, and Keeping Agent Guardrails Fresh After Compaction",
      "description": "Answering the toughest engineering questions from Part 5: why prose rules still lose 9.87% of the time, the D < N * C crossover law for deterministic locks, garbage-collecting stale scars with Turn-2 probes, and surviving context compaction and anchoring.",
      "url": "https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4",
      "tags": "ai, programming, architecture, softwareengineering",
      "reactions": 30,
      "comments": 36,
      "reading_time": 17,
      "author": "randalschwartz"
    },
    {
      "title": "EmbeddingGemma 2 on the Free GPU Inside a Ryzen Laptop",
      "description": "The Radeon GPU inside a Ryzen 5 7530U comes with the laptop, and EmbeddingGemma 2 fits it: the weights sit in the 2 GiB the firmware already reserves for the GPU, and it embeds 877 tokens per second through llama.cpp Vulkan, 2.3x the CPU, 99.998% similar to sentence-transformers fp32 or better.",
      "url": "https://dev.to/gde/embeddinggemma-2-on-the-free-gpu-inside-a-ryzen-laptop-och",
      "tags": "gemma, embeddings, vulkan, llm",
      "reactions": 21,
      "comments": 0,
      "reading_time": 14,
      "author": "xbill"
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
    }
  ]
}
```

## 4. Quick-Win Offers (Automation/Web/AI)

**Query:** What quick-win offers can I package (automation/web/AI)?

**Command:**
```bash
echo '[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set' ; node bin/main.js --json devto -t productivity -s top -c 10 ; node bin/main.js --json reddit -t freelance -s top
```

**Output:**
```text
[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set
- Fetching feeds...
{
  "source": "devto",
  "tag": "productivity",
  "sort": "top",
  "items": [
    {
      "title": "The latent heat of developer tools",
      "description": "Switching out parts in your developer stack can be expensive. Sure, agentic coding makes it faster...",
      "url": "https://blog.mlh.com/the-latent-heat-of-developer-tools-529b",
      "tags": "devtools, devrel, productivity, programming",
      "reactions": 26,
      "comments": 1,
      "reading_time": 5,
      "author": "matthewrevell"
    },
    {
      "title": "The Flower Hair-Clip Hotfix: A 6:30 AM Bus Ride Lesson in Problem Solving",
      "description": "Semester 7 just wrapped up, and it got me thinking back to some commute lore from Phase 1—about three...",
      "url": "https://dev.to/thethirdcup/the-flower-hair-clip-hotfix-a-630-am-bus-ride-lesson-in-problem-solving-41lg",
      "tags": "watercooler, discuss, learning, productivity",
      "reactions": 69,
      "comments": 24,
      "reading_time": 3,
      "author": "dj29"
    },
    {
      "title": "What are your goals for the week? #208",
      "description": "It's December anything you want to finish before the end of the year?  &nbsp;           What are your...",
      "url": "https://dev.to/jarvisscript/what-are-your-goals-for-the-week-208-3jm4",
      "tags": "career, discuss, productivity, sideprojects",
      "reactions": 5,
      "comments": 1,
      "reading_time": 2,
      "author": "jarvisscript"
    },
    {
      "title": "Contractors Don't Brag About Their Hammers. Your LLM Isn't Your Moat.",
      "description": "Contractors Don't Brag About Their Hammers. Your LLM Isn't Your Moat.   TL;DR: The LLM your...",
      "url": "https://dev.to/debashish_ghosal/contractors-dont-brag-about-their-hammers-your-llm-isnt-your-moat-18f4",
      "tags": "ai, discuss, leadership, productivity",
      "reactions": 5,
      "comments": 0,
      "reading_time": 6,
      "author": "debashish_ghosal"
    },
    {
      "title": "Price Per Kept Minute: How to Judge AI Video Generators by What You Actually Keep",
      "description": "Two months ago I published a comparison of five AI video generators — Fliki, InVideo AI, Pictory,...",
      "url": "https://dev.to/paullovelace/price-per-kept-minute-how-to-judge-ai-video-generators-by-what-you-actually-keep-1hmb",
      "tags": "ai, video, productivity, tooling",
      "reactions": 1,
      "comments": 1,
      "reading_time": 6,
      "author": "paullovelace"
    },
    {
      "title": "🚀 Developer Starter Pack 2027 Just Reached 100+ GitHub Stars! ⭐",
      "description": "What started as a simple idea has grown into something much bigger than I expected.  I'm incredibly...",
      "url": "https://dev.to/dmsmenula/developer-starter-pack-2027-just-reached-100-github-stars-2f04",
      "tags": "opensource, github, webdev, productivity",
      "reactions": 11,
      "comments": 3,
      "reading_time": 2,
      "author": "dmsmenula"
    },
    {
      "title": "Building 3 Zero-Backend Interactive Receipt Generators in Pure HTML/CSS/Canvas ($0 Hosting)",
      "description": "Most utility web apps die before they get 100 users because they require a login wall, a backend...",
      "url": "https://dev.to/axionaut/building-3-zero-backend-interactive-receipt-generators-in-pure-htmlcsscanvas-0-hosting-5191",
      "tags": "showdev, webdev, javascript, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "axionaut"
    },
    {
      "title": "Your RSS-to-Podcast Automation Will Break at 5,000 Characters. Here's the Make + ElevenLabs Blueprint That Survives.",
      "description": "Disclosure: this post contains affiliate links for Make and ElevenLabs. If you subscribe through...",
      "url": "https://dev.to/aiinnovationstudio/your-rss-to-podcast-automation-will-break-at-5000-characters-heres-the-make-elevenlabs-50a5",
      "tags": "ai, automation, tutorial, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "aiinnovationstudio"
    },
    {
      "title": "Your Vibe-Coded Footer Still Links Privacy to \"#\". I Wrote a Checker.",
      "description": "On 7 December, LeakyVibe pointed at a footer people skip. In vibe-coded apps, the footer still links...",
      "url": "https://dev.to/polydraft/your-vibe-coded-footer-still-links-privacy-to-i-wrote-a-checker-4do0",
      "tags": "ai, webdev, productivity, html",
      "reactions": 0,
      "comments": 0,
      "reading_time": 18,
      "author": "donqu1xote"
    },
    {
      "title": "Four things that break when you count Spanish text",
      "description": "Spanish text gets counted badly almost everywhere. Paste a paragraph into a general word counter,...",
      "url": "https://dev.to/contadorpalabras/four-things-that-break-when-you-count-spanish-text-2c18",
      "tags": "webdev, productivity, writing, tools",
      "reactions": 2,
      "comments": 1,
      "reading_time": 2,
      "author": "contadorpalabras"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

