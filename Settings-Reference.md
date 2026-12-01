# Settings Reference

Every option this extension registers, extracted from `scripts/civitai_gui.py`. The **Key** column is the name the option carries in Forge Neo's `config.json`.

## Settings → CivitAI Browser Neo

| Setting | Key | Default | What it does |
|---|---|---|---|
| Personal CivitAI API key | `custom_api_key` | *(empty)* | You can create your own API key in your CivitAI account settings, this required for some downloads. Requires UI reload |
| SFW only (use civitai.com) | `civitai_sfw_only` | `off` | When enabled, all CivitAI links and API calls use civitai.com. Disable for full access via civitai.red. Requires UI reload |
| Hide early access models | `hide_early_access` | `off` | Versions inside a timed early-access window: they cost Buzz now and become free once the window ends |
| Hide paid models | `hide_paid_models` | `off` | Versions behind a permanent Buzz purchase. Unlike early access, these never become free |
| Show a "N versions" badge on cards with several versions | `civitai_neo_show_versions_badge` | `on` | Counts the downloadable versions inside the active base-model filter. Download only takes the selected one; tick the ones you want under "Versions to download" in the model panel |
| Hide sub-folders that start with a `.` | `dot_subfolders` | `on` | — |
| Use local HTML file for model info | `use_local_html` | `off` | Uses the matching local HTML file when pressing CivitAI button on model cards in txt2img and img2img |
| Use local images in the HTML | `local_path_in_html` | `off` | Only works if all images of the corresponding model are downloaded |
| Page navigation as header | `page_header` | `off` | Keeps the page navigation always visible at the top. Requires UI reload |
| Gif/video playback in the browser | `video_playback` | `on` | Disable this option if you're experiencing high CPU usage during video/gif playback |
| Individual prompt buttons | `individual_meta_btn` | `on` | Turns individual prompts from an example image into a button to send it to txt2img |
| Resize preview images/videos in model cards | `resize_preview_cards` | `on` | Resize preview images/videos in model cards to improve loading speeds |
| Resize preview size | `resize_preview_size` | `512` | Size in pixels the width of preview images/videos. Images retain the aspect ratio |
| Resize saved preview images | `resize_preview_on_save` | `on` | Apply resizing to preview images when saving them locally? |
| Saved preview image format | `preview_format` | `PNG` | PNG preserves transparency; JPEG is smaller and faster to load |
| JPEG preview quality | `preview_jpeg_quality` | `90` | Only used when Saved preview image format is JPEG |
| Save model description to json | `model_desc_to_json` | `off` | This saves the models description to the description field on model cards |
| Send model from the cards CivitAI button to the browser, instead of showing a popup | `civitai_send_to_browser` | `off` | — |
| Custom save images location | `image_location` | *(empty)* | Overrides the download folder location when saving images. |
| Use sub folders inside custom images location | `sub_image_location` | `on` | Will append any content type and sub folders to the custom path. |
| Store the HTML and api_info in the custom images location | `save_to_custom` | `off` | — |
| Show NSFW badge on model cards | `show_nsfw_badge` | `on` | Display NSFW badge on model cards that are marked as NSFW content |
| Show status badges on model cards (New / Updated + base model) | `show_civitai_status_badges` | `on` | Displays green "New" or "Updated" badge and base model abbreviation (e.g. IL, Pony, FLUX) on the type badge — similar to the CivitAI website. Disable if you prefer a cleaner / smaller card layout. |
| Precise model family version comparison | `precise_version_check` | `on` | Check for updates using family and version (if disabled, compares only num version patterns) |
| CivitAI-style card theme (native Extra Networks cards) | `civitai_native_card_theme` | `off` | Restyles the txt2img/img2img checkpoint & LoRA cards to look like the CivitAI website: type/base-model badges on top, name + our action buttons on the bottom. Purely visual (CSS), safe alongside other UI themes. |
| Proxy address | `custom_civitai_proxy` | *(empty)* | Only works with proxies that support HTTPS, turn Aria2 off for proxy downloads |
| Path to custom CA Bundle | `cabundle_path_proxy` | *(empty)* | Specify custom CA bundle for SSL certificate checks if required |
| Disable SSL certificate checks | `disable_sll_proxy` | `off` | Not recommended for security, may be required if you do not have the correct CA Bundle available |
| Enable debug prints | `civitai_debug_prints` | `off` | Shows debug information in console for API calls and file operations. Requires UI reload |
| Move deleted models to system Trash instead of permanently deleting | `civitai_neo_delete_to_trash` | `on` | When enabled, deleted models are sent to the OS recycle bin/trash. Disable for permanent deletion. |

## Settings → CivitAI Browser Neo — Downloads

| Setting | Key | Default | What it does |
|---|---|---|---|
| Download models using Aria2 | `use_aria2` | `on` | Disable this option if you're experiencing any issues with downloads or if you want to use a proxy. |
| Disable Async DNS for Aria2 | `disable_dns` | `off` | Useful for users who use PortMaster or other software that controls the DNS |
| Show Aria2 logs in console | `show_log` | `off` | Requires UI reload |
| Number of connections to use for downloading a model | `split_aria2` | `64` | Only applies to Aria2 |
| Custom Aria2 command line flags | `aria2_flags` | *(empty)* | Requires UI reload |
| Automatically unpack .zip files after downloading | `unpack_zip` | `on` | — |
| Save API info of model when saving model info | `save_api_info` | `off` | creates an api_info.json file when saving any model info with all the API data of the model |
| Automatically save all images | `auto_save_all_img` | `off` | Automatically saves all the images of a model after downloading |
| Number of images to save | `save_img_count` | `16` | Number of images to save when using the Save Images button or when Automatically save all images is enabled |
| Save HTML file when saving model | `save_html_on_save` | `off` | If enabled, saves the HTML file locally when saving a model |

## Settings → CivitAI Browser Neo — Model Organization

| Setting | Key | Default | What it does |
|---|---|---|---|
| Auto-organize downloads into subfolders by model type | `civitai_neo_auto_organize` | `off` | When enabled, new downloads will automatically go into subfolders based on baseModel (e.g., SDXL/, Pony/, FLUX/) |
| Sort LoRAs into category subfolders (Character, Style, etc.) | `civitai_neo_lora_category_sort` | `off` | When enabled, LoRAs are further sorted into subfolders by usage category based on model tags. Requires Auto-organize and tags in .api_info.json. |
| Create "Other" folder for unrecognized models | `civitai_neo_create_other_folder` | `on` | When disabled, unrecognized models will be placed in the root folder |
| Create a subfolder per wildcard download | `civitai_neo_wildcard_own_folder` | `on` | Places each downloaded wildcard in its own subfolder (e.g. wildcards/emotion-pack/emotion-pack.txt). Compatible with sd-dynamic-prompts __subfolder/name__ syntax. |
| Organize wildcards by base model (SDXL/, Pony/, etc.) | `civitai_neo_wildcard_organize_by_base` | `off` | When enabled, wildcards are also sorted into base model subfolders like Checkpoints and LORAs. Most wildcards are architecture-agnostic, so this is OFF by default. |
| Organize Wan models into subfolders by type (I2V / T2V / TI2V) | `civitai_neo_wan_subfolder_by_type` | `off` | When enabled, Wan models are split into Wan/I2V/, Wan/T2V/, Wan/TI2V/ subfolders instead of a single Wan/ folder. Useful because I2V and T2V use different resources. |
| Enable debug logs for organization system | `civitai_neo_debug_organize` | `off` | Show detailed debug logs when organizing models. Useful for troubleshooting baseModel detection issues. |
| Old version retention policy after model update | `civitai_neo_update_retention` | `replace` | 'keep' both files, 'move to _Trash' (subfolder next to old file), or 'replace' (delete old before downloading new) |
| Sync card delete button visibility with selected version | `civitai_neo_sync_card_delete` | `on` | When enabled, the delete shortcut on outdated cards hides automatically if the selected version in the panel is not the installed one. Requires UI reload. |
| Custom model categories (JSON format) | `civitai_neo_model_categories` | *(empty)* | Advanced: Customize folder names and detection patterns. Leave empty for defaults (SD, SDXL, Pony, Illustrious, NoobAI, Flux.1, Flux.2, Flux.3, Krea, Wan, LTX, LTX 2, Qwen, Qwen 2.1, MiniMax H3, Ming Image, MOSS Image, Iris 3B, Z-Image, Ernie, Fibo, Lumina, Anima, Chroma) |

---

Related: [Auto-Organization](Feature-Auto-Organization) · [Downloads & Previews](Feature-Downloads) · [Paid vs. Early Access](Feature-Paid-vs-Early-Access) · [Native Extra Networks Cards](Feature-Native-Cards)
