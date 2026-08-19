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

1. The model's CivitAI tags
2. The model description
3. The filename and the CivitAI model name, as extra hints

Tags come from the `.json` sidecar when the API is unavailable, so categorization keeps working offline once a model has been saved locally.

## Manual override

Each row in the LoraDex list shows a mini-thumbnail (click to zoom), the CivitAI model name, base model, installed version, filename, and a category dropdown.

- Change the dropdown and the row is marked as pending
- **Apply** commits that one row; **Reset** discards it
- The bar at the bottom applies or resets every pending change at once

> [!Note]
> Bulk actions apply to the **current page only**. Change page and the pending set starts fresh.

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
