# Video editing

Editors, motion graphics, programmatic video, and launch films.

[← Back to index](README.md)

<!-- Add entries below using the format in _template.md. Newest first. -->

### [OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
`status: watching` · `tags: video-production, agent-skill, claude-code, cursor, codex, ffmpeg, remotion, hyperframes, python` · added 2026-11

An open-source video production system created by [calesthio](https://github.com/calesthio), now under the [OpenMontageInc](https://github.com/OpenMontageInc) GitHub organization; the older `calesthio/OpenMontage` URL redirects to the same repo. Per the README, you describe a video in plain language and an AI coding assistant handles research, scripting, voiceover, assets, music, subtitles, editing, and final composition through 12 production pipelines. The README also says the workflow asks for human approval at creative decision points.
**Why I care:** A general end-to-end video pipeline for coding agents, with approval points between the initial idea and the final render.
**Notes:** Shared by [刘小躺 (@lijnji364813) on X](https://x.com/lijnji364813/status/2138968731883548932) (posted 2027-01-01 12:01 UTC, which is 2027-01-01 20:01 Asia/Taipei); nothing indicates the sharer made the project. No author continuations and no quoted post. No images saved.
- **Post claims:** the post says OpenMontage runs the whole process from one sentence; the README's approval steps qualify this. The post's "700+ Agent Skills" is written in the README as "700+ agent skill and production-knowledge files"; the README also claims 100+ tools. `pipeline_defs/` contains 12 production pipeline files, while the README table lists 11 and another README section says "10+". For a reference video, the post says it offers several ways to replicate it; the README describes analyzing it and returning 2–3 differentiated concepts.
- **Install and requirements:** Python 3.10+, FFmpeg, Node.js (patched 22.x ≥ 22.23.4, 24.x ≥ 24.22.1, or 26.x ≥ 26.12.1), and an AI coding assistant; the README has dedicated instructions for Claude Code, Cursor, GitHub Copilot, Codex, and Windsurf. Clone the repo and run `make setup`, then open the project in the assistant.
- **License and pricing:** AGPL-3.0, free to self-host. Per the README, it works without paid API keys, using Piper TTS, Archive.org, NASA, and Wikimedia Commons footage, local composition, and built-in subtitles. Optional paid providers include fal, Kling, Suno, ElevenLabs, and OpenAI.
- **Desktop app:** the same team's separate [OpenMontage Studio](https://openmontage.video/) is closed source, per its [facts page](https://openmontage.video/facts/). It has a free tier, pay-as-you-go credits at $10 per 1,000, and plans at $20, $50, and $200 per month (USD plus tax). It requires signing in and runs on Windows x64 or Apple Silicon Macs with macOS 26+.
- **Repo:** created 2026-03-29 15:23 UTC (Taipei 2026-03-29 23:23); last commit on main cdf36a0 on 2026-12-24 17:43 UTC (Taipei 2026-12-25 01:43); 92,560 stars as of 2027-01-02.
- **Replies:** unanswered questions from @ccllccllcl about how natural the voiceover sounds and from @shending_01 about whether asset copyright is checked automatically. Automatic copyright checking is not confirmed; the official site says third-party assets keep their own licenses. @1asmop4 commented that videos from such a pipeline may all feel the same, and @ajs6888 worried about having to revise the result from scratch.
- **Unverified:** the post's claim that it recently hit GitHub Trending (the README shows an undated trending badge), and the quality of its output.

Related entries by other makers: [wallstreet-explainer](#wallstreet-explainer), a similar topic-to-video agent skill focused on finance explainer shorts; [rea-video](#rea-video), which analyzes a reference video shot by shot and outputs a remake plan; and [Remotion](#remotion), [HyperFrames](#hyperframes), and [FFmpeg](#ffmpeg), which OpenMontage uses for rendering. Not tested.

### [wallstreet-explainer](https://github.com/HeyChengC/wallstreet-explainer)
`status: watching` · `tags: agent-skill, claude-code, short-video, motion-graphics, explainer` · added 2026-11

An open-source agent skill by ChengC (GitHub [HeyChengC](https://github.com/HeyChengC)) for making Wall Street-style finance and tech explainer shorts. The README describes giving it a topic so it writes the copy, finds footage, screenshots news pages, adds a voiceover, and renders the film — with gold oversized numbers, a dark-blue fabric backdrop, and a camera that keeps moving. It documents four modes: landscape 16:9 or portrait 9:16, each with an on-camera presenter (a live person or a digital human) or a faceless cutout style.
**Why I care:** A full short-video pipeline from topic to render, aimed at that finance-explainer look in both landscape and portrait, rather than a single template or a prompt pack.
**Notes:** Shared by [Jump Chen (@jumpchen722)](https://www.threads.com/@jumpchen722/post/DgEboNNo058), who is not the repo owner. The post's two stills are phone screenshots of the GitHub repo page and README, so no local thumbnails were added. The post says the skill can auto-write a script, search news footage, pull evidence frames, generate a voiceover, and cut the video; it lists gold big numbers, motion charts, subject cutouts, highlighted news screenshots, and camera moves; and it names four layout modes for YouTube, Bilibili, Douyin, and Xiaohongshu. Those pipeline and visual-language points appear in the README; the README's four-mode table matches landscape/portrait × on-camera/faceless, and it also names 视频号 alongside Xiaohongshu and Douyin for the vertical mode. GitHub description: "华尔街式财经/科技解读短片 skill：设计思路、风格语言，以及找片、截图、配音、渲染和混音工具。" The README's install path is to send the repo URL to an AI tool, with a manual Claude Code install into `~/.claude/skills/wallstreet-explainer`; it also needs `ffmpeg` on PATH, `pip install -r requirements.txt` (edge-tts, numpy, yt-dlp, opencv-python, Pillow; optional faster-whisper, onnxruntime, rembg), `npm install && npx playwright install chromium`, and fonts downloaded separately (MiSans, 阿里妈妈数黑体, Bebas Neue, Montserrat, Noto Sans SC). GitHub topics include `claude-code`, `claude-skills`, and `codex`. `SKILL.md` mentions local Codex for generating prop stills via `gen_prop.sh`, and says the style is learned from 小Lin说. The screenshot in the post showed 862 stars; GitHub showed about 1,017 stars as of 2026-11-23 (Asia/Taipei). The README says code and docs are MIT, and that third-party footage, screenshots, logos, and people in the samples are not under MIT. The `LICENSE` file is MIT text with "Copyright (c) 2026 wallstreet-explainer contributors" plus that third-party exclusion; GitHub's license metadata is "Other" (NOASSERTION). Not tested.

### [rea-video](https://github.com/JuneYaooo/rea-video)
`status: watching` · `tags: video-analysis, reverse-engineering, aigc-detection, agent-skill, claude-code, ffmpeg` · added 2026-11

Open-source tool that reverse-engineers a video shot by shot: classifies how each shot was made (live footage, AI video, avatar, 3D/animation, code/template, or screen recording), gathers evidence, and outputs a remake plan. Built to run in agents such as Claude Code or Codex. Site: [reavideo.ai](https://www.reavideo.ai/).
**Why I care:** Useful when I want to understand how a reference video was built — filmed vs generated vs coded — and get a shot-level remake plan instead of guessing.
**Notes:** Recommended by [凡森 (@soveryai9319)](https://www.threads.com/@soveryai9319/post/DfieHIeE-yP). README install prompt: `Install https://github.com/JuneYaooo/rea-video, then break down this video: /path/to/video.mp4`. Needs ffmpeg and Python 3.10+. Tools-only mode is offline and free; an optional video-capable model (README names Gemini or Doubao) can add a reverse-engineered prompt per shot. Breakdowns also cover captions and text effects, edit pacing, voice, and music BPM. Evidence includes frame cadence, sensor noise, and AIGC metadata tags. The README's own eval table reports tools-only "how-it-was-made" accuracy of 98.3% on a 15-video tuning set (other splits in [eval/RESULTS.md](https://github.com/JuneYaooo/rea-video/blob/main/eval/RESULTS.md)); those figures are the project's, not independently verified. Apache-2.0 (NOTICE: Copyright 2026 JuneYaooo). About 6.2k GitHub stars as of 2026-11-11 (UTC+8). Not tested.

### [Remotion](https://github.com/remotion-dev/remotion)
`status: watching` · `tags: react, programmatic-video, rendering, compositions, typescript` · added 2026-11

Make videos programmatically with React. Write components, render to MP4. Used for product demos, social clips, and data-driven videos.
**Why I care:** If you already know React, you can make videos without learning new tools. Good for templated content at scale.
**Notes:** Custom license: free for individuals, non-profits, and companies ≤3 employees; larger companies need a paid license. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [MoviePy](https://github.com/Zulko/moviepy)
`status: watching` · `tags: python, video-editing, compositing, scripting, automation` · added 2026-11

Video editing with Python. Cut, concatenate, composite, and add effects programmatically.
**Why I care:** Quick video manipulation in Python scripts without a GUI editor.
**Notes:** MIT. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [FFmpeg](https://github.com/FFmpeg/FFmpeg)
`status: watching` · `tags: encoding, transcoding, cli, video, audio` · added 2026-11

The universal video/audio encoder, decoder, and transcoder. The engine behind most video tools.
**Why I care:** If you're processing video, FFmpeg is probably involved somewhere. Essential CLI tool.
**Notes:** LGPL v2.1+ by default; some optional features are GPL. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [OBS Studio](https://github.com/obsproject/obs-studio)
`status: watching` · `tags: recording, streaming, capture, obs, desktop` · added 2026-11

Free software for live streaming and screen recording. Industry standard for content creators.
**Why I care:** When you need to record a demo, tutorial, or stream.
**Notes:** GPL-2.0. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [MuseTalk](https://github.com/TMElyralab/MuseTalk)
`status: watching` · `tags: lip-sync, talking-head, video, ai, audio-driven` · added 2026-11

Real-time lip synchronization with latent space inpainting. Audio-driven talking head generation.
**Why I care:** Lip-sync for dubbing or avatar videos without manual animation.
**Notes:** Code is MIT; model weights may have separate terms (check repo). From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [Demucs](https://github.com/adefossez/demucs)
`status: watching` · `tags: audio, source-separation, stems, music, vocals` · added 2026-11

Hybrid spectrogram and waveform source separation. Splits audio into stems (vocals, drums, bass, other).
**Why I care:** Extract vocals or instrumentals from a track for remixing or cleaning up audio.
**Notes:** MIT. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)
`status: watching` · `tags: speech, stt, tts, offline, onnx, embedded` · added 2026-11

Offline speech-to-text, text-to-speech, speaker diarization, and more using ONNX runtime. Works on embedded systems, mobile, and servers without internet.
**Why I care:** Local speech processing when you can't or don't want to call an API.
**Notes:** Apache-2.0. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [VoiceStudio](https://github.com/debpalash/VoiceStudio)
`status: watching` · `tags: voice-cloning, tts, dubbing, transcription, local-first, audio` · added 2026-11

Open-source, fully local voice AI studio: voice cloning from a reference recording, voice design from text descriptions, video dubbing with speech timed to the original, dictation, transcription, and audiobook creation. Supports 646 languages via the default OmniVoice engine or other models from the built-in Model Manager.
**Why I care:** A local ElevenLabs alternative that runs on my own hardware with no account or API. The video dubbing feature fits into the launch video workflow alongside [HyperFrames](#hyperframes) and [cinematic-shot](#cinematic-shot).
**Notes:** Runs on macOS (Apple Silicon with Metal), Windows (NVIDIA CUDA, AMD ROCm, CPU), Linux (CUDA, CPU, Vulkan for GGUF), and Docker. Python backend. Optional paid Pro tier for commercial licensing and multi-device sync; optional Cloud tier (early access) for hosted API. AGPL-3.0. Not tested. Docs: <https://voicestudio.sh>.

### [HyperFrames](https://github.com/heygen-com/hyperframes)
`status: watching` · `tags: html-to-video, programmatic-video, agent-skill, claude-code, gsap, ffmpeg, motion-graphics` · added 2026-10

HeyGen's open-source framework for turning HTML, CSS, media, and seekable animations (GSAP etc.) into deterministic MP4s. "Write HTML. Render video. Built for agents." Use it from the CLI, as skills/a plugin in coding agents, or as the rendering engine behind other tools.
**Why I care:** A rendering stack agents are already trained to use. [cinematic-shot](#cinematic-shot) and [Prompt Motion](#prompt-motion) prompts describe the look; HyperFrames turns it into the actual MP4. Good for launch videos, PR walkthroughs with animated diffs, chart and map animations, and social videos with captions. An HTML-first alternative to Remotion, with a migration skill for existing Remotion code.
**Notes:** Claude Code: `claude plugin marketplace add heygen-com/hyperframes` then `claude plugin install hyperframes@hyperframes`, and use `/hyperframes:hyperframes`. Other agents: `npx hyperframes skills update` installs the core skills (`/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry`, `/media-use`). Manual: `npx hyperframes init my-video`, then `preview` / `render`. The registry has about 450 ready-made blocks (transitions, titles, kinetic type, captions, charts, 3D). `frame.md` adapts a brand's `design.md` for video. Needs Node 22+ and FFmpeg. Apache-2.0, ~72k stars. Docs: <https://hyperframes.heygen.com>.

### [Prompt Motion](https://prompt-motion.com/)
`status: watching` · `tags: inspiration, prompts, agent-skill, motion-graphics, ai-video` · added 2026-10

A gallery of motion videos made with Claude Opus 5.5, each shown with the prompt or skill that produced it. Filter by style: product UI, phone, charts, diagrams, kinetic type, shapes, particles, characters, photos, music, and code.
**Why I care:** A reference library to start from. Find a video close to the look I want, copy its prompt or skill, and adapt it to my own product. Pairs well with [cinematic-shot](#cinematic-shot) for launch videos.
**Notes:** The site lets you customize a prompt for your own project, and has a weekly email recap. Made by [@p4nthera_](https://x.com/p4nthera_).

### [cinematic-shot](https://github.com/1weiho/cinematic-shot)
`status: watching` · `tags: agent-skill, launch-video, product-marketing, stills` · added 2026-10

An agent skill that directs cinematic product launch films: steep, close-up "hero shots" of real UI floating on a dark or studio stage, with shallow depth of field and a slow camera drift, cut together and ending on one line of copy and the logo. It can also shoot matching stills (hero image, social card, poster).
**Why I care:** It gives an AI agent a full art direction (story, shot list, light, motion, sound) for polished launch videos of my own products without hand-editing. It doesn't pick the rendering stack, so it should work with whatever tool I render with.
**Notes:** Install with `npx skills add 1weiho/cinematic-shot`, then ask the agent something like "Make a cinematic launch video for our new search feature." The method lives in `SKILL.md`, the exact recipes in `references/look.md`, and a sample 52 s shot list in `references/shot-list-example.md`. MIT licensed.
