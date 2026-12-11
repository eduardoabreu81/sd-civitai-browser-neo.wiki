# Roadmap

Shipped milestones and what is planned next. Details of each shipped item are in the [Changelog](Changelog).

### v0.7.0 — Forge Neo Compatibility *(complete)* ✅

### v0.7.1 — Wildcard Download Improvements *(complete)* ✅

### v0.7.2 — Bug Fixes *(complete)* ✅

### v0.7.3 — Per-group Trigger Word Rows *(complete)* ✅

### v0.7.4 — Wan I2V/T2V Differentiation *(complete)* ✅

### v0.8.0 — Trigger Word Consolidation *(complete)* ✅

### v0.8.1 — Trigger Word Bugfixes & Resilience *(complete)* ✅

### v0.8.2 — Checkpoint SHA256 Cache Sync *(complete)* ✅

### v0.8.3 — Safer Delete Flow for Installed/Outdated Models *(complete)* ✅

### v0.9.0 — CivitAI Domain Support, Update Mode Isolation & Download Resilience *(complete)* ✅

### v1.0.0 — First Stable Release *(complete)* ✅
- Multi-Source Browser: direct adapters for CivitAI, CivArchive, ModelScope, and Arc en Ciel, plus paste-a-URL support for Hugging Face
- **Deleted from CivitAI** filter for CivArchive
- External-source provenance in cards and detail panels
- Local Models rebuilt: self-contained, paginated, with Update Models merged in
- LoraDex and LoRA category management
- Native Extra Networks card badges and the opt-in CivitAI-style card theme
- Paid vs. Early Access separation with independent hide filters
- Metadata verification and CivArchive recovery for delisted models
- Explicit GGUF support across download, organization, local review, and metadata flows
- Passive account badge on the Dashboard

### v1.0.1 — Reliable Batch Downloads & Smarter LoraDex *(complete)* ✅
- Batch-download selection snapshot and Browser/Local state isolation
- Custom LoRA categories, bulk category review, and misclassification fixes
- Official CivitAI tags captured on download and backfillable on demand with **Fetch official tags**
- Removed the account status badge — broken since an August 2026 CivitAI API change

### v1.0.2 — Safer Updates & Correct Install Paths *(complete)* ✅

### v1.0.3 — Video Previews & Correct Early-Access Checks *(complete)* ✅

### v1.1.0 — Multi-Version Pages *(complete)* ✅
- **N versions** card badge for pages with several downloadable versions inside the base filter
- **Versions to download** checklist in the model panel; Download queues what is ticked
- Download all selected honors the ticks, with a summary of versions left behind

### v1.1.1 — Base-Model Filters in Sync *(complete)* ✅
- Base-model filter re-checked against CivitAI and the Forge Neo extensions: MiniMax H3 Image, Fibo 2.0 and Ming Image Design added; SDXL Turbo, MOSS Image Base, Flux.2 D and Wan Video 2.2 TI2V-5B removed

### v1.1.2 — Content Types in Sync *(complete)* ✅
- Content-type filter re-checked against CivitAI: UNet, TextEncoder, CLIP, LLM, VisionLanguage and CLIPVision added; Workflows, ComfyWorkflows and Hypernetwork removed

### v1.2.0 — Organization Reads the File *(complete)* ✅
- Validate Organization reads the safetensors header: the file wins over a conflicting CivitAI label, and existing family folders are reused
- Organization scan lists the files not found on CivArchive
- Display names in the content-type pickers
- Per-family update status, Local **Update selected** scoped to the base-model filter, and same-named re-uploads detected as updates
- **Send to txt2img** switches tabs; ComfyUI workflow metadata left out of the parameters

### v1.3.0 — Curation Depth *(planned)*
- **Cross-source SHA256 double-check** against CivitAI metadata when external sources provide or allow resolving a file hash
- **Not found on CivitAI** filter, as a state distinct from "Deleted from CivitAI"
- **Hugging Face curated catalog** for safer discovery of Forge-compatible repositories (until then, HF stays URL-only)
- **Organization by Tag — Phase 1 (partial)**: saving CivitAI tags to the `.json` sidecar shipped in v1.0.1; an editable user-tags field in the model panel is still planned
- **Organization by Tag — Phase 2**: pick "anchor" tags in the Organization tab → models with that tag sort into `<type>/<tag>/` subfolders, independent of base-model organization
- Saved search presets
- Favorites in creator/user search
- Additional direct adapters (TensorArt, SeaArt, PixAI, Shakker, Tungsten, Civision, TensorHub, Yodayo, Moescape)
