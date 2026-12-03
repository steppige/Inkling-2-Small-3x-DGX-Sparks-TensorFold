<h1 align="center">Inkling 2 Small for DGX Sparks /w Cyber lane</h1>

<p align="center">
  <img src=".github/image.webp" alt="Inkling 2 Small for DGX Sparks /w Cyber lane" width="100%" />
</p>

<p align="center">
  <sub>by <a href="https://x.com/MiaAI_lab">Mia's AI Lab</a></sub>
  <br><br>
  <a href="https://github.com/sponsors/MiaAI-Lab" target="_blank" rel="noopener noreferrer" style="display:inline-block;margin:0 8px;vertical-align:middle;"><img src="https://img.shields.io/badge/Sponsor%20me%20on%20GitHub-181717?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor me on GitHub" height="28" style="height:28px;width:auto;vertical-align:middle;border:0;" /></a>
  <a href="https://x.com/MiaAI_lab" target="_blank" rel="noopener noreferrer" style="display:inline-block;margin:0 8px;vertical-align:middle;"><img src="https://img.shields.io/badge/Follow%20me%20on%20X-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow Mia on X" height="28" style="height:28px;width:auto;vertical-align:middle;border:0;" /></a>
</p>

> **Release v1.0** (2026-12-02): the first release of this recipe, TensorFold patches `0001`–`0085`.

> **This fork adds three Sparks: TP=3 on three DGX Sparks wired as a triangle of direct CX7 cables (experimental, patches `0086`–`0087`).** Measured on the same Sparks against TP=2: +55% Italian prose, +46% English prose, +29% code for one request, 171 tok/s prose with 8 at once. See [Three Sparks](#three-sparks-tp3-triangle-experimental); everything else is MiaAI-Lab's v1.0.

Serve **[Mia-AiLab/Inkling-2-Small-EXL3-2.55bpw](https://huggingface.co/Mia-AiLab/Inkling-2-Small-EXL3-2.55bpw)** (default) or **[Mia-AiLab/Inkling-2-Small-DERISKED-Cyber-2.55bpw](https://huggingface.co/Mia-AiLab/Inkling-2-Small-DERISKED-Cyber-2.55bpw)** (`DERISKED=1`) on **2× NVIDIA DGX Spark (GB10 `sm_121`, TP=2)**, **3× DGX Spark wired as a triangle (TP=3, experimental, patches `0086`–`0087`)** or **4× DGX Spark (TP=4)** using [TensorFold](https://github.com/ajensenwaud/TensorFold) (`tensorfold-native`, patches `0001`–`0085`).

The checkpoint (~188 GiB) lives on `spark1` only; workers mount it read-only over NFSv4.2 on ConnectX-7 (`10.80.0.1`) and communicate via RoCE v2 / NCCL.

## The Cyber lane (`DERISKED=1`)

The recipe serves one of two checkpoints, chosen by the `DERISKED` flag. Both use the same engine, patches, launchers and settings:

| | `DERISKED=0` (default) | `DERISKED=1` (Cyber lane) |
| --- | --- | --- |
| Checkpoint | [`Mia-AiLab/Inkling-2-Small-EXL3-2.55bpw`](https://huggingface.co/Mia-AiLab/Inkling-2-Small-EXL3-2.55bpw) | [`Mia-AiLab/Inkling-2-Small-DERISKED-Cyber-2.55bpw`](https://huggingface.co/Mia-AiLab/Inkling-2-Small-DERISKED-Cyber-2.55bpw) (gated: accept the access agreement first, see below) |
| Quantized from | Stock [`thinkingmachines/Inkling-2-Small`](https://huggingface.co/thinkingmachines/Inkling-2-Small) | [`Blackfrost-Research/Inkling-2-Small-Derisked`](https://huggingface.co/Blackfrost-Research/Inkling-2-Small-Derisked) |
| Local directory (`MODEL_DIR`) | `~/models/hf/Inkling-2-Small-EXL3-2.55bpw-g28` | `~/models/hf/Inkling-2-Small-Derisked-EXL3-2.55bpw-s28` |
| Served model label | `Inkling-2-Small` | `Inkling-2-Small-DERISKED` |
| License | Apache 2.0 | The Derisked release's own terms (see its model card) |

**What "Derisked" is.** Blackfrost-Research's Derisked release is a behaviourally modified Inkling-2-Small. Its stated goal is to remove false refusals and moral-hedging tails on ordinary requests while keeping the model's capability, for controlled research and internal evaluation. The change is in the weights, and it is small: only 18 BF16 attention-writer tensors (`attn.wo_ud`, layers 20–37) differ from upstream. The routed experts, router, embedding, head, vision tower and MTP head are byte-identical to stock Inkling-2-Small.

**What the Cyber quant is.** Mia's AI Lab quantized the Derisked release with the same recipe as the default checkpoint: EXL3 routed experts at 2.55 bpw on average (2/3/4 bits per projection by layer, mcg codebook), with everything else copied byte for byte. The calibration set includes defensive-security (39K tokens) and offensive-security (38K tokens) material alongside code, tool calls, math and chat, so the experts are calibrated on security prompts too.

**Fidelity** (measured against Inkling-2-Small-Derisked itself, so it shows quantization error only): KL 0.0088 nats per token on the model's own text, 97.0% top-1 agreement, and perplexity +0.4%. The full tables are on the [model card](https://huggingface.co/Mia-AiLab/Inkling-2-Small-DERISKED-Cyber-2.55bpw).

**Serving.** Both checkpoints have the same size (~188 GiB), the same bit plan and the same tensor layout. The memory budget, context, KV pool, DSpark drafts and vision tower are identical, and no image rebuild is needed to switch lanes. Stop the running lane and start the other one:

```bash
./stop.sh && DERISKED=1 ./start.sh          # TP=2, Cyber lane
./stop.sh && DERISKED=1 TP=4 ./start.sh    # TP=4, Cyber lane
./stop.sh && ./start.sh                     # back to the default
```

**Access agreement.** The Cyber checkpoint is gated on Hugging Face. Access is granted automatically once you accept its terms: use only for security research, authorized security testing and model evaluation, and follow the Derisked release's and Thinking Machines Lab's terms. Before the first `DERISKED=1` start:

1. Open the [model page](https://huggingface.co/Mia-AiLab/Inkling-2-Small-DERISKED-Cyber-2.55bpw), sign in, fill in the form and click **Agree and access**.
2. On `spark1`, log in with the same account: `hf auth login` (or `export HF_TOKEN=hf_...`; the token is needed when the host has no `hf` CLI and the download runs inside the Docker image).

Without both, the automatic download fails with `401`/`403`. The default checkpoint (`DERISKED=0`) is not gated.

Each lane needs its own NFS export on `spark1` (see Quick start). Set `DERISKED=1` in `.env` to make the Cyber lane the default.

## Quick start

`./start.sh` automatically builds the Docker image (with all patches, CUDA fatbins, and `xgrammar`), downloads the checkpoint from Hugging Face if missing, ships the image to the worker(s), and starts the OpenAI-compatible API on port `8888`.

```bash
# 1. Export the checkpoint directory on spark1 over NFS (once):
#    /etc/exports:
#      /home/<user>/models/hf/Inkling-2-Small-EXL3-2.55bpw-g28 10.0.0.0/16(ro,no_subtree_check,fsid=4110) 10.80.0.0/16(ro,no_subtree_check,fsid=4110)
#      /home/<user>/models/hf/Inkling-2-Small-Derisked-EXL3-2.55bpw-s28 10.0.0.0/16(ro,no_subtree_check,fsid=4109) 10.80.0.0/16(ro,no_subtree_check,fsid=4109)   # Cyber lane
#    sudo exportfs -ra

# 2. Launch:
./start.sh                    # TP=2 (spark1 + spark2), default model
DERISKED=1 ./start.sh         # TP=2 (spark1 + spark2), Cyber lane (DERISKED model)
TP=4 ./start.sh               # TP=4 (spark1..spark4)
```

Common commands:

```bash
./start.sh restart            # restart TP=2
./stop.sh                     # stop all ranks on spark1..spark4
DRY_RUN=1 ./start.sh          # print commands without changing anything
docker logs -f inkling2-small-tf
```

## Performance (2× DGX Spark GB10, TP=2)

Measured via [sparkDash](https://github.com/MiaAI-Lab/sparkDash/) on `Inkling-2-Small-EXL3-2.55bpw-g28` with recipe defaults (`KV_DTYPE=int4`, `DRAFTS=1` DSpark, `VISION=1`, `CONTEXT=524288`, `PARALLEL=4`, `TF_INKLING2_GLOBAL_POOL_TOKENS=1048576`).

### Decode (Prose, `temp 0.7` · thinking on · `top_k 20`)

| Concurrency | Aggregate | Per Stream | TTFT |
| --- | ---: | ---: | ---: |
| **×1** | **40.7 tok/s** | 40.7 tok/s | 163 ms |
| **×2** | **64.2 tok/s** | 33.6 tok/s | 706 ms |
| **×4** | **83.4 tok/s** | 21.2 tok/s | 697 ms |

### Prefill

| Context | Throughput | TTFT | Tokens |
| --- | ---: | ---: | ---: |
| **4k** | **2,398.5 tok/s** | 2.01 s | 4,126 |
| **8k** | **2,516.3 tok/s** | 3.56 s | 8,224 |
| **16k** | **2,502.3 tok/s** | 6.85 s | 16,417 |
| **32k** | **2,471.9 tok/s** | 13.56 s | 32,803 |
| **64k** | **2,386.4 tok/s** | 27.77 s | 65,569 |
| **128k** | **2,245.9 tok/s** | 58.67 s | 131,107 |
| **256k** | **1,987.0 tok/s** | 132.24 s | 262,181 |

## KV cache

**1,048,576 tokens (1M) of KV in total**, in one paged global `int4` KV pool (1,024 pages of 1,024 tokens) shared by every stream. With the defaults (`PARALLEL=4`, `CONTEXT=524288`):

- Any one stream can use up to **524,288 tokens** (512K), half the pool.
- Four streams share the 1M pool. When all four are busy, each holds about 256K tokens on average; a long stream can use more while the others use less.
- Pages are taken as a stream grows and freed when it ends, so short requests take up only the pages they fill.

Only the 8 full-attention layers keep KV for the whole context in the pool. The 40 sliding-window layers keep only the last 1,024 tokens of each stream. With `DRAFTS=1`, the DSpark drafter has its own FP8 KV pool of the same size (1,048,576 tokens, 1.03 GiB).

The engine log confirms it at start: `paged global int4 KV pool: 1048576 tokens (1024 pages x 1024) shared across 4 slots`. To change it, set `TF_INKLING2_GLOBAL_POOL_TOKENS` (a multiple of 1,024), `CONTEXT` (up to `1048576` for one stream) and `PARALLEL`.

## Configuration

Override via environment variables or `.env` (defaults in [`scripts/config.sh`](scripts/config.sh)):

| Variable | Default | Meaning |
| --- | --- | --- |
| `DERISKED` | `0` | Cyber lane switch. `0`: [`Inkling-2-Small-EXL3-2.55bpw`](https://huggingface.co/Mia-AiLab/Inkling-2-Small-EXL3-2.55bpw); `1`: [`Inkling-2-Small-DERISKED-Cyber-2.55bpw`](https://huggingface.co/Mia-AiLab/Inkling-2-Small-DERISKED-Cyber-2.55bpw) |
| `AUTO_DOWNLOAD` | `1` | Auto-download `HF_REPO` into `MODEL_DIR` if missing or incomplete (`0` disables) |
| `HF_REPO` | Derived from `DERISKED` | Hugging Face repo ID for auto-download |
| `MODEL_DIR` | `$HOME/models/hf/Inkling-2-Small-EXL3-2.55bpw-g28` | Local checkpoint path on `spark1` (`DERISKED=1`: `$HOME/models/hf/Inkling-2-Small-Derisked-EXL3-2.55bpw-s28`) |
| `TP` | `2` | Tensor-parallel ranks: `2` (spark1 + spark2), `3` (spark1..spark3 wired as a triangle, `TP=3 ./start.sh`, patches `0086`–`0087`, experimental: see [Three Sparks](#three-sparks-tp3-triangle-experimental)) or `4` (spark1..spark4, `TP=4 ./start.sh`) |
| `WORKER1`..`WORKER3` | `spark2`, `spark3`, `spark4` | Worker SSH hosts |
| `WORKER_WEIGHTS` | `nfs` | `nfs` (mount from `spark1`) or `check` (local copy on each worker) |
| `CONTEXT` | `524288` | Context window per stream (up to `1048576`) |
| `PARALLEL` | `4` | Concurrent streams sharing the paged global KV pool |
| `KV_DTYPE` | `int4` | KV cache format: `int4`, `fp8`, or `bf16` |
| `TF_INKLING2_GLOBAL_POOL_TOKENS` | `1048576` | Pooled global KV tokens shared across streams (`1024`-token pages) |
| `DRAFTS` / `VISION` | `1` / `1` | Enable DSpark speculative decoding / native vision tower |
| `PORT` / `HOST` | `8888` / `0.0.0.0` | API listen address on `spark1` |

## Three Sparks (TP=3, triangle, experimental)

> Contributed by steppige, **not part of MiaAI-Lab's v1.0 release**: tested on one three-Spark cluster only.

Two extra patches and a few script changes let the recipe run on **three** DGX Sparks whose ConnectX-7 ports are
cabled as a **triangle** (every pair of Sparks on its own direct cable). Same checkpoint, same image recipe, same
settings otherwise; `TP=2` and `TP=4` are unchanged.

**What changes**

- **Patch `0086`** (engine): Inkling 2 is admitted at 2, 3 or 4 ranks. The 8 key heads no longer have to split
  evenly: `Span.part` gives the extra units to the earlier ranks, so three ranks hold key heads **3 / 3 / 2** with their
  whole query groups (query heads 18 / 18 / 12), expert intermediate blocks 6 / 6 / 6 (768 columns each) and vocabulary
  blocks 524 / 524 / 523. Caches, buffers and the paged KV pool are sized from each rank's own share; the pool has the
  same pages on every rank, only the bytes per page differ. The reduces split the 4,608 hidden columns 1,536 a rank, and
  the checkpoint digest the ranks compare covers whole files, so nothing else needed changing. New `shard.zig` test.
- **Patch `0087`** (engine): the DSpark drafter split (`TF_INKLING2_DSPARK_TP2`) is on at three ranks too. Its
  gathers, joins and residual norms already took the rank count; only `native.zig` limited it to two. A draft block
  takes **3.75 ms** split over three ranks, against 8.39 ms with rank 0 drafting alone and 5.22 ms split over two.
- **Scripts**: `TP=3` accepted; RoCE all-gather on (a triangle is a full mesh, unlike a ring of four, so every rank
  reaches every other directly); DSpark on; per rank `NCCL_CROSS_NIC=1`, `NCCL_IB_SUBNET_AWARE_ROUTING=1` (the base
  image's NCCL 2.30.7 pairs devices by subnet instead of by index) and `TF_ROCE_HCA` with one PCIe function a port;
  KV bytes per token rounded up for rank 0's extra key head; weight estimate 68 GiB a rank.

**Cabling and settings**

- Each pair of Sparks on its own direct CX7 cable, each link on its own /24 (both PCIe functions of a port addressed,
  one /24 each), MTU 9000.
- `MASTER_ADDR` must be an address of spark1 that **both** workers reach: on a triangle no CX7 netdev reaches both
  peers, so use spark1's LAN address (only NCCL's rendezvous goes there).
- Point each worker at its address on **its own cable to spark1**, so ssh, the image copy and NFS stay on the cables.
  Leave `NFS_SERVER` unset: each worker then mounts from spark1's address on its own cable. Export the checkpoint
  read-only to both workers' cable addresses.

```bash
# .env on spark1 (example addresses)
TP=3
WORKER1=user@10.0.1.2          # spark2 on its cable to spark1
WORKER2=user@10.0.5.3          # spark3 on its cable to spark1
MASTER_ADDR=192.168.1.10       # spark1's LAN address: NCCL rendezvous only
PARALLEL=8                     # three Sparks leave ~32 GiB free on rank 0
TF_INKLING2_GLOBAL_POOL_TOKENS=2097152
```

Then `./start.sh` as usual (it builds the image with patches `0001`–`0087`, ships it to both workers and mounts NFS).

**Measured** on three DGX Sparks (GB10) in a triangle, default checkpoint, idle server, greedy, thinking off,
600 tokens a request; TP=2 is this recipe unchanged on two of the same Sparks with its defaults (4 streams, 1M pool),
TP=3 runs 8 streams and a 2M pool. Aggregate tok/s for several requests at once.

| Load | TP=2 | TP=3 (`0086` + `0087`) |
| --- | ---: | ---: |
| Italian prose ×1 | 33.0 | **51.0** |
| English prose ×1 | 38.1 | **55.7** |
| Code ×1 | 81.1 | **104.6** |
| Italian prose ×4 | 75.4 | **106.8** |
| English prose ×4 | 80.8 | **104.0** |
| Code ×4 | 120.3 | **128.9** |
| Prose ×8 | — (4 streams) | **171** |

Rank 0 holds a 69.0 GiB model at TP=3 (98.8 GiB at TP=2), which leaves room for 8 streams, a 2M-token pool and a
16 GiB prompt cache. An agent session (OpenClaw, thinking on, ~68K-token prompts, 99% of each prompt resumed from the
prompt cache) ran at a median 0.7 s to first token and 45 tok/s.

**Known limits**

- The DSpark depth rule still uses TP=2's cost tables (`TF_INKLING2_LONE_COSTS`, `TF_INKLING2_SHARED_COSTS`); TP=3's own
  have not been measured yet (`TF_INKLING2_VERIFY_TRACE=1`).
- Not yet exercised at TP=3: image inputs and prompts past ~90K tokens.
- The relative-position projection is 288 rows wide on ranks 0 and 1 (18 heads × 16); decode and the MXFP8 prompt path
  handle it. If a cuBLASLt prompt GEMM ever refuses it, `TF_INKLING2_PREFILL_MXFP8=0` falls back to BF16.

## Credits

### MiaAI-Lab

All patches (`0001`–`0085`), cluster orchestration scripts (`start.sh`, `stop.sh`, `scripts/`), microbenchmarking/verification harnesses (`tools/`), and the EXL3 2.55 bpw quantizations ([`Inkling-2-Small-EXL3-2.55bpw`](https://huggingface.co/Mia-AiLab/Inkling-2-Small-EXL3-2.55bpw) and [`Inkling-2-Small-DERISKED-Cyber-2.55bpw`](https://huggingface.co/Mia-AiLab/Inkling-2-Small-DERISKED-Cyber-2.55bpw)) were originally developed by **[MiaAI-Lab](https://github.com/MiaAI-Lab)**:

- **Patches `0001`–`0007`**: TP=2 / TP=4 Inkling 2 Small support, ModelOpt NVFP4/MXFP8 loading, FP8 KV cache, exact prefill, multi-rank comms, bandwidth-optimized kernels, and DSpark speculative decoding.
- **Patches `0008`, `0010`–`0050`**: EXL3 `mcg`-codebook routed experts alongside BF16 dense weights, decode/prefill kernel fusions, RoCE v2 all-gather integration, 4,096-row 128-member prompt tiling, PDL & L2 staging, TP=2 DSpark drafter, Q8/EXL3 decode optimizations, and fixed-shape kernels.
- **Patches `0009` & `0065`**: Hadamard-rotated `int4` KV cache and pooled/paged global `int4` KV cache (adapted from [gr8](https://github.com/kindlingai/gr8), credited below).
- **Patches `0051`–`0064`, `0066`–`0081`**: Blackwell (`sm_121`) Tensor Core acceleration — Q8 TC decode (`m16n8k16`), RoCE BF16 all-reduce, FlashAttention-2 sliding prompt attention, dense & EXL3 MXFP8 prefill (`m16n8k32`), DSpark Q4 TC & INT4-g128 vocab pick, FP8 E4M3 paged DSpark KV, FP8 E4M3 global `int4` prompt attention with chunk pre-expansion, CUDA graph capture for DSpark `walkBatch` & `encodeBatch`, TP-sharded sampled winner reduction, seed-coupled keyed Gumbel-max sampling, EXL3 K-loop interleaving, and direct BF16 `down_fuse` into RoCE.
- **Patches `0082`–`0085`**: Server reliability, prompt caching, and tool-calling ergonomics — grammar cleanup on failed stream open, `TF_EXTRA_EOS` custom stop tokens, rejected tool-call diagnostics, message-boundary prompt caching & shared-prefix forking (`snap_cut_invariant` + `snap_fork`), and stray tool-call rescue (patches `0082`, `0083`, `0085` ported from our [GLM-5.3-DERISKED-Cyber-DGX-Sparks-TensorFold](https://github.com/MiaAI-Lab/GLM-5.3-DERISKED-Cyber-DGX-Sparks-TensorFold) and [Inkling-2-Mini-DGX-Spark-TensorFold](https://github.com/MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold) recipes).
- **Benchmarking**: Throughput and latency measurements were collected with **[sparkDash](https://github.com/MiaAI-Lab/sparkDash/)**.

### TP=3 contribution

- **Patches `0086`–`0087`** and the `TP=3` changes to `scripts/config.sh`, `scripts/tp4.sh` and `start.sh` (three Sparks
  wired as a triangle): steppige, with Claude Code, on top of MiaAI-Lab's recipe and patches. The triangle's NCCL
  settings follow MiaAI-Lab's GLM-5.3-Flash TP=3 recipe.

### Upstream Projects & Acknowledgements

This recipe stands on the shoulders of many outstanding open-source projects and contributors:

- **[TensorFold](https://github.com/ajensenwaud/TensorFold)** ([ajensenwaud](https://github.com/ajensenwaud) & contributors) — the native Zig + CUDA inference engine (`tensorfold-native`, PR #4841 `ink-small-tp2`, base commit `29b5f9385c29`), RoCE v2 transport, prompt-cache framework, and OpenAI/Anthropic-compatible HTTP server.
- **[gr8](https://github.com/kindlingai/gr8)** (MIT License, Copyright (c) 2026 gr8 engine contributors) — Hadamard-rotated `int4` KV cache by **Matt Mastracci** ([gr8 #42](https://github.com/kindlingai/gr8/pull/42)) and pooled/paged global `int4` KV cache by **Chuck / adapt-ai-systems** ([gr8 #682](https://github.com/kindlingai/gr8/pull/682)), adapted in patches `0009` and `0065`.
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** ([turboderp](https://github.com/turboderp) & contributors) — the EXL3 quantization format and `mcg` codebook design used by the 2.55 bpw routed-expert checkpoints.
- **[XGrammar](https://github.com/mlc-ai/xgrammar)** (`v0.2.8`, Apache-2.0, [MLC AI](https://github.com/mlc-ai)) & **[DLPack](https://github.com/dmlc/dlpack)** (Apache-2.0) — constrained structured-output and grammar-guided decoding (`libtfgrammar.so`).
- **[Zig](https://ziglang.org/)** (`0.17.0`, Zig Software Foundation & contributors) — compiler and build system for `tensorfold-native`, embedded CUDA fatbins, and `libtfgrammar.so`.
- **[FlashAttention-2](https://github.com/Dao-AILab/flash-attention)** (Tri Dao & contributors) — tiled online-softmax attention algorithm underlying the sliding and global prompt attention kernels.
- **NVIDIA** — DGX Spark (GB10 `sm_121`), CUDA Toolkit / Blackwell Tensor Cores, NCCL, ConnectX-7 RoCE v2, [NVIDIA ModelOpt](https://github.com/NVIDIA/TensorRT-Model-Optimizer) (NVFP4/MXFP8 support), and the NGC PyTorch base container (`nvcr.io/nvidia/pytorch:26.07-py3`).
- **[libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo)** (`3.1.4.1`) & **[libwebp](https://chromium.googlesource.com/webm/libwebp)** (`1.6.0`, BSD-3-Clause) — native JPEG/WebP decoding for multimodal vision inputs.
- **Models** — [Inkling-2-Small](https://huggingface.co/thinkingmachines/Inkling-2-Small) by **Thinking Machines Lab** (Apache 2.0), the base model; [Inkling-2-Small-Derisked](https://huggingface.co/Blackfrost-Research/Inkling-2-Small-Derisked) by **[Blackfrost-Research](https://huggingface.co/Blackfrost-Research)**, the source of the Cyber lane quant.
- **[Hugging Face](https://huggingface.co/)** — model hosting and `huggingface_hub` / `hf` CLI for automatic checkpoint downloads.

## License

This repository (scripts, patches `0001`–`0085`, tools, and documentation) is licensed under the **[Apache License 2.0](LICENSE)**. Patches `0086`–`0087` and the TP=3 changes to the scripts are contributions under the same license.

Third-party components built into the container image or adapted in patches (including TensorFold, gr8, XGrammar, DLPack, Zig, libjpeg-turbo, libwebp, and NVIDIA NGC/CUDA components) remain subject to their respective licenses, copies of which are preserved under `/opt/tensorfold/share/doc/tensorfold/` inside the built image. Model weights are governed by their respective Hugging Face model card licenses.
