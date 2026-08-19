# Known Issues & Limitations

- Update detection still depends partly on filename and model-name matching, and may miss some outdated models.
- `nsfwLevel` checks are not 100% accurate.
- ModelScope content-type and base-model detection is heuristic and may misclassify unusual models.
- Cross-source SHA256 double-check and a separate **Not found on CivitAI** filter are not implemented yet (planned for v1.1.0).
- Hugging Face remains URL-only until a curated catalog is built.
- CivArchive pagination is client-side over the public search window that CivArchive returns.

---

Related: [Roadmap](Roadmap) · [Report a bug](https://github.com/eduardoabreu81/sd-civitai-browser-neo/issues)
