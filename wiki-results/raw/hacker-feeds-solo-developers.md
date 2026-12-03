# Hacker Feeds Outcomes - Solo Developers

Generated on: 2026-12-03 06:37:10 UTC

Runtime note: executed with NODE_OPTIONS=--require /tmp/hf-polyfill.js

## 1. Weekend Build Ideas with Demand

**Query:** What should I build this weekend that has demand?

**Command:**
```bash
echo '[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set' ; node bin/main.js --json github -s weekly -l typescript ; node bin/main.js --json reddit -t webdev -s top
```

**Output:**
```text
[info] Product Hunt skipped: HF_PRODUCTHUNT_TOKEN is not set
- Fetching feeds...
{
  "source": "github",
  "since": "weekly",
  "language": "typescript",
  "items": [
    {
      "author": "backnotprop",
      "repo": "plannotator",
      "avatar": "https://github.com/backnotprop.png",
      "repo_link": "https://github.com/backnotprop/plannotator",
      "desc": "The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1388,
      "added_stars": 1177,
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
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "utpalsinghdev",
          "href": "https://github.com/utpalsinghdev",
          "avatar": "https://avatars.githubusercontent.com/u/110197373"
        },
        {
          "username": "leoreisdias",
          "href": "https://github.com/leoreisdias",
          "avatar": "https://avatars.githubusercontent.com/u/47978193"
        }
      ]
    },
    {
      "author": "google-labs-code",
      "repo": "stitch-skills",
      "avatar": "https://github.com/google-labs-code.png",
      "repo_link": "https://github.com/google-labs-code/stitch-skills",
      "desc": "A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1835,
      "added_stars": 2668,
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
      "author": "GoogleChrome",
      "repo": "modern-web-guidance-src",
      "avatar": "https://github.com/GoogleChrome.png",
      "repo_link": "https://github.com/GoogleChrome/modern-web-guidance-src",
      "desc": "Keep your coding agent up to date with the latest web best practices",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 783,
      "added_stars": 1420,
      "builtBy": [
        {
          "username": "paulirish",
          "href": "https://github.com/paulirish",
          "avatar": "https://avatars.githubusercontent.com/u/39191"
        },
        {
          "username": "rviscomi",
          "href": "https://github.com/rviscomi",
          "avatar": "https://avatars.githubusercontent.com/u/1120896"
        },
        {
          "username": "micahjo7",
          "href": "https://github.com/micahjo7",
          "avatar": "https://avatars.githubusercontent.com/u/126118814"
        },
        {
          "username": "LeaVerou",
          "href": "https://github.com/LeaVerou",
          "avatar": "https://avatars.githubusercontent.com/u/175836"
        }
      ]
    },
    {
      "author": "n8n-io",
      "repo": "nod",
      "avatar": "https://github.com/n8n-io.png",
      "repo_link": "https://github.com/n8n-io/nod",
      "desc": "Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 920,
      "added_stars": 2709,
      "builtBy": [
        {
          "username": "aalises",
          "href": "https://github.com/aalises",
          "avatar": "https://avatars.githubusercontent.com/u/11021461"
        },
        {
          "username": "frstavares",
          "href": "https://github.com/frstavares",
          "avatar": "https://avatars.githubusercontent.com/u/16818300"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "riqwan",
          "href": "https://github.com/riqwan",
          "avatar": "https://avatars.githubusercontent.com/u/5105988"
        },
        {
          "username": "johancutych",
          "href": "https://github.com/johancutych",
          "avatar": "https://avatars.githubusercontent.com/u/5963309"
        }
      ]
    },
    {
      "author": "ChromeDevTools",
      "repo": "chrome-devtools-mcp",
      "avatar": "https://github.com/ChromeDevTools.png",
      "repo_link": "https://github.com/ChromeDevTools/chrome-devtools-mcp",
      "desc": "Chrome DevTools for coding agents",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 4849,
      "added_stars": 922,
      "builtBy": [
        {
          "username": "OrKoN",
          "href": "https://github.com/OrKoN",
          "avatar": "https://avatars.githubusercontent.com/u/399150"
        },
        {
          "username": "Lightning00Blade",
          "href": "https://github.com/Lightning00Blade",
          "avatar": "https://avatars.githubusercontent.com/u/34244704"
        },
        {
          "username": "yulunz",
          "href": "https://github.com/yulunz",
          "avatar": "https://avatars.githubusercontent.com/u/11618243"
        },
        {
          "username": "browser-automation-bot",
          "href": "https://github.com/browser-automation-bot",
          "avatar": "https://avatars.githubusercontent.com/u/133232582"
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
      "forks": 2072,
      "added_stars": 808,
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
      "author": "meta",
      "repo": "astryx",
      "avatar": "https://github.com/meta.png",
      "repo_link": "https://github.com/meta/astryx",
      "desc": "An open source design system that's fully customizable and agent ready",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2689,
      "added_stars": 1429,
      "builtBy": [
        {
          "username": "cixzhang",
          "href": "https://github.com/cixzhang",
          "avatar": "https://avatars.githubusercontent.com/u/2781099"
        },
        {
          "username": "josephfarina",
          "href": "https://github.com/josephfarina",
          "avatar": "https://avatars.githubusercontent.com/u/17398284"
        },
        {
          "username": "rubyycheung",
          "href": "https://github.com/rubyycheung",
          "avatar": "https://avatars.githubusercontent.com/u/254546175"
        },
        {
          "username": "vjeux",
          "href": "https://github.com/vjeux",
          "avatar": "https://avatars.githubusercontent.com/u/197597"
        }
      ]
    },
    {
      "author": "dream-num",
      "repo": "univer",
      "avatar": "https://github.com/dream-num.png",
      "repo_link": "https://github.com/dream-num/univer",
      "desc": "Build your own AI office with Univer Office SDK. Bring editing, calculation, collaboration, and file processing into your product for people and AI agents. Built on an extensible open-source core.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2851,
      "added_stars": 731,
      "builtBy": [
        {
          "username": "jikkai",
          "href": "https://github.com/jikkai",
          "avatar": "https://avatars.githubusercontent.com/u/14025786"
        },
        {
          "username": "DR-Univer",
          "href": "https://github.com/DR-Univer",
          "avatar": "https://avatars.githubusercontent.com/u/68851825"
        },
        {
          "username": "wpxp123456",
          "href": "https://github.com/wpxp123456",
          "avatar": "https://avatars.githubusercontent.com/u/26315959"
        },
        {
          "username": "wzhudev",
          "href": "https://github.com/wzhudev",
          "avatar": "https://avatars.githubusercontent.com/u/12122021"
        },
        {
          "username": "Dushusir",
          "href": "https://github.com/Dushusir",
          "avatar": "https://avatars.githubusercontent.com/u/26371161"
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
      "forks": 1534,
      "added_stars": 592,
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
      "forks": 3599,
      "added_stars": 181,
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
          "username": "qwen-code-dev-bot",
          "href": "https://github.com/qwen-code-dev-bot",
          "avatar": "https://avatars.githubusercontent.com/u/269191875"
        }
      ]
    },
    {
      "author": "ardia-browser",
      "repo": "ardia",
      "avatar": "https://github.com/ardia-browser.png",
      "repo_link": "https://github.com/ardia-browser/ardia",
      "desc": "Free, open-source Chromium browser with Arc's sidebar, Dia's polish, uBlock Origin, and a CLI for your own agents. Mac, Windows, Linux, iOS & Android.",
      "lang": "Rust",
      "languageColor": "#dea584",
      "stars": 0,
      "forks": 459,
      "added_stars": 557,
      "builtBy": [
        {
          "username": "mantrakp04",
          "href": "https://github.com/mantrakp04",
          "avatar": "https://avatars.githubusercontent.com/u/87142457"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "shivamhwp",
          "href": "https://github.com/shivamhwp",
          "avatar": "https://avatars.githubusercontent.com/u/91240327"
        },
        {
          "username": "araeyn",
          "href": "https://github.com/araeyn",
          "avatar": "https://avatars.githubusercontent.com/u/191039812"
        },
        {
          "username": "luangjokaj",
          "href": "https://github.com/luangjokaj",
          "avatar": "https://avatars.githubusercontent.com/u/6809696"
        }
      ]
    },
    {
      "author": "openai",
      "repo": "codex-security",
      "avatar": "https://github.com/openai.png",
      "repo_link": "https://github.com/openai/codex-security",
      "desc": "OpenAI's Codex Security CLI and TypeScript SDK for finding, validating, and fixing security vulnerabilities. npm: https://www.npmjs.com/package/@openai/codex-security",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1168,
      "added_stars": 196,
      "builtBy": [
        {
          "username": "mldangelo-oai",
          "href": "https://github.com/mldangelo-oai",
          "avatar": "https://avatars.githubusercontent.com/u/269034524"
        },
        {
          "username": "codex",
          "href": "https://github.com/codex",
          "avatar": "https://avatars.githubusercontent.com/u/267193182"
        },
        {
          "username": "ianw-oai",
          "href": "https://github.com/ianw-oai",
          "avatar": "https://avatars.githubusercontent.com/u/269041055"
        },
        {
          "username": "kmbroai",
          "href": "https://github.com/kmbroai",
          "avatar": "https://avatars.githubusercontent.com/u/272643392"
        }
      ]
    },
    {
      "author": "hieunc229",
      "repo": "mailflare",
      "avatar": "https://github.com/hieunc229.png",
      "repo_link": "https://github.com/hieunc229/mailflare",
      "desc": "Email and Workspace, open-source for Professionals and Teams",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1527,
      "added_stars": 760,
      "builtBy": [
        {
          "username": "hieunc229",
          "href": "https://github.com/hieunc229",
          "avatar": "https://avatars.githubusercontent.com/u/8464869"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "bobmcdonald0",
          "href": "https://github.com/bobmcdonald0",
          "avatar": "https://avatars.githubusercontent.com/u/266144304"
        },
        {
          "username": "cankirca",
          "href": "https://github.com/cankirca",
          "avatar": "https://avatars.githubusercontent.com/u/9063990"
        },
        {
          "username": "ssthormess",
          "href": "https://github.com/ssthormess",
          "avatar": "https://avatars.githubusercontent.com/u/3892608"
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
      "forks": 4299,
      "added_stars": 2293,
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
      "author": "Viren070",
      "repo": "AIOStreams",
      "avatar": "https://github.com/Viren070.png",
      "repo_link": "https://github.com/Viren070/AIOStreams",
      "desc": "AIOStreams brings your Stremio addons, debrid services and Usenet together into one list, filtered, sorted and formatted your way, and plays it in Stremio or in its own apps for every screen.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 990,
      "added_stars": 70,
      "builtBy": [
        {
          "username": "Viren070",
          "href": "https://github.com/Viren070",
          "avatar": "https://avatars.githubusercontent.com/u/71220264"
        },
        {
          "username": "webstreamr",
          "href": "https://github.com/webstreamr",
          "avatar": "https://avatars.githubusercontent.com/u/210764791"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "weblate",
          "href": "https://github.com/weblate",
          "avatar": "https://avatars.githubusercontent.com/u/1607653"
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
      "forks": 16389,
      "added_stars": 283,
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
      "author": "CopilotKit",
      "repo": "OpenBot",
      "avatar": "https://github.com/CopilotKit.png",
      "repo_link": "https://github.com/CopilotKit/OpenBot",
      "desc": "The open, self-hostable alternative to closed AI bots. Production-ready, fully customizable, and plugs into every stack: any agent, any model, any tool.",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 1846,
      "added_stars": 1041,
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
          "username": "kevin9327",
          "href": "https://github.com/kevin9327",
          "avatar": "https://avatars.githubusercontent.com/u/5299031"
        },
        {
          "username": "guidovizoso",
          "href": "https://github.com/guidovizoso",
          "avatar": "https://avatars.githubusercontent.com/u/27702539"
        },
        {
          "username": "Ayush7614",
          "href": "https://github.com/Ayush7614",
          "avatar": "https://avatars.githubusercontent.com/u/67006255"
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
      "forks": 2372,
      "added_stars": 202,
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
      "author": "tobi",
      "repo": "qmd",
      "avatar": "https://github.com/tobi.png",
      "repo_link": "https://github.com/tobi/qmd",
      "desc": "mini cli search engine for your docs, knowledge bases, meeting notes, whatever. Tracking current sota approaches while being all local",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 2004,
      "added_stars": 214,
      "builtBy": [
        {
          "username": "tobi",
          "href": "https://github.com/tobi",
          "avatar": "https://avatars.githubusercontent.com/u/347"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "aaronccasanova",
          "href": "https://github.com/aaronccasanova",
          "avatar": "https://avatars.githubusercontent.com/u/32409546"
        },
        {
          "username": "danmackinlay",
          "href": "https://github.com/danmackinlay",
          "avatar": "https://avatars.githubusercontent.com/u/21740"
        },
        {
          "username": "brettdavies",
          "href": "https://github.com/brettdavies",
          "avatar": "https://avatars.githubusercontent.com/u/26392883"
        }
      ]
    }
  ]
}
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
```

## 2. Monthly Stack Trends

**Query:** What stack trends should I follow this month?

**Command:**
```bash
node bin/main.js --json github -s monthly -l go ; node bin/main.js --json github -s monthly -l python ; node bin/main.js --json echojs -s latest -c 10
```

**Output:**
```text
- Fetching feeds...
{
  "source": "github",
  "since": "monthly",
  "language": "go",
  "items": [
    {
      "author": "yetone",
      "repo": "magpie",
      "avatar": "https://github.com/yetone.png",
      "repo_link": "https://github.com/yetone/magpie",
      "desc": "Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… When one runs out, the next takes over.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 4140,
      "added_stars": 17005,
      "builtBy": [
        {
          "username": "yetone",
          "href": "https://github.com/yetone",
          "avatar": "https://avatars.githubusercontent.com/u/1206493"
        },
        {
          "username": "ggbdpq",
          "href": "https://github.com/ggbdpq",
          "avatar": "https://avatars.githubusercontent.com/u/67929842"
        },
        {
          "username": "qq01-hub",
          "href": "https://github.com/qq01-hub",
          "avatar": "https://avatars.githubusercontent.com/u/86464031"
        },
        {
          "username": "yinwu01",
          "href": "https://github.com/yinwu01",
          "avatar": "https://avatars.githubusercontent.com/u/71250493"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "egoist",
      "repo": "mygo",
      "avatar": "https://github.com/egoist.png",
      "repo_link": "https://github.com/egoist/mygo",
      "desc": "Develop desktop apps with native UI or web frontend in Go",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 489,
      "added_stars": 3304,
      "builtBy": [
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "egoist",
          "href": "https://github.com/egoist",
          "avatar": "https://avatars.githubusercontent.com/u/8784712"
        },
        {
          "username": "pseudoyu",
          "href": "https://github.com/pseudoyu",
          "avatar": "https://avatars.githubusercontent.com/u/69753389"
        },
        {
          "username": "joei4cm",
          "href": "https://github.com/joei4cm",
          "avatar": "https://avatars.githubusercontent.com/u/8275967"
        }
      ]
    },
    {
      "author": "ollama",
      "repo": "ollama",
      "avatar": "https://github.com/ollama.png",
      "repo_link": "https://github.com/ollama/ollama",
      "desc": "Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19350,
      "added_stars": 4136,
      "builtBy": [
        {
          "username": "mxyng",
          "href": "https://github.com/mxyng",
          "avatar": "https://avatars.githubusercontent.com/u/2372640"
        },
        {
          "username": "dhiltgen",
          "href": "https://github.com/dhiltgen",
          "avatar": "https://avatars.githubusercontent.com/u/4033016"
        },
        {
          "username": "jmorganca",
          "href": "https://github.com/jmorganca",
          "avatar": "https://avatars.githubusercontent.com/u/251292"
        },
        {
          "username": "BruceMacD",
          "href": "https://github.com/BruceMacD",
          "avatar": "https://avatars.githubusercontent.com/u/5853428"
        },
        {
          "username": "jessegross",
          "href": "https://github.com/jessegross",
          "avatar": "https://avatars.githubusercontent.com/u/6468499"
        }
      ]
    },
    {
      "author": "prometheus",
      "repo": "prometheus",
      "avatar": "https://github.com/prometheus.png",
      "repo_link": "https://github.com/prometheus/prometheus",
      "desc": "The Prometheus monitoring system and time series database.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 11088,
      "added_stars": 1665,
      "builtBy": [
        {
          "username": "fabxc",
          "href": "https://github.com/fabxc",
          "avatar": "https://avatars.githubusercontent.com/u/4948210"
        },
        {
          "username": "juliusv",
          "href": "https://github.com/juliusv",
          "avatar": "https://avatars.githubusercontent.com/u/538008"
        },
        {
          "username": "beorn7",
          "href": "https://github.com/beorn7",
          "avatar": "https://avatars.githubusercontent.com/u/5609886"
        },
        {
          "username": "bboreham",
          "href": "https://github.com/bboreham",
          "avatar": "https://avatars.githubusercontent.com/u/8125524"
        }
      ]
    },
    {
      "author": "docker",
      "repo": "compose",
      "avatar": "https://github.com/docker.png",
      "repo_link": "https://github.com/docker/compose",
      "desc": "Define and run multi-container applications with Docker",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 6084,
      "added_stars": 1742,
      "builtBy": [
        {
          "username": "ndeloof",
          "href": "https://github.com/ndeloof",
          "avatar": "https://avatars.githubusercontent.com/u/132757"
        },
        {
          "username": "glours",
          "href": "https://github.com/glours",
          "avatar": "https://avatars.githubusercontent.com/u/705411"
        },
        {
          "username": "gtardif",
          "href": "https://github.com/gtardif",
          "avatar": "https://avatars.githubusercontent.com/u/437958"
        },
        {
          "username": "rumpl",
          "href": "https://github.com/rumpl",
          "avatar": "https://avatars.githubusercontent.com/u/99933"
        }
      ]
    },
    {
      "author": "getarcaneapp",
      "repo": "arcane",
      "avatar": "https://github.com/getarcaneapp.png",
      "repo_link": "https://github.com/getarcaneapp/arcane",
      "desc": "Modern Docker Management, Designed for Everyone",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 568,
      "added_stars": 2679,
      "builtBy": [
        {
          "username": "kmendell",
          "href": "https://github.com/kmendell",
          "avatar": "https://avatars.githubusercontent.com/u/25576967"
        },
        {
          "username": "getarcaneappbot",
          "href": "https://github.com/getarcaneappbot",
          "avatar": "https://avatars.githubusercontent.com/u/242722930"
        },
        {
          "username": "cabaucom376",
          "href": "https://github.com/cabaucom376",
          "avatar": "https://avatars.githubusercontent.com/u/104145051"
        },
        {
          "username": "GiulioSavini",
          "href": "https://github.com/GiulioSavini",
          "avatar": "https://avatars.githubusercontent.com/u/180265839"
        }
      ]
    },
    {
      "author": "aquasecurity",
      "repo": "trivy",
      "avatar": "https://github.com/aquasecurity.png",
      "repo_link": "https://github.com/aquasecurity/trivy",
      "desc": "Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 987,
      "added_stars": 1109,
      "builtBy": [
        {
          "username": "knqyf263",
          "href": "https://github.com/knqyf263",
          "avatar": "https://avatars.githubusercontent.com/u/2253692"
        },
        {
          "username": "DmitriyLewen",
          "href": "https://github.com/DmitriyLewen",
          "avatar": "https://avatars.githubusercontent.com/u/91113035"
        },
        {
          "username": "nikpivkin",
          "href": "https://github.com/nikpivkin",
          "avatar": "https://avatars.githubusercontent.com/u/100182843"
        },
        {
          "username": "simar7",
          "href": "https://github.com/simar7",
          "avatar": "https://avatars.githubusercontent.com/u/1254783"
        }
      ]
    },
    {
      "author": "strelov1",
      "repo": "freehire",
      "avatar": "https://github.com/strelov1.png",
      "repo_link": "https://github.com/strelov1/freehire",
      "desc": "freehire — the open-source search engine for job seekers",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 411,
      "added_stars": 599,
      "builtBy": [
        {
          "username": "strelov1",
          "href": "https://github.com/strelov1",
          "avatar": "https://avatars.githubusercontent.com/u/10761735"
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
        }
      ]
    },
    {
      "author": "moby",
      "repo": "moby",
      "avatar": "https://github.com/moby.png",
      "repo_link": "https://github.com/moby/moby",
      "desc": "The Moby Project - a collaborative project for the container ecosystem to assemble container-based systems",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 19382,
      "added_stars": 451,
      "builtBy": [
        {
          "username": "thaJeztah",
          "href": "https://github.com/thaJeztah",
          "avatar": "https://avatars.githubusercontent.com/u/1804568"
        },
        {
          "username": "vvoland",
          "href": "https://github.com/vvoland",
          "avatar": "https://avatars.githubusercontent.com/u/5046555"
        },
        {
          "username": "cpuguy83",
          "href": "https://github.com/cpuguy83",
          "avatar": "https://avatars.githubusercontent.com/u/799078"
        },
        {
          "username": "crosbymichael",
          "href": "https://github.com/crosbymichael",
          "avatar": "https://avatars.githubusercontent.com/u/749551"
        },
        {
          "username": "vdemeester",
          "href": "https://github.com/vdemeester",
          "avatar": "https://avatars.githubusercontent.com/u/6508"
        }
      ]
    },
    {
      "author": "netbirdio",
      "repo": "netbird",
      "avatar": "https://github.com/netbirdio.png",
      "repo_link": "https://github.com/netbirdio/netbird",
      "desc": "NetBird securely connects people, machines and AI agents across any network with one identity-based Zero Trust platform. Powered by peer-to-peer WireGuard®",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1901,
      "added_stars": 973,
      "builtBy": [
        {
          "username": "mlsmaycon",
          "href": "https://github.com/mlsmaycon",
          "avatar": "https://avatars.githubusercontent.com/u/7747744"
        },
        {
          "username": "pascal-fischer",
          "href": "https://github.com/pascal-fischer",
          "avatar": "https://avatars.githubusercontent.com/u/32096965"
        },
        {
          "username": "lixmal",
          "href": "https://github.com/lixmal",
          "avatar": "https://avatars.githubusercontent.com/u/17948409"
        },
        {
          "username": "braginini",
          "href": "https://github.com/braginini",
          "avatar": "https://avatars.githubusercontent.com/u/700848"
        },
        {
          "username": "pappz",
          "href": "https://github.com/pappz",
          "avatar": "https://avatars.githubusercontent.com/u/7756831"
        }
      ]
    },
    {
      "author": "argoproj",
      "repo": "argo-cd",
      "avatar": "https://github.com/argoproj.png",
      "repo_link": "https://github.com/argoproj/argo-cd",
      "desc": "Declarative Continuous Deployment for Kubernetes",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 8144,
      "added_stars": 270,
      "builtBy": [
        {
          "username": "alexmt",
          "href": "https://github.com/alexmt",
          "avatar": "https://avatars.githubusercontent.com/u/426437"
        },
        {
          "username": "crenshaw-dev",
          "href": "https://github.com/crenshaw-dev",
          "avatar": "https://avatars.githubusercontent.com/u/350466"
        },
        {
          "username": "jannfis",
          "href": "https://github.com/jannfis",
          "avatar": "https://avatars.githubusercontent.com/u/3942683"
        },
        {
          "username": "jessesuen",
          "href": "https://github.com/jessesuen",
          "avatar": "https://avatars.githubusercontent.com/u/12677113"
        }
      ]
    },
    {
      "author": "cli",
      "repo": "cli",
      "avatar": "https://github.com/cli.png",
      "repo_link": "https://github.com/cli/cli",
      "desc": "GitHub’s official command line tool",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 9512,
      "added_stars": 719,
      "builtBy": [
        {
          "username": "mislav",
          "href": "https://github.com/mislav",
          "avatar": "https://avatars.githubusercontent.com/u/887"
        },
        {
          "username": "vilmibm",
          "href": "https://github.com/vilmibm",
          "avatar": "https://avatars.githubusercontent.com/u/98482"
        },
        {
          "username": "BagToad",
          "href": "https://github.com/BagToad",
          "avatar": "https://avatars.githubusercontent.com/u/47394200"
        },
        {
          "username": "williammartin",
          "href": "https://github.com/williammartin",
          "avatar": "https://avatars.githubusercontent.com/u/1611510"
        },
        {
          "username": "babakks",
          "href": "https://github.com/babakks",
          "avatar": "https://avatars.githubusercontent.com/u/36728931"
        }
      ]
    },
    {
      "author": "infiniflow",
      "repo": "ragflow",
      "avatar": "https://github.com/infiniflow.png",
      "repo_link": "https://github.com/infiniflow/ragflow",
      "desc": "RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 11485,
      "added_stars": 1903,
      "builtBy": [
        {
          "username": "cike8899",
          "href": "https://github.com/cike8899",
          "avatar": "https://avatars.githubusercontent.com/u/8089971"
        },
        {
          "username": "KevinHuSh",
          "href": "https://github.com/KevinHuSh",
          "avatar": "https://avatars.githubusercontent.com/u/12318111"
        },
        {
          "username": "JinHai-CN",
          "href": "https://github.com/JinHai-CN",
          "avatar": "https://avatars.githubusercontent.com/u/33142505"
        },
        {
          "username": "dcc123456",
          "href": "https://github.com/dcc123456",
          "avatar": "https://avatars.githubusercontent.com/u/20180003"
        },
        {
          "username": "wangq8",
          "href": "https://github.com/wangq8",
          "avatar": "https://avatars.githubusercontent.com/u/15903574"
        }
      ]
    },
    {
      "author": "opensandbox-group",
      "repo": "OpenSandbox",
      "avatar": "https://github.com/opensandbox-group.png",
      "repo_link": "https://github.com/opensandbox-group/OpenSandbox",
      "desc": "Secure, Fast, and Extensible Sandbox runtime for AI agents.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1770,
      "added_stars": 1765,
      "builtBy": [
        {
          "username": "Pangjiping",
          "href": "https://github.com/Pangjiping",
          "avatar": "https://avatars.githubusercontent.com/u/62273713"
        },
        {
          "username": "ninan-nn",
          "href": "https://github.com/ninan-nn",
          "avatar": "https://avatars.githubusercontent.com/u/249928781"
        },
        {
          "username": "hittyt",
          "href": "https://github.com/hittyt",
          "avatar": "https://avatars.githubusercontent.com/u/1870207"
        },
        {
          "username": "hpliStartAgain",
          "href": "https://github.com/hpliStartAgain",
          "avatar": "https://avatars.githubusercontent.com/u/118508408"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "gosom",
      "repo": "google-maps-scraper",
      "avatar": "https://github.com/gosom.png",
      "repo_link": "https://github.com/gosom/google-maps-scraper",
      "desc": "Open-source Google Maps scraper for business listings. Export phone numbers, websites, ratings, and reviews to CSV or JSONL. Run it locally with the CLI, web UI, or REST API, or connect your AI agent through the built-in MCP server.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1362,
      "added_stars": 1416,
      "builtBy": [
        {
          "username": "gosom",
          "href": "https://github.com/gosom",
          "avatar": "https://avatars.githubusercontent.com/u/454718"
        },
        {
          "username": "dredozubov",
          "href": "https://github.com/dredozubov",
          "avatar": "https://avatars.githubusercontent.com/u/131368"
        },
        {
          "username": "sbOogway",
          "href": "https://github.com/sbOogway",
          "avatar": "https://avatars.githubusercontent.com/u/92176188"
        },
        {
          "username": "fidalgo",
          "href": "https://github.com/fidalgo",
          "avatar": "https://avatars.githubusercontent.com/u/22743"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        }
      ]
    },
    {
      "author": "go-gitea",
      "repo": "gitea",
      "avatar": "https://github.com/go-gitea.png",
      "repo_link": "https://github.com/go-gitea/gitea",
      "desc": "Git with a cup of tea! Painless self-hosted all-in-one software development service, including Git hosting, code review, team collaboration, package registry and CI/CD",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7466,
      "added_stars": 742,
      "builtBy": [
        {
          "username": "lunny",
          "href": "https://github.com/lunny",
          "avatar": "https://avatars.githubusercontent.com/u/81045"
        },
        {
          "username": "wxiaoguang",
          "href": "https://github.com/wxiaoguang",
          "avatar": "https://avatars.githubusercontent.com/u/2114189"
        },
        {
          "username": "unknwon",
          "href": "https://github.com/unknwon",
          "avatar": "https://avatars.githubusercontent.com/u/2946214"
        },
        {
          "username": "GiteaBot",
          "href": "https://github.com/GiteaBot",
          "avatar": "https://avatars.githubusercontent.com/u/24582011"
        },
        {
          "username": "silverwind",
          "href": "https://github.com/silverwind",
          "avatar": "https://avatars.githubusercontent.com/u/115237"
        }
      ]
    },
    {
      "author": "multica-ai",
      "repo": "multica",
      "avatar": "https://github.com/multica-ai.png",
      "repo_link": "https://github.com/multica-ai/multica",
      "desc": "Shared task board where people and AI coding agents work as teammates. Source-available, self-hostable.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 7756,
      "added_stars": 4424,
      "builtBy": [
        {
          "username": "multica-agent",
          "href": "https://github.com/multica-agent",
          "avatar": "https://avatars.githubusercontent.com/u/280515704"
        },
        {
          "username": "Bohan-J",
          "href": "https://github.com/Bohan-J",
          "avatar": "https://avatars.githubusercontent.com/u/52446949"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "forrestchang",
          "href": "https://github.com/forrestchang",
          "avatar": "https://avatars.githubusercontent.com/u/7857126"
        },
        {
          "username": "NevilleQingNY",
          "href": "https://github.com/NevilleQingNY",
          "avatar": "https://avatars.githubusercontent.com/u/145280634"
        }
      ]
    },
    {
      "author": "rclone",
      "repo": "rclone",
      "avatar": "https://github.com/rclone.png",
      "repo_link": "https://github.com/rclone/rclone",
      "desc": "\"rsync for cloud storage\" - Google Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Wasabi, Google Cloud Storage, Azure Blob, Azure Files, Yandex Files",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 5800,
      "added_stars": 870,
      "builtBy": [
        {
          "username": "ncw",
          "href": "https://github.com/ncw",
          "avatar": "https://avatars.githubusercontent.com/u/536803"
        },
        {
          "username": "albertony",
          "href": "https://github.com/albertony",
          "avatar": "https://avatars.githubusercontent.com/u/12441419"
        },
        {
          "username": "nielash",
          "href": "https://github.com/nielash",
          "avatar": "https://avatars.githubusercontent.com/u/31582349"
        },
        {
          "username": "ivandeex",
          "href": "https://github.com/ivandeex",
          "avatar": "https://avatars.githubusercontent.com/u/9028053"
        },
        {
          "username": "B4dM4n",
          "href": "https://github.com/B4dM4n",
          "avatar": "https://avatars.githubusercontent.com/u/448169"
        }
      ]
    },
    {
      "author": "google",
      "repo": "osv-scanner",
      "avatar": "https://github.com/google.png",
      "repo_link": "https://github.com/google/osv-scanner",
      "desc": "Vulnerability scanner written in Go which uses the data provided by https://osv.dev",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 883,
      "added_stars": 345,
      "builtBy": [
        {
          "username": "G-Rath",
          "href": "https://github.com/G-Rath",
          "avatar": "https://avatars.githubusercontent.com/u/3151613"
        },
        {
          "username": "another-rex",
          "href": "https://github.com/another-rex",
          "avatar": "https://avatars.githubusercontent.com/u/106129829"
        },
        {
          "username": "renovate-bot",
          "href": "https://github.com/renovate-bot",
          "avatar": "https://avatars.githubusercontent.com/u/25180681"
        },
        {
          "username": "osv-robot",
          "href": "https://github.com/osv-robot",
          "avatar": "https://avatars.githubusercontent.com/u/80022306"
        },
        {
          "username": "cuixq",
          "href": "https://github.com/cuixq",
          "avatar": "https://avatars.githubusercontent.com/u/72771658"
        }
      ]
    },
    {
      "author": "etcd-io",
      "repo": "etcd",
      "avatar": "https://github.com/etcd-io.png",
      "repo_link": "https://github.com/etcd-io/etcd",
      "desc": "Distributed reliable key-value store for the most critical data of a distributed system",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 10645,
      "added_stars": 523,
      "builtBy": [
        {
          "username": "gyuho",
          "href": "https://github.com/gyuho",
          "avatar": "https://avatars.githubusercontent.com/u/6799218"
        },
        {
          "username": "ahrtr",
          "href": "https://github.com/ahrtr",
          "avatar": "https://avatars.githubusercontent.com/u/30739825"
        },
        {
          "username": "xiang90",
          "href": "https://github.com/xiang90",
          "avatar": "https://avatars.githubusercontent.com/u/4479947"
        },
        {
          "username": "serathius",
          "href": "https://github.com/serathius",
          "avatar": "https://avatars.githubusercontent.com/u/5873433"
        },
        {
          "username": "yichengq",
          "href": "https://github.com/yichengq",
          "avatar": "https://avatars.githubusercontent.com/u/2976232"
        }
      ]
    },
    {
      "author": "tailscale",
      "repo": "tailscale",
      "avatar": "https://github.com/tailscale.png",
      "repo_link": "https://github.com/tailscale/tailscale",
      "desc": "The easiest, most secure way to use WireGuard and 2FA.",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 3619,
      "added_stars": 1673,
      "builtBy": [
        {
          "username": "bradfitz",
          "href": "https://github.com/bradfitz",
          "avatar": "https://avatars.githubusercontent.com/u/2621"
        },
        {
          "username": "danderson",
          "href": "https://github.com/danderson",
          "avatar": "https://avatars.githubusercontent.com/u/1918"
        },
        {
          "username": "josharian",
          "href": "https://github.com/josharian",
          "avatar": "https://avatars.githubusercontent.com/u/67496"
        },
        {
          "username": "raggi",
          "href": "https://github.com/raggi",
          "avatar": "https://avatars.githubusercontent.com/u/348"
        },
        {
          "username": "andrew-d",
          "href": "https://github.com/andrew-d",
          "avatar": "https://avatars.githubusercontent.com/u/1079173"
        }
      ]
    },
    {
      "author": "VictoriaMetrics",
      "repo": "VictoriaMetrics",
      "avatar": "https://github.com/VictoriaMetrics.png",
      "repo_link": "https://github.com/VictoriaMetrics/VictoriaMetrics",
      "desc": "VictoriaMetrics: fast, cost-effective monitoring solution and time series database",
      "lang": "Go",
      "languageColor": "#00ADD8",
      "stars": 0,
      "forks": 1823,
      "added_stars": 322,
      "builtBy": [
        {
          "username": "valyala",
          "href": "https://github.com/valyala",
          "avatar": "https://avatars.githubusercontent.com/u/283442"
        },
        {
          "username": "hagen1778",
          "href": "https://github.com/hagen1778",
          "avatar": "https://avatars.githubusercontent.com/u/2902918"
        },
        {
          "username": "f41gh7",
          "href": "https://github.com/f41gh7",
          "avatar": "https://avatars.githubusercontent.com/u/18450869"
        },
        {
          "username": "makasim",
          "href": "https://github.com/makasim",
          "avatar": "https://avatars.githubusercontent.com/u/143206"
        },
        {
          "username": "zekker6",
          "href": "https://github.com/zekker6",
          "avatar": "https://avatars.githubusercontent.com/u/1367798"
        }
      ]
    }
  ]
}
- Fetching feeds...
{
  "source": "github",
  "since": "monthly",
  "language": "python",
  "items": [
    {
      "author": "anthropics",
      "repo": "skills",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/skills",
      "desc": "Public repository for Agent Skills",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 23854,
      "added_stars": 17562,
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
      "author": "Jakeschincariol",
      "repo": "instagram-agent-skill",
      "avatar": "https://github.com/Jakeschincariol.png",
      "repo_link": "https://github.com/Jakeschincariol/instagram-agent-skill",
      "desc": "Thirteen Claude skills that run an Instagram account: Reels off 26 scored hook formulas, a viral research skill, a caption linter, and a humanizer. Free, MIT.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1796,
      "added_stars": 6818,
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
      "author": "HKUDS",
      "repo": "DeepTutor",
      "avatar": "https://github.com/HKUDS.png",
      "repo_link": "https://github.com/HKUDS/DeepTutor",
      "desc": "DeepTutor: Lifelong Personalized Tutoring. https://deeptutor.info/.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 7857,
      "added_stars": 11282,
      "builtBy": [
        {
          "username": "pancacake",
          "href": "https://github.com/pancacake",
          "avatar": "https://avatars.githubusercontent.com/u/150592536"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "evan188199-tech",
          "href": "https://github.com/evan188199-tech",
          "avatar": "https://avatars.githubusercontent.com/u/238371241"
        },
        {
          "username": "Pinkllow",
          "href": "https://github.com/Pinkllow",
          "avatar": "https://avatars.githubusercontent.com/u/272976591"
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
      "forks": 13703,
      "added_stars": 25298,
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
      "author": "AgriciDaniel",
      "repo": "claude-seo",
      "avatar": "https://github.com/AgriciDaniel.png",
      "repo_link": "https://github.com/AgriciDaniel/claude-seo",
      "desc": "Universal SEO skill for Claude Code. 29 sub-skills + 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, agent readiness (Lighthouse Agentic Browsing, WebMCP, llms.txt), backlinks, local SEO, e-commerce, international SEO, Google APIs, and PDF/HTML/Excel reporting. 11 optional extensions for live SEO data.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 4245,
      "added_stars": 8474,
      "builtBy": [
        {
          "username": "AgriciDaniel",
          "href": "https://github.com/AgriciDaniel",
          "avatar": "https://avatars.githubusercontent.com/u/223140489"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "Afloat16",
          "href": "https://github.com/Afloat16",
          "avatar": "https://avatars.githubusercontent.com/u/132809511"
        },
        {
          "username": "Nordalux",
          "href": "https://github.com/Nordalux",
          "avatar": "https://avatars.githubusercontent.com/u/129338099"
        }
      ]
    },
    {
      "author": "elementalsouls",
      "repo": "Claude-BugHunter",
      "avatar": "https://github.com/elementalsouls.png",
      "repo_link": "https://github.com/elementalsouls/Claude-BugHunter",
      "desc": "A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3317,
      "added_stars": 27436,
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
      "author": "kajisho5",
      "repo": "ffmpeg-skill",
      "avatar": "https://github.com/kajisho5.png",
      "repo_link": "https://github.com/kajisho5/ffmpeg-skill",
      "desc": "Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 1085,
      "added_stars": 9296,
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
      "author": "nextlevelbuilder",
      "repo": "ui-ux-pro-max-skill",
      "avatar": "https://github.com/nextlevelbuilder.png",
      "repo_link": "https://github.com/nextlevelbuilder/ui-ux-pro-max-skill",
      "desc": "An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 16628,
      "added_stars": 13831,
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
      "author": "anthropics",
      "repo": "knowledge-work-plugins",
      "avatar": "https://github.com/anthropics.png",
      "repo_link": "https://github.com/anthropics/knowledge-work-plugins",
      "desc": "Open source repository of plugins primarily intended for knowledge workers to use in Claude Cowork",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 4187,
      "added_stars": 3183,
      "builtBy": [
        {
          "username": "jordanecker-ant",
          "href": "https://github.com/jordanecker-ant",
          "avatar": "https://avatars.githubusercontent.com/u/305637556"
        },
        {
          "username": "bryan-anthropic",
          "href": "https://github.com/bryan-anthropic",
          "avatar": "https://avatars.githubusercontent.com/u/238056179"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "mattpic-ant",
          "href": "https://github.com/mattpic-ant",
          "avatar": "https://avatars.githubusercontent.com/u/227474486"
        }
      ]
    },
    {
      "author": "TauricResearch",
      "repo": "TradingAgents",
      "avatar": "https://github.com/TauricResearch.png",
      "repo_link": "https://github.com/TauricResearch/TradingAgents",
      "desc": "TradingAgents: Towards Agentic Finance Research",
      "lang": "TypeScript",
      "languageColor": "#3178c6",
      "stars": 0,
      "forks": 23803,
      "added_stars": 4902,
      "builtBy": [
        {
          "username": "Yijia-Xiao",
          "href": "https://github.com/Yijia-Xiao",
          "avatar": "https://avatars.githubusercontent.com/u/48253104"
        },
        {
          "username": "EdwardoSunny",
          "href": "https://github.com/EdwardoSunny",
          "avatar": "https://avatars.githubusercontent.com/u/68405458"
        },
        {
          "username": "CadeYu",
          "href": "https://github.com/CadeYu",
          "avatar": "https://avatars.githubusercontent.com/u/91041827"
        },
        {
          "username": "luohy15",
          "href": "https://github.com/luohy15",
          "avatar": "https://avatars.githubusercontent.com/u/15189961"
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
      "repo": "SkillSpector",
      "avatar": "https://github.com/NVIDIA.png",
      "repo_link": "https://github.com/NVIDIA/SkillSpector",
      "desc": "Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2574,
      "added_stars": 4653,
      "builtBy": [
        {
          "username": "yashrajp22",
          "href": "https://github.com/yashrajp22",
          "avatar": "https://avatars.githubusercontent.com/u/282666402"
        },
        {
          "username": "rng1995",
          "href": "https://github.com/rng1995",
          "avatar": "https://avatars.githubusercontent.com/u/32655573"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "keshprad",
          "href": "https://github.com/keshprad",
          "avatar": "https://avatars.githubusercontent.com/u/32313895"
        }
      ]
    },
    {
      "author": "D4Vinci",
      "repo": "Scrapling",
      "avatar": "https://github.com/D4Vinci.png",
      "repo_link": "https://github.com/D4Vinci/Scrapling",
      "desc": "🕷️ The BEST Web Scraping framework that handles everything from a single request to a full-scale crawl! Don't be shy, join here: https://discord.gg/EMgGbDceNQ and follow here for daily tips and tricks: https://x.com/Scrapling_dev",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 11346,
      "added_stars": 15653,
      "builtBy": [
        {
          "username": "D4Vinci",
          "href": "https://github.com/D4Vinci",
          "avatar": "https://avatars.githubusercontent.com/u/20604835"
        },
        {
          "username": "yetval",
          "href": "https://github.com/yetval",
          "avatar": "https://avatars.githubusercontent.com/u/102706514"
        },
        {
          "username": "AbdullahY36",
          "href": "https://github.com/AbdullahY36",
          "avatar": "https://avatars.githubusercontent.com/u/52079299"
        },
        {
          "username": "SulimanAbdulrazzaq",
          "href": "https://github.com/SulimanAbdulrazzaq",
          "avatar": "https://avatars.githubusercontent.com/u/144490671"
        },
        {
          "username": "codex",
          "href": "https://github.com/codex",
          "avatar": "https://avatars.githubusercontent.com/u/267193182"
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
      "forks": 7312,
      "added_stars": 13425,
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
      "author": "AstrBotDevs",
      "repo": "AstrBot",
      "avatar": "https://github.com/AstrBotDevs.png",
      "repo_link": "https://github.com/AstrBotDevs/AstrBot",
      "desc": "AI Agent Assistant & development framework that integrates lots of IM platforms, LLMs, plugins and AI feature, and can be your openclaw alternative. ✨",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 3733,
      "added_stars": 2465,
      "builtBy": [
        {
          "username": "Soulter",
          "href": "https://github.com/Soulter",
          "avatar": "https://avatars.githubusercontent.com/u/37870767"
        },
        {
          "username": "Raven95676",
          "href": "https://github.com/Raven95676",
          "avatar": "https://avatars.githubusercontent.com/u/176760093"
        },
        {
          "username": "RC-CHN",
          "href": "https://github.com/RC-CHN",
          "avatar": "https://avatars.githubusercontent.com/u/67079377"
        },
        {
          "username": "zouyonghe",
          "href": "https://github.com/zouyonghe",
          "avatar": "https://avatars.githubusercontent.com/u/62183434"
        },
        {
          "username": "wcqqq1214",
          "href": "https://github.com/wcqqq1214",
          "avatar": "https://avatars.githubusercontent.com/u/184596482"
        }
      ]
    },
    {
      "author": "The-PR-Agent",
      "repo": "pr-agent",
      "avatar": "https://github.com/The-PR-Agent.png",
      "repo_link": "https://github.com/The-PR-Agent/pr-agent",
      "desc": "🚀 PR Agent: The Original Open-Source PR Reviewer. This project is not the Qodo free tier.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 2272,
      "added_stars": 3000,
      "builtBy": [
        {
          "username": "mrT23",
          "href": "https://github.com/mrT23",
          "avatar": "https://avatars.githubusercontent.com/u/21198860"
        },
        {
          "username": "PeterDaveHello",
          "href": "https://github.com/PeterDaveHello",
          "avatar": "https://avatars.githubusercontent.com/u/3691490"
        },
        {
          "username": "IsmaelMartinez",
          "href": "https://github.com/IsmaelMartinez",
          "avatar": "https://avatars.githubusercontent.com/u/430992"
        },
        {
          "username": "okotek",
          "href": "https://github.com/okotek",
          "avatar": "https://avatars.githubusercontent.com/u/4869233"
        }
      ]
    },
    {
      "author": "harry0703",
      "repo": "MoneyPrinterTurbo",
      "avatar": "https://github.com/harry0703.png",
      "repo_link": "https://github.com/harry0703/MoneyPrinterTurbo",
      "desc": "利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow.",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 23783,
      "added_stars": 10533,
      "builtBy": [
        {
          "username": "harry0703",
          "href": "https://github.com/harry0703",
          "avatar": "https://avatars.githubusercontent.com/u/4928832"
        },
        {
          "username": "rudycelekli",
          "href": "https://github.com/rudycelekli",
          "avatar": "https://avatars.githubusercontent.com/u/47457359"
        },
        {
          "username": "claude",
          "href": "https://github.com/claude",
          "avatar": "https://avatars.githubusercontent.com/u/81847"
        },
        {
          "username": "c020627",
          "href": "https://github.com/c020627",
          "avatar": "https://avatars.githubusercontent.com/u/251123242"
        },
        {
          "username": "tanishqbaweja",
          "href": "https://github.com/tanishqbaweja",
          "avatar": "https://avatars.githubusercontent.com/u/74068132"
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
      "forks": 6017,
      "added_stars": 12586,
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
      "author": "fastapi",
      "repo": "fastapi",
      "avatar": "https://github.com/fastapi.png",
      "repo_link": "https://github.com/fastapi/fastapi",
      "desc": "FastAPI framework, high performance, easy to learn, fast to code, ready for production",
      "lang": "Python",
      "languageColor": "#3572A5",
      "stars": 0,
      "forks": 10410,
      "added_stars": 2305,
      "builtBy": [
        {
          "username": "tiangolo",
          "href": "https://github.com/tiangolo",
          "avatar": "https://avatars.githubusercontent.com/u/1326112"
        },
        {
          "username": "YuriiMotov",
          "href": "https://github.com/YuriiMotov",
          "avatar": "https://avatars.githubusercontent.com/u/109919500"
        }
      ]
    }
  ]
}
- Fetching feeds...
{
  "source": "echojs",
  "sort": "latest",
  "items": [
    {
      "title": "Hidden Form Fields Can Still End Up in Your API Requests",
      "url": "https://reactdevelopment.substack.com/p/hidden-form-fields-can-still-end",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-12-02T22:13:22.000Z"
    },
    {
      "title": "React Transitions, useDeferredValue and Suspense Explained",
      "url": "https://reactdevelopment.substack.com/p/react-transitions-usedeferredvalue",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-25T19:39:40.000Z"
    },
    {
      "title": "State of JavaScript Survey 2026",
      "url": "https://survey.devographics.com/en-US/survey/state-of-js/2026",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-25T19:12:13.000Z"
    },
    {
      "title": "Lightfin: A lightweight, TradingView price chart alternative",
      "url": "https://lightfin.io/",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-25T18:37:39.000Z"
    },
    {
      "title": "Maze-Maker: Square, circle, triangle, hexagon, star and heart mazes with seven algorithms",
      "url": "https://github.com/evoluteur/maze-maker",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-25T04:17:15.000Z"
    },
    {
      "title": "Auto Agent Protocol (MCP, A2A, PAP are under the hood)",
      "url": "https://github.com/auto-agent-protocol/auto-agent-protocol",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-19T11:02:05.000Z"
    },
    {
      "title": "From Singletons to Dependency Injection in React",
      "url": "https://reactdevelopment.substack.com/p/from-singletons-to-dependency-injection",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-18T08:27:40.000Z"
    },
    {
      "title": "JavaScript Geometry Orthogonalize library",
      "url": "https://github.com/stefanocudini/orthogonalize-js",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-17T11:04:36.000Z"
    },
    {
      "title": "Sometimes three boring statements beats one clever expression",
      "url": "https://allthingssmitty.com/2026/11/16/sometimes-three-boring-statements-beat-one-clever-expression/",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-16T14:10:45.000Z"
    },
    {
      "title": "Xec - TypeScript automation for local, SSH, Docker, and Kubernetes workflows (v0.13)",
      "url": "https://xec.sh/",
      "upvotes": "1",
      "comments": "0",
      "created": "2026-11-15T22:31:27.000Z"
    }
  ]
}
```

## 3. What Builders Are Shipping/Discussing

**Query:** What are builders shipping and discussing right now?

**Command:**
```bash
node bin/main.js --json devto -s top -c 10 ; node bin/main.js --json lobsters -s newest -c 10 ; node bin/main.js --json news -t 10
```

**Output:**
```text
- Fetching feeds...
{
  "source": "devto",
  "tag": null,
  "sort": "top",
  "items": [
    {
      "title": "What Breaks After You Ship With AI?",
      "description": "Hi friends! 👋 I'm so excited! I've been counting down the days, and the first episode of the new...",
      "url": "https://dev.to/codenewbie/what-breaks-after-you-ship-with-ai-1bb6",
      "tags": "codenewbie, podcast, ai, beginners",
      "reactions": 18,
      "comments": 0,
      "reading_time": 4,
      "author": "lolocoding"
    },
    {
      "title": "Gemma 4 as an Agent on an 8 GB GPU: E2B, E4B or 12B?",
      "description": "Gemma 4 12B, as served on an 8 GB RTX 3050, answered 485 of 500 tool-calling tasks. E4B needs thinking on to reach 435, at 2.19x the time; E2B misses most of them. For an agent on this card, serve the 12B with its drafter.",
      "url": "https://dev.to/gde/gemma-4-as-an-agent-on-an-8-gb-gpu-e2b-e4b-or-12b-4l8",
      "tags": "gemma, llm, agents, ai",
      "reactions": 16,
      "comments": 11,
      "reading_time": 12,
      "author": "xbill"
    },
    {
      "title": "Welcome Thread - v404",
      "description": "Leave a comment below to introduce yourself! You can talk about what brought you here, what you're...",
      "url": "https://dev.to/sloan/welcome-thread-v404-4kdh",
      "tags": "welcome",
      "reactions": 27,
      "comments": 53,
      "reading_time": 1,
      "author": "sloan"
    },
    {
      "title": "Declarative WebMCP in React: Read the Form Before Updating State",
      "description": "React state and browser-managed form values do not always have the same owner. That becomes...",
      "url": "https://dev.to/gde/declarative-webmcp-in-react-read-the-form-before-updating-state-ogn",
      "tags": "mcp, react, typescript, webdev",
      "reactions": 15,
      "comments": 3,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "The mental toll of working in tech",
      "description": "Hi folks! 👋 It's been a while since I last wrote here. As some of you may remember, some time ago I...",
      "url": "https://dev.to/klaudiagrz/the-mental-toll-of-working-in-tech-2m6k",
      "tags": "mentalhealth, discuss, career",
      "reactions": 167,
      "comments": 95,
      "reading_time": 7,
      "author": "klaudiagrz"
    },
    {
      "title": "The TorchTPU Book: A Free Guide to PyTorch on Cloud TPU, With Numbers You Can Check",
      "description": "The TorchTPU Book is a free online book for PyTorch engineers who move real models from CUDA to Cloud...",
      "url": "https://dev.to/gde/the-torchtpu-book-a-free-guide-to-pytorch-on-cloud-tpu-with-numbers-you-can-check-28cj",
      "tags": "pytorch, tpu, machinelearning, googlecloud",
      "reactions": 19,
      "comments": 2,
      "reading_time": 10,
      "author": "ainaomotayo"
    },
    {
      "title": "Cloud SQL disaster recovery across regions: one approval, a fence, and what eight failovers taught us",
      "description": "A designated DR replica, the write endpoint and a Cloud Workflow in the recovery region. An alert starts it, a person approves it, and the old primary is fenced. Measured in eight failovers and sixteen switchovers.",
      "url": "https://dev.to/gde/cloud-sql-disaster-recovery-across-regions-one-approval-a-fence-and-what-eight-failovers-taught-222f",
      "tags": "googlecloud, postgres, devops, architecture",
      "reactions": 17,
      "comments": 3,
      "reading_time": 13,
      "author": "migas_moreno"
    },
    {
      "title": "TorchTPU Performance: Execution Modes, XProf and Pallas Kernels",
      "description": "Build the TPU mental model first (tiles, functional graphs, the deferred pipeline, cache tiers, MXU...",
      "url": "https://dev.to/gde/torchtpu-performance-execution-modes-xprof-and-pallas-kernels-5995",
      "tags": "pytorch, tpu, machinelearning, performance",
      "reactions": 16,
      "comments": 3,
      "reading_time": 31,
      "author": "ainaomotayo"
    },
    {
      "title": "Turn an Event Poster into a Reviewable Draft with Chrome's Prompt API",
      "description": "An event poster looks like a convenient shortcut: upload the image and let an AI model fill the form....",
      "url": "https://dev.to/gde/turn-an-event-poster-into-a-reviewable-draft-with-chromes-prompt-api-27kk",
      "tags": "ai, typescript, webdev, api",
      "reactions": 16,
      "comments": 2,
      "reading_time": 4,
      "author": "raju_dandigam"
    },
    {
      "title": "Prompt Pad: The Brain and the Workshop Behind Your AI Agent",
      "description": "When you build an AI agent, you're actually using two separate things, not one.  In this episode of...",
      "url": "https://blog.mlh.com/prompt-pad-the-brain-and-the-workshop-behind-your-ai-agent-359h",
      "tags": "ai, agents, llm, beginners",
      "reactions": 8,
      "comments": 0,
      "reading_time": 1,
      "author": "mlhacks"
    }
  ]
}
- Fetching feeds...
{
  "source": "lobsters",
  "sort": "newest",
  "tag": null,
  "items": [
    {
      "title": "Theseus: an Experiment in Operating System Structure and State Management (2020)",
      "url": "https://files.usenix.org/s3fs-public/cdn/osdi20-boos.pdf",
      "score": 1,
      "comments": 0,
      "tags": [
        "osdev",
        "pdf"
      ],
      "id": "cwphtq"
    },
    {
      "title": "Proof-Oriented Programming in Verus vs. Lean",
      "url": "https://willcrichton.net/notes/verus-lean-bitset/",
      "score": 3,
      "comments": 0,
      "tags": [
        "formalmethods",
        "rust"
      ],
      "id": "du4lhu"
    },
    {
      "title": "Solving the 1 Billion Concurrent Connections (C1B) Problem On My Laptop",
      "url": "https://kyle.cascade.family/posts/solving-the-1-billion-concurrent-connections-c1b-problem-on-my-laptop/",
      "score": 10,
      "comments": 0,
      "tags": [
        "networking"
      ],
      "id": "cytisv"
    },
    {
      "title": "HTML esoterica - en-GB vs en_GB",
      "url": "https://www.htmhell.dev/adventcalendar/2026/1/",
      "score": 6,
      "comments": 0,
      "tags": [
        "web"
      ],
      "id": "seegdh"
    },
    {
      "title": "AX: an agent coordinator",
      "url": "https://rakyll.org/ax/",
      "score": -1,
      "comments": 0,
      "tags": [
        "building-ai-tooling"
      ],
      "id": "5tsocx"
    },
    {
      "title": "A Collision for 38-Step SHA-256",
      "url": "https://eprint.iacr.org/2026/2913",
      "score": 5,
      "comments": 2,
      "tags": [
        "cryptography"
      ],
      "id": "ltlc5f"
    },
    {
      "title": "nvdriver - Open-source Rust Linux kernel driver for NVIDIA GPUs",
      "url": "https://www.notebookcheck.net/Reverse-engineered-open-source-Nvidia-driver-for-Linux-improves-performance-by-up-to-23-over-official-driver.1463274.0.html",
      "score": -1,
      "comments": 1,
      "tags": [
        "hardware",
        "rust"
      ],
      "id": "ysy1dp"
    },
    {
      "title": "NixOS specialisations",
      "url": "https://nobe4.fr/posts/nixos-specialisations/",
      "score": 9,
      "comments": 1,
      "tags": [
        "nix"
      ],
      "id": "7d5wao"
    },
    {
      "title": "Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth",
      "url": "https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html",
      "score": 36,
      "comments": 2,
      "tags": [
        "cryptography",
        "security"
      ],
      "id": "mvjmqo"
    },
    {
      "title": "Peer (to peer) Programming",
      "url": "https://meejah.ca/blog/peer-programming",
      "score": 4,
      "comments": 0,
      "tags": [
        "networking"
      ],
      "id": "mnzi2g"
    }
  ]
}
- Fetching feeds...
{
  "source": "hackernews",
  "items": [
    {
      "by": "intunderflow",
      "descendants": 937,
      "id": 50730738,
      "kids": [
        50741464,
        50730989,
        50731699,
        50731168,
        50734741,
        50741041,
        50731440,
        50735188,
        50731897,
        50731782,
        50730949,
        50736222,
        50734486,
        50741420,
        50733017,
        50735276,
        50735866,
        50732839,
        50741369,
        50733649,
        50740529,
        50734365,
        50731065,
        50731727,
        50733222,
        50736059,
        50732668,
        50735033,
        50732619,
        50732772,
        50741163,
        50737843,
        50741321,
        50733124,
        50737631,
        50735676,
        50739702,
        50738500,
        50735808,
        50732828,
        50737777,
        50736782,
        50736971,
        50737326,
        50737024,
        50740200,
        50731877,
        50734764,
        50738613,
        50737276,
        50736112,
        50740310,
        50732632,
        50731547,
        50737260,
        50730993,
        50731922,
        50731314,
        50731354,
        50738028,
        50736283,
        50735079,
        50733387,
        50730922,
        50741584,
        50741258,
        50730978,
        50732006,
        50734580,
        50732498,
        50731655,
        50736357,
        50731486,
        50732491,
        50741609,
        50730990,
        50730955,
        50741573,
        50734138,
        50730957,
        50740791,
        50738487,
        50730977,
        50739705,
        50739864,
        50734162,
        50731306,
        50731524,
        50735819,
        50732975,
        50731284,
        50731364,
        50731140,
        50731037,
        50733075,
        50733712,
        50732584,
        50731544,
        50732251,
        50737895,
        50732174,
        50732429,
        50731098,
        50736516,
        50731810,
        50731795,
        50732556,
        50733785,
        50731618,
        50734357,
        50734838,
        50732951,
        50738267,
        50731949,
        50731166,
        50737885,
        50736884,
        50739999,
        50737198,
        50736201,
        50733427,
        50732625,
        50735987,
        50738616,
        50732284,
        50735796,
        50738901,
        50740909,
        50734041,
        50731283,
        50732570,
        50735586,
        50738253,
        50732809,
        50734235,
        50735049,
        50734804,
        50734406,
        50733589,
        50732802,
        50731910,
        50735802,
        50730985,
        50731605,
        50734516,
        50734506,
        50734501,
        50734514
      ],
      "score": 1957,
      "time": 1796226747,
      "title": "NSA advises immediate transition to post-quantum cryptography",
      "type": "story",
      "url": "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/"
    },
    {
      "by": "cpach",
      "descendants": 148,
      "id": 50736464,
      "kids": [
        50736789,
        50737488,
        50739214,
        50739263,
        50741093,
        50736830,
        50737405,
        50740109,
        50740424,
        50740102,
        50738100,
        50737106,
        50737206,
        50736977,
        50737107,
        50736759,
        50737015,
        50738516,
        50737620,
        50736826,
        50740590,
        50737710,
        50739987,
        50738817,
        50741606,
        50740550,
        50739095,
        50740084,
        50737521
      ],
      "score": 650,
      "time": 1796246760,
      "title": "Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth",
      "type": "story",
      "url": "https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html"
    },
    {
      "by": "jvdheyden",
      "descendants": 223,
      "id": 50734452,
      "kids": [
        50736605,
        50735895,
        50736032,
        50735861,
        50737548,
        50741548,
        50739494,
        50741483,
        50735500,
        50736376,
        50735373,
        50735151,
        50741063,
        50737750,
        50737207,
        50739227,
        50735517,
        50737553,
        50736956,
        50736310,
        50736487,
        50736513,
        50736162,
        50738450,
        50736403,
        50735862,
        50738916,
        50735759,
        50740674,
        50736585,
        50738685,
        50737090,
        50740810,
        50739724,
        50738026,
        50736398,
        50738511,
        50736087,
        50736534,
        50736650,
        50735200,
        50736400,
        50740468,
        50736155,
        50734994,
        50736462,
        50735997,
        50736030,
        50737795,
        50737503,
        50736362
      ],
      "score": 759,
      "time": 1796239481,
      "title": "What to Make of the NSA Advisory",
      "type": "story",
      "url": "https://words.filippo.io/nsa-advisory/"
    },
    {
      "by": "ronyw7",
      "descendants": 14,
      "id": 50740535,
      "kids": [
        50740901,
        50740809,
        50741077,
        50740894,
        50740821,
        50741512,
        50741373,
        50740787
      ],
      "score": 71,
      "time": 1796270154,
      "title": "Agent harnesses need their eBPF",
      "type": "story",
      "url": "https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/"
    },
    {
      "by": "wilabroard",
      "descendants": 43,
      "id": 50705804,
      "kids": [
        50740510,
        50740891,
        50741518,
        50740647,
        50740669,
        50740091,
        50741296,
        50740829,
        50740230,
        50741380,
        50740175,
        50741051,
        50740638,
        50740332,
        50740924,
        50740642,
        50740832,
        50739798,
        50740679,
        50740414,
        50740100,
        50739894
      ],
      "score": 106,
      "time": 1796070618,
      "title": "The E-ink Computing Challenge",
      "type": "story",
      "url": "https://riddle.press/the-e-ink-computing-challenge/"
    },
    {
      "by": "vishnugupta",
      "descendants": 383,
      "id": 50732864,
      "kids": [
        50733771,
        50738949,
        50733662,
        50734151,
        50733966,
        50740120,
        50735006,
        50733706,
        50734392,
        50733650,
        50734206,
        50738439,
        50738998,
        50738608,
        50737765,
        50733797,
        50740331,
        50740288,
        50740014,
        50737734,
        50734590,
        50734927,
        50735350,
        50733594,
        50740040,
        50735035,
        50741129,
        50734128,
        50739860,
        50734813,
        50734996,
        50735757,
        50733909,
        50737258,
        50733951,
        50738326,
        50734469,
        50734456,
        50735740,
        50734447,
        50735065,
        50733929,
        50738991,
        50737581,
        50736225,
        50734809,
        50739842,
        50739836,
        50735510,
        50734851,
        50738885,
        50740111,
        50738927,
        50737673,
        50741574,
        50735148,
        50734040,
        50734032,
        50740865,
        50737556,
        50735463,
        50739338,
        50734154,
        50734273,
        50733689,
        50734000,
        50733870,
        50733596,
        50740210,
        50737698,
        50738031,
        50737008,
        50736482,
        50736783,
        50739789,
        50740035,
        50734024,
        50733822,
        50733665,
        50734358,
        50734673,
        50736555,
        50734617,
        50735938,
        50735492,
        50738906,
        50734205,
        50735378,
        50740095,
        50735755,
        50741414,
        50740914,
        50741281,
        50740961,
        50738149,
        50737400,
        50734397,
        50733453,
        50735332,
        50735284,
        50733693,
        50737578
      ],
      "score": 447,
      "time": 1796234441,
      "title": "The end of freelance web development",
      "type": "story",
      "url": "https://marcarea.com/weblog/2026/11/04/ai-and-me"
    },
    {
      "by": "edent",
      "descendants": 0,
      "id": 50711763,
      "score": 12,
      "time": 1796109462,
      "title": "HTML esoterica – en-GB vs. en_GB",
      "type": "story",
      "url": "https://www.htmhell.dev/adventcalendar/2026/1/"
    },
    {
      "by": "jonbaer",
      "descendants": 1148,
      "id": 50730556,
      "kids": [
        50738506,
        50731884,
        50733401,
        50731811,
        50735413,
        50736593,
        50733550,
        50739377,
        50741000,
        50734282,
        50737898,
        50741153,
        50733585,
        50735791,
        50738824,
        50738807,
        50739003,
        50738866,
        50735358,
        50739169,
        50739477,
        50735731,
        50739763,
        50733486,
        50736535,
        50735905,
        50736604,
        50734175,
        50735844,
        50731675,
        50733798,
        50737319,
        50738573,
        50738281,
        50738607,
        50733733,
        50735543,
        50739901,
        50738748,
        50734707,
        50734108,
        50733579,
        50731817,
        50731546,
        50731580,
        50741073,
        50731887,
        50732079,
        50733632,
        50739824,
        50740538,
        50736917,
        50739903,
        50732013,
        50731953,
        50731751,
        50732073,
        50739932,
        50734147,
        50737042,
        50738631,
        50735946,
        50741082,
        50739302,
        50733828,
        50734683,
        50739249,
        50734037,
        50734832,
        50734157,
        50733652,
        50739464,
        50733958,
        50740869,
        50736095,
        50737950,
        50739615,
        50736896,
        50737753,
        50736660,
        50733945,
        50740221,
        50734093,
        50739037,
        50739731,
        50735089,
        50734724,
        50734718,
        50739714,
        50737059,
        50733708,
        50733789,
        50734071,
        50736563,
        50740686,
        50731874,
        50734454,
        50736876,
        50740214,
        50735482,
        50736911,
        50738016,
        50737781,
        50736377,
        50734783,
        50737158,
        50736415,
        50731880,
        50734014,
        50740130,
        50739360,
        50733748,
        50731996,
        50734958
      ],
      "score": 405,
      "time": 1796226111,
      "title": "Nvidia partners with SpaceX to launch datacenters into space",
      "type": "story",
      "url": "https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880"
    },
    {
      "by": "thomasm6m6",
      "descendants": 120,
      "id": 50740554,
      "kids": [
        50740826,
        50740689,
        50741486,
        50741227,
        50741322,
        50741340,
        50741139,
        50740796,
        50741277,
        50740991,
        50740912,
        50741080,
        50740624,
        50741346,
        50741176,
        50741268,
        50740864,
        50741352,
        50740855,
        50741424,
        50740972,
        50740913
      ],
      "score": 207,
      "time": 1796270280,
      "title": "Joint statement on transition to post-quantum cryptography",
      "type": "story",
      "url": "https://openai.com/index/joint-statement-post-quantum-cryptography/"
    },
    {
      "by": "NaOH",
      "descendants": 241,
      "id": 50719276,
      "kids": [
        50738140,
        50740923,
        50733010,
        50733172,
        50738265,
        50738441,
        50733316,
        50739074,
        50737783,
        50738330,
        50739852,
        50738530,
        50738857,
        50739844,
        50739501,
        50740557,
        50733068,
        50737431,
        50738691,
        50733393,
        50733014,
        50738138,
        50733444,
        50737130,
        50733361,
        50739972,
        50740694,
        50732987,
        50733450,
        50733277,
        50733122,
        50740441,
        50737512,
        50738098,
        50733052,
        50739127,
        50733110,
        50739462,
        50737385,
        50733142,
        50738353,
        50738095,
        50738035,
        50737887,
        50733501,
        50733296,
        50733082,
        50732966,
        50739540,
        50737451,
        50732970
      ],
      "score": 203,
      "time": 1796151147,
      "title": "The Michigan Left is a clever highway fix for cutting left-turn crashes",
      "type": "story",
      "url": "https://www.jalopnik.com/2329199/highway-michigan-left-turn-crashes-median-u-turn/"
    }
  ]
}
```

## 4. Practical Coding Topics to Study

**Query:** What practical coding topics should I study next?

**Command:**
```bash
node bin/main.js --json reddit -t programming -s top ; node bin/main.js --json devto -t career -s top -c 10
```

**Output:**
```text
- Fetching feeds...
Request error: Request failed with status code 429
✖ Request failed. Check network/API settings and try again.
- Fetching feeds...
{
  "source": "devto",
  "tag": "career",
  "sort": "top",
  "items": [
    {
      "title": "Everyone Can Code Now: 8 Tips for Becoming a Senior Developer in the AI Era",
      "description": "There's a lot of talk about how AI is changing the job market and how coding agents can now do things...",
      "url": "https://dev.to/sylwia-lask/everyone-can-code-now-8-tips-for-becoming-a-senior-developer-in-the-ai-era-3ig8",
      "tags": "discuss, career, leadership, beginners",
      "reactions": 190,
      "comments": 114,
      "reading_time": 7,
      "author": "sylwia-lask"
    },
    {
      "title": "I Studied Every Solo Founder Who Publishes Revenue. They All Run One of 4 Patterns.",
      "description": "I fell for a screenshot last year. A solo founder, publicly shared Stripe dashboard, mid-five figures...",
      "url": "https://dev.to/debashish_ghosal/i-studied-every-solo-founder-who-publishes-revenue-they-all-run-one-of-4-patterns-2hd5",
      "tags": "discuss, ai, career, showdev",
      "reactions": 10,
      "comments": 0,
      "reading_time": 4,
      "author": "debashish_ghosal"
    },
    {
      "title": "It's not the amount of languages and tools in your CV...",
      "description": "The Real #1 Sign You've Become a Senior Software Engineer                                     ...",
      "url": "https://dev.to/canro91/its-not-the-amount-of-languages-and-tools-in-your-cv-cbp",
      "tags": "career, learning, softwaredevelopment, softwareengineering",
      "reactions": 0,
      "comments": 0,
      "reading_time": 1,
      "author": "canro91"
    },
    {
      "title": "Turned away on exam day: the proctoring rules nobody reads until it is too late",
      "description": "You can know the material cold and still lose the exam before the first question loads. Not because...",
      "url": "https://dev.to/exametics/turned-away-on-exam-day-the-proctoring-rules-nobody-reads-until-it-is-too-late-2gj4",
      "tags": "career, productivity, aws, security",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "exametics"
    },
    {
      "title": "Certification renewal in 2027: what five vendors actually require (and what it costs)",
      "description": "Most of us think about certification renewal exactly once: when the email arrives saying we have six...",
      "url": "https://dev.to/exametics/certification-renewal-in-2027-what-five-vendors-actually-require-and-what-it-costs-10k7",
      "tags": "career, aws, cloud, security",
      "reactions": 0,
      "comments": 0,
      "reading_time": 5,
      "author": "exametics"
    },
    {
      "title": "Writing a technical specification developers can actually estimate",
      "description": "Ask three teams to quote the same two-page brief and you will get three numbers that differ by a...",
      "url": "https://dev.to/zoomapps/writing-a-technical-specification-developers-can-actually-estimate-3ho5",
      "tags": "productivity, career, projectmanagement, softwareengineering",
      "reactions": 0,
      "comments": 0,
      "reading_time": 8,
      "author": "zoomapps"
    },
    {
      "title": "How to Hire React Developers: 8 Code-Review Questions That Separate Seniors From Juniors",
      "description": "Most React interviews test whether a candidate can write a component. That's the easy part. What...",
      "url": "https://dev.to/mpiricsoftware/how-to-hire-react-developers-8-code-review-questions-that-separate-seniors-from-juniors-3n2f",
      "tags": "react, javascript, hiring, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "mpiricsoftware"
    },
    {
      "title": "Failed a cert exam? What six vendors actually make you wait (and who caps your attempts)",
      "description": "Most of us book a cloud or networking exam the way we book a dentist appointment: pick the soonest...",
      "url": "https://dev.to/exametics/failed-a-cert-exam-what-six-vendors-actually-make-you-wait-and-who-caps-your-attempts-108g",
      "tags": "aws, azure, certification, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 4,
      "author": "exametics"
    },
    {
      "title": "The Coding Was Never the Expensive Part",
      "description": "Every engineer at a large company pays a tax that nobody budgets for. Before you write a line, you...",
      "url": "https://dev.to/matborowiak/the-coding-was-never-the-expensive-part-248i",
      "tags": "ai, productivity, programming, career",
      "reactions": 5,
      "comments": 0,
      "reading_time": 5,
      "author": "matborowiak"
    },
    {
      "title": "A Take-Home for AI Change Review and Rollback",
      "description": "Consider an illustrative scenario: an AI agent deploys to a shared staging namespace. It has a...",
      "url": "https://dev.to/devio_4040/a-take-home-for-ai-change-review-and-rollback-15ga",
      "tags": "ai, devops, security, career",
      "reactions": 0,
      "comments": 0,
      "reading_time": 2,
      "author": "devio_4040"
    }
  ]
}
```

