# MoE Support

Tightwad treats Mixture-of-Experts models as first-class as of v0.5. This page
covers what it does, how to configure it, and where the rough edges are.

## Feature summary

| Feature | Command |
|---|---|
| Defuse fused expert tensors to indexed form | `tightwad moe defuse` |
| Balanced bin-packing of experts across GPUs | `moe_placement: balanced` |
| Profile-guided placement (hot experts on fastest GPU) | `moe_placement: profile-guided` |
| Capture hot-expert counts | `tightwad moe profile` |
| MoE A/B benchmark | `tightwad moe bench` |

## Why defusion first

Most MoE GGUFs ship with **fused** expert tensors — one tensor per layer
holding every expert's weights. llama.cpp can't per-expert-split a fused
tensor, so the placement plan no-ops. `tightwad moe defuse` rewrites the
fused tensors to indexed form (`blk.L.ffn_*.E.weight`) by slicing along the
expert dimension:

```bash
tightwad moe defuse gpt-oss-120b.gguf gpt-oss-120b-indexed.gguf
```

Output size equals input size. No quantization change. Load the indexed
file with `llama-server` exactly like the fused original.

## Config

```yaml
models:
  gpt-oss-120b:
    path: /models/gpt-oss-120b-indexed.gguf
    moe_placement: balanced          # off | balanced | profile-guided
    moe_hot_profile: ~/.tightwad/moe-profile.json
```

Leaving `moe_placement` unset preserves the pre-0.5 behavior (layer-level
tensor split only).

## Profile-guided placement

1. Start the coordinator with `moe_placement: balanced`.
2. Run representative traffic through the proxy.
3. Capture a profile: `tightwad moe profile --follow-coord --duration 300 -o ~/.tightwad/profile.json`.
4. Summarize: `tightwad moe summary ~/.tightwad/profile.json`.
5. Switch `moe_placement` to `profile-guided` and point `moe_hot_profile` at
   the JSON.
6. Restart.

Hot-expert capture requires an instrumented llama.cpp build (see the
[patches README](https://github.com/youngharold/tightwad/blob/main/scripts/patches/README.md))
because llama.cpp's public API exposes no hook for expert-routing decisions.

## MoE benchmark

```bash
tightwad moe bench \
  --target-url http://192.168.86.29:1234 \
  --target-model minimax/minimax-m2.5 \
  --max-tokens 256 \
  --json benchmarks/minimax-m2.5-benchmark.json
```

Works against any OpenAI-compatible target (LM Studio, vLLM, llama-server).
Streams per-prompt TTFT, direct tok/s, proxy tok/s, rolling acceptance,
speedup.

## When NOT to use placement

- **Model fits on one GPU.** Single-GPU inference is always faster than
  any split. Leave `moe_placement` unset.
- **Dense model.** `tightwad doctor` will warn if you enable placement on
  a dense model.

## Limitations

- `-ot` regex semantics are llama.cpp `std::regex` (ECMAScript), not Python
  `re`. The narrow patterns Tightwad emits are within the overlap, but
  non-standard flag usage may produce surprises.
- Quantized defusion relies on contiguous per-expert byte slicing. Works on
  every known MoE layout today, but new formats may need the rewriter
  updated.
- Profile-guided requires the custom llama.cpp patch to produce useful
  data. Without it, profiles populate only `total_tokens` and
  profile-guided degrades to balanced.

## Related pages

- [[Benchmarking]]
- [[Hardware-Setup]]
- [[Speculative-Decoding]]
