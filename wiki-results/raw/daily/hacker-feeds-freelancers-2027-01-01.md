# Hacker Feeds Outcomes - Freelancers

Generated on: 2027-01-01 06:25:54 UTC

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
      "descendants": 51,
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
      "forks": 5897,
      "added_stars": 26025,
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
        },
        {
          "username": "samirhvbr",
          "href": "https://github.com/samirhvbr",
          "avatar": "https://avatars.githubusercontent.com/u/123646616"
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
      "forks": 1311,
      "added_stars": 9413,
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
          "username": "hwl668",
          "href": "https://github.com/hwl668",
          "avatar": "https://avatars.githubusercontent.com/u/219405606"
        },
        {
          "username": "freespace8",
          "href": "https://github.com/freespace8",
          "avatar": "https://avatars.githubusercontent.com/u/4084411"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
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
      "forks": 2656,
      "added_stars": 9119,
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
      "author": "Thysrael",
      "repo": "Horizon",
      "avatar": "https://github.com/Thysrael.png",
      "repo_link": "https://github.com/Thysrael/Horizon",
      "desc": "📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3207,
      "added_stars": 9553,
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
      "author": "kalil0321",
      "repo": "reverse-api-engineer",
      "avatar": "https://github.com/kalil0321.png",
      "repo_link": "https://github.com/kalil0321/reverse-api-engineer",
      "desc": "Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1620,
      "added_stars": 12054,
      "builtBy": [
        {
          "username": "kalil0321",
          "href": "https://github.com/kalil0321",
          "avatar": "https://avatars.githubusercontent.com/u/92564081"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "johnson020202",
          "href": "https://github.com/johnson020202",
          "avatar": "https://avatars.githubusercontent.com/u/38157959"
        },
        {
          "username": "maxazure",
          "href": "https://github.com/maxazure",
          "avatar": "https://avatars.githubusercontent.com/u/405711"
        },
        {
          "username": "cursoragent",
          "href": "https://github.com/cursoragent",
          "avatar": "https://avatars.githubusercontent.com/u/199161495"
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
      "forks": 862,
      "added_stars": 3932,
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
      "author": "unslothai",
      "repo": "unsloth",
      "avatar": "https://github.com/unslothai.png",
      "repo_link": "https://github.com/unslothai/unsloth",
      "desc": "Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8107,
      "added_stars": 5869,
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
      "author": "Wan-Video",
      "repo": "Wan2.2",
      "avatar": "https://github.com/Wan-Video.png",
      "repo_link": "https://github.com/Wan-Video/Wan2.2",
      "desc": "Wan: Open and Advanced Large-Scale Video Generative Models",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3120,
      "added_stars": 2760,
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
      "author": "sickn33",
      "repo": "agentic-awesome-skills",
      "avatar": "https://github.com/sickn33.png",
      "repo_link": "https://github.com/sickn33/agentic-awesome-skills",
      "desc": "4,077+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 8063,
      "added_stars": 5710,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 18319,
      "added_stars": 21694,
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
      "author": "jundot",
      "repo": "omlx",
      "avatar": "https://github.com/jundot.png",
      "repo_link": "https://github.com/jundot/omlx",
      "desc": "LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2594,
      "added_stars": 2633,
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
      "author": "HKUDS",
      "repo": "Vibe-Trading",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/Vibe-Trading",
      "desc": "\"Vibe-Trading: Your Personal Trading Agent\"",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7019,
      "added_stars": 5926,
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
      "author": "NVIDIA",
      "repo": "garak",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/garak",
      "desc": "the LLM vulnerability scanner",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2041,
      "added_stars": 3609,
      "builtBy": [
        {
          "username": "leondz",
          "href": "https://github.com/leondz",
          "avatar": "https://avatars.githubusercontent.com/u/121934"
        },
        {
          "username": "jmartin-tech",
          "href": "https://github.com/jmartin-tech",
          "avatar": "https://avatars.githubusercontent.com/u/7873740"
        },
        {
          "username": "patriciapampanelli",
          "href": "https://github.com/patriciapampanelli",
          "avatar": "https://avatars.githubusercontent.com/u/38949950"
        },
        {
          "username": "erickgalinkin",
          "href": "https://github.com/erickgalinkin",
          "avatar": "https://avatars.githubusercontent.com/u/43585941"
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
      "forks": 64062,
      "added_stars": 12708,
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
      "author": "commaai",
      "repo": "openpilot",
      "avatar": "https://github.com/commaai.png",
      "repo_link": "https://github.com/commaai/openpilot",
      "desc": "openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11762,
      "added_stars": 2828,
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
      "author": "mvanhorn",
      "repo": "last30days-skill",
      "avatar": "https://github.com/mvanhorn.png",
      "repo_link": "https://github.com/mvanhorn/last30days-skill",
      "desc": "The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7963,
      "added_stars": 11549,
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
      "author": "hacksider",
      "repo": "Deep-Live-Cam",
      "avatar": "https://github.com/hacksider.png",
      "repo_link": "https://github.com/hacksider/Deep-Live-Cam",
      "desc": "real time face swap and one-click video deepfake with only a single image",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 15000,
      "added_stars": 4941,
      "builtBy": [
        {
          "username": "hacksider",
          "href": "https://github.com/hacksider",
          "avatar": "https://avatars.githubusercontent.com/u/1267200"
        },
        {
          "username": "KRSHH",
          "href": "https://github.com/KRSHH",
          "avatar": "https://avatars.githubusercontent.com/u/136873090"
        },
        {
          "username": "kier007",
          "href": "https://github.com/kier007",
          "avatar": "https://avatars.githubusercontent.com/u/8604601"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "maxwbuckley",
          "href": "https://github.com/maxwbuckley",
          "avatar": "https://avatars.githubusercontent.com/u/4339561"
        }
      ]
    },
    {
      "author": "0x4m4",
      "repo": "hexstrike-ai",
      "avatar": "https://github.com/0x4m4.png",
      "repo_link": "https://github.com/0x4m4/hexstrike-ai",
      "desc": "HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research. Seamlessly bridge LLMs with real-world offensive security capabilities.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3577,
      "added_stars": 3614,
      "builtBy": [
        {
          "username": "0x4m4",
          "href": "https://github.com/0x4m4",
          "avatar": "https://avatars.githubusercontent.com/u/127080303"
        },
        {
          "username": "aoxley",
          "href": "https://github.com/aoxley",
          "avatar": "https://avatars.githubusercontent.com/u/24130283"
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
      "forks": 2672,
      "added_stars": 5805,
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
      "author": "p-e-w",
      "repo": "heretic",
      "avatar": "https://github.com/p-e-w.png",
      "repo_link": "https://github.com/p-e-w/heretic",
      "desc": "Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11684,
      "added_stars": 6705,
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
      "author": "MervinPraison",
      "repo": "PraisonAI",
      "avatar": "https://github.com/MervinPraison.png",
      "repo_link": "https://github.com/MervinPraison/PraisonAI",
      "desc": "Open-source Python framework for AI agent teams. Run them in Telegram, Discord, Slack or WhatsApp, on a schedule with spend caps, or fully offline on your own computer.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1792,
      "added_stars": 881,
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
      "author": "Panniantong",
      "repo": "Agent-Reach",
      "avatar": "https://github.com/Panniantong.png",
      "repo_link": "https://github.com/Panniantong/Agent-Reach",
      "desc": "Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11838,
      "added_stars": 16162,
      "builtBy": [
        {
          "username": "Panniantong",
          "href": "https://github.com/Panniantong",
          "avatar": "https://avatars.githubusercontent.com/u/73925474"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "LohseZSai",
          "href": "https://github.com/LohseZSai",
          "avatar": "https://avatars.githubusercontent.com/u/116092574"
        },
        {
          "username": "remote-controlled-man",
          "href": "https://github.com/remote-controlled-man",
          "avatar": "https://avatars.githubusercontent.com/u/134844631"
        },
        {
          "username": "nyxst4ck",
          "href": "https://github.com/nyxst4ck",
          "avatar": "https://avatars.githubusercontent.com/u/289980115"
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
      "author": "Leonxlnx",
      "repo": "cinetic",
      "avatar": "https://github.com/Leonxlnx.png",
      "repo_link": "https://github.com/Leonxlnx/cinetic",
      "desc": "Cinematic launch films and motion design from code, directed by your coding agent.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1103,
      "added_stars": 15206,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Leonxlnx",
          "href": "https://github.com/Leonxlnx",
          "avatar": "https://avatars.githubusercontent.com/u/219127460"
        },
        {
          "username": "ThomasKirst",
          "href": "https://github.com/ThomasKirst",
          "avatar": "https://avatars.githubusercontent.com/u/4458383"
        },
        {
          "username": "mogheess",
          "href": "https://github.com/mogheess",
          "avatar": "https://avatars.githubusercontent.com/u/49838847"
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
      "forks": 14970,
      "added_stars": 82420,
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
          "username": "AmoabaKelvin",
          "href": "https://github.com/AmoabaKelvin",
          "avatar": "https://avatars.githubusercontent.com/u/97001695"
        },
        {
          "username": "Jinwoo-H",
          "href": "https://github.com/Jinwoo-H",
          "avatar": "https://avatars.githubusercontent.com/u/73622457"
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
      "forks": 3629,
      "added_stars": 13327,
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
      "author": "thesysdev",
      "repo": "openui",
      "avatar": "https://github.com/thesysdev.png",
      "repo_link": "https://github.com/thesysdev/openui",
      "desc": "The Open Standard for Generative UI",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1884,
      "added_stars": 13544,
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
      "author": "heygen-com",
      "repo": "hyperframes",
      "avatar": "https://github.com/heygen-com.png",
      "repo_link": "https://github.com/heygen-com/hyperframes",
      "desc": "Open-source AI video editor: edit your footage, create and remake any video with Claude Code, Codex or HyperFrames Studio app. Write HTML, render MP4. By HeyGen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 11531,
      "added_stars": 24932,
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
      "forks": 14819,
      "added_stars": 5622,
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
      "forks": 8171,
      "added_stars": 4784,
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
      "author": "honojs",
      "repo": "hono",
      "avatar": "https://github.com/honojs.png",
      "repo_link": "https://github.com/honojs/hono",
      "desc": "Web framework built on Web Standards",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1673,
      "added_stars": 886,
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
      "author": "motiondivision",
      "repo": "motion",
      "avatar": "https://github.com/motiondivision.png",
      "repo_link": "https://github.com/motiondivision/motion",
      "desc": "A modern animation library for React and JavaScript",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1878,
      "added_stars": 2233,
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
      "author": "pingdotgg",
      "repo": "t3code",
      "avatar": "https://github.com/pingdotgg.png",
      "repo_link": "https://github.com/pingdotgg/t3code",
      "desc": "The best way to control Claude Code, Codex and more from any computer or phone",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 19437,
      "added_stars": 35426,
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
      "author": "KeygraphHQ",
      "repo": "shannon",
      "avatar": "https://github.com/KeygraphHQ.png",
      "repo_link": "https://github.com/KeygraphHQ/shannon",
      "desc": "Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 6623,
      "added_stars": 3533,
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
      "author": "THU-MAIC",
      "repo": "OpenMAIC",
      "avatar": "https://github.com/THU-MAIC.png",
      "repo_link": "https://github.com/THU-MAIC/OpenMAIC",
      "desc": "Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 7640,
      "added_stars": 4829,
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
      "author": "pascalorg",
      "repo": "editor",
      "avatar": "https://github.com/pascalorg.png",
      "repo_link": "https://github.com/pascalorg/editor",
      "desc": "Open-source 3D architecture software for AECO, scan-to-BIM. Agent-friendly, browser-first, MCP, CLI.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 3407,
      "added_stars": 1326,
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
      "author": "trpc",
      "repo": "trpc",
      "avatar": "https://github.com/trpc.png",
      "repo_link": "https://github.com/trpc/trpc",
      "desc": "🧙‍♀️ Move Fast and Break Nothing. End-to-end typesafe APIs made easy.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1831,
      "added_stars": 569,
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
      "author": "CherryHQ",
      "repo": "cherry-studio",
      "avatar": "https://github.com/CherryHQ.png",
      "repo_link": "https://github.com/CherryHQ/cherry-studio",
      "desc": "Open-source AI workspace for multi-model chat and workflow automation. Build AI agents with Skills, MCP, and computer use.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 5516,
      "added_stars": 1263,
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
      "author": "CodebuffAI",
      "repo": "freebuff",
      "avatar": "https://github.com/CodebuffAI.png",
      "repo_link": "https://github.com/CodebuffAI/freebuff",
      "desc": "Free unlimited AI coding agent for desktop, terminal (CLI), browser, and full-stack app deployment — plus Buffy personal AI assistant. Used by 1M+ developers.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1686,
      "added_stars": 986,
      "builtBy": [
        {
          "username": "jahooma",
          "href": "https://github.com/jahooma",
          "avatar": "https://avatars.githubusercontent.com/u/1593821"
        },
        {
          "username": "brandonkachen",
          "href": "https://github.com/brandonkachen",
          "avatar": "https://avatars.githubusercontent.com/u/9735006"
        },
        {
          "username": "charleslien",
          "href": "https://github.com/charleslien",
          "avatar": "https://avatars.githubusercontent.com/u/26100741"
        },
        {
          "username": "venkr",
          "href": "https://github.com/venkr",
          "avatar": "https://avatars.githubusercontent.com/u/21302375"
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
      "forks": 54664,
      "added_stars": 552,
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
      "author": "vercel-labs",
      "repo": "skills",
      "avatar": "https://github.com/vercel-labs.png",
      "repo_link": "https://github.com/vercel-labs/skills",
      "desc": "The open agent skills tool - npx skills",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4246,
      "added_stars": 4629,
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
      "author": "awslabs",
      "repo": "aidlc-workflows",
      "avatar": "https://github.com/awslabs.png",
      "repo_link": "https://github.com/awslabs/aidlc-workflows",
      "desc": "AI-Driven Life Cycle (AI-DLC) adaptive workflow steering rules for AI coding agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1329,
      "added_stars": 1370,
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
          "username": "vnlebaoduy",
          "href": "https://github.com/vnlebaoduy",
          "avatar": "https://avatars.githubusercontent.com/u/4734934"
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
      "forks": 2455,
      "added_stars": 1229,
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
      "author": "google-labs-code",
      "repo": "design.md",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/design.md",
      "desc": "A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2382,
      "added_stars": 1307,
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
      "reactions": 100,
      "comments": 71,
      "reading_time": 4,
      "author": "thomasbnt"
    },
    {
      "title": "Stop Writing New Year's Dev Resolutions — Run a 30-Minute Career Post-Mortem Instead",
      "description": "New Year's resolutions fail because they ignore how your year actually broke down. Use this 30-minute blameless post-mortem template to diagnose 2026 and fix one real bottleneck in 2027.",
      "url": "https://dev.to/necoz/stop-writing-new-years-dev-resolutions-run-a-30-minute-career-post-mortem-instead-2kbp",
      "tags": "career, productivity, discuss, learning",
      "reactions": 24,
      "comments": 2,
      "reading_time": 3,
      "author": "johnnylemonny"
    },
    {
      "title": "Maybe it's time to stop reading the code?",
      "description": "This week I shipped an app in a programming language I don't know. I looked over the architecture...",
      "url": "https://dev.to/bengreenberg/maybe-its-time-to-stop-reading-the-code-1723",
      "tags": "ai, programming, security, productivity",
      "reactions": 1,
      "comments": 6,
      "reading_time": 5,
      "author": "bengreenberg"
    },
    {
      "title": "I wanted to add borders to my GitHub README images automatically. Here is a small website I built. 😊",
      "description": "First, I'll explain why I wanted borders.  Without a border:    As you can see, the background color...",
      "url": "https://dev.to/necoz/i-wanted-to-add-borders-to-my-github-readme-images-automatically-here-is-a-small-website-i-built-16a7",
      "tags": "webdev, productivity, github, showdev",
      "reactions": 59,
      "comments": 31,
      "reading_time": 1,
      "author": "effessdev"
    },
    {
      "title": "I Gave Claude Code Subagents the Reading. The Bill Didn't Drop",
      "description": "What Claude Code subagents are, how to create one, what they see and do not see, and when they pay off. Measured on 54 runs of one reading task.",
      "url": "https://dev.to/vladimir_beskorovainyi/i-gave-claude-code-subagents-the-reading-the-bill-didnt-drop-35lh",
      "tags": "ai, claudecode, agents, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 6,
      "author": "vladimir_beskorovainyi"
    },
    {
      "title": "Running a One-Person Studio: When AI Cheapens Code, What Gets Expensive",
      "description": "AI makes typing code cheap, yet amplifies maintenance debt, context tax, margin leakage, and trust costs. An operator manual for solo studios.",
      "url": "https://dev.to/fengfuwan/running-a-one-person-studio-when-ai-cheapens-code-what-gets-expensive-3elm",
      "tags": "indiedev, ai, productivity, softwareengineering",
      "reactions": 0,
      "comments": 0,
      "reading_time": 15,
      "author": "fengfuwan"
    },
    {
      "title": "Fixing Broken URLs and Indentation When Copying From Claude Code, Codex, and tmux (1.24ms Local Fix)",
      "description": "TL;DR: Selecting text inside modern terminal TUIs (Claude Code, Codex CLI, Gemini CLI, OpenCode, or...",
      "url": "https://dev.to/ronineymessjr/fixing-broken-urls-and-indentation-when-copying-from-claude-code-codex-and-tmux-124ms-local-fix-57nm",
      "tags": "showdev, claudecode, python, productivity",
      "reactions": 0,
      "comments": 0,
      "reading_time": 3,
      "author": "ronineymessjr"
    },
    {
      "title": "A gaming PC drawing 400W for three hours costs about 22 cents a session. Idle is the trap.",
      "description": "A gaming PC with a 400-watt power draw sounds like it should be expensive to run. The session maths...",
      "url": "https://dev.to/kilonest/a-gaming-pc-drawing-400w-for-three-hours-costs-about-22-cents-a-session-idle-is-the-trap-4dkm",
      "tags": "energy, beginners, productivity, discuss",
      "reactions": 0,
      "comments": 1,
      "reading_time": 2,
      "author": "kilonest"
    },
    {
      "title": "How We Reduced Estimated AI Context Usage by 99.73% vs. Raw Invoice HTML (187K -> 511 Tokens) with a BigInt MCP Kernel",
      "description": "When an AI agent (Claude, Cursor, Codex, Gemini, GPT, or n8n) turns a 100-row CSV or spreadsheet into...",
      "url": "https://dev.to/song_yeseok/how-we-reduced-estimated-ai-context-usage-by-9973-vs-raw-invoice-html-187k-511-tokens-with-co6",
      "tags": "mcp, ai, javascript, productivity",
      "reactions": 0,
      "comments": 1,
      "reading_time": 6,
      "author": "song_yeseok"
    },
    {
      "title": "How I Built a 100% Offline Bank Statement PDF & Receipt OCR Converter for Windows (PyMuPDF, RapidOCR ONNX & $0.00 Math Audit)",
      "description": "Tax season hits the same painful wall every single year for freelancers, small business owners, and...",
      "url": "https://dev.to/docuforgestudio/how-i-built-a-100-offline-bank-statement-pdf-receipt-ocr-converter-for-windows-pymupdf-520o",
      "tags": "windows, python, productivity, finance",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "docuforgestudio"
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

