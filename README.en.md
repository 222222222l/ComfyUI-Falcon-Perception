# ComfyUI Falcon Perception

[中文](README.md) · [English](README.en.md)

A community ComfyUI integration for [TII Falcon-Perception](https://huggingface.co/tiiuae/Falcon-Perception). An image and a natural-language query produce instance masks, a combined mask, and instance metadata. TII provides the underlying vision model; this repository adds local loading, node interfaces, and attention compatibility adaptations.

## Implementation scope

- `falcon_core/` bundles model code instead of downloading Python modules at runtime. Bundled code still requires review and version maintenance.
- `model_loader.py` loads safetensors and adapts selected PyTorch attention interfaces.
- `nodes.py` exposes loading and segmentation. Compilation and attention backends depend on the actual PyTorch, CUDA, Triton, and operating-system combination.

The repository does not supply a complete PyTorch/Windows compatibility matrix, matched memory benchmarks, or independent segmentation evaluation. It therefore makes no bug-free, universal-compatibility, or fixed-memory-saving claim.

## Installation and usage

Use the Python environment running ComfyUI. The implementation imports `torch.nn.attention.flex_attention`; the existing requirement is PyTorch ≥2.5, with individual configurations still requiring validation.

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/222222222l/ComfyUI-Falcon-Perception.git
cd ComfyUI-Falcon-Perception
python -m pip install -r requirements.txt
```

Obtain the matching `model.safetensors` from the [official model repository](https://huggingface.co/tiiuae/Falcon-Perception/tree/main) and place it in `ComfyUI/models/falcon_perception/`. Restart and load [`example-workflow.json`](example-workflow.json), or connect **Load Falcon Perception Model → Falcon Perception Generate**.

The generation node accepts a query, decoding limit, and image-size bounds, and returns `combined_mask`, `individual_masks`, and `info`. Start with a small image. `compile_model` is an optional optimization, not a correctness requirement. Object identification and mask boundaries can fail.

## Validation and provenance

Report the code commit, ComfyUI/PyTorch/CUDA/Triton versions, device, query, dimensions, and a shareable failing example. A compilation fallback does not establish successful inference; attention changes should be checked against upstream numeric outputs and masks.

The model and original architecture are from the [Technology Innovation Institute](https://huggingface.co/tiiuae/Falcon-Perception). This snapshot lacks a repository-level `LICENSE` and complete third-party provenance inventory. Public readability does not grant additional redistribution or commercial rights. Establish source commits, copyright notices, and applicable licenses for bundled files before treating this as a redistributable component.
