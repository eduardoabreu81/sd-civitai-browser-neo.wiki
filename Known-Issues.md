# Known Issues & Limitations

- Update detection matches versions by their ID or SHA256; the file name is only a fallback for old installs without that information, and those may still miss some outdated models.
- `nsfwLevel` checks are not 100% accurate.
- ModelScope content-type and base-model detection is heuristic and may misclassify unusual models.
- Cross-source SHA256 double-check and a separate **Not found on CivitAI** filter are not implemented yet (planned for v1.3.0).
- Hugging Face remains URL-only until a curated catalog is built.
- CivArchive pagination is client-side over the public search window that CivArchive returns.
- With Forge Neo's multi-directory flags (`--lora-dirs`, `--ckpt-dirs`, `--vae-dirs`), **new downloads all land in the first directory** given for that type. Every configured directory is scanned, so nothing goes missing from the library view, but there is no per-download folder picker across them — use the **Custom sub-folder** field if you need a different destination. See [Installation](Installation#multiple-model-directories).

---

Related: [Roadmap](Roadmap) · [Report a bug](https://github.com/eduardoabreu81/sd-civitai-browser-neo/issues)
