This is a **critical hardware reality check** before we proceed.

###  The "27B" Problem
You mentioned leveraging **Qwen3.8 27B**.
*   **Hardware:** Intel i7-6700 (Skylake, 4 cores/8 threads, **no AVX-512**, limited L3 cache).
*   **RAM:** 24 GB Total.
*   **Model Size:** A 27B parameter model at **Q4_K_M** (standard quantization) requires **~16–18 GB of RAM** just for the weights.
*   **Context:** Adding a 4k–8k context window (KV cache) adds another **2–4 GB**.
*   **OS/Overhead:** Linux Mint + Cinnamon + your other apps use **~4–6 GB**.

**Result:** You have **zero headroom**. The OS will start swapping to disk (or fail to allocate), causing the machine to become **unusable** (freezing, high latency) exactly as you wanted to avoid.

### The Solution: "The 14B Sweet Spot"
To meet your requirement of **"Tasks MUST run to completion without making the machine unusable,"** you **cannot** run a 27B model comfortably on this hardware.

**Recommendation:** Use **Qwen2.5-14B-Instruct** (or Qwen3-14B if available/stable).
*   **Size:** ~9–10 GB (Q4_K_M).
*   **Context:** 8k–16k fits comfortably.
*   **Performance:** On an i7-6700, expect **~5–8 tokens/sec**. This is slow but usable for agentic coding (where you wait for the result) and chat.
*   **Stability:** Leaves **~8–10 GB** for the OS, browser, and other tasks.

> **If you absolutely must use 27B:** You must accept **2–3 tokens/sec**, frequent swapping, and a high risk of the system freezing. I strongly advise against this for a "daily driver" agentic pipeline.

---

## Step-by-Step Setup Instructions (CPU-Only, Stable, Agentic)

This setup uses **llama.cpp** (best CPU support) as the backend, **OpenCode** (or similar) as the agent, and **Podman** for isolation.

### Step 1: Install & Optimize llama.cpp (CPU-First)

1.  **Install Dependencies:**
    ```bash
    sudo apt update
    sudo apt install -y build-essential cmake git
    ```

2.  **Clone & Build llama.cpp (Optimized for Skylake):**
    ```bash
    git clone https://github.com/ggml-org/llama.cpp
    cd llama.cpp
    cmake -B build -DGGML_NATIVE=OFF -DGGML_AVX2=ON -DGGML_AVX512=OFF
    cmake --build build --config Release -j 4
    ```
    *   *Why `GGML_NATIVE=OFF`?* To prevent it from trying to use AVX-512 (which your CPU lacks) or other unsupported instructions.
    *   *Why `AVX2=ON`?* Your i7-6700 supports AVX2, which is critical for speed.

3.  **Download the Model (Qwen2.5-14B-Instruct Q4_K_M):**
    ```bash
    mkdir -p models
    # Use HuggingFace CLI or wget
    wget -O models/qwen2.5-14b-instruct-q4_k_m.gguf \
      https://huggingface.co/Qwen/Qwen2.5-14B-Instruct-GGUF/resolve/main/qwen2.5-14b-instruct-q4_k_m.gguf
    ```

### Step 2: Create a Persistent LLM Service (Systemd)

This ensures the model is **always loaded** in RAM, avoiding the 30-second load time per prompt.

1.  **Create the Service File:**
    ```bash
    sudo nano /etc/systemd/system/llama-server.service
    ```

2.  **Paste the Following:**
    ```ini
    [Unit]
    Description=llama.cpp Server (Qwen 14B)
    After=network.target

    [Service]
    Type=simple
    User=your_username
    WorkingDirectory=/home/your_username/llama.cpp
    ExecStart=/home/your_username/llama.cpp/build/bin/llama-server \
      -m /home/your_username/models/qwen2.5-14b-instruct-q4_k_m.gguf \
      -c 8192 \
      -t 4 \
      --port 8080 \
      --host 127.0.0.1 \
      --no-mmap \
      --ctx-size 8192 \
      --flash-attn off
    Restart=on-failure
    RestartSec=5
    # Resource Limits (Optional but recommended)
    MemoryMax=12G
    CPUQuota=400%

    [Install]
    WantedBy=multi-user.target
    ```
    *   **`-t 4`**: Uses 4 threads (one per physical core). Using 8 threads (hyperthreading) often *slows down* LLM inference on Skylake due to cache contention.
    *   **`--no-mmap`**: Keeps weights in RAM, preventing disk swapping.
    *   **`MemoryMax=12G`**: Hard cap to prevent OOM kills.

3.  **Enable & Start:**
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable llama-server
    sudo systemctl start llama-server
    ```

4.  **Verify:**
    ```bash
    curl http://127.0.0.1:8080/v1/completions -d '{"prompt":"Hello","max_tokens":5}'
    ```

### Step 3: Set Up the Agent (OpenCode or BigMoeOnEdge)

Since you have **OpenCode** and **BigMoeOnEdge** available, I recommend **OpenCode** for its CLI-first, agentic nature.

1.  **Install OpenCode (if not already installed):**
    ```bash
    # Assuming it's a Go binary or npm package
    # Example for Go:
    go install github.com/your-org/opencode@latest
    ```

2.  **Configure OpenCode to Use Local LLM:**
    Create `~/.opencode/config.yaml`:
    ```yaml
    provider:
      name: local-llama
      base_url: http://127.0.0.1:8080/v1
      api_key: not-needed
      model: qwen2.5-14b-instruct
    ```

3.  **Test the Agent:**
    ```bash
    opencode chat "Write a Go function to calculate Fibonacci numbers"
    ```
    *   *Note:* This will be slow (~5-8 tokens/sec). Wait for the full response.

### Step 4: Isolated Generation Workers (Podman)

For **TTS, Image, Music**, use isolated containers.

1.  **Create a Worker Image (Example: TTS):**
    ```dockerfile
    # Dockerfile.tts
    FROM golang:1.22
    RUN apt-get update && apt-get install -y espeak-ng
    COPY ./tts_worker /tts_worker
    CMD ["/tts_worker"]
    ```

2.  **Run a Bounded TTS Task:**
    ```bash
    podman run --rm \
      --memory=1g \
      --cpus=2 \
      --shm-size=512m \
      my-tts-worker \
      --text "Hello world" \
      --output /tmp/hello.wav
    ```
    *   **`--memory=1g`**: Hard cap. If TTS needs more, it fails gracefully.
    *   **`--cpus=2`**: Limits CPU usage, leaving 6 cores for the OS/LLM.

### Step 5: State & Tracking (SQLite + Gitea)

1.  **SQLite Schema (as previously defined):**
    Use a simple Go service to write task status to `pipeline.db`.

2.  **Gitea Integration:**
    *   Initialize a Gitea instance (or use a remote one).
    *   Create a repo `pipeline-artifacts`.
    *   After each task, commit artifacts:
        ```bash
        git add /tmp/hello.wav
        git commit -m "TTS: Hello world"
        git push
        ```

### Step 6: Monitoring & Usability

1.  **Check Resource Usage:**
    ```bash
    htop
    ```
    *   Ensure `llama-server` is using ~10-12 GB RAM.
    *   Ensure your browser/apps have ~8-10 GB free.

2.  **If the System Feels Slow:**
    *   Reduce context size (`-c 4096`).
    *   Reduce threads (`-t 3`).
    *   Use a smaller model (Qwen2.5-7B).

---

## Summary of Changes from Previous Recommendation

| Aspect | Previous (Flawed) | Corrected (This Plan) |
| :--- | :--- | :--- |
| **Model** | 27B (Too big) | **14B** (Fits in RAM) |
| **LLM Server** | Container per prompt | **Persistent Systemd Service** |
| **CPU Threads** | 8 (Hyperthreading) | **4** (Physical cores only) |
| **Memory** | Unbounded | **Hard Cap (12G)** |
| **GPU** | Optional Vulkan | **Disabled** (CPU-only) |
| **Agent** | Generic | **OpenCode** (CLI-first) |

This setup will be **slow** (5-8 tokens/sec) but **stable**, **reliable**, and **usable** for your agentic development pipeline.
