# Changelog

Full release history. The README carries only the current release; everything older lives here.

See also: [Releases](https://github.com/eduardoabreu81/sd-civitai-browser-neo/releases)

## v1.2.7 - Clickable Image Details Fixed

- **Clicking a sample image's details works again** - clicking the Negative Prompt, CFG Scale or Clip Skip line of a sample image now sends it to txt2img as that field. Before, the value was pasted on its own, without its name, and did nothing useful.
- **Steps, CFG and the other settings are applied** - clicking a setting line (Steps, CFG Scale, Sampler, Seed...) now changes that setting in txt2img instead of adding its text to the negative prompt.
- **Gradio 6 WebUIs** - on WebUIs with Gradio 6, clicking a detail line and the ➕ button next to the trigger words did nothing. Both work now and take you to txt2img.

## v1.2.6 - Prompts From ComfyUI Images

- **Prompts for ComfyUI sample images** - some sample images made in ComfyUI reach CivitAI without a prompt in their details (only the negative, or nothing), so the card showed no prompt and no "Send to txt2img" button. The browser now reads the prompt back from the ComfyUI workflow saved with the image, so those cards show it and can send it to txt2img.
- **Only what the image really used** - a prompt that came from a prompt file, a random wildcard or another source outside the workflow is left blank instead of guessed, and an empty negative (CFG 1 workflows) stays empty. Prompts the image already had on CivitAI are never replaced.

## v1.2.5 - More Files of an Installed Version

- **Download another file of a version you already have** - when a version ships several files (two training epochs, for example) and one of them is installed, the Local Models tab now lets you download the others. The download button follows the file picked in the File dropdown, the panel opens on the file you have, and the new file is saved next to it instead of replacing it, even with Replace installed on.

## v1.2.4 - Same-Format Files Told Apart

- **Files of one version are told apart** - when a version ships several files with the same format, precision and size (two training epochs, for example), the File dropdown now leads with each file name, like `model-10.safetensors (SafeTensor bf16, 138.43 MB)`. Picking another file now updates the file name, download link and hash; before, every file had the same label and the second one could not be chosen.
- **The right version in the tab** - the version shown in the CivitAI Browser Neo tab said v1.2.2 on v1.2.3.

## v1.2.3 - No Stray Text Boxes On Gradio 6

- **No more empty text boxes under the tab** - on reForge, four boxes labelled "Textbox" that should be hidden showed up at the bottom of the CivitAI Browser Neo tab

## v1.2.2 - Settings Checkboxes On reForge

- **Settings look right on reForge (Gradio 6)** - with the extension installed, every checkbox in Settings had its label squeezed into a narrow column, including other extensions' options; the labels are full width again and the cards' checkboxes are unchanged

## v1.2.1 - reForge And Download Errors

- **Runs on reForge (Gradio 6)** - the extension no longer stops the WebUI from starting there, the CivitAI Browser Neo tab shows up and searches load their cards; Forge Neo is unchanged
- **The real reason a download is refused** - when a creator disabled downloads on a file, CivitAI's own message is shown instead of a false "missing API key"

## v1.2.0 - Organization Reads the File

- **Validate Organization checks the file itself** — it used to trust CivitAI's base-model label alone, so it proposed moving Anima LoRAs listed as Krea 2 or Illustrious, renaming your `Fibo2/` and `Flux3/` folders to `Fibo/` and `Flux.3/`, and sending a FIBO 2 file listed as "Other" to `Other/`. It now reads the safetensors header: when the file and the label disagree, the file wins, files without metadata are organized by their header, an existing folder of the same family is reused instead of a new one, and "Other" never pulls a file out of its family folder. Text encoders are left out of base-model organization.
- **Which files CivArchive does not know** — the Organization scan summary lists the files not found on CivArchive (and the ones that failed), relative to your models folder, instead of only counting them.
- **Readable content types** — the content-type pickers in the Browser, Local Models, Organization and Dashboard show *Embedding*, *Text Encoder*, *CLIP Vision*... instead of CivitAI's type ids; saved defaults keep working.
- **Update selected stays in the filter** — in the Local tab filtered to one base model, **Update selected** only updates that family; before, it queued the newest version of every family the model was installed for, re-downloading current ones.
- **An update for one family is no longer hidden by another** — a model installed for two families (Anima and MOSS Image, for example) turned green as soon as one was current; each family is now checked, and an active base-model filter limits the check to the families you selected.
- **Fixed re-uploads show as updates** — a creator's fixed version uploaded under the same file name was taken for the installed one; the card now matches versions by their ID or hash, and the file name only for old installs without that information.
- **Send to txt2img switches tabs again** — from the Browser tab it filled the prompt but stayed on the Browser; it now opens txt2img's Generation tab and scrolls to the prompt. Pictures made in ComfyUI no longer paste their whole workflow into the parameters, which took up to 5 seconds.

## v1.1.2 - Content Types in Sync

- **New content types for the newer architectures** — the **Content type** filter now offers **UNet**, **TextEncoder**, **CLIP**, **LLM**, **VisionLanguage** and **CLIPVision**, as CivitAI does. Diffusion-only UNets (MiniMax H3, Krea 2, MOSS Image) go to the checkpoint folder. Text encoders, including CLIP, LLM and VisionLanguage uploads such as the Qwen3 encoders for Z-Image, go to `models/text_encoder` (or your `--text-encoder-dirs`), where Forge Neo's VAE / Text Encoder menu finds them. CLIP Vision models go to the IP-Adapter's `clip_vision` folder. See [Supported Model Types](Supported-Model-Types#content-types).
- **Types Forge Neo cannot use are gone** — **Workflows**, **ComfyWorkflows** (ComfyUI workflows) and **Hypernetwork** no longer appear in the filter or in search results, even when no content type is selected.

## v1.1.1 - Base-Model Filters in Sync

- **The base-model filter matches what Forge Neo runs today** — the list was checked again against CivitAI and the Forge Neo extensions. New: **MiniMax H3 Image**, **Fibo 2.0** and **Fibo 2.0 Turbo**, **Ming Image Design 0.1** and **Ming Image Design Layer 0.1**, with their own card badges and organization folders (`Fibo/`, `Ming Image/`; H3 Image goes to `MiniMax H3/`). See [Supported Model Types](Supported-Model-Types).
- **Labels that find nothing or do not run are gone** — **SDXL Turbo** (CivitAI returns no models for it), **MOSS Image Base** (CivitAI merged it into **MOSS Image**, and Hugging Face and ModelScope results are now labeled the same way), **Flux.2 D** and **Wan Video 2.2 TI2V-5B** (Forge Neo runs Flux.2 Klein and Wan 2.2 14B only). Files you already have keep their badge and folder.

## v1.1.0 - Multi-Version Pages

- **See when a page holds more than one version** — creators often publish several models or variants on one page (poses, faces, outfits, or one LoRA per base model). Cards now show an **N versions** badge when the page has more than one downloadable version inside your base-model filter (turn it off with **Show a "N versions" badge**).
- **Pick exactly which versions to download** — the model panel lists every version of the page under **Versions to download**, with `[Installed]`, `(Early Access)` and `(Paid)` marked. **Download model** queues what you tick: the version shown in the panel as before, the others as additions that never replace anything you have. Ticking another version also brings the Download button back when the shown one is already installed.
- **Bulk downloads follow your picks** — versions ticked in the panel are remembered per model, and **Download all selected** queues them instead of the automatic choice. When a batch leaves free versions behind, a summary lists those models.
- **Same-named versions never overwrite each other** — when two versions of a model share a filename, the extra one is saved with the version name appended instead of replacing the first.

## v1.0.3 - Video Previews & Correct Early-Access Checks

- **Free versions download even when newer ones are in early access** — on a model whose newest versions are still in early access, picking an older, free version no longer fails with "is in Early Access". The check now looks at the version you selected instead of the model's newest one. See [Paid vs. Early Access](Feature-Paid-vs-Early-Access).
- **Video previews for clip-only models** — when a model version lists only videos on CivitAI (common for Wan, LTX and other video models), the first clip is saved as `<model>.preview.mp4` (or `.webm`) so Forge Neo shows it on the card. The clip is resized by CivitAI's CDN, so no local ffmpeg is needed, and it moves or renames along with the model.

## v1.0.2 - Safer Updates & Correct Install Paths

- **Updates never delete another family's file** — on a model page that publishes versions for several base models (e.g. an Anima and a MOSS Image LoRA), downloading one no longer treats the other as its "old version" and removes it. An update that changes base model now keeps the old file next to the new one.
- **Same-named sibling versions told apart** — when an author reuses one filename across versions (`ABG.safetensors` for MOSS Image, Krea 2 and SDXL), only the version you actually have shows as installed; the others keep their Download button.
- **Local "Download selected version" uses your filename** — a name typed in the Local panel's filename box is now used for the download instead of the API filename.
- **Aria2 stays off when you turn it off** — with **Download models using Aria2** turned off in the settings, the Aria2 RPC server is no longer started with the WebUI; downloads use the built-in downloader (thanks to [LastStardaughter](https://github.com/LastStardaughter)).
- **LoCon, DoRA and odd version names saved correctly** — LoCon and DoRA now follow the LoRA default subfolder and LoRA category sorting, switching to another file no longer shows raw `{BASEMODEL}`/`{AUTHOR}` placeholders in the install path, and version names such as `v1.5?` no longer leave characters Windows rejects in the filename (thanks to [kumapo0313](https://github.com/kumapo0313)).
- **Auto-organize survives a file switch** — with auto-organization on, picking another file of a model you have not installed keeps its base-model folder (e.g. `Lora/SDXL/`) instead of falling back to the type root.

## v1.0.1 - Reliable Batch Downloads & Smarter LoraDex

**Downloads**
- Fixed "Download all selected" losing entries when rapid checkbox changes outraced the click — the live Browser selection is now snapshotted at click time instead of read from a shared list.
- Isolated Browser and Local Models state: selections, hidden-card state, installed/creator filters, and model resolution from one tab no longer leak into the other.
- The download queue now reports how many selected models were received, enqueued, already current, or skipped, and explains in the queue UI why already-installed current models were skipped.

**LoraDex**
- Categories are no longer limited to the built-in list — type any name, and suggestions now also draw from your own folder structure, existing sidecars, and each model's tags.
- Added bulk review: apply changes across every page at once (not just the current page), sort by "least confident first," and select multiple rows to set them together.
- Fixed style LoRAs being misclassified as Slider or Character — slider detection no longer runs against plain description text, keyword matching respects word boundaries, and ties between categories are scored (tags > name > description) instead of picking whichever category happened to be checked first.
- Fixed "Sort LoRAs into category subfolders" silently doing nothing for anyone whose `--lora-dir` folder isn't literally named `Lora` — model roots are now resolved by the configured path instead of by folder name.
- Choosing "None" as a category now actually sticks, instead of being re-suggested the next time you visit.

**Tags**
- Official CivitAI tags are now saved automatically on every download — previously they were only written when "Save info after download" was checked.
- Added **Fetch official tags** (Organization tab, with a shortcut in LoraDex) to backfill tags for models you already have, without a full re-scan.

**Fixes**
- Fixed individual meta-field sends (e.g. clicking just the Prompt row) silently resetting the Sampler/Schedule type in txt2img.
- Fixed a conflict with other extensions that could break every extension's imports at once (`ModuleNotFoundError` from a shared `scripts` namespace) — thanks to the reporter of issue #5.
- Removed the CivitAI account status badge on the Dashboard; it stopped working after an upstream CivitAI API change in August 2026 and never recovered.

## v1.0.0 - First Stable Release

**Multi-Source Browser**
- Added a browser source adapter foundation (`scripts/browser_sources/`) with a Browser Source selector in the Browser tab.
- Added CivArchive, Hugging Face, Arc en Ciel, and ModelScope adapters.
- Added **URL search mode** (`browser_sources/url_parser.py`): detects the provider from a pasted link and populates the model panel. Hugging Face direct file links resolve the exact file, including subfolders, and fetch the real size from the resolve URL.
- Hugging Face is registered but hidden from the source dropdown — search results were too noisy, so discovery moved to URL-paste mode. Checkpoint search filtering prefers real model artifacts, separates LoRA from checkpoint results, and applies video pipeline filters for families such as Wan.
- Added the CivArchive-only **Deleted from CivitAI** filter, based on CivArchive's `is_deleted`/`deleted_at` data.
- Added external-source provenance: source badge, source URL, mirror/status notes, and download provenance in cards and detail panels.
- External-source file and image metadata is normalized to the legacy Browser shape so detail panels, downloads, sidecars, and preview saving stay compatible.

**Local Models**
- Rebuilt Local Models as a self-contained tab: own grid, state, base-model filter, progress bar, and Clear buttons, fully isolated from the Browser tab.
- Merged the Update Models tab into Local Models; bulk maintenance actions moved to the Organization tab.
- Added pagination (Per page 25/50/100 + Prev/Next + page slider) with server-side slicing of the cached list.
- Hybrid fetch: batched `/models` requests with per-id fallback when one model poisons a batch, chunked fetch and version-endpoint recovery for huge models, and automatic `civitai.com` → `civitai.red` fallback. Unresolvable models render as local-only cards instead of disappearing.
- Detail panel: trained tags with **Add to prompt**, **Download selected version**, a **File dropdown** for versions with multiple files (filename and SHA256 follow the selection), and a refresh when the version changes.
- Update flow: user-selectable versions, hybrid family/baseModel resolution, "only updates" as a pure client-side view filter, "Update to latest" without a prior scan, and a retention policy of keep / move to trash / replace (via `send2trash`).
- "Update to latest" keeps the installed baseModel family instead of jumping across families.
- Installed detection now also matches the cached `modelVersionId`, so renamed or hash-less files keep their green border; card buttons resolve the exact file by stem rather than prefix.
- Per-tab download progress bars and per-queue-item download origin, so a Local update no longer drives the Browser progress bar.

**LoRA categorization & LoraDex**
- Added the **LoraDex** sub-tab: paginated LoRA list with mini-thumbnails and zoom, per-item and batch Apply/Reset, filename column, and persistence to the `.json` sidecar as `loraCategory`.
- Added `categorize_lora_by_tags()` — auto-suggests a category from tags plus description, with filename and model name as extra hints. Categories are Character, Style, Clothing, Concept, Pose, Background, Utility, and Slider.
- Manual `loraCategory` always wins over auto-detection.
- Added a LoRA category badge below the model-type badge on cards.
- Modular organization: by base model, by LoRA category, or both (`civitai_neo_lora_category_sort`).
- `modelTags` falls back to the `.json` sidecar for LoraDex, organization, and update flows.

**Native Extra Networks cards**
- Added `build_native_card_badge_map()` — a local-sidecar-only pass (no API calls, no folder walk) that feeds base model, LoRA category, trigger words, and the real CivitAI name to WebUI's native Checkpoint and LoRA cards.
- Added the opt-in setting **CivitAI-style card theme (native Extra Networks cards)** (`civitai_native_card_theme`): type/base badges on top, name and action buttons on the bottom, hover-reveal actions.
- A `MutationObserver` re-applies badges to cards rendered after the initial load (tab switch, scroll).

**Paid vs. Early Access**
- Added `get_access_kind()` in `scripts/civitai_api.py` as the single classifier: a populated `paidAccess` object is itself the gate signal; `permanent` is evaluated before `endsAt`.
- Separate badges (aqua **Early Access** vs gold **Paid**), version-dropdown suffixes, detail-panel labels, and download messages.
- Split the old single setting into **Hide early access models** and **Hide paid models**.
- The download pre-flight guard blocks gated requests up front instead of letting CivitAI's silent redirect to the purchase page reach Aria2 as an `Unrecognized URI` error.
- `availability` is no longer used as a signal — the version endpoint returns it as `null` and the list endpoint returns `"Public"` for both gated kinds. Legacy `availability: 'EarlyAccess'` and `earlyAccessEndsAt` are still honored for older or mirrored payloads.

**Organization & metadata**
- Added **Verify local metadata** — detects `.api_info.json` corruption and modelIds that no longer resolve on CivitAI, with a guard that bails out with an explicit error when a global API failure would otherwise flag the entire library as delisted.
- Added **Resolve via CivArchive** — recovers real metadata for orphaned or corrupted local models from CivArchive.
- Fixed by-hash metadata lookups corrupting `.api_info.json` for unrelated files.
- Added a local review marker (`scripts/civitai_local_review.py`): **Mark for review** in the model detail panel and overlay, persisted to `config_states/local_review_status.json` keyed by SHA256.
- `.json` sidecars now persist the raw `baseModel` value alongside the legacy `sd version` field.
- Auto-organize recalculates defensively: a download about to land in a content-type root folder is redirected to the correct subfolder after fetching the model's `baseModel`.
- Custom organization categories can be defined in Settings with a JSON pattern list.

**Paths & model folders**
- Added support for Forge Neo's multi-directory arguments. `--ckpt-dirs`, `--lora-dirs` and `--vae-dirs` are argparse append-lists, so they arrive as lists: passing one straight to `Path()` raised `TypeError`, which made `--ckpt-dirs` break folder resolution outright. Thanks to [@SillySilk](https://github.com/SillySilk) for the diagnosis and the fix ([#3](https://github.com/eduardoabreu81/sd-civitai-browser-neo/pull/3)).
- `--lora-dirs` and `--vae-dirs` are now honoured. Both were silently ignored before: Neo declares `--lora-dir` with a non-empty default so it always won the lookup, and it declares no `--vae-dir` at all.
- Library scans now read **every** configured directory, not just the download destination. Forge itself lists `[lora_dir, *lora_dirs]`, so resolving only the primary folder made models in the others look uninstalled to installed detection, organization, metadata verification and the Local Models tab.

**Base models & formats**
- Added `.gguf` to model file detection, local scan, installed-file detection, organization, and sidecar resolution.
- Added Krea 2, LTXV, Ernie, Anima, Chroma, and Z-Image / Z-Image Turbo, with matching badges; the base-model list is restricted to what Forge Neo supports and kept sorted alphabetically.
- Hardened the version filter against a `None` `baseModel`.

**Download & preview**
- Fixed "Download all selected" aborting with `AttributeError: 'list' object has no attribute 'get'`. The batch tree scan reads every `.json` under the model roots, but those folders also hold files that are not our sidecars — Dynamic Prompts wildcard lists in particular — and JSON allows an array, a string or a number at the top level. Non-dict payloads are now skipped instead of crashing the batch. The same guard was applied to SHA256 search and to update retention, which failed identically but had not been reported.
- Fixed the Browser jumping back to page 1 every time a download finished. The post-download refresh was reusing the input set built for the search and refresh buttons, which deliberately blanks the page number; it now keeps the page you are on.
- Preview images can be saved as JPEG (`preview_format`, `preview_jpeg_quality`); old `.preview.png`/`.png` duplicates are removed when switching format.
- Aria2 retries with backoff on HTTP 429.
- Fixed a false "Unable to load preview images" error on freshly-published versions: the extension retries through a second endpoint and, as a last resort, reuses the images already fetched for the model page — preserving per-image generation data instead of falling back to bare thumbnails.
- Fixed "Replace installed" regenerating the `.html`/`.json` sidecar with the *previous* version's data; the preview is now resolved against the version actually being downloaded.
- The Local Models detail panel rebuilds a cached preview that is stuck in the error state instead of serving the broken cache indefinitely.
- Gallery images are saved on Local-tab updates; `.json` and `.api_info.json` are refreshed when a model is updated.
- Batch download skips models that are already installed and up to date.

**Send to txt2img**
- Infotext is built from the card's own metadata, with an embedded-PNG fallback offered when a card image has no meta.
- SwarmUI embedded JSON is converted to A1111 infotext.
- A **Negative prompt** line is always emitted, so prompt-only cards still send correctly.
- The `#paste` click is deferred so Send-to-txt2img no longer clears the prompt it just filled.
- Stale Send-to-txt2img buttons in cached HTML sidecars are rewired.

**Account (MCP)**
- Added `scripts/civitai_mcp.py` and a passive account-status badge on the Dashboard, auto-connected with the saved API key. The badge hides itself on failure instead of showing an alarming error.

**Performance**
- Bulk download scans the model tree once per batch and respects the active base-model filter when picking the newest matching version.
- Installed-version detection reads from a known-files index instead of walking the tree per card.

**Refactors**
- Extracted HTML builders from `update_model_info` into `scripts/civitai_html_builder.py` (with tests).
- Browser filter defaults persist to an extension-local JSON file.

## v0.9.0 - CivitAI Domain Support, Update Mode Isolation & Download Resilience

- Added centralized domain helper (`get_civitai_domain()`) to replace all hardcoded `civitai.com` URLs across the extension.
- Added `civitai_sfw_only` checkbox setting (default: off → `civitai.red`) to toggle between domains.
- Fixed search-box direct-link parser to recognize both `civitai.com` and `civitai.red` URLs.
- Updated all API calls, model page links, uploader profile links, `Referer` headers, and JSON sidecar `modelPageURL` fields to use the configured domain.
- `initial_model_page`: verify `gl.update_mode` before resetting state; ignore Browser-tab filters when Update Mode is active.
- `download_create_thread`: on SHA256 mismatch, re-query `/api/v1/model-versions/{version_id}` to detect silent file updates by the author.
- `create_model_item` / `selected_to_queue`: propagate `version_id` through the download queue for post-download API recheck.
- `resolve_ambiguity`: defensively sync `model_sha256` and `model_filename` with the chosen candidate.
- Hardened `initial_model_page` and `update_model_info` against malformed `gl.json_data` (e.g. SHA256 ambiguity dicts without `items`/`metadata`).
- Exact search restricted to Model name only — CivitAI API does not support quoted search for Tag or User name.
- Batch download internal loop eliminates Gradio event-queue gaps between items.
- Timeout increased to 30s with automatic retry (up to 3×) for network failures.
- SHA256 verification buffer increased from 1MB to 8MB.
- Update list sorted by file modification time (most recent first).
- Fix re-trigger loop on `queue_trigger` preventing duplicate download executions.

## v0.8.3 - Safer Delete Flow for Installed/Outdated Models

- Browser version dropdown now defaults to an installed version whenever one exists, even when updates are available.
- This preserves delete action availability for models that are installed but outdated.
- Added a delete failsafe for card quick delete: if multiple installed versions exist, quick delete is canceled and the user is instructed to pick the exact installed version in the Browser panel before deleting.
- Installed-model Browser loading now keeps unmatched files visible as local-only entries while still using API data for matched models.

## v0.8.2 - Checkpoint SHA256 Cache Sync

- Added automatic SHA256 cache sync for checkpoints right after successful download completion.
- Added a manual `Sync checkpoint SHA256 cache` button in Update Models to reconcile local checkpoints against Forge cache.
- Added local checkpoint hash registry (`lib/models/checkpoint_hashes.json`) to track synced entries and clean stale records for deleted files.

## v0.8.1 - Trigger Word Bugfixes & Resilience

- Fixed an issue where the local trigger word fallback process ignored API groups and flattened words into single lines.
- Fixed an issue where "Update model info & tags" didn't safely persist incoming `trainedWords` groups natively to the local cache.
- Added exponential backoff retry mechanism to API calls returning temporary 50x server errors, saving "Update models" loops from failing silently on affected files.
- Moved trigger word row buttons (📋 / ➕) to the left side of the text in the preview panel.

## v0.8.0 - Trigger Word Consolidation

- Consolidated trigger words from `.safetensors` metadata, local `.json` `activation text`, and API `trainedWords`
- Added case-insensitive deduplication while preserving original order
- Model info now uses local consolidated trigger words first, with API fallback when local cache is unavailable

## v0.7.4 - Wan I2V/T2V Differentiation

- Wan card badges now distinguish `I2V`, `T2V`, and `TI2V` subtypes (API already returns specific `baseModel` values)
- New setting `civitai_neo_wan_subfolder_by_type` (OFF by default): splits Wan downloads into `Wan/I2V/`, `Wan/T2V/`, `Wan/TI2V/` subfolders
- Fixed multi-level subfolder "already organized" check (was using `os.path.basename`, broke for `Wan/I2V` paths)
- Fixed Flux.2 Klein 4B/9B and Flux.2 D showing `F1` badge — now correctly shows `F2`

## v0.7.3 - Per-group Trigger Word Rows

- Each trigger word group gets its own row with individual copy and add-to-prompt buttons
- LORA tag row (`<lora:filename:1>`) shown as first entry in purple/monospace
- Clipboard copy with ✓ visual feedback (1.5s)
- "Add all to prompt" button when multiple groups exist

## v0.7.2 - Bug Fixes

- Fixed wildcard base-model subfolder being applied in GUI even when `wildcard_organize_by_base` is OFF (`civitai_api.py` path calculation was missing the wildcard guard)
- Fixed delete-by-SHA256 silently failing — `json_base` path not joined with `root`, making `os.path.exists` search in CWD instead of the model directory

## v0.7.1 - Wildcard Download Improvements

- Own subfolder per wildcard download (sd-dynamic-prompts compatible)
- Flat zip extraction — no double-nesting when the zip has internal folders
- Skip preview/gallery images for Wildcards
- New settings: `wildcard_own_folder` (ON by default), `wildcard_organize_by_base` (OFF by default)

## v0.6.3 - Download Reliability

- **File integrity check** — every download is verified against CivitAI's expected hash after completing; corrupted or incomplete files are detected and removed automatically
- **Faster batch queueing** — adding many models to the queue is now instant; metadata is fetched only when each download actually starts, not at queue time
- **Safer cancel** — cancelling a download or clearing the queue is now more reliable and won't cause hangs
- **Aria2 auto-reconnect** — if the download engine crashes during a session, it automatically restarts and resumes the current download
- **Skipped model feedback** — if a model can't be queued during batch selection, a visible error message appears in the Download Manager

## v0.6.2 - Queue Persistence

- **Download queue survives disconnects** — the queue is saved server-side; if your session ends (e.g. RunPod timeout), a restore banner appears next time you open the UI
- **One-click restore** — re-queue all interrupted downloads with a single button click

## v0.6.1 - Companion Files Banner

- **Companion files guidance** — a warning banner appears when downloading models that require additional files (e.g. Wan 2.2, FLUX, Qwen), with specific instructions per architecture
- **Background download fix** — downloads no longer stall when the browser tab is in the background

## v0.6.0 - Creator Management

- **Favorite creators** — mark creators as favorites; their cards get a gold glow and ⭐ badge
- **Ban creators** — hide cards from creators you don't want to see; one-click toggle
- **Persistent lists** — favorites and bans are saved to disk and restored across sessions
- **Mutually exclusive** — favoriting a creator removes them from the ban list and vice versa

## v0.5.0 - Dashboard Export & Rankings

- **Export dashboard** — download your collection stats as CSV or JSON
- **Top 10 largest files** — see which individual models take the most space
- **Top 10 categories by file count**
- **Orphan detection** — optional scan to find model files with missing or incomplete metadata

## v0.4.5 - Removed Model Handling

- **Graceful 404 handling** — when a model has been deleted from CivitAI, the extension shows the locally cached info instead of an error, with a clear warning banner

## v0.4.4 - Model Info Polish

- **LoRA activation syntax** — "Add to prompt" now inserts the correct `<lora:filename:1>` syntax automatically
- **SHA256 in model info** — hash shown in the version details; click to select for easy copy
- **Live progress bars** — Validate and Fix operations now show real-time progress

## v0.4.3 - Organization Validator

- **Validate organization** — read-only scan that shows which models are correctly placed, misplaced, or missing metadata
- **Fix misplaced files** — move flagged models to the correct folders in one click; backup created automatically
- **Instant undo** — revert the fix immediately without scrolling to the Undo section

## v0.4.2

- "Add to prompt" button now works in the model info overlay (CivitAI icon in txt2img/img2img)
- Various crash fixes

## v0.4.1

- Shift+click on meta field buttons to append to prompt instead of replacing
- Deleted models go to the OS recycle bin by default
- Search settings now persist correctly across restarts

## v0.4.0 - Update Intelligence

- Dashboard banner showing outdated model counts after scanning
- Batch update — select multiple outdated models and download all at once
- Version comparison by model family (not just version name)
- Retention policy on update: keep, move to trash, or replace

## v0.3.x

- Card color legend bar above the browser grid
- DNS retry on transient network failures
- Dashboard UX improvements (hide empty categories, scan summary)

## v0.1.0 - Neo Baseline

- Full Forge Neo / Gradio 4 compatibility
- Auto-organization system with backup and rollback
- Extended architecture support
