# 3D rendering

3D engines, WebGL, modeling, and rendering pipelines.

[← Back to index](README.md)

<!-- Add entries below using the format in _template.md. Newest first. -->

### [NeDO cloth simulation tools and 3D garment workflow prompt](https://x.com/Jackmudr/status/2139268655607332972)
`status: watching` · `tags: 3d, blender, cloth-simulation, physics, garments, unreal-engine, agents, prompt` · added 2026-11

A list by Jack (@Jackmudr) of four open-source projects around NeDO (Neural Deformable Optimizer), a learned solver for cloth and deformable-object simulation, followed by a prompt for having an AI coding agent build an automated workflow from a garment reference image to an animated 3D garment in Blender and Unreal Engine. Jack is the sharer; the makers are listed below.
**Why I care:** Cloth simulation is a hard part of animated 3D characters, and these projects offer alternatives for both NVIDIA GPUs and Apple Silicon or CPU-only Blender setups.
**Notes:** From [Jack's post on X](https://x.com/Jackmudr/status/2139268655607332972) (posted 2027-01-02 07:52 UTC, which is 2027-01-02 15:52 Asia/Taipei). Jack's bio describes sharing AI tools and demos. No author continuations. The post and its quoted post are video only; no images saved. Checked 2027-01-02 (Asia/Taipei); none of the four repos lists a paid plan.
- **Quoted post:** [Ty Bach (@bachxth)](https://x.com/bachxth/status/2139145244860137520) (2027-01-01 23:42 UTC, which is 2027-01-02 07:42 Asia/Taipei) says he built a garment agent that takes a concept image, cuts flat patterns, drapes, does look development, and solves the cloth with NeDO: 3 minutes to solve a 10-second clip on an RTX 5090, with 60 fps playback in Unreal. In replies there, Ty Bach describes it as a [custom pipeline](https://x.com/bachxth/status/2139167957456736514) and says he will [try to put together a shareable repo](https://x.com/bachxth/status/2139181380525551636). The linked projects below cover the physics step; none is Ty Bach's complete garment pipeline. The performance figures are unverified.

1. **[NeDO](https://github.com/zhojyu/nedo)** — by Jingyu Zhou, Chenyang Zhou, Junjie Cao (Dalian University of Technology), Miles Macklin, and Anka He Chen (NVIDIA), per the README and the [project page](https://ankachan.github.io/Projects/NeDO/) linked in the post; the repo links another [official project page](https://zhoujingyu.com/nedo/). Standalone implementation in Python with pretrained checkpoints. The project page says the model has around 110K parameters and, trained on single-layer garments, generalizes to multi-layer garments. **Apache-2.0**. The README says it was tested on Linux with an NVIDIA GPU (CUDA 12), set up with Conda; it can export a rollout as an animated Blender scene. Created 2026-11-27 10:40 UTC (Taipei 2026-11-27 18:40); last commit b857e45 on 2026-12-30 00:38 UTC (Taipei 2026-12-30 08:38); 2,995 stars as of 2027-01-02.
2. **[NeDO Blender](https://github.com/Ni-zav/nedo-blender)** — by GitHub user [Ni-zav](https://github.com/Ni-zav). Its README says it is an independent, unofficial integration. Cloth and soft-body simulation, live playback, and baking to point caches or shape keys. **GPL-3.0-or-later**, with upstream Apache-2.0 components. Blender 4.2 or later on macOS, Windows, or Linux; runs on CPU without PyTorch or CUDA, with optional Metal on Apple Silicon and CUDA. Installed from a release ZIP through Blender's Install from Disk. Created 2026-12-07 14:51 UTC (Taipei 2026-12-07 22:51); last commit 3b1fcb2 on 2026-12-30 17:37 UTC (Taipei 2026-12-31 01:37); 375 stars as of 2027-01-02.
3. **[NeDO Character Physics](https://github.com/sanjiayi314/nedo-character-physics)** — by GitHub user [sanjiayi314](https://github.com/sanjiayi314). A Blender add-on (v0.9.1) for two-way coupling between a rigged character's soft body and its clothing, with collision proxies, garment binding, preflight checks, and Alembic/USD export; its UI actions are also exposed through a Python API for agents. **Apache-2.0**. Blender 4.2 LTS to 5.x; Python 3.11+. The README says the full coupled NeDO solve needs NVIDIA CUDA with the upstream NeDO code and weights, or Google Colab; a lighter live preview uses WebGPU. Created 2026-12-10 08:55 UTC (Taipei 2026-12-10 16:55); last commit b6f6a50 on 2027-01-02 09:31 UTC (Taipei 2027-01-02 17:31); 56 stars as of 2027-01-02.
4. **[Newton Blender](https://github.com/LUKE-hyungjin/newton-blender)** — by GitHub user [LUKE-hyungjin](https://github.com/LUKE-hyungjin). The README says it is an unofficial community project. Blender add-on simulating cloth with NeDO or the Newton physics engine, with live preview and baking; its README says rigid and soft bodies are planned. The Blender add-on is **GPL-3.0-or-later**; everything else is **Apache-2.0**. Apple Silicon Mac (macOS 14+, uv, Blender 4.2+), or Windows with an NVIDIA GPU (native or WSL2). Created 2026-12-07 06:01 UTC (Taipei 2026-12-07 14:01); last commit c31cf4d on 2026-12-10 04:32 UTC (Taipei 2026-12-10 12:32); 26 stars as of 2027-01-02.

Jack describes a proposed six-module workflow: analyze the reference image, generate flat patterns and a 3D garment, fit it to a character, create PBR materials, solve cloth physics with NeDO, and bake to Alembic or USD for Unreal Engine 5. This breakdown and the following prompt are Jack's; the prompt is reproduced verbatim below.

<details>
<summary>Prompt</summary>

```
你是一名精通 Blender、Unreal Engine、服装建模和布料物理模拟的资深3D技术美术工程师。

基于上述开源项目，构建一套从服装参考图到3D服装动画的自动化工作流。

要求：

① 分析参考图片，提取服装轮廓、裁片结构、缝合关系和面料特征。

② 使用 Blender Python API 生成可编辑的服装网格，完成缝合、拓扑优化和UV展开。

③ 将服装适配到具有骨骼动画的3D人物，设置碰撞代理和服装固定点。

④ 根据面料类型配置拉伸刚度、弯曲刚度、摩擦力、密度和阻尼。

⑤ 集成 NeDO 进行逐帧物理求解，重点检查人体穿模、多层布料碰撞和极端动作下的稳定性。

⑥ 生成符合参考图的PBR材质，保留布料纹理、褶皱和光泽。

⑦ 先进行低分辨率、短时间模拟，确认效果后再进行高精度求解。

⑧ 输出可编辑的 Blender 工程、服装模型、材质贴图和 Alembic 动画缓存，并验证 UE5 导入效果。

⑨ 优先复用现有开源实现，不要从零编写物理求解器。每个阶段必须实际运行、截图验收，禁止用预制动画伪造物理模拟结果。

最终制作一段10秒、60 FPS的3D人物服装展示动画。

```

</details>

Replies: @taowang06 pointed out that all four projects seem to cover only the physics step and asked how the flat patterns and seams would be generated. @bashengshi and @ssssmwa8 likewise said deriving patterns and seams from a design image is likely the harder step. @pixyz2026 and @yangyuanpeng2 asked whether it runs on an ordinary computer.
Related entries by other makers: [blender-skills](#blender-skills) and [blender-skills (arjun988)](#blender-skills-arjun988), agent skills for modeling in Blender; [react-three-rapier](#react-three-rapier), another 3D physics tool, for the web; and [TRELLIS.3](#trellis3), which generates 3D geometry from images. Not tested.

### [blender-skills (arjun988)](https://github.com/arjun988/blender-skills)
`status: watching` · `tags: agent-skill, blender, 3d, modeling, mcp, cursor, claude-code, codex` · added 2026-11

A pack of 95 Blender skills for AI agents by arjun shukla ([arjun988](https://github.com/arjun988)), a different project from EL4CTEO's same-named [blender-skills](#blender-skills). Per the repo, the skills fall into 12 categories covering orchestration, modeling, sculpting, retopology, UVs, materials, textures, lighting, rigging, animation, rendering, and export to FBX/glTF and Unity, Unreal, and Godot, plus art styles and game genres. The `blender-director` skill routes each request to specialist skills. Project site: <https://blender-skills.vercel.app/>.
**Why I care:** A larger, similarly purposed alternative to EL4CTEO's Blender skills, useful to compare when choosing how to have an agent model, texture, rig, and export assets.
**Notes:** Shared by [搬砖灿 (@ggboy16888) on X](https://x.com/ggboy16888/status/2139070533052612972) (posted 2027-01-01 18:45 UTC, which is 2027-01-02 02:45 Asia/Taipei), who is not known to be connected to the repo maker. The post says the pack gives AI complete workflows instead of generic advice, and that one pack is more convenient than scattered plugins and may make the AI less likely to choose the wrong next step; these are the sharer's unverified claims. The same post also cautions that stars do not equal suitability. No images saved.
- **Skills and agents:** 95 `SKILL.md` files in `.claude/skills/`, mirrored in `.cursor/skills/`, matching `version.json`; the GitHub description still says 94. The repo lists Cursor, Claude Code, Kiro, Codex, Muse, and Antigravity, and says other Agent Skills clients can use it with Blender MCP.
- **Install and requirements:** from the project directory, `npx --yes github:arjun988/blender-skills -- --agent cursor` (Node 18+; `--agent` also accepts `claude`, `muse`, `antigravity`, `kiro`, `codex`, or `all`; `--pack lite` installs 19 core skills). Alternatively, copy `.claude/skills/` manually, or in Claude Code run `/plugin marketplace add arjun988/blender-skills` and `/plugin install blender-skills@blender-skills`. Needs Blender 3.0+, Python 3.10+ (3.11 recommended), uv, a supported agent, and the separate [BlenderMCP addon](https://github.com/ahujasid/mcp-for-blender) (now called MCP for Blender). Windows, macOS, and Linux are documented.
- **License and pricing:** MIT, copyright (c) 2026 blender-skills contributors; no paid plan for the pack is listed. The optional `meshy-3d` skill needs a Meshy API key and consumes paid Meshy API credits. BlenderMCP has its own license, GPL-3.0-or-later from 2.4.0 (earlier versions MIT).
- **Safety:** the repo's [SECURITY.md](https://github.com/arjun988/blender-skills/blob/main/SECURITY.md) says `execute_blender_code` runs arbitrary Python in the open Blender session without a sandbox, and advises saving the `.blend` file first.
- **Repo:** inspired by Jeffallan/claude-skills, per the README; not presented as an official Blender project. Created 2026-07-05 08:36 UTC (Taipei 2026-07-05 16:36); last commit 2026-12-29 17:01 UTC (Taipei 2026-12-30 01:01); latest release v2.2.0 (2026-12-27 15:13 UTC, Taipei 2026-12-27 23:13). 10,680 stars as of 2027-01-02; the post mentions both 10,000+ and 9,300+ stars.
- **Unverified:** the "GITHUB TRENDING #0 Repository Of The Day" badge in the post's image, and the review quotes on the project site.

Related entries by other makers: the EL4CTEO [blender-skills](#blender-skills) is a separate collection of 28 Blender agent skills; [TRELLIS.3](#trellis3) generates 3D meshes from images or text, a different starting point from modeling with Blender skills; and [slashfx](#slashfx) generates sword-slash effects for Unity and Godot, two of the game engines this pack exports to. Not tested.

### [TRELLIS.3](https://github.com/microsoft/TRELLIS.3)
`status: watching` · `tags: 3d, generative-model, image-to-3d, text-to-3d, agents, microsoft-research, python, research` · added 2026-11

A unified 3D generation model by Jianfeng Xiang, Sicheng Xu, Ruicheng Wang, Zelong Lv, Yue Dong, and Jiaolong Yang, from Microsoft Research, Tsinghua University, and USTC, per the [project page](https://microsoft.github.io/TRELLIS.3/). The project page describes it as a VAE-free 3D flow-matching model (a 3.88B-parameter sparse Transformer) that generates geometry directly as an explicit surface displacement field. The same model generates whole shapes, refines surfaces, edits local regions, creates separate parts, and extends scenes, so creators and agents can compose these operations. Paper: [A Unified 3D Generation Model for the Agent Era](https://arxiv.org/abs/2612.49085), arXiv:2612.49085, submitted 2026-12-30 18:43 UTC (Taipei 2026-12-31 02:43).
**Why I care:** An agent could generate a mesh, inspect it, and change only the faulty region while keeping the rest, instead of regenerating the whole object.
**Notes:** Source: project link shared directly by me; there is no Threads or X post. No images saved.
- **Availability:** per the README, the repo currently provides shape-generation inference code only; the teaser's other workflows come from the technical report. Training code is not released. The README says the release of pretrained model weights "is subject to approval", and `configs/shape.json` describes only the architecture. As of 2027-01-02 I found no official TRELLIS.3 model or Space on Hugging Face, so the weights license is unverified.
- **Inputs and outputs:** the README says it accepts up to 8 reference images of the same object (photos, clay renders, close-ups, or different angles) plus an optional text prompt, or text only; the local demo code in `app.py` allows up to 16 images. Resolutions go up to 2048³. The local demo writes `mesh.ply`, MP4s, stills, and `sample_metadata.json`. The paper lists untextured geometry as a limitation.
- **Compared with earlier versions:** per its [README](https://github.com/microsoft/TRELLIS), the original TRELLIS generates radiance fields, 3D Gaussians, and meshes from text or images using a structured latent representation. [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) generates image-to-3D assets with full PBR materials up to 1536³, using O-Voxel and a sparse 3D VAE. The TRELLIS.3 paper says both earlier versions train separate networks for coarse occupancy and fine latent geometry, whereas one TRELLIS.3 checkpoint covers multiple tasks and scales without re-encoding between edits; its quality claims are the authors' own.
- **Hardware:** the README requires Linux, Python 3.12, a BF16-capable NVIDIA GPU, CUDA-enabled PyTorch, a C++ compiler, and Mesa EGL for CPU rendering. It gives no minimum GPU memory; unverified. The paper says training used 16 NVIDIA B200 GPUs, which is not an inference requirement.
- **Demo and pricing:** the project page's Demo button is disabled ("Not available"). The repo includes a local Gradio demo (`python app.py --checkpoint ...`) that needs a checkpoint. No pricing is listed; the project page calls TRELLIS.3 a research project.
- **License:** code is MIT, copyright (c) Microsoft Corporation, confirmed in `LICENSE`. Per the README, auxiliary models are separate: Qwen3-VL-2B-Instruct ([Apache-2.0](https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct)), gated [DINOv3](https://huggingface.co/facebook/dinov3-vitl16-pretrain-lvd1689m) (DINOv3 license), and gated [RMBG-2.0](https://huggingface.co/briaai/RMBG-2.0), whose Bria open weights the README says are for non-commercial use. The project page says its own materials are for academic and research purposes, not commercial exploitation.
- **Repo:** created 2026-11-24 07:06 UTC (Taipei 2026-11-24 15:06); last commit 273c0ef on 2026-12-31 06:58 UTC (Taipei 2026-12-31 14:58); 784 stars as of 2027-01-02.

Related 3D tools by other makers: [img2threejs](#img2threejs), an agent skill that rebuilds an object from one image as editable Three.js code rather than a generated mesh, and [blender-skills](#blender-skills), agent skills for modeling and texturing in Blender. Not tested.

### [slashfx](https://github.com/KanghyuckMoon/slashfx)
`status: watching` · `tags: game-dev, vfx, procedural, sprite-sheet, godot, unity, rust, cli` · added 2026-11

A procedural sword-slash effect generator by Kang_Hyuck Moon (GitHub [KanghyuckMoon](https://github.com/KanghyuckMoon)). Per the README, it draws effects in code from a blade path and element settings, without textures or a Blender scene, and exports transparent sprite sheets (flipbooks) for Unity, Godot, or anything else that can play a flipbook. It is a small CPU software renderer written in Rust, available as a command-line tool and as a [browser playground](https://moonswork.stream/slash-lab/#en); the repo also includes playback scripts and shaders for Godot 4 and Unity.
**Why I care:** It turns a blade trajectory into a ready-to-import game effect together with hit timing, so the effect can be aligned with the attack without drawing each frame.
**Notes:** Found via [極端工程師-Sun (@bing_sunzhi) on Threads](https://www.threads.com/@bing_sunzhi/post/DhpHhZaO5kJ) (posted 2027-01-01 06:05 UTC, which is 2027-01-01 14:05 Asia/Taipei). That post's [continuation](https://www.threads.com/@bing_sunzhi/post/DhpHkoWFQNw) credits the original source to @dextune; [DEXTUNE's post on X](https://x.com/dextune/status/2136401575505772601) (2026-12-25 10:00 UTC, which is 2026-12-25 18:00 Asia/Taipei) describes slashfx and links the repo. DEXTUNE is treated here as another sharer, since the repo and license name KanghyuckMoon as the maker. The Threads post is video only; no images saved.
- **Paths and elements:** five built-in paths, `sweep`, `spin`, `rising`, `falling`, and `overhead`, confirming the five mentioned in the Threads post and its replies. A path is a TOML list of 3D blade positions, so it can come from the user's own sword animation. Seven built-in elements: `fire`, `water`, `lightning`, `crystal`, `light`, `poison`, and `shadow`; custom elements set traits such as glow, fluidity, and turbulence.
- **Export:** `slashfx flipbook` writes `flipbook.png` and `flipbook.json` (grid, frames per second, size in metres, player position, and when the blade hits). The playground saves the flipbook as a zip and, per the README, does all drawing on the user's machine. Another command, `render`, writes preview sheets and optional frames. The README notes that a flipbook shows the effect from one direction and does not light the scene.
- **Install and license:** the playground needs no install. The CLI needs Rust 1.87 or newer (`cargo install --path .` from a clone). MIT, © 2026 KanghyuckMoon; the README says the tool and what you make with it can be used in anything, including commercial games. No paid tier is listed.
- **Repo:** created 2026-12-24 05:59 UTC (Taipei 2026-12-24 13:59); last commit 9fc671f on 2026-12-24 07:56 UTC (Taipei 2026-12-24 15:56); 170 stars as of 2027-01-02.
- **Replies:** the Threads author suggested to @kyum226, who was struggling with slash effects, that they start with a built-in path. @ultralab.tw agreed that exporting hit timing saves manual alignment.

Same Threads sharer as [img2threejs](#img2threejs). Related game sprite-sheet tool by a different maker: [nb3-pixel-character-craft](image-generation.md#nb3-pixel-character-craft), which generates pixel-art character sprites with AI for Godot and Unity, among other engines. Not tested.

### [blender-skills](https://github.com/EL4CTEO/blender-skills)
`status: watching` · `tags: agent-skill, blender, 3d, modeling, rendering, claude-code` · added 2026-11

A collection of Blender agent skills by EL4CTEO. The README describes "28 tested Blender skills for AI coding agents" covering the 3D pipeline — modeling, UVs, texturing, baking, rigging, animation, clothing, hair, environments, toon, optimization, export, rendering, video, weather, simulation, and QA — and says every script is tested in a real Blender. It lists Claude Code, Codex, OpenCode, Gemini CLI, Copilot, and Cursor. A Blender MCP server is optional: with one, agents work in an open Blender; without, they run Blender in the background. Requires Blender 5.2 LTS or newer (verified on 5.3, per the README).
**Why I care:** A way to describe a scene or asset in plain language and have an agent drive Blender through modeling, materials, lighting, and render/export, instead of writing bpy by hand for each step. Related to the same author's [fast-anything](backend.md#fast-anything).
**Notes:** Shared by [摆烂程序媛 (@wanerfu)](https://x.com/wanerfu/status/2126893921070694721) (no stills or video), who is not the repo owner. The post says the official Blender team split modeling, materials, lighting, and rendering into 28 skills, and that after install, Claude Code or Codex can call Blender scripts from a plain-language description to build a model, set materials, light the scene, and render it. The GitHub repo is EL4CTEO/blender-skills; neither the README nor the LICENSE describes it as an official Blender Foundation project. EL4CTEO's GitHub profile bio says they open-source MCP servers and AI agent skills for Roblox and Blender. The README confirms 28 skills (including `blender-hardsurface-modeling`, `blender-pbr-materials`, `blender-lighting-lookdev`, and `blender-rendering`) and names additional hosts beyond the post (OpenCode, Gemini CLI, Copilot, Cursor). Claude Code install from the README: `/plugin marketplace add EL4CTEO/blender-skills` then `/plugin install blender-agent-skills@blender-agent-skills`. Otherwise: clone the repo and run `install/install.sh` (or `install.ps1` on Windows). Comparison: <https://el4cteo.github.io/blender-skills/comparison/>. About 3,218 GitHub stars as of 2026-11-30 (Asia/Taipei). MIT (Copyright 2026 EL4CTEO), confirmed in the repo `LICENSE`. A different project with the same name is [blender-skills (arjun988)](#blender-skills-arjun988), a pack of 95 Blender agent skills by arjun shukla. Not tested.

### [Anatomy](https://github.com/wheresryan22/anatomy)
`status: watching` · `tags: agent-skill, svg, isometric, webgl, interactive, claude-code` · added 2026-11

An agent skill by Ryan (wheresryan22) that explains a technical idea by inventing a working object and drawing it as a crafted, interactive isometric figure in SVG, with optional WebGL shaders and a beta 3D mode. The README says figures can ship as a standalone HTML page, a lone SVG, or React/Next.js components, and respond to the pointer and the keyboard.
**Why I care:** A way to turn "this is hard to explain in prose" into a live figure whose moving parts *are* the concept — useful for technical posts and teaching, which is the use the X post calls out.
**Notes:** Found via [GitHub AI Projects Community 🇯🇵 (@trendtech33566)](https://x.com/trendtech33566/status/2123718149556285612), an unofficial account that introduces overseas AI GitHub repos in Japanese. That post links to this repo, says Anatomy has about 28,000 stars, makes precise interactive SVGs, and works with Claude Code, Codex, and others. About 28.4k GitHub stars as of 2026-11-21 (Asia/Taipei). Install: `npx skills add wheresryan22/anatomy -g` (the CLI asks which agents to set up). In Claude Code: `/anatomy explain how a token bucket rate limiter works, interactive`. In Codex the command is `$anatomy`. The README lists Claude Code, Antigravity, OpenCode, Codex, and MiniMax Code; it needs Node.js 20.10+ (built-in modules only — the README says there is nothing to `npm install` and no API keys) and Chrome or Chromium for the skill's checks. Docs: <https://skills.wheresryan.sh/anatomy>. MIT, © 2026 Ryan. The README marks the 3D mode as beta. Not tested.

### [Three.js](https://github.com/mrdoob/three.js)
`status: watching` · `tags: 3d, webgl, javascript, rendering, scenes` · added 2026-11

JavaScript 3D library. The de facto standard for browser-based 3D.
**Why I care:** If you're doing 3D on the web, you're probably using Three.js or something built on it.
**Notes:** MIT. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [Threlte](https://github.com/threlte/threlte)
`status: watching` · `tags: 3d, svelte, threejs, declarative, components` · added 2026-11

3D framework for Svelte. Declarative Three.js components with Svelte reactivity.
**Why I care:** If your stack is Svelte, this is the way to add 3D without leaving the component model.
**Notes:** MIT. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [react-three-rapier](https://github.com/pmndrs/react-three-rapier)
`status: watching` · `tags: physics, react, threejs, rapier, simulation` · added 2026-11

Rapier physics in React. Declarative physics components for react-three-fiber.
**Why I care:** Physics without leaving React's component model. Good for games, simulations, or interactive 3D.
**Notes:** MIT. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [Mitsuba 3](https://github.com/mitsuba-renderer/mitsuba3)
`status: watching` · `tags: renderer, research, differentiable, python, inverse-rendering` · added 2026-11

Retargetable forward and inverse renderer. Research-grade, supports differentiable rendering for optimization.
**Why I care:** When you need physically accurate rendering or inverse rendering for research/ML.
**Notes:** BSD-3-Clause. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [three-bvh-csg](https://github.com/gkjohnson/three-bvh-csg)
`status: watching` · `tags: csg, boolean, three.js, modeling, geometry` · added 2026-11

Fast CSG (Constructive Solid Geometry) for Three.js. Boolean operations on meshes: union, subtract, intersect.
**Why I care:** Procedural modeling with boolean ops without leaving the browser.
**Notes:** MIT. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [OpenColorIO](https://github.com/AcademySoftwareFoundation/OpenColorIO)
`status: watching` · `tags: color-management, vfx, grading, pipeline, aswf` · added 2026-11

Color management framework for visual effects and animation. Industry standard from the Academy Software Foundation.
**Why I care:** Consistent color across applications in a VFX/animation pipeline.
**Notes:** BSD-3-Clause. From [@e1genqq's library list](https://x.com/e1genqq/status/2119162629910331460). Not tested.

### [boba-bar](https://github.com/iamtechartist/boba-bar)
`status: watching` · `tags: threejs, interactive, webgl, 3d-builder, demo` · added 2026-11

A browser-based interactive 3D bubble-tea builder by Zhen Zhu (@zhenzhu600). Customize cup, ice, toppings, and flavors in a playful Three.js scene.
**Why I care:** A polished example of a small interactive 3D configurator that runs entirely in the browser. Good reference for product builders, drink customizers, or any "build your own" UI in WebGL.
**Notes:** [Live demo](https://iamtechartist.github.io/boba-bar/). The author says it was made with "Opus 5.5 and Three.js" (unverified model claim). MIT license, © 2026 Techartist. Found via [Threads post](https://www.threads.com/@zhenzhu600/post/Dfa3Z1rBunr). No thumbnail saved (source is video only).

### [img2threejs](https://github.com/img2threejs/img2threejs)
`status: watching` · `tags: agent-skill, threejs, image-to-3d, procedural, webgl, typescript, claude-code` · added 2026-11

An agent skill that rebuilds the object in one reference image as a code-only Three.js model. Instead of a downloaded mesh, you get a TypeScript `THREE.Group` factory made from primitives, procedural shaders, and generated geometry, with pivots, sockets, and colliders so it's ready to animate.
**Why I care:** It turns image-to-3D from "upload and get a blob" into readable code an agent can keep editing, which suits Web 3D, interactive demos, and product showcases. The agent builds in stages (blockout, structure, form, material, surface, lighting, and so on) and checks each pass with vision review, while Python scripts handle validation to save tokens.
**Notes:** Needs Node 18+, Git, and Python 3.10+. Install with `npx --yes img2threejs@latest install`, check with `npx --yes img2threejs@latest doctor`, then restart the agent. Works with Claude Code, Codex, OpenCode, and Hermes. Live demos with source: <https://img2threejs.io>. Found via [@bing_sunzhi on Threads](https://www.threads.com/@bing_sunzhi/post/DbKxTpWAVgv). Apache-2.0, ~20k stars.
