# Upstream Reference

Summaries of vendored upstream documentation. Full documents are in `documentation/guides/` in the main repository.

---

## Kohya SS sd-scripts

The training backend is built on Kohya SS sd-scripts, vendored at `trainer/derrian_backend/sd_scripts/`.

### Training Guides

| Model | Summary | Full Doc |
|-------|---------|----------|
| **General** | Core training script for SD1.5/SD2.1 LoRA training. Covers dataset preparation, configuration, and training options. | [`documentation/guides/training/general/train_network.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/general/train_network.md) |
| **SDXL** | SDXL-specific training parameters, resolution handling, and LoRA configuration. | [`documentation/guides/training/SDXL/sdxl_train_network.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/SDXL/sdxl_train_network.md) |
| **Flux** | Flux.1 dev/schnell LoRA training. Supports fp8 base models for reduced VRAM. | [`documentation/guides/training/flux/flux_train_network.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/flux/flux_train_network.md) |
| **SD3** | Stable Diffusion 3 / 3.5 training with network support. | [`documentation/guides/training/SD3/sd3_train_network.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/SD3/sd3_train_network.md) |
| **Anima** | Anima model training — high VRAM requirements. Uses `clip_skip: 1` with specific token handling. | [`documentation/guides/training/anima/anima_train_network.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/anima/anima_train_network.md) |
| **Lumina** | Lumina model training pipeline. | [`documentation/guides/training/lumina/lumina_train_network.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/lumina/lumina_train_network.md) |
| **HunyuanImage** | Hunyuan image training network. | [`documentation/guides/training/hunyuan/hunyuan_image_train_network.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/hunyuan/hunyuan_image_train_network.md) |
| **Advanced** | Advanced network training with detailed parameter documentation. | [`documentation/guides/training/advanced/train_network_advanced.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/advanced/train_network_advanced.md) |
| **Dreambooth** | Dreambooth-style training for SD models. | [`documentation/guides/training/dreambooth/train_db_README-ja.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/dreambooth/train_db_README-ja.md) |
| **Fine-Tune** | Full fine-tuning guidance. | [`documentation/guides/training/fine-tune/fine_tune.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/fine-tune/fine_tune.md) |
| **Textual Inversion** | Textual inversion / embedding training. | [`documentation/guides/textual-inversions/train_textual_inversion.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/textual-inversions/train_textual_inversion.md) |

### Configuration Reference

| Document | Summary |
|----------|---------|
| **Config Guide (English)** | Full configuration parameter reference. | [`documentation/guides/configuration/config_README-en.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/configuration/config_README-en.md) |
| **Training Config (English)** | Training-specific configuration options. | [`documentation/guides/training/configuration/config_README-en.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/configuration/config_README-en.md) |

### WD14 Tagging

| Document | Summary |
|----------|---------|
| **WD14 Tagger (English)** | WD14 tagger configuration, model selection, threshold settings. | [`documentation/guides/tagging/wd14_tagger_README-en.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/tagging/wd14_tagger_README-en.md) |

### Image Generation

| Document | Summary |
|----------|---------|
| **Generation Guide (English)** | Image generation with trained models. Generation parameters and workflows. | [`documentation/guides/generation/gen_img_README.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/generation/gen_img_README.md) |

### Masked Loss

| Document | Summary |
|----------|---------|
| **Masked Loss (English)** | Training with attention masking for focused region training. | [`documentation/guides/training/masked-loss/masked_loss_README.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/training/masked-loss/masked_loss_README.md) |

---

## LyCORIS

LyCORIS (LoRA beyond Conventional) provides advanced LoRA methods, vendored at `trainer/derrian_backend/lycoris/`.

### Algorithm Types

| Algorithm | Description | Full Doc |
|-----------|-------------|----------|
| **LoRA** | Standard Low-Rank Adaptation | [`documentation/guides/lycoris/Algo-Details.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Algo-Details.md) |
| **LoCon** | LoRA with convolution layers | Same doc |
| **LoHa** | Hadamard product-based LoRA | Same doc |
| **LoKr** | Kronecker product-based LoRA | Same doc |
| **DoRA** | Weight-Decomposed Low-Rank Adaptation | Same doc |

### Key Documents

| Document | Summary |
|----------|---------|
| **Algorithm Details** | Comprehensive breakdown of each LoRA variant, mathematical foundations, and when to use each type. | [`Algo-Details.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Algo-Details.md) |
| **Algorithm List** | Quick reference of all available algorithms. | [`Algo-List.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Algo-List.md) |
| **API Reference** | LyCORIS module API documentation. | [`API.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/API.md) |
| **Conversion Scripts** | Converting between LoRA types and formats. | [`Conversion-scripts.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Conversion-scripts.md) |
| **Demo** | Usage examples and demonstrations. | [`Demo.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Demo.md) |
| **Guidelines** | Best practices for using LyCORIS modules. | [`Guidelines.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Guidelines.md) |
| **Network Arguments** | Network module parameter reference. | [`Network-Args.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Network-Args.md) |
| **Preset Configuration** | LyCORIS preset system documentation. | [`Preset.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Preset.md) |
| **Resources** | Additional references and links. | [`Resources.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/documentation/guides/lycoris/Resources.md) |

---

## Custom Optimizers

Vendored at `trainer/derrian_backend/custom_scheduler/`. Provides optimizer implementations beyond standard PyTorch:

- **CAME** — Confidence-guided Adaptive Memory Efficient optimization
- **Compass** — Composite optimizer
- **LPFAdamW** — Low-pass filtered AdamW
- **Lion8bit** — Lion optimizer with 8-bit quantization
- **Prodigy** — Adaptive learning rate
- **AdaFactor** — Low-memory factorized optimizer
- **D-Adaptation** — Learning-rate-free optimization

---

## Upstream Bug Fixes

20 upstream bugs identified by CodeRabbit on PR #361 and fixed in the vendored code. Documented in:

[`docs/upstream-bug-fixes-2026-05-05.md`](https://github.com/Ktiseos-Nyx/Ktiseos-Nyx-Trainer/blob/main/docs/upstream-bug-fixes-2026-05-05.md)

Fixes span sd-scripts (anima_vae, lora_diffusers, oft, tagger, SDXL/SD3/Hunyuan/Lumina trainers, EDM2 loss, strategy files, cache utilities) and LyCORIS (full, regex_args, oft, oft_flux). Issues include API inconsistencies, variable shadowing, IndexError, AttributeError, device mismatch, and more.

---

## Note on Upstream Documentation

The documentation in `documentation/guides/` is copied from upstream sd-scripts and LyCORIS for reference. Not all context applies 100% to this system — sd-scripts is a native CLI tool, vendored here via the Derrian Distro integration. Native documentation within the training system is being added during the beta phase.
