# Knowledge management

Note-taking, personal knowledge bases, and tools for organizing information.

[← Back to index](README.md)

<!-- Add entries below using the format in _template.md. Newest first. -->

### [socratic-tutor (janestreet/agent_skills)](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md)
`status: watching` · `tags: agent-skill, tutoring, education, socratic-method, learning, spaced-review` · added 2026-11

An agent skill by Jane Street that, per the [agent_skills README](https://github.com/janestreet/agent_skills), turns an LLM into a strict personal tutor using the Socratic method. Per `SKILL.md`, it is for ongoing teaching sessions (triggers include "teach me", "tutor me", "quiz me", "drill me", and "help me master"), not one-off "explain X" questions. It splits a topic into 4–10 subskills, runs a diagnostic of 3–5 questions, and tracks each subskill on a skill map from 0 (unaware) to 5 (can teach it / handle edge cases). It then asks one question at a time, prompting the user to predict, explain, find flaws, or apply ideas. When the user is wrong, it asks a narrower question and only explains directly after 2–3 failed attempts, followed by a re-test from a different angle.
**Why I care:** A single, reusable instruction file that makes an LLM check understanding through questions and repeated review instead of lecturing, and that can be used with ordinary chatbots as well as coding agents.
**Notes:** Source: GitHub link shared directly by me; there is no Threads post. Per `SKILL.md`, a level rises only after demonstrated performance across 2+ independent checks, at least one of them unprompted recall; earlier subskills are periodically re-tested without warning, and the course ends with a final mixed assessment once every subskill reaches the target (default 4/5, or 5/5 for full mastery). User commands: "show progress", "harder" / "easier", "just tell me", "save state" (emits a block to paste into a new session), and "resume from:". Where tools are available and relevant, it sets practical exercises and checks the user's actual output; no specific tool or model is required. Install per the README: copy the skill directory into the skills folder of a coding agent that supports the common `SKILL.md` format and ask it to "teach me X", or paste the body of `SKILL.md` into a plain chatbot (or a custom/system prompt). MIT, copyright (c) 2026 Jane Street Group, LLC, confirmed in `LICENSE.md`. socratic-tutor is the only skill in the repo as of 2027-01-02. The README says these skills are exported from Jane Street's internal repository and that Jane Street is not looking for new skills or pull requests that change existing text. Repo created 2026-11-03 16:50 UTC (Taipei 2026-11-04 00:50); last commit 45a7e47 on 2026-11-30 15:10 UTC (Taipei 2026-11-30 23:10); 23,964 stars as of 2027-01-02. Related learning and teaching entries by other authors: [Japanese self-study recommendations](#japanese-self-study-recommendations), which mentions saving notes to an SRS, and [Anatomy](3d-rendering.md#anatomy), an agent skill that explains technical ideas with interactive figures. Not tested.

### [Japanese self-study recommendations](https://www.threads.com/@yuki.studiesjp/post/Dg5FQPEEu5N)
`status: watching` · `tags: language-learning, japanese, self-study, reading, textbooks, jlpt` · added 2026-11

A text-only Threads post by Yuki _日文學習筆記 🌻 (@yuki.studiesjp), tagged "Study Japanese", that gives seven pieces of advice for people studying Japanese on their own ("給正在自學日文的人一點真實建議") and says following its "7 個方向" can make Japanese improve noticeably within three months ("想在 3 個月內讓日文實力明顯躍升"). The seven directions are: (1) make hiragana and katakana automatic, using news for katakana loanwords; (2) build vocabulary and kanji by reading with audio and shadowing, looking words up and saving them to an SRS; (3) use free YouTube courses for beginner grammar; (4) work through the Tobira textbooks; (5) move to *Authentic Japanese* for upper-intermediate reading; (6) use 新完全掌握 (Shin Kanzen Master), especially the grammar and reading volumes, when preparing for N2 or N1; and (7) write a short Japanese diary every night and have AI or a Japanese friend correct it. The post names six resources as plain text, with no outbound links.
**Why I care:** A level-by-level path from kana to N1 prep, with a named app, two lesson playlists, and three textbook series to check, rather than a generic list of tips.
**Notes:** From [Yuki's post](https://www.threads.com/@yuki.studiesjp/post/Dg5FQPEEu5N) and the author's continuation and replies (posted 2026-12-13 22:21 Asia/Taipei). Text only; no images or video. All advice and claims below are the post's unless attributed to a primary source. The post opens by saying "我母親是東大日語研究教授，我自己有 5 年同步口譯經驗，也考過兩次 N1" (my mother is a Japanese-language research professor at the University of Tokyo; I have 5 years of simultaneous-interpreting experience and have taken the N1 twice). The same account's bio reads "從零到 N2 的 18 個月 📕 台中 | 準備去日本留學" (18 months from zero to N2; Taichung; preparing to study in Japan). These two statements differ; this entry only records the difference. Resources, checked 2026-12-14 (Asia/Taipei):

1. **Tadoku App** — most likely [Tadoku: Learn to Read Japanese](https://apps.apple.com/us/app/tadoku-learn-to-read-japanese/id6754002097) ([Google Play: "Tadoku: Learn Japanese Reading"](https://play.google.com/store/apps/details?id=com.brilliantcorp.japanesetube)), since the post gives no link. The App Store lists the developer and seller as Quan Pham, with copyright "© Brilliant Corp"; Google Play lists "Better Learn Company". Free to download with in-app purchases; the US App Store lists Plus+ at $9.99/month, $24.99/3 months, and $49.99/year, plus several "Premium 1 Year $49.99" items. The store description matches several of the post's points: it mentions a library of "stories, news articles, and podcasts", "Tap any word for instant definitions, furigana annotations, and native audio", and "Smart Vocabulary Builder & SRS". It says "Active Graded Listening" but does not describe graded articles for shadowing; one App Store review says it found "No graded readers." The app is not the nonprofit NPO Tadoku Supporters' graded-reader project ([tadoku.org](https://tadoku.org/japanese/en/)); nothing on the store listings links the two.
2. **[Japanese Language Lessons](https://www.youtube.com/playlist?list=PL4071737C12790477)** — a YouTube playlist by JapanSocietyNYC, described as "Learn Japanese with Japan Society", with 24 videos.
3. **[Waku Waku Japanese Language Lessons!](https://www.youtube.com/playlist?list=PLF97A549D60C2EBA4)** — also a YouTube playlist by JapanSocietyNYC (47 videos), described as "Fun, quick and easy Japanese Language Lessons!" The post presents it as a separate recommendation, but both playlists come from the same channel.
4. **Tobira** — Kurosio Publishers (くろしお出版). The post's titles match current books: [*TOBIRA I: Beginning Japanese*](https://tobirabeginning.9640.jp/introduction/series/) and *TOBIRA II: Beginning Japanese* (3,850 yen each, tax included), and [*TOBIRA I: Intermediate Japanese*](https://www.9640.jp/nihongo/en/search/?key=Textbook+for+Total+Skills&search=9) (September 2025) and *TOBIRA II: Intermediate Japanese* (September 2026), 2,860 yen each. The publisher says the intermediate pair is the revised, split edition of the 2009 *TOBIRA: Gateway to Advanced Japanese*. The post calls the beginning books "N5 程度"; the publisher describes them as beginner (初級) and does not give a JLPT level on the pages checked.
5. **[*Authentic Japanese: Progressing from Intermediate to Advanced*](https://store.jtpublishing.co.jp/en/pages/authentic-japanese)** — The Japan Times Publishing; current edition "[New Edition]" (新・中級から上級への日本語). The publisher lists it at ¥3,200 on its digital store and 3,520 yen (incl. tax) for the 2025 audio-download print edition, with a workbook sold separately. It describes the book as "a comprehensive textbook for intermediate learners aiming to reach an advanced level" with "authentic reading passages", and says the passages were "not … watered down for learners". The post's statement that many US university Japanese departments use it for upper-level courses is the post's claim and was not verified.
6. **[新完全マスター (Shin Kanzen Master)](https://www.3anet.co.jp/np/list.html?series_id=4)** — スリーエーネットワーク (3A Corporation). The post writes the series name as 新完全掌握; the publisher's name is 新完全マスター. The series has volumes by level and skill. The N2 grammar volume is 1,320 yen and N2 reading 1,540 yen (tax included); the N1 grammar volume is 1,320 yen. The publisher describes the N2 grammar book as organizing 211 grammar forms "意味機能ごとに" (by meaning and function), which lines up with the post's point that the series groups grammar by actual usage.

Not tested.

### [marketingskills](https://github.com/coreyhaines31/marketingskills)
`status: watching` · `tags: agent-skill, marketing, cro, seo, copywriting, growth` · added 2026-11

A collection of AI agent skills by Corey Haines (@coreyhaines31) for marketing tasks. The README describes it as built for technical marketers and founders who want AI coding agents to help with conversion optimization, copywriting, SEO, analytics, and growth engineering, and says it works with Claude Code, OpenAI Codex, Cursor, Windsurf, and any agent that supports the [Agent Skills spec](https://agentskills.io). The README groups skills across conversion optimization (`cro` and related), copy and email, SEO and discovery including `ai-seo` (described there as AEO, GEO, and LLMO), measurement and testing (`ab-testing`), and growth engineering, with `product-marketing` as a foundation the other skills read first.
**Why I care:** Ready-made marketing skill files an agent can load — CRO, copy, SEO/GEO, email, experiments — instead of restating that context in every chat.
**Notes:** Shared by [Whyanlate｜數據驅動營銷 (@goldfishbrainmarketing)](https://www.threads.com/@goldfishbrainmarketing/post/DgUOt1uESPS) (no stills), who is not the repo owner. The post cites 63,216 GitHub stars and says that figure is higher than many publicly listed SaaS companies' repos. It describes a set of marketing skill files for AI agents covering CRO, copywriting, SEO, GEO, email, and growth experiments, argues that the project caught on because it turns marketing knowledge into something installable, and adds that whether this can replace consultants is a separate question, but that knowledge is already moving from "content" to "an asset." The link card showed about 63k stars, about 9k forks, and 91 contributors. GitHub showed 63,264 stars (and 9,244 forks) as of 2026-11-29 (Asia/Taipei). The README confirms those topic areas (including `ai-seo` for GEO) and lists 53 skills as of the same date. Recommended install from the README: `npx skills add coreyhaines31/marketingskills`. Site: <https://marketing-skills.com>. MIT (Copyright 2025 Corey Haines), confirmed in the repo `LICENSE`. Not tested.

### [social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills)
`status: watching` · `tags: agent-skill, social-media, research, comments, ads` · added 2026-11

A set of agent skills by ScrapeCreators for social media research: finding outlier posts, mining comments, tearing down competitors, analyzing ad libraries, and related workflows. The README says this is meant to give an agent complete research workflows across TikTok, Instagram, YouTube, Reddit, X/Twitter, LinkedIn, and other public social sources, powered by the ScrapeCreators API.
**Why I care:** Ready-made research loops (outliers, comments, ads, competitors) instead of wiring scraping and analysis from scratch each time.
**Notes:** Shared by [牛叔叔 (@ChantoziQ)](https://x.com/ChantoziQ/status/2124513984984555683) (no stills), who is not the repo owner. The post says the skills can find above-average hits on an account, mine comments for what people are asking or complaining about, and break down competitors and their ads, and that they work with Claude Code, Cursor, Codex, and Gemini CLI. The README confirms those workflows (`outlier-post-finder`, `comment-mining`, `competitor-social-research`, `ad-library-teardown`, and others) and lists additional platforms (Facebook, Threads, Bluesky, Pinterest, Rumble, and ad libraries) and additional Agent Skills hosts (GitHub Copilot, Windsurf, VS Code). The post does not mention an API key; the README requires `SCRAPECREATORS_API_KEY` from <https://scrapecreators.com> and says the product extracts public social data only. Install from the README: `npx skills add ScrapeCreators/social-media-research-skills`. Site: <https://scrapecreators.com>. About 7,375 GitHub stars as of 2026-11-24 (Asia/Taipei). MIT (Copyright 2026 ScrapeCreators), confirmed in the repo `LICENSE`. Not tested.

### [Langflow](https://github.com/langflow-ai/langflow)
`status: watching` · `tags: agents, rag, visual-builder, llm, workflows` · added 2026-11

An open-source platform by the Langflow project (GitHub [langflow-ai](https://github.com/langflow-ai)) for building and deploying AI-powered agents and workflows. The README describes a visual authoring canvas plus built-in API and MCP servers, with support for major LLMs, vector databases, and a growing library of AI tools. Highlighted features include an interactive playground for step-by-step testing, multi-agent orchestration with conversation management and retrieval, and the option to deploy a flow as an API, an MCP server, or exported JSON.
**Why I care:** A visual way to assemble model, prompt, data, and tool steps and test them incrementally, instead of wiring an agent or RAG pipeline only in code.
**Notes:** Shared by [AI郵報 (@aiposthub)](https://www.threads.com/@aiposthub/post/DgD6bXsAeto) (no stills; the post itself has no GitHub URL). Its article <https://www.aiposthub.com/langflow-156k-stars-visual-ai-agent-rag-builder/> and the post's link-card image point to langflow-ai/langflow. The post says GitHub has over 150,000 stars; the article title cites 156,000 (15.6万); the card showed 157k stars and 10k forks. GitHub showed 156,867 stars (and 10,437 forks) as of 2026-11-23 (Asia/Taipei). In the post, @aiposthub cautions that model APIs, key management, deployment, and answer quality still have to be set up and tested yourself. The README documents self-hosting (`uv pip install langflow -U`, then `uv run langflow run` at http://127.0.0.1:7860), Docker and desktop installs, authentication for official packages, and [deployment guides](https://docs.langflow.org/deployment-overview). Site: <https://www.langflow.org/>. MIT (Copyright 2024 Langflow), confirmed in the repo `LICENSE`. Not tested.

### [STORM](https://github.com/stanford-oval/storm)
`status: watching` · `tags: knowledge-curation, research, llm, citations, co-storm` · added 2026-11

An open-source LLM knowledge-curation system from the Stanford Open Virtual Assistant Lab (Stanford OVAL) that researches a topic and generates a full-length report with citations. The README expands the name as "Synthesis of Topic Outlines through Retrieval and Multi-perspective Question Asking": a pre-writing stage that collects references and builds an outline through perspective-guided question asking and a simulated conversation with a topic expert, then a writing stage that produces a Wikipedia-like article with citations. Co-STORM, in the same repo, adds a collaborative discourse so a human can observe or steer the discussion.
**Why I care:** A structured research-to-draft pipeline — multi-perspective search, outline, then a cited long draft — rather than a single chat prompt that dumps a report.
**Notes:** Shared by [AI郵報 (@aiposthub)](https://www.threads.com/@aiposthub/post/DgE6S7qAasK) (no stills; the post itself has no GitHub URL). Its article <https://www.aiposthub.com/stanford-storm-ai-wikipedia-research-agent/> and the post's link-card image point to stanford-oval/storm; the article title cites 31,000 stars (3.1万) and the card showed 32k. GitHub showed about 31,933 stars as of 2026-11-23 (Asia/Taipei). In the post, @aiposthub cautions that open source does not mean the cloud models and search APIs are free, and that citations do not mean the content is correct — sources still need human checking. The README does require language-model and search API keys (examples use OpenAI and Bing) and says "the system cannot produce publication-ready articles that often require a significant number of edits." Live preview: <https://storm.genie.stanford.edu/>. Install from the README: `pip install knowledge-storm`. Contact people listed in the README: Yijia Shao and Yucheng Jiang. The README's citations are the NAACL 2024 STORM paper (Shao, Jiang, Kanell, Xu, Khattab, and Lam) and the EMNLP 2024 Co-STORM paper (Jiang, Shao, Ma, Semnani, and Lam). MIT (Copyright 2024 Stanford Open Virtual Assistant Lab), confirmed in the repo `LICENSE`. Not tested.

### [Fabric](https://github.com/danielmiessler/Fabric)
`status: watching` · `tags: ai, prompts, patterns, cli` · added 2026-11

An open-source framework by Daniel Miessler for augmenting humans using AI. The README describes it as a way to create, collect, and organize prompts — which it calls Patterns — by real-world task, and to run them from the command line or in other tools. Examples in the README include extracting the interesting parts of YouTube videos and podcasts, summarizing academic papers, explaining code, and turning bad documentation into usable documentation.
**Why I care:** A single place to keep and run task-specific prompts instead of hunting through one-off chat sessions — closer to a personal pattern library than to another chatbot.
**Notes:** The GitHub description matches the README's "open-source framework for augmenting humans using AI" line. Origin story: <https://danielmiessler.com/p/fabric-origin-story> (the page loaded when checked). One-line install from the README: `curl -fsSL https://raw.githubusercontent.com/danielmiessler/fabric/main/scripts/installer/install.sh | bash`. The README says `fabric` was created by Daniel Miessler in January 2024; primary contributors listed there also include Jonathan Dunn, Scott Behrens, and Andre Guerra. About 44.7k GitHub stars as of 2026-11-23 (Asia/Taipei). GitHub and the README badge label the project MIT; the repo's `LICENSE` file is MIT text with the copyright line "Copyright (c) 2012-2024 Scott Chacon and others." Not the same project as the [Fabric.js](frontend.md#fabricjs) canvas library in frontend.md. Not tested.

### [Flexoki](https://github.com/kepano/flexoki)
`status: watching` · `tags: color-scheme, theme, syntax-highlighting, obsidian` · added 2026-11

An inky color scheme for prose and code, designed for comfortable long-form reading and writing. Ports available for many editors and apps including Obsidian, VS Code, and terminals.
**Why I care:** A cohesive palette that works across writing and coding tools. Pairs well with the Minimal theme for Obsidian.
**Notes:** MIT. Not tested. Docs: <https://stephango.com/flexoki>.

### [Obsidian Minimal](https://github.com/kepano/obsidian-minimal)
`status: watching` · `tags: obsidian, theme, customization` · added 2026-11

A distraction-free and highly customizable theme for Obsidian. Focuses on typography, density, and color scheme options.
**Why I care:** A clean starting point for Obsidian that stays out of the way. The companion Minimal Theme Settings plugin adds toggles for all the options.
**Notes:** MIT. Not tested. Docs: <https://minimal.guide>.

### [40 Questions](https://github.com/kepano/40-questions)
`status: watching` · `tags: reflection, yearly-review, templates, obsidian` · added 2026-11

A set of questions for yearly and decade-end self-reflection: what went well, what didn't, what to change.
**Why I care:** A structured prompt for annual reviews. Can be imported into Obsidian or any note-taking tool.
**Notes:** No declared license. Not tested. Article: <https://stephanango.com/40-questions>.

### [Obsidian Sample Plugin](https://github.com/obsidianmd/obsidian-sample-plugin)
`status: watching` · `tags: obsidian, plugin-development, template, typescript` · added 2026-11

Official template for building Obsidian community plugins. Includes TypeScript build configuration, esbuild setup, and development best practices.
**Why I care:** The starting point if I want to build my own Obsidian plugin. Maintained by the Obsidian team.
**Notes:** 0BSD (permissive). Not tested. Docs: <https://docs.obsidian.md>.

### [Obsidian Releases](https://github.com/obsidianmd/obsidian-releases)
`status: watching` · `tags: obsidian, plugins, themes, registry` · added 2026-11

The official community plugin list, theme list, and release metadata for Obsidian. This is where plugins and themes register to appear in Obsidian's built-in browser.
**Why I care:** The canonical source for discovering Obsidian plugins and themes, and the place to submit my own.
**Notes:** No declared license (registry data). Not tested.

### [JSON Canvas](https://github.com/obsidianmd/jsoncanvas)
`status: watching` · `tags: file-format, canvas, spec, interoperability` · added 2026-11

An open file format for infinite canvas data. Used by Obsidian Canvas and designed for interoperability with other tools.
**Why I care:** An open spec means canvas files aren't locked to one app. Useful if I build tools that read or write canvas data.
**Notes:** MIT. Not tested. Spec: <https://jsoncanvas.org>.

### [Kepano Obsidian Vault](https://github.com/kepano/kepano-obsidian)
`status: watching` · `tags: obsidian, vault-template, note-taking, pkm` · added 2026-11

A personal Obsidian vault template with a bottom-up approach to note-taking and organizing interests. Includes folder structure, templates, and example notes.
**Why I care:** A working example of how to structure an Obsidian vault. Good starting point to adapt rather than building from scratch.
**Notes:** MIT. Not tested. Article: <https://stephango.com/vault>.
