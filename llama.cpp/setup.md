# Local LLM Setup (XPS 8900 / Linux Mint 27)

## Hardware Baseline
- **CPU:** Intel Core i7-6700 (4 cores / 8 threads, AVX2, no AVX-512)
- **GPU:** Intel HD Graphics 530 (shared system memory; keep LLM inference CPU-first)
- **RAM:** 24 GiB total (~19 GiB practical headroom above Cinnamon/X11)
- **OS:** Linux Mint 27 (Cinnamon, X11)

## 1. llama.cpp Build
Dependencies:
```bash
sudo apt update
sudo apt install -y build-essential cmake git libssl-dev
```

Configure and build (verify flags against your checkout's `--help` output):
```bash
git clone https://github.com/ggml-org/llama.cpp ~/bin/llama.cpp
cd ~/bin/llama.cpp
cmake -B build -DCMAKE_BUILD_TYPE=Release -DGGML_NATIVE=OFF -DGGML_AVX512=OFF -DGGML_CCACHE=OFF
cmake --build build --config Release -j "$(nproc)"
```

Notes:
- Optional dynamic backends: `-DGGML_BACKEND_DL=ON` if you want to experiment with non-LLM/media backends without rebuilding the CPU path.
- Keep `llama-server` **unmanaged by systemd** if `llama-swap` owns start/stop/TTL.

## 2. Model Tiers (Single Shared GGUF Tree)
Store weights in one directory (e.g., `~/models`) and avoid keeping two large models resident at once:
- **Primary daily driver:** 12B–14B `Q4_K_M` (~7–9 GB weights), capped context (`4096`–`8192`)
- **Triage / rehydration:** 3B–8B tight quant (~2–5 GB)
- **Avoid on 24 GiB:** 27B+ dense for routine coding/agent loops

## 3. llama-swap Routing & Lifecycle
Install the Linux `amd64` binary into `~/bin/llama-swap/`, then create `~/bin/llama-swap/config.yaml`:

```yaml
healthCheckTimeout: 300

models:
  coder-14b:
    ttl: 900
    cmd: |
      /home/matthew/bin/llama.cpp/build/bin/llama-server
      --host 127.0.0.1
      --port ${PORT}
      -m /home/matthew/models/qwen2.5-14b-instruct-q4_k_m.gguf
      -c 8192
      -t 4
      --no-mmap
      --flash-attn off

  triage-small:
    ttl: 300
    cmd: |
      /home/matthew/bin/llama.cpp/build/bin/llama-server
      --host 127.0.0.1
      --port ${PORT}
      -m /home/matthew/models/qwen3-4b-or-similar.gguf
      -c 4096
      -t 4

  nanbeige-3b:
    ttl: 300
    cmd: |
      /home/matthew/bin/llama.cpp/build/bin/llama-server
      --host 127.0.0.1
      --port ${PORT}
      --model /home/matthew/models/Nanbeige4.3-3B-Q4_K_M.gguf
      --load-mode mmap+mlock
      --ctx-size 4096
      --threads 3
      --threads-batch 4
      --batch-size 512
      --ubatch-size 256
      --flash-attn auto
      --cache-type-k q8_0
      --cache-type-v q8_0
      --gpu-layers 0
      --parallel 1
      --log-verbosity 2
```

Run as a systemd user unit (`~/.config/systemd/user/llama-swap.service`):

```ini
[Unit]
Description=llama-swap proxy
After=network.target

[Service]
Type=simple
WorkingDirectory=/home/matthew/bin/llama-swap
ExecStart=/home/matthew/bin/llama-swap/llama-swap -listen 127.0.0.1:8080 -config /home/matthew/bin/llama-swap/config.yaml -watch-config
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

Enable and verify:
```bash
systemctl --user daemon-reload && systemctl --user enable --now llama-swap
curl http://127.0.0.1:8080/v1/models
```

## 4. Agent & Gate Integration
- Point OpenCode / `kcp-gate` at `http://127.0.0.1:8080/v1` (model IDs map to `config.yaml` entries).
- Enforce external gates before accepting edits: `go test ./...` / `g++` exit codes, diff allowlists, and hard timeouts.
- Keep KoboldCpp separate (cleaned `.kcpps` paths) for character cards or media/TTS experiments so it doesn't compete with active coding runs.

## 5. Media & External State
- **TTS / Audio / Images:** Run bounded jobs with explicit artifact checks (size, headers, duration) before committing to Git/Gitea.
- **Memory & Tracking:** SQLite (`kcp-gate`) + Markdown briefs + Gitea issues; avoid replaying failed multi-thousand-token transcripts.

## 6. Monitoring & Tuning
- Watch `vmstat 1` (`si`/`so` near zero) and `htop` during real runs.
- If thrashing: lower `-c` (`4096`), trim threads (`-t 4` or `3`), shorten `ttl`, or drop to a smaller quant.

## 7. Clean Start & Config Verification (`llama-swap`)

Run this after editing `config.yaml` to catch YAML indentation issues, clear any lingering `llama-server` processes, and confirm the new flags actually took effect:

```bash
# 1. Validate YAML syntax (catches tabs/indentation issues before restarting)
python3 -c 'import yaml, sys; yaml.safe_load(open(sys.argv[1])); print("YAML OK")' \
  /home/matthew/bin/llama-swap/config.yaml

# 2. Restart llama-swap cleanly
systemctl --user restart llama-swap
systemctl --user status llama-swap --no-pager

# 3. Confirm no stale llama-server child processes are still holding RAM
pgrep -af llama-server || echo "No stray llama-server processes"

# 4. Verify the model catalog is up
curl -s [http://127.0.0.1:8080/v1/models](http://127.0.0.1:8080/v1/models) | jq -r '.data[].id'

# 5. Check recent logs for errors or mmproj load status (after triggering a vision model)
journalctl --user -u llama-swap -n 50 --no-pager | grep -iE 'error|warn|mmproj|clip|mtmd'
