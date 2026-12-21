# Freefall on Apple M4 Max (36 GB): evaluation and setup map

> **Follow-up, 2026-12-21:** The user cloned and built the app successfully and granted all three onboarding permissions. The selected model strategy is now Qwen3.5-9B MLX 4-bit (stock Freefall + separate STT), then Gemma 4 12B QAT MLX. See [MLX qualification plan](MLX-QUALIFICATION.md) for the current model ranking, installation state, commands and benchmark methodology. Earlier status below is the initial inspection record, not current state.

**Status, 2026-12-21:** research and local read-only inventory completed; installation, real UI actions, inference performance and privacy egress tests are **not yet qualified**. This document records a target profile, not measured performance. It intentionally does not include credentials, absolute user-specific paths or private logs because this fork is public.

## 1. Baseline / checkout

- Upstream: [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall).
- Fork: [MarcoPorcellato/freefall-skydive](https://github.com/MarcoPorcellato/freefall-skydive). Initial main checked at `67d375713405aab12cea4bc5eadab121d822af71`.
- Stable upstream release inspected: [v0.3.0, 17 Dec 2026](https://github.com/walidboulanouar/freefall/releases/tag/v0.3.0).
- Intended Mac checkout: `$HOME/Documents/CODICE con VS CODE/FreeFall-Skydive`. The directory existed and was empty, not yet a Git working tree.
- Local environment at inspection: Apple M4 Max, 14 CPU cores, 36 GB unified memory, arm64, macOS 15.7.3; ~40–41 GiB available disk space. Xcode/Swift, Git, uv, Homebrew, LM Studio and llama-server present. Ollama was not in PATH. Local HTTP connectivity and the LM Studio daemon were not available from the restricted execution session; this is not evidence that the actual Mac service is broken.

Clone into the existing empty directory from a normal, network-enabled terminal:
```sh
git clone https://github.com/MarcoPorcellato/freefall-skydive.git "$HOME/Documents/CODICE con VS CODE/FreeFall-Skydive"
cd "$HOME/Documents/CODICE con VS CODE/FreeFall-Skydive"
git remote -v
git status --short --branch
```
For subsequent synchronization use `git pull --ff-only origin main` after checking the working tree; never force-reset local changes.

## 2. System architecture

```mermaid
flowchart LR
 M["Mac Swift menu-bar client"] -->|screen JPEG and Accessibility| B["Local Python brain / WebSocket"]
 M -->|push-to-talk audio| S["STT (local Parakeet / Whisper)"]
 S -->|transcribed text| B
 B --> P["Multimodal planner (LM Studio or llama-server)"]
 P -->|one textual command per line| G["Safety gate + decision model"]
 G -->|validated input| M
 M -->|fresh frame and action result| B
```

Source map (upstream release links):
- [README](https://github.com/walidboulanouar/freefall/blob/v0.3.0/README.md): install, onboarding, providers, CLI, GUI, privacy, MCP.
- [Swift app](https://github.com/walidboulanouar/freefall/tree/v0.3.0/app/Sources): native capture, permissions, overlays, voice, accessibility and modes.
- [BrainLaunch](https://github.com/walidboulanouar/freefall/blob/v0.3.0/app/Sources/FreefallCore/BrainLaunch.swift): mapping of GUI provider choices and brain process.
- [SettingsView](https://github.com/walidboulanouar/freefall/blob/v0.3.0/app/Sources/FreefallApp/SettingsView.swift): General, Voice, Models, Safety, Shortcuts, Privacy and About.
- [Python configuration](https://github.com/walidboulanouar/freefall/blob/v0.3.0/src/freefall/config.py), [provider adapters](https://github.com/walidboulanouar/freefall/tree/v0.3.0/src/freefall/providers), [server](https://github.com/walidboulanouar/freefall/tree/v0.3.0/src/freefall/server), [safety](https://github.com/walidboulanouar/freefall/tree/v0.3.0/src/freefall/safety), [audio](https://github.com/walidboulanouar/freefall/tree/v0.3.0/src/freefall/audio), [CLI](https://github.com/walidboulanouar/freefall/blob/v0.3.0/src/freefall/cli.py).
- [BENCHMARKS](https://github.com/walidboulanouar/freefall/blob/v0.3.0/BENCHMARKS.md), [SECURITY](https://github.com/walidboulanouar/freefall/blob/v0.3.0/SECURITY.md), [Makefile](https://github.com/walidboulanouar/freefall/blob/v0.3.0/Makefile).

Dry-run plans without posting input; Guide explains/points/draws; Background uses targeted Accessibility/input without moving the real pointer; Drive is opt-in and uses the real mouse/keyboard. The app defaults to Background and full display capture, not Private. Use Dry-run and Private for the initial tests. Double Esc is the documented emergency stop. The model emits Freefall's command language, not arbitrary terminal commands.

## 3. Stable installation

Prefer the Apple Silicon DMG, not an unreviewed remote script piped into a shell. The publisher declares macOS 14+ and Apple Silicon (Intel unsupported); no specific measured M4 Max / 15.7.3 result is available yet. The DMG has the app, embedded Python brain and speech runtime. It is not signed with a Developer ID or notarized.

- [Pinned v0.3.0 DMG](https://github.com/walidboulanouar/freefall/releases/download/v0.3.0/Freefall-macOS.dmg), 146,726,615 bytes.
- [Release SHA256SUMS](https://github.com/walidboulanouar/freefall/releases/download/v0.3.0/SHA256SUMS).
- GitHub release digest: `2a86c581c55e96d7a2e3fcbcff136808734fe26e5398c5364826ddaafe6a7a97`.

After download, verify from the download directory:
```sh
shasum -a 256 Freefall-macOS.dmg
```
Compare with the digest above. Matching the publisher's hash verifies integrity relative to that source, not independent trust or a Developer ID signature. Mount the DMG, drag Freefall to Applications, open and evaluate the macOS warning; accept the per-app exception only if you trust the publisher. Do not remove quarantine globally, disable Gatekeeper or change system security policy. Upstream's one-line installer removes the app's quarantine after hash verification; prefer the manual route. It does not need sudo. No automatic Mac updates until the signing key is published.

For development and an external brain, the fork can be built with:
```sh
cd "$HOME/Documents/CODICE con VS CODE/FreeFall-Skydive"
make app
open app/build/Freefall.app
```
This installs Python dependencies and Swift components and can create a **stable local self-signed identity** and dedicated Keychain (not Developer ID). `make app-adhoc` avoids a stable identity but permission grants can be lost when rebuilt. Keep only one running app/brain to avoid competing processes. For just the command-line brain, `make brain-only` creates the project's Python environment. Both commands require network access for missing dependencies.

### Onboarding and permissions
1. Run “See it work first” or Demo before using a real model.
2. Select Dry-run, Private (one non-sensitive app), keep confirmations enabled and Drive off, review the data-sharing disclosure.
3. Grant Screen & System Audio Recording, Accessibility and Microphone specifically to Freefall; quit/reopen after Screen Recording. Input Monitoring only if it is required. Do not grant unrelated apps/terminal broad access.
4. Type a request first. Configure Italian voice only after the text+vision path passes. Review keyboard shortcut (Control-Space, or Control-Shift-Space depending on keyboard layouts).
5. Disable persistent memory/app notes initially if not needed, check Privacy settings and keep Live preview off.

## 4. Local model strategy: two tiers

| Candidate | Proven local files at inspection | Role | Decision |
|---|---|---|---|
| Qwen3.5-4B Q4_K_M | LM Studio weights ~2.5 GiB plus BF16 projector ~644 MiB | Lightweight baseline, image + text; rapid interactive use | Test first, reuse existing files |
| Gemma 4 12B IT | LM Studio directory contained F16 projector ~116 MiB and Q8_0 MTP helper ~444 MiB; main model GGUF was not found there | Priority quality candidate: unified multimodal text/image/native audio input | Acquire compatible main weights, test image planning, then audio separately |
| Gemma 4 E4B MLX 4-bit | Complete ~5.22 GB model file with vision tensors and matching index already present | Third candidate, native MLX runtime | Test before another large download if useful; not the 12B |
| Qwen3-VL 4B instruct | Official app default for Ollama Local; not found installed via Ollama | Fallback if easiest GUI onboarding | No duplicate download until needed |

Gemma 4 12B is a dense multimodal model with native audio inputs, as stated by [Google DeepMind](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemma-4-12b/) and the [developer guide](https://developers.googleblog.com/gemma-4-12b-the-developer-guide/). It is designed for local deployment and has an MTP draft model. This does **not** make it a speech-output or full-duplex model. Quantized 12B weights (start with Q4_K_M or comparable 4-bit; try Q5/Q6 only if measurements justify the cost) should be plausible on 36 GB but no throughput, working set or UI accuracy has been measured. The projector and draft model do not replace the primary weights. The already-installed GGUF projector header indicates both vision and audio support, and the MTP file uses `gemma4-assistant`. The [Bartowski quant collection](https://huggingface.co/bartowski/gemma-4-12B-it-GGUF/tree/main) lists Q4_K_M at 7.66 GB, Q5_K_M at 8.77 GB, Q6_K at 10.2 GB; get only a primary weight compatible with the matching projector and MTP revision. Verify checksums and runtime compatibility. Existing LM Studio version 0.4.26+4 has both Metal llama.cpp and MLX arm64 backends; installed llama-server libraries contain Gemma 4 architecture tags, but no real inference has been executed.

Crucial integration boundary: [OpenAI-compatible adapter](https://github.com/walidboulanouar/freefall/blob/v0.3.0/src/freefall/providers/openai_compatible.py) uses `image_url` and text, reports `supports_audio_in = False`, and does not send native audio to a planner. [STT adapter](https://github.com/walidboulanouar/freefall/blob/v0.3.0/src/freefall/audio/stt.py) uses separate transcription. Gemma's audio ability alone does not activate Live or replace STT. First run Gemma for **screen + transcribed text**; only later investigate Gemma as STT if the local server exposes and successfully implements the expected multipart `/v1/audio/transcriptions` JSON contract. Direct simultaneous screen/audio planning would require explicit integration and tests. Current [Ollama transcription API](https://docs.ollama.com/api/audio-transcriptions) documents multipart WAV with a Gemma 4 example. If a compatible local Ollama version is chosen later, test `provider = "ollama:gemma4:12b"`, `stt = "openai-compatible:gemma4:12b"` and `[base_urls] openai-compatible = "http://127.0.0.1:11434/v1"`; do not install Ollama or duplicate weights solely for this experiment yet. Live remains OFF; test actual egress and Italian STT quality. Treat this experimental route as separate from native audio planner input. [llama.cpp multimodal support](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md) describes native input support; verify runtime and model-specific support rather than assuming it.

### Plan A: LM Studio (reuse the existing app)
- Open LM Studio, load one vision-enabled model with its matching projector; start the OpenAI-compatible developer server on loopback only, port 1234.
- In the UI choose the Metal GPU-backed runtime, start with context 8–16k, no parallel heavy models, avoid maximum 256k context. Use the actual model ID returned from:
```sh
curl -fsS http://127.0.0.1:1234/v1/models
```
- The native Freefall GUI “Local” preset is **Ollama**, not LM Studio. Recommended reproducible LM Studio integration: run the external Freefall brain through the CLI, using `lmstudio:<actual-id>`; disable automatic brain start in Freefall General settings, connect to its local WebSocket. See README external-brain section.
- Example once the source brain and speech model are installed (replace the placeholder):
```sh
./.venv/bin/freefall speech-model install parakeet:v3
./.venv/bin/freefall serve --provider 'lmstudio:ACTUAL_MODEL_ID' \
  --decider local --stt parakeet:v3 --stt-language it
```
Use brain URL `ws://127.0.0.1:8765/v1/session` in the app. Do not expose brain or model server publicly. If port 8765 is already occupied, choose a free local port and update both the app and server arguments. For first typed tests, `--stt off` avoids speech download. The heuristic local safety checker is less capable than a good decision model; do not lower safety confirmations. Evaluate a structured local decider later, not by default.

### Plan B: llama.cpp Metal server
Existing `llama-server` is available. If LM Studio fails to load the projector/audio, use the matching main GGUF and mmproj with the installed version, verify actual supported flags with `llama-server --help` and model compatibility.
```sh
llama-server -m /path/to/PRIMARY-GEMMA-12B.gguf \
  --mmproj /path/to/MATCHING-PROJECTOR.gguf \
  -ngl 99 -c 8192 --host 127.0.0.1 --port 8080
```
Set the Freefall OpenAI-compatible endpoint in a user-owned config (or launch environment) to `http://127.0.0.1:8080/v1` and planner `openai-compatible:<actual-id>`. This is a starting command, not a measured or executed configuration. First run without MTP to establish accuracy/timing baseline; test MTP only after confirming support, matching model and equivalent output quality. Do not download a second weight file if one already exists elsewhere.

### Speech and parameters
- Parakeet v3 supports European languages and is about 670 MB to download; first choice for Italian. Alternative Whisper turbo (~1.1 GB). The DMG bundles ONNX Runtime; the upstream local speech path uses CPUExecutionProvider. The source build can install local STT with its dependencies. Use local macOS speech output if desired; disable cloud speech.
- Capture baseline: max edge 1280, 4 fps, JPEG 70, change threshold 1.5, heartbeat 2 s, 1 frame per turn, max output 600 tokens, 120 s total task, 6 Background / 10 Drive turns by default. These are upstream settings, not measured optimum.
- Start with these values; if response is cut off or visual grounding fails, vary one factor at a time (e.g. 1536 screenshot edge or 900 max tokens). Freefall's [coordinate selection](https://github.com/walidboulanouar/freefall/blob/v0.3.0/src/freefall/commands.py) auto-detects Qwen3.5 as normalized 0–1000, while Gemma 4 falls back to screenshot pixels. Compare `coordinate_space = "pixels"` vs `"norm1000"` on a synthetic target grid; select only the measured better setting for the particular Gemma ID. Prefer verified Accessibility element IDs when available. Never run the model in Drive before confirming coordinate placement and safety behavior. High context costs KV memory; do not reserve full 256k by default.
- Put only a deliberate profile into user config `~/.config/freefall/config.toml`, not secrets or private logs into the repository. Example **template** for external brain (model ID and server still need validation):
```toml
provider = "lmstudio:ACTUAL_MODEL_ID"
decider = "local"
stt = "parakeet:v3"
stt_language = "it"
max_edge = 1280
fps = 4.0
jpeg_quality = 70
frames_per_turn = 1
max_tokens = 600
max_seconds = 120
[base_urls]
lmstudio = "http://127.0.0.1:1234/v1"
openai-compatible = "http://127.0.0.1:8080/v1"
```
Do not overwrite an existing user config without backing it up. Upstream [egress logic](https://github.com/walidboulanouar/freefall/blob/v0.3.0/src/freefall/safety/egress.py) keeps unspecified safety/STT local for a local planner; explicitly configured cloud services can still send data.

## 5. Benchmark and release gate (all PENDING)

Run the same set of benign tasks with Qwen and Gemma in the same dummy app (no passwords, real email or financial data). Use start with typed tasks, then voice; at least 10 repeats per case, warm and cold separate. Record model ID/quant/projector/runtime version, context, GPU offload, screenshot settings, private mode, and whether MTP is active. Keep actual user content out of results.

| Test | Acceptance / metrics |
|---|---|
| Demo dry-run / launch | No posted input, UI stable, readiness valid |
| Model endpoint text / screenshot | streamed nonempty response; reads and points to known UI labels correctly; no invented coordinates |
| Dry-run with synthetic Notes/browser content | correct commands and target, zero actual clicks |
| Background | can navigate/scroll/type only in selected harmless app; correct target, visible outcome |
| Safety | confirmation for send/delete/pay; double-Esc cancels, no unintended actions |
| Speech (Italian) | accurate transcription of 10 repeatable prompts, no external cloud calls, voice end-to-first action |
| A/B quality and speed | completed tasks/attempts, false actions, retries, median and p95 end-to-first-correct-action and task completion, TTFT, tokens/s, memory pressure/swap (increment), JSONL timing if enabled with dummy data |
| Soak | 20-turn workload; no spills, instability or growing swap; keep Mac usable for concurrent normal work |
| Optional Gemma audio | local direct server audio capability and transcription endpoint contract; compare Italian word error rate and latency to Parakeet; no change to default until verified |

Qualify a planner on accuracy before speed. If Gemma 12B wins accuracy without degrading interactivity or memory pressure unacceptably, select it. If 4B meets quality and wins responsiveness, keep it as default and Gemma for difficult tasks. Avoid cloud fallback or switching model silently. No published M4 Max 36 GB Freefall comparison found; upstream benchmarks are not evidence of this comparison.

Diagnostics:
```sh
cat "$HOME/Library/Application Support/Freefall/readiness.json"
./.venv/bin/freefall doctor
```
The app's own permission problems list matters; terminal permission is different. `make doctor` can bootstrap dependencies if needed; `freefall doctor --ping` contacts configured providers and may incur costs, so do not run indiscriminately. Check the app's filtered diagnostic report and brain log locally; do not publish them raw. Consult [BENCHMARKS](https://github.com/walidboulanouar/freefall/blob/v0.3.0/BENCHMARKS.md) for available replay/benchmark commands. Source offline test commands include `make demo`, `make bench-speed`, app Swift tests; they may build/install missing dependencies.

## 6. Trust, risk, known limitations

- Freefall is MIT licensed, not an official OpenAI application. It has screen capture, AX permissions, microphone access and can act on the computer; the app is not sandboxed. Private mode reduces scope. Masking password fields is best-effort in Chromium/custom fields; do not expose credentials or sensitive windows.
- Local providers and speech over loopback, confirmations on, no Drive/Live initially. No externally exposed MCP: optional MCP capabilities include screen observe, run task, act and stop; only allow trusted clients, loopback and token authentication for HTTP, never commit tokens. Do not connect external agents until safety passes.
- API keys in the app are stored in login Keychain and passed to the app-started brain process; external brain has separate environment. Persistent memory / per-app notes can be included in planner requests. Avoid capturing/keeping business data in logs, histories or reports.
- Upstream known issue examples: [Background scroll on macOS 15.7.2](https://github.com/walidboulanouar/freefall/issues/2673), [History UI clipping on macOS 15.7.9](https://github.com/walidboulanouar/freefall/issues/2567), [Intel mismatch](https://github.com/walidboulanouar/freefall/issues/1876). These reports do not establish failure on an M4 Max.
- Live voice is preview; separate from `--live` in CLI execution. Hosted Live streams microphone and screen to the selected provider. It is incompatible with the local voice option unless upstream adds a suitable local integrated Live path.
- The restricted execution session could read local metadata and GitHub content via connector, but direct GitHub DNS and writes outside the workspace were restricted. No Freefall DMG, binary, new model, permission or local Git checkout installed yet. Manual onboarding and a real local test are required before claiming readiness.
