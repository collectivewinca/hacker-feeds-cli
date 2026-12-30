# Hacker Feeds Outcomes - Freelancers

Generated on: 2026-12-30 06:25:26 UTC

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
      "author": "google-gemini",
      "repo": "demolab",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/demolab",
      "desc": "Skills, prompts, and scripts used to build and reproduce Gemini model demos",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 742,
      "added_stars": 3593,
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
      "author": "mrdoob",
      "repo": "three.js",
      "avatar": "https://github.com/mrdoob.png",
      "repo_link": "https://github.com/mrdoob/three.js",
      "desc": "JavaScript 3D Library.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 37618,
      "added_stars": 1310,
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
      "forks": 5476,
      "added_stars": 393,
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
      "author": "webpack",
      "repo": "webpack",
      "avatar": "https://github.com/webpack.png",
      "repo_link": "https://github.com/webpack/webpack",
      "desc": "A bundler for javascript and friends. Packs many modules into a few bundled assets. Code Splitting allows for loading parts of the application on demand. Through \"loaders\", modules can be CommonJs, AMD, ES6 modules, CSS, Images, JSON, Coffeescript, LESS, ... and your custom stuff.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 9511,
      "added_stars": 33,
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
      "author": "mui",
      "repo": "material-ui",
      "avatar": "https://github.com/mui.png",
      "repo_link": "https://github.com/mui/material-ui",
      "desc": "Material UI: Comprehensive React component library that implements Google's Material Design. Free forever.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 32464,
      "added_stars": 95,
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
      "author": "HeyPuter",
      "repo": "everything",
      "avatar": "https://github.com/HeyPuter.png",
      "repo_link": "https://github.com/HeyPuter/everything",
      "desc": "We're rebuilding and open-sourcing the world’s software from scratch.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 1723,
      "added_stars": 5631,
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
      "author": "chartjs",
      "repo": "Chart.js",
      "avatar": "https://github.com/chartjs.png",
      "repo_link": "https://github.com/chartjs/Chart.js",
      "desc": "Simple HTML5 Charts using the <canvas> tag",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12108,
      "added_stars": 46,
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
      "author": "vercel",
      "repo": "next.js",
      "avatar": "https://github.com/vercel.png",
      "repo_link": "https://github.com/vercel/next.js",
      "desc": "The React Framework",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 32179,
      "added_stars": 287,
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
      "author": "axios",
      "repo": "axios",
      "avatar": "https://github.com/axios.png",
      "repo_link": "https://github.com/axios/axios",
      "desc": "Promise based HTTP client for the browser and node.js",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 12165,
      "added_stars": 174,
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
      "forks": 951,
      "added_stars": 236,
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
      "author": "eslint",
      "repo": "eslint",
      "avatar": "https://github.com/eslint.png",
      "repo_link": "https://github.com/eslint/eslint",
      "desc": "Find and fix problems in your JavaScript code.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 5256,
      "added_stars": 93,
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
      "author": "playcanvas",
      "repo": "engine",
      "avatar": "https://github.com/playcanvas.png",
      "repo_link": "https://github.com/playcanvas/engine",
      "desc": "Open-source web graphics engine built on WebGPU and WebGL2",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2127,
      "added_stars": 101,
      "builtBy": [
        {
          "username": "willeastcott",
          "href": "https://github.com/willeastcott",
          "avatar": "https://avatars.githubusercontent.com/u/697563"
        },
        {
          "username": "mvaligursky",
          "href": "https://github.com/mvaligursky",
          "avatar": "https://avatars.githubusercontent.com/u/59932779"
        },
        {
          "username": "daredevildave",
          "href": "https://github.com/daredevildave",
          "avatar": "https://avatars.githubusercontent.com/u/504980"
        },
        {
          "username": "guycalledfrank",
          "href": "https://github.com/guycalledfrank",
          "avatar": "https://avatars.githubusercontent.com/u/7008423"
        },
        {
          "username": "vkalpias",
          "href": "https://github.com/vkalpias",
          "avatar": "https://avatars.githubusercontent.com/u/850969"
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
      "forks": 97,
      "added_stars": 152,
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
      "author": "greensock",
      "repo": "GSAP",
      "avatar": "https://github.com/greensock.png",
      "repo_link": "https://github.com/greensock/GSAP",
      "desc": "GSAP (GreenSock Animation Platform): high-performance JavaScript animation for anything JavaScript can touch. 100% free, including every plugin.",
      "lang": "JavaScript",
      "languageColor": "#f1e05a",
      "stars": 0,
      "forks": 2719,
      "added_stars": 554,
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
      "by": "MrFinch",
      "descendants": 394,
      "id": 51109070,
      "kids": [
        51109974,
        51110447,
        51109728,
        51110078,
        51115141,
        51110688,
        51112812,
        51114310,
        51109638,
        51114966,
        51114216,
        51111929,
        51112473,
        51111679,
        51112730,
        51110982,
        51110660,
        51110528,
        51114911,
        51113169,
        51110964,
        51111114,
        51112429,
        51113560,
        51109631,
        51109723,
        51109847,
        51114423,
        51110150,
        51114556,
        51110613,
        51113704,
        51109975,
        51110813,
        51109794,
        51110921,
        51114279,
        51111489,
        51110761,
        51111453,
        51113861,
        51112443,
        51112217,
        51111573,
        51110715,
        51111065,
        51110186,
        51109585
      ],
      "score": 961,
      "time": 1798574490,
      "title": "A 26-year-old glibc bug that gives you root without a password",
      "type": "story",
      "url": "https://wakefield.co/research/glibc-local-privilege-escalation"
    },
    {
      "by": "ex-aws-dude",
      "descendants": 337,
      "id": 51109767,
      "kids": [
        51111328,
        51111717,
        51110135,
        51110620,
        51115066,
        51110783,
        51110231,
        51114974,
        51114521,
        51111964,
        51110960,
        51115034,
        51115065,
        51110736,
        51110990,
        51110852,
        51112263,
        51110630,
        51115053,
        51111384,
        51112397,
        51111030,
        51110805,
        51110763,
        51110743,
        51114482,
        51112204,
        51112213,
        51114286,
        51110711,
        51114382,
        51111696,
        51111981,
        51113895,
        51111432,
        51112414,
        51111650,
        51114659,
        51112488,
        51112765,
        51112524,
        51113587,
        51112861,
        51111322,
        51110978,
        51114050,
        51112756,
        51112906,
        51110820,
        51112099,
        51110981,
        51114453,
        51111839,
        51111623,
        51114540,
        51111027,
        51111958,
        51114252,
        51110821,
        51114676,
        51114214,
        51114164,
        51114431,
        51114800,
        51113484,
        51110261,
        51114182,
        51113638,
        51110727,
        51113840,
        51113889,
        51112345,
        51113848,
        51110101,
        51112096,
        51112252,
        51111716,
        51113194,
        51114626,
        51112771,
        51111961,
        51112758,
        51114692,
        51112961,
        51113929,
        51112106,
        51113531,
        51113691,
        51111833,
        51111377,
        51112208,
        51114221,
        51111654,
        51112432,
        51110808,
        51111214,
        51112438,
        51110755,
        51110679,
        51111070,
        51114217,
        51114203,
        51112625,
        51113090,
        51110979,
        51111336,
        51113910,
        51112389,
        51111193,
        51111011,
        51110903,
        51113344,
        51111435,
        51110700,
        51111237,
        51110113,
        51109977,
        51110828,
        51113364,
        51114218,
        51111217,
        51113922,
        51111121,
        51112854,
        51113508,
        51113687,
        51110929,
        51114565,
        51111449,
        51111551,
        51111486,
        51111670,
        51113420,
        51111434,
        51111644,
        51114377,
        51110510,
        51114305,
        51110569,
        51110902,
        51112005,
        51111971,
        51112251,
        51112986,
        51113266,
        51113117,
        51112095,
        51111167,
        51111952,
        51111129,
        51111586,
        51111014,
        51113599,
        51110562,
        51110638,
        51112499,
        51110659,
        51113120,
        51112984,
        51111886,
        51112699,
        51112637,
        51113682,
        51111283,
        51112266,
        51112818,
        51111084,
        51111038,
        51111013,
        51111558,
        51112624,
        51111801,
        51114740,
        51114803,
        51114759,
        51112952,
        51113744,
        51111438,
        51112191,
        51111119,
        51113851,
        51111467,
        51114016,
        51112632,
        51111426,
        51110848,
        51110870
      ],
      "score": 462,
      "text": "For example one I came across that I found really great is called The Machinery of Life<p>It basically explains how proteins are made and lots of different cellular machinery&#x2F;processes in about 150 pages with a bunch of visualizations<p>Any other books like this where it’s information dense but short and not just a textbook?<p>To put it like karpathy, a high “eurekas per second”",
      "time": 1798577458,
      "title": "Ask HN: Best short but information dense books?",
      "type": "story"
    },
    {
      "by": "LelouBil",
      "descendants": 14,
      "id": 51114179,
      "kids": [
        51114919,
        51114914,
        51114892,
        51114723,
        51114441,
        51114499,
        51114880,
        51114408,
        51114465,
        51114704,
        51114606
      ],
      "score": 69,
      "time": 1798603271,
      "title": "France's National Assembly website defaced",
      "type": "story",
      "url": "https://www.assemblee-nationale.fr/"
    },
    {
      "by": "notfried",
      "descendants": 19,
      "id": 51111927,
      "kids": [
        51112989,
        51112581,
        51112862,
        51112935,
        51112689,
        51113821,
        51113305,
        51114612,
        51112691,
        51114283
      ],
      "score": 225,
      "time": 1798587218,
      "title": "Happy 17th Birthday to Krebsonsecurity.com",
      "type": "story",
      "url": "https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/"
    },
    {
      "by": "plurby",
      "descendants": 274,
      "id": 51106419,
      "kids": [
        51108127,
        51107767,
        51115046,
        51107509,
        51110355,
        51115059,
        51115063,
        51107115,
        51107591,
        51110619,
        51107514,
        51114804,
        51107120,
        51110588,
        51109625,
        51107026,
        51111118,
        51107980,
        51108934,
        51106739,
        51107372,
        51108902,
        51108946,
        51108561,
        51107982,
        51107062,
        51107567,
        51107358,
        51114542,
        51109027,
        51108769,
        51107141,
        51111976,
        51109628,
        51108613,
        51110214,
        51107503,
        51108904,
        51107820,
        51108843,
        51109482,
        51106883,
        51109946,
        51107200,
        51108927,
        51109459,
        51106968,
        51110250,
        51108359,
        51109099
      ],
      "score": 652,
      "time": 1798563377,
      "title": "Europe's Electricity, Live",
      "type": "story",
      "url": "https://380kv.eu/"
    },
    {
      "by": "giuliomagnifico",
      "descendants": 33,
      "id": 51106581,
      "kids": [
        51115171,
        51111012,
        51110545,
        51114101,
        51111459,
        51111946,
        51112013,
        51112738,
        51111804,
        51115178,
        51111282,
        51111813
      ],
      "score": 258,
      "time": 1798563992,
      "title": "Japan engineer behind QR code drew inspiration from Go board games with father",
      "type": "story",
      "url": "https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c"
    },
    {
      "by": "theanonymousone",
      "descendants": 105,
      "id": 51105149,
      "kids": [
        51115019,
        51113065,
        51111504,
        51114842,
        51113219,
        51112375,
        51113293,
        51113225,
        51114429,
        51113346,
        51113740,
        51114467,
        51114239,
        51112162,
        51112999,
        51113919,
        51112997,
        51112304,
        51112850,
        51111497,
        51112692,
        51115076,
        51112623,
        51112300,
        51112565,
        51112641,
        51112602,
        51113727,
        51113187,
        51108639,
        51114256,
        51112569,
        51111092,
        51113697,
        51106077,
        51114223,
        51114805,
        51112919,
        51111044,
        51111726,
        51113707,
        51112724,
        51113943,
        51113127,
        51113106,
        51112775,
        51113207,
        51113843,
        51114281,
        51113742,
        51113198,
        51114244,
        51113063,
        51113309,
        51113058,
        51113610,
        51113380
      ],
      "score": 209,
      "time": 1798558436,
      "title": "The next wave of software innovation will come from removing layers",
      "type": "story",
      "url": "https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers"
    },
    {
      "by": "agusnicco",
      "descendants": 33,
      "id": 51109304,
      "kids": [
        51112463,
        51109623,
        51109588,
        51109589,
        51109393,
        51111840,
        51111863,
        51113057,
        51110014,
        51109534,
        51111656,
        51113493,
        51114837,
        51111597,
        51112371,
        51110043
      ],
      "score": 209,
      "time": 1798575467,
      "title": "ConfusedTCP: Linux remote kernel memory corruption on default configuration",
      "type": "story",
      "url": "https://www.openwall.com/lists/oss-security/2026/12/29/9"
    },
    {
      "by": "chungusman",
      "descendants": 320,
      "id": 51110905,
      "kids": [
        51111737,
        51113330,
        51115152,
        51112067,
        51111836,
        51112008,
        51112657,
        51112317,
        51114888,
        51112101,
        51113271,
        51112630,
        51112721,
        51114958,
        51111541,
        51111936,
        51112819,
        51114983,
        51112910,
        51114393,
        51114823,
        51112427,
        51111954,
        51112080,
        51114475,
        51112321,
        51112719,
        51114106,
        51111552,
        51113678,
        51112403,
        51111632,
        51112678,
        51113019,
        51112380,
        51113602,
        51113045,
        51112173,
        51114730,
        51112021,
        51112597,
        51112662,
        51113053,
        51112362,
        51112898,
        51112477,
        51111824,
        51111764,
        51114936,
        51112270,
        51112934,
        51111784,
        51111982,
        51112450,
        51113818,
        51112249,
        51111845,
        51111550,
        51112214,
        51112626,
        51113504,
        51112098,
        51114284,
        51114031,
        51111810,
        51111570,
        51114503,
        51113532,
        51114909,
        51111643,
        51113168,
        51111893,
        51111823,
        51111828,
        51111860,
        51112060,
        51115020,
        51112440,
        51113284,
        51113804,
        51112226,
        51111821,
        51114550,
        51114537,
        51114471,
        51114464,
        51111748,
        51111326,
        51113464,
        51114349,
        51112319,
        51112605,
        51114159,
        51112677,
        51112034,
        51112847,
        51111635,
        51112860,
        51113384,
        51113244,
        51112068,
        51113160,
        51112789,
        51112643,
        51112431,
        51112416,
        51112237,
        51112037,
        51111912,
        51112620,
        51112718,
        51112119,
        51110906,
        51113544,
        51113147,
        51111991,
        51111513,
        51111633,
        51111439,
        51113116,
        51112077,
        51113140,
        51115025,
        51112770,
        51112563,
        51111579,
        51111397,
        51112552
      ],
      "score": 455,
      "time": 1798582148,
      "title": "Why is everyone making the same game?",
      "type": "story",
      "url": "https://hkattelu.com/blog/why-is-everyone-making-the-same-game/"
    },
    {
      "by": "titusblair",
      "descendants": 23,
      "id": 51098506,
      "kids": [
        51111242,
        51114342,
        51111851,
        51113726,
        51113368,
        51111544,
        51098608,
        51111630,
        51111807,
        51114225,
        51113056,
        51114097
      ],
      "score": 125,
      "time": 1798515419,
      "title": "A £6 radar motion sensor that detects people through a closed door",
      "type": "story",
      "url": "https://shkspr.mobi/blog/2026/12/feeling-the-motion-a-4-in-1-zigbee-sensor-_tze284_gnpflcoq-ts0601/"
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
      "title": "Why is everyone excited to be unemployed?",
      "url": "https://foal.neocities.org/post/llm_programming",
      "score": 73,
      "comments": 82,
      "tags": [
        "programming"
      ],
      "id": "b4ne78"
    },
    {
      "title": "The next wave of software innovation will come from removing layers",
      "url": "https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers",
      "score": 20,
      "comments": 27,
      "tags": [
        "performance",
        "programming"
      ],
      "id": "ohjgm2"
    },
    {
      "title": "Linux man-pages are no longer maintained due to lack of funding",
      "url": "https://lwn.net/ml/all/ay2sbs7hA4yy04_x%40devuan/",
      "score": 152,
      "comments": 55,
      "tags": [
        "linux"
      ],
      "id": "my0gqz"
    },
    {
      "title": "glibc local privilege escalation bug",
      "url": "https://wakefield.co/research/glibc-local-privilege-escalation",
      "score": 22,
      "comments": 6,
      "tags": [
        "linux",
        "security"
      ],
      "id": "ldpnxo"
    },
    {
      "title": "niri v26.12 released",
      "url": "https://mastodon.online/@YaLTeR/117870110467920545",
      "score": 42,
      "comments": 3,
      "tags": [
        "linux",
        "release"
      ],
      "id": "zlspto"
    },
    {
      "title": "Building a statically typed shell",
      "url": "https://crowdhailer.me/2026-12-29/statically-typed-shell/",
      "score": 20,
      "comments": 9,
      "tags": [
        "editors",
        "plt"
      ],
      "id": "dcizs5"
    },
    {
      "title": "Nice Plaintext Formats",
      "url": "https://aartaka.me/plaintext-formats.html",
      "score": 19,
      "comments": 12,
      "tags": [
        "a11y",
        "retrocomputing"
      ],
      "id": "c8ufwt"
    },
    {
      "title": "Unauthorized exfiltration from a testing environment",
      "url": "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/",
      "score": 19,
      "comments": 4,
      "tags": [
        "security"
      ],
      "id": "gr2lrw"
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
      "author": "BitterSecurity",
      "repo": "Decepticon",
      "avatar": "https://github.com/BitterSecurity.png",
      "repo_link": "https://github.com/BitterSecurity/Decepticon",
      "desc": "Autonomous Hacking Agent for Red Team",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 5424,
      "added_stars": 22629,
      "builtBy": [
        {
          "username": "PurpleCHOIms",
          "href": "https://github.com/PurpleCHOIms",
          "avatar": "https://avatars.githubusercontent.com/u/31537001"
        },
        {
          "username": "NetVar1337",
          "href": "https://github.com/NetVar1337",
          "avatar": "https://avatars.githubusercontent.com/u/89574102"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "langbot-app",
      "repo": "LangBot",
      "avatar": "https://github.com/langbot-app.png",
      "repo_link": "https://github.com/langbot-app/LangBot",
      "desc": "AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、Knowledge、Plugins / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT Astra), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2630,
      "added_stars": 8715,
      "builtBy": [
        {
          "username": "RockChinQ",
          "href": "https://github.com/RockChinQ",
          "avatar": "https://avatars.githubusercontent.com/u/45992437"
        },
        {
          "username": "huanghuoguoguo",
          "href": "https://github.com/huanghuoguoguo",
          "avatar": "https://avatars.githubusercontent.com/u/60681390"
        },
        {
          "username": "multica-agent",
          "href": "https://github.com/multica-agent",
          "avatar": "https://avatars.githubusercontent.com/u/280515704"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "dadachann",
          "href": "https://github.com/dadachann",
          "avatar": "https://avatars.githubusercontent.com/u/185672915"
        }
      ]
    },
    {
      "author": "google-gemini",
      "repo": "gemini-skills",
      "avatar": "https://github.com/google-gemini.png",
      "repo_link": "https://github.com/google-gemini/gemini-skills",
      "desc": "Skills for the Gemini API, SDK and model/agent interactions",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 845,
      "added_stars": 3807,
      "builtBy": [
        {
          "username": "philschmid",
          "href": "https://github.com/philschmid",
          "avatar": "https://avatars.githubusercontent.com/u/32632186"
        },
        {
          "username": "markmcd",
          "href": "https://github.com/markmcd",
          "avatar": "https://avatars.githubusercontent.com/u/109308"
        },
        {
          "username": "Giom-V",
          "href": "https://github.com/Giom-V",
          "avatar": "https://avatars.githubusercontent.com/u/3638972"
        },
        {
          "username": "thorwebdev",
          "href": "https://github.com/thorwebdev",
          "avatar": "https://avatars.githubusercontent.com/u/5748289"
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
      "forks": 11608,
      "added_stars": 6697,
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
      "author": "Thysrael",
      "repo": "Horizon",
      "avatar": "https://github.com/Thysrael.png",
      "repo_link": "https://github.com/Thysrael/Horizon",
      "desc": "📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3109,
      "added_stars": 8209,
      "builtBy": [
        {
          "username": "Thysrael",
          "href": "https://github.com/Thysrael",
          "avatar": "https://avatars.githubusercontent.com/u/72613958"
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
          "username": "AdithyanandanArun",
          "href": "https://github.com/AdithyanandanArun",
          "avatar": "https://avatars.githubusercontent.com/u/224833376"
        },
        {
          "username": "arjunbattula17",
          "href": "https://github.com/arjunbattula17",
          "avatar": "https://avatars.githubusercontent.com/u/294200613"
        }
      ]
    },
    {
      "author": "EL4CTEO",
      "repo": "blender-skills",
      "avatar": "https://github.com/EL4CTEO.png",
      "repo_link": "https://github.com/EL4CTEO/blender-skills",
      "desc": "Professional Blender 5.3 workflows as Agent Skills for Claude Code, Codex, Gemini CLI, Copilot and Cursor: modeling, UVs, PBR, baking, rigging, animation, export and QA.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 710,
      "added_stars": 5077,
      "builtBy": [
        {
          "username": "EL4CTEO",
          "href": "https://github.com/EL4CTEO",
          "avatar": "https://avatars.githubusercontent.com/u/215285446"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sandikodev",
          "href": "https://github.com/sandikodev",
          "avatar": "https://avatars.githubusercontent.com/u/33443311"
        },
        {
          "username": "tannn86",
          "href": "https://github.com/tannn86",
          "avatar": "https://avatars.githubusercontent.com/u/164230068"
        },
        {
          "username": "GamerDubz",
          "href": "https://github.com/GamerDubz",
          "avatar": "https://avatars.githubusercontent.com/u/105694977"
        }
      ]
    },
    {
      "author": "Wan-Video",
      "repo": "Wan2.2",
      "avatar": "https://github.com/Wan-Video.png",
      "repo_link": "https://github.com/Wan-Video/Wan2.2",
      "desc": "Wan: Open and Advanced Large-Scale Video Generative Models",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3091,
      "added_stars": 2449,
      "builtBy": [
        {
          "username": "WanX-Video-1",
          "href": "https://github.com/WanX-Video-1",
          "avatar": "https://avatars.githubusercontent.com/u/199940953"
        },
        {
          "username": "Steven-SWZhang",
          "href": "https://github.com/Steven-SWZhang",
          "avatar": "https://avatars.githubusercontent.com/u/134917139"
        },
        {
          "username": "kelseyee",
          "href": "https://github.com/kelseyee",
          "avatar": "https://avatars.githubusercontent.com/u/182334647"
        },
        {
          "username": "suruoxi",
          "href": "https://github.com/suruoxi",
          "avatar": "https://avatars.githubusercontent.com/u/7591860"
        },
        {
          "username": "helloyongyang",
          "href": "https://github.com/helloyongyang",
          "avatar": "https://avatars.githubusercontent.com/u/37302878"
        }
      ]
    },
    {
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8059,
      "added_stars": 5468,
      "builtBy": [
        {
          "username": "danielhanchen",
          "href": "https://github.com/danielhanchen",
          "avatar": "https://avatars.githubusercontent.com/u/23090290"
        },
        {
          "username": "shimmyshimmer",
          "href": "https://github.com/shimmyshimmer",
          "avatar": "https://avatars.githubusercontent.com/u/107991372"
        },
        {
          "username": "NilayYadav",
          "href": "https://github.com/NilayYadav",
          "avatar": "https://avatars.githubusercontent.com/u/118994073"
        },
        {
          "username": "oobabooga",
          "href": "https://github.com/oobabooga",
          "avatar": "https://avatars.githubusercontent.com/u/112222186"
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
      "forks": 7894,
      "added_stars": 11848,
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
      "author": "0x0funky",
      "repo": "agent-sprite-forge",
      "avatar": "https://github.com/0x0funky.png",
      "repo_link": "https://github.com/0x0funky/agent-sprite-forge",
      "desc": "Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1108,
      "added_stars": 6077,
      "builtBy": [
        {
          "username": "0x0funky",
          "href": "https://github.com/0x0funky",
          "avatar": "https://avatars.githubusercontent.com/u/148287731"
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
          "username": "AUMANSH",
          "href": "https://github.com/AUMANSH",
          "avatar": "https://avatars.githubusercontent.com/u/111489906"
        },
        {
          "username": "KaustubhRai-89",
          "href": "https://github.com/KaustubhRai-89",
          "avatar": "https://avatars.githubusercontent.com/u/141454284"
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
      "forks": 18205,
      "added_stars": 20433,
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
          "username": "ryrk1020",
          "href": "https://github.com/ryrk1020",
          "avatar": "https://avatars.githubusercontent.com/u/99131573"
        }
      ]
    },
    {
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "4,039+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8019,
      "added_stars": 5532,
      "builtBy": [
        {
          "username": "sickn33",
          "href": "https://github.com/sickn33",
          "avatar": "https://avatars.githubusercontent.com/u/184072420"
        },
        {
          "username": "sck000",
          "href": "https://github.com/sck000",
          "avatar": "https://avatars.githubusercontent.com/u/188885273"
        },
        {
          "username": "WHOISABHISHEKADHIKARI",
          "href": "https://github.com/WHOISABHISHEKADHIKARI",
          "avatar": "https://avatars.githubusercontent.com/u/84014263"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2576,
      "added_stars": 2562,
      "builtBy": [
        {
          "username": "jundot",
          "href": "https://github.com/jundot",
          "avatar": "https://avatars.githubusercontent.com/u/64250138"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cfbraun",
          "href": "https://github.com/cfbraun",
          "avatar": "https://avatars.githubusercontent.com/u/6842433"
        },
        {
          "username": "LXD-8",
          "href": "https://github.com/LXD-8",
          "avatar": "https://avatars.githubusercontent.com/u/308763019"
        },
        {
          "username": "yanzhaohui1999",
          "href": "https://github.com/yanzhaohui1999",
          "avatar": "https://avatars.githubusercontent.com/u/64406210"
        }
      ]
    },
    {
      "author": "commaai",
      "repo": "openpilot",
      "avatar": "https://github.com/commaai.png",
      "repo_link": "https://github.com/commaai/openpilot",
      "desc": "openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11748,
      "added_stars": 2789,
      "builtBy": [
        {
          "username": "adeebshihadeh",
          "href": "https://github.com/adeebshihadeh",
          "avatar": "https://avatars.githubusercontent.com/u/8762862"
        },
        {
          "username": "sshane",
          "href": "https://github.com/sshane",
          "avatar": "https://avatars.githubusercontent.com/u/25857203"
        },
        {
          "username": "deanlee",
          "href": "https://github.com/deanlee",
          "avatar": "https://avatars.githubusercontent.com/u/27770"
        },
        {
          "username": "pd0wm",
          "href": "https://github.com/pd0wm",
          "avatar": "https://avatars.githubusercontent.com/u/1314752"
        },
        {
          "username": "haraschax",
          "href": "https://github.com/haraschax",
          "avatar": "https://avatars.githubusercontent.com/u/6804392"
        }
      ]
    },
    {
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 6999,
      "added_stars": 5712,
      "builtBy": [
        {
          "username": "warren618",
          "href": "https://github.com/warren618",
          "avatar": "https://avatars.githubusercontent.com/u/127300695"
        },
        {
          "username": "shadowinlife",
          "href": "https://github.com/shadowinlife",
          "avatar": "https://avatars.githubusercontent.com/u/2840631"
        },
        {
          "username": "he-yufeng",
          "href": "https://github.com/he-yufeng",
          "avatar": "https://avatars.githubusercontent.com/u/40085740"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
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
      "forks": 24911,
      "added_stars": 11869,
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
      "author": "NousResearch",
      "repo": "hermes-agent",
      "avatar": "https://github.com/NousResearch.png",
      "repo_link": "https://github.com/NousResearch/hermes-agent",
      "desc": "The agent that grows with you",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 63861,
      "added_stars": 11647,
      "builtBy": [
        {
          "username": "teknium1",
          "href": "https://github.com/teknium1",
          "avatar": "https://avatars.githubusercontent.com/u/127238744"
        },
        {
          "username": "kshitijk4poor",
          "href": "https://github.com/kshitijk4poor",
          "avatar": "https://avatars.githubusercontent.com/u/82637225"
        },
        {
          "username": "c2h5oh",
          "href": "https://github.com/c2h5oh",
          "avatar": "https://avatars.githubusercontent.com/u/446070"
        },
        {
          "username": "OutThisLife",
          "href": "https://github.com/OutThisLife",
          "avatar": "https://avatars.githubusercontent.com/u/770929"
        },
        {
          "username": "BearHuddleston",
          "href": "https://github.com/BearHuddleston",
          "avatar": "https://avatars.githubusercontent.com/u/196404565"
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
      "forks": 2619,
      "added_stars": 5642,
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
      "author": "bradautomates",
      "repo": "claude-video",
      "avatar": "https://github.com/bradautomates.png",
      "repo_link": "https://github.com/bradautomates/claude-video",
      "desc": "Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2774,
      "added_stars": 2585,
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
      "author": "forcedotcom",
      "repo": "sf-skills",
      "avatar": "https://github.com/forcedotcom.png",
      "repo_link": "https://github.com/forcedotcom/sf-skills",
      "desc": "Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 484,
      "added_stars": 618,
      "builtBy": [
        {
          "username": "svc-idee-bot",
          "href": "https://github.com/svc-idee-bot",
          "avatar": "https://avatars.githubusercontent.com/u/116660077"
        },
        {
          "username": "actions-user",
          "href": "https://github.com/actions-user",
          "avatar": "https://avatars.githubusercontent.com/u/65916846"
        },
        {
          "username": "hsinghbisht-sfdc",
          "href": "https://github.com/hsinghbisht-sfdc",
          "avatar": "https://avatars.githubusercontent.com/u/235436070"
        },
        {
          "username": "k-j-kim",
          "href": "https://github.com/k-j-kim",
          "avatar": "https://avatars.githubusercontent.com/u/17989954"
        },
        {
          "username": "gbockus-sf",
          "href": "https://github.com/gbockus-sf",
          "avatar": "https://avatars.githubusercontent.com/u/76090802"
        }
      ]
    },
    {
      "author": "MervinPraison",
      "repo": "PraisonAI",
      "avatar": "https://github.com/MervinPraison.png",
      "repo_link": "https://github.com/MervinPraison/PraisonAI",
      "desc": "Open-source Python framework for AI agent teams. Run them in Telegram, Discord, Slack or WhatsApp, on a schedule with spend caps, or fully offline on your own computer.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1778,
      "added_stars": 922,
      "builtBy": [
        {
          "username": "MervinPraison",
          "href": "https://github.com/MervinPraison",
          "avatar": "https://avatars.githubusercontent.com/u/454862"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "zhouxiaoka",
      "repo": "autoclip",
      "avatar": "https://github.com/zhouxiaoka.png",
      "repo_link": "https://github.com/zhouxiaoka/autoclip",
      "desc": "AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3161,
      "added_stars": 7311,
      "builtBy": [
        {
          "username": "zhouxiaoka",
          "href": "https://github.com/zhouxiaoka",
          "avatar": "https://avatars.githubusercontent.com/u/78066887"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "codex",
          "href": "https://github.com/codex",
          "avatar": "https://avatars.githubusercontent.com/u/267193182"
        },
        {
          "username": "SadeeshaJayaweera",
          "href": "https://github.com/SadeeshaJayaweera",
          "avatar": "https://avatars.githubusercontent.com/u/132116738"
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
      "author": "stablyai",
      "repo": "orca",
      "avatar": "https://github.com/stablyai.png",
      "repo_link": "https://github.com/stablyai/orca",
      "desc": "Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14640,
      "added_stars": 78849,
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
          "username": "Jinwoo-H",
          "href": "https://github.com/Jinwoo-H",
          "avatar": "https://avatars.githubusercontent.com/u/73622457"
        },
        {
          "username": "AmoabaKelvin",
          "href": "https://github.com/AmoabaKelvin",
          "avatar": "https://avatars.githubusercontent.com/u/97001695"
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
      "forks": 1843,
      "added_stars": 12884,
      "builtBy": [
        {
          "username": "AbhinRustagi",
          "href": "https://github.com/AbhinRustagi",
          "avatar": "https://avatars.githubusercontent.com/u/55152006"
        },
        {
          "username": "i-subham23",
          "href": "https://github.com/i-subham23",
          "avatar": "https://avatars.githubusercontent.com/u/173032156"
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
      "forks": 3303,
      "added_stars": 9082,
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
          "username": "sahasravellanki1",
          "href": "https://github.com/sahasravellanki1",
          "avatar": "https://avatars.githubusercontent.com/u/356023918"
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
        }
      ]
    },
    {
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11297,
      "added_stars": 24279,
      "builtBy": [
        {
          "username": "miguel-heygen",
          "href": "https://github.com/miguel-heygen",
          "avatar": "https://avatars.githubusercontent.com/u/229591595"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "jrusso1020",
          "href": "https://github.com/jrusso1020",
          "avatar": "https://avatars.githubusercontent.com/u/7664106"
        },
        {
          "username": "vanceingalls",
          "href": "https://github.com/vanceingalls",
          "avatar": "https://avatars.githubusercontent.com/u/337856"
        },
        {
          "username": "ukimsanov",
          "href": "https://github.com/ukimsanov",
          "avatar": "https://avatars.githubusercontent.com/u/165517112"
        }
      ]
    },
    {
      "author": "koala73",
      "repo": "worldmonitor",
      "avatar": "https://github.com/koala73.png",
      "repo_link": "https://github.com/koala73/worldmonitor",
      "desc": "Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 14782,
      "added_stars": 5453,
      "builtBy": [
        {
          "username": "koala73",
          "href": "https://github.com/koala73",
          "avatar": "https://avatars.githubusercontent.com/u/996596"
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
          "username": "SebastienMelki",
          "href": "https://github.com/SebastienMelki",
          "avatar": "https://avatars.githubusercontent.com/u/5787993"
        }
      ]
    },
    {
      "author": "immich-app",
      "repo": "immich",
      "avatar": "https://github.com/immich-app.png",
      "repo_link": "https://github.com/immich-app/immich",
      "desc": "High performance self-hosted photo and video management solution.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 8139,
      "added_stars": 4680,
      "builtBy": [
        {
          "username": "alextran1502",
          "href": "https://github.com/alextran1502",
          "avatar": "https://avatars.githubusercontent.com/u/27055614"
        },
        {
          "username": "jrasm91",
          "href": "https://github.com/jrasm91",
          "avatar": "https://avatars.githubusercontent.com/u/4334196"
        },
        {
          "username": "danieldietzler",
          "href": "https://github.com/danieldietzler",
          "avatar": "https://avatars.githubusercontent.com/u/36593685"
        },
        {
          "username": "mertalev",
          "href": "https://github.com/mertalev",
          "avatar": "https://avatars.githubusercontent.com/u/101130780"
        }
      ]
    },
    {
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7617,
      "added_stars": 4776,
      "builtBy": [
        {
          "username": "wyuc",
          "href": "https://github.com/wyuc",
          "avatar": "https://avatars.githubusercontent.com/u/18752201"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "cosarah",
          "href": "https://github.com/cosarah",
          "avatar": "https://avatars.githubusercontent.com/u/117187635"
        },
        {
          "username": "LING-6150",
          "href": "https://github.com/LING-6150",
          "avatar": "https://avatars.githubusercontent.com/u/181122961"
        },
        {
          "username": "YizukiAme",
          "href": "https://github.com/YizukiAme",
          "avatar": "https://avatars.githubusercontent.com/u/104178195"
        }
      ]
    },
    {
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1669,
      "added_stars": 839,
      "builtBy": [
        {
          "username": "yusukebe",
          "href": "https://github.com/yusukebe",
          "avatar": "https://avatars.githubusercontent.com/u/10682"
        },
        {
          "username": "usualoma",
          "href": "https://github.com/usualoma",
          "avatar": "https://avatars.githubusercontent.com/u/30598"
        },
        {
          "username": "EdamAme-x",
          "href": "https://github.com/EdamAme-x",
          "avatar": "https://avatars.githubusercontent.com/u/121654029"
        },
        {
          "username": "watany-dev",
          "href": "https://github.com/watany-dev",
          "avatar": "https://avatars.githubusercontent.com/u/76135106"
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
      "forks": 19148,
      "added_stars": 34023,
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
          "username": "only21mil",
          "href": "https://github.com/only21mil",
          "avatar": "https://avatars.githubusercontent.com/u/263261067"
        },
        {
          "username": "t3dotgg",
          "href": "https://github.com/t3dotgg",
          "avatar": "https://avatars.githubusercontent.com/u/6751787"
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
      "forks": 4208,
      "added_stars": 4446,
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
          "username": "wufei-png",
          "href": "https://github.com/wufei-png",
          "avatar": "https://avatars.githubusercontent.com/u/63766429"
        },
        {
          "username": "antfubot",
          "href": "https://github.com/antfubot",
          "avatar": "https://avatars.githubusercontent.com/u/291667613"
        }
      ]
    },
    {
      "author": "motiondivision",
      "repo": "motion",
      "avatar": "https://github.com/motiondivision.png",
      "repo_link": "https://github.com/motiondivision/motion",
      "desc": "A modern animation library for React and JavaScript",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1853,
      "added_stars": 2009,
      "builtBy": [
        {
          "username": "mattgperry",
          "href": "https://github.com/mattgperry",
          "avatar": "https://avatars.githubusercontent.com/u/7850794"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "nvh",
          "href": "https://github.com/nvh",
          "avatar": "https://avatars.githubusercontent.com/u/248861"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        }
      ]
    },
    {
      "author": "trpc",
      "repo": "trpc",
      "avatar": "https://github.com/trpc.png",
      "repo_link": "https://github.com/trpc/trpc",
      "desc": "🧙‍♀️ Move Fast and Break Nothing. End-to-end typesafe APIs made easy.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1828,
      "added_stars": 540,
      "builtBy": [
        {
          "username": "KATT",
          "href": "https://github.com/KATT",
          "avatar": "https://avatars.githubusercontent.com/u/459267"
        },
        {
          "username": "juliusmarminge",
          "href": "https://github.com/juliusmarminge",
          "avatar": "https://avatars.githubusercontent.com/u/51714798"
        }
      ]
    },
    {
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6549,
      "added_stars": 3176,
      "builtBy": [
        {
          "username": "ajmallesh",
          "href": "https://github.com/ajmallesh",
          "avatar": "https://avatars.githubusercontent.com/u/178829317"
        },
        {
          "username": "ezl-keygraph",
          "href": "https://github.com/ezl-keygraph",
          "avatar": "https://avatars.githubusercontent.com/u/252853768"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "keygraphVarun",
          "href": "https://github.com/keygraphVarun",
          "avatar": "https://avatars.githubusercontent.com/u/182007681"
        },
        {
          "username": "george-keygraph",
          "href": "https://github.com/george-keygraph",
          "avatar": "https://avatars.githubusercontent.com/u/244620289"
        }
      ]
    },
    {
      "author": "ant-design",
      "repo": "ant-design",
      "avatar": "https://github.com/ant-design.png",
      "repo_link": "https://github.com/ant-design/ant-design",
      "desc": "An enterprise-class UI design language and React UI library",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 54651,
      "added_stars": 531,
      "builtBy": [
        {
          "username": "afc163",
          "href": "https://github.com/afc163",
          "avatar": "https://avatars.githubusercontent.com/u/507615"
        },
        {
          "username": "zombieJ",
          "href": "https://github.com/zombieJ",
          "avatar": "https://avatars.githubusercontent.com/u/5378891"
        },
        {
          "username": "li-jia-nan",
          "href": "https://github.com/li-jia-nan",
          "avatar": "https://avatars.githubusercontent.com/u/49217418"
        },
        {
          "username": "MadCcc",
          "href": "https://github.com/MadCcc",
          "avatar": "https://avatars.githubusercontent.com/u/27722486"
        },
        {
          "username": "benjycui",
          "href": "https://github.com/benjycui",
          "avatar": "https://avatars.githubusercontent.com/u/3580607"
        }
      ]
    },
    {
      "author": "CherryHQ",
      "repo": "cherry-studio",
      "avatar": "https://github.com/CherryHQ.png",
      "repo_link": "https://github.com/CherryHQ/cherry-studio",
      "desc": "Open-source AI workspace for multi-model chat and workflow automation. Build AI agents with Skills, MCP, and computer use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5505,
      "added_stars": 1212,
      "builtBy": [
        {
          "username": "kangfenmao",
          "href": "https://github.com/kangfenmao",
          "avatar": "https://avatars.githubusercontent.com/u/8253512"
        },
        {
          "username": "DeJeune",
          "href": "https://github.com/DeJeune",
          "avatar": "https://avatars.githubusercontent.com/u/67425183"
        },
        {
          "username": "0xfullex",
          "href": "https://github.com/0xfullex",
          "avatar": "https://avatars.githubusercontent.com/u/106392080"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "EurFelux",
          "href": "https://github.com/EurFelux",
          "avatar": "https://avatars.githubusercontent.com/u/59059173"
        }
      ]
    },
    {
      "author": "pascalorg",
      "repo": "editor",
      "avatar": "https://github.com/pascalorg.png",
      "repo_link": "https://github.com/pascalorg/editor",
      "desc": "Open-source 3D architecture software for AECO, scan-to-BIM. Agent-friendly, browser-first, MCP, CLI.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3394,
      "added_stars": 1287,
      "builtBy": [
        {
          "username": "wass08",
          "href": "https://github.com/wass08",
          "avatar": "https://avatars.githubusercontent.com/u/6551176"
        },
        {
          "username": "Aymericr",
          "href": "https://github.com/Aymericr",
          "avatar": "https://avatars.githubusercontent.com/u/4444492"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sudhir9297",
          "href": "https://github.com/sudhir9297",
          "avatar": "https://avatars.githubusercontent.com/u/19578447"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
        }
      ]
    },
    {
      "author": "google-labs-code",
      "repo": "design.md",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/design.md",
      "desc": "A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2381,
      "added_stars": 1239,
      "builtBy": [
        {
          "username": "davideast",
          "href": "https://github.com/davideast",
          "avatar": "https://avatars.githubusercontent.com/u/4570265"
        },
        {
          "username": "xkxx",
          "href": "https://github.com/xkxx",
          "avatar": "https://avatars.githubusercontent.com/u/824246"
        },
        {
          "username": "rmyndharis",
          "href": "https://github.com/rmyndharis",
          "avatar": "https://avatars.githubusercontent.com/u/2390382"
        },
        {
          "username": "mvanhorn",
          "href": "https://github.com/mvanhorn",
          "avatar": "https://avatars.githubusercontent.com/u/455140"
        },
        {
          "username": "Emp1500",
          "href": "https://github.com/Emp1500",
          "avatar": "https://avatars.githubusercontent.com/u/201552351"
        }
      ]
    },
    {
      "author": "Marker-Inc-Korea",
      "repo": "AutoRAG",
      "avatar": "https://github.com/Marker-Inc-Korea.png",
      "repo_link": "https://github.com/Marker-Inc-Korea/AutoRAG",
      "desc": "Local RAG that overfits to your files, emails & chats via on-device small-model fine-tuning (LTR + Query-LoRA). Search PDFs, Office/HWP, audio, Slack, Discord & coding sessions — no Docker.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 585,
      "added_stars": 1906,
      "builtBy": [
        {
          "username": "vkehfdl1",
          "href": "https://github.com/vkehfdl1",
          "avatar": "https://avatars.githubusercontent.com/u/28955029"
        },
        {
          "username": "bwook00",
          "href": "https://github.com/bwook00",
          "avatar": "https://avatars.githubusercontent.com/u/96727832"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "sisyphus-dev-ai",
          "href": "https://github.com/sisyphus-dev-ai",
          "avatar": "https://avatars.githubusercontent.com/u/238992291"
        }
      ]
    },
    {
      "author": "TanStack",
      "repo": "query",
      "avatar": "https://github.com/TanStack.png",
      "repo_link": "https://github.com/TanStack/query",
      "desc": "🤖 Powerful asynchronous state management, server-state utilities and data fetching for the web. TS/JS, React Query, Solid Query, Svelte Query and Vue Query.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4237,
      "added_stars": 567,
      "builtBy": [
        {
          "username": "sukvvon",
          "href": "https://github.com/sukvvon",
          "avatar": "https://avatars.githubusercontent.com/u/66409882"
        },
        {
          "username": "tannerlinsley",
          "href": "https://github.com/tannerlinsley",
          "avatar": "https://avatars.githubusercontent.com/u/5580297"
        },
        {
          "username": "TkDodo",
          "href": "https://github.com/TkDodo",
          "avatar": "https://avatars.githubusercontent.com/u/1021430"
        },
        {
          "username": "lachlancollins",
          "href": "https://github.com/lachlancollins",
          "avatar": "https://avatars.githubusercontent.com/u/1667261"
        }
      ]
    },
    {
      "author": "l0ng-ai",
      "repo": "openidea",
      "avatar": "https://github.com/l0ng-ai.png",
      "repo_link": "https://github.com/l0ng-ai/openidea",
      "desc": "Open-source IDE with a workspace for running coding agents in parallel. Code intelligence, debugger, Git, database and HTTP clients for 60+ languages. Built in Rust for macOS, Windows and Linux.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1806,
      "added_stars": 7409,
      "builtBy": [
        {
          "username": "l0ng-ai",
          "href": "https://github.com/l0ng-ai",
          "avatar": "https://avatars.githubusercontent.com/u/24760907"
        },
        {
          "username": "mansur-akhmadi",
          "href": "https://github.com/mansur-akhmadi",
          "avatar": "https://avatars.githubusercontent.com/u/10739460"
        },
        {
          "username": "wildcatDownstairs",
          "href": "https://github.com/wildcatDownstairs",
          "avatar": "https://avatars.githubusercontent.com/u/26499420"
        },
        {
          "username": "muutot",
          "href": "https://github.com/muutot",
          "avatar": "https://avatars.githubusercontent.com/u/92625353"
        },
        {
          "username": "audichuang",
          "href": "https://github.com/audichuang",
          "avatar": "https://avatars.githubusercontent.com/u/72485427"
        }
      ]
    },
    {
      "author": "anthropics",
      "repo": "claude-code-action",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/claude-code-action",
      "desc": "",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2449,
      "added_stars": 1214,
      "builtBy": [
        {
          "username": "actions-user",
          "href": "https://github.com/actions-user",
          "avatar": "https://avatars.githubusercontent.com/u/65916846"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "ashwin-ant",
          "href": "https://github.com/ashwin-ant",
          "avatar": "https://avatars.githubusercontent.com/u/178951676"
        },
        {
          "username": "mhegazy",
          "href": "https://github.com/mhegazy",
          "avatar": "https://avatars.githubusercontent.com/u/8000722"
        },
        {
          "username": "ltawfik",
          "href": "https://github.com/ltawfik",
          "avatar": "https://avatars.githubusercontent.com/u/11431944"
        }
      ]
    },
    {
      "author": "awslabs",
      "repo": "aidlc-workflows",
      "avatar": "https://github.com/awslabs.png",
      "repo_link": "https://github.com/awslabs/aidlc-workflows",
      "desc": "AI-Driven Life Cycle (AI-DLC) adaptive workflow steering rules for AI coding agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1323,
      "added_stars": 1315,
      "builtBy": [
        {
          "username": "apackeer",
          "href": "https://github.com/apackeer",
          "avatar": "https://avatars.githubusercontent.com/u/2102737"
        },
        {
          "username": "wowzoo",
          "href": "https://github.com/wowzoo",
          "avatar": "https://avatars.githubusercontent.com/u/16586104"
        },
        {
          "username": "leandrodamascena",
          "href": "https://github.com/leandrodamascena",
          "avatar": "https://avatars.githubusercontent.com/u/4295173"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "maksymskuibida",
          "href": "https://github.com/maksymskuibida",
          "avatar": "https://avatars.githubusercontent.com/u/57814533"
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
      "title": "Trying to Get Hired While AI Writes the Code?",
      "description": "Hi friends! 👋  If you're trying to land your first developer job right now, or you're wondering if...",
      "url": "https://dev.to/codenewbie/trying-to-get-hired-while-ai-writes-the-code-2ad7",
      "tags": "codenewbie, career, ai, beginners",
      "reactions": 38,
      "comments": 29,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "An Open-Source Rust GPU Driver in Early Alpha Runs Gemma 4 Within 5% of NVIDIA's",
      "description": "nvdriver is an MIT-licensed Rust kernel driver for NVIDIA GPUs. In early alpha it serves Gemma 4 E2B on a 4 GB laptop GPU at 96% of the speed of NVIDIA's production driver.",
      "url": "https://dev.to/gde/an-open-source-rust-gpu-driver-in-early-alpha-runs-gemma-4-within-5-of-nvidias-2e74",
      "tags": "gemma, nvidia, rust, llamacpp",
      "reactions": 14,
      "comments": 7,
      "reading_time": 6,
      "author": "xbill"
    },
    {
      "title": "Why Does MLflow Return Empty Spans? A TypeScript Reproduction",
      "description": "Five traces came back from MLflow. Every one had a request ID. Every one also had an empty data.spans...",
      "url": "https://dev.to/gde/why-does-mlflow-return-empty-spans-a-typescript-reproduction-32mj",
      "tags": "typescript, mlflow, debugging, webdev",
      "reactions": 13,
      "comments": 2,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "I Evolved Prompts on Google Cloud, and a Single Reflection Did Just as Well",
      "description": "I spent about $60 testing evolutionary algorithms on Gemini prompts (in both English and Portuguese)....",
      "url": "https://dev.to/gde/i-evolved-prompts-on-google-cloud-and-a-single-reflection-did-just-as-well-3mb5",
      "tags": "ai, googlecloud, gemini, tutorial",
      "reactions": 27,
      "comments": 19,
      "reading_time": 11,
      "author": "marcelinoicaro"
    },
    {
      "title": "Top 7 Featured DEV Posts of the Week",
      "description": "Welcome to this week's Top 7, where the DEV editorial team handpicks their favorite posts from the...",
      "url": "https://dev.to/devteam/top-7-featured-dev-posts-of-the-week-2h45",
      "tags": "top7, discuss",
      "reactions": 56,
      "comments": 11,
      "reading_time": 3,
      "author": "heyitsjem"
    },
    {
      "title": "Hands-Free Voice Commands & Live NPC Chat in a 3D Browser RPG with Local WebAI (Gemma 4 WebGPU)",
      "description": "Note What you'll learn: How to build Hands-Free Voice Commands and Live In-Character NPC Chat using...",
      "url": "https://dev.to/gde/hands-free-voice-commands-live-npc-chat-in-a-3d-browser-rpg-with-local-webai-gemma-4-webgpu-4eij",
      "tags": "gemma, webgpu, ai, javascript",
      "reactions": 12,
      "comments": 1,
      "reading_time": 16,
      "author": "cyruswong"
    },
    {
      "title": "From AWS to Google Cloud: How MCP and Agentic AI Can Transform Cloud Migration",
      "description": "Cloud migration is no longer just about moving virtual machines, databases, storage, and...",
      "url": "https://dev.to/gde/from-aws-to-google-cloud-how-mcp-and-agentic-ai-can-transform-cloud-migration-4mjc",
      "tags": "cloud, googlecloud, ai, aiops",
      "reactions": 16,
      "comments": 1,
      "reading_time": 7,
      "author": "saurabhmi"
    },
    {
      "title": "Ditch cAdvisor & node_exporter: OpenTelemetry, Container Network Analysis & Resident SSH TUI in Dockeretior v1.6",
      "description": "Replace cAdvisor and node_exporter with one static Go binary: headless OpenTelemetry/Prometheus metrics on :8080, pure-Go /proc container network analysis, transparent SSH overlay, and built-in Notepad.",
      "url": "https://dev.to/gde/ditch-cadvisor-nodeexporter-opentelemetry-container-network-analysis-resident-ssh-tui-in-3h38",
      "tags": "docker, opentelemetry, prometheus, builtwithantigravity",
      "reactions": 15,
      "comments": 1,
      "reading_time": 7,
      "author": "marioezquerro"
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
      "title": "AI made Internet more accessible",
      "description": "Google AI Overview has been around for a while already. Most of the users read the AI summary at the...",
      "url": "https://dev.to/gdg/ai-made-internet-more-accessible-5dcd",
      "tags": "webdev, a11y, agents, webmcp",
      "reactions": 8,
      "comments": 5,
      "reading_time": 6,
      "author": "mraceituno"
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
      "title": "CI/CD is underrated",
      "description": "Every CI/CD pipeline runs. Few are really optimized.  15-minute workflows that could take 3, runners...",
      "url": "https://dev.to/thomasbnt/cicd-is-underrated-40j9",
      "tags": "devops, github, cicd, productivity",
      "reactions": 30,
      "comments": 20,
      "reading_time": 4,
      "author": "thomasbnt"
    },
    {
      "title": "OpenAI's researchers couldn't say what their own AI agents decided",
      "description": "On the decisions they rated most important, OpenAI researchers correctly picked what their own coding...",
      "url": "https://dev.to/ndcodes/openais-researchers-couldnt-say-what-their-own-ai-agents-decided-116g",
      "tags": "discuss, ai, devops, productivity",
      "reactions": 34,
      "comments": 9,
      "reading_time": 2,
      "author": "ndcodes"
    },
    {
      "title": "My agent team costs 3.3x one chat. Here is what it bought.",
      "description": "Same ticket, 3 runs each. One Sonnet chat averaged $0.25 and 30 seconds. My agent team averaged $0.81 and 2.5 minutes. Both passed every hidden test. Only the…",
      "url": "https://dev.to/shubham399/my-agent-team-costs-33x-one-chat-here-is-what-it-bought-41n4",
      "tags": "ai, agents, claudecode, productivity",
      "reactions": 7,
      "comments": 5,
      "reading_time": 7,
      "author": "shubham399"
    },
    {
      "title": "OpenAI Codex Beyond the Basics: 12 Advanced Workflows Every Developer Should Know",
      "description": "What if your development conventions could travel with your repository, independent agents could...",
      "url": "https://dev.to/robertobutti/openai-codex-beyond-the-basics-12-advanced-workflows-every-developer-should-know-3do6",
      "tags": "openai, codex, programming, productivity",
      "reactions": 3,
      "comments": 2,
      "reading_time": 11,
      "author": "robertobutti"
    },
    {
      "title": "I Built Every Fix the Comments Asked For. Then npm Ate My Binary.",
      "description": "I published my tool to npm, opened a fresh terminal, and typed the install command like a stranger...",
      "url": "https://dev.to/sharma07/i-built-every-fix-the-comments-asked-for-then-npm-ate-my-binary-e6j",
      "tags": "ai, cli, opensource, productivity",
      "reactions": 5,
      "comments": 7,
      "reading_time": 3,
      "author": "sharma07"
    },
    {
      "title": "Building Fast With AI? Here Are the Rules I'd Never Drop",
      "description": "Ship faster, drop the \"slow stuff,\" and get with it or get left behind. If you're building with AI, you've heard it all...but when robots took over car production lines, nobody ripped out the safety features to keep up. Here's what I'd fight to keep, and what can actually change.",
      "url": "https://dev.to/pixel-wraith/building-fast-with-ai-here-are-the-rules-id-never-drop-bhn",
      "tags": "ai, testing, softwareengineering, productivity",
      "reactions": 1,
      "comments": 2,
      "reading_time": 4,
      "author": "pixel-wraith"
    },
    {
      "title": "Claude Kept All 200 of My Rules Until the Session Got Long",
      "description": "Which file Claude Code reads when you have AGENTS.md, CLAUDE.md or both, how to share one, and how many rules a model keeps. Measured on 10 to 400 rul",
      "url": "https://dev.to/vladimir_beskorovainyi/claude-kept-all-200-of-my-rules-until-the-session-got-long-1ame",
      "tags": "ai, claudecode, agents, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "vladimir_beskorovainyi"
    },
    {
      "title": "We unzipped the .pptx files from 5 AI slide tools and found 4 completely different shortcuts",
      "description": "Opening a .pptx file in PowerPoint hides a lot of sins. Unzipping it tells you what the tool actually...",
      "url": "https://dev.to/usecasebench/we-unzipped-the-pptx-files-from-5-ai-slide-tools-and-found-4-completely-different-shortcuts-57oc",
      "tags": "ai, productivity, python, opensource",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "usecasebench"
    },
    {
      "title": "Spring Boot 4.2 on Java 25: What Actually Changes When You Turn On Virtual Threads",
      "description": "Spring Boot 4.2.0 shipped on November 19, 2026, and Java 25 is the LTS most teams are landing on....",
      "url": "https://dev.to/lostworldglobal/spring-boot-42-on-java-25-what-actually-changes-when-you-turn-on-virtual-threads-gl2",
      "tags": "java, springboot, ai, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "lostworldglobal"
    },
    {
      "title": "How to Turn a Surprise Manual Step Into a Release Check",
      "description": "The staging deployment went well because somebody remembered to copy a template before clicking a...",
      "url": "https://dev.to/umeramindurrani/how-to-turn-a-surprise-manual-step-into-a-release-check-4alj",
      "tags": "devops, productivity",
      "reactions": 0,
      "comments": 1,
      "reading_time": 1,
      "author": "umeramindurrani"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

