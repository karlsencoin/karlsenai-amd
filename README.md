# KarlsenAI AMD Worker

**Earn $KLS by serving LLM, vision, and image generation tasks on your AMD GPU.**

Current version: **v2.7.1**
Platform: Windows 10/11 (64-bit) — Linux/HiveOS coming soon
Backend: llama-server (HIP/ROCm) + sd-cli (Stable Diffusion)

[Latest release ⬇](https://github.com/karlsencoin/karlsenai-amd/releases/latest)

---

## How it works

1. You run `AMD-Worker.exe` on a machine with one or more AMD GPUs
2. The worker connects to the KarlsenAI orchestrator (`ai.karlsencoin.org`)
3. The orchestrator routes user prompts to your worker
4. Your GPU serves the inference; you earn **100% of the prompt reward**
   (no platform commission), paid directly to your $KLS wallet

Workers can serve six different **roles** — pick one per GPU based on
your hardware and what kind of inference you want to provide.

---

## Requirements

| Component | Minimum |
|-----------|---------|
| **GPU** | AMD RX 6700 XT or higher (RDNA2/RDNA3, 12 GB+ VRAM) |
| **RAM** | 16 GB system RAM |
| **Disk** | 10–30 GB depending on roles served |
| **Driver** | AMD Adrenalin (latest recommended) |
| **Internet** | Stable connection for catalog fetch + model downloads |
| **OS** | Windows 10/11 64-bit |
| **Wallet** | Karlsen ($KLS) address — optional (treasury wallet used as default) |

> **No ROCm SDK installation needed.** All HIP runtime DLLs are bundled.

### Supported GPUs

| GFX Target | Generation | Cards |
|------------|------------|-------|
| `gfx1030` | RDNA2 (Navi 21) | RX 6800, 6800 XT, 6900 XT, 6950 XT |
| `gfx1031` | RDNA2 (Navi 22) | RX 6700 XT, 6750 XT |
| `gfx1100` | RDNA3 (Navi 31) | RX 7900 XTX, 7900 XT, 7900 GRE |
| `gfx1101` | RDNA3 (Navi 32) | RX 7800 XT, 7700 XT |

Cards below 12 GB VRAM (RX 6600 XT and lower) are **not supported** — the
minimum-VRAM models in the catalog need at least 12 GB free.

---

## Quick Start

### 1. Install AMD Adrenalin driver

[Download Adrenalin](https://www.amd.com/en/support) and install the latest
version. Restart your computer afterwards.

### 2. Download the worker

Grab the latest zip from the [releases page](https://github.com/karlsencoin/karlsenai-amd/releases/latest)
and extract it somewhere stable (e.g. `C:\KarlsenAI-AMD\`).

> All `.exe` and `.dll` files must stay together in the same folder.

### 3. (Only if needed) Install VC++ Redistributable

If you see errors about `MSVCP140.dll` or `VCRUNTIME140.dll` missing,
install the [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).
Most Windows 10/11 machines already have this.

### 4. First run

Double-click `AMD-Worker.exe`. You'll be asked:

- **Karlsen wallet address** — your $KLS address for payouts. Press Enter
  to use the treasury wallet as default (you can change this later).
- **Orchestrator host** — press Enter to accept `ai.karlsencoin.org`.
- **Orchestrator port** — press Enter to accept `443`.

These are saved to `worker_config.json` and never asked again.

### 5. Pick a role per GPU

For each detected GPU, you'll see the role picker:

```
   Role for GPU 0:
     1. COMPANION   (warm conversational chat -- LLM)
     2. CHARACTER   (system-prompt-driven personas -- LLM)
     3. FICTION     (long-form creative writing -- LLM)
     4. DOCUMENT    (vision + text, image analysis -- multimodal LLM)
     5. LAB         (pick any local .gguf, off-catalog -- LLM)
     6. IMAGE GEN   (text -> image -- Stable Diffusion)
   Select (1-6) [default=1]:
```

Mixed rigs are fully supported — set GPU 0 to companion, GPU 1 and 2
to image, GPU 3 to character, however you like.

The worker then downloads any missing model files for the selected role
(progress bar with resume on retry), then connects to the orchestrator
and starts serving prompts.

### 6. Subsequent runs

Once roles are pinned, every boot shows the current configuration with a
**5-second window** to make changes:

```
============================================================
  CURRENT CONFIGURATION
============================================================
  0. GPU 0  RX 6800 (16 GB) -> companion (llama-3.1-8b-stheno-v3.4)
  1. GPU 1  RX 6800 (16 GB) -> image     (juggernaut-xl-v9)
  ...

  Press any key within 5 seconds to reconfigure roles...
  (No input = continue with current config)
```

Press any key → reconfigure menu opens. Otherwise the worker boots
silently with your existing config. Headless rigs (HiveOS, systemd,
Docker without `-it`) automatically skip the prompt.

---

## Roles in Detail

### 🤝 COMPANION
Warm conversational chat. Models tuned for long-form dialogue, emotional
awareness, and friendly persona. **Best for:** general chat, advice,
casual back-and-forth.
**Default:** Llama 3.1 8B Stheno v3.4 (7 GB VRAM minimum).

### 🎭 CHARACTER
System-prompt-obedient personas. Models that strictly follow the
system prompt to maintain a consistent character over long conversations
without breaking the role. **Best for:** roleplay, NPCs, chatbots with
a defined personality.
**Default:** Dolphin 3.0 Llama 3.1 8B (7 GB VRAM minimum).

### 📖 FICTION
Long-form creative writing. Models tuned for prose, dialogue-heavy
narrative, atmospheric storytelling, or darker themes — three
specialized variants to pick from.
**Defaults:** Rocinante 12B v1.1 (kinetic, dialogue-driven), Magnum v4
12B (literary, atmospheric), MN-Dark-Planet-TITAN-12B (dark/horror).
**VRAM:** 10 GB minimum.

### 👁️ DOCUMENT — AMD exclusive
Vision + text multimodal: send an image plus a prompt, get an
image-aware response. **Best for:** OCR, chart analysis, image
description, document understanding.
**Default:** Qwen 2.5 VL 7B Instruct (8 GB VRAM minimum, 4.7 GB main +
1.4 GB mmproj).

The NVIDIA worker doesn't currently support vision models (candle 0.8
limitation) — DOCUMENT prompts route only to AMD workers, which means
**less competition and higher utilization**.

### 🧪 LAB
Off-catalog escape hatch. Lets you load any local `.gguf` file the
catalog doesn't know about. Useful for testing experimental models or
running something you fine-tuned yourself. **No automatic catalog
download** — you place the `.gguf` in `models/` and the worker picks it.

### 🎨 IMAGE GEN
Stable Diffusion. Text-to-image generation via `sd-cli.exe`. Supports
multiple SD checkpoints (juggernaut-xl-v9 default, sd3.5-medium and
flux1-schnell for 12 GB+ cards).
**VRAM:** 10 GB minimum, 12 GB+ for flux/sd3.5.

---

## Reward Tiers

Pricing is **VRAM-tier based**, not role-based — the orchestrator
charges users based on the size of the model serving their prompt.

| Tier | Min VRAM | Price per prompt |
|------|----------|-------------------|
| **Small** | 8 GB | $0.005 USDT equivalent in $KLS |
| **Medium** | 12 GB | $0.010 USDT equivalent in $KLS |
| **Large** | 16 GB+ | $0.020 USDT equivalent in $KLS |

Image generation is a flat 100 $KLS / image (~$0.020 USDT).

Workers receive **100% of the prompt reward** — no platform commission.

---

## Multi-GPU Setup

The worker auto-detects all AMD GPUs at boot and lets you assign a
role to each. There's no extra configuration needed — just plug in
the cards and launch.

**Mixed-role example** (4-GPU rig):
- GPU 0: companion (light-VRAM 8B model serving chat)
- GPU 1: image (juggernaut-xl-v9 serving Stable Diffusion)
- GPU 2: image (second SD worker for parallel image jobs)
- GPU 3: character (8B dialogue-tuned model)

This rig serves 4 different task types concurrently, maximizing
prompt throughput across the orchestrator's user base.

**Single-role rig** (also supported, often more efficient):
- All GPUs set to the same role via the reconfigure menu's `a` (all)
  shortcut. The orchestrator naturally load-balances across them.

> **Note:** Split mode (combining GPUs for one larger model via
> `--tensor-split`) is temporarily disabled while role pinning matures.
> Independent multi-GPU is fully supported.

---

## Configuration

Edit `worker_config.json` to change settings:

```json
{
  "wallet": "karlsen:qq...",
  "orchestrator_host": "ai.karlsencoin.org",
  "orchestrator_port": 443,
  "n_ctx": 4096,
  "gpu_0": { "role": "companion", "model_id": "llama-3.1-8b-stheno-v3.4" },
  "gpu_1": { "role": "image" },
  "gpu_2": { "role": "image" },
  "gpu_3": { "role": "character" }
}
```

- **`role`** — required if you want to skip the boot prompt for that GPU
- **`model_id`** — optional pin to a specific model (otherwise the
  catalog default for that role is used)

To re-prompt for a role on next boot, simply remove the `gpu_<id>.role`
entry or use the in-app reconfigure menu (any keypress within the
5-second window).

---

## Payouts

- Rewards paid **every Sunday at 00:00 UTC**
- Worker receives 100% of the prompt reward (zero commission)
- Wallet address editable in `worker_config.json` at any time
- Check balance + history: [ai.karlsencoin.org](https://ai.karlsencoin.org/)

---

## Folder Structure

```
KarlsenAI-AMD/
├── AMD-Worker.exe              ← Main executable
├── llama-server.exe            ← LLM inference (HIP/ROCm HTTP API)
├── sd-cli.exe                  ← Stable Diffusion inference
├── ggml-hip.dll                ← GPU compute backend
├── ggml-base.dll, ggml.dll, ggml-cpu.dll, llama.dll, llama-common.dll
├── amdhip64_6.dll, hipblas.dll, hipblaslt.dll, rocblas.dll
├── amd_comgr_2.dll, amd_comgr0604.dll, hiprtc0604.dll, hiprtc-builtins0604.dll
├── rocblas/library/            ← GPU kernel files
├── worker_config.json          ← Auto-created on first run
├── logs/                       ← Per-session log files
└── models/                     ← Catalog model files (per-model subdirs)
    ├── llama-3.1-8b-stheno-v3.4/
    │   ├── Llama-3.1-8B-Stheno-v3.4-Q5_K_M.gguf
    │   └── tokenizer.json
    ├── qwen2.5-vl-7b/
    │   ├── Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf
    │   ├── mmproj-Qwen2.5-VL-7B-Instruct-f16.gguf
    │   └── tokenizer.json
    └── juggernaut-xl-v9/
        └── juggernaut-xl-v9.safetensors
```

---

## Troubleshooting

### "Catalog resolution failed" with HTTP 4xx error
A catalog URL is broken or temporarily unreachable. The worker shows
a 4-option menu: **retry**, **change role**, **skip**, or **abort**.
For persistent errors, change to a different role — the orchestrator
team will fix the URL on the VPS side.

### `[Integrity NOT verified]` warning during download
The catalog has a placeholder SHA256 (pre-deploy state). The download
still completes; only the integrity check is skipped. This is non-fatal.

### Worker boots without prompting in HiveOS / Docker / SSH
By design — `sys.stdin.isatty()` returns False in headless environments,
so the 5-second reconfigure window is skipped. To force a prompt on
those systems, run the worker in an interactive session (`docker run -it`,
`ssh -t`, etc.) or edit `worker_config.json` directly.

### Stale `.partial` files
If a download was interrupted and you switched models, the old
`.partial` may not resume cleanly against a different URL. Safe to
delete manually from `models/<model_id>/`.

### gfx1031 (RX 6700 XT) — Split mode error
Independent mode works. Split mode needs a custom rocBLAS build with
`gfx1031` targets — not bundled in the default release.

---

## Links

- 🌐 Service: [ai.karlsencoin.org](https://ai.karlsencoin.org)
- 💬 Discord: [discord.gg/QyrvshRBJV](https://discord.gg/QyrvshRBJV) (#dev channel for build help)
- 📢 Telegram: [t.me/KarlsenTaskForce](https://t.me/KarlsenTaskForce)
- 🪙 Buy/sell $KLS: [NonKYC.io — KLS/USDT](https://nonkyc.io/market/KLS_USDT)
- 🟢 NVIDIA version: [karlsenai-nvidia](https://github.com/karlsencoin/karlsenai-nvidia) (for NVIDIA cards)

---

## License

KarlsenAI AMD Worker is distributed as a free-to-use binary for
operating workers on the KarlsenAI network. The bundled HIP/ROCm DLLs
are AMD redistributables under their respective licenses.
llama-server.exe is built from
[llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT). sd-cli.exe is
built from [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) (MIT).
