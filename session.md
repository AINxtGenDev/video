# Session 2026-11-04: AI video model research and pricing for claudiaplessl.at

## 1. Best AI video model / is Seedance 2.5 the latest? (/last30days run)

- **Seedance 2.5** is ByteDance's newest model (released 2026-07-31): 30 s single pass with audio, up to 50 references. No official Seedance 3.0 / 2.6. Sites selling "Seedance 3.0" are third-party.
- **It is not the newest model overall.** Kling 4.0 (Kuaishou) launched globally in mid-October 2026. Early reviews are mostly disappointed; it's best used for editing.
- **There is no single best model.** Artificial Analysis ranks Wan 3.0 (Alibaba) first. LLM Stats ranks Kling v3 first (no 2.5/4.0 rows yet). Polymarket: Google at 96% for best text-to-video at end of November; image-to-video MiniMax 49%, Google 41%.
- **Gemini Omni** (Google) replaced Veo 3.1 as the Gemini default. "Omni 1.5" is not a confirmed release. Sora is shut down (API off 2026-09-24).
- Raw research file: `~/Documents/Last30Days/best-ai-video-generation-model-raw-v3.md` (web supplements appended).

## 2. Cheapest way to make several 30 s videos from claudiaplessl.at

**Website:** Mag. Claudia Plessl, interior design and organizing coaching, Vienna / Lower Austria. German, calm and airy, sage green and rosé. Usable references: hero image, portrait, four-step process. No real before/after photos yet.

**Higgsfield pricing (read live at higgsfield.ai/pricing on 2026-11-04, EUR excl. VAT)**
- Starter €19 (270 credits), Plus €59 monthly / €47 annual (1,200 credits), Ultra €129 monthly / €99 annual (3,000 credits).
- Seedance 2.5 "unlimited" lasts only 7 days. On Plus it's annual-only (720p); on Ultra monthly it's 720p; on Ultra annual it's 1080p.
- Business plans: Team €65 per seat, Scale €150 per seat (annual). Scale has 30-day unlimited Seedance 2.5, but clips are capped at 25 s / 720p and business verification is required. Too expensive for a single user.
- Credit costs per second (Higgsfield blog, 2026-10-30): Seedance 2.5 uses 3 / 7 / 16 credits at 480p / 720p / 1080p, so a 30 s clip costs 90 / 210 / 480 credits. Kling 4.0 uses 2.75 / 4 credits at 720p / 1080p.

**Wan 3.0 (Alibaba, closed weights, max 30 s)**
- Model Studio list price per second: standard $0.05 / $0.10 / $0.20 (480p / 720p / 1080p), so a 30 s clip costs $1.50 / $3.00 / $6.00. The page shows a "limited-time 30% off". Prime tier: $0.068 / $0.14 / $0.28 per second.
- 30 s free quota on Model Studio, and failed generations aren't billed.
- Also available via OpenRouter (`alibaba/wan-3.0`), but not on its EU-only routing, so data goes to Alibaba Cloud International.

**Seedance 2.5 via API (BudgetPixel):** about $6.94 per 30 s at 720p, about $15.60 at 1080p (OpenRouter / BytePlus).

**Recommendation**
1. Draft with Wan 3.0 at 480p, render only the good ones at 720p or 1080p. About $45 for 15 clips at 720p.
2. If the quality isn't good enough: one month of Higgsfield Ultra **monthly** (€129) and do all the work within the 7 unlimited days. Avoid annual plans.

**Refined recommendation (later in session)**
- First flag: no real before/after photos. AI-generated "transformations" presented as Claudia's work would be misleading advertising. Stick to mood, process and brand clips.
- Don't upload the portrait to Alibaba without Claudia's written consent; use the hero image for tests.
- Leave out generated speech (German lip-sync unverified); add an Austrian German voiceover and text overlays in post.
- Expected cost: under €50 on the Wan path, €129 at most on the Higgsfield fallback.

## 3. Registering for Wan 3.0 (Alibaba Cloud Model Studio, international)

1. Create the account at alibabacloud.com (not aliyun.com, the mainland-China edition). A third-party guide says the international edition skips identity verification.
2. Model Studio console: `bailian.console.alibabacloud.com`, region **Singapore (ap-southeast-1)**. Keys, endpoints and model lists are separate per region.
3. Model ID `wan3.0-video` (plus `wan3.0-video-prime`) is in the official model list: 480p/720p/1080p, 2–30 s, 30 fps.
4. API key: `https://modelstudio.console.alibabacloud.com/ap-southeast-1/settings/api-key` → Create API Key (default workspace, All permissions). Copy it immediately; it's shown only once and doesn't expire. Store it as `DASHSCOPE_API_KEY` in a secrets file, never in chat.
- Not verified: payment method requirements; whether the international account can actually activate Wan 3.0 (an older forum report says only Qwen was available); current per-second price and free quota.
- Docs: https://www.alibabacloud.com/help/en/model-studio/get-api-key · https://docs.modelstudio.console.alibabacloud.com/en/model-studio/wan3-video-generation-api-reference

## 4. MCP options for Wan 3.0 in Claude Code

- **No official Alibaba MCP server for video.** The `aliyun/*` MCP servers (agent-toolkit, ops, RDS and others) are for cloud operations. The official MCP registry has nothing for Wan.
- **AceDataCloud WanMCP** (third-party, hosted) supports `wan3.0-video`. Untested setup command: `claude mcp add --transport http --scope user wan https://wan.mcp.acedata.cloud/mcp`, then `claude mcp login wan`. Downsides: an extra data processor (jurisdiction and data-protection terms unchecked), billing in AceDataCloud credits (EUR conversion unknown), and possibly public HTTPS image URLs only.
- **Own small MCP server** (FastMCP) against the official API is possible. Data goes only to Alibaba.

## 5. Claude Code skills for Wan 3.0 (GitHub search)

- **Recommended: `modelstudioai/cli`** ("Official Model Studio CLI", Apache-2.0, v2.8.2 released 2026-11-04). Install with `npm install -g bailian-cli`, then `bl skill init`. Its `bailian-gen` skill uses `wan3.0-video` for `bl video generate` / `bl video ref`, plus TTS (`cosyvoice-v3-flash`) and image generation. Local files upload automatically; video jobs run in the background (`--download`).
  - International account: generating with an API key works. Console/MCP/account features are China-site only (README).
  - To check: telemetry/update checks and the `BAILIAN_CALLER_*` attribution variables. Also `bl auth login --api-key <KEY>` puts the key in shell history, so look for a safer method in `bl auth login --help`. Avoid the `curl | bash` installer unless it's read first.
- Alternatives: `QwenCloud/qwencloud-ai` `qwencloud-video-generation` (Python, accepts `DASHSCOPE_API_KEY`; Wan 3.0 support not checked) is the fallback. Skip `aliyun/alibabacloud-aiops-skills` (Wan 2.6 only, manages keys on its own) and `AceDataCloud/Skills` (third party). The community prompt skills (`wubin1836/ai-hive-*`, `yeisme/scaena-skills`, `2799662352/ai-image-master`) are for reading only.

## Open items / not verified

- Whether Higgsfield's individual-plan unlimited mode allows full 30 s clips.
- German speech and lip-sync quality in Wan 3.0 and Seedance 2.5.
- Whether Wan's 30% discount is still active; EUR/USD conversion not done.
- GDPR: using Claudia's portrait on Alibaba Cloud International. Need her written consent first.
- Wan 3.0 activation on the international account, and payment requirements.
- `bailian-cli` telemetry and safe API-key login.

## Next steps (waiting for the user)

**Most likely to cause trouble:** step 1.4. If Wan 3.0 can't be activated on the international account, steps 2 and 3 are pointless.

### Step 1: Register and create an API key (user)

1. Open https://www.alibabacloud.com (not aliyun.com) and click Free Trial / Sign Up. Check: you can sign in, and the top bar shows the English-language international console.
2. Add a payment method if asked (credit card or PayPal; which ones are accepted is unconfirmed).
3. Open https://bailian.console.alibabacloud.com and set the region in the top right to **Singapore (ap-southeast-1)**. Check: "Singapore" is shown in the top right.
4. In the Model Plaza, search for `wan3.0-video` and open the model page. Check: the model can be activated, the price per second is shown, and the free 30 s quota is listed. **If it's missing or locked, stop and tell Claude; the Wan plan has to change.**
5. Open https://modelstudio.console.alibabacloud.com/ap-southeast-1/settings/api-key and click Create API Key (default workspace, All permissions), then OK.
6. Copy the key immediately (it's shown only once) and save it on nuc8 without it appearing on screen or in shell history:
   ```bash
   mkdir -p ~/.config/secrets && chmod 700 ~/.config/secrets
   read -rsp 'DashScope key: ' K && printf 'export DASHSCOPE_API_KEY=%s\n' "$K" > ~/.config/secrets/dashscope.env && unset K
   chmod 600 ~/.config/secrets/dashscope.env
   ```
   Check: `ls -l ~/.config/secrets/dashscope.env` shows `-rw-------`. Never paste the key into the chat.
7. Tell Claude "key is ready" and whether step 4 worked.

### Step 2: Install and check `bailian-cli` (Claude, after the user's OK)

Undo: `npm uninstall -g bailian-cli` and remove the installed skills (Claude notes where `bl skill init` puts them).

1. Check the prerequisites: `node --version`, `npm --version`. Check: both exist; if not, ask before installing Node.
2. Look at the package before installing: `npm view bailian-cli version maintainers repository`. Check: the repository is `github.com/modelstudioai/cli` and the version is 2.8.2 or newer.
3. Install: `npm install -g bailian-cli`. Check: `bl --version` prints the version.
4. Read the help and settings: `bl --help`, `bl auth login --help`, `bl video generate --help`, plus any config or telemetry options. Check: report what is sent where, and how to turn telemetry off if possible.
5. Log in without the key ending up in shell history (read it from standard input or the environment, if `--help` offers a way). If there's no safe way, stop and ask. Check: a free test such as a model list or auth status works against Singapore.
6. Install the skills: `bl skill init`. Check: show where the skill files ended up, and read `bailian-gen` and `bailian-protocol` before using them.
7. Write the result into `session.md`.

### Step 3: One 480p test clip from the hero image (together)

1. Claude takes the hero image URL from claudiaplessl.at and shows the image (it has no people, so no portrait problem).
2. The user confirms the motif and prompt. Draft: a calm camera move through the bright room, sage green and rosé accents, no text, no people, no audio.
3. Claude shows the exact command first, then the user approves it: roughly `bl video generate` with `--model wan3.0-video`, the image, 480p, 30 s, no audio and `--download`. The exact flags depend on `--help` from step 2. Cost: free quota, otherwise about $1.50.
4. Claude starts the job, waits for it and downloads the MP4 into the project folder. Check: the file plays, and `ffprobe` shows 854×480 at the requested length.
5. The user reviews it: does it fit the calm, airy brand? Any warped furniture, flicker, or unwanted text?
6. Decide what's next. Good: plan the remaining clips at 480p, then render the keepers at 720p. Not good: one more attempt with a better prompt, or switch to the Higgsfield fallback.
7. Claude adds the result and the actual cost to `session.md`.

---

# Session 2026-11-07: Public repository setup

## Completed

1. Initialized `/home/nuc8/05_development/44_video` as a Git repository with default branch `main`.
2. Created the public GitHub repository [AINxtGenDev/video](https://github.com/AINxtGenDev/video).
3. Configured `origin` as `git@github.com:AINxtGenDev/video.git` and set `main` to track `origin/main`.
4. Configured this repository's SSH command to use `/home/nuc8/.ssh/github_werner`, with `IdentitiesOnly=yes` and `StrictHostKeyChecking=yes`. Confirmed that the key authenticates as `AINxtGenDev`. Repository creation used the existing GitHub CLI login; Git pushes used the specified SSH identity.
5. Created [readme.md](readme.md) with the project purpose, status, proposed workflow, SSH setup, credential handling, and references.
6. Created [.gitignore](.gitignore) to exclude local `.env` files, private-key file patterns, `.claude/`, dependencies, caches, logs, and generated assets in `outputs/` and `renders/`.
7. Committed and pushed the initial three files (`readme.md`, `.gitignore`, and `session.md`) in commit [`8c4c4e8`](https://github.com/AINxtGenDev/video/commit/8c4c4e88d995a49fa0fcd81d1672142e09ff12c8), titled `Initialize video project with README and research notes`.

## Verification

- GitHub reported public visibility and default branch `main`.
- The local commit and remote `main` matched after the initial push; the working tree was clean.
- `git check-ignore` confirmed that `.env` and `.claude/` were ignored. Only the three intended project files were tracked.
- The staged changes passed `git diff --cached --check`.

## Current status and next steps

- The project remains in the planning stage. No provider integration was installed and no video-generation job was submitted during this session.
- The 4 November research above remains historical and unverified. Recheck current primary sources before relying on model names, availability, prices, technical capabilities, or legal conclusions.
- Provider activation, credential setup, CLI review, and the first approved test clip remain pending as described above.
- User workflow preference: keep `session.md` updated with completed work, decisions, verification, and outstanding items; commit and push completed updates automatically. Review the staged content for secrets before publishing to this public repository.

## Sources

- [Public project repository](https://github.com/AINxtGenDev/video).
- [Initial commit and tracked files](https://github.com/AINxtGenDev/video/commit/8c4c4e88d995a49fa0fcd81d1672142e09ff12c8).
- Local verification: `gh repo view`, `git status`, `git remote -v`, `git config --local --get core.sshCommand`, `git ls-files`, `git ls-remote`, and `git check-ignore`.

## README presentation update — 7 November 2026

- User preference: the README should be colorful and include icons and emojis.
- Updated [readme.md](readme.md) with amber, purple, teal, and blue Shields.io badges, an emoji title and section headings, and a workflow table with visual stage markers.
- Preserved the project status, SSH instructions, credential guidance, and references. Clarified that this log includes subsequent project updates as well as the original research.
- Badges use externally hosted images from `img.shields.io`; descriptive alternative text and adjacent text links keep the information available without the images.

## Wan 3.0 through OpenRouter — planning, 7 November 2026

- Requested a plan to use `alibaba/wan-3.0` with the OpenRouter credential intended to be stored in the project's `.env`.
- Confirmed the exact model through the public [video catalog](https://openrouter.ai/api/v1/videos/models). Use the dedicated asynchronous video API, with submit, poll, and download operations.
- Prepared [wan-openrouter-plan.md](wan-openrouter-plan.md) and supporting [primary-source research](wan-openrouter-research.md); linked both from the README.
- Local checks: Python 3.12.3 and `ffprobe` are available; `.env` has permissions `0600` and remains ignored. No `OPENROUTER_API_KEY` assignment was found. Requested only the variable name or local addition of that assignment; no credential value was displayed or transmitted.
- Proposed first generation: five seconds, 480p, 16:9, audio disabled, generic interior prompt. Base generation estimate USD 0.25; USD 0.2125 with the currently advertised 15% discount. These are estimates, not a billing guarantee. [Model pricing](https://openrouter.ai/alibaba/wan-3.0).
- The current model page reports no EU in-region route, and OpenRouter excludes video generation from ZDR eligibility. Use a generic prompt initially and verify data handling before uploading client assets. [Video retention documentation](https://openrouter.ai/docs/guides/overview/multimodal/video-generation#zero-data-retention).
- No authentication test, dependency installation, paid generation, or account configuration change was performed. Next: make the OpenRouter credential available, implement and verify the proposed client, then agree on the exact first paid request and budget.

## Session handoff and publication — 7 November 2026

### Completed and published

- README presentation changes were committed and pushed in [`1a5d8d6`](https://github.com/AINxtGenDev/video/commit/1a5d8d689ceaf2c823bfd2b0ac79131140ab2d33).
- The OpenRouter implementation plan, primary-source research, README references, and planning notes were committed and pushed in [`ba2a099`](https://github.com/AINxtGenDev/video/commit/ba2a099c8a8d10f5fe8c053be79cff1899e81872).
- Before that planning commit, the example JSON was parsed and its duration, resolution, and aspect ratio were checked against the live video catalog. Local document links resolved, `.env` was untracked, the publication files passed a credential-pattern check, and `git diff --cached --check` passed.
- After that push, the local and remote `main` commits matched and the working tree was clean.

### Active next steps

1. Make the intended OpenRouter credential available under `OPENROUTER_API_KEY` in the ignored local `.env`, or identify its existing variable name. At the last credential-variable inspection, that assignment was absent; credentials have not been re-inspected for this documentation update.
2. Implement the small local client described in [wan-openrouter-plan.md](wan-openrouter-plan.md), including dry-run, preflight, single submission, resumable polling, protected downloads, and cost reporting.
3. Verify error handling and credential boundaries with mocked responses before any paid request.
4. Agree on the exact prompt and spending limit, then submit the proposed five-second 480p test and record the result and reported cost.

The OpenRouter route is the current implementation plan. The earlier direct-Alibaba account and `bailian-cli` instructions remain historical alternatives; they are not prerequisites for this route. No video client has been implemented and no generation has been submitted.

The user reaffirmed that session information should be updated, committed, and pushed automatically after completed work. This is the working preference for future sessions; no background scheduler or Git hook has been installed.

## First Wan clip generated — 7 November 2026

### Request and reference

- User authorized generating one five-second 480p clip without audio, using the style of `/home/nuc8/05_development/55_laulau/78_plessl-website`, and saving it in this project.
- Inspected the existing `website/public/video/vorstellung.mp4` (58.2 seconds, 1080×1920), sampled its frames, and read the current frame CSS and source notes. Selected its calm portrait presentation, cream canvas, sage/blush palette, natural materials, and restrained movement.
- Used the website's public [living-room image](https://claudiaplessl.at/_next/static/media/projects-living-610.dea2e572.webp) as the first-frame reference. Its downloaded bytes matched `website/src/assets/projects-living-610.webp`. No portrait, voice sample, or full source video was uploaded. The website project was inspected without modifications.

### Authentication and generation

- The earlier credential checks correctly found no named `OPENROUTER_API_KEY` assignment, but a subsequent format-only inspection found one OpenRouter-format token stored as a bare value in `.env`. Loaded that unambiguous token in memory and successfully authenticated with `GET /api/v1/key`. No credential value was displayed or committed; `.env` was not modified.
- Rechecked the live video catalog and provider pricing, then submitted one job to `POST /api/v1/videos` using `alibaba/wan-3.0`, `duration: 5`, `resolution: "480p"`, `aspect_ratio: "9:16"`, `generate_audio: false`, first-frame reference, and `provider.only: ["alibaba"]`.
- Prompt: preserve the reference interior and its cream/sage/blush palette, with an extremely slow push-in and slight parallax; no people, transformations, scene cuts, added text, or new logos.
- Saved the accepted job ID before polling. The job completed; returned `usage.cost` was **USD 0.2125**, with `is_byok: false`. No second generation was submitted.
- **Observed provider deviation:** despite the requested settings, the downloaded result was 640×640, approximately 5.038 seconds, and included an AAC audio track. Future integrations must validate the actual output and enforce delivery requirements locally rather than relying solely on request flags. This observation concerns this job; it does not establish behavior for every Wan request.

### Delivered file and verification

- Final file: `/home/nuc8/05_development/44_video/plessl-wan-5s-480p-silent.mp4`.
- Locally removed audio, trimmed to 150 frames, and placed the complete square interior scene on a 480×854 cream portrait canvas with a thin sage rule, following the source film's restrained presentation. The picture panel is 432×432; this is a portrait composition of the square generation, not a native full-frame portrait generation.
- `ffprobe` verified **5.000 seconds, 480×854, H.264, 30 fps, 150 frames, and exactly one video stream with no audio stream**. File size: **490,601 bytes**.
- SHA-256: `50ea1959749e5427d6cdbf715802ea8e9dc2ba3fcd3c7044bb07104474699652`.
- Full-file FFmpeg decode passed with `-xerror`. Sampled generated frames and the finished preview were visually inspected; user review of the motion and composition remains next.
- Local evidence: `outputs/plessl-wan-5s-480p/request.json`, `job.json`, `provider-original.mp4`, `download.json`, `validation.json`, and preview images. These remain ignored. The final root-level MP4 is explicitly ignored as well.
- Updated the README to reflect the first completed draft. No global dependencies, reusable client, Git hook, or background automation were installed.

### Sources and next step

- Source style: the website project's `video-source/compositions/frames/_shared.css`, `04-ordnung-gestaltung.html`, `website/src/app/globals.css`, existing MP4, and reference asset.
- API: [video catalog](https://openrouter.ai/api/v1/videos/models), [submit reference](https://openrouter.ai/docs/api/api-reference/video-generation/submit-a-video-generation-request), and local sanitized job/validation records listed above.
- Next: review the delivered clip before authorizing another generation or a longer/higher-resolution version. A reusable client remains optional future work; the previously missing authentication prerequisite has now been resolved for this execution.

## Two professional introduction films — 7 November 2026

### Scope and verified website sources

- User requested a professional 480p introduction based on [claudiaplessl.at](https://claudiaplessl.at/), with Claudia's actual photograph and soft background music, then explicitly requested a second version using `alibaba/wan-3.0`. User also requested the final file locations.
- Read the live homepage via HTTP 200 and captured it successfully with HyperFrames. Confirmed the current emphasis on Raumgestaltung and Ordnungscoaching, Vienna and Lower Austria, and the invitation to a free introductory conversation. No prices or new qualification claims were added to the films.
- Downloaded and hash-checked the live portrait, logo, living-room image, and storage image against the local website files. [Asset sources and hashes](introduction-video/asset-sources.json). The website project was not modified.
- Reused the existing Manrope and Montserrat fonts with their SIL Open Font License notices. Reused the user's existing instrumental “Casa in Ordine” from the same brand project; no voice, avatar, or new music service was generated.

### Creative work and generation

- Created an editable HyperFrames 0.9.20 project under `introduction-video/`, with five scenes: room/claim, Claudia, organisation, design, and contact. [Storyboard](introduction-video/STORYBOARD.md), [specification](introduction-video/SPEC.md), [rendering instructions](introduction-video/README.md).
- Both variants include a dedicated seven-second scene using Claudia's unchanged real photograph. Her portrait and existing voice recordings were not sent to Wan. No narration was added.
- Editorial version uses the website images with restrained camera movement, clear German titles, and original branding.
- Submitted one new **20-second 480p** image-to-video request to `alibaba/wan-3.0`, using the public living-room image. The job completed and reported `usage.cost: 0.85` USD. Its 640×640 source included audio despite `generate_audio: false`; source audio was removed before composition. There was no second paid request for these introduction films.
- Used 17 seconds of the new Wan shot across the three interior scenes; real portrait, logo, titles, and contact sequence were mounted locally. Final length of each film: 30 seconds.
- Prepared a 30-second music excerpt starting at 106.3 seconds in the existing track, normalized to a −25 LUFS target, with 1.2-second fade-in and 2.5-second fade-out.

### Export checks and correction

- Both variants passed the HyperFrames checks with no errors or warnings after correcting the disclosure text's contrast. One informational clipping finding during the intended sideways seam remains documented.
- Inspected scene and phone contact sheets and all four cut strips. The independent visual reviewer found no blocking P0/P1 issue on the supplied Editorial sheets. The Wan variant was also inspected separately.
- The seam checker passed all four direction, speed, and no-overlap checks after a local runtime adapter rebound the unchanged master script following subcomposition loading. Used system Chrome without changing host security settings. [Review details](introduction-video/REVIEW.md).
- **Final-file review found a missing portrait scene in the direct Wan render even though the preview contained it.** Corrected the delivered Wan film by inserting the verified Editorial sequence from 5–12 seconds, preserving its Wan footage and music. [Reproducible finishing script](introduction-video/finish_wan.sh). The entire 210-frame portrait segment matched at SSIM 0.998318 after the additional encode; the final portrait and contact sheets were visually rechecked.
- Both finished files passed complete FFmpeg decoding and `ffprobe` validation: **30.000 seconds, 480×854, 30 fps, 900 video frames, H.264, one AAC stereo track at 48 kHz**.
- Music measurements: **−25.4 LUFS integrated**, **−13 dBTP**, no clipping. Audio was measured, not auditioned.

### Final local files

| Version | Absolute file path | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| Editorial | `/home/nuc8/05_development/44_video/plessl-introduction-480p.mp4` | 5,396,300 | `0b3bc2674a60b5271e6bcbdc8fdb18213d06142b5ac491aeff1a7b4af169e180` |
| Alibaba Wan 3.0 | `/home/nuc8/05_development/44_video/plessl-introduction-wan-480p.mp4` | 3,962,179 | `efebb15af48f36327af3675438b83916d0a3923dcf4fec421f98b90a91e4adb7` |

- Final validation, job records, raw exports, audio measurements, and preview images remain under ignored `outputs/plessl-introduction/`. Music and Wan media inside the editable project are explicitly ignored. All three delivered MP4 files remain local rather than being pushed to the public repository.
- The editable project was previewed successfully at `http://127.0.0.1:4317/#project/introduction-video`. The video sources and documentation are committed as the normal automatic workflow; no website deployment was performed.
- Next: user review of both complete films, especially pacing and music, before selecting a version for publication or requesting revisions.

### Delivery handoff and repository publication

- Delivered clickable local links for both 30-second introductions. Reconfirmed that both files exist at the absolute paths above and that their SHA-256 hashes still match the saved final-validation records.
- Committed and pushed the editable project, verified public website images, font licenses, README, and session notes in [`81559ec`](https://github.com/AINxtGenDev/video/commit/81559ece06b7967239c2f830b3e62ed6d4098b3d), titled `Create two branded introduction videos with portrait and soft music`.
- Confirmed that local and remote `main` matched after that push. Videos, music, raw job records, and `.env` remain excluded from Git.
- Stopped the temporary HyperFrames preview server after verification. The earlier localhost preview URL is no longer active; restart it from `introduction-video/` with `npx --yes hyperframes@0.9.20 preview --background --port 4317` when needed.
- Submitted an anonymized renderer-defect report through the HyperFrames CLI workflow, documenting the missing Wan portrait interval and the successful local composition workaround. No project source, images, absolute paths, or credentials were included in the report.
- Current objective is complete: both requested introductions are saved locally with Claudia's actual photograph and soft music. Selection for publication, revisions, and website deployment await further user instruction. No additional generation is running.

## Repository contributor guide — 7 November 2026

- User requested a concise root `AGENTS.md`, titled “Repository Guidelines”, with instructions to preserve any existing root file. Checked the working directory first and confirmed that no root `AGENTS.md` existed.
- Created [AGENTS.md](AGENTS.md) covering project structure, actual development/rendering commands, formatting conventions, export verification, commit/PR expectations, and credential/media handling. Referenced the existing nested guide and rendering/review documentation instead of duplicating their detailed workflow.
- Preserved `introduction-video/AGENTS.md` unchanged. The repository has no automated unit-test suite or coverage target; the guide accurately documents HyperFrames checks and final-file verification.
- Checked the guide's length, local document references, staged whitespace, and the nested guide's unchanged status. No video source or delivered media was modified; this was a documentation-only task.
- User reaffirmed the instruction to update session information, commit, and push when finished. The two delivered introduction videos remain available at the previously recorded local paths.

## OpenRouter video skill installed — 8 November 2026

- User requested installation of the [openrouter-video skill](https://openrouter.ai/skills/openrouter-video) and use of `alibaba/wan-3.0` and `bytedance/seedance-2.5` with their OpenRouter key.
- The page served a single `SKILL.md` (curl + jq workflow: submit → poll → download). Its content was reviewed before installation; it contains no scripts or installers. It was installed unchanged (byte-identical, `cmp` verified) as `~/.claude/skills/openrouter-video/SKILL.md`, which resolves into the shared `claude-config` repository. That repository change is not yet committed. Claude Code lists the skill as available.
- Prerequisites: `curl` and `jq` 1.7 are present.
- Key handling: the single OpenRouter token from the ignored `.env` was copied, without display, into `~/.config/secrets/openrouter.env` (`0600`, directory `0700`) as `OPENROUTER_API_KEY`. Load it with `source ~/.config/secrets/openrouter.env`. Verified with `GET /api/v1/key`: authenticated, not free tier, and a USD 50 limit with about USD 48.45 remaining.
- Live catalog (`/api/v1/videos/models`) check:
  - `alibaba/wan-3.0`: 480p/720p/1080p, 2–30 s, five aspect ratios, first/last frame, audio and seed supported. USD 0.05/0.10/0.20 per second.
  - `bytedance/seedance-2.5`: 480p/720p only, 4–30 s, adds 21:9, first/last frame, audio and seed supported. Billed per video token (USD 0.0000107; 0.0000064 with video input).
- **Incident:** a masked inspection of `.env` failed to mask its `key: value` lines, so several third-party credentials (OpenRouter, OpenAI, MiniMax, GLM, Hugging Face, AgentMail, Twilio, DuckDNS) appeared in the session transcript. No values are recorded here. Rotation was recommended to the user.
- No video was generated and no paid request was made.

### Test generation with both models — 8 November 2026

- User authorized one 5-second 480p clip per model. Both used the same generic text-to-video request (no client assets): `duration: 5`, `resolution: "480p"`, `aspect_ratio: "16:9"`, `generate_audio: false`. The two jobs ran in parallel, following the skill's submit → poll → download workflow.

| Model | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| `alibaba/wan-3.0` | `gen-vid-1794138135-dTuVW4ixLoZVis1KtFsS` | USD 0.2125 | ~3 min | 854×480, 30 fps, 5.04 s, H.264, **plus an AAC audio track** |
| `bytedance/seedance-2.5` | `gen-vid-1794138135-KfDMb8pqbTb465gaBnlg` | USD 0.5183 | ~2 min | 854×480, 24 fps, 5.04 s, H.264, no audio |

- Both files passed a full FFmpeg decode. A mid-clip frame from each was visually checked: plausible interiors, no text or artifacts at that frame.
- Wan again ignored `generate_audio: false`, and its audio track is not silent (mean −17.6 dB, max −2.9 dB). Strip it locally (`-an`) before use. Unlike the 7 November first-frame job, the resolution and aspect ratio were honored this time.
- Seedance 2.5 at 480p without audio cost about USD 0.104 per second, roughly twice Wan's USD 0.0425 per second (after its discount).
- Files are in the ignored `outputs/or-test-wan-5s-480p/` and `outputs/or-test-seedance-5s-480p/` folders (`request.json`, `submit.json`, `job.json`, `video.mp4`, `frame.png`). Total spend: USD 0.73.

## Seedance 2.5 marketing film — 8 November 2026

- User requested a polished, approximately 20-second, 16:9 marketing film using `bytedance/seedance-2.5` at 480p through the openrouter-video skill. The film was to move from clutter through organisation to a harmonious home, with German messaging, smooth transitions, and soft instrumental music.
- Re-analysed the live [claudiaplessl.at](https://claudiaplessl.at/) homepage (HTTP 200). It confirms: „Raumgestaltung und Ordnungscoaching aus einer Hand“, „Erst schaffen wir Klarheit, dann gestalten wir den Raum, der zu Ihnen und Ihrem Alltag passt“, Wien und Niederösterreich, and the CTA „Kostenloses Erstgespräch vereinbaren“. Brand tokens came from `introduction-video/SPEC.md` (Creme `#F3EEE8`, Sage `#5E6F5B`, Anthrazit `#2E3134`; Manrope/Montserrat).
- Live catalog check: Seedance 2.5 supports 480p, 16:9, 4–30 s, `first_frame`, and audio. No substitution was needed.
- Generated three 6-second, 480p, 16:9 silent segments, chained by using the previous segment's last frame as the next `first_frame` for spatial continuity:
  1. Cluttered Viennese period living room, slow lateral dolly (`gen-vid-1794139325-AUrjIgLFxQycaxWfZ10O`).
  2. Continued drift to a calmer corner with folded textiles (`gen-vid-1794139492-FE5ad3OiOQYX2IyjFreM`). The prompted hands did not appear, and the result was kept because the motion was smooth.
  3. Reveal past a wall column into the styled, harmonious room (`gen-vid-1794139721-ieaIgW7sOJA9v1vgZddT`).
  - Each segment reported USD 0.6211, for a **total of USD 1.86**. There were no retakes. Every output was natively 854×480 at 24 fps, about 6.04 s, without audio.
- Post-production (FFmpeg + PIL, brand fonts from the website project):
  - 0.4 s dissolves at the frame-continuous joins, a 0.8 s fade-in from cream, and a 1 s dissolve into a 4 s end card.
  - Captions taken from the website's own voice: „Wenn der Raum nicht mehr zum Alltag passt …“, „Erst schaffen wir Klarheit …“, „… dann gestalten wir den Raum, der zu Ihnen passt.“
  - The end card shows the logo, Mag. Claudia Plessl, Raumgestaltung & Ordnungscoaching · Wien & Niederösterreich, claudiaplessl.at, and the CTA pill. The disclosure „KI-generierte Symbolszenen“ appears during the scenes. No testimonials, qualifications, or project results were added.
- Music: the existing brand instrumental excerpt (`introduction-video/assets/music-soft.wav`) with +5 dB, a 1 s fade-in, and a 2.5 s fade-out. It measured −20.5 LUFS integrated. Seedance's native audio was not used because the three segments would have had unrelated audio beds.
- **Delivered:** `/home/nuc8/05_development/44_video/plessl-seedance-marketing-480p.mp4`. Checked with `ffprobe`: 20.33 s, 854×480, 24 fps, 488 frames, H.264 High, AAC stereo 48 kHz, 3,042,305 bytes. SHA-256 `156214a8dbc6a4c779fb94fe5f7e4b9627d18d01d8e59b3ada93a47fa66ee829`. Full FFmpeg decode passed, and a one-frame-per-second sheet was visually checked. Audio was measured, not auditioned.
- Working files (requests, job records, segments, overlays, scripts) are in the ignored `outputs/plessl-seedance-marketing/`. Next: user review of pacing, wording, and music.

## Session handoff — 8 November 2026

- Added `/plessl-seedance-marketing-480p.mp4` to `.gitignore` so the delivered film stays local, like the earlier root-level videos.
- Published in this session: project commits `2164929` (skill/key setup), `47aeacd` (model tests), and `fe697eb` (marketing film), plus `claude-config` commit `1aab12f` (the `openrouter-video` skill). Total OpenRouter spend this session: USD 2.59 (0.73 for tests, 1.86 for the film).
- Open items:
  1. **Credential rotation (user):** the third-party keys exposed in the session transcript should be rotated. After a new OpenRouter key is issued, update `~/.config/secrets/openrouter.env`.
  2. **User review** of `plessl-seedance-marketing-480p.mp4`: pacing, captions, music level, and the garbled magazine print in the first second.
  3. Other machines need `git pull` in `claude-config` and their own `~/.config/secrets/openrouter.env` to use the skill.
  4. `claude-config` still has the unrelated untracked `web_searchers_per_session.png`, which was left untouched.

## Funny Wan 3.0 clip — 8 November 2026

- User requested a funny 480p video using `alibaba/wan-3.0` through the openrouter-video skill, in the style of claudiaplessl.at.
- Concept, kept gentle and brand-safe: in a calm Viennese period living room (cream sofa, sage/blush cushions, oak herringbone floor, woven basket), striped socks hop out of an overflowing laundry basket, pair up, roll themselves into neat rows in the woven basket. A lone sock waits until its partner appears.
- Live catalog check confirmed 480p, 16:9, and 2–30 s. Generated one 10 s, 480p, 16:9 text-to-video job (`gen-vid-1794141781-Hc7MK3PcgBmqHtJz83pj`), reported cost **USD 0.425**, with no retakes. Output: 854×480, 30 fps, 10.03 s. Wan again added an audio track despite `generate_audio: false`, and it was discarded.
- Observed quirk: the laundry basket vanishes midway through the clip. It was accepted as part of the playful motion.
- Post-production: 0.6 s fade-in from cream, the punchline caption „Jedes Ding hat seinen Platz. Sogar die Socken.“ (6.2–9.2 s), the disclosure „KI-generierte Symbolszenen“, a 1 s dissolve into the existing brand end card (logo, Mag. Claudia Plessl, services/region, claudiaplessl.at, „Kostenloses Erstgespräch vereinbaren“), and the brand instrumental at −19.8 LUFS integrated with fades.
- **Delivered:** `/home/nuc8/05_development/44_video/plessl-wan-funny-480p.mp4`. Checked with `ffprobe`: 12.5 s, 854×480, 30 fps, 375 frames, H.264 High plus AAC 48 kHz, 2,488,744 bytes. SHA-256 `c14a43d9af2c64199552ee5ae61de20b731c6f1b6d6597b344b73dd398420cc2`. Full decode passed, and a one-frame-per-second sheet was visually checked. Audio was measured, not auditioned.
- The root MP4 was added to `.gitignore`. Working files are in the ignored `outputs/plessl-wan-funny/`. Session OpenRouter spend is now USD 3.01. Next: user review. Earlier open items (credential rotation, film review) are unchanged.

### README update — 8 November 2026

- Updated [readme.md](readme.md): the status badge now reads "Four Films", plus a landscape-films table (Seedance marketing film and funny Wan clip, with model, output, and cost), a note on the Wan audio quirk and the AI-scene disclosure, how to load the OpenRouter key without the repository, and links to the skill and video guide. Removed the stale "reusable OpenRouter client remains future work" line, since the skill now covers that workflow.

### Funny clip revision — 8 November 2026

- User requested removing the „KI-generierte Symbolszenen“ label from `plessl-wan-funny-480p.mp4`. The previous version was backed up to the ignored `outputs/plessl-wan-funny/plessl-wan-funny-480p.with-label.mp4`. The clip was re-rendered from the same Wan source with identical caption, end card, and music, and no new generation (no cost).
- Checked with `ffprobe`: 12.5 s, 854×480, 30 fps, 375 frames, H.264 + AAC, 2,478,742 bytes. SHA-256 `bd8c2a33f1ebba78d97649526a4105d0e99fe153092f80e162ac8856c13fa806`. Full decode passed, and a frame at 4 s was checked to confirm the label is gone. The Seedance marketing film still carries its label.

### AI seal added to funny clip — 8 November 2026

- User requested placing the user-supplied seal `KI-generiertes Bild – Minimalistisches Siegel.png` (1285×1224 RGBA, sage/blush, "KI-GENERIERT") small in the upper right of `plessl-wan-funny-480p.mp4`.
- The previous label-free version was backed up as the ignored `outputs/plessl-wan-funny/plessl-wan-funny-480p.no-label.mp4`. The clip was re-rendered from the same Wan source with the seal scaled to 80×76 px at 14 px from the right edge and 12 px from the top. It fades in at 0.5 s and out by 9.2 s, so it does not appear on the end card. No new generation, no cost.
- Checked with `ffprobe`: 12.5 s, 854×480, 375 frames, H.264 + AAC, 2,493,921 bytes. SHA-256 `f6d22c60b03ee419af35aadd619637c6219c584477e9d2b287cb6145b49edac0`. Full decode passed, and the frame at 4 s plus a zoomed crop were visually checked. "KI-GENERIERT" is legible, but the seal's small subline is not legible at 480p.
- The seal source PNG in the project root is untracked and was not committed.
- Revision: the user found the 80 px seal too large. The 80 px version was backed up as the ignored `outputs/plessl-wan-funny/plessl-wan-funny-480p.seal-80.mp4`, and the clip was re-rendered with the seal at **56×53 px**, 12 px from the right edge and 10 px from the top, with the same timing. Checked with `ffprobe`: 12.5 s, 854×480, 375 frames, 2,489,760 bytes. SHA-256 `2eca93c2bc7b9151bbf8935117f52fc91ec999191df1bb13e6e4f42af875ad2c`. Full decode passed, and the frame at 4 s was visually checked. At this size „KI-GENERIERT“ is very small but still recognisable as a seal.
- Revision 2: the user asked for a smaller seal again. The 56 px version was backed up as the ignored `outputs/plessl-wan-funny/plessl-wan-funny-480p.seal-56.mp4`, and the clip was re-rendered with the seal at **44×42 px**, 10 px from the right edge and 8 px from the top, with the same timing. Checked with `ffprobe`: 12.5 s, 854×480, 375 frames, 2,486,173 bytes. SHA-256 `261ec15c8ef98a483b920ec819ee9e3eba45f01692f02a88c1d5183fe0f70060`. Full decode passed, and the frame at 4 s was visually checked. The seal shape and icon remain recognisable, but its text is no longer legible at 480p.

### AI seal added to Seedance marketing film — 8 November 2026

- User requested the same seal on `plessl-seedance-marketing-480p.mp4`. The previous version was backed up as the ignored `outputs/plessl-seedance-marketing/plessl-seedance-marketing-480p.no-seal.mp4`.
- Re-rendered from the same three Seedance segments with the identical edit. The 44×42 px seal sits 10 px from the right edge and 8 px from the top. The readable text label „KI-generierte Symbolszenen“ was kept and moved directly below the seal, aligned to its right edge, because the seal's text is illegible at 44 px and this film shows realistic interiors. Both fade in at 0.6 s and out by 16.3 s, so neither appears on the end card. No new generation, no cost.
- Checked with `ffprobe`: 20.33 s, 854×480, 24 fps, 488 frames, H.264 + AAC, 3,055,781 bytes. SHA-256 `8e11f765cbec42943dab468911723af008eeec7c51ee840ad47566d408622fc8`. Full decode passed, and the frame at 8 s plus a zoomed crop were visually checked.

## Three more funny Wan 3.0 clips — 4 December 2026

- User requested three more funny 480p videos like `plessl-wan-funny-480p.mp4`, using `alibaba/wan-3.0` through the openrouter-video skill.
- Live catalog check confirmed 480p, 16:9, and 2–30 s. The OpenRouter key authenticated with about USD 49.81 remaining before the jobs.
- Generated three 10 s, 480p, 16:9 text-to-video jobs in parallel, one per concept, with no retakes and no client assets uploaded. All are set in the same calm Viennese period apartment with the cream/sage/blush palette:

| Clip | Concept | Job ID | Reported cost | Caption |
| --- | --- | --- | ---: | --- |
| Books | Scattered books stand up, waddle to the oak shelf and line up by colour | `gen-vid-1796372814-TR9ZLqBAUQ8u7ZRdGBiv` | USD 0.30 | „Ordnung kann so leicht sein. Zumindest im Film.“ |
| Cushions | Cushions hop onto the sofa into a neat row; a late blush cushion squeezes into the middle | `gen-vid-1796372814-drN0D7nFVsKcJlXsW6LV` | USD 0.30 | „Von selbst räumt sich leider nichts auf. Dabei helfen wir.“ |
| Shoes | Shoes in the hallway pair up and park on the shoe rack; a small pink pair arrives last | `gen-vid-1796372814-K4OOXGgWdrMdBzRttH63` | USD 0.30 | „Alle finden ihren Platz. Auch die Nachzügler.“ |

- **Total reported cost: USD 0.90.** Each job reported USD 0.30 for 10 s (USD 0.03 per second), lower than the USD 0.425 reported for the 10 s clip on 8 November. The catalog still lists USD 0.05 per second at 480p; the reason for the lower charge was not investigated.
- Each source was natively 854×480, 30 fps, 10.0 s. Unlike the earlier Wan jobs, these three contained a video stream only, with no audio track.
- Observed quirks: the cushion blanket is draped rather than folded as prompted, and the shoes clip ends with a dark shoe and the small pink pair on top of the rack rather than the prompted "helping" gesture. Both were accepted as playful motion.
- Post-production is identical to the first funny clip: 0.6 s fade-in from cream, caption at 6.2–9.2 s, the 44×42 px AI seal in the upper right (0.5–9.2 s, not on the end card), a 1 s dissolve into the existing brand end card, and the brand instrumental with fades. Script: `outputs/plessl-wan-funny-more/finish.sh`.
- **Delivered** (each checked with `ffprobe`: 12.5 s, 854×480, 30 fps, 375 frames, H.264 High plus AAC stereo 48 kHz; full FFmpeg decode passed; music measured −19.2 LUFS integrated, not auditioned):

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-books-480p.mp4` | 1,889,835 | `8f55b5cad0483f0df518d56d74a2fae7ef591a1b71e4f4bd0489d6b440df4344` |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-cushions-480p.mp4` | 1,873,275 | `fdd2335cd0d10f7930e385d1de5b4837748d40e41fd982bf6145377e21644b09` |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-shoes-480p.mp4` | 2,113,301 | `1972a90044c79f9a5102d0889ba922349d758e43fd0cd49b307b5b7734732b0c` |

- One-frame-per-second sheets of all three sources and of the finished books and shoes clips were visually checked; the finished cushions clip was checked by `ffprobe` and decode only.
- The root MP4s are ignored via `/plessl-wan-funny-*-480p.mp4`. Working files are in the ignored `outputs/plessl-wan-funny-more/`.
- User reaffirmed that session information should be updated, committed, and pushed automatically.
- Next: user review of the three clips (motion, captions, music level). Earlier open items (credential rotation, Seedance film review) are unchanged.

### README update — 4 December 2026

- User requested updating the README film table. Updated [readme.md](readme.md): the status badge now reads "Seven Films", the landscape-films table lists the books, cushions, and shoes clips (model, output, USD 0.30 each), the section heading covers both dates, and the notes on the AI marking and the Wan audio quirk reflect the newer clips.

## Three room-themed funny Wan 3.0 clips — 4 December 2026

- User requested another three funny videos with Wan 3.0, themed kitchen, bathroom, and bedroom ("sleepingroom").
- Live catalog check again confirmed 480p, 16:9, and 10 s. Generated three 10 s, 480p, 16:9 text-to-video jobs in parallel with `alibaba/wan-3.0` through the openrouter-video skill, with no retakes and no client assets uploaded. Same Viennese period apartment look and cream/sage/blush palette as before.

| Clip | Concept | Job ID | Reported cost | Caption |
| --- | --- | --- | ---: | --- |
| Kitchen | Lids roll along the worktop to their pots; the pots stack and move into the cabinet; one small pot and lid stay out | `gen-vid-1796373397-cUhA2uoC7O3Xihp8Plwj` | USD 0.30 | „Jeder Topf findet seinen Deckel. Und seinen Platz.“ |
| Bathroom | Towels roll themselves into a pyramid on the shelf; a rubber duck settles on top | `gen-vid-1796373397-SB55u1tLU8SiH26ZmrSj` | USD 0.30 | „Alles hat seinen Platz. Sogar die Ente.“ |
| Bedroom | The clothes heap on the chair hangs and folds itself into the wardrobe; the bed makes itself; the wardrobe closes | `gen-vid-1796373397-TZVlIPBAmqmeGWbG13FW` | USD 0.30 | „Der Kleiderstuhl hat ausgedient. Endlich wieder nur ein Stuhl.“ |

- **Total reported cost: USD 0.90** (USD 0.30 each). Today's OpenRouter spend is USD 1.80 for six clips.
- Each source was natively 854×480, 30 fps, 10.0 s, with a video stream only.
- Observed quirk: in the bedroom clip the clothes heap starts on the floor around the chair rather than on it, and the chair's prompted "relieved shake" is not evident in the sampled frames. Accepted.
- Post-production is identical to the other funny clips (cream fade-in, caption at 6.2–9.2 s, 44×42 px AI seal until 9.2 s, 1 s dissolve to the brand end card, brand instrumental). Script: `outputs/plessl-wan-funny-rooms/finish.sh`.
- **Delivered** (each checked with `ffprobe`: 12.5 s, 854×480, 30 fps, 375 frames, H.264 High plus AAC stereo 48 kHz; full FFmpeg decode passed; music measured −19.2 LUFS integrated, not auditioned):

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-kitchen-480p.mp4` | 2,138,505 | `a29c20ce38332659aae53198728eee94e259d25c2b8e8d16a78e2302ede94bf4` |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-bathroom-480p.mp4` | 2,159,727 | `45b7f6f19f71f0444ab9551557be9d03bbdc534fdf73a1c90dd77b2c3142aa64` |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-bedroom-480p.mp4` | 2,134,025 | `9fcb2a1bab6c90e13ecf96ca58d228b626fb7bb7e1aab7e4d7f73740a61c961a` |

- One-frame-per-second sheets of all three sources, and four frames of each finished clip (scene, caption, dissolve, end card), were visually checked.
- The root MP4s are covered by the existing `/plessl-wan-funny-*-480p.mp4` ignore rule. Working files are in the ignored `outputs/plessl-wan-funny-rooms/`.
- Updated [readme.md](readme.md): badge now "Ten Films", three new rows in the landscape-films table.
- Next: user review of the six December clips. Earlier open items (credential rotation, Seedance film review) are unchanged.

## Office, garage, and cellar funny Wan 3.0 clips — 4 December 2026

- User requested another three funny videos with Wan 3.0, themed office, garage, and cellar, and asked for the session information to be updated, committed, and pushed when finished.
- Generated three 10 s, 480p, 16:9 text-to-video jobs in parallel with `alibaba/wan-3.0` through the openrouter-video skill, with no retakes and no client assets uploaded. The catalog values (480p, 16:9, 10 s) were confirmed earlier the same day and not re-queried for this batch.

| Clip | Concept | Job ID | Reported cost | Caption |
| --- | --- | --- | ---: | --- |
| Office | Loose paper flutters into binders, the binders line up on the shelf, pens jump into the cup, a late sheet follows | `gen-vid-1796373865-LtaQyZA6rLphOnSBv1mo` | USD 0.30 | „Papierkram, der sich selbst ablegt. Davon träumen wir alle.“ |
| Garage | Tools hang themselves on the sage pegboard, the hose coils onto the wall, the pink bicycle hangs itself up | `gen-vid-1796373865-Oy515OCX1O1O0RHCUz5A` | USD 0.30 | „Jedes Werkzeug an seinem Haken. Na gut, fast jedes.“ |
| Cellar | Boxes and preserving jars fill the shelves in a vaulted cellar, the sled and rug stand aside, one jar stays on the floor | `gen-vid-1796373866-nZdO10t3VPQIMDXa64Ho` | USD 0.30 | „Im Keller ist noch Platz. Man muss ihn nur finden.“ |

- **Total reported cost: USD 0.90** (USD 0.30 each). Today's OpenRouter spend is USD 2.70 for nine clips.
- Each source was natively 854×480, 30 fps, 10.0 s, with a video stream only.
- Captions were chosen after viewing the footage. Observed deviations from the prompts: in the garage many tools stay scattered on the floor and the bicycle hangs vertically on the wall rather than parking upright (the caption plays on the leftover tools); in the cellar the last jar stays on the floor and the sled leans against the wall rather than hanging on a hook; in the office the cable disappears rather than coiling visibly at the end. All accepted.
- Post-production is identical to the other funny clips (cream fade-in, caption at 6.2–9.2 s, 44×42 px AI seal until 9.2 s, 1 s dissolve to the brand end card, brand instrumental). Script: `outputs/plessl-wan-funny-rooms2/finish.sh`.
- **Delivered** (each checked with `ffprobe`: 12.5 s, 854×480, 30 fps, 375 frames, H.264 High plus AAC stereo 48 kHz; full FFmpeg decode passed; music measured −19.2 LUFS integrated, not auditioned):

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-office-480p.mp4` | 1,972,771 | `1c5a458245919cc35f34f3c5af9c3de53de66b0e6c328a4dc6382df6c8a001fe` |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-garage-480p.mp4` | 2,287,211 | `1b2104be5750fd0127b7c639a2a37dca9b36dcb0a8b1261b46eba6fe4c9939a2` |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-cellar-480p.mp4` | 2,613,968 | `b78c8386be830ef03480ea652e5c2ee17b0234aa3d7ad53e7a0c39ee21fe9147` |

- One-frame-per-second sheets of all three sources, and four frames of each finished clip (scene, caption, dissolve, end card), were visually checked.
- The root MP4s are covered by the existing `/plessl-wan-funny-*-480p.mp4` ignore rule. Working files are in the ignored `outputs/plessl-wan-funny-rooms2/`.
- Updated [readme.md](readme.md): badge now "Thirteen Films", three new rows in the landscape-films table.
- Next: user review of the nine December clips. Earlier open items (credential rotation, Seedance film review) are unchanged.

## Garden, balcony, and children's room funny Wan 3.0 clips — 4 December 2026

- User requested another three funny videos with Wan 3.0, themed garden, balcony, and children's room, and again asked for the session information to be updated, committed, and pushed when finished.
- Generated three 10 s, 480p, 16:9 text-to-video jobs in parallel with `alibaba/wan-3.0` through the openrouter-video skill, with no retakes and no client assets uploaded. The catalog values (480p, 16:9, 10 s) were confirmed earlier the same day and not re-queried for this batch.

| Clip | Concept | Job ID | Reported cost | Caption |
| --- | --- | --- | ---: | --- |
| Garden | Tools hop into the sage-green shed, terracotta pots line up on the shelf, the hose coils itself, a garden gnome takes its place by the roses | `gen-vid-1796382494-joFMiKEboysYkmBLZ21E` | USD 0.30 | „Ordnung wächst nicht von allein. Der Zwerg passt jetzt auf.“ |
| Balcony | Table and chairs unfold, cushions land on the seats, geraniums hop into the railing boxes, fairy lights glow, a pot of basil lands on the table | `gen-vid-1796382494-jtoulmXgLFiQsaDPvx8z` | USD 0.30 | „Kleiner Balkon, viel Platz. Sogar fürs Basilikum.“ |
| Children's room | Blocks jump into the toy chest, plush animals march off, cars and books park on the shelf, a teddy bear tucks itself into bed | `gen-vid-1796382494-MrEpFVey2xnLjw7UmVFc` | USD 0.30 | „Aufräumen im Kinderzimmer? Ein Kinderspiel.“ |

- **Total reported cost: USD 0.90** (USD 0.30 each). Today's OpenRouter spend is USD 3.60 for twelve clips.
- Each source was natively 854×480, 30 fps, 10.0 s, with a video stream only. All three followed their prompts closely in the sampled frames; captions were chosen after viewing the footage.
- Post-production is identical to the other funny clips (cream fade-in, caption at 6.2–9.2 s, 44×42 px AI seal until 9.2 s, 1 s dissolve to the brand end card, brand instrumental). Script: `outputs/plessl-wan-funny-rooms3/finish.sh`.
- **Delivered** (each checked with `ffprobe`: 12.5 s, 854×480, 30 fps, 375 frames, H.264 High plus AAC stereo 48 kHz; full FFmpeg decode passed; music measured −19.2 LUFS integrated, not auditioned):

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-garden-480p.mp4` | 3,912,026 | `a719348057343b2bdf82864706230e70a060c9b1e896530bab832609837b6c3e` |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-balcony-480p.mp4` | 3,523,313 | `198b88edbe53510ab11a468f365895a57bd6e350723c129ff6b7d9f23bef6265` |
| `/home/nuc8/05_development/44_video/plessl-wan-funny-kidsroom-480p.mp4` | 2,416,236 | `7d222b28d91daaf60bd2ad5172b66153bae241a70e2d254bd09920811d62966d` |

- One-frame-per-second sheets of all three sources, and four frames of each finished clip (scene, caption, dissolve, end card), were visually checked.
- The root MP4s are covered by the existing `/plessl-wan-funny-*-480p.mp4` ignore rule. Working files are in the ignored `outputs/plessl-wan-funny-rooms3/`.
- Updated [readme.md](readme.md): badge now "Sixteen Films", three new rows in the landscape-films table.
- Next: user review of the twelve December clips. Earlier open items (credential rotation, Seedance film review) are unchanged.

## HappyWan model test and three-model comparison — 27 December 2026

- User requested a test of `alibaba/happywan` and a comparison table with `alibaba/wan-3.0` and `bytedance/seedance-2.5`.
- Live catalog check: `alibaba/happywan` (canonical `happywan-20261207`) supports 480p/720p/1080p, 2–45 s, six aspect ratios, first/last frame, audio, seed, and the tasks generate, edit, and extend. A faster `alibaba/happywan-prime` also lists 4K.
- Submitted one HappyWan job with the same generic text-to-video request as the 8 November tests (5 s, 480p, 16:9, `generate_audio: false`, no client assets). The Wan and Seedance clips from 8 November were reused, not regenerated.

| | HappyWan | Wan 3.0 | Seedance 2.5 |
| --- | --- | --- | --- |
| Job ID | `gen-vid-1798374123-hHJRaGyPnecsXPQbz8W4` | `gen-vid-1794138135-dTuVW4ixLoZVis1KtFsS` | `gen-vid-1794138135-KfDMb8pqbTb465gaBnlg` |
| Date | 2026-12-27 | 2026-11-08 | 2026-11-08 |
| Reported cost (5 s) | USD 0.25 | USD 0.2125 | USD 0.5183 |
| Time to completion | ~1 min 41 s | ~3 min | ~2 min |
| Output (`ffprobe`) | 854×480, 24 fps, 5.04 s, H.264 | 854×480, 30 fps, 5.04 s, H.264 | 854×480, 24 fps, 5.04 s, H.264 |
| Audio track despite `generate_audio: false` | No | Yes | No |
| Video bitrate | 2.1 Mbit/s | 3.2 Mbit/s | 3.6 Mbit/s |

- The HappyWan file passed a full FFmpeg decode. One-frame-per-second sheets and a mid-clip frame of all three clips were visually checked; motion was not reviewed in playback. HappyWan gave the brightest and most completely furnished room, but a bouclé-like sofa instead of linen. Wan 3.0 matched the linen sofa most literally. Seedance 2.5 was the most cinematic and the darkest.
- The OpenRouter endpoints API currently reports a 40% discount for Wan 3.0 and none for the other two. USD 0.05 less 40% is USD 0.03 per second, which matches the USD 0.30 charged per 10 s clip on 4 December and likely explains that lower price.
- Limitation: one clip per model, an almost static scene, and different test dates. This does not test object motion, which the funny clips depend on.
- Files are in the ignored `outputs/or-test-happywan-5s-480p/`. SHA-256 of `video.mp4`: `b4b8bc2975fd5e3db1b48f5f5d0896abadeabe192729957015770fc2c9982c43`. Spend: USD 0.25.
- Also new in the catalog and untested: `bytedance/seedance-2.6` and `bytedance/seedance-2.6-flash`.
- Next: user decides whether to run a motion-heavy comparison. Earlier open items (credential rotation, Seedance film review, review of the twelve December clips) are unchanged.

## Two private HappyWan Christmas clips — 27 December 2026

- User requested two funny 20-second 480p videos with `alibaba/happywan`, each based on a private photo they supplied. These are personal clips, unrelated to the claudiaplessl.at films.
- Each photo was downscaled to 1280×720, stripped of metadata, and sent as `first_frame`. Both jobs used `duration: 20`, `resolution: "480p"`, `aspect_ratio: "16:9"`, `generate_audio: true`, and a prompt timed in 4-second beats with "no speech". There were no retakes.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Kitten and powdered-sugar cookie | `gen-vid-1798374845-pYfrm3HmCIGZgFktS0MA` | USD 1.00 | ~4 min 52 s | 854×480, 24 fps, 20.04 s, H.264 + AAC |
| Reindeer and Santa hat | `gen-vid-1798374923-Hbvd7pOYFLSRlZMZIuD2` | USD 1.00 | ~5 min 9 s | 854×480, 24 fps, 20.04 s, H.264 + AAC |

- Both files passed a full FFmpeg decode, and one-frame-per-second sheets were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned.
- HappyWan followed the timed beats closely in both clips. Observed deviation: the reindeer's red nose turns brown from about 11 s onward.
- Privacy: the photos and finished videos stay local and are excluded through `.git/info/exclude`, so their file names are not published. Working files are in the ignored `outputs/happywan-kitten-20s-480p/` and `outputs/happywan-reindeer-20s-480p/`.
- OpenRouter spend on 27 December: USD 2.25 (0.25 for the model test, 2.00 for these clips).

### Session handoff — 27 December 2026

- Published in this session: `241a942` (HappyWan test and three-model comparison) and `739ee40` (two private Christmas clips).
- Current model choice: Wan 3.0 remains the recommendation for short 480p clips while its 40% discount lasts (USD 0.03 per second against USD 0.05 for HappyWan). HappyWan suits clips longer than 30 s and followed timed multi-beat prompts well in the two 20 s clips.
- Open items:
  1. **User review** of the two private clips with sound. In the reindeer clip, check one face that the source photo shows only in profile, the nose that turns brown from about 11 s, and the closing wink, which looks more like both eyes closing. A retake would cost about USD 1.00 and has not been requested.
  2. **Consent:** confirm that everyone shown agrees before either private clip is shared.
  3. Motion-heavy comparison of HappyWan with Wan 3.0 (about USD 0.50) was offered and not decided. `bytedance/seedance-2.6` is untested.
  4. Carried over: rotation of the credentials exposed on 8 November, review of the Seedance marketing film, and review of the twelve December clips.

## Two more HappyWan funny clips: Santa's phone call and Claudia's portrait — 27 December 2026

- User requested two more funny videos from supplied photos, with the same model and settings as the two Christmas clips above: `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `generate_audio: true`, photo as `first_frame`, prompt timed in 4-second beats, "no speech". There were no retakes.
- **Consent:** the second photo is a portrait of Claudia. The user confirmed before upload that Claudia's written consent has been given. This lifts the earlier "no portrait upload" rule for this photo and this clip only.
- The portrait photo is upright (4:5), so the user chose `aspect_ratio: "3:4"` for it. It was cropped by 71 px on the left and scaled to 960×1280. The Santa photo was scaled to 1280×720 and used with `16:9`. Metadata was stripped from both.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Santa's secret phone call | `gen-vid-1798376454-N7FydSpz7zmEgJmCBUAZ` | USD 1.00 | ~5 min 18 s | 854×480, 24 fps, 20.04 s, H.264 + AAC |
| Claudia's portrait and the striped sock | `gen-vid-1798376744-Niekw2iPzC9gB2NiQSQO` | USD 1.00 | ~5 min 13 s | 560×752, 24 fps, 20.04 s, H.264 + AAC |

- Both files passed a full FFmpeg decode. One-frame-per-second sheets and enlarged frames of the key moments were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned.
- Both clips followed the timed beats closely. Observed deviations: Santa's hand and bell cover his face from about 5 to 8 s, and part of his back stays visible while he hides behind the sofa. In the portrait clip the first sock passes in front of the face for a moment at about 9 s before it lands on the shoulder.
- Neither clip carries the AI seal, the same as the two earlier HappyWan clips.
- Privacy: photos and finished videos stay local and are excluded through `.git/info/exclude`. Working files are in the ignored `outputs/happywan-santa-call-20s-480p/` and `outputs/happywan-portrait-20s-480p/`. The README film table was not changed.
- After delivery the user renamed the portrait clip and removed the Santa clip from the project root. The generated originals of both remain in the ignored `outputs/` folders above. The user confirmed again that the portrait shows Claudia.
- OpenRouter spend on 27 December is now USD 4.25 (2.25 earlier, 2.00 for these clips).

### Session handoff — 27 December 2026 (updated)

- Open items:
  1. **User review** of all four private clips with sound. The notes on the reindeer clip in the previous handoff still apply.
  2. **Consent:** confirm that everyone shown agrees before a clip is shared. Written consent is confirmed for Claudia's portrait clip only.
  3. Decide whether Claudia's portrait clip stays private or becomes a brand film. If it is published, add the AI seal and a README entry first.
  4. Carried over: motion-heavy comparison of HappyWan with Wan 3.0 (about USD 0.50), rotation of the credentials exposed on 8 November, review of the Seedance marketing film, and review of the twelve December clips.

## Three private HappyWan portrait clips — 29 December 2026

- User requested three funny videos, each from one photo of a private portrait series, with the same properties as the 27 December portrait clip: `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `aspect_ratio: "3:4"`, `generate_audio: true`, photo as `first_frame`, prompt timed in 4-second beats, "no speech".
- **Consent:** the user confirmed before each upload that the person shown has agreed. The confirmation covers the whole photo series in the user's local folder. It covers uploading and generating, not publishing.
- The photos (1024×1536) were cropped to 1024×1365, scaled to 960×1280, and stripped of metadata.
- A live catalog check on 29 December showed unchanged HappyWan limits and price (USD 0.05 per second at 480p), so about USD 1.00 is expected per clip.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Evening salon and the sparrow | `gen-vid-1798559348-9x59eLCt9PdXfPLmreIp` | USD 1.00 | ~3 min 51 s | 560×752, 24 fps, 20.04 s, H.264 + AAC |
| Evening lounge and the toy duck | `gen-vid-1798559354-YRXmZaYfuiY89GztCARC` | USD 1.00 | ~4 min 8 s | 560×752, 24 fps, 20.04 s, H.264 + AAC |
| Orange studio and the soap bubbles | `gen-vid-1798559400-6cVGiVxtZPtn7GsHjaCR` | USD 1.00 | ~4 min 33 s | 560×752, 24 fps, 20.04 s, H.264 + AAC |

- All three files passed a full FFmpeg decode. One-frame-per-second sheets and closer frame sequences of key moments were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned. There were no retakes.
- Observed deviations:
  - Salon: the top of the sparrow's head is slightly cut off by the frame in the last few seconds.
  - Lounge: the elbow slip did not happen, the duck's bow is very small, and the blazer stays open instead of closed.
  - Orange studio: the first bubble drifts in front of the glasses instead of settling on the nose, and the beats run about 2 s early, which leaves a longer laugh at the end.
- Privacy: photos, videos, and their file names stay out of Git (`outputs/` is ignored, and local names are in `.git/info/exclude`). The README film table is not changed.

### Session handoff — 29 December 2026

- The three finished videos were moved out of the project to the user's local photo folder, as requested. Cropped frames, prompts, requests, job data, and frame sheets remain in the ignored `outputs/happywan-salon-20s-480p/`, `outputs/happywan-bar-20s-480p/`, and `outputs/happywan-orange-20s-480p/`.
- OpenRouter spend on 29 December: USD 3.00.
- New open items: user review of the three clips with sound, and the user's decision on a retake of the lounge clip (about USD 1.00, not requested). Confirm consent to publishing before any of them is shared publicly.
- Open items from 27 December are unchanged: user review of the four private clips, consent before sharing, the decision on Claudia's portrait clip, the motion comparison, credential rotation, review of the Seedance film, and review of the twelve December clips.

## Fourth private HappyWan portrait clip with a white kitten — 29 December 2026

- User requested one more funny video from the same private portrait series, with the same properties as the three clips above and a cozy little white cat added. The consent the user confirmed for the whole series covers this photo.
- The kitten was added through the prompt only. The photo (1024×1536) was cropped to 1024×1365, scaled to 960×1280, stripped of metadata, and sent as `first_frame`.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Beige studio and the white kitten | `gen-vid-1798559834-XlE1KED4feKmMCGDsTeK` | USD 1.00 | ~3 min 51 s | 560×752, 24 fps, 20.04 s, H.264 + AAC |

- The file passed a full FFmpeg decode. A one-frame-per-second sheet and a closer sequence of the kitten's entrance were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned. There was no retake.
- The clip follows the timed beats closely: the kitten pops out from behind the lapel, both yawn, and it falls asleep under the chin. Observed deviations: the kitten appears about 1 s early, and its paw touches the cheek and chin rather than the glasses, which only slip slightly.

### Session handoff — 29 December 2026 (updated)

- All four clips of the series are finished and were moved to the user's local photo folder. Working files for this clip remain in the ignored `outputs/happywan-cat-20s-480p/`. The README film table is not changed.
- OpenRouter spend on 29 December is now USD 4.00 (3.00 for the first three clips, 1.00 for this one).
- The user replied "perfect" to the first three clips, so the optional retake of the lounge clip is not planned.
- Open items: user review of the kitten clip with sound, and consent to publishing before any of the four clips is shared publicly. The open items from 27 December are unchanged.

## Three private HappyWan family clips — 29 December 2026

- User requested three more funny videos from private pictures, with the same properties as the clips above: `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `generate_audio: true`, picture as `first_frame`, prompt timed in 4-second beats, "no speech". These pictures are landscape, so `aspect_ratio: "4:3"` was used instead of `3:4`. The user asked for a white kitten in the third clip.
- The request said "funny image" for the first one. It was read as a video because "same properties as last time" refers to the video settings.
- Two sources are illustrated cards with lettering (1536×1024, 3:2). HappyWan has no 3:2, and cropping would have cut the lettering. The canvas was extended by 128 px instead: the tablecloth downward in one, the painted sky upward in the other. The third source is a photo (1600×1200), cropped to 1040×780 for larger faces. All first frames are 1280×960 without metadata.
- For the cards, the prompt says that the lettering is printed on the paper and stays still. The headings remained correct and sharp in all checked frames.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Birthday card: the queen and the dishes | `gen-vid-1798571440-sI9MlSorS4XL4SVXpiVY` | USD 1.00 | up to ~6 min 7 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |
| Birthday card: convertible and galloping cow | `gen-vid-1798571547-4UobvPBpgOMxMchQjOUG` | USD 1.00 | up to ~5 min 4 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |
| Dining table and the white kitten | `gen-vid-1798571597-1LaeP8yXcQMcByaw1Jdf` | USD 1.00 | up to ~5 min 15 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |

- All three files passed a full FFmpeg decode. One-frame-per-second sheets were visually checked, plus enlarged key frames of the convertible and kitten clips. Motion was not reviewed in playback and audio was measured, not auditioned. There were no retakes.
- Observed deviations:
  - Dishes: the raised brush covers part of the speech bubble from about 17 s.
  - Convertible: the speech bubble fades out after about 5 s, and no clear wink was seen.
  - Kitten: the napkin keeps its folded shape and disappears at about 10 s instead of landing on the table. The small print on the shirt is garbled.
- Privacy: pictures, videos, and their file names stay out of Git. The README film table is not changed.

### Session handoff — 29 December 2026 (evening)

- The three finished videos are in the user's local photo folder, as requested. Working files remain in the ignored `outputs/happywan-birthday-20s-480p/`, `outputs/happywan-cabrio-20s-480p/`, and `outputs/happywan-dinner-cat-20s-480p/`.
- OpenRouter spend on 29 December is now USD 7.00 (4.00 earlier, 3.00 for these clips).
- Open items: user review of the three clips with sound. Consent of the two people shown was not discussed for these clips; confirm it before any of them is shared publicly. All earlier open items are unchanged.

## Second version of the three family clips with new pictures — 29 December 2026

- User supplied new versions of the three family pictures and requested the same three videos again. Prompts and settings are identical to the previous three clips (checked with `diff`): `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `aspect_ratio: "4:3"`, `generate_audio: true`, picture as `first_frame`.
- First frames were prepared to match the earlier framing at 1280×960. The two cards (1536×1024) were scaled and extended with the tablecloth and sky strips from the earlier first frames, colour-matched at the seam. The photo (1448×1086) was cropped to 940×705 and scaled up.
- A live catalog check before submission showed an unchanged price (USD 0.05 per second at 480p).

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Birthday card: the queen and the dishes | `gen-vid-1798573130-DqE7ywDGE71ebbexgX4L` | USD 1.00 | up to ~4 min 27 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |
| Birthday card: convertible and galloping cow | `gen-vid-1798573138-zrXLym37Cb0LMFwSr0m2` | USD 1.00 | up to ~4 min 39 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |
| Dining table and the white kitten | `gen-vid-1798573147-0Q0S4RcHEwX06WgYImVi` | USD 1.00 | up to ~4 min 14 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |

- All three files passed a full FFmpeg decode. One-frame-per-second sheets and enlarged key frames of each clip were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned. There were no retakes.
- Observed deviations:
  - Dishes: the speech bubble disappears at about 18 s, when the brush is raised, and does not return. Falling confetti briefly covers part of the heading.
  - Convertible: the speech bubble now stays to the end, but the raised candles touch its edge in the last two seconds.
  - Kitten: as before, the napkin keeps its folded shape and disappears at about 10 s. The small print on the shirt was already garbled in the supplied picture.
- Privacy: pictures, videos, and their file names stay out of Git. The README film table is not changed.

### Session handoff — 29 December 2026 (night)

- The three new videos were copied to the user's local photo folder next to the earlier versions, which were not overwritten. Working files are in the ignored `outputs/happywan-birthday-younger-20s-480p/`, `outputs/happywan-cabrio-younger-20s-480p/`, and `outputs/happywan-dinner-cat-younger-20s-480p/`.
- OpenRouter spend on 29 December is now USD 10.00 (7.00 earlier, 3.00 for these clips).
- Open items: user review of the new clips with sound, and the user's decision on a retake of the dishes clip because of the speech bubble (about USD 1.00, not requested). Consent of the two people shown is still not discussed; confirm it before any clip is shared publicly. All earlier open items are unchanged.

## Two private HappyWan group clips with a white kitten; Kling and Seedance 2.6 checked — 30 December 2026

- User requested two funny videos, each from one private group photo, with the same properties as the clips of 29 December and a cozy little white cat added: `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `generate_audio: true`, photo as `first_frame`, prompt timed in 4-second beats, "no speech".
- **Kling 4.5 Preview** was the first choice for the dinner table clip, but OpenRouter's live video catalog has no Kling model. fal.ai lists it as `kling/v4.5-preview/image-to-video` (3–45 s, 480p draft or 1080p, USD 0.066 per second at 480p, about USD 1.32 for 20 s; [model page](https://fal.ai/kling-4.5), checked 30 December). The user has no fal.ai key, so nothing was sent there and HappyWan was used. A prepared but unused fal script is in the ignored `outputs/` folder.
- **Seedance 2.6 Flash** (`bytedance/seedance-2.6-flash`) was tried with the dinner table photo at 720p and rejected with HTTP 400 before a job was created: "the input image 'content[1]' may contain real person". Photos of real people therefore do not work with this model on OpenRouter; consent makes no difference. No workaround with generated look-alike faces was attempted. The rejected request does not appear in the key's daily usage.
- Seedance 2.6 facts from the live catalog: 4–30 s, no 480p (720p and 1080p; the full model also 4K), first and last frame, audio, seed. Estimated cost of a 20 s 720p clip from the token price: about USD 5.06 (`seedance-2.6`) or USD 2.03 (`seedance-2.6-flash`). The formula width × height × 24 × seconds / 1024 reproduces the billed Seedance 2.5 test of 8 November.
- **Consent:** the user confirmed that everyone in the dinner table photo agrees to upload and a private clip. For the pub photo consent was not discussed. Publishing is not covered for either.
- Preparation: the dinner table photo (1600×900) was scaled to 1280×720 and used with `16:9`, because a crop would have cut people off. The pub photo (1600×900) was cropped to 1200×900 for `4:3` and scaled to 1280×960, which removes uninvolved guests at the next table. Metadata was stripped from both.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Dinner table: the kitten copies the V signs | `gen-vid-1798630386-72nyLkzVArNm04IRv7Yk` | USD 1.00 | ~5 min 8 s | 854×480, 24 fps, 20.04 s, H.264 + AAC |
| Pub: the kitten photobombs and gives a toast | `gen-vid-1798630650-2IrEeaFn6ds2aMip0MBe` | USD 1.00 | ~5 min 27 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |

- Both files passed a full FFmpeg decode. One-frame-per-second sheets and enlarged key frames were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned. There were no retakes.
- Both clips follow the timed beats closely. Observed deviations:
  - Dinner table: a person who is only partly visible in the photo leans into the left edge from about 14.8 to 15.5 s, with a face invented by the model.
  - Pub: the kitten looks larger than "tiny", more like a young cat, and small lettering on the beer mats and one shirt is slightly garbled.
- Privacy: photos, videos, and their file names stay out of Git. The README film table is not changed.

### Session handoff — 30 December 2026

- Both finished videos were copied to the user's local photo folder, as requested. Working files are in ignored `outputs/` folders.
- OpenRouter spend for these clips on 30 December: USD 2.00.
- After delivery the user agreed to the offered crop of the dinner table clip. The invented face reached at most 37 px into the frame, so 40 px were cut on the left and 22 px at the bottom, and the picture was scaled back to 854×480 (H.264 CRF 15, audio copied unchanged). The new file is 20.04 s with 481 frames and passed a full FFmpeg decode. All frames from 14.5 to 15.8 s were checked, and the face is gone. In the opening seconds the crop trims a little of the hair and shoulder of the woman on the left. It was saved next to the uncropped version, which was not overwritten. There was no cost.
- Open items: user review of the clips with sound; consent of the people in the pub photo before that clip is shared. All earlier open items are unchanged.
- The AI seal source `KI-generiertes Bild – Minimalistisches Siegel.png` (1285×1224 RGBA), untracked since 8 November, was added to the repository at the user's request. Its only embedded metadata is a C2PA provenance block (ChatGPT image model, 2026-10-16) without personal data.

## Four private HappyWan clips: two giant glasses, a cat jury, and a kung fu duel — 31 December 2026

- User requested funny videos from three private pictures, with the same properties as the clips of 29 and 30 December: `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `generate_audio: true`, picture as `first_frame`, prompt timed in 4-second beats, "no speech". One of the pictures was requested a second time with a kung fu fight.
- A live catalog check before submission showed unchanged limits and price (USD 0.05 per second at 480p).
- Preparation: the two 3:2 pictures (1536×1024) carry lettering only in the middle or well inside the left edge, so they were cropped to `4:3` and scaled to 1280×960 without cutting it. The comic panel was cropped just inside its black border. The third picture (1672×941) is already 16:9 and was scaled to 1280×720. Metadata was stripped from all of them.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Toast with a giant goblet and two straws | `gen-vid-1798721214-fKfRtX8IGvffBbppKhmM` | USD 1.00 | up to ~4 min 25 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |
| Comic: giant wine glass and surfing duck | `gen-vid-1798721241-kQSXoUFK3KO72f6YU9aK` | USD 1.00 | up to ~4 min 17 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |
| Chef and the cat jury | `gen-vid-1798721296-Bi9E8kaMxrIyGkcOEWkb` | USD 1.00 | up to ~4 min 41 s | 854×480, 24 fps, 20.04 s, H.264 + AAC |
| Chef and the cat jury: kung fu duel | `gen-vid-1798721385-pTW3VDBGHyDMWjeMRzed` | USD 1.00 | up to ~5 min 12 s | 854×480, 24 fps, 20.04 s, H.264 + AAC |

- All four files passed a full FFmpeg decode. One-frame-per-second sheets or denser frame sheets and enlarged key moments were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned. There were no retakes.
- **Speech bubble repaired:** in the comic clip the model faded the bubble out at about 13.5 s, so it was missing for the last 6 s. The bubble was taken from the clip's own frames and laid over the rest of the video, with its tail passing behind the man's head when he leans in (H.264 CRF 15, BT.709 tags kept, audio stream identical by MD5). There was no cost. The script is `restore-bubble.py` in the clip's ignored `outputs/` folder, and the unrepaired version was kept.
- Observed deviations:
  - Toast: the flying cherry (about 7.5 s) and the straws (about 13–14 s) briefly pass in front of the lettering.
  - Comic: the giant glass lifts slightly at about 13 s, and the duck briefly covers the edge of the bubble at about 9 s.
  - Cat jury: small lettering on the shirt is garbled.
  - Kung fu: the cat's paws touch the man's chest at about 10 s instead of gliding past, some white fluff stays on the hob, the floating mushrooms look slightly metallic, and the final laugh is only a smile.
- Privacy: pictures, videos, and their file names stay out of Git. The README film table is not changed.

### Session handoff — 31 December 2026

- All finished videos were copied to the user's local picture folder. Working files are in the ignored `outputs/happywan-one-glass-20s-480p/`, `outputs/happywan-comic-one-glass-20s-480p/`, `outputs/happywan-cat-jury-20s-480p/`, and `outputs/happywan-cat-kungfu-20s-480p/`.
- OpenRouter spend on 31 December: USD 4.00.
- Open items: user review of the four clips with sound. Consent of the people shown was not discussed; confirm it before any clip is shared. All earlier open items are unchanged.

## Private HappyWan clip: kitchen kung fu duel with leek and baguette — 31 December 2026

- User requested one more funny video with a kung fu fight and the same properties as the four clips above. The file name in the request did not exist, so the user was asked and chose a private kitchen photo of two people.
- Preparation: the photo (3264×1836) was cropped to 2700×1519 for larger faces, scaled to 1280×720 for `16:9`, and stripped of metadata.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Kitchen duel with leek and baguette | `gen-vid-1798722458-zJJrrqCIieyOuLIC8AXc` | USD 1.00 | up to ~4 min 26 s | 854×480, 24 fps, 20.04 s, H.264 + AAC |

- The file passed a full FFmpeg decode. Dense frame sheets and enlarged key moments were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned. There was no retake.
- The clip follows the timed beats, from about 2 s early in the middle part. Observed deviations: a second pan appears on the hob at about 3.5 s, and a third baguette half lies on the hob from about 15 s although both people hold one. The pot lid hopping up was not seen in the checked frames.
- The finished video was copied to the subfolder for videos that the user named, where the four earlier clips of this day already are. OpenRouter spend on 31 December is now USD 5.00.
- Open items: user review of the five clips with sound. All earlier open items are unchanged.
- Consent of the two people shown was not discussed; confirm it before the clip is shared.

## Private HappyWan clip: the birthday fire brigade — 31 December 2026

- User requested one more funny video from the same private pictures, with the same properties as the clips above. The picture (1536×1024, with lettering) was cropped to `4:3`, which keeps the lettering whole and trims only the chair and the outer edge of the cake, then scaled to 1280×960 and stripped of metadata.
- A live catalog check before submission showed an unchanged price (USD 0.05 per second at 480p).

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Birthday fire brigade and the trick candles | `gen-vid-1798722894-oQ1p0dGM4BgZEcZC1lAq` | USD 1.00 | up to ~4 min 56 s | 752×560, 24 fps, 20.04 s, H.264 + AAC |

- The file passed a full FFmpeg decode. Dense frame sheets and enlarged views of the toy firefighters and the lettering were visually checked. Motion was not reviewed in playback and audio was measured, not auditioned. There was no retake.
- The clip follows all timed beats closely, including the candles going out together and relighting from left to right. The lettering stays complete and sharp in all checked frames. Observed deviation: the two toy firefighters cheer with raised arms, but a clear high five was not seen.
- Privacy: picture, video, and their file names stay out of Git. The README film table is not changed.

### Session handoff — 31 December 2026 (updated)

- All six videos of this day are in the user's local video folder. Working files for this clip are in the ignored `outputs/happywan-fire-brigade-20s-480p/`.
- OpenRouter spend on 31 December is now USD 6.00.
- Open items: user review of the six clips with sound. Consent of the people shown was not discussed; confirm it before any clip is shared. All earlier open items are unchanged.

## Private HappyWan clip: the mountain bike crowd — 1 January 2027

- User requested a funny mountain bike video with a lot of people from one private picture (a painted-style portrait of one woman), with the same properties as the clips of 31 December: `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `aspect_ratio: "16:9"`, `generate_audio: true`, picture as `first_frame`, prompt timed in 4-second beats, "no speech".
- A live catalog check before submission showed an unchanged price (USD 0.05 per second at 480p). The picture (1672×941) was scaled to 1280×720 and stripped of metadata.
- The picture shows only an indoor portrait, so the prompt moves to the forest trail with a curtain that sweeps across the whole frame at about 3.5 s.

| Clip | Job ID | Reported cost | Time | Output (`ffprobe`) |
| --- | --- | ---: | --- | --- |
| Mountain bike crowd, cow, and mud puddle | `gen-vid-1798799067-P1uOiQYSxyADKAvuRD0F` | USD 1.00 | up to ~4 min 40 s | 854×480, 24 fps, 20.04 s, H.264 + AAC |

- The file passed a full FFmpeg decode. A one-frame-per-second sheet and three denser sheets of the fast parts were visually checked. Motion was not reviewed in playback and audio was measured (mean −27.1 dB, max −6.6 dB), not auditioned. There was no retake.
- The clip follows all timed beats. Observed deviations: the wallpaper rings change, but do not clearly spin like wheels; the twins ride two separate bikes instead of a tandem; the tuba player wears ordinary shorts; the hen and the tuba are not visible in the checked frames after the mud splash; small lettering on the bike frames is garbled.
- Privacy: picture, video, and their file names stay out of Git. The README film table is not changed.
- The finished video is in the user's local picture folder, as requested. Working files are in the ignored `outputs/happywan-mountain-bike-20s-480p/`.
- Open items: user review of the clip with sound. Consent of the person shown was not discussed; confirm it before the clip is shared. All earlier open items are unchanged.

## Private animated nine-panel birthday comic — 1 January 2027

- User requested an animated version with sound of one private picture, a comic page (1254×1254) with nine panels, German speech bubbles, a cyclist, and a cat in a backpack.
- Each panel was cut out, scaled, stripped of metadata, and animated on its own, because faces and lettering would be too small if the whole page were animated at 480p. Settings: `alibaba/happywan`, `duration: 4`, `resolution: "480p"`, `generate_audio: true`, panel as `first_frame`, "no speech, no music".
- **Finding:** with `aspect_ratio` left out, HappyWan kept the shape of each panel (see the sizes below). One panel was tested first for USD 0.20. The lettering stayed complete and sharp in all nine clips, so no repair was needed.

| Panel | Job ID | Reported cost | Output |
| --- | --- | ---: | --- |
| 1: The small birthday ride | `gen-vid-1798799403-2ADF3DIjbkcKjOzyZXzL` | USD 0.20 | 634×644 |
| 2: The cat and the map | `gen-vid-1798799402-M1OOXdB9XlWo0mw5tqqr` | USD 0.20 | 614×666 |
| 3: Across the alpine meadow | `gen-vid-1798799403-HCL3mqZoBUqUutukXndI` | USD 0.20 | 650×628 |
| 4: The steep climb | `gen-vid-1798799403-0wm6gO8fCqCJlOdjIvSF` | USD 0.20 | 650×628 |
| 5: One more bend | `gen-vid-1798799253-FnQ9gU3ugCkXV6axTe7W` | USD 0.20 | 596×686 |
| 6: The endless mountain road | `gen-vid-1798799403-eozXkRmj7gMn0ZwIDGfw` | USD 0.20 | 696×588 |
| 7: Exhausted at the hut | `gen-vid-1798799403-yPNnKAIYut0J0wNbcIGH` | USD 0.20 | 640×640 |
| 8: The birthday cake | `gen-vid-1798799403-35JPtZBmvZcYnYZymXXx` | USD 0.20 | 588×696 |
| 9: The birthday table | `gen-vid-1798799403-ySDV1CfKuEuTcLyz2cZN` | USD 0.20 | 686×596 |

- All nine clips have 97 frames at 24 fps (4.04 s, H.264 + AAC). Total cost: USD 1.80. There were no retakes.
- Assembly without further cost: a camera starts on the whole page, moves from panel to panel, and ends on the whole page with all nine panels moving. The music is an original accordion tune synthesized by a script and timed to the panels; the last panel uses the public-domain melody "Happy Birthday to You". The sounds of the clips were mixed with the music.
- Final video: 960×960, 24 fps, 45.33 s, 1088 frames, H.264 + AAC, 31 MB, −17.1 LUFS. It passed a full FFmpeg decode. A sheet of the whole video, one camera move, and the final frame were visually checked. Motion was not reviewed in playback and the sound was measured, not auditioned.
- Privacy: picture, video, and their file names stay out of Git. The README film table is not changed.

### Session handoff — 1 January 2027

- Both finished videos of this day are in the user's local picture folder. Working files and scripts for the comic are in the ignored `outputs/happywan-comic-nine-panels-480p/`.
- OpenRouter spend on 1 January: USD 2.80 (1.00 mountain bike clip, 1.80 comic).
- Open items: user review of both videos with sound, in particular the music level in the comic. Consent of the person shown was not discussed; confirm it before either video is shared. All earlier open items are unchanged.

## Second animated comic: the birthday dragon — 1 January 2027

- User requested the same kind of video for another private nine-panel comic page (1254×1254, German caption boxes, a woman and a small dragon). Method, settings, and assembly are the same as for the first comic: one 4-second HappyWan clip per panel at 480p, no retakes.

| Panel | Job ID | Reported cost |
| --- | --- | ---: |
| 1: The birthday wish | `gen-vid-1798799898-GrR8ezugTgcHSzdlloRh` | USD 0.20 |
| 2: The dragon reports for duty | `gen-vid-1798799898-6iVnq2D9LFmOUDvnLqdR` | USD 0.20 |
| 3: Please blow out the candle | `gen-vid-1798799898-ffnYu9ZFzoPxcbKuuzoA` | USD 0.20 |
| 4: The mighty flame | `gen-vid-1798799898-XDrdls762c9A37Q7PxyZ` | USD 0.20 |
| 5: The candle survives | `gen-vid-1798799898-DDQgKoinWjwc2NXBzZNp` | USD 0.20 |
| 6: Plan B with popcorn kernels | `gen-vid-1798799898-4eVhiT1Ebd67sL9YwyAA` | USD 0.20 |
| 7: Popcorn fountain | `gen-vid-1798799898-dgFyOXLlOPJBmjYCuN5a` | USD 0.20 |
| 8: Popcorn party | `gen-vid-1798799898-4zdSHPOWIOpfCxm8mVCM` | USD 0.20 |
| 9: The sleeping dragon and the dishes | `gen-vid-1798799899-TStqD4dpYk7aFFwMrYLh` | USD 0.20 |

- Total cost: USD 1.80. The music is a new synthesized tune that follows the story and quotes the public-domain melody "Happy Birthday to You" at the start and the end.
- **Repaired without cost:** in panel 4 the model cut to another shot without the caption in the very last frame, which was replaced by the frame before it. In panel 5 a strand of hair seemed to come out of the woman's mouth; frames 50–75 were left out and bridged with slower motion and a 10-frame dissolve.
- A frame-difference check of all nine clips found no other hard cut, and the captions stay unchanged in all other frames.
- Observed deviation: in panel 4 the cake is still pink when the flame stops, and it is charred only in the next panel.
- Final video: 960×960, 24 fps, 45.33 s, H.264 + AAC, 24 MB, −16.9 LUFS. It passed a full FFmpeg decode. Frame sheets, both repairs, and the final frame were visually checked. Motion was not reviewed in playback and the sound was measured, not auditioned.
- The finished video is in the user's local picture folder. Working files are in the ignored `outputs/happywan-comic-dragon-480p/`. OpenRouter spend on 1 January is now USD 4.60.
- Open items: user review with sound. Consent of the person shown was not discussed; confirm it before the video is shared.

## Third animated comic: the duckling learns to ski — 1 January 2027

- User requested the same kind of video for a third private nine-panel comic page (1254×1254, German speech bubbles, a woman and a duckling on skis). Method, settings, and assembly are unchanged: one 4-second HappyWan clip per panel at 480p, no retakes, no repairs.

| Panel | Job ID | Reported cost |
| --- | --- | ---: |
| 1: The first ski lesson | `gen-vid-1798800222-v5I2PaQKujQDY6qy7ZZT` | USD 0.20 |
| 2: A question about braking | `gen-vid-1798800222-SkgofH9nPoQI2iNGVRub` | USD 0.20 |
| 3: The snowplough | `gen-vid-1798800222-O0GU0BshaxipNURBl4H2` | USD 0.20 |
| 4: The magic word | `gen-vid-1798800222-zQEvFBEq5UiOco67F4Pm` | USD 0.20 |
| 5: The downhill race | `gen-vid-1798800222-25pQae9lxdaRc5tOR3gl` | USD 0.20 |
| 6: Into the pizzeria | `gen-vid-1798800222-qI0FMaC5KMdqxyrflvSB` | USD 0.20 |
| 7: The woman brakes | `gen-vid-1798800222-SSpVUxAsZxdilxbtbXgt` | USD 0.20 |
| 8: Pizza with a candle | `gen-vid-1798800222-oviQQhg2H4wjCP7C35oY` | USD 0.20 |
| 9: The birthday table | `gen-vid-1798800222-n0EPJBKUhG4OANamLAae` | USD 0.20 |

- Total cost: USD 1.80. The music is a new synthesized tune (polka, gallop, tarantella) and ends with the public-domain melody "Happy Birthday to You".
- A frame-difference check found no hard cut in the nine clips, and the lettering stays in place. Observed deviations: in panel 5 a ski pole passes behind the "WUSCH!" sign, so that its tip is seen separately below the sign; in panel 9 the woman's hair briefly covers the edge of the first letter in the second line of the banner.
- Final video: 960×960, 24 fps, 45.33 s, H.264 + AAC, 31 MB, −18.0 LUFS. It passed a full FFmpeg decode. Frame sheets, close-ups of panels 5 and 6, and the final page were visually checked. Motion was not reviewed in playback and the sound was measured, not auditioned.
- The finished video is in the user's local picture folder. Working files are in the ignored `outputs/happywan-comic-ski-480p/`. OpenRouter spend on 1 January is now USD 6.40.
- Open items: user review with sound. Consent of the person shown was not discussed; confirm it before the video is shared.

## Fourth animated comic: the cat that can talk — 1 January 2027

- User requested the same kind of video for a fourth private nine-panel comic page (1254×1254, German speech bubbles, a woman and her cat). Method, settings, and assembly are unchanged: one 4-second HappyWan clip per panel at 480p, no retakes, no repairs.

| Panel | Job ID | Reported cost |
| --- | --- | ---: |
| 1: Make a wish | `gen-vid-1798800380-fAzfRb1TIFhso9W8cvw6` | USD 0.20 |
| 2: The wish | `gen-vid-1798800379-6SKBLagv7pcpHRMpCaYi` | USD 0.20 |
| 3: The spell | `gen-vid-1798800379-f1grBwuWqXijetR0XLfF` | USD 0.20 |
| 4: We need to talk | `gen-vid-1798800380-vvJswMMuUeQJn44xaggo` | USD 0.20 |
| 5: A guilty conscience | `gen-vid-1798800379-9tO0C4dNrHqmk9GtBY2F` | USD 0.20 |
| 6: The empty bowl | `gen-vid-1798800379-aTJW8rcRpD7ah8QhnHzf` | USD 0.20 |
| 7: Four minutes late | `gen-vid-1798800379-GXrCGReZM4NY4d2egogp` | USD 0.20 |
| 8: Taking the wish back | `gen-vid-1798800380-55w8vya9EWcDCZAB6BOy` | USD 0.20 |
| 9: The endless list | `gen-vid-1798800379-Xp09FyF4dCaWN7uQNQCU` | USD 0.20 |

- Total cost: USD 1.80. The music is a new synthesized tune (music box, tango, fast polka) and ends with the public-domain melody "Happy Birthday to You".
- A frame-difference check found no hard cut, and the lettering stays unchanged. Observed deviation: in panel 9 the paper list skips forward slightly in one frame (after frame 45).
- Final video: 960×960, 24 fps, 45.33 s, H.264 + AAC, 21 MB, −16.5 LUFS. It passed a full FFmpeg decode. Frame sheets, a close-up of panel 9, and the final page were visually checked. Motion was not reviewed in playback and the sound was measured, not auditioned.
- The finished video is in the user's local picture folder. Working files are in the ignored `outputs/happywan-comic-cat-wish-480p/`, including `check.py` for frame sheets, hard cuts, and bubble changes.

### Session handoff — 1 January 2027 (updated)

- Five finished videos of this day are in the user's local picture folder: the mountain bike clip and four animated comics.
- OpenRouter spend on 1 January: USD 8.20 (1.00 for the clip, 7.20 for the comics).
- Open items: user review of all five videos with sound, in particular the music level in the comics. Consent of the people shown was not discussed; confirm it before any video is shared. All earlier open items are unchanged.

## Three private HappyWan clips: endless bike jump, ski dog, and stolen chocolate — 1 January 2027

- User requested funny videos from three private pictures (1536×1024, one woman on a mountain bike, on skis, and on a rock face), with the same properties as the last single clip: `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `generate_audio: true`, picture as `first_frame`, prompt timed in 4-second beats, "no speech".
- One difference: `aspect_ratio` was left out. The pictures are 3:2, which HappyWan does not offer as a value, and a 16:9 crop would have cut the first picture. The output kept the 3:2 shape (784×522), as seen before with the comic panels.
- A live catalog check before submission showed an unchanged price (USD 0.05 per second at 480p). The pictures were scaled to 1248×832 and stripped of metadata.

| Clip | Job ID | Reported cost | Time |
| --- | --- | ---: | --- |
| Endless bike jump with an eagle, a paragliding cow, and three marmots | `gen-vid-1798803073-Do68WF4JteD3kqb7rcbh` | USD 1.00 | 297 s |
| Ski jump with a Saint Bernard on a snowboard, penguins, and a polite snowman | `gen-vid-1798803108-s8tyWVov3EQewliz3DYl` | USD 1.00 | 265 s |
| Climber, ibex, marmot, and a bird that steals the chocolate | `gen-vid-1798803108-M0xFe6EuvZYxAT1cN0R3` | USD 1.00 | 265 s |

- All three files have 784×522, 24 fps, 20.04 s, H.264 + AAC, and passed a full FFmpeg decode. A scene-change check found no hard cut. One-frame-per-second sheets and denser sheets of the fast parts were visually checked. Motion was not reviewed in playback and audio was measured (mean −25.6 / −26.0 / −24.8 dB, max −5.2 / −1.5 / −4.8 dB), not auditioned. There were no retakes.
- Observed deviations. Bike: the crowd does not visibly turn its heads, because it is out of frame at that moment. Ski: the snow also turns the woman into a snow figure, which the prompt did not ask for; the penguins stay mostly free of snow, and their number changes between four and five; the dog seems to run beside its board in some frames. Climbing: the bird comes from the left instead of the right; the second chocolate bar comes out already unwrapped; the marmot's helmet gets a small emblem near the end.
- Privacy: pictures, videos, and their file names stay out of Git. The README film table is not changed.
- The finished videos are in the user's local picture folder, as requested. Working files are in the ignored `outputs/happywan-{gorge-jump,ski-jump,climb-chocolate}-20s-480p/`.

### Session handoff — 1 January 2027 (second update)

- Eight finished videos of this day are in the user's local picture folder: four single clips and four animated comics.
- OpenRouter spend on 1 January: USD 11.20 (4.00 for the single clips, 7.20 for the comics).
- User review: on 2 January 2027 the user approved all eight videos of 1 January ("ok too"). No changes were requested. This closes the review items in the sections above for that day.
- Open items: consent of the people shown was not discussed; confirm it before any video is shared. All earlier open items are unchanged.

## Private animated New Year's greeting 2027 — 2 January 2027

- User requested a funny New Year's greeting video from one private photo collage (1936×1936, four pictures on gold glitter), with the same properties as the last clips: `alibaba/happywan`, 480p, `generate_audio: true`, picture as `first_frame`, `aspect_ratio` left out, "no speech", 20 generated seconds for USD 1.00. The method is the one used for the comics: every picture is animated on its own and a camera moves over the page.
- **The family selfie was not animated and not uploaded**, because it shows a child. It stays the original photo and only moves as a whole card. The other three pictures were cut out, scaled, and stripped of metadata.

| Picture | Job ID | Length | Reported cost | Output |
| --- | --- | ---: | ---: | --- |
| Fireworks in the village with a waltzing snowman and a piglet | `gen-vid-1798881047-N4wK4kmmpXyzKAuwyp02` | 7 s | USD 0.35 | 548×746 |
| Piglet on a firework rocket | `gen-vid-1798881048-9ac93nDOO38HmF4YyGpR` | 4 s | USD 0.20 | 802×510 |
| Piglet sneezes gold glitter behind the golden 2027 | `gen-vid-1798881048-N8lQJBfEjYcqJQwKRBP1` | 9 s | USD 0.45 | 548×746 |

- There were no retakes, and a scene-change check found no hard cut. The numbers stay readable in all checked frames.
- Added without cost: glitter twinkles, confetti, the title "Happy New Year 2027!", and a synthesized arrangement of "The Blue Danube" (Johann Strauss II, 1867, public domain) at one bar per second, mixed with the sounds of the clips.
- Repaired: a thin dark line under one picture. The picture edges on the page had been estimated 1–4 px too small; they are now measured.
- Final video: 960×960, 24 fps, 23.5 s, 564 frames, H.264 + AAC, 19 MB, −17.2 LUFS, true peak −1.2 dBFS. It passed a full FFmpeg decode. Frame sheets and close-ups were visually checked. Motion was not reviewed in playback and the sound was measured, not auditioned.
- Observed deviations: in the village picture the framing widens slightly and more dark figures appear in the distance; the piglet stands behind the numbers instead of in front of them and loses its party hat when it sneezes.
- Consent: the user confirmed that all people shown belong to the family. Publishing was not discussed.
- Privacy: picture, video, and their file names stay out of Git. The README film table is not changed. The finished video is in the user's local picture folder. Working files are in the ignored `outputs/happywan-new-year-2027-480p/`.

## Second private New Year's video: the cow on ice skates — 2 January 2027

- User asked for another funny video from the same private collage. The fireworks picture was used as `first_frame` with the same properties: `alibaba/happywan`, `duration: 20`, `resolution: "480p"`, `generate_audio: true`, `aspect_ratio` left out, prompt timed in 4-second beats, "no speech".

| Try | Job ID | Result | Reported cost |
| --- | --- | --- | ---: |
| 1: conga line of animals | `gen-vid-1798881597-rmnJB0rD42bowVxwRDgi` | failed: `DataInspectionFailed`, "Green net check rejected video (output)" | none |
| 2: simpler scene | `gen-vid-1798881892-yNMRkXGPuIbzABHRfN4d` | completed after 264 s, 548×746, 20.04 s | USD 1.00 |

- **Finding:** HappyWan can reject a finished clip in its own output check, without a reason. The second prompt left out animals holding on to each other, hip shaking, and falling over, and passed. It is not known which part caused the rejection. The failed job has no billing record (HTTP 404), and the day's total on the key (USD 2.01) is explained by the two finished videos except for USD 0.01.
- Story: a cow with a party hat glides in on ice skates and turns a pirouette, the moon becomes a mirror ball, a sheep and a piglet join, and the cow blows a party blower under a golden firework.
- Added without cost: an ending in which the original selfie swings in with its glitter frame, the title "Prosit Neujahr 2027!", confetti, and a synthesized polka arrangement of "Auld Lang Syne" (traditional, public domain). The selfie shows a child, so it was again neither uploaded nor animated.
- Final video: 822×1120, 24 fps, 24.0 s, 576 frames, H.264 + AAC, 17 MB, −17.1 LUFS, true peak −1.3 dBFS. It passed a full FFmpeg decode. A frame sheet, the two moments flagged by the scene-change check (both are firework flashes), and the ending were visually checked. Motion was not reviewed in playback and the sound was measured, not auditioned.
- Observed deviations: the camera moves slowly to the right, so the person in the long coat leaves the picture after about 7 s; the mirror ball sits behind the roof instead of rising high into the sky.
- Privacy: picture, video, and their file names stay out of Git. The README film table is not changed. The finished video is in the user's local picture folder. Working files are in the ignored `outputs/happywan-new-year-polonaise-20s-480p/`.

### Session handoff — 2 January 2027

- Two finished New Year's videos are in the user's local picture folder. Reported OpenRouter cost on 2 January: USD 2.00.
- User review: the user approved both New Year's videos on 2 January 2027 ("videos are ok"). No changes were requested.
- The user also approved the eight videos of 1 January on the same day.
- Open items: none for these two videos. The user confirmed that all people shown belong to the family; publishing was not discussed. Still open from before: user review of the six clips of 31 December 2026, and consent before any clip of 31 December or 1 January is shared. All other earlier open items are unchanged.
- Title languages differ: the first video says "Happy New Year 2027!", the second "Prosit Neujahr 2027!". The user was told that either can be changed without new generation cost.
- To change a title, edit the text in `assemble.py` of the working folder (first video: `TXT`; second video: the tuple in the `for txt,size,base,t0` loop). Then run `bash render.sh 7` and `bash mix.sh` in that folder, check that the title does not touch the picture edge, and copy `final.mp4` to the local picture folder.
