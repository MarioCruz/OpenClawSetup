# LM Studio on Mac mini – Install & Run Local LLMs

This guide explains how to install LM Studio on a Mac mini (Apple Silicon), download a local LLM, and enable the built‑in OpenAI‑compatible API server for downstream tools such as OpenClaw.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Download & Install LM Studio](#download--install-lm-studio)
3. [First‑Run Configuration](#first-run-configuration)
4. [Choose the Right Model for Your Mac mini](#choose-the-right-model-for-your-mac-mini)
5. [Download & Load a Model](#download--load-a-model)
6. [Enable the OpenAI‑compatible API Server](#enable-the-openai-compatible-api-server)
7. [Verify the Setup (curl test)](#verify-the-setup-curl-test)
8. [Using Your Model from Other Apps (e.g., OpenClaw)](#using-your-model-from-other-apps)
9. [MiniMax‑M2 (Advanced – 256 GB+ RAM Only)](#minimax-m2-advanced--256-gb-ram-only)
10. [Troubleshooting & Common Issues](#troubleshooting--common-issues)
11. [Uninstall / Clean‑up](#uninstall--clean-up)

---

## 1. Prerequisites

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Mac chip | Apple Silicon (M1/M2/M3/M4) | M4 Pro for best performance |
| macOS version | 14.0 (Sonoma) | Latest stable release |
| RAM | 8 GB (small models only) | 16 GB+ (comfortably runs 7B–14B models) |
| Disk space | 2 GB for LM Studio + model files | 20 GB+ if you plan to keep several models |
| Internet | Required for first download | — |

> **Important**: Intel-based Macs are **not supported** by LM Studio. Apple Silicon is required. LM Studio uses the MLX framework which runs natively on Apple's GPU (Metal) — no separate GPU needed.

---

## 2. Download & Install LM Studio

1. Go to the official download page: **<https://lmstudio.ai/download>**
2. macOS will be auto-detected. Click the download button for your Apple Silicon Mac.
3. Open the downloaded DMG file.
4. Drag the `LM Studio` icon into the Applications folder.
5. Eject the DMG (right‑click → Eject).
6. Launch LM Studio from Applications.

   - If macOS shows "app is from an unidentified developer", go to **System Settings → Privacy & Security** and click **Open Anyway**.

> Current version at time of writing: **0.4.2**

---

## 3. First‑Run Configuration

When LM Studio starts for the first time:

1. Follow or skip the Welcome walkthrough.
2. LM Studio stores models in `~/.lmstudio/` by default — make sure that drive has enough free space.
3. LM Studio automatically uses your Apple Silicon GPU via Metal/MLX. No configuration needed.

---

## 4. Choose the Right Model for Your Mac mini

**Rule of thumb**: The model file should be no more than 60–70% of your total unified memory, leaving room for macOS, the KV cache (context window), and framework overhead.

### Recommended models by RAM

| Mac mini RAM | Best fit | Model | Quantisation | File size |
|-------------|----------|-------|-------------|-----------|
| **16 GB** | General use | Qwen 3 8B | MLX 4-bit | ~5 GB |
| **16 GB** | Chat | Llama 3.2 8B | MLX 4-bit | ~5 GB |
| **24 GB** | General use | Qwen 3 14B | MLX 4-bit | ~9 GB |
| **24 GB** | Reasoning | DeepSeek-R1-Distill-14B | MLX 4-bit | ~9 GB |
| **32 GB** | General use | Qwen 3 14B | MLX 8-bit | ~16 GB |
| **32 GB** | Coding | DeepSeek-Coder-V2-16B | MLX 4-bit | ~10 GB |
| **64 GB** (M4 Pro) | Power use | Qwen 3 32B | MLX 4-bit | ~20 GB |
| **256 GB+** | Advanced | MiniMax-M2 (230B MoE) | MLX 4-bit | ~129 GB |

> **MiniMax-M2 Warning**: MiniMax-M2 is a 230B-parameter MoE model. The 4-bit MLX version is ~129 GB and requires **~256 GB of unified memory**. This only fits on a Mac Studio Ultra or Mac Pro — **not a standard Mac mini** (max 64 GB). See [section 9](#minimax-m2-advanced--256-gb-ram-only) if you have the hardware.

---

## 5. Download & Load a Model

1. In the LM Studio sidebar, open the **Discover** (search) tab.
2. Search for your chosen model (e.g., `Qwen 3 8B`).
3. You'll see multiple quantisation options (MLX 4-bit, 6-bit, 8-bit). Pick one that fits your RAM (see table above).
4. Click **Download**. LM Studio downloads the model files from Hugging Face.
5. Once downloaded, go to the **Chat** tab and select your model from the model dropdown at the top.
6. The model loads into memory and is ready for inference.

> **Tip**: On Apple Silicon, always prefer **MLX** quantised models — they're optimised for Metal and run significantly faster than GGUF models on Mac.

---

## 6. Enable the OpenAI‑compatible API Server

Many downstream tools (OpenClaw, LangChain, VS Code extensions) expect an OpenAI‑style endpoint. LM Studio provides one built-in.

1. Open the **Developer** tab in the left sidebar.
2. Click the **Start server** toggle.
3. Default port is `1234`. Change it if the port is already in use.
4. The server starts and listens on `http://127.0.0.1:1234/v1`.

Optional settings:
- **API Key**: Optional — enter any placeholder (e.g., `lm-studio`) if your client requires one.
- **JIT Model Loading**: Enable to automatically load models on demand when API calls arrive.
- **Auto-start**: Enable to start the server automatically when LM Studio launches.

You can also start the server from Terminal using the LM Studio CLI:

```bash
lms server start
```

---

## 7. Verify the Setup (curl test)

Open Terminal and run (replace the model name with your loaded model):

```bash
curl http://127.0.0.1:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
        "model": "qwen3-8b",
        "messages": [{"role": "user", "content": "Hello!"}]
      }'
```

You should get a JSON response with the model's reply in `choices[0].message.content`. If you see a connection error, make sure the server is running (step 6).

> **Tip**: To see available models, run: `curl http://127.0.0.1:1234/v1/models`

---

## 8. Using Your Model from Other Apps

### OpenClaw

Point OpenClaw at the LM Studio endpoint in `~/.openclaw/openclaw.json`:

```json
{
  "providers": {
    "lmstudio": {
      "type": "openai-compatible",
      "baseUrl": "http://127.0.0.1:1234/v1",
      "apiKey": "lm-studio",
      "models": ["qwen3-8b"]
    }
  }
}
```

Then set it as the default:

```bash
cd /opt/openclaw
node dist/index.js config set defaultProvider lmstudio
node dist/index.js config set defaultModel qwen3-8b
```

> Replace `qwen3-8b` with whatever model you actually loaded in LM Studio. The model name must match exactly — run `curl http://127.0.0.1:1234/v1/models` to see the exact name.

### Other tools (LangChain, Open WebUI, etc.)

Any tool that supports an OpenAI-compatible API can connect using:
- **Base URL**: `http://127.0.0.1:1234/v1`
- **API Key**: `lm-studio` (or any string — LM Studio doesn't enforce auth by default)
- **Model name**: Must match the loaded model exactly

LM Studio also supports **Anthropic-compatible endpoints** at `/v1/messages` for tools that use the Claude API format.

---

## 9. MiniMax‑M2 (Advanced – 256 GB+ RAM Only)

MiniMax-M2 is a 230B-parameter Mixture of Experts model (10B active parameters) built for coding and agentic workflows. It's one of the most capable open models, but it has extreme hardware requirements.

### Requirements

| Resource | Minimum |
|----------|---------|
| Unified memory | 256 GB |
| Disk space | ~129 GB (MLX 4-bit) |
| Hardware | Mac Studio M2/M3/M4 Ultra (192 GB+) or Mac Pro |

> This model **will not run on any Mac mini** — the M4 Pro maxes out at 64 GB unified memory.

### If you have the hardware

1. In LM Studio, search for `MiniMax-M2`.
2. Download the **MLX 4-bit** version (~129 GB).
3. Load and use it like any other model.
4. For OpenClaw, use `minimax-m2` as the model name in your config.

Available MLX quantisations:
- **4-bit** (~129 GB) — best balance of quality and memory
- **6-bit** (~190 GB) — higher quality, needs more RAM
- **8-bit** (~250 GB) — near full precision, needs 512 GB+

---

## 10. Troubleshooting & Common Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| "Connection refused" on curl test | Server not started | Developer tab → Start server toggle |
| Model loads but inference is very slow | Model too large for RAM, swapping to disk | Use a smaller model or lower quantisation |
| "Out of memory" when loading model | Model exceeds available unified memory | Use a smaller quantisation or a smaller model (see RAM table in step 4) |
| Port 1234 already in use | Another service on that port | Change the port in the Developer tab |
| macOS "app is damaged" warning | Gatekeeper blocking the app | Run `xattr -cr /Applications/LM\ Studio.app` then reopen |
| Model not found in search | Name mismatch | Try lowercase, or browse the Discover tab manually |
| OpenClaw can't reach LM Studio | Wrong baseUrl or model name | Verify `http://127.0.0.1:1234/v1` and run `curl .../v1/models` to check the exact model name |
| `lms` CLI not found | CLI not installed | Open LM Studio → Settings → enable "Add `lms` to PATH" |

---

## 11. Uninstall / Clean‑up

To completely remove LM Studio and downloaded models:

```bash
# Remove the app
rm -rf /Applications/LM\ Studio.app

# Remove downloaded models and cache
rm -rf ~/.lmstudio

# Remove app preferences
rm -rf ~/Library/Application\ Support/lmstudio
rm -rf ~/Library/Caches/lmstudio
rm -rf ~/Library/Preferences/ai.lmstudio*
```
