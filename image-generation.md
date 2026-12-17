# Image generation

Image models, prompts, skills, and tools you can generate with. Designs with no reusable prompt go in [Design references](design-references.md).

[← Back to index](README.md)

<!-- Add entries below using the format in _template.md. Newest first. -->

### [nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)
`status: watching` · `tags: agent-skill, pixel-art, sprite-sheet, game-assets, nano-banana, animation, claude-code, codex, cursor` · added 2026-11

An open-source agent skill by Cayden (GitHub [cayden970207](https://github.com/cayden970207), X [@Cayden970207](https://x.com/Cayden970207)) for making true-pixel 2D game character sprite sheets with Nano Banana 3. Per the repo (V2, `v2.0.0`), the workflow is: pick one of the bundled Style Starters (or bring your own character reference), restyle it into your character in Nano Banana 3, stamp it onto CC0 2-Bone IK greyscale mannequins, then extract the frames and auto-assemble a sprite sheet. The repo lists 12 Style Starters (4 body archetypes × 3 styles, plus 2 bonus ones), 5 body archetypes (32×32 to 128×128), 3 camera perspectives (`side2` 2D side-scroller, `topdown4` 4-direction top-down, `iso8` 8-direction isometric), idle/walk/run cycles (plus jump for `side2`), 14 everyday NPC action skeletons, and import parameters for Godot 4, Unity, Phaser 3, and RPG Maker.
**Why I care:** It packages the hard part of AI pixel characters — keeping proportions, gait, and pixel grid consistent across directions and animation frames — as reusable mannequin templates plus extraction scripts, instead of a single prompt. It could also be useful for pixel-art interactive websites, as the Threads post suggests.
**Notes:** Found via [Elio Lee (@eliolee0925) on Threads](https://www.threads.com/@eliolee0925/post/Dg9mkxLGLUR), whose [continuation](https://www.threads.com/@eliolee0925/post/Dg9mlMjGJv0) links the original author's [X post](https://x.com/Cayden970207/status/2131992017899303320) (an X Article, posted 2026-12-13). The Threads post describes the pipeline as combining action skeletons ("動作骨架"), pixel correction, automatic background removal, and cropping into sprite sheets; the repo's extractor describes virtual-grid extraction, magenta-hole keying, outline despill, and head-jitter stabilization. License is dual: art assets (`starters/`, `mannequins/`, `samples/`) are CC0 1.0, and code, viewer, and docs (`tools/`, `viewer/`, `*.md`) are MIT, © 2026 nb3-pixel-character-craft contributors; GitHub reports the license as "Other". Install by `git clone` into `./.agents/skills/nb3-pixel-character-craft` (project-local, for Antigravity, Claude Code, Cursor, and Codex) or `~/.gemini/config/skills/` (Antigravity global). Python tools run with `uv run --with pillow --with numpy`. Two generation modes: Mode A, where the agent calls Nano Banana 3 itself through a built-in image tool or API, and Mode B, a "Zero-API Web Relay" where the user generates in the Gemini, Flow, or AI Studio web UI and drops the images into `raw/`. The repo doesn't name an API key variable. Google lists Nano Banana 3 (`gemini-nano-banana-3`) as paid tier only on the Gemini API, at $0.0336 per 1K image and $0.0504 per 2K image (standard), plus input and thinking tokens; whether the web apps in Mode B cost anything depends on the user's Google plan (not checked). The repo's call budget (V2): 1 NB3 call for a full `side2` cycle, 3 for `topdown4`, 5 for `iso8`, plus 1 `ref1` design call. The X Article predates V2 and gives older counts. The author notes that extreme designs can still produce occasional unstable frames that need manual fixes or re-rolls. Repo created 2026-12-13; last commit 3a37fe5 on 2026-12-14 17:38 UTC (Taipei 2026-12-15 01:38), 804 stars as of 2026-12-16. The Threads post and continuation contain only link cards, so no images are saved. Not tested.

### [Rikyū](https://rikyu.ai/)
`status: watching` · `tags: logo, geometric, ai-design, mcp, vector` · added 2026-11

An AI design tool by Kaisei Suzuki (@kaiseisuzuk) that builds logos and other brand work from a text description. The site titles itself "Rikyū: The AI design tool that takes design off your plate" and says it covers logos, ads, print, websites, apps, 3D, and video. Shared by Anthony Chen (@z.c_0810), founder of motiarc.ai, who writes that unlike typical AI image generation it "直接用「幾何圖形去構造 Logo」" — constructing a mark from circles, lines, and geometry from a short description.
**Why I care:** The construction-sheet stills (grids, circles, and a finished mark) look closer to a design-tool workflow than a flat image dump, which is the distinction Chen is pointing at.
**Notes:** From [Chen's Threads post](https://www.threads.com/@z.c_0810/post/Db7KrUkE6vw) (Threads date 2026-08-11; post datetime 2026-08-12T03:10Z, which is 2026-08-12 11:10 Asia/Taipei). The post links https://rikyu.ai/design/logos, which returned 404 when checked on 2026-12-05 (Asia/Taipei); the live site is [rikyu.ai](https://rikyu.ai/). Chen is the sharer: the [Terms of Service](https://rikyu.ai/terms) (effective 2026-07-20) name Kaisei Suzuki as the provider, the footer is "© 2026 Rikyū," and the site's X link is [@kaiseisuzuk](https://x.com/kaiseisuzuk). Nothing on the Rikyū pages checked names Chen or motiarc.ai. motiarc.ai itself could not be loaded (TLS error). In a pinned continuation Chen writes "可以接MCP，不消耗額度喔." The site does confirm MCP: the homepage says "Design from your AI, over MCP. Works with Claude, Codex and Cursor," and `https://rikyu.ai/mcp` responds as a JSON-RPC MCP endpoint (POST). MCP integration is listed as included on Pro and Max and not included on Free. The site and terms do not say that MCP use skips credit consumption; that claim is Chen's. Pricing on the homepage (USD, checked 2026-12-05, Asia/Taipei): Free $0/month with 1,000 credits at sign-up (no commercial use, no MCP); Pro $20/month with 16,000 credits (commercial use and MCP included); Max $50/month with 48,000 credits (same); top-ups $1 per 600 credits, valid 180 days, usable with any plan. Terms Article 7 restricts the Free plan to noncommercial use and allows commercial use on "Basic, Pro, and Max" — a Basic plan is not listed on the current pricing table. Article 10: sign-up credits do not expire; monthly paid credits do not roll over. No open-source license; the terms are a commercial service agreement under Japanese law. Privacy-policy contact: [hello@rikyu.ai](mailto:hello@rikyu.ai). First 5 of 6 stills shown (the post also has a video and a sixth still of the 表情筋 logo, not saved). Not tested.

<p>
  <img src="assets/image-generation/zc0810-rikyu-1.webp" width="155" alt="Construction sheet with a Rikyū mark: overlapping compass circles and radiating lines on a grid form a circular winged-horse crest, with a small finished pegasus logo and a Japanese CONCEPT note at the bottom">
  <img src="assets/image-generation/zc0810-rikyu-2.webp" width="155" alt="Finished dark-olive pegasus logo in a broken circle on a cream ground, one wing spread and a foreleg raised">
  <img src="assets/image-generation/zc0810-rikyu-3.webp" width="155" alt="Construction sheet with a Rikyū mark: a grid of circles and lines forms a roaring lion on a rock, with a small finished logo and an English CONCEPT note at the bottom">
  <img src="assets/image-generation/zc0810-rikyu-4.webp" width="155" alt="Finished dark-olive lion logo on a cream ground, standing on a low block with its head turned back in a roar">
  <img src="assets/image-generation/zc0810-rikyu-5.webp" width="155" alt="Construction sheet with a Rikyū mark: dense geometric lines form a vertical three-character seal, with a small 表情筋 wordmark and a Japanese CONCEPT note at the bottom">
</p>

<sub>First 5 of 6 stills from [@z.c_0810's post](https://www.threads.com/@z.c_0810/post/Db7KrUkE6vw).</sub>

### [ChatGPT photo-enhancement prompts (讓照片更好看)](https://www.threads.com/@bibi._.0614/post/DgM9j4PmB7j)
`status: watching` · `tags: prompt, photo-enhancement, color-grade, chatgpt` · added 2026-11

Photo-enhancement prompts by 陳熏凝 | 平面設計 (@bibi._.0614), whose bio is 設計 × AI × 教學. The post text is "分享五個可以讓照片更好看的ChatGPT提示詞". The author names ChatGPT as the tool. Only two of the five prompts appear in the author's thread, recorded verbatim below: [Prompt 01](https://www.threads.com/@bibi._.0614/post/DgM9jxWmNm8) asks for a realistic high-end DSLR look with a cinematic Lightroom-style grade, and to change nothing in the scene; [Prompt 03](https://www.threads.com/@bibi._.0614/post/DgM9r5QmPUN) asks for a natural grade at "iPhone 18 Pro Smart HDR" level that still looks like a real photo. The stills are side-by-side before/after comparisons of the same photographs.
**Why I care:** Practical grading recipes that keep the original subject, framing, and camera angle — one pushed toward a contrasty cinematic DSLR look, the other toward a cleaner natural-phone grade.
**Notes:** The post announces five ChatGPT prompts; only Prompt 01 and Prompt 03 are in the author's thread. In a [reply](https://www.threads.com/@bibi._.0614/post/DgNa5XcmK-q), the author says the per-photo prompts are in a quoted post by @pb_design_lab (URL not captured); the other three prompts were not in this thread and are not recorded here. The "ChatGPT", "Lightroom 風格", and "iPhone 18 Pro Smart HDR" wording is recorded as stated by the author / in the prompt text, not independently verified. The original post is not labeled AI content. No sref, license, or external URL is stated. Needs an uploaded photo. First 5 of 12 source images shown; they are the author's before/after comparisons. Not tested.

<details>
<summary>Prompt 01</summary>

```
請將這張照片轉換成令人驚豔、超寫實的高階專業單眼相機（DSLR）照片，搭配高級的電影感調色。請套用濃郁鮮明的色彩、深沉自然的對比、極度銳利清晰的細節、強化的質感紋理、平衡的 HDR 光線、鮮豔的天空、翠綠飽滿的綠色、溫暖的亮部與乾淨的暗部。打造高級的 Lightroom 風格成品，具備出色的清晰度、動態範圍與自然的景深層次。讓畫面具有強烈的視覺衝擊、色彩繽紛，看起來像專業拍攝，但不顯得人工或過度修圖。保留原本的主體、人物特徵、物件、構圖與相機角度。不要新增或移除任何東西。
```

</details>

<details>
<summary>Prompt 03</summary>

```
請套用濃郁自然的調色，呈現深邃的綠色、溫暖的黃金時刻亮部、乾淨的藍天、準確的膚色，以及柔和的中性陰影，沒有橘色或黃色偏色。請將動態範圍、局部對比、質感與細節提升到 iPhone 18 Pro Smart HDR 的效果，同時保持完全照片級寫實。請照這張圖原本的樣子交付，而不是 AI 生成的藝術作品。
```

</details>

<p>
  <img src="assets/image-generation/bibi-photo-enhancement-1.webp" width="155" alt="Side-by-side before and after of a cyclist on a small cream bike under an overpass on a green bike lane; the after has richer green, warmer light, and a stronger shadow">
  <img src="assets/image-generation/bibi-photo-enhancement-2.webp" width="155" alt="Side-by-side before and after of a porter carrying a load down stairs marked CẦU THANG SỐ 13; the after is a warmer golden grade">
  <img src="assets/image-generation/bibi-photo-enhancement-3.webp" width="155" alt="Side-by-side before and after of concrete highway piers under an overpass labeled AP8; the after has deeper teal structure and a clearer blue sky">
  <img src="assets/image-generation/bibi-photo-enhancement-4.webp" width="155" alt="Side-by-side before and after of a motorcyclist riding beside the sea at sunset; the after has a richer orange sky and sharper contrast">
  <img src="assets/image-generation/bibi-photo-enhancement-5.webp" width="155" alt="Side-by-side before and after of two cyclists crossing a city street; the after is a warmer golden-hour grade with deeper shadows">
</p>

<sub>First 5 of 12 images from [@bibi._.0614's post](https://www.threads.com/@bibi._.0614/post/DgM9j4PmB7j); these are the author's before/after comparisons.</sub>

### [Silent geometries prompt](https://www.threads.com/@p2nda/post/DgNF6_ElUyv)
`status: watching` · `tags: prompt, illustration, modernist, geometry, figure, animal` · added 2026-11

A template prompt by Edson Pires (@p2nda), a photographer, art director, and motion designer. The post text is "Silent geometries. Prompt in comment 📄. Made with GPT image 2.6". Slot in `[HUMAN]`, `[ANIMAL]`, `[SETTING]`, `[OUTFIT]`, `[SCENERY]`, and `[COLORS]`. The stills are modernist figurative illustrations of a person with an animal, built from elongated silhouettes, overlapping geometric planes, arches, and circular forms on a warm ivory ground, with a small "prompt by @p2nda" signature in each image.
**Why I care:** A tighter, more architectural cousin of the same author's earlier human-and-animal template — this one uses solid black shapes, ivory space, and one chromatic accent instead of translucent ink washes. Related to [Ethereal human-animal composition prompt](#ethereal-human-animal-composition-prompt).
**Notes:** Threads labels the post and the continuation as AI content. The author states it was "Made with GPT image 2.6" (unverified model wording). No sref, license, or external URL is stated. The full prompt is in a continuation comment, recorded verbatim below. The prompt specifies a 4:5 aspect ratio and asks for a tiny "prompt by @p2nda" signature in the scene. First 5 of 8 source images shown. Not tested.

<details>
<summary>Full prompt</summary>

```
Sophisticated modernist figurative illustration featuring [HUMAN] accompanied by one [ANIMAL] in [SETTING].

Single vertical composition built from elegant elongated silhouettes, overlapping geometric planes, asymmetrical arches, circular forms, and flowing ribbon-like shapes.

The human is rendered through highly simplified yet recognizable facial geometry, delicate almond-shaped eyes, precise minimal features, sculptural hair contours, and refined proportions. Clothing: [OUTFIT], interpreted as broad flat color planes with graceful linear details.

The animal shares exactly the same visual language: elegant stylized anatomy, recognizable species-specific silhouette, expressive minimal eyes, selective fine-line detailing, and carefully balanced proportions.

Environment: [SCENERY], reduced to precise architectural silhouettes, ornamental linework, delicate botanical drawing, and layered abstract geometry.

Strict harmonious palette: [COLORS]. Dominant warm ivory space, substantial solid-black shapes, restrained muted intermediate tones, and one carefully positioned chromatic accent.

Ultra-fine black ink contours, hairline architectural guides, subtle translucent overlapping shapes, occasional delicate metallic-beige lines, matte pigment surfaces, and understated fine-paper texture.

Exceptional negative-space control, rhythmic shape relationships, refined asymmetrical balance, sophisticated modernist editorial illustration, and quiet poetic atmosphere.

Tiny signature “prompt by @p2nda” integrated into scene. 4:5
```

</details>

<p>
  <img src="assets/image-generation/p2nda-silent-geometries-1.webp" width="155" alt="White-haired woman in a black-and-ivory robe beside a pink blobfish in a sailor cap, with teal geometric water, arches, and a small sailboat">
  <img src="assets/image-generation/p2nda-silent-geometries-2.webp" width="155" alt="Elderly white-haired man in a grey coat and rust-red scarf by a lake, with a large-eyed brown-striped bird on the railing, a white house, and a sailboat under a pale moon">
  <img src="assets/image-generation/p2nda-silent-geometries-3.webp" width="155" alt="Red-haired woman in a long black coat and rust scarf standing in an arched modernist plaza with a spotted hyena and a coral sun">
  <img src="assets/image-generation/p2nda-silent-geometries-4.webp" width="155" alt="Long silver-haired man in glasses and a black coat with a red panel, a honey badger on a ledge, and a pale geometric arch">
  <img src="assets/image-generation/p2nda-silent-geometries-5.webp" width="155" alt="Purple-bobbed woman in a black robe with a sugar glider on her arm, a steaming teacup, and overlapping lavender circles">
</p>

<sub>First 5 of 8 images from [@p2nda's post](https://www.threads.com/@p2nda/post/DgNF6_ElUyv).</sub>

### [Spiral staircase vector storybook prompt](https://www.threads.com/@stanislava_ai_mode/post/Df6asDPDCEV)
`status: watching` · `tags: prompt, illustration, vector, architecture, staircase, storybook` · added 2026-11

An image-generation prompt by Stanislava (@stanislava_ai_mode). The post text is the prompt itself, recorded verbatim below: a vector illustration of a lone robed figure climbing a spiral stone staircase inside a tower, with flat warm torchlight against cool stone greys, geometric simplified architecture, bold clean shapes, and a minimalist storybook illustration style. The stills show the same climber from different angles — a red robe on a swirling stair, a top-down spiral, a silhouette against an orange arch, and a figure under a circular skylight with red walls.
**Why I care:** A compact storybook recipe — one robed climber, one spiral stair, and a tight warm-torch / cool-stone palette that holds up across viewpoints.
**Notes:** Threads labels the post as AI content and tags it "AI Art". The prompt is the post text, recorded verbatim. No model, tool, sref, license, or external URL is stated. No author continuations. All 4 source images shown. Not tested.

<details>
<summary>Full prompt</summary>

```
Vector illustration of a lone robed figure climbing a spiral stone staircase inside a tower, flat warm torchlight tones against cool stone greys, geometric simplified architecture, bold clean shapes, minimalist storybook illustration style.
```

</details>

<p>
  <img src="assets/image-generation/stanislava-spiral-staircase-1.webp" width="155" alt="Vector storybook illustration of a red-robed figure holding a torch on a swirling stone staircase, with warm orange light against cool grey architecture">
  <img src="assets/image-generation/stanislava-spiral-staircase-2.webp" width="155" alt="Top-down vector illustration of a red-cloaked figure walking a spiral stone stair inside a tower, lit by two wall torches">
  <img src="assets/image-generation/stanislava-spiral-staircase-3.webp" width="155" alt="Silhouette of a robed figure with a torch on a grey spiral stair, framed by a warm orange arched opening in dark geometric stone">
  <img src="assets/image-generation/stanislava-spiral-staircase-4.webp" width="155" alt="Silhouette of a robed figure with a staff and torch on stairs, looking up at a circular skylight, with red-orange curved walls">
</p>

<sub>All 4 images from [@stanislava_ai_mode's post](https://www.threads.com/@stanislava_ai_mode/post/Df6asDPDCEV).</sub>

### [Photo-to-magazine poster prompt (一天一個提示詞 × 画外有光)](https://www.threads.com/@ellain_tech/post/Df55JHAmvNF)
`status: watching` · `tags: prompt, photo-to-poster, split, typography, editorial` · added 2026-11

A photo-to-poster prompt by ellain_tech (@ellain_tech). The post text is "一天一個提示詞 × 画外有光". The [continuation](https://www.threads.com/@ellain_tech/post/Df55J0cGoCp) gives the full prompt (Traditional Chinese, recorded verbatim below). It asks for a 3:4 vertical poster split evenly in half: the original photograph keeps its subject, pose, texture, and color on top (with only light tonal adjustment); the lower half restages the same subject so it breaks out of a narrow, low-saturation geometric color block on an ivory or very light-grey ground, with short English titles and a little fine typography in an art-magazine layout.
**Why I care:** A clean magazine-poster recipe that keeps the source photograph in the frame and lets the subject step through a simple geometric window, with short English titles and a lot of ivory space.
**Notes:** Needs an uploaded photo. No model, tool, sref, license, or external URL is stated. Threads labels the post as AI content. The examples are each a before-and-after poster (photo on top, designed poster below). Not tested.

<details>
<summary>Full prompt</summary>

```
請將我上傳的每張照片，分別製作成獨立的高級設計海報，不要多圖拼接。
採用 3:4 直式構圖，上下區域各佔 50%。
上半部保留原照的主體、姿態、真實質感與色彩氛圍，僅微調攝影色調；必要時自然延伸背景，不改變主體。
下半部以「真實物象穿越幾何情緒窗口」重新設計：從原照提取主體與敘事關係，搭配一個窄長、低飽和的幾何色塊，讓主體局部伸出、越界或穿過邊框。色塊方向依主體動勢決定。
使用米白或極淺灰背景、大面積留白，以及若隱若現的線條。配色取自原照，保留真實攝影感，維持單一視覺焦點。
加入簡短英文標題與少量精緻小字，呈現藝術雜誌般的編排。整體輕盈、乾淨、有自然生命力。
```

</details>

<p>
  <img src="assets/image-generation/ellain-magazine-poster-1.webp" width="155" alt="Photo of three ducks on a pond below a yellow bush, above a magazine poster titled STILL / GOLD, FRAMELESS LIGHT / STUDY 01, with the same scene in a slanted rectangular window">
  <img src="assets/image-generation/ellain-magazine-poster-2.webp" width="155" alt="Photo of a deer drinking from a creek in an alpine meadow, above a magazine poster titled ALPINE / STILLNESS, FRAMELESS LIGHT / STUDY 07, with the deer in a slanted window">
  <img src="assets/image-generation/ellain-magazine-poster-3.webp" width="155" alt="Photo of a smiling red-haired woman in a striped shirt leaning on a stone wall with blue shutters, above a magazine poster titled EASY / LIGHT, FRAMELESS LIGHT / STUDY 06">
  <img src="assets/image-generation/ellain-magazine-poster-4.webp" width="155" alt="Photo of a woman in a flowing red dress crossing a paved square, above a magazine poster titled SCARLET MOTION, FRAMELESS LIGHT / STUDY 03, with the figure breaking a vertical blue color block">
  <img src="assets/image-generation/ellain-magazine-poster-5.webp" width="155" alt="Photo of a smiling woman and a beagle in a field of yellow flowers, above a magazine poster titled SUNLIT COMPANY, FRAMELESS LIGHT / STUDY 04, with the pair in a slanted window">
</p>

<sub>First 5 of 7 images from [@ellain_tech's post](https://www.threads.com/@ellain_tech/post/Df55JHAmvNF).</sub>

### [Low-saturation flat cartoon Risograph sref](https://www.threads.com/@punkgod/post/Df54d_ajQPU)
`status: watching` · `tags: sref, midjourney, illustration, risograph, cartoon, grain` · added 2026-11

A style-reference post by punkgod (@punkgod). The post text is the style guidance itself, recorded verbatim below: 噪点平涂版画, 色彩：低饱和彩 / 米白, 风格：Risograph 版画 / 扁平卡通 / 复古颗粒插画, 特性：圆润 / 粗轮廓线 / 噪点肌理, plus the line `risograph textured illustration --sref 2887984680` exactly as written. Images in the set are labeled "By Midjourney" and "tool Midjourney V8.2 alpha". The examples are rounded, thick-outline flat cartoons with a low-saturation, grainy Risograph texture.
**Why I care:** A softer, more pastel cousin of punkgod's high-contrast stencil look — useful when you want chunky cartoon characters with visible grain and a muted print palette. Related to the same author's [Grainy stencil Risograph doodle sref](#grainy-stencil-risograph-doodle-sref) (`--sref 4125407381`), which uses a red/black/white stencil-doodle language instead.
**Notes:** The Midjourney / V8.2 alpha wording is recorded as printed on the images, not independently verified. The `risograph textured illustration --sref 2887984680` line is recorded as written in the post. No license or external URL is stated. The post is shown in the AI Threads community. Not tested.

<details>
<summary>Full prompt</summary>

```
噪点平涂版画

色彩：低饱和彩 / 米白
风格：Risograph 版画 / 扁平卡通 / 复古颗粒插画
特性：圆润 / 粗轮廓线 / 噪点肌理

risograph textured illustration --sref 2887984680
```

</details>

<p>
  <img src="assets/image-generation/punkgod-flat-cartoon-riso-1.webp" width="155" alt="Four-panel grainy flat-cartoon grid labeled ai PUNKGOD and By Midjourney, with a girl in a dinosaur hood, a skull-faced soldier with a rifle, a rounded samurai with gadgets and headphones, and a tattooed PUNKGOD character making a rude gesture; footer reads tool Midjourney V8.2 alpha">
  <img src="assets/image-generation/punkgod-flat-cartoon-riso-2.webp" width="155" alt="Close-up grainy flat-cartoon portrait of a short-haired girl with rosy cheeks, a black tank, and floral tattoos, labeled By Midjourney and CREATED by PUNKGOD">
  <img src="assets/image-generation/punkgod-flat-cartoon-riso-3.webp" width="155" alt="Grainy flat-cartoon samurai in a horned helmet and headphones, holding a phone, with rounded creatures in the background, labeled By Midjourney and CREATED by PUNKGOD">
  <img src="assets/image-generation/punkgod-flat-cartoon-riso-4.webp" width="155" alt="Grainy close-up of a nun with face and neck tattoos, a septum ring, and praying hands, labeled By Midjourney and CREATED by PUNKGOD">
  <img src="assets/image-generation/punkgod-flat-cartoon-riso-5.webp" width="155" alt="Grainy flat-cartoon monkey in a beanie, plaid shirt, and shorts riding a scooter with an orange suitcase, labeled By Midjourney and CREATED by PUNKGOD">
</p>

<sub>First 5 of 10 images from [@punkgod's post](https://www.threads.com/@punkgod/post/Df54d_ajQPU).</sub>

### [F1 cinematic sports portrait prompt](https://www.threads.com/@glooomyboy/post/Df43ygDiBT3)
`status: watching` · `tags: prompt, midjourney, sref, sports, portrait, poster` · added 2026-11

A prompt by Hamza Qureshi Ai Artist (@glooomyboy). The post text is a reusable F1-driver prompt, recorded verbatim below: a cinematic sports portrait of a driver in a racing suit and helmet, mid-stride celebration, with neon particle dispersion and `--ar 4:5`. The post itself names no tool. Image 3 is a prompt card labeled "4:5 | Midjourney"; the car-campaign prompt printed on that card is transcribed in a second block below. The stills show leaping drivers with motion-blur or particle breakup, and a teal-and-silver F1 car on a dusk circuit.
**Why I care:** A tight sports-campaign look — full-body celebration poses on a pale field with neon particle trails, plus a complete Midjourney F1-car recipe on the card.
**Notes:** Midjourney is attributed only from the image-3 card ("4:5 | Midjourney"), not from the post text. The card transcription was checked against the image; the printed parameters are `--chaos 15`, `--ar 4:5`, `--sref 2405248426 12133245 3433999548 3520654377 96937294 1444598803`, `--sw 300`, `--stylize 500`, `--hd`, and `--v 8.2`, recorded as they appear on the card, not independently verified. That `--sref` stack is the same set of codes as the [CR7 poster prompt](#cr7-poster-prompt), which prints `--stylize 300` rather than 500. No license or external URL is stated. The post is shown with an AI Threads topic tag. Not tested.

<details>
<summary>Full prompt</summary>

```
A cinematic sports portrait of an F1 driver in a racing suit and helmet, mid-stride celebration. Moody minimal background, high-contrast studio lighting with vibrant neon particle dispersion trailing behind in blue, purple, and orange gradient. High-speed motion blur, 8K, photorealistic --ar 4:5
```

</details>

<details>
<summary>Prompt transcribed from image 3</summary>

```
A MERCEDES-AMG PETRONAS F1 CAR IN TEAL AND SILVER LIVERY WITH BLACK CARBON FIBRE AND PETRONAS TEAL ACCENTS, FRONT WING AND NOSE CONE WITH GLOWING LED LIGHT STRIPS, FOLLOWING A GENTLE SWEEPING BEND ON A HIGH-TECH FUTURE CITY STREET CIRCUIT OF KUALA LUMPUR, PETRONAS TWIN TOWERS KLCC IN THE BACKGROUND, DRIVER NATURALLY SEATED IN THE COCKPIT WEARING THE REFERENCED BLACK HELMET WITH AN ORANGE VISOR AND A BLACK RACING SUIT, HALO AND COCKPIT STRUCTURE CLEARLY VISIBLE, REALISTIC F1 CAR PROPORTIONS, A CONTINUOUS WARM SIDE-BACK HIGHLIGHT TRACING THE ENGINE COVER AND SIDEPOD, READABLE HYBRID POWER UNIT AND SUSPENSION DETAIL IN THE SHADOWS, THIN TYRE SPRAY AND RUBBER DUST TRAILING BEHIND, LAYERED DISTANT MOUNTAINS AND ATMOSPHERIC DEPTH, SUBJECT SHARP WITH RESTRAINED BACKGROUND MOTION BLUR, 100MM TELEPHOTO LENS, COMPOSED POWERFUL MOTORSPORT CAMPAIGN PHOTOGRAPHY --CHAOS 15 --AR 4:5 --SREF 2405248426 12133245 3433999548 3520654377 96937294 1444598803 --SW 300 --STYLIZE 500 --HD --V 8.2
```

</details>

<p>
  <img src="assets/image-generation/glooomyboy-f1-1.webp" width="155" alt="F1 driver in a dark racing suit and helmet leaping against a pale field, with orange-to-purple motion streaks trailing behind">
  <img src="assets/image-generation/glooomyboy-f1-2.webp" width="155" alt="F1 driver in a light PETRONAS suit and helmet, arm raised, dissolving into a spray of blue-to-orange particles on a pale gradient, with a small F1 mark at the bottom">
  <img src="assets/image-generation/glooomyboy-f1-3.webp" width="155" alt="Prompt card over a teal-and-silver F1 car on a sweeping bend at dusk, with a PROMPT label, a block of white prompt text, and 4:5 Midjourney">
  <img src="assets/image-generation/glooomyboy-f1-4.webp" width="155" alt="Teal-and-silver F1 car on a sweeping bend at dusk, nose lights glowing, mountains in the haze, without the prompt overlay">
  <img src="assets/image-generation/glooomyboy-f1-5.webp" width="155" alt="F1 driver in a dark suit and helmet leaping with a fist raised, trailing horizontal neon streaks in blue, purple, and orange on a pale field">
</p>

<sub>First 5 of 10 images from [@glooomyboy's post](https://www.threads.com/@glooomyboy/post/Df43ygDiBT3).</sub>

### [Grainy stencil Risograph doodle sref](https://www.threads.com/@punkgod/post/Df4OiGEGwid)
`status: watching` · `tags: sref, midjourney, illustration, risograph, stencil, doodle` · added 2026-11

A style-reference post by punkgod (@punkgod). The post text is the style guidance itself, recorded verbatim below: 颗粒孔版涂鸦, 色彩：红 / 黑 / 白, 风格：孔版印刷 / 粗线条手绘 / Risograph 版画, 特性：粗犷 / 色块平涂 / 质朴颗粒感, plus `--sref 4125407381` exactly as written. Images in the set are labeled "By Midjourney" and "tool Midjourney V8.2 alpha". The examples are grainy red-black-white stencil and Risograph-like doodles.
**Why I care:** A rough, high-contrast stencil-print look with a tight red/black/white palette — useful when you want crude poster doodles with visible grain and flat color blocks.
**Notes:** The Midjourney / V8.2 alpha wording is recorded as printed on the images, not independently verified. The `--sref 4125407381` string is recorded as written in the post. Same author as the [Low-saturation flat cartoon Risograph sref](#low-saturation-flat-cartoon-risograph-sref) (`--sref 2887984680`), a different code with a lower-saturation, rounded flat-cartoon look. No license or external URL is stated. The post is shown in the AI Threads community. Not tested.

<details>
<summary>Full prompt</summary>

```
颗粒孔版涂鸦
色彩：红 / 黑 / 白
风格：孔版印刷 / 粗线条手绘 / Risograph 版画
特性：粗犷 / 色块平涂 / 质朴颗粒感
--sref 4125407381
```

</details>

<p>
  <img src="assets/image-generation/punkgod-riso-sref-1.webp" width="155" alt="Four-panel red-black-white stencil grid labeled ai PUNKGOD and By Midjourney, with a suited figure holding pencils and a gun, a red guitarist, a bearded man with a phone, and a PUNKGOD character making a rude gesture; footer reads tool Midjourney V8.2 alpha">
  <img src="assets/image-generation/punkgod-riso-sref-2.webp" width="155" alt="Grainy stencil illustration of a red-and-black biker seen from behind, standing by a motorcycle under street lamps, labeled By Midjourney and CREATED by PUNKGOD">
  <img src="assets/image-generation/punkgod-riso-sref-3.webp" width="155" alt="Grainy red-and-black stencil of a suited figure holding a large black gun, with rockets and a knife behind, labeled By Midjourney and CREATED by PUNKGOD">
  <img src="assets/image-generation/punkgod-riso-sref-4.webp" width="155" alt="Red poster labeled PULP FICTION of a black-haired figure with radiating handwritten marks, labeled By Midjourney and CREATED by PUNKGOD">
  <img src="assets/image-generation/punkgod-riso-sref-5.webp" width="155" alt="Four grainy red-and-black stencil doodles of dogs and a cat, labeled By Midjourney and CREATED by PUNKGOD">
</p>

<sub>First 5 of 10 images from [@punkgod's post](https://www.threads.com/@punkgod/post/Df4OiGEGwid).</sub>

### [Photo + crayon/pastel split illustration prompt](https://www.threads.com/@lch1776244/post/Df4BA96m7cs)
`status: watching` · `tags: prompt, photo-to-illustration, split, crayon, pastel, screenprint, interior` · added 2026-11

An image-to-image prompt by Chloe_Lai (@lch1776244). The post text is "這個提示詞真的很棒！". The [continuation](https://www.threads.com/@lch1776244/post/Df4BBn5G5ij) gives the full prompt (Simplified Chinese, recorded verbatim below). It splits the canvas in half: the original photo keeps its photographic look on the top half (cropped naturally in landscape); the same scene becomes a centered horizontal illustration on an ivory handmade-paper ground below, in a retro crayon, pastel, and screen-print manner, with two small left-aligned English serif lines at the foot of the illustration.
**Why I care:** A compact photo-plus-illustration recipe for interiors — the photograph stays in the frame, and the lower half restyles the same room as a quiet, low-saturation print. Related to her earlier [retro type poster prompt (詩意復古海報)](#retro-type-poster-prompt-詩意復古海報), which also starts from a photo but outputs a typographic poster rather than a split photo-and-illustration.
**Notes:** Needs an uploaded photo. No model, tool, sref, license, or external URL is stated. No separate Threads AI-content label was visible on the post. Not tested.

<details>
<summary>Full prompt</summary>

```
上下对半均分，上半保留原图摄影质感、横向自然裁切;下半象牙白手工纸底色，原图场景转居中横向插画，插画主体占下半宽60%，四周大量留白。
造型:剔除杂背景、光影、次要细节，只留标志性主体;拙感几何色块+细手绘线，轮廓微歪、断续错位，不拘泥透视和精细结构。
色彩:取原图4-6色，低饱和柔和平涂，无渐变、立体感与重阴影。
质感:蜡笔+粉彩+丝网印旧书插图质感，纸底透白、细颗粒、上色不均、边缘磨损、轻微套色偏移，温暖朴素，复古杂志插画感。
文字:插画底部左对齐两行小号复古衬线英文，生成不稳则留白，不出乱码。
保留核心物体，移除界面、字幕、截图元素;禁止写实、水彩、动漫、矢量、油画、厚涂、3D、logo、水印、黑边。
```

</details>

<p>
  <img src="assets/image-generation/chloe-crayon-split-1.webp" width="155" alt="Photo of a green living room with a curved sofa, arched windows, and a floral painting, above a crayon-style illustration of the same scene captioned The room, a quieter kind of freedom.">
  <img src="assets/image-generation/chloe-crayon-split-2.webp" width="155" alt="Photo of a cream living room with a curved sofa, round rug, and a disc-shaped pendant light, above a crayon-style illustration captioned Home is a feeling, not just a place.">
  <img src="assets/image-generation/chloe-crayon-split-3.webp" width="155" alt="Photo of a green dining room with a stone table, round-back chairs, and open shelves, above a crayon-style illustration captioned Home is a quiet place where everyday feels a little softer.">
  <img src="assets/image-generation/chloe-crayon-split-4.webp" width="155" alt="Photo of a living room with a brown sofa, red rocking chair, blue-striped rug, and wood wall, above a crayon-style illustration captioned Better Homes Slower Days">
</p>

<sub>All 4 images from [@lch1776244's post](https://www.threads.com/@lch1776244/post/Df4BA96m7cs).</sub>

### [RED SPIDER prompt](https://www.threads.com/@herudhihely/post/DfzahXAmDx2)
`status: watching` · `tags: prompt, sref, seedream, portrait, fashion` · added 2026-11

A portrait prompt by Herudhi Hermansyah Ely (@herudhihely). The post text is "New drop pt5: RED SPIDER ♥️" and "Single sref, full set. Prompt inside →", and it tags #AISeedream. The first carousel graphic is labeled "SEEDREAM PROMPT". The written prompt replaces the man in a first reference image with the face from a second reference, keeps the black kimono-style robe and red spider-lily bouquet from the first reference, and adds small round black-tinted sunglasses. It asks for a 4:5 vertical portrait.
**Why I care:** A tightly specified face-swap and outfit-lock recipe with a strong black-and-crimson lily palette — useful when you want to reuse a pose and scene while changing only the person.
**Notes:** Needs two reference images (face from reference 2; outfit, pose, and scene from reference 1). The post describes the set as a "Single sref" and tags #AISeedream; those claims are recorded as stated by the post, not independently verified. The full prompt is printed in the fifth carousel image. No author continuations, license, or other model or tool name is stated. No separate Threads AI-content label was visible; the post is shown in the AI Threads community. The saved copy of carousel image 3 was identical to image 2, so the examples below are the four unique stills from the first five of the 10-image post. Not tested.

<details>
<summary>Full prompt</summary>

```
Replace the man in reference image 1 with the man from reference image 2. Keep the face identity, facial structure, skin tone, black wavy hair with natural receding hairline, and subtle stubble of the man in reference image 2 exactly, adapted naturally to the pose in reference image 1: standing frontal, head slightly lifted, calm and distant gaze toward the camera, lips closed with a neutral serene expression.

Add a pair of small round black-tinted sunglasses in a Japanese-style (retro Harajuku / Tokyo street fashion) look: thin black metal frame, small circular dark lenses, sitting lightly on the bridge of his nose. The lenses are dark enough to look stylish but still hint at the eyes behind them. Do not add them to the original reference outfit in any other way.

Keep the outfit from reference image 1 unchanged: a loose, flowing black kimono-style robe with wide sleeves and subtle tonal embroidery on the shoulders and sleeves, open V-neckline, fabric falling in soft heavy folds down to the ground. Do not use the leather jacket, white tee, jeans, sneakers, or watch from reference image 2.

He holds a small bouquet of red spider lilies (lycoris) with long green stems against his chest with both hands, in the same hand position as reference image 1.

Keep everything else identical to reference image 1: the composition, camera distance, and subject placement in the center of the frame; the field of red spider lilies with wet dark ground and green stems; the dark, dense forest background; the large out-of-focus red spider lilies with long curling stamens framing the foreground, top, and sides; the same shallow depth of field and bokeh.

Lighting, mood, and color grading identical to reference image 1: soft, diffused, overcast light, moody and cinematic, deep blacks, saturated crimson reds against dark teal-green shadows, slightly desaturated skin tones, the same contrast curve and tonal gradation. Photorealistic, high detail, fine skin texture, fabric texture, and natural film-like grain.

Aspect ratio 4:5, vertical portrait.
```

</details>

<p>
  <img src="assets/image-generation/herudhi-red-spider-1.webp" width="155" alt="Graphic of a man in a black robe and round sunglasses holding a red spider-lily bouquet in a field of red lilies, with SEEDREAM PROMPT type at the bottom">
  <img src="assets/image-generation/herudhi-red-spider-2.webp" width="155" alt="Full-length portrait of a man in a black robe and round sunglasses standing in a field of red spider lilies, holding a bouquet, with out-of-focus lilies in the foreground">
  <img src="assets/image-generation/herudhi-red-spider-3.webp" width="155" alt="Closer portrait of the man looking down toward a red spider-lily bouquet, wearing round sunglasses, surrounded by lilies">
  <img src="assets/image-generation/herudhi-red-spider-4.webp" width="155" alt="Side-angle portrait of the man among red spider lilies, with the full English generation prompt overlaid in small white type">
</p>

<sub>4 unique stills from the first 5 of 10 images from [@herudhihely's post](https://www.threads.com/@herudhihely/post/DfzahXAmDx2).</sub>

### [Korean fashion prompt set](https://www.threads.com/@ngkhanhvukhoa/post/DfzOHHSCQEV)
`status: watching` · `tags: prompt, fashion, editorial, portrait, film` · added 2026-11

A set of Korean-fashion photograph prompts shared by Nguyễn Khánh Vũ Khoa (@ngkhanhvukhoa). The post text is "Bộ prompt hàn quốc này ngon à…". The post is tagged "Prompt ChatGPT". Three prompts are printed on continuation media ([part 1](https://www.threads.com/@ngkhanhvukhoa/post/DfzPAxSmIEX), [part 2](https://www.threads.com/@ngkhanhvukhoa/post/DfzPDMrmKYy), [part 3](https://www.threads.com/@ngkhanhvukhoa/post/DfzPFIkGMZK)); they describe high-end vertical fashion photographs "shot on medium-format film" with Kodak Portra 400, in scenes such as painted Korean palace eaves, rows of Jeju dolharubang stone statues, and a climbing kiln.
**Why I care:** A tight editorial-fashion recipe that locks palette, lens, and film stock, and stages one subject against a single monumental Korean prop or setting.
**Notes:** The "Prompt ChatGPT" tag and the Kodak Portra 400 film-stock wording are recorded as stated in the post and prompt text, not independently verified. No other model or software tool is named in the prompt text. An "AI content" label is visible on a continuation post. No license or external URL is stated. Not tested.

<details>
<summary>Full prompt — palace eaves</summary>

```
High-end fashion photograph shot on medium-format film, vertical, extreme low angle looking straight up. Pure seamless black void. The model and the structure are lit bright, crisp and luminous with rich true colour. Hero prop: a colossal cluster of Korean palace eave brackets painted in dancheong – interlocking wooden beams and bracket arms painted malachite green, cinnabar red, lapis blue and white with lotus and cloud patterns – rising and converging toward the top of the frame like the underside of a giant palace roof. Casting: (men in photo attached), narrow monolid eyes, real skin texture with visible pores, sleek black hair pulled into a high bun. Pose: sitting on the protruding end of a painted beam high in the frame, one leg dangling over the edge toward the camera, the other bent, one hand gripping the beam. Expression: cool, non-smiling, looking straight down into the lens. Outfit: a malachite-green silk danggui ceremonial jacket with gold-leaf stamped hem worn over a black ribbed tank, black leather cargo trousers, pointed black leather boots seen from below. Small prop: a single cinnabar-red silk tassel hanging from her wrist. Foreground: a blurred painted beam crossing the lower corner right at the lens. Palette locked to malachite green, cinnabar red, lapis blue, white and black. Lighting: hard top light from above her, soft fill from below lighting the painted undersides, blacks crushed. Lens: 20mm ultra-wide at f/8. Kodak Portra 400, fine grain, matte finish, photorealistic. Pure photograph only: no text, letters, logos or graphics anywhere in the image.
```

</details>

<details>
<summary>Full prompt — dolharubang statues</summary>

```
High-end fashion photograph shot on medium-format film, vertical medium-long shot with a long telephoto lens from far away, compressing the space. A dense crowd of dozens of Jeju dolharubang stone grandfather statues, carved from porous black volcanic basalt, packed in rows one behind another all the way to the top of the frame, each with bulging round eyes, a broad nose, a tight-lipped mouth, a flat cap-like hat and both hands resting on its belly. She stands among them in the middle row, the only soft figure, mirroring their pose: both hands resting on her stomach, shoulders square, chin up. Casting: (men in photo attached) with visible pores. Expression: a wide-eyed unblinking stare straight into the lens, echoing the statues. Outfit: a charcoal bouclé wool coat with a texture like the porous stone, a bright cobalt-blue satin headscarf tied under his chin. Colour: charcoal basalt and black; the cobalt headscarf is the only colour. Lighting: soft, even frontal light, porous stone texture crisp. Lens: 200mm at f/8. Kodak Portra 400, fine grain, matte finish, photorealistic. Pure photograph only: no text, letters, logos or graphics anywhere in the image.
```

</details>

<details>
<summary>Full prompt — climbing kiln</summary>

```
High-end fashion photograph shot on medium-format film, vertical medium shot from a low crouching height. Pure seamless black void. The arched brick mouth of a traditional Korean climbing kiln fills the frame, rough soot-darkened bricks curving overhead, the chamber inside glowing deep orange with embers. He crouches in the arched opening, forearms resting on her knees, the fire glow lighting one side of his face and body, the other side falling into black. Casting: men in photo attached, square jaw, hooded eyes, real skin texture with visible pores and a faint sheen of heat, black hair tied back tightly. Expression: unsmiling, unflinching eyes straight into lens. Outfit: an ash-grey quilted hanbok jumpsuit with sleeves pushed up, grey suede work boots. Colour: soot black, ash grey and ember orange only. Lighting: the kiln's ember glow as the key from inside, a faint soft fill from the front, deep blacks. Lens: 50mm at f/5.6. Kodak Portra 400, fine grain, matte finish, photorealistic. Pure photograph only: no text, letters, logos or graphics anywhere in the image.
```

</details>

<p>
  <img src="assets/image-generation/khoa-korean-fashion-1.webp" width="155" alt="Nine-panel Korean-fashion editorial collage around a centered PROMPT label, including stone statues, a red door, a rope-framed seat, and a painted-eave pose">
  <img src="assets/image-generation/khoa-korean-fashion-2.webp" width="155" alt="Person in a charcoal textured coat and cobalt-blue headscarf standing among rows of carved dark stone grandfather statues, hands resting on their stomach">
  <img src="assets/image-generation/khoa-korean-fashion-3.webp" width="155" alt="Person in a black coat and glasses peeking through the gap of a red door studded with gold bosses, wearing a green ring">
  <img src="assets/image-generation/khoa-korean-fashion-4.webp" width="155" alt="Person in a blue sweater, red skirt, and blue boots seated in a large red-and-blue knotted-rope frame with hanging tassels">
  <img src="assets/image-generation/khoa-korean-fashion-5.webp" width="155" alt="Person in a green jacket, black cargo trousers, sunglasses, and a red wrist tassel sitting on painted Korean palace eaves against a black sky">
</p>

<sub>First 5 of 10 images from [@ngkhanhvukhoa's post](https://www.threads.com/@ngkhanhvukhoa/post/DfzOHHSCQEV).</sub>

### [Photo + geometric-illustration split poster prompt](https://www.threads.com/@matthew.relax.photo/post/Dfy5SIiGeJW)
`status: watching` · `tags: prompt, photo-to-poster, swiss, risograph, typography, geometric, editorial` · added 2026-11

A revised photo-to-poster prompt by matthew_relax_photo (@matthew.relax.photo). The post text is "與相片結合的prompt 這風格很好看". In a [continuation](https://www.threads.com/@matthew.relax.photo/post/Dfy9ttWmQ2c) he writes "不懂用原post那個 出來實在簡約到不行😂", then shares his own modified prompt across [part 1](https://www.threads.com/@matthew.relax.photo/post/Dfy-v1QGcHD), [part 2](https://www.threads.com/@matthew.relax.photo/post/Dfy-v3ZGTpa), and [part 3](https://www.threads.com/@matthew.relax.photo/post/Dfy-v0cGa_x). It asks for a 3:4, 1536 × 2048 poster split in half: the original photo on top, a geometric editorial illustration of the same subject below, with Swiss/editorial grid lines, small `No. 001`-style labels, color chips, and risograph-like print wear.
**Why I care:** A more pictorial cousin of the abstract-symbol poster recipe — keeps the source photograph in the frame and rebuilds the scene as a geometric illustration instead of compressing it into a mark.
**Notes:** Needs an uploaded photo. The author presents this as his own AI-modified version of a simpler original post; related to the [abstract visual-identity poster prompt](#abstract-visual-identity-poster-prompt), which uses a similar Swiss / risograph / `No. 001` labeling language but outputs an abstract symbol instead of a photo-plus-illustration split. No model, tool, or license is stated. No separate Threads AI-content label was visible. The examples below are the first 5 stills from the main post only (later continuation images are not included). Not tested.

<details>
<summary>Full prompt</summary>

```
所以自己用AI修改了一下：
請根據我上傳的原相製作一張獨立的 **3:4 直版海報，1536 × 2048 px**。 畫布在正中央水平分割，上下各 **1536 × 1024 px**。 上半幅是原相，下半幅是由原相重新構成的幾何編輯插畫。
如果另附風格參考圖，請沿用參考海報下半幅的**主圖比例、圖層密度、製圖網格、邊欄註記與復古印刷質感**。 插畫的主體、姿態、色彩和場景關係一律從本次原相提取。
**上半幅｜原相**
直接使用上傳的照片，等比例排入上半幅，保留原有五官、姿態、主體比例、材質、自然光影與色彩氛圍。 優先以輕微裁切保留完整主體和關鍵場景，必要時只延展背景。 全幅只做輕微調色，禁止重繪、拉伸、扭曲或補造主體細節。
**下半幅｜幾何編輯插畫**
先從原相辨認三個層次：**主體最有辨識度的姿態、兩至四個關鍵特徵，以及一個與主體有遮擋、接觸或方向關係的景物**。 把這些線索重組成一幅完整的幾何插畫。 人物可保留側臉方向、手勢與衣領轉折。 動物可保留頭部傾斜、視線與前爪。 建築可保留立面的轉角、開窗節奏與仰視透視。 街景可保留行進方向、路面標記與主體投影。

中央插畫約佔下半幅 **50–60% 寬、75–80% 高**，以約 **6–10 個大小不一的幾何色塊**建立主次。 用圓弧、切角、多邊形、狹長切口與紙色留白表現遮擋、轉折和動勢。 保留足以辨認原相的局部細節。 若照片中有物件從前景遮住主體，請把這個重疊關係做成插畫的構圖重心。 避免把整幅縮成一個小型 Logo、單一剪影或兩三個漂浮色塊。
**版面｜製圖網格與檔案註記**
在暖灰白紙底上，加入 **2–3 條細橫線、2–3 條細直線、一個不完整的大圓弧**，以及少量虛線與方形定位點。 讓部分線條從留白穿過插畫或沿色塊邊緣延伸，形成可見的構圖骨架。 線條應比主圖細淡，但縮小到手機畫面仍看得出來。
左上放小型編號如 `No. 001` ，數字可以隨意更改或順序，加上兩三個從原相提取的英文關鍵詞。 左下放三枚採自原相的圓形色樣。 右側可放一組與照片情緒相關的極短註記，右下再放細小索引。 文字用細小等寬字，並維持清楚的邊欄對齊。 省略大標題、假座標與無意義文字。 畫面保留四周留白，中央插畫始終是焦點。

**色彩與印刷** 從原相抽取 **2–3 個主色及一個少量點色**，以暖灰白紙色形成留白與切口。
將不均勻的油墨顆粒、細擦痕與輕微套印偏移主要放在**下半幅的大色塊內與局部邊緣**，讓印刷磨損清楚可見，同時保留幾何輪廓的可讀性。 整體呈現瑞士編輯排版、幾何拼貼與舊式印刷品的質感。 避免光滑漸層、立體陰影、霓虹色和全畫面均勻覆蓋的雜訊。
輸出一張完整海報。 檢查上下是否精確各佔一半、上半幅是否使用原相、下半幅縮小觀看時是否仍能辨認原相的主體姿態與場景關係。
```

</details>

<p>
  <img src="assets/image-generation/matthew-split-poster-1.webp" width="155" alt="Overhead photo of a cyclist on a street with yellow grid markings and tram tracks, above a geometric yellow-and-black illustration labeled No. 005 cyclist urban grid">
  <img src="assets/image-generation/matthew-split-poster-2.webp" width="155" alt="Black-and-white photo of two pedestrians walking past a slatted wall, above a geometric illustration labeled No. 010 LOUVRES / PASSAGE">
  <img src="assets/image-generation/matthew-split-poster-3.webp" width="155" alt="Photo of string players on a stage surrounded by a field of yellow candles, above a geometric illustration of four musicians under a red tent labeled No. 005 STRINGS / CANDLELIGHT">
  <img src="assets/image-generation/matthew-split-poster-4.webp" width="155" alt="Photo of a brown monogram-patterned building with gold corner caps and a red tram at a street corner, above a geometric illustration labeled No. 001 CENTRAL / TRAM">
  <img src="assets/image-generation/matthew-split-poster-5.webp" width="155" alt="Photo of skyscrapers framed in a circular opening against blue sky, above a geometric illustration labeled No. 002 CITYSCAPE APERTURE">
</p>

<sub>First 5 of 10 images from [@matthew.relax.photo's post](https://www.threads.com/@matthew.relax.photo/post/Dfy5SIiGeJW).</sub>

### [Bold flat illustration sref](https://www.threads.com/@punkgod/post/Dfyj6GNm9OQ)
`status: watching` · `tags: sref, midjourney, illustration, flat, cartoon, print` · added 2026-11

A style-reference prompt by punkgod (@punkgod). The post text is the prompt itself: Chinese guidance for 粗线平涂插画 (bold-line flat illustration) in 明黄 / 黑 / 米白 (bright yellow / black / off-white), plus `--sref 415019216--v 8.2` exactly as written (no space before `--v`). The first carousel graphic is labeled "By Midjourney", "tool Midjourney", and "V8.2 alpha". The examples are thick-line, flat yellow-black-cream cartoons and posters.
**Why I care:** A compact, high-contrast flat-print look — useful when you want punchy poster-like cartoons with a tight three-color palette.
**Notes:** The Midjourney / V8.2 alpha labeling and the `--sref 415019216--v 8.2` string are recorded as printed in the post and first graphic, not independently verified. No license or external URL is stated. The post is shown in the AI Threads community; no separate Threads AI-content label was visible. Not tested.

<details>
<summary>Full prompt</summary>

```
粗线平涂插画
色彩：明黄 / 黑 / 米白
风格：平涂插画 / 粗线版画 / 简约卡通
特性：粗犷 / 醒目 / 平面化
--sref 415019216--v 8.2
```

</details>

<p>
  <img src="assets/image-generation/punkgod-flat-sref-1.webp" width="155" alt="Four-panel cream-and-yellow flat illustration grid labeled ai PUNKGOD and By Midjourney, with a bearded man holding a phone, a horned figure at a computer, a performer with a mic, and a PUNKGOD character making a rude gesture; footer reads tool Midjourney V8.2 alpha">
  <img src="assets/image-generation/punkgod-flat-sref-2.webp" width="155" alt="Yellow-and-black poster of a short-haired, tattooed PUNKGOD character in a white tank making a rude gesture, labeled By Midjourney and CREATED by PUNKGOD">
  <img src="assets/image-generation/punkgod-flat-sref-3.webp" width="155" alt="Flat illustration of a performer in a yellow hooded jacket, white tee, dark pants, and sneakers, arms raised with a mic cable, beside a cassette player on a crate">
  <img src="assets/image-generation/punkgod-flat-sref-4.webp" width="155" alt="Flat close-up of a bearded man in orange sunglasses and a yellow sweater looking at a yellow phone">
  <img src="assets/image-generation/punkgod-flat-sref-5.webp" width="155" alt="Flat concert illustration of a blond guitarist at a mic on a stadium stage, with a second guitarist, a drummer, crowd, and yellow lights, labeled By Midjourney">
</p>

<sub>First 5 of 10 images from [@punkgod's post](https://www.threads.com/@punkgod/post/Dfyj6GNm9OQ).</sub>

### [Abstract visual-identity poster prompt](https://www.threads.com/@lovely_cat_diary/post/Dfyi_o_kqjJ)
`status: watching` · `tags: prompt, photo-to-poster, swiss, risograph, typography, abstract, identity` · added 2026-11

A prompt shared by LovelyCatdiary (@lovely_cat_diary). The post text is "歐買尬 這指令做圖也太美❤️❤️❤️ 網友分享指令於回覆". It turns an uploaded photo into a vertical design poster of deconstructed, diagrammatic symbols — geometric modules, fine construction lines, negative space, and xerox/risograph texture — rather than a literal depiction of the subject. The prompt asks for a "16:9 直式" poster, as written.
Also shared by Renee｜默默💗生活 (@reneemorelife) in [this post](https://www.threads.com/@reneemorelife/post/Dfy3l_Bj7_r), with the same prompt. Her post text is "看網友分享AI插畫，也好想幫家裡的貓貓做幾張。 我把網友分享的指令貼留言".
**Why I care:** A compact photo-to-identity recipe: extract a recognizable symbol, keep typography as small system labels, and build a brand-like color set from the photo. Related to other photo-to-poster prompts here, but aimed at an abstract Swiss/risograph mark instead of a collage or sketch.
**Notes:** Needs an uploaded photo. Both authors say the prompt was shared by another user (LovelyCatdiary continuation: ["取之於脆／分享於脆😊"](https://www.threads.com/@lovely_cat_diary/post/DfykWAREuem); Renee's caption also attributes it to a "網友"). The original prompt author is not named. Full prompt is split across two author continuations in each thread: LovelyCatdiary [part 1](https://www.threads.com/@lovely_cat_diary/post/DfyjCP7EjaR) and [part 2](https://www.threads.com/@lovely_cat_diary/post/DfykqkTEgMC); Renee [part 1](https://www.threads.com/@reneemorelife/post/Dfy3o1Oj-qG) and [part 2](https://www.threads.com/@reneemorelife/post/Dfy3o3ED6jW). No model, tool, or license is stated. Threads labels both posts as AI content. Not tested.

<details>
<summary>Full prompt</summary>

```
請將我上傳的照片製作成一張獨立的 16:9 直式高階設計海報；整張畫布提煉自主體核心的抽象視覺符號。提取照片核心識別資訊：主體輪廓、結構、姿態、敘事關係，不復刻完整物象，壓縮成可識別的抽象視覺識別（Visual Identity）。運用幾何解構、模組化形態、線條結構、負空間、符號化手法，做成高端品牌識別、實驗設計系統裡的核心符號。抓核心氣質而非細碎細節，保證極簡圖形仍能關聯原圖對象。視覺風格：post-digital graphic design、deconstructed Swiss design、generative symbol system、diagrammatic abstraction。使用幾何模組、細線條、圓弧軌跡、網格、微型符號、編號邏輯、抽象節點搭建系統化符號。追求秩序 × 誤差、精密 × 手工痕跡、數位 × 類比、理性 × 情緒的對沖感，以最少元素塑造強識別度，拒絕繁複。構圖高度克制，主體符號為唯一視覺焦點，置中或微偏移，大面積留白透氣。禁止堆砌多圖示、做成資訊圖表（Infographic），對標藝術機構、建築事務所、實驗廠牌、高端品牌的核心視覺識別。

文字僅作為系統組件，不做主標題；可搭配極小的編號、字母、短句，和符號形成索引關聯，字體精細克制，是檔案、實驗刊物式的標註感。色彩從上圖提取標誌性色調，重構為品牌色彩體系。少量高識別色作為功能編碼，如青綠、藍、洋紅、澄，搭配灰白、暖白底色形成對比；色彩是系統標記而非裝飾，避開雜亂配色、廉價霓虹、流水線商業漸層。材質融合：xerox texture、risograph grain、print registration error、scanner noise、subtle paper texture。增加微弱印刷錯位、顆粒、掃描噪點、邊緣不完美感，賦予數位符號實體印刷質感。最終目標是從照片萃取獨立自洽的視覺基因：克制精簡、帶有文化記憶與系統美學的抽象 Logo。
```

</details>

<p>
  <img src="assets/image-generation/lovelycat-symbol-poster-1.webp" width="155" alt="Cream vertical poster of a geometric orange cat built from overlapping circles and construction lines, with small type reading CAT, SMALL COMPANION BIG JOY, and No. 001">
  <img src="assets/image-generation/lovelycat-symbol-poster-2.webp" width="155" alt="Photograph of a ginger kitten sitting indoors by a window, with a small NOV 11 desk calendar in the foreground">
  <img src="assets/image-generation/reneemorelife-symbol-poster-1.webp" width="155" alt="Cream vertical poster of an orange-and-white cat wearing a black polka-dot ruff with a pumpkin badge, over construction lines and small type reading No. 014, CAT / FELINE, and H.01">
  <img src="assets/image-generation/reneemorelife-symbol-poster-2.webp" width="155" alt="Cream vertical poster of an orange-and-white cat with its head in a red bucket, over construction lines and small type reading No. 015, CAT / CURIOUS, and H.02">
</p>

<sub>All 2 images from [@lovely_cat_diary's post](https://www.threads.com/@lovely_cat_diary/post/Dfyi_o_kqjJ) and all 2 images from [@reneemorelife's post](https://www.threads.com/@reneemorelife/post/Dfy3l_Bj7_r).</sub>

### [Verdantism sref](https://www.threads.com/@olga.volosin/post/Dfuwyf1CJiw)
`status: watching` · `tags: sref, midjourney, fashion, editorial, landscape, illustration` · added 2026-11

A Verdantism style-reference resource shared by Olga Volosin (@olga.volosin). The post text is "Verdantism style on mystyleshaus.com/sref… 💚" and links to [mystyleshaus.com/sref-codes/verdantism](https://mystyleshaus.com/sref-codes/verdantism). The four examples show elongated fashion figures in sculptural garments inside deep-green, manicured or mountainous landscapes, with a single vivid red or orange accent.
**Why I care:** A consistent dark-foliage editorial language — oversized cloaks and jackets, velvety green ground, and one sharp color accent — useful when you want a theatrical, oil-painted fashion-in-landscape look.
**Notes:** Threads labels the post as AI content. No model or tool is named in the post itself. The linked MyStylesHaus page titles the listing "Verdantism — Midjourney SREF Code" (Illustration category) and describes it as a hushed, theatrical style of oil-painted surrealism with elongated figures in sculptural oversized garments, manicured dreamlike landscapes, and a single vivid accent against deep foliage (description from the page). The numeric `--sref` code is not shown on the public page, so it is not recorded here. No license or prompt is disclosed. Not tested.

<p>
  <img src="assets/image-generation/olga-verdantism-1.webp" width="155" alt="Figure in a long red robe holding a cello in a sunlit gap inside a deep-green hedge maze">
  <img src="assets/image-generation/olga-verdantism-2.webp" width="155" alt="Figure in an oversized green-and-cream patterned cloak with a red scarf, standing among ferns before a pale building">
  <img src="assets/image-generation/olga-verdantism-3.webp" width="155" alt="Cyclist with a bird on a narrow green road through a forested ravine, under a tall arched viaduct and a red-orange sky">
  <img src="assets/image-generation/olga-verdantism-4.webp" width="155" alt="Figure in an oversized cream jacket with balloon sleeves, black-and-red trousers, and red boots, standing before mountains and a lake">
</p>

<sub>All 4 images from [@olga.volosin's post](https://www.threads.com/@olga.volosin/post/Dfuwyf1CJiw).</sub>

### [Editorial fashion-sketch photo prompt](https://www.threads.com/@myu_prompt_ai/post/DfuAkGrGAgw)
`status: watching` · `tags: prompt, photo-to-illustration, fashion-sketch, editorial, sketch, hand-drawn` · added 2026-11

A prompt by みゅう (@myu_prompt_ai). The post says you can make it from a photo you took plus the prompt ("撮った写真とプロンプトでつくれます"). It restyles an input photo as a 3:4 editorial fashion-sketch illustration: thin uneven hand-drawn ink lines, matte dry-brush or pastel color, and lots of paper white, while keeping the photo's subject, composition, and angle.
**Why I care:** A clear photo-to-sketch recipe that changes only the drawing, not the scene — useful when you want a magazine-sketch look with restrained color and leftover paper. Related to the [ink-sketch diptych prompt](#ink-sketch-diptych-prompt-极简手绘双联海报), which also needs an input photo and uses hand-drawn ink plus paper white, but outputs a photo-above / sketch-below split instead of a full-frame restyle.
**Notes:** Needs an input photo. Full prompt is in the [continuation](https://www.threads.com/@myu_prompt_ai/post/DfuAj-cmE0w). No model, tool, or license is stated. Threads labels the post as AI content. Not tested.

<details>
<summary>Full prompt</summary>

```
添付した写真をもとに、細い手描き線と、かすれた色面を組み合わせた、おしゃれな雑誌のファッションスケッチ風イラストにしてください。

【写真の反映】
写真に写っている主な被写体、構図、撮影アングル、ポーズ、位置関係を残してください。
人物の髪型や服装、小物、建物などの特徴を生かし、細部を整理して描いてください。
写真の内容を別の人物や場所に置き換えず、描き方だけを変えてください。

【線のタッチ】
細い黒のペンで、さらさらと軽く描いたような線。
少し揺れたり、途切れたり、重なったりする、自然な手描きのラフさを残してください。
輪郭をすべてきっちり閉じず、描き込む部分と省略する部分に差をつけてください。
均一なデジタル線や、太く可愛い漫画風の線にはしないでください。

【色と質感】
白い紙を大きく残しながら、必要な部分だけに色を置いてください。
色塗りはマットで平面的に。ドライブラシや色鉛筆、パステルを思わせる、細かなかすれと塗り残しを加えてください。
輪郭線から色がわずかにはみ出したり、線の内側に白い隙間が残ったりする、気負わない仕上がり。
写真の主な色を生かしつつ色数を絞り、印象的な色をアクセントにしてください。
立体的な陰影や滑らかなグラデーションは控えてください。

【人物が写っている場合】
大人っぽく、すっきりしたファッションイラストのバランス。
顔は細い線で簡潔に描き、目・鼻・口を描き込みすぎないでください。
肌は淡いピンクベージュ。髪は大きな色のまとまりで表現し、ところどころに白い抜けを残してください。
服のしわや柄は、特徴が伝わる最小限の線で描いてください。

【背景と余白】
背景は白を基調にし、写真の背景にある建物や家具、風景を、薄いグレーのラフな線で簡潔に描いてください。
背景全体を塗りつぶさず、主役の後ろの一部分にだけ、幅広いブラシでさっと塗ったような色面を入れてください。
色面の端は不規則にかすれさせ、白い余白へ自然につなげてください。
背景の情報量を減らし、主役の周囲には余白を十分に残してください。

【仕上がり】
軽やかで洗練された、手描きのエディトリアルイラスト。
描き込みすぎず、線と色と白い余白のバランスを大切にしてください。
写実的な描写、3D、アニメ調、強い光沢、過剰な水彩のにじみは避けてください。
文字、ロゴ、枠、スマートフォンの画面表示や操作ボタンは追加しないでください。
3:4で生成してください。
```

</details>

<p>
  <img src="assets/image-generation/myu-fashion-sketch-1.webp" width="155" alt="Fashion-sketch of a snowy street with Tokyo Tower, lit trees, and a blue-gray brush-marked sky">
  <img src="assets/image-generation/myu-fashion-sketch-2.webp" width="155" alt="Fashion-sketch of a Christmas market in front of a red-brick warehouse, a lit tree, stalls, and a city skyline">
  <img src="assets/image-generation/myu-fashion-sketch-3.webp" width="155" alt="Fashion-sketch of a lit Christmas tree and wrapped gifts in front of a snowy bay window">
  <img src="assets/image-generation/myu-fashion-sketch-4.webp" width="155" alt="Fashion-sketch of a red-brick station building with pedestrians and a blue brush-marked sky">
  <img src="assets/image-generation/myu-fashion-sketch-5.webp" width="155" alt="Fashion-sketch of a large lit outdoor Christmas tree in a red planter in a city plaza, with pedestrians">
</p>

<sub>All 5 images from [@myu_prompt_ai's post](https://www.threads.com/@myu_prompt_ai/post/DfuAkGrGAgw).</sub>

### [Ink-sketch diptych prompt (极简手绘双联海报)](https://www.threads.com/@aweniai/post/Dfo48mkE_xk)
`status: watching` · `tags: prompt, photo-to-poster, diptych, ink, watercolor, sketch, side-by-side` · added 2026-11

A prompt by 阿文AI实战笔记 (@aweniai), posted as "Day 73 墨线轻舞纸间" and titled 阿文提示词 V2.0｜极简手绘双联海报. It turns an input photo into a 3:4 vertical diptych: the original photograph on the top half, and a hand-drawn ink sketch with light watercolor on off-white textured paper below, plus a few small thematic doodles.
**Why I care:** Another clean photo-above / stylized-below comparison, close in structure to the [paper collage comparison](#paper-collage-comparison-prompt-碎片拼貼) but with trembling ink lines, dry-brush washes, and lots of paper white instead of torn collage.
**Notes:** Needs an input photo. No model or tool is stated. The prompt includes a built-in handwritten credit, "Prompt by @阿文AI实战笔记", kept as written. Full prompt is in the same-author [quote](https://www.threads.com/@aweniai/post/Dfo5AXyEwa5) and [continuation](https://www.threads.com/@aweniai/post/Dfo5FhUE8Ld). The author also links [jevailab.com](https://jevailab.com/), whose site describes itself as a creative AI image workspace for turning a photo or prompt into a poster. Not tested.

<details>
<summary>Full prompt</summary>

```
阿文提示词 V2.0｜极简手绘双联海报
将照片制成3:4竖版，上下严格各占50%。上半保留原始摄影、构图与光影，无文字。下半为米白粗纹纸，主体转为水平居中的速写插画，高度占75%–82%。
墨线自然颤动、粗细不均、断裂重叠，局部淡彩干刷，大量留白。周围点缀3–5个主题小涂鸦，底部少量干刷笔触。
留白处用浅灰褐色小号手写“Prompt by @阿文AI实战笔记”，无底色。拒绝矢量线条与繁杂装饰。
```

</details>

<p>
  <img src="assets/image-generation/ink-sketch-diptych-1.webp" width="155" alt="Woman in a wide hat and striped pants carrying a white bouquet against a red wall, photo above and ink sketch below">
  <img src="assets/image-generation/ink-sketch-diptych-2.webp" width="155" alt="Person in a green striped dress holding a newspaper that says ARE YOU READY?, photo above and ink sketch below">
  <img src="assets/image-generation/ink-sketch-diptych-3.webp" width="155" alt="Four people crossing a street with flower bouquets hiding their faces, photo above and ink sketch below">
  <img src="assets/image-generation/ink-sketch-diptych-4.webp" width="155" alt="Person on a beach holding a red paper boat in front of their face, photo above and ink sketch below">
</p>

<sub>All 4 images from [@aweniai's post](https://www.threads.com/@aweniai/post/Dfo48mkE_xk).</sub>

### [Dark Studio Portrait Prompt](https://www.threads.com/@agverse__/post/Dfm_EGbjRgo)
`status: watching` · `tags: prompt, photo-to-portrait, monochrome, studio, editorial, face-reference, cinematic` · added 2026-11

A structured prompt by Ashish | AGverse (@agverse__), posted as "Dark Studio Portrait Prompt" and named `AGverse_Classic_Monochrome_Cinematic_Portrait_v1`. It is meant to recreate a supplied black-and-white reference portrait's composition, lighting, and atmosphere while replacing the original subject with the person in the user's identity photo, so it needs both a style reference image and an identity photograph. The examples are tight head-and-shoulders monochrome studio portraits on a dark ground, with formal tailoring and strong rim light.
**Why I care:** A detailed identity-lock plus style-lock recipe for classic black-and-white editorial studio portraits: two references, explicit lighting and wardrobe, and a 3:4 head-and-shoulders frame.
**Notes:** The full prompt begins in the main post and continues across 16 author continuations. It is written as JSON-like text and is included below as posted; the syntax is incomplete or invalid and has not been repaired. No model, tool, or license is stated. The author mentions Instagram but gives no URL (not linked here). Not tested.

<details>
<summary>Full prompt</summary>

```
PROMPT⬇️ "AGverse_Classic_Monochrome_Cinematic_Portrait_v1", "purpose": "Recreate the exact visual aesthetic, portrait composition, lighting direction, tonal contrast, styling, and photographic atmosphere of the supplied black-and-white reference image while completely replacing the original subject with the person in the user's identity reference photograph.", "reference_image": {

"role": "Visual style and composition reference", "instructions": [ "Use the supplied monochrome portrait strictly as the visual reference.", "Reproduce its camera framing, portrait orientation, subject positioning, head angle, facial presentation, lighting direction, background, tonal range, contrast, and photographic atmosphere.", "Do not reproduce the original person's identity.", "Do not copy the original person's facial features." ] }, "identity_reference": {

"role": "Primary identity source", "instructions": [ "Use the user's uploaded personal photograph as the exclusive identity reference.", "Replace the reference subject entirely with the person from the identity photograph.", "Preserve the user's actual facial identity with maximum accuracy.", "Maintain original facial proportions, face shape, jawline, cheekbones, eyes, eyebrows, nose, lips, ears, skin texture, hairline, and other distinctive facial characteristics.",

"Preserve natural skin details, pores, asymmetries, and realistic facial anatomy.", "Do not beautify, redesign, idealize, reshape, or artificially modify the user's face.", "Do not blend the user's face with the reference subject's facial characteristics.", "The final image must unmistakably represent the person in the identity reference." ] }, "composition": { "format": "Vertical portrait", "aspect_ratio": "3:4", "resolution": "1152x1536",

"shot_type": "Tight cinematic head-and-shoulders studio portrait", "camera_angle": "Straight-on eye-level perspective", "framing": "Centered symmetrical composition", "subject_position": "Precisely centered horizontally", "head_position": "Upright, facing directly toward the camera", "eye_direction": "Direct eye contact with the camera", "crop": "Top of hair to upper chest, with both shoulders visible", "headroom": "Moderate negative space above the hairstyle",

"perspective": "Natural portrait perspective without facial distortion" }, "pose_and_expression": { "body_position": "Standing or seated upright, shoulders naturally squared toward the camera", "head_orientation": "Facing directly forward", "facial_expression": "Calm, confident, composed, and subtly serious", "eyes": "Relaxed, naturally focused direct gaze", "mouth": "Closed lips with a neutral expression", "overall_presence": "Understated elegance, timeless sophistication, quiet confidence" },

"wardrobe_and_styling": { "outfit": "Classic tailored black formal suit", "jacket": "Premium black suit jacket with structured shoulders and elegant lapels", "shirt": "Clean white formal dress shirt with a pointed collar", "tie": "Minimalist solid black necktie, neatly knotted", "styling": "Timeless formal menswear", "fabric_details": "Realistic tailoring, subtle fabric texture, natural folds", "accessories": "No unnecessary accessories" }, "hairstyle": {

"direction": "Preserve the hairstyle from the user's identity photograph wherever possible", "texture": "Natural individual hair strands and realistic volume", "finish": "Authentic, slightly textured photographic appearance", "restriction": "Do not automatically copy the reference subject's hairstyle if it conflicts with the user's actual hairstyle." }, "lighting": { "style": "Professional dramatic monochrome studio lighting", "key_light": "Soft but directional frontal studio illumination",

"rim_light": "Strong controlled backlight from the upper rear side, creating luminous highlights around the hair and shoulders", "fill_light": "Subtle fill to retain facial detail without flattening shadows", "shadow_structure": "Deep cinematic shadows around the sides of the face, neck, and suit", "highlight_control": "Preserve detail in bright facial highlights and white shirt", "background_separation": "Distinct luminous hair edges against the dark background",

"overall_effect": "High-end black-and-white editorial portrait photography" }, "background": { "type": "Seamless professional studio background", "color": "Deep charcoal black", "texture": "Smooth, subtle tonal gradient", "lighting": "Very subtle background illumination behind the head", "distractions": "Absolutely none", "environment": "Minimalist dark photographic studio" }, "color_grading": { "color_mode": "Pure black and white monochrome", "tonal_style": "Rich cinematic grayscale",

"blacks": "Deep, rich blacks without losing important details", "whites": "Clean, controlled luminous whites", "midtones": "Detailed natural gray tonal transitions", "contrast": "Strong but carefully balanced high contrast", "skin_tones": "Natural grayscale skin rendering", "grain": "Very subtle fine photographic film grain", "finish": "Timeless fine-art editorial monochrome photography" }, "camera_and_photography": { "photography_style": "Luxury editorial studio portrait",

"lens": "85mm portrait lens", "aperture": "f/2.8", "focus": "Extremely sharp focus on both eyes and facial features", "depth_of_field": "Shallow but natural depth of field", "image_quality": "Ultra-realistic professional photographic detail", "dynamic_range": "High dynamic range with controlled highlights and deep shadows", "retouching": "Minimal professional retouching while retaining authentic skin texture" }, "visual_aesthetic": {

"mood": "Mysterious, sophisticated, timeless, cinematic, elegant", "genre": "Classic black-and-white fashion editorial", "inspiration": "Luxury men's fashion magazine portrait photography", "realism": "Photorealistic", "texture": "Authentic photographic detail", "presentation": "Minimalist, refined, premium studio portrait" }, "strict_removal_instructions": { "typography": "Do not include any text, lettering, captions, titles, typography, watermarks, logos, signatures, or written elements.",

"ui_elements": "Do not include interface elements, buttons, icons, borders, frames, overlays, social media elements, or graphic design components.", "graphic_design": "No poster layout, no decorative graphics, no text overlays.", "final_output": "A clean, uninterrupted, full-frame photographic portrait only." }, "negative_prompt": [ "Different identity", "Face swapping artifacts", "Altered facial proportions", "Artificial facial symmetry", "Unnatural skin smoothing", "Plastic skin",

"Beauty filters", "CGI appearance", "3D rendering", "Illustration", "Cartoon", "Anime", "Color photography", "Colored lighting", "Overexposed forehead", "Crushed facial shadows", "Blurred eyes", "Soft facial details", "Distorted anatomy", "Asymmetrical eyes caused by generation errors", "Extra facial features", "Unnatural hair", "Unrealistic suit fabric", "Busy background", "Visible studio equipment", "Typography", "Text", "Watermarks", "Logos", "UI elements", "Borders", "Frames", "Collage",

"Poster graphics" ], "final_execution": { "priority_1": "Maximum preservation of the user's actual facial identity.", "priority_2": "Reproduce the reference composition, framing, pose, and visual aesthetic.", "priority_3": "Match the dramatic monochrome studio lighting and tonal contrast.", "priority_4": "Reproduce the formal black suit, white shirt, and black tie styling.", "priority_5": "Remove all typography, graphic overlays, and interface elements.",

"output_requirement": "Generate one ultra-realistic, premium-quality black-and-white studio portrait that looks like a professionally photographed version of the user in the supplied reference's visual style."
```

</details>

<p>
  <img src="assets/image-generation/monochrome-studio-portrait-1.webp" width="155" alt="Cover still: monochrome studio portrait of a curly-haired man in a suit, DARK STUDIO PORTRAIT PROMPT typography">
  <img src="assets/image-generation/monochrome-studio-portrait-2.webp" width="155" alt="Monochrome studio portrait of a man in narrow sunglasses, dark suit and tie">
  <img src="assets/image-generation/monochrome-studio-portrait-3.webp" width="155" alt="Monochrome studio portrait of a man with a goatee in a dark suit and tie">
  <img src="assets/image-generation/monochrome-studio-portrait-4.webp" width="155" alt="Monochrome studio portrait of a man in a dark open-collar shirt and jacket">
  <img src="assets/image-generation/monochrome-studio-portrait-5.webp" width="155" alt="Monochrome studio portrait of a man in a dark suit, white shirt, and tie">
</p>

<sub>First 5 of 8 images from [@agverse__'s post](https://www.threads.com/@agverse__/post/Dfm_EGbjRgo).</sub>

### [CR7 poster prompt](https://www.threads.com/@afzanhilmi/post/Dfmu5UPn7GW)
`status: watching` · `tags: prompt, midjourney, sref, poster, sports, typography` · added 2026-11

A Midjourney poster prompt by Afzan | AI Creative Director (@afzanhilmi), posted as "CR7 | The Collection 🐐": a modern full-body celebration poster of Cristiano Ronaldo in a Portugal kit on a clean background, with particle breakup and a limited colour glow. The third still labels the tool as "4:5 | Midjourney" and prints the reusable prompt, including `--sref` style codes and `--v 8.2`.
**Why I care:** A complete sports-poster recipe where the `--sref` stack does most of the look — useful if you want that dissolving full-body figure on a pale field, and a reminder that the subject here is a real public figure.
**Notes:** The prompt depicts a real public figure (Cristiano Ronaldo). Midjourney is attributed from the author's image overlay; `--v 8.2` is written as it appears in the prompt, not independently verified as a current version. The `--sref` codes drive the look. Spelling in the prompt (e.g. CHRISTIANO, SUITE) is kept as written. The final still of the carousel says "Prompts available on my Telegram channel" but gives no URL; only the one prompt shown in the post is included here. Same creator as the [BURNT MOTION sref set](#burnt-motion-sref-set). Not tested.

<details>
<summary>Full prompt</summary>

```
MODERN POSTER OF CHRISTIANO RONALDO IN PORTUGAL SUITE IN CELEBRATION POSE, CLEAN
BACKGROUND, FULL BODY --CHAOS 15 --AR 4:5 --SREF 2405248426 12133245 3433999548
3520654377 96937294 1444598803 --SW 300 --STYLIZE 300 --HD --V 8.2
```

</details>

<p>
  <img src="assets/image-generation/cr7-poster-1.webp" width="155" alt="Cover still: celebrating figure in a red 7 kit, PROMPT CR7 POSTER typography">
  <img src="assets/image-generation/cr7-poster-2.webp" width="155" alt="Celebration pose in a red kit with particle breakup and red glow">
  <img src="assets/image-generation/cr7-poster-3.webp" width="155" alt="Same pose with the Midjourney prompt overlay">
  <img src="assets/image-generation/cr7-poster-4.webp" width="155" alt="Full-body celebration in a red kit on a pale background">
  <img src="assets/image-generation/cr7-poster-5.webp" width="155" alt="Leaping figure in a white kit with blue-orange particle glow">
</p>

<sub>First 5 of 15 images from [@afzanhilmi's post](https://www.threads.com/@afzanhilmi/post/Dfmu5UPn7GW).</sub>

### [Cubist minimalist portrait prompt](https://www.threads.com/@anggadaras1908/post/DfkS8womdzl)
`status: watching` · `tags: prompt, photo-to-portrait, cubist, vector, minimal, editorial` · added 2026-11

A prompt by 💙Angga Nerazzurri💙 (@anggadaras1908) that turns an attached photo of a person into a 3:4 "Picasso meets minimalism" neo-expressive cubist vector portrait on a deep matte black background, with flat color blocks, simplified features, and fashion-illustration styling. The source post text is just "Slepp."
**Why I care:** A compact recipe for stylized, print-ready cubist portraits from a real face — useful when you want icon-like faces with limited color and poster texture rather than photorealism.
**Notes:** Needs a reference photo ("the person shown in the attached image"). No model or tool is stated. The prompt tail includes the name "Angga", the line "THE SAME VIBE IN A DIFFERENT PLACE", and ♡ — these appear to be personalized caption text you can replace; the prompt is kept verbatim below. Full prompt is in the [continuation](https://www.threads.com/@anggadaras1908/post/DfkS8riGee2). Not tested.

<details>
<summary>Full prompt</summary>

```
Create a playful, neo-expressive, cubist minimalist vector illustration

of the person shown in the attached image. The style is "Picasso meets minimalism," inspired by stylish fashion magazines and playful modern art. Highly simplified and exaggerated facial features with large, abstract eyes, flat eye shapes, minimal black dots or single curved lines, a lack of realistic iris detail, a lack of eyelashes, and highly simplified facial details. A small, abstract nose drawn with a single, short, angular line. A small, single lip line, a small, soft geometric mouth shape, minimal signs of expression, and a lack of realistic mouth anatomy. Slightly rounded, dreamy, innocent, playful cheeks, asymmetrical, elongated, and elegant proportions, a simplified geometric facial plan, stylized angular hair shapes, subtle cartoon elements, and childish artistic distortions. Use clean, scalable vector shapes, flat color blocks, bold, primitive contour lines, and sharp Bézier curves. Abstract compositions with polygons, minimalist imagery, handcrafted quality, expressive use of white space, abstract faces in an icon style, a lack of realistic images, and 2D facial symbols. Subtle overlapping oil paint textures, the rough accents of a handmade suit, careless handwritten notes, visible pigment textures, and the feel of a silk-screened poster have been added.

A vibrant and limited color palette with a deep matte black background. Premium edition composition, modern fashion illustration, stylish and cute, vector art, print-ready.

Angga

THE SAME VIBE IN A DIFFERENT PLACE

♡

The aspect ratio is 3:4.
```

</details>

<p>
  <img src="assets/image-generation/cubist-portrait-1.webp" width="155" alt="Cubist portrait of a man in black with Angga signature, crown and heart doodles">
  <img src="assets/image-generation/cubist-portrait-2.webp" width="155" alt="Cubist portrait of a woman labeled Novita, with THE SAME VIBE IN A DIFFERENT PLACE">
  <img src="assets/image-generation/cubist-portrait-3.webp" width="155" alt="Cubist portrait of a man in a beanie and yellow glasses labeled Angga">
</p>

<sub>All 3 images from [@anggadaras1908's post](https://www.threads.com/@anggadaras1908/post/DfkS8womdzl).</sub>

### [Torn-paper print poster prompt (把照片撕成一幅畫)](https://www.threads.com/@jenniferzhao08/post/DfjpgkHm-II)
`status: watching` · `tags: prompt, photo-to-poster, collage, torn-paper, typography, side-by-side` · added 2026-11

A prompt by Jennifer (@jenniferzhao08) that turns an uploaded photo into a 3:4 vertical comparison poster: the original photograph on the top half, and a small hand-torn paper-print collage of the same scene on a warm ivory field below, with a two-line English caption under the collage.
**Why I care:** Compared with her earlier [paper collage comparison](#paper-collage-comparison-prompt-碎片拼貼), this version keeps the collage small and centered, builds it from a few flat torn color papers sampled from the photo, and adds a short typeset caption — more like a print on a sheet of paper than a full-bleed collage panel.
**Notes:** Needs an uploaded photo. Top half keeps the original composition, light, and color (minimal proportional crop only if needed). Bottom half is warm ivory; the torn-paper group is capped at 45% of that panel's width and 50% of its height, with generous paper-white above and below. No model or tool is stated. Full prompt is in the [continuation](https://www.threads.com/@jenniferzhao08/post/DfjphMtG7O2) (in Chinese). Same creator as the [hand-drawn manga comparison poster](#hand-drawn-manga-comparison-poster-prompt). Not tested.

<details>
<summary>Full prompt</summary>

```
根据上传的照片，制作一张 3:4 竖版「原照片 × 手撕纸版画」对照海报。以整张海报的水平中线分为上下两幅，两幅等宽等高，边缘对齐并直接拼接。 上半幅直接使用原照片，保留原有构图、光线、色彩和摄影细节。需要适配画幅时，只做最小幅度的等比裁切，优先保留主要主体、关键动作和互动关系。 下半幅铺满暖象牙色纸，在纸面中央放一组小幅撕纸版画。将主体、陪衬纸片和所有露出的撕边作为一个整体等比缩放。整组拼贴的宽度不超过下半幅宽度的 45%，高度不超过下半幅高度的 50%。以先达到的上限为准，即使竖长主体两侧仍有大量空白，也保持小画幅。拼贴最上缘与上下拼接处之间，留出至少约五分之一下半幅高度的连续纸白。先确定拼贴尺寸和位置，再排题字。 从原照中选出最能辨认这一幕的主体和关键景物，保留它们的姿态、朝向、相对尺度、遮挡和互动。人物、动物或静物近景，保留有辨识度的剪影、神态和特征色，环境只留与动作直接相关的一小部分，例如脚下的台阶、手中的物件或托住主体的家具边缘。风景与建筑照，用少数大纸片保留决定构图的岸线、山脊、建筑结构或明暗分界。原照中的小人物、船只等保持相对尺度和位置。其余区域露出干净的底纸。 从原照提取两到四种代表色，用少量手撕色纸直接拼出形体。用大纸片建立主体轮廓，再把花纹、衣服、结构转折和前景物件作为独立纸片局部叠上去。上层纸片压住下层的一角，让底层从侧面或断口露出。用少量小纸片点出眼睛、手势或标志性细节。色面平整哑光，靠纸片的大小、方向和搭接表现层次。 在两三处主要接缝清楚露出细窄的浅色纸芯、短纤维和长短不一的撕裂断口，其余纸边自然贴合。各块纸片沿自身轮廓在不同位置收尾，让底纸从两侧和景物之间自然伸入。避免把整组拼贴收成四边齐整的矩形，也避免均匀白边、厚重投影、写实渐变和密集刻线。 在整组拼贴的最低点下方留一小段纸白，再排两行小号深灰色衬线英文。两行左对齐，文字左缘与拼贴左缘对齐，完整放在拼贴下方。根据原照自动写一句简短、具体的英文观察，在自然停顿处换行。若提供指定文案，逐字使用。题字下方继续留出宽裕的纸白。 只输出一张完整的上下对照海报。无分隔线、拼接间隙、外框、水印、账号或额外文字。
```

</details>

<p>
  <img src="assets/image-generation/torn-paper-poster-1.webp" width="155" alt="Riders on white horses crest a blue hill, photo above and torn-paper collage below">
  <img src="assets/image-generation/torn-paper-poster-2.webp" width="155" alt="Orange cat looking down, photo above and torn-paper collage below">
  <img src="assets/image-generation/torn-paper-poster-3.webp" width="155" alt="Blue fabric river through green hills, photo above and torn-paper collage below">
  <img src="assets/image-generation/torn-paper-poster-4.webp" width="155" alt="Winged portrait in a striped wrap, photo above and torn-paper collage below">
</p>

<sub>All 4 images from [@jenniferzhao08's post](https://www.threads.com/@jenniferzhao08/post/DfjpgkHm-II).</sub>

### [Dune Scarlet](https://www.threads.com/@wwni_y/post/DfeISn0oEES)
`status: watching` · `tags: prompt, photo-to-portrait, desert, scarlet, selfie, face-reference, editorial` · added 2026-11

A face-reference selfie prompt set by @wwni_y titled "Dune Scarlet": scarlet-red hooded draped fabric against golden sand dunes under a bright blue sky, high-angle chest-up framing. Separate female and male prompt variants.
**Why I care:** Clear face-lock language ("exact facial features preserved from reference") plus a strong costume-and-landscape recipe — useful when you want identity held from a reference while swapping outfit and setting.
**Notes:** Requires a face reference image. Model/tool not stated in the post text; the first still visibly overlays the text "NB2PRO/GPT" and "BY NIA" (shown as written on the image, not treated as a confirmed model). Female prompt in [continuation](https://www.threads.com/@wwni_y/post/DfeId5voOoo); male prompt in [reply "here u go"](https://www.threads.com/@wwni_y/post/DfeJJcjoL6A). Post also includes a video (not watched). No license disclosed. Not tested.

<details>
<summary>Full prompt — female version</summary>

```
Hyper-realistic 8K RAW photo, high-angle shot looking slightly down, exact facial features preserved perfectly from reference. Sleek polished hair with clean center part, smoothly pulled back, natural shine, exact hair color. Makeup: soft matte warm neutral lips, natural laminated brows, subtle contour, flawless radiant skin. Flowing scarlet-red draped fabric, elegant hooded silhouette, modern cut-out, soft folds, premium drape. Large polished round silver earrings. Pose: relaxed, looking gently up toward the camera, one arm extended forward in selfie perspective, phone not visible. Background: sweeping high-angle view across vast golden sand dunes, endless desert landscape stretching far below, clear bright blue sky, smooth wind-rippled sand patterns. Lighting: bright warm overhead sunlight, soft natural glow, gentle shadows, vivid natural tones. Style: luxury editorial, ultra-sharp focus everywhere, no blur, photorealistic, Instagram aesthetic, chest-up framing, 3:4
```

</details>

<details>
<summary>Full prompt — male version</summary>

```
Hyper-realistic 8K RAW high-angle selfie, looking slightly down, exact facial features 100% preserved from male reference — eyes, bone structure, jawline, skin tone unchanged. Neat sleek polished hair, clean sharp center part, smoothly styled back, natural healthy shine, exact hair color. Grooming: natural defined brows, subtle facial contouring, clean matte skin, fresh natural finish, sharp jawline preserved. Outfit: elegant flowing deep crimson-red draped fabric, modern hooded silhouette, soft refined folds, clean structured cut-out at chest, premium lightweight fabric with soft natural drape — no earrings. Pose: looking gently up toward camera, one arm extended forward naturally, phone completely out of frame, relaxed confident posture. Background: sweeping high-angle vista across vast golden desert, endless smooth sand dunes stretching to horizon, clear cloudless bright blue sky, soft wind-formed sand ripples. Lighting: bright warm overhead sunlight, natural soft glow, gentle defined shadows, rich natural tones, no harsh glare. Style: modern masculine luxury editorial, ultra-sharp focus everywhere, zero blur, photorealistic, sophisticated minimalist aesthetic, chest-up framing, 3:4
```

</details>

<p>
  <img src="assets/image-generation/dune-scarlet-1.webp" width="155" alt="Cover still with Prompt overlay, scarlet hood, desert dunes">
  <img src="assets/image-generation/dune-scarlet-2.webp" width="200" alt="High-angle scarlet-hood selfie over golden dunes">
  <img src="assets/image-generation/dune-scarlet-3.webp" width="140" alt="Vertical scarlet desert portrait with silver earrings">
  <img src="assets/image-generation/dune-scarlet-4.webp" width="200" alt="Wide scarlet-hood selfie across rolling dunes">
  <img src="assets/image-generation/dune-scarlet-5.webp" width="140" alt="Close scarlet desert selfie under blue sky">
</p>

<sub>All 5 stills from [@wwni_y's post](https://www.threads.com/@wwni_y/post/DfeISn0oEES) (video not included).</sub>

### [Halftone poetic poster prompt](https://www.threads.com/@ammiamia_/post/DfgVj9dkq35)
`status: watching` · `tags: prompt, photo-to-poster, typography, halftone, retro, editorial` · added 2026-11

A prompt by @ammiamia_ that turns an uploaded photo into a 3:4 poetic printed poster: top-third silver-white negative space with short English lines, a huge high-contrast serif title word sampled from the photo's colors, and the subject rising through the letters with fine CMY-style circular halftone dots.
**Why I care:** Close cousin to the Chloe_Lai retro type poster, but without the ORIGINAL inset — denser print-halftone texture and explicit continuity between scene and whitespace. Strong editorial poster look from one photo.
**Notes:** Full prompt is in the [continuation](https://www.threads.com/@ammiamia_/post/DfgVkidksUo) (Traditional Chinese). Model not named. No license disclosed. Not tested. Same creator as the [knitted art toy prompt](#photo-to-knitted-art-toy-prompt).

<details>
<summary>Full prompt</summary>

```
請將我上傳的照片製作成一張高級印刷海報。先觀察照片，選擇最有辨識度、適合向上延伸的主體，保留原照片的關鍵場景、視角、姿態和主體關係，不隨意增添物件。上方約三分之一為乾淨的亮銀白紙色留白，放置兩段與照片情緒呼應的簡短英文詩句，使用克制的小號打字機字體。中部根據照片主題，自選一個簡短英文單詞，以橫跨畫面的巨大高對比襯線大寫字呈現。讓真實攝影主體從下方原場景自然向上延伸，穿過大字、遮擋部分筆畫，並明顯越過字頂進入亮銀白色留白。主體必須與原始場景保持連接、比例正常；優先調整文字位置和取景，不要拉長頭頸、扭曲身體或製造漂浮物。遮擋適量，保持單字清晰可讀。整張海報應為連續畫面。利用主體輪廓、光線、背景色與網點疏密，讓照片在字間及主體周圍自然銜接留白，避免上下矩形拼接、筆直橫切邊、摳圖白邊與生硬漸層。大字顏色從照片的花瓣、果實、枝葉、牆面、羽毛或水色中提取，與畫面主色協調且保持可讀對比，不固定使用藍色。小詩和細節標記採用同色系深色。在大字與風格化照片內部加入細密、清晰可見的圓形彩色印刷網點，青、洋紅、黃等墨點可輕微錯位，暗密亮疏。整體像復古雜誌的彩色半調印刷，而非普通雜訊或刮痕。整體克制、詩意，英文準確，無額外標題、新增浮水印或無關裝飾。
```

</details>

<p>
  <img src="assets/image-generation/halftone-poster-1.webp" width="155" alt="FLOAT poster with yellow chair in teal water">
  <img src="assets/image-generation/halftone-poster-2.webp" width="155" alt="DREAM poster with collage tree canopy and walking figure">
  <img src="assets/image-generation/halftone-poster-3.webp" width="155" alt="HOME poster with red-roof house, sheep, and sea">
  <img src="assets/image-generation/halftone-poster-4.webp" width="155" alt="JOURNEY poster with ferry seats looking out to sea">
</p>

<sub>All 4 images from [@ammiamia_'s post](https://www.threads.com/@ammiamia_/post/DfgVj9dkq35).</sub>

### [Ethereal human-animal composition prompt](https://www.threads.com/@p2nda/post/DfeTYCLmyDa)
`status: watching` · `tags: prompt, text-to-image, watercolor, ink, translucent, figure, animal` · added 2026-11

A template prompt by Edson Pires (@p2nda) for ethereal fine-art compositions: a human figure with an animal companion, both rendered in translucent ink washes and flowing silhouettes on luminous ivory paper. Slot in `[HUMAN]`, `[ANIMAL]`, `[SETTING]`, `[ACTION]`, `[OUTFIT]`, `[MOTIF]`, and `[COLORS]`.
**Why I care:** The prompt's palette ratios (65% ivory negative space, 20% transparent pigment, 10% charcoal silhouette, 5% gold light) and material vocabulary (organza, sheer silk, folded translucent paper) give specific control over the ethereal look. Embeds the creator's signature in the image.
**Notes:** Author states "Made with GPT image 2.6" (unverified model wording). No license visible. The [full prompt](https://www.threads.com/@p2nda/post/DfeTX6ymxqN) is in the continuation post. Same author as the later [Silent geometries prompt](#silent-geometries-prompt), a related human-and-animal template in a modernist geometric style instead of translucent ink washes. Not tested.

<details>
<summary>Full prompt</summary>

```
Ethereal contemporary fine-art composition featuring [HUMAN] accompanied by [ANIMAL] in [SETTING], [ACTION].

A single poetic vertical artwork built from delicate figurative silhouettes and large expanses of luminous warm-ivory paper. The human is recognizable through a few selectively defined facial features, an elegant profile, and a simplified flowing silhouette. The animal retains its essential species-specific features, rendered with the same restrained visual language.

Dress the human in [OUTFIT], suggested through soft shapes and translucent pigment rather than detailed tailoring.

The figures and environment gradually dissolve into broad overlapping sheets of transparent smoky ink, resembling weightless organza, sheer silk, and delicately folded translucent paper. Large fluid veils curl, fold, and overlap with visibly varying opacity, creating depth through transparency rather than conventional anatomical shading.

Include [MOTIF] as one small atmospheric environmental anchor, expressed through fine charcoal silhouettes, subtle reflections, or faint distant forms.

Strict harmonious palette: [COLORS]. Approximately 65% luminous ivory negative space, 20% transparent warm-neutral pigment, 10% concentrated charcoal-black silhouettes, and 5% glowing antique-gold light.

Precise aesthetic: diaphanous translucent layers, silky smoke-like gradients, softly feathered edges, occasional crisp folds, subtle watercolor diffusion, delicate dry-brush accents, extremely selective fine-line drawing, and sophisticated abstract composition.

The primary subject occupies a restrained portion of the composition, surrounded by generous breathing room. Concentrate visual detail in one focal area while allowing surrounding forms to fade naturally into the paper. A contemporary gallery-quality fusion of watercolor, translucent ink, and abstract layered-silk aesthetics.

Integrate the tiny handwritten signature "prompt by @p2nda" discreetly into scene. Single complete artwork. 4:5
```

</details>

<p>
  <img src="assets/image-generation/ethereal-1.webp" width="155" alt="Woman with braids and pig in sailor cap by dock">
  <img src="assets/image-generation/ethereal-2.webp" width="155" alt="Woman in golden robe with fox under acacia tree">
  <img src="assets/image-generation/ethereal-3.webp" width="155" alt="Person with glasses holding badger, window and teacup">
  <img src="assets/image-generation/ethereal-4.webp" width="155" alt="Woman with purple hair looking at small rodent on fabric">
  <img src="assets/image-generation/ethereal-5.webp" width="155" alt="Elderly man with owl by lakeside cabin">
</p>

<sub>First 5 of 8 images from [@p2nda's post](https://www.threads.com/@p2nda/post/DfeTYCLmyDa).</sub>

### [Anthropic Report Illustration Style skill](https://skillry.dev/skills/bs-anthropic-report-illustration)
`status: watching` · `tags: agent-skill, editorial, collage, geometric, illustration, paid` · added 2026-11

A paid agent skill by Yihui Dev (@yihui_indie) that generates illustrations in the Renaissance-printmaking/magazine editorial style seen on Anthropic's website: color-block collage, single objects on flat fields, and abstract geometric prints.
**Why I care:** A packaged style reference for blog headers, report covers, and editorial illustration. The skill handles the prompt engineering so you describe content, not technique.
**Notes:** $4.99 on Skillry (v1.0.3 as of 2026-11-07). Requires `FAL_KEY` for image generation or Codex image allowance; purchase does not include generation credits. Supports GPT Image, Nano Banana/Gemini Image. Not suited for photorealistic images, product shots, real-person portraits, or labeled charts/diagrams. Example invocation: `/bs-anthropic-report-illustration Create 8 square illustrations for a report on how AI agents learn to use tools.` Found via [Threads post](https://www.threads.com/@yihui_indie/post/DfbwcRoidTK) and [continuation](https://www.threads.com/@yihui_indie/post/DfbwdnoCR0p). No thumbnail saved (source is video only); not tested.

### [Retro type poster prompt (詩意復古海報)](https://www.threads.com/@lch1776244/post/DfQ91AxG-TO)
`status: watching` · `tags: prompt, photo-to-poster, typography, halftone, retro, editorial` · added 2026-11

A prompt by Chloe_Lai (@lch1776244) that transforms a reference photo into a 3:4 poetic retro printed poster with a huge one-word title and CMY halftone texture.
**Why I care:** The subject rises organically through and over the letters into the top whitespace, which creates depth without compositing. The small unedited reference inset proves the transformation while the halftone registration offset gives it authentic print feel.
**Notes:** Structure: top third warm white negative space with two short poetic English lines in small typewriter type; huge high-contrast uppercase serif title across middle, color sampled from photo, readable; main subject floats through letters without anatomical stretching or hard cutout edges; subtle CMY halftone dots with slight registration offset in title and stylized photo areas while real photographic textures retained; original uncropped reference inset in upper right (~15-18% width) with fine border labeled "ORIGINAL". No extra headings, watermarks, or mockup frames. The [full prompt](https://www.threads.com/@lch1776244/post/DfQ91vZm5qT) is in the continuation post (in Traditional Chinese). Model not named.

<p>
  <img src="assets/image-generation/retro-type-poster-1.webp" width="155" alt="HUSH poster with hibiscus flowers">
  <img src="assets/image-generation/retro-type-poster-2.webp" width="155" alt="DRIFT poster with white ducks on water">
  <img src="assets/image-generation/retro-type-poster-3.webp" width="155" alt="MUSE poster with woman in red headscarf">
  <img src="assets/image-generation/retro-type-poster-4.webp" width="155" alt="AWAKE poster with spring blossoms">
  <img src="assets/image-generation/retro-type-poster-5.webp" width="155" alt="GATHER poster with sunflower bouquet">
</p>

<sub>Examples from [@lch1776244's post](https://www.threads.com/@lch1776244/post/DfQ91AxG-TO).</sub>

### [Paper collage comparison prompt (碎片拼貼)](https://www.threads.com/@jenniferzhao08/post/DfWtGonGy09)
`status: watching` · `tags: prompt, photo-to-poster, collage, indie-magazine, paper-texture, side-by-side` · added 2026-11

A prompt by Jennifer (@jenniferzhao08) that creates a vertical before/after image: the original photo on top, and a muted poetic paper collage version of the same scene below.
**Why I care:** The collage panel distills the scene into torn grayscale photo fragments on warm ivory paper, with photocopy texture and faded halftone. Subjects stay coherent while scenery simplifies into atmospheric shapes.
**Notes:** Structure: two vertically stacked equal-size panels touching without gaps, borders, or labels; top preserves whole reference image and aspect; bottom translates same scene to indie-magazine paper collage. Keep number, identity, poses, gaze, interactions and key objects of people/subjects. Place related subjects as coherent group (25-35% of lower panel) center-low with generous warm ivory negative space. Simplify scenery into a few grayscale photo fragments with paper fibers, faded halftone, misaligned ink, and small pale sage accent. Faces, hands, and contact points stay coherent; subtle torn edges elsewhere. Matte flat scan, diffuse light; no added text, watermarks, arbitrary objects, or heavy distress. The [full prompt](https://www.threads.com/@jenniferzhao08/post/DfWtHWiG7kr) is in the continuation post (in Traditional Chinese). Model not named.

<p>
  <img src="assets/image-generation/collage-poster-1.webp" width="170" alt="Seaside house with moon, photo above and paper collage below">
  <img src="assets/image-generation/collage-poster-2.webp" width="170" alt="Camel riders on ridged dunes, photo above and paper collage below">
  <img src="assets/image-generation/collage-poster-3.webp" width="170" alt="Eye with tear bag labeled EMOTIONAL BAGGAGE, photo above and paper collage below">
  <img src="assets/image-generation/collage-poster-4.webp" width="170" alt="Japanese street with Mt. Fuji, photo above and paper collage below">
</p>

<sub>Examples from [@jenniferzhao08's post](https://www.threads.com/@jenniferzhao08/post/DfWtGonGy09).</sub>

### [BURNT MOTION sref set](https://www.threads.com/@afzanhilmi/post/DfYtoD4nyks)
`status: watching` · `tags: sref, midjourney, portrait, motion-blur, cinematic, editorial, fashion` · added 2026-11

A Midjourney style-reference set by Afzan | AI Creative Director (@afzanhilmi) for cinematic editorial portraits with selective motion blur: a sharp, centered subject surrounded by streaking pedestrian silhouettes in warm orange and cool blue-grey tones.
**Why I care:** The effect isolates the subject dramatically without compositing. The look blends fashion editorial with street photography, and the color grade (crushed blacks, cyan shadows, neutral skin) gives it a campaign-ready feel.
**Notes:** Uses three `--sref` codes together: `2576855236 4219424500 2971543141`. Source-reported parameters: `--ar 4:5 --stylize 400 --hd --v 8.2`. These are untested and may not all apply to current Midjourney versions. Example prompt structure (not the creator's verbatim text): `editorial portrait of [subject], center frame, eye contact, stoic expression, black hoodie, motion-blurred pedestrians as dark silhouettes, charcoal fog background, soft rim light, 85mm f/1.2, anamorphic --ar 4:5 --sref 2576855236 4219424500 2971543141 --stylize 400`.

<p>
  <img src="assets/image-generation/burnt-motion-1.webp" width="155" alt="Cover slide with PROMPT and BURNT MOTION branding">
  <img src="assets/image-generation/burnt-motion-2.webp" width="155" alt="Hooded model with orange motion streaks">
  <img src="assets/image-generation/burnt-motion-3.webp" width="155" alt="Portrait with prompt and parameters overlay">
  <img src="assets/image-generation/burnt-motion-4.webp" width="155" alt="Hooded model profile with orange blur">
  <img src="assets/image-generation/burnt-motion-5.webp" width="155" alt="Hooded model with blurred orange foreground">
</p>

<sub>First 5 of 9 source images from [@afzanhilmi's post](https://www.threads.com/@afzanhilmi/post/DfYtoD4nyks).</sub>

### [Loose Watercolor Drift prompt](https://www.threads.com/@azed_ai/post/DfMlPyrmyfP)
`status: watching` · `tags: prompt, text-to-image, watercolor, wet-on-wet, minimal, short-prompt` · added 2026-11

A one-line text-to-image prompt by Amira Zairi (@azed_ai) that paints any subject as a loose watercolor wash, with big brushstrokes, bleeding pigment, and no outlines on a white background.
**Why I care:** It's a template with a single slot for the subject, and it reaches the look by removing things: little detail, simple forms, no linework. The figure dissolves into paint at the edges, so the empty paper does a lot of the work.
**Notes:** Swap in a subject and paste the prompt. Unlike the photo-to-poster prompts here, it needs no upload. The post doesn't say which image model it was made for. The full prompt is in the post (in English).

<p>
  <img src="assets/image-generation/watercolor-drift-1.webp" width="170" alt="Robed figure with a staff in teal watercolor">
  <img src="assets/image-generation/watercolor-drift-2.webp" width="170" alt="Woman in a kimono with a fan in loose watercolor">
  <img src="assets/image-generation/watercolor-drift-3.webp" width="170" alt="Ballerina in red watercolor">
  <img src="assets/image-generation/watercolor-drift-4.webp" width="170" alt="Galloping horse in indigo watercolor">
</p>

<sub>AI-generated examples from @azed_ai's post.</sub>

### [Geometric deconstruction poster prompt](https://www.threads.com/@inkacalinka/post/DdDHrkclL7P)
`status: watching` · `tags: prompt, photo-to-poster, geometric, cut-paper, modernist, editorial` · added 2026-11

A prompt by michelle (@inkacalinka) that rebuilds the subject of a photo from large cut-paper blocks in a soft modernist palette, with subtle print texture and lots of empty space.
**Why I care:** It pushes for fewer, larger shapes and warns against tiny fragments, which helps the subject stay recognizable. It also gives separate guidance for people, buildings, and other subjects.
**Notes:** Upload a photo and paste the prompt. Compared with the other geometric prompts here, it's the most blocky and collage-like. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in English).

<p>
  <img src="assets/image-generation/block-geometric-1.webp" width="190" alt="Winged figures in cut-paper blocks">
  <img src="assets/image-generation/block-geometric-2.webp" width="190" alt="Cave Buddhas in cut-paper blocks">
  <img src="assets/image-generation/block-geometric-3.webp" width="190" alt="Two figures on grass in cut-paper blocks">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Journal collage poster prompt](https://www.threads.com/@inkacalinka/post/DdTeQxvm6F7)
`status: watching` · `tags: prompt, photo-to-poster, collage, scrapbook, die-cut, short-prompt` · added 2026-11

A short prompt by michelle (@inkacalinka) that cuts the subject out of a photo and places it on a handmade scrapbook page, with a sticker-style border, colored paper panels, torn notes, and small doodles.
**Why I care:** It breaks the page into five numbered layers: subject, outline, scenery, base, and notes. That makes it easy to read, and easy to edit one layer at a time.
**Notes:** Upload a photo and paste the prompt. The handwritten phrases tend to repeat between images, so edit them if you make a set. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in English).

<p>
  <img src="assets/image-generation/paper-collage-1.webp" width="190" alt="Cat in a bucket hat on a scrapbook page">
  <img src="assets/image-generation/paper-collage-2.webp" width="190" alt="Cat in a frog hat on a scrapbook page">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Hard-edged geometric poster prompt](https://www.threads.com/@inkacalinka/post/DdYqN5tG9E9)
`status: watching` · `tags: prompt, photo-to-poster, geometric, flat, risograph, editorial` · added 2026-11

A prompt by michelle (@inkacalinka) that redraws a photo below itself as hard-edged flat art made of triangles, rectangles, and arcs, with a palette of 5 to 6 colors from the photo and small archival-style type.
**Why I care:** It explains how small the type should stay, which is the part most poster prompts get wrong. About 60% of the artwork is kept as empty paper, so it feels calm rather than busy.
**Notes:** Upload a photo and paste the prompt. It suits structured subjects like buildings and street scenes, and it can also handle pets. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in English).

<p>
  <img src="assets/image-generation/hard-geometric-1.webp" width="170" alt="Traffic light flower planter in flat geometric art">
  <img src="assets/image-generation/hard-geometric-2.webp" width="170" alt="Venice in flat geometric art">
  <img src="assets/image-generation/hard-geometric-3.webp" width="170" alt="Ginkgo street in flat geometric art">
  <img src="assets/image-generation/hard-geometric-4.webp" width="170" alt="Alpine village in flat geometric art">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Second World photo poster prompt](https://www.threads.com/@inkacalinka/post/Ddqm8Alm9e1)
`status: watching` · `tags: prompt, photo-to-poster, concept, line-art, visual-metaphor, reusable-template` · added 2026-11

A prompt by michelle (@inkacalinka) that extends a photo into blank paper with thin black line drawings: a coffee pour becomes a river, or a beach umbrella's shade becomes a tiny pool.
**Why I care:** This is the smartest one in the set. Instead of giving a style, it tells the model to find one visual structure in the photo and ask what it would become if you could touch or use it, so every result has its own idea.
**Notes:** Upload a photo and paste the prompt. It works best on photos with a clear structure, such as water, roads, or light. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in English).

<p>
  <img src="assets/image-generation/second-world-1.webp" width="190" alt="Beach umbrella with its shade drawn as a tiny pool">
  <img src="assets/image-generation/second-world-2.webp" width="190" alt="Water path drawn out from a green island">
  <img src="assets/image-generation/second-world-3.webp" width="190" alt="Light from a sunset drawn as a stream behind a church">
  <img src="assets/image-generation/second-world-4.webp" width="190" alt="Sunlit water drawn below a flowering swing">
</p>

<sub>AI-generated examples from @inkacalinka's post, kept whole because the photo and the drawing connect.</sub>

### [Naive folk illustration prompt](https://www.threads.com/@inkacalinka/post/DeBxUkkG2RL)
`status: watching` · `tags: prompt, photo-to-poster, folk-art, crayon, naive, side-by-side` · added 2026-11

A prompt by michelle (@inkacalinka) for a 4:3 side-by-side poster that redraws a photo as a charming, naive folk illustration with crayon texture, flattened space, and a few bright spot colors.
**Why I care:** It tells the model to leave things out instead of tracing the photo, so the drawing retells the scene with some humor. The dark areas stay scratchy, which is what makes it look hand-drawn.
**Notes:** Upload a photo and paste the prompt. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in Simplified Chinese).

<p>
  <img src="assets/image-generation/naive-folk-1.webp" width="190" alt="Naive crayon drawing of Tokyo Tower">
  <img src="assets/image-generation/naive-folk-2.webp" width="190" alt="Naive crayon drawing of a dog in a knitted sheep outfit">
  <img src="assets/image-generation/naive-folk-3.webp" width="190" alt="Naive crayon drawing of a river valley">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Side-by-side paper illustration prompt](https://www.threads.com/@inkacalinka/post/DeOuirQG5hs)
`status: watching` · `tags: prompt, photo-to-poster, gouache, side-by-side, everyday, no-text` · added 2026-11

A prompt by michelle (@inkacalinka) for a 4:3 side-by-side poster: the original photo on the left, and a loose gouache-style painting of the same moment on textured paper on the right.
**Why I care:** It's made for everyday snapshots, and it's strict about keeping people and objects recognizable. Unlike the others in this set, it asks for no text at all.
**Notes:** Upload a photo and paste the prompt. It outputs one wide image. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in Simplified Chinese).

<p>
  <img src="assets/image-generation/gouache-pair-1.webp" width="190" alt="Painting of a bicycle basket with flowers and bread">
  <img src="assets/image-generation/gouache-pair-2.webp" width="190" alt="Painting of flowers in a blue and white vase">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Travel stamp photo poster prompt](https://www.threads.com/@inkacalinka/post/DeYSk-zlDNB)
`status: watching` · `tags: prompt, photo-to-poster, stamp, travel, vintage, hand-drawn` · added 2026-11

A prompt by michelle (@inkacalinka) that turns a travel photo into a small handmade postage stamp on cream paper, with postmarks and handwritten notes around it.
**Why I care:** A stamp is a nice way to frame a travel memory, and it gives the design a reason to be small and surrounded by empty space.
**Notes:** Upload a photo and paste the prompt. The model invents the postmarks and small text, so check that spelling, places, and languages make sense. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in English).

<p>
  <img src="assets/image-generation/stamp-memory-1.webp" width="190" alt="Stamp of a white hillside town">
  <img src="assets/image-generation/stamp-memory-2.webp" width="190" alt="Stamp of a Venice canal">
  <img src="assets/image-generation/stamp-memory-3.webp" width="190" alt="Stamp of a hiker over a canyon">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Bauhaus abstract photo poster prompt](https://www.threads.com/@inkacalinka/post/Deq3MEtG6Yj)
`status: watching` · `tags: prompt, photo-to-poster, bauhaus, geometric, risograph, editorial` · added 2026-11

A prompt by michelle (@inkacalinka) that rebuilds a photo as abstract Bauhaus-style art on warm paper: circles, arcs, and wedges clustered in the center, with slim serif type and a Risograph print feel.
**Why I care:** Banning rectangles and grids is a smart constraint. It pushes the model toward curves and stops the result from looking like a default geometric filter.
**Notes:** Upload a photo and paste the prompt. It works best on bright, simple subjects like flowers, hills, and clouds. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in Simplified Chinese).

<p>
  <img src="assets/image-generation/geometric-abstract-1.webp" width="155" alt="Abstract poster of a cat and flowers">
  <img src="assets/image-generation/geometric-abstract-2.webp" width="155" alt="Abstract poster of tulips">
  <img src="assets/image-generation/geometric-abstract-3.webp" width="155" alt="Abstract poster of grass by a stream">
  <img src="assets/image-generation/geometric-abstract-4.webp" width="155" alt="Abstract poster of green hills">
  <img src="assets/image-generation/geometric-abstract-5.webp" width="155" alt="Abstract poster of orange roses">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Fluted glass photo poster prompt](https://www.threads.com/@inkacalinka/post/De092Zwm6T_)
`status: watching` · `tags: prompt, photo-to-poster, fluted-glass, refraction, editorial, short-prompt` · added 2026-11

A short prompt by michelle (@inkacalinka) that shows a photo on top and the same scene below, seen through ribbed fluted glass with vertical streaks of refracted light.
**Why I care:** It's only a few lines, so it's easy to adapt. The clever part is asking for softer distortion at the focal point and stronger distortion at the edges, which keeps the subject readable.
**Notes:** Upload a photo and paste the prompt. It suits strong colors and simple shapes, like sunsets, sails, and silhouettes. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in English).

<p>
  <img src="assets/image-generation/fluted-glass-1.webp" width="170" alt="Tree and sunset behind fluted glass">
  <img src="assets/image-generation/fluted-glass-2.webp" width="170" alt="Red sailboat behind fluted glass">
  <img src="assets/image-generation/fluted-glass-3.webp" width="170" alt="Cat silhouette at sunset behind fluted glass">
  <img src="assets/image-generation/fluted-glass-4.webp" width="170" alt="Running figure behind fluted glass">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Pastel vector travel poster prompt](https://www.threads.com/@inkacalinka/post/DfB59FhG2rw)
`status: watching` · `tags: prompt, photo-to-poster, flat-vector, travel, pastel, editorial` · added 2026-11

A prompt by michelle (@inkacalinka) that redraws a photo as a soft flat-vector travel poster in airy pale blues and creams, with a short title and tagline.
**Why I care:** It asks for a fresh layout built around each photo, so a set of posters avoids looking like one template with the names swapped.
**Notes:** Upload a photo and paste the prompt. It adds 2 to 4 supporting details that say something about the place, and it keeps pink to tiny accents. The post doesn't say which image model it was made for. Check any Japanese or place-name text in the result. The full prompt is in the second post of the thread (in Simplified Chinese).

<p>
  <img src="assets/image-generation/pastel-vector-1.webp" width="190" alt="Summer clouds over a town, flat vector">
  <img src="assets/image-generation/pastel-vector-2.webp" width="190" alt="Tokyo Tower afternoon, flat vector">
  <img src="assets/image-generation/pastel-vector-3.webp" width="190" alt="Lake Garda, flat vector">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Paper cover illustration prompt](https://www.threads.com/@inkacalinka/post/Dc7fl2ulBQ5)
`status: watching` · `tags: prompt, photo-to-poster, hand-drawn, negative-space, editorial, reusable-template` · added 2026-11

A popular prompt by michelle (@inkacalinka) that pairs each photo with a tiny hand-drawn version on rough paper, like the cover of an independent art book.
**Why I care:** The whole idea is a small subject in a lot of empty space. Limiting the palette to four colors from the photo keeps the drawing tied to the picture above it.
**Notes:** Upload a photo and paste the prompt. It outputs one poster per photo. The author replied that they ran it on aienhancer.ai. There's also a [shorter version](https://www.threads.com/@inkacalinka/post/DddAv77FDu5) of the same prompt that's easier to edit. Both are in the second post of their threads (in English).

<p>
  <img src="assets/image-generation/paper-cover-1.webp" width="170" alt="Tiny swimmers on pale paper">
  <img src="assets/image-generation/paper-cover-2.webp" width="170" alt="Tiny snowy house on pale paper">
  <img src="assets/image-generation/paper-cover-3.webp" width="170" alt="Tiny street scene in London on pale paper">
  <img src="assets/image-generation/paper-cover-4.webp" width="170" alt="Tiny park scene in Rome on pale paper">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Impasto diorama photo poster prompt](https://www.threads.com/@inkacalinka/post/DfMh_ZpmxHo)
`status: watching` · `tags: prompt, photo-to-poster, impasto, oil-paint, diorama, editorial` · added 2026-11

A prompt by michelle (@inkacalinka) that turns each uploaded photo into a 3:4 poster: the photo on top, and below it the same scene rebuilt as a small sculptural landscape of thick palette-knife paint on warm white paper.
**Why I care:** The paint has real volume, so the result feels like a tiny object sitting on the page rather than a filter. It's especially good for autumn scenes, which is what the post uses it for.
**Notes:** Upload a photo and paste the prompt. It works on people, animals, plants, buildings, and scenes, and adds a short English title. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (in Simplified Chinese).

<p>
  <img src="assets/image-generation/impasto-diorama-1.webp" width="155" alt="Red gate with autumn trees in thick paint">
  <img src="assets/image-generation/impasto-diorama-2.webp" width="155" alt="Rainy alley in thick paint">
  <img src="assets/image-generation/impasto-diorama-3.webp" width="155" alt="Small white dog and leaves in thick paint">
  <img src="assets/image-generation/impasto-diorama-4.webp" width="155" alt="Tram by the sea in Kamakura in thick paint">
  <img src="assets/image-generation/impasto-diorama-5.webp" width="155" alt="Autumn valley village in thick paint">
</p>

<sub>AI-generated examples from @inkacalinka's post, cropped to the generated half.</sub>

### [Long-exposure light trail silhouette prompt](https://www.threads.com/@bibanskiy/post/DfM8BNhiL68)
`status: watching` · `tags: prompt, portrait, silhouette, long-exposure, cinematic, film, identity-reference` · added 2026-11

A long prompt by Denis Bibanskih (@bibanskiy) that turns an uploaded photo of a person into a dark silhouette standing in shallow water, with a ribbon of glowing light curving around them, mountains behind, and an analog film look.
**Why I care:** It works like a shot brief, with separate sections for composition, light, water, sky, camera, and film. The key rule is that the world blurs while the figure stays still, and that contrast is what makes the image work.
**Notes:** Upload a clear photo of the person first, since the prompt relies on it for identity. Only use photos of yourself or someone who agreed to it. The post doesn't say which image model it was made for. The prompt asks for gold, but the examples came out closer to rose copper, so expect some drift in color. The full prompt is in the second post of the thread (in English).

<p>
  <img src="assets/image-generation/light-trail-silhouette-1.webp" width="190" alt="Silhouette in water with a curved light trail, example 1">
  <img src="assets/image-generation/light-trail-silhouette-2.webp" width="190" alt="Silhouette in water with a curved light trail, example 2">
</p>

<sub>AI-generated examples from @bibanskiy's post.</sub>

### [Motion Haze portrait prompts](https://www.threads.com/@ecolab_studio/post/DfMFpmhEexo)
`status: watching` · `tags: prompt, midjourney, portrait, motion-blur, cinematic, editorial` · added 2026-11

A set of Midjourney portrait prompts by Eco Lab | Studio (@ecolab_studio) built around long-exposure blur: heads smeared into ghostly trails, faces half lost in haze, and sharp figures against streaks of city light.
**Why I care:** Each prompt spells out exactly what stays sharp and what blurs, instead of just asking for "motion blur". Most of the mood comes from that split, plus huge negative space and a restrained palette.
**Notes:** Three prompts are printed on the carousel images, so swipe through the post to read them. They use `--ar 4:5`, and two also set `--v 8.2`, `--hd`, `--stylize` at 300 to 350, and several `--sref` codes, which do a lot of the styling. The last slide says to comment to get all the prompts, so the post may not show every one. Reuse the structure with your own subject rather than the age and appearance details written into them.

<p>
  <img src="assets/image-generation/motion-haze-1.webp" width="155" alt="Motion Haze portrait example 1">
  <img src="assets/image-generation/motion-haze-2.webp" width="155" alt="Motion Haze portrait example 2">
  <img src="assets/image-generation/motion-haze-3.webp" width="155" alt="Motion Haze portrait example 3">
  <img src="assets/image-generation/motion-haze-4.webp" width="155" alt="Motion Haze portrait example 4">
  <img src="assets/image-generation/motion-haze-5.webp" width="155" alt="Motion Haze portrait example 5">
</p>

<sub>AI-generated examples from @ecolab_studio's post, using the slides without text.</sub>

### [Taiwan vintage engraving poster prompt](https://www.threads.com/@jerry6151/post/DfLi2OdmGHm)
`status: watching` · `tags: prompt, poster, travel, vintage, engraving, taiwan, reusable-template` · added 2026-11

A template prompt by @jerry6151 for a series of vintage travel posters of Taiwan: fine engraved line art of a landmark in muted greens on aged ivory paper, with coordinates, a small red seal, and magazine-style type.
**Why I care:** It's a ready-made poster set for Taiwan, with labels in both Chinese and English. The fixed palette, layout, and series tagline keep every poster matching, so it's a good example of how to build a consistent series with one prompt.
**Notes:** Fill in the city, the landmark, and their English names. The series text is hard-coded to Taiwan, so change those lines to use it for other places. The post doesn't say which image model it was made for. Check the coordinates and Chinese text in each result, since AI can get small details wrong. The full prompt is in the second post of the thread (in Traditional Chinese).

<p>
  <img src="assets/image-generation/taiwan-engraving-1.webp" width="140" alt="Taiwan vintage engraving poster example 1">
  <img src="assets/image-generation/taiwan-engraving-2.webp" width="140" alt="Taiwan vintage engraving poster example 2">
  <img src="assets/image-generation/taiwan-engraving-3.webp" width="140" alt="Taiwan vintage engraving poster example 3">
  <img src="assets/image-generation/taiwan-engraving-4.webp" width="140" alt="Taiwan vintage engraving poster example 4">
</p>

<sub>Examples from @jerry6151's post.</sub>

### [Frosted glass photo poster prompt](https://www.threads.com/@emersonigpost/post/DewTH-Tibw0)
`status: watching` · `tags: prompt, photo-to-poster, frosted-glass, abstract, editorial, pastel` · added 2026-11

A GPT prompt by @emersonigpost that turns each uploaded photo into a 3:4 poster: the original photo on top, and an abstract version below made of translucent frosted-glass layers, soft blur, bright airy colors, and small editorial type.
**Why I care:** It makes everyday photos look like exhibition posters, even dull subjects like a fuel pump or a construction site. The key idea is selective blur: some areas stay sharp and others look like they're behind matte glass, instead of blurring everything.
**Notes:** Copy the prompt and upload photos. It handles several at once and outputs one poster per photo. The author says it works best on photos with lots of edges and shapes, like furniture and windows, and won't help out-of-focus shots. The full prompt is in the second post of the thread (in English).

<p>
  <img src="assets/image-generation/frosted-glass-1.webp" width="155" alt="Frosted glass poster example 1">
  <img src="assets/image-generation/frosted-glass-2.webp" width="155" alt="Frosted glass poster example 2">
  <img src="assets/image-generation/frosted-glass-3.webp" width="155" alt="Frosted glass poster example 3">
  <img src="assets/image-generation/frosted-glass-4.webp" width="155" alt="Frosted glass poster example 4">
  <img src="assets/image-generation/frosted-glass-5.webp" width="155" alt="Frosted glass poster example 5">
</p>

<sub>Examples from @emersonigpost's post, cropped to the generated half. The source photos are from Pexels.</sub>

### [mono-color-skill](https://github.com/yanliudesign/mono-color-skill)
`status: watching` · `tags: agent-skill, claude-code, editorial-design, poster, risograph, halftone, packaging` · added 2026-11

A Claude Code skill by Yan Liu that turns a theme, sentence, object, or photo into a printed-look editorial image: one or two inks on paper, halftone or risograph texture, lots of empty space, and restrained typography. It suits posters, zines, packaging, and portraits.
**Why I care:** It's a full visual system instead of a one-off prompt, with reference files for type, color, and layout, so an agent can keep a consistent style across a whole set. It's also a good model for how to package my own design style as a skill.
**Notes:** Install with `git clone https://github.com/yanliudesign/mono-color-skill.git ~/.claude/skills/mono-color`, then restart Claude Code. It returns the image, the exact prompt, and a short recipe. The code is MIT, but the example images aren't: [ASSET-LICENSE.md](https://github.com/yanliudesign/mono-color-skill/blob/main/ASSET-LICENSE.md) only allows viewing and linking, so they're shown here from the author's repo and not copied. Found via [@prompt_case on Threads](https://www.threads.com/@prompt_case/post/Dcs6FiCHCn3). ~3.5k stars.

<p>
  <img src="https://raw.githubusercontent.com/yanliudesign/mono-color-skill/main/examples/example-cycling.png" width="190" alt="Summer cycling editorial print">
  <img src="https://raw.githubusercontent.com/yanliudesign/mono-color-skill/main/examples/example-zebra.png" width="190" alt="Zebra field-study editorial print">
  <img src="https://raw.githubusercontent.com/yanliudesign/mono-color-skill/main/examples/example-chair.png" width="190" alt="Chair zine editorial print">
</p>

<sub>Images © Yan Liu, loaded directly from the author's repo.</sub>

### [Floating cutaway city poster prompt](https://www.threads.com/@naik_nelofar/post/DdREHihCcVw)
`status: watching` · `tags: prompt, poster, architecture, 3d-style, miniature, reusable-template` · added 2026-11

A template prompt by @naik_nelofar for a 4:5 architecture poster: a city built as a floating miniature model, sliced open to show subways, tunnels, and foundations underneath, on an ivory background with faint blueprint lines.
**Why I care:** It looks far more expensive than a normal AI travel image, and the template should work for any city or country. The detailed cross-section makes it good for a poster series or a high-impact social post.
**Notes:** Slots: `[CITY]`, `[COUNTRY]`, `[REGION]`, and the landmark or cultural feature. The post doesn't say which image model it was made for, and these examples have small blueprint labels worth checking for errors, since AI often gets fine text and facts wrong. The prompt is split across the author's replies (in English). Don't miss the last reply, which adds the cutaway effect.

<p>
  <img src="assets/image-generation/floating-city-1.webp" width="190" alt="Floating city poster example 1">
  <img src="assets/image-generation/floating-city-2.webp" width="190" alt="Floating city poster example 2">
  <img src="assets/image-generation/floating-city-3.webp" width="190" alt="Floating city poster example 3">
</p>

<sub>Examples from @naik_nelofar's post.</sub>

### [Macaron candy poster prompt](https://www.threads.com/@ryobiyori/post/DeENInEkwvV)
`status: watching` · `tags: prompt, photo-to-illustration, poster, kawaii, pastel, travel` · added 2026-11

A ChatGPT prompt by @ryobiyori that makes a side-by-side image: the real photo on the left, and a cute pastel version on the right, built from rounded color blocks that look like stickers or candy.
**Why I care:** It's a very popular format (about 590k views) that turns ordinary travel photos into something shareable. The rules are precise: only five pastel colors, no sharp corners, white rounded outlines between shapes, and small smiling faces on the sun or clouds.
**Notes:** It tells the model to keep any real sign text exactly as written. The poster title and "RYOBIYORI" branding in the examples aren't in the prompt excerpt I read, so expect to add my own title text. The full prompt is in the author's pinned reply (in Traditional Chinese), and only that reply has it, not the main post. Same author as the [Japan scenery poster style](design-references.md#japan-scenery-poster-style).

<p>
  <img src="assets/image-generation/candy-poster-1.webp" width="140" alt="Macaron candy poster example 1">
  <img src="assets/image-generation/candy-poster-2.webp" width="140" alt="Macaron candy poster example 2">
  <img src="assets/image-generation/candy-poster-3.webp" width="140" alt="Macaron candy poster example 3">
  <img src="assets/image-generation/candy-poster-4.webp" width="140" alt="Macaron candy poster example 4">
</p>

<sub>Examples from @ryobiyori's post, cropped to the generated poster.</sub>

### [Minimalist travel poster prompt](https://www.threads.com/@dreamy.designs.ai/post/DcwUmGuGsxr)
`status: watching` · `tags: prompt, poster, travel, flat-illustration, vintage, reusable-template` · added 2026-11

A short template prompt by @dreamy.designs.ai for vintage-style city posters: bold outlines, flat color, lots of empty space, small human figures for scale, and the place name in uppercase typewriter lettering.
**Why I care:** The easiest prompt here to reuse. Swap the three slots and it should hold for any location, which makes it useful for a matching series.
**Notes:** Slots: `[PLACE]`, `[COLOR_PALETTE]`, and `["PLACE_NAME"]`. Made with GPT Image 2, according to the post's label. The prompt ends with Midjourney-style `--ar 2:3 --raw` flags, which other models may treat as plain text. The full prompt is in the second post of the thread (in English). The third post promotes the author's free PDF of more prompts.

<p>
  <img src="assets/image-generation/travel-poster-1.webp" width="120" alt="Travel poster example 1">
  <img src="assets/image-generation/travel-poster-2.webp" width="120" alt="Travel poster example 2">
  <img src="assets/image-generation/travel-poster-3.webp" width="120" alt="Travel poster example 3">
  <img src="assets/image-generation/travel-poster-4.webp" width="120" alt="Travel poster example 4">
  <img src="assets/image-generation/travel-poster-5.webp" width="120" alt="Travel poster example 5">
</p>

<sub>Examples from @dreamy.designs.ai's post.</sub>

### [Modern Eastern culture poster prompt](https://www.threads.com/@orisynthai/post/DdW5C9wAdn7)
`status: watching` · `tags: prompt, poster, editorial, paper-collage, chinese-typography` · added 2026-11

A fill-in-the-blanks prompt by @orisynthai for cultural event posters in a modern Eastern editorial style. It sets huge torn-paper color fields against one tiny story scene, where people and props take up only about 2 to 5% of the image.
**Why I care:** The results look like real design-studio work, not typical AI posters. It gives clear layout rules: one large color shape that still reads at feed size, a small accent color, restrained serif titles, and asymmetric layouts with lots of white space. Those rules are worth reusing in my own design prompts.
**Notes:** Fill in the eight slots: theme, title, main color, micro-scene, character action, cultural elements, event info, and aspect ratio. The post says it was made with "image-2.5". The full prompt runs across the second and third posts of the thread (written in Simplified Chinese).

<p>
  <img src="assets/image-generation/eastern-poster-1.webp" width="140" alt="Eastern culture poster example 1">
  <img src="assets/image-generation/eastern-poster-2.webp" width="140" alt="Eastern culture poster example 2">
  <img src="assets/image-generation/eastern-poster-3.webp" width="140" alt="Eastern culture poster example 3">
  <img src="assets/image-generation/eastern-poster-4.webp" width="140" alt="Eastern culture poster example 4">
</p>

<sub>Examples from @orisynthai's post.</sub>

### [Hand-drawn manga comparison poster prompt](https://www.threads.com/@jenniferzhao08/post/De8X3P3Dpey)
`status: watching` · `tags: prompt, photo-to-illustration, manga, poster, limited-palette` · added 2026-11

A prompt by @jenniferzhao08 that turns an uploaded photo into a 3:4 before/after image: the untouched photo on top, and a Japanese hand-drawn manga poster of the same subject below. It works for people, animals, objects, and scenery.
**Why I care:** A ready-made format for social posts and thumbnails. It locks the art direction with exact hex colors (ink black, warm red, gray-blue on off-white paper) and tells the model to keep only what's visible in the photo, so results stay consistent.
**Notes:** The poster's big title defaults to the author's own "Jen Style", so swap it for my own text. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (written in Simplified Chinese).

<p>
  <img src="assets/image-generation/manga-poster-1.webp" width="190" alt="Manga poster example 1">
  <img src="assets/image-generation/manga-poster-2.webp" width="190" alt="Manga poster example 2">
  <img src="assets/image-generation/manga-poster-3.webp" width="190" alt="Manga poster example 3">
  <img src="assets/image-generation/manga-poster-4.webp" width="190" alt="Manga poster example 4">
</p>

<sub>Examples from @jenniferzhao08's post, cropped to the generated result.</sub>

### [Photo to knitted art toy prompt](https://www.threads.com/@ammiamia_/post/De8NpXJG5si)
`status: watching` · `tags: prompt, photo-to-toy, 3d-style, knit, character` · added 2026-11

A prompt by @ammiamia_ that turns a real photo into a 1:1 knitted designer-toy bust: a huge rounded head, tiny features, yarn hair, and a soft felt texture on a white studio background.
**Why I care:** Fun, recognisable avatars or stickers from one photo. The prompt separates the photo (what to draw) from an optional style reference (how to draw it), and it limits the model to what's actually visible, so it doesn't invent extra hands or props.
**Notes:** Attach the photo, plus a white-background toy image as the style reference. Text and logos become unreadable knit patterns. The post doesn't say which image model it was made for. The full prompt is in the second post of the thread (written in Traditional Chinese).

<p>
  <img src="assets/image-generation/knit-toy-1.webp" width="190" alt="Knitted toy example 1">
  <img src="assets/image-generation/knit-toy-2.webp" width="190" alt="Knitted toy example 2">
  <img src="assets/image-generation/knit-toy-3.webp" width="190" alt="Knitted toy example 3">
</p>

<sub>Examples from @ammiamia_'s post, cropped to the generated result.</sub>
