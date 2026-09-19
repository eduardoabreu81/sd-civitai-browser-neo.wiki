# LoraDex — LoRA Category Manager

**LoraDex** is a sub-tab inside **Local Models**. A large LoRA collection is hard to navigate by filename alone, so LoraDex assigns every LoRA a *category* and lets that category drive both the card badges and the folder layout on disk.

## The categories

| Category | Detected from keywords like |
|---|---|
| **Character** | character, celebrity, person, people |
| **Style** | style, art style, aesthetic |
| **Clothing** | clothing, fashion, outfit, costume, dress, shirt |
| **Concept** | concept, theme, object, item, weapon, vehicle |
| **Pose** | pose, action, stance, position, standing, sitting |
| **Background** | background, environment, scenery, landscape, indoor, outdoor |
| **Utility** | utility, tool, helper, noise, offset, detail |
| **Slider** | slider, increase/decrease, boost/reduce, more/less, enhance/weaken, adjust, strength |

**Slider** gets extra treatment: beyond keyword matching, `_detect_slider_semantics()` recognises phrasings like *"X slider"*, *"slider for X"*, *"increase X"*, *"X booster"*, and *"X adjuster"* — the patterns that actually show up in slider LoRA descriptions but never in a plain tag list.

## Auto-categorization

`categorize_lora_by_tags()` builds its suggestion from, in order of weight:

1. The model's official CivitAI tags
2. The model description
3. The filename and the CivitAI model name, as extra hints

Tags are the strongest signal, so keeping them up to date matters: they're saved automatically to the `.json` sidecar on every download, and **Fetch official tags** (Organization tab, with a shortcut in LoraDex) backfills them for models you already have — it groups by model, so it costs one request per listing rather than one per file, and only touches files still missing tags unless you tick "Refresh tags that already exist". Tags come from the sidecar when the API is unavailable, so categorization keeps working offline once a model has been saved locally.

Each suggestion also carries a confidence level, shown as a shaded robot badge — useful when sorting the LoraDex list by "least confident first" during a review pass.

## Custom categories

Categories aren't limited to the built-in eight. The category field accepts any text, with suggestions drawn from, in order of trust: the built-in names, categories already used in your sidecars, the folder names your library is actually organized into, and tags common enough across your library to work as a category. Each row also suggests that specific model's own tags. Whatever you type is sanitized into a single safe folder-name segment, and the status line explains why if anything gets adjusted or refused.

## Manual override

Each row in the LoraDex list shows a mini-thumbnail (click to zoom), the CivitAI model name, base model, installed version, filename, and a category field.

- Change the field and the row is marked as pending
- **Apply** commits that one row; **Reset** discards it
- The bar at the bottom applies or resets every pending change on the current page at once

For reviewing a large library, use the tools above the list instead of paging through it:

- **Suggested only** narrows the list to rows carrying an auto-suggestion, so you can review "everything guessed as Style" as a batch
- **Sort → Least confident first** brings the shakiest guesses to the top and leaves the confident ones alone
- Per-row checkboxes plus a page-select toggle and a **Set selected to** bar apply one category to a whole selection at once
- **Apply changes on ALL pages** commits every pending change across the entire library in one action — it previews how many files it will touch before you confirm, and only counts changes made through the selection tools, not unsaved edits sitting in a single row's dropdown on the page you're currently viewing

The choice is written to the model's `.json` sidecar as `loraCategory`, and **a manual `loraCategory` always wins over auto-detection** — everywhere it's read: the card badge, bulk organization, and download-time folder resolution.

## Category badge

LoRA cards show their category as a badge below the model-type badge, in the Browser, in Local Models, and on WebUI's native Extra Networks cards (see [Native Extra Networks Cards](Feature-Native-Cards)).

## Organizing by category

Enable **Sort LoRAs into category subfolders** (`civitai_neo_lora_category_sort`) and LoRAs sort into:

```
models/Lora/<base>/<category>/
├── SDXL/Character/…
├── SDXL/Style/…
└── Pony/Slider/…
```

This applies both to new downloads and to bulk organization from the **Organization** tab. It combines with **Organize by base model** or works on its own — see [Auto-Organization](Feature-Auto-Organization) for how the two modes compose.

---

Related: [Local Models](Feature-Local-Models) · [Auto-Organization](Feature-Auto-Organization) · [Native Extra Networks Cards](Feature-Native-Cards) · [Settings Reference](Settings-Reference)
