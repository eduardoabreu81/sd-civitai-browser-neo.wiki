# Auto-Organization

The organization system sorts your models into subfolders based on their base model type, using the metadata saved alongside each file.

**Before:**
```
models/Lora/
├── model1.safetensors  (SDXL)
├── model2.safetensors  (Pony)
└── model3.safetensors  (FLUX)
```

**After:**
```
models/Lora/
├── SDXL/model1.safetensors
├── Pony/model2.safetensors
└── FLUX/model3.safetensors
```

## Auto-organize new downloads
Enable **"Auto-organize downloads"** in Settings → Model Organization.

## Organize existing models
Go to the **Organization** tab → pick the content types → choose the **Organization mode** (by base model, by LoRA category, or both) → click **📁 Organize into subfolders**.

## Safety
- Automatic backup before any operation (keeps the last 5)
- One-click undo
- Conflict detection (skips files that already exist at destination)
- Associated files (`.json`, `.png`, `.txt`) always move with the model

---

Related: [LoraDex](Feature-LoraDex) · [Metadata Maintenance](Feature-Metadata-Maintenance) · [Settings Reference](Settings-Reference)
