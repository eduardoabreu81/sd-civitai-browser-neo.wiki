# Native Extra Networks Cards

The extension can enrich WebUI's **own** checkpoint and LoRA cards in txt2img/img2img — the ones under Extra Networks — using the sidecars already on disk. No extra API calls, no folder walk, so it is safe to run on every Extra Networks refresh.

Each native card can show:

- The base model badge (IL, Pony, FLUX, SDXL, …)
- The confirmed LoRA category
- Trigger words
- The real CivitAI model name instead of the filename

Cards rendered after the initial page load — when you switch tabs or scroll — pick up their badges automatically through a `MutationObserver`.

## CivitAI-style card theme

**Settings → CivitAI Browser Neo → CivitAI-style card theme (native Extra Networks cards)** (off by default) restyles those cards to look like the CivitAI website: type and base-model badges on top, name plus action buttons on the bottom, actions revealed on hover. It is purely visual (CSS) and safe alongside other UI themes.

---

Related: [LoraDex](Feature-LoraDex) · [Model Info & Send to txt2img](Feature-Model-Info) · [Settings Reference](Settings-Reference)
