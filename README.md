# Muse Glimmer 1.5 30B on 1× RTX 3090

**120.3 tok/s end to end** across eight browser coding tasks on December 23, 2026. Meta’s official INT4 Q4_K model generated 154,417 completion tokens in 1283.9 seconds. One server handled eight prompts in order. The clock sums the reported request times, including prompt processing and thinking. The solar-system stream was interrupted once. The replacement used the same settings. Only completed requests are counted.

[Results](results/2026-12-23.json) · [Prompts](bench/prompts.json) · [DFlash-2 measurements](results/probes.json) · [2×3090 recipe](https://github.com/saitakarcesme/Muse-Glimmer-1.5-30B-2x3090)

## Eight timed requests

| Task | Port | Output tokens | Seconds | First token (s) | Prompt tok/s | Decode tok/s | End-to-end tok/s |
|---|---:|---:|---:|---:|---:|---:|---:|
| pelican | 18172 | 25,352 | 237.7 | 0.35 | 1192 | 106.8 | 106.7 |
| hexagon | 18172 | 16,246 | 144.5 | 0.76 | 1278 | 113.0 | 112.5 |
| solar | 18172 | 20,793 | 180.3 | 0.39 | 1230 | 115.6 | 115.3 |
| island | 18172 | 17,509 | 146.5 | 0.46 | 1238 | 119.8 | 119.5 |
| snake | 18172 | 24,383 | 177.7 | 0.45 | 1194 | 137.6 | 137.2 |
| landing | 18172 | 16,508 | 109.5 | 0.49 | 1237 | 151.4 | 150.8 |
| pendulum | 18172 | 18,715 | 157.5 | 0.46 | 1209 | 119.1 | 118.8 |
| galaxy | 18172 | 14,911 | 130.2 | 0.44 | 1227 | 114.9 | 114.5 |

- Port 18172 averaged 120.3 tok/s over its own active requests, with 1,225 tok/s prompt processing and 120.6 tok/s decoding.

Model loading is excluded. End-to-end speed includes reasoning. Prompt and decode rates divide the total tokens for that stage by its total server time. First token includes reasoning. The JSON also records when visible answer text began. These are short prompts, with a 32,768-token output limit. The benchmark does not establish full-window performance.

## Hardware and memory

Linux, Intel Core i5-14400F, 32 GB RAM, NVIDIA driver 620.85.02, CUDA 13, llama.cpp at [0bc838c](https://github.com/ggml-org/llama.cpp/commit/0bc838c75ca2daedab8791077f954a0b8eff0c15). Each server used one slot, GPU layers, Flash Attention and FP16 keys and values.

| Port | RTX 3090 power limit | Context | Process VRAM after warmup |
|---|---|---:|---:|
| 18172 | 420 W | 262,144 | 21,036 MiB |


Memory is a snapshot from nvidia-smi, excluding other processes. The text benchmark skips the vision projector. Reduce context to 65,536 if the desktop needs more room.

## DFlash-2

Three separate probes generated 512 tokens each on the first three prompts. The table shows pooled decode tok/s for each GPU with the same window and sampling. These probes exclude the full HTML responses.

| GPU | Off | On, 15 draft tokens | Ratio |
|---|---:|---:|---:|
| GPU1 | 47.9 | 79.7 | 1.66× |

## Reproduce

From the repository root, use Bash, Python 3.10+, Git, CMake, curl, a CUDA toolkit with nvcc and a compatible C++ compiler. The [official weights](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) are pinned by revision and SHA-256. The download uses about 17.57 GB for the text model and drafter.

```bash
git clone https://github.com/ggml-org/llama.cpp.git
git -C llama.cpp checkout 0bc838c75ca2daedab8791077f954a0b8eff0c15
cmake -S llama.cpp -B llama.cpp/build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=86 -DCMAKE_BUILD_TYPE=Release
cmake --build llama.cpp/build --target llama-server -j 4
./download.sh
GPU=0 CTX=262144 ./serve.sh
```

Set MODEL_DIR for a different weights directory or LLAMA_SERVER for a prebuilt binary. GPU numbers follow PCI bus order. The server binds to loopback. Keep the first terminal open and use another terminal in the same folder.

```bash
for port in 18172; do
  until curl -fsS "http://127.0.0.1:$port/health"; do sleep 2; done
  python3 bench/probe.py "$port"
done
python3 bench/bench.py local-run 18172
```

Use a new output directory for each run. Stop the servers with Ctrl+C. To repeat the short probes without speculation, restart with `DFLASH=0 GPU=0 CTX=262144 ./serve.sh` and repeat the loop. The defaults use draft-dflash2 and DRAFT_MAX=15. Sampling uses high reasoning, temperature 1, top-p 0.95, top-k 64, min-p 0 and seed 42. A fixed seed does not guarantee identical output across cards or builds.

Inspect generated HTML before opening it in an isolated browser. The runner saves files locally and never executes model output.
