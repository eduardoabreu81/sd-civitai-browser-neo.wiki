# Downloads & Previews

## The queue

Every download goes through a server-side queue, so the UI never blocks and multiple models download in sequence.

- **Queue persistence** — the queue is saved server-side. If your session dies (a RunPod timeout, a closed tab), a restore banner appears next time you open the UI and re-queues everything interrupted with one click. Items that already failed are included in the banner.
- **Per-tab origin** — each queue item records which tab started it, so a Local Models update drives the Local progress bar and a Browser download drives the Browser one.
- **Cancel** — individually, or clear the whole queue at once.
- **Batch queueing is instant** — metadata is fetched when a download actually starts, not when it is queued.
- **Skip what you already have** — "Download all selected" skips models that are already installed and up to date.
- **Base-model filter respected** — a bulk download picks the newest version *matching the active Browser filter*, not the global newest. Without this, filtering for SDXL and hitting download-all could pull a Chroma or Anima version instead.

## Pages with several versions

Creators often publish several models on one page: poses, faces, outfits, or one LoRA per base model. Download used to take only the selected version (or, in a batch, the newest one), with nothing to say there was more.

- **N versions badge** — a card shows it when the page has more than one downloadable version inside the active base-model filter. Early access and paid versions are not counted. Turn it off with `civitai_neo_show_versions_badge`.
- **Versions to download** — the model panel lists every version of the page inside the base filter, with `[Installed]`, `(Early Access)` and `(Paid)` marked. The version dropdown still decides what the panel shows; the checklist decides what **Download model** queues. Only the shown version starts ticked.
- **The shown version** downloads exactly as before, with the file, filename and folder from the panel. **Other ticked versions** are queued as additions: nothing installed is replaced, they use the API filename and the batch folder rules, and installed or gated ticks are skipped.
- **Filename clashes** — when an added version would land on the same filename as a queued or existing file, the version name is appended (`ABG_Krea 2.safetensors`, then `_2`, `_3`).
- **Batches** — ticks are remembered per model until they are queued. **Download all selected** queues them instead of the automatic choice for that model, and lists the models that still have free versions left behind.

## Aria2

Downloads use Aria2 by default for multi-connection speed (`use_aria2`, 64 connections by default).

- **Auto-reconnect** — if the engine crashes mid-session it restarts and resumes the current download.
- **HTTP 429 backoff** — CivitAI rate-limits are retried automatically with backoff and a fresh link, instead of failing the item.
- **30s timeout with up to 3 retries** for transient network failures; DNS failures are retried too.
- Turn Aria2 **off** when downloading through a proxy — the proxy path does not go through Aria2.

## File integrity

Every completed download is verified against CivitAI's expected SHA256 (read in an 8MB buffer). Corrupt or truncated files are detected and removed automatically.

**Silent update detection:** a hash mismatch is not automatically a failure. The extension re-queries `/api/v1/model-versions/{version_id}` — if the author replaced the file without publishing a new version, the new hash is accepted and the local metadata is refreshed instead of the download being rejected.

## Gated downloads

Downloads of early-access and paid versions are blocked **before** the request is made, with a message naming which gate applies. See [Paid vs. Early Access](Feature-Paid-vs-Early-Access).

## Previews and gallery images

- **Format** — `preview_format` saves previews as PNG (default) or JPEG, with `preview_jpeg_quality` controlling compression. Switching to JPEG removes the leftover `.preview.png`/`.png` duplicates so you don't end up with both.
- **Resizing** — `resize_preview_on_save` and `resize_preview_size` cap the stored preview dimensions.
- **Gallery images** — `auto_save_all_img` saves up to `save_img_count` sample images alongside the model. These are saved on Local-tab updates too, not only on first download.
- **Custom location** — `image_location` redirects saved images elsewhere, optionally with per-model subfolders, and optionally storing the `.html` and `.api_info.json` there as well.

### Preview reliability

Two long-standing failure modes were fixed in v1.0.0:

- **False "Unable to load preview images"** on freshly-published versions. The dedicated `/model-versions/{id}` call often fails for a version published minutes ago. The extension now retries through a second endpoint and, as a last resort, reuses the images already fetched for the model page — keeping the full per-image generation data (prompt, sampler, steps, CFG, seed) rather than degrading to bare thumbnails. The Local Models detail panel also detects a cached preview stuck in that error state and rebuilds it on the next click instead of serving the broken cache forever.
- **"Replace installed" writing the wrong version's metadata.** The `.html`/`.json` sidecar was being regenerated against whichever version was still flagged installed on disk at that moment — which, during a replace, is the *old* one. The preview is now resolved against the version actually being downloaded.

## Companion files

Some architectures need extra files to work (Wan 2.2, FLUX, Qwen, Krea 2). A warning banner appears at download time with the specific requirement for that architecture. See [Supported Model Types](Supported-Model-Types).

---

Related: [Paid vs. Early Access](Feature-Paid-vs-Early-Access) · [Auto-Organization](Feature-Auto-Organization) · [Local Models](Feature-Local-Models) · [Settings Reference](Settings-Reference)
