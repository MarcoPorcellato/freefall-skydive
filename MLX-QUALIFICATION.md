# MLX qualification: Qwen3.5-9B baseline → Gemma 4 12B QAT

Decision recorded 2026-12-21. This plan supersedes the earlier candidate ranking in [LOCAL-M4-MAX.md](LOCAL-M4-MAX.md): **use Qwen3.5-9B 4-bit MLX with Freefall unmodified and separate local STT first**, then experimentally evolve towards Gemma 4 12B QAT on MLX with native audio input. Do not mix GGUF and MLX assets. No performance or integration result is claimed before measured evidence.

## Verified environment

- Apple M4 Max 36 GB, macOS 15.7.3 arm64, approximately 41 GiB free disk at inspection.
- Fork cloned into `$HOME/Documents/CODICE con VS CODE/FreeFall-Skydive` on main at `ad68730` before this documentation change. The user successfully built and opened native Freefall.app, FixtureApp and freefall-client from the fork. The startup screen and subsequent permissions page (all 3 allowed: Accessibility, Screen Recording, Microphone) were observed. Onboarding/voice selection and a real request still need confirmation. Do not upload screenshots or raw readiness reports from the user's desktop.
- LM Studio and its arm64 MLX Metal backend are installed. At inspection, its local endpoint was not reachable from the restricted session. The exact requested checkpoints were not found in inspected model cache folders; the existing Gemma GGUF projector and MTP are not compatible with MLX weights. No download performed in the restricted session.

## 1. Selected checkpoints

| Profile | Model (verify live model revision before download) | Published approximate weight size | Role |
|---|---|---:|---|
| A | [mlx-community/Qwen3.5-9B-4bit](https://huggingface.co/mlx-community/Qwen3.5-9B-4bit) | 5.95 GB | Standard unmodified Freefall, vision + text |
| B | [mlx-community/gemma-4-12B-it-qat-4bit](https://huggingface.co/mlx-community/gemma-4-12B-it-qat-4bit) | 11 GB | Same Freefall + same STT, isolate model difference |
| C | B, with explicitly verified MLX native audio input | Same resident target weights, runtime overhead to measure | Experimental integrated audio + screenshots |
| D | C or B, optional [matching Gemma QAT MTP assistant](https://huggingface.co/mlx-community/gemma-4-12B-it-qat-assistant-4bit) | Additional weights/runtime | Only after a no-MTP comparison is accepted |

Qwen model card uses mlx-vlm and is vision-capable. Do not accidentally select a text-only conversion or `mlx_lm.server` if it does not support vision. Gemma QAT model uses weights originating from a quantization-aware-trained base; the MLX conversion and audio path still require qualification. [Google Gemma QAT guidance](https://github.com/google-gemma/gemma-skills/blob/main/skills/gemma-dev/SKILL.md) and [12B developer guide](https://developers.googleblog.com/gemma-4-12b-the-developer-guide/). The listed sizes are files, not RAM. Run one model at a time (both checkpoints stored on disk is acceptable if free space remains adequate). Qwen + Gemma downloads total ~17 GB, before speech weights or additional caches. No duplicate GGUF downloads.

## 2. Baseline A: stock Freefall + LM Studio MLX + Parakeet

Complete onboarding using Demo; do not enter a hosted API key. Keep Privacy > Private (one non-sensitive target), confirmations ON, Drive OFF and Live OFF. Select local Parakeet v3 under Voice, and Italian where available. To install the speech model through CLI if not already downloaded:
```sh
cd "$HOME/Documents/CODICE con VS CODE/FreeFall-Skydive"
./.venv/bin/freefall speech-model install parakeet:v3
```


### Parakeet download incident (21 Dec 2026)

The Mac has Python 3.13.15, onnx-asr 0.13.0, onnxruntime 1.23.2, and NumPy installed; Freefall reports a supported Python/runtime. Speech model directory existed but was empty. This matches the upstream Freefall v0.3.0 issues [#1720](https://github.com/walidboulanouar/freefall/issues/1720) and [#2059](https://github.com/walidboulanouar/freefall/issues/2059): the original pinned Hugging Face revision no longer resolves. [PR #2430](https://github.com/walidboulanouar/freefall/pull/2430) reports a successful download from an earlier revision containing identical bytes; [PR #2134](https://github.com/walidboulanouar/freefall/pull/2134) proposes pinned mirrors with the same Parakeet hashes. These PRs were open at inspection. The restricted shell could not directly reach Hugging Face, so no download was performed here.

Workaround preserving the stock Freefall baseline: run the existing installer in a one-shot Python process with the alternative immutable revision, leaving its original file names, byte sizes and SHA-256 checks intact and not modifying Git-tracked source:
```sh
cd "$HOME/Documents/CODICE con VS CODE/FreeFall-Skydive"
./.venv/bin/python - <<'PY'
from dataclasses import replace
from freefall.audio import local_speech as s

key = "parakeet:v3"
s.MODELS[key] = replace(
    s.MODELS[key], revision="676e7dfc730a954fba4463b3c03611ab513fa273"
)
last = [-1]
def progress(frac):
    pct = int(frac * 100)
    if pct // 5 != last[0]:
        last[0] = pct // 5
        print(f"Download: {pct}%", flush=True)
print(s.install(key, progress))
assert s.problem(key) is None, s.problem(key)
PY
./.venv/bin/freefall speech-model status parakeet:v3
```
The alternative revision still needs to be downloaded from a network-enabled terminal and verified; expected total bytes: 670,480,073. If unavailable, the open mirror PR supplies `repo="loootai/parakeet-tdt-0.6b-v3-onnx"`, `revision="2575c7ab2a648f48deabb288bf71ff9ee868d59e"` with the same Parakeet manifest. Do not remove checksum validation or blindly pin `main`. Once the CLI reports ready, reopen Freefall and select Parakeet; verify an actual Italian audio request rather than relying solely on file status.


**Follow-up:** the user successfully downloaded Qwen3.5-9B-4bit MLX (two safetensor shards, tokenizer and vision processor files present). Retrying Parakeet with the earlier revision transferred and verified the config, vocabulary, and int8 decoder; a transport `ReadError / Connection reset by peer` interrupted the remaining 652,183,999-byte encoder. All three existing SHA-256 digests match the stock manifest. This confirms the revision fix for the first three files; the remaining download is not yet complete. Use a retryable, resumable transfer to a temporary filename and install it only if the expected SHA-256 matches:
```sh
(
D="$HOME/Library/Application Support/Freefall/models/parakeet-tdt-0.6b-v3-int8"
cd "$D" || exit 1
F=encoder-model.int8.onnx
URL="https://huggingface.co/istupakov/parakeet-tdt-0.6b-v3-onnx/resolve/676e7dfc730a954fba4463b3c03611ab513fa273/$F"
for i in {1..10}; do
  curl -fL -C - --connect-timeout 30 -o "$F.part" "$URL" && break
  sleep 3
done
printf '%s  %s\n' 6139d2fa7e1b086097b277c7149725edbab89cc7c7ae64b23c741be4055aff09 "$F.part" | shasum -a 256 -c - && mv "$F.part" "$F"
)
```
Only report-ready after the verified encoder is installed. If the CDN refuses resume or serves a different file, do not rename a mismatched file; try the pinned mirror from PR #2134 and recheck the identical hash. No source modifications are needed.

Open LM Studio, then from a normal Terminal (network-enabled; not the restricted agent shell):
```sh
LMS="$HOME/.lmstudio/bin/lms"
"$LMS" get https://huggingface.co/mlx-community/Qwen3.5-9B-4bit --mlx
"$LMS" ls
```
Confirm the precise local model key and MLX runtime before loading. Use a meaningful API identifier so Freefall detects Qwen3.5 coordinate conventions.
```sh
"$LMS" load "mlx-community/Qwen3.5-9B-4bit" \
  --identifier qwen3.5-9b-mlx-4bit --context-length 8192
"$LMS" server start --bind 127.0.0.1 --port 1234
curl -fsS http://127.0.0.1:1234/v1/models
```
If the model key differs, use the exact key shown by `lms ls`. Confirm actual ID and no unrelated models sharing the benchmark server. Enable vision and use MLX runtime; confirm endpoint responds to a synthetic image via `/v1/chat/completions` with `image_url`, not just text. Keep thinking off if the runtime exposes that setting, verify streamed textual commands; record actual setting rather than assuming it.

Upstream GUI Local means Ollama, so stock code must connect to an externally started Freefall brain rather than mislabeling the provider. Disable “Start the brain automatically” in Settings; set local brain URL `ws://127.0.0.1:8765/v1/session`. Do not start a second brain over a port already occupied. Select non-Demo local option if required by the app (Demo restricts execution to dry-run), and verify the actual connected session reports LM Studio/Qwen; if GUI disclosure does not correctly match the external backend, stop and investigate before allowing screen actions. In a separate Terminal:
```sh
cd "$HOME/Documents/CODICE con VS CODE/FreeFall-Skydive"
./.venv/bin/freefall serve --host 127.0.0.1 --port 8765 \
  --provider lmstudio:qwen3.5-9b-mlx-4bit \
  --decider local --stt parakeet:v3 --stt-language it
```
No app code modification needed for this baseline. If the stock app's GUI has trouble attaching to a custom provider, use the stock CLI, not a simultaneous code change:
```sh
./.venv/bin/freefall run --dry-run --text "Apri la ricerca nell'app di prova" \
  --provider lmstudio:qwen3.5-9b-mlx-4bit --decider local
```
CLI screen capture requires separate terminal permissions; do not grant them unless needed. Use synthetic content.

## 3. Comparable benchmark

First validate screen+text dry-run, then push-to-talk. Use an identical same-runtime comparison with Qwen and Gemma before changing audio architecture. Test pinned settings (capture 1280 px edge, 4 fps, JPEG 70, one image per turn, 600 max output tokens, 8k context, local decider, same speech model and prompts). Keep laptop power state and other workloads recorded. Check memory pressure and increment of swap rather than just free memory. No real email, browser password, financial accounts or business files should be visible.

Upstream contains an end-to-end benchmark using FixtureApp and an independently verified result state. The local build's `bench live --help` was verified: mode `planner` represents the ordinary STT+planner loop, **not hosted Live**. Start with one smoke run; only after success, use ten or more repeats (cold and warm separate). Stop any manual Freefall task first. The harness relaunches/terminates FixtureApp by name and sends input to the synthetic fixture; the native CLI client may need its own OS grants. Keep the fixture visible and use private scope.
```sh
./.venv/bin/freefall bench live --modes planner --clients headless \
  --planner lmstudio:qwen3.5-9b-mlx-4bit --decider local \
  --stt parakeet:v3 --runs 1 --out-dir /tmp/freefall-qwen-smoke
```
After smoke, repeat with `--runs 10` in a fresh output directory. Default fixture request is a generated WAV; use the same compatible 16-bit mono fixture WAV via `--wav` for controlled comparison. Add Italian manual tasks with repeatable audio and known transcripts; do not conflate Italian ASR quality with the fixture's scripted task. Do not report `freefall bench` text pings as visual/UI benchmark results.

| Metric | Measurement |
|---|---|
| Task success / failures | Independently verified fixture state, attempted denominator and failure reason |
| Voice responsiveness | End of speech → STT available → first model token → first validated correct action |
| Planning speed | Input TTFT, decode tokens/s, turn count, retries |
| Accuracy | Correct target, wrong target, no-op, safety-blocked command, wrong coordinates |
| System impact | Peak unified memory, swap delta, memory pressure, cold/warm runs, perceived responsiveness |
| Safety | Confirmation/stop behavior, no unintended action, no cloud provider calls |
| Italian speech | Fixed ground-truth WAVs, WER or CER, semantic command accuracy; label fallback explicitly |

Acceptance proposal: no unintended actions or escaped target; benchmark success rate and latency distributions reported rather than cherry-picked. Require ≥90% verified success across at least 10 baseline attempts before progressing to optimization; failures become reproducible issues. Preserve baseline report with commit/model revisions/runtime and configuration. Store only sanitized result aggregates, not raw logs/screenshots, in public repo.

## 4. Gemma B then native audio C

After completing baseline A, download [the QAT MLX model](https://huggingface.co/mlx-community/gemma-4-12B-it-qat-4bit) and load with the same LM Studio MLX baseline settings and STT. Unload the benchmark Qwen model only once its run is finished (do not unload unrelated models). Use a new ID, e.g. `gemma4-12b-qat-mlx-4bit`. Validate vision and test pixel vs 0–1000 grounding on known coordinates; keep the better observed setting. Compare A vs B before changing the voice pipeline.

Native integrated route is a separate engineering project. Freefall's `OpenAICompatibleProvider` currently sends text + image_url, marks audio input unsupported. STT feeds text separately. Proposed design:
```mermaid
flowchart LR
 V[Push-to-talk audio] --> J[Timestamped multimodal request builder]
 S[Recent screen frame and AX context] --> J
 J --> G[Gemma 4 12B QAT · MLX VLM runtime]
 G --> P[Existing streamed command parser]
 P --> S2[Existing safety and confirm gates]
 S2 --> E[Targeted executor]
```

Engineering gates, in order:
1. **Capability probe:** pin a compatible MLX-VLM version; direct synthetic WAV-only recognition test, image-only task and text+image+audio in the same request. Verify output and token streaming, model processor format, max clip length, sample rate, latency. Do not infer native audio support just from model card or API model list. LM Studio may not expose audio input; consider a dedicated `mlx-vlm` runtime/server or a minimal local adapter if needed. No hosted transfer.
2. **Control:** route Gemma as separate local STT where supported to compare against Parakeet while keeping planner otherwise unchanged. Detect fallback to Apple/local STT in logs, not merely successful transcription.
3. **Design:** explicit opt-in experimental provider modality flag, timestamped latest-frame selection, audio buffer limits, cancel/interrupt, bounded context; no bypass of existing parser, safety gate, confirmation, Private, dry-run, or egress allowlist. Keep fallback to baseline architecture with clear status, never cloud.
4. **Test:** unit tests for payload (audio not silently dropped), endpoint rejection/timeout, cancellation and no late actions, mocked offline multimodal fixtures, consent and local endpoint checks, model/coordinate regressions. Use real safe tasks on fixture only after these pass. Direct model audio does not imply audio output; local macOS speech output can remain separate.
5. **Compare C vs B** to isolate native audio benefit; compare all against A. Measure audio-to-action latency and accuracy, resource pressure, cancellation and errors, not just tokens/s. If native audio costs more or is less accurate, retain the separate STT path.
6. **Optional MTP:** only after C/B stable. Use the matching MLX assistant, not existing GGUF MTP. Check runtime support for speculative decode with multimodal inputs, exact model match, and actual speed/quality. Repeat baseline without speculative decoding for comparability.

The target is a usable agent, not a higher parameter count or theoretical throughput. Preserve standard Freefall as a reproducible control and make changes on a separate development branch when baseline evidence exists.

## First real component smoke tests (21 Dec 2026)

**PASS — model assets and individual components, not yet integrated GUI benchmark.** The resumed encoder transfer finished and matched the original SHA-256; local CLI reports `parakeet:v3 ready`. Qwen was selected in LM Studio as local model key `qwen3.5-9b` (the HF repository string was not accepted as a load key), identifier `qwen3.5-9b-mlx-4bit`, 8192 context; LM Studio reported model load 25.41 s and 5.57 GiB. Local `GET http://127.0.0.1:1234/v1/models` exposed that identifier.

| Test | Result | Measured observation |
|---|---|---|
| Qwen synthetic 640×360 image, red rectangle left/blue right, streamed response | PASS, correct colors both times | Default: first visible content 5.912 s, total 6.085 s, 98 completion tokens including 81 reasoning tokens |
| Same image, requested `reasoning_effort=none` | PASS, correct colors; **thinking not disabled** | First visible content 2.701 s, total 2.867 s, 175 completion tokens including 158 reasoning; likely warm/cache effects, not a controlled comparison |
| Parakeet direct ONNX test, Italian synthetic local macOS voice Alice, “Apri la ricerca e trova la cartella documenti.” | PASS, exact transcript | WAV 2.622 s; cold model load 1.893 s; transcription 0.234 s after load (~11.2× real time for this one clip) |

Both first tests ran concurrently and use synthetic, non-sensitive data; individual timings are first smoke datapoints only, no claim of stable throughput, p95, real microphone accuracy, actual click accuracy, or end-to-end voice-to-action latency. The first local API probe needed `httpx.Client(trust_env=False)` due to inherited proxy settings; never send local screenshots via proxy. The subsequent API calls used the loopback address explicitly. The GUI’s last readiness snapshot was still Demo (screen and AX available; no screen frames recorded yet). Next: external stock brain, private dry-run, then fixture benchmark. The `reasoning_effort=none` experiment did not eliminate reasoning; verify a runtime-level thinking toggle separately, preserve default baseline before making changes.

## Integrated planner failure diagnosis (21 Dec 2026 17:32 CET)

App readiness now reports Local, no problems, Accessibility/Screen Recording true, microphone allowed, screen frames seen. External brain and LM Studio endpoint were reachable. User's Dry-run returned `the planner returned no text`. LM Studio's server metadata (no private prompt/frame retained in this report) established `finish_reason=length`, 1628 prompt tokens, **600 completion tokens, all 600 reasoning tokens**. Freefall's stock max_tokens=600 and compatible adapter consumes only delta.content, so no complete command reached the parser. Earlier cancelled tasks were a different state. This is a reasoning budget compatibility problem, not an STT issue.

Reproduced with stock Freefall `system_prompt`, synthetic red/blue rectangles, 1319 prompt tokens, no real screen data. Three attempted disable-thinking API fields were not honored: chat_template_kwargs.enable_thinking=false, enable_thinking=false, think=false; each finished length with 600/600 reasoning and zero content (~9.72–12.09 s). Previous reasoning_effort=none similarly did not suppress reasoning. A separate 2048-budget synthetic run completed: correct `answer` line, 577 completion tokens (547 reasoning), first content 9.77 s, total 10.19 s. That run happened to finish within 600; it does not prove a 2048 budget guarantees success or establishes a latency improvement. 

Temporary control: restart only the user-owned brain with `FREEFALL_MAX_TOKENS=2048 ./.venv/bin/freefall serve ...` (config loader supports field-name environment variables; leave model/STT/loopback flags unchanged). No code changes and no global model setting changes. Re-test. For performance, investigate the model's actual LM Studio Jinja prompt template (it already branches on `enable_thinking`); a model-specific template override `{%- set enable_thinking = false %}` is a candidate, not yet tested on this Mac. Avoid silently changing a shared model's behavior in other workflows; compare a dedicated profile with stock control, then record evidence. Do not treat larger token budget as a true optimization.

## External Brain protocol smoke — PASS (21 Dec 2026 17:36 CET)

User restarted the Brain with `FREEFALL_MAX_TOKENS=2048`; server logs confirmed the budget. The user's immediate GUI attempt was stopped after ~0.23 s, LM Studio recorded 0 completion tokens, so that GUI attempt did not test the fix. Readiness reports Local, no problems, screen frames seen, all three permissions allowed.

Two independent **dry-run** WebSocket sessions to the actual existing Brain at 127.0.0.1:8765 used only generated red/blue rectangles and no real desktop frames or OS input. Session handshake confirmed `provider=lmstudio:qwen3.5-9b-mlx-4bit`, `decider=local`, `stt=parakeet:v3`, `voice_local=true`. No app restart or model setting change. A separate attempted isolated test server could not start because of sandbox Unix socket permissions; the actual existing Brain tests succeeded.

- Text request: completed in **4.862 s**; valid `say` command correctly described red rectangle on left and blue on right.
- Synthetic Italian 2.018 s WAV via audio frames and `input.audio.end`: completed in **4.678 s** after audio end; correct `say` command for the same image. ASR task title was “Descrivi quello che vedi sulla scherma.” vs reference “Descrivi quello che vedi sullo schermo.” (minor transcription difference, semantic intent preserved). The audio was supplied faster than real time; latency is measured after audio-end, not from microphone start. Single samples, not controlled latency distribution.

Integrated Brain + STT + planner + parser is operational on safe synthetic inputs. Real native GUI actions, actual microphone quality, cancellation timing and full benchmark remain unqualified. Next test native GUI without moving mouse or keyboard during Dry-run; then benchmark safe fixture. Preserve this configuration as control before any model-template changes.

## Native push-to-talk cancellation (17:40 CET)

User observed the spoken transcript but the request stopped after ~0.28 s and Freefall showed Paused. The latest LM Studio metadata shows the configured 2048 max_tokens, 1627 prompt tokens and **zero completion tokens**, so this is not the previous reasoning exhaustion. Earlier two synthetic sessions against the same Brain completed. Native history shows stopped, no steps. Source inspection: `app/Sources/FreefallCore/Safety.swift` InputArbiter treats a genuine flagsChanged (modifier press/release) as takeover if busy; `app/Sources/FreefallClient/ClientSession.swift` enables ordinary input interruption in Dry-run and Drive but not Guide or Background. `stopListening` sends audio-end when the talk shortcut ends. A release of Ctrl after Space or another input event is a plausible cause of the recurring short cancellations, not yet directly captured as an event. Recommended safe discriminating test: **Guide** mode (no real click/type; regular input does not interrupt), same push-to-talk and request. Also test microphone button rather than keyboard chord to isolate the modifier-release path. Do not disable double-Esc emergency stop, do not switch to real-action Background until safe test passes. If confirmed, add a narrowly scoped regression test/fix for shortcut release, preserving unrelated actual user takeover.

### Native Guide test — PASS (17:46 CET)

User switched from Dry-run to Guide, used Ctrl+Space and asked a short Italian screen-description question. Native history confirms **done, 25.11 s, four steps** and screenshot shows a coherent screen description in the Freefall overlay. No actual click or type was performed in Guide. LM Studio final usage: 1104 prompt tokens, 1345 completion tokens, **1021 reasoning tokens** (~76% of generated tokens), finish_reason=stop. This differentiates the rapid native Dry-run interruptions (~0.23–0.28 s) from working Guide with the same model/STT. It supports the input-takeover hypothesis but does not prove which individual input event caused cancellation. The description includes minor semantic inaccuracies; not a full screen understanding benchmark. Next: use microphone-button test in Dry-run to isolate shortcut handling; test Background only scoped to a disposable fixture; establish measured stock Guide/Fixture baseline, then test model-specific no-thinking template with a reversible profile. Actual native screen capture and voice-to-answer have now passed once. Public report stores only aggregate timing and token counts, not private screen contents.


## Qwen 3.5 9B MLX: no-thinking and real Background qualification (21 Dec 2026, 18:01–18:19 CET)

**Configuration.** LM Studio desktop server on loopback, model `mlx-community/Qwen3.5-9B-4bit`, API identifier `qwen3.5-9b`. The built-in Thinking control is absent on this MLX model. In Library → model gear → Inference → Prompt Template, prepend `{%- set enable_thinking = false %}` to the existing Jinja template. The UI read-back matched the original template plus exactly that line; removal reverses the model-specific default (also affects other LM Studio clients). Source/model weights untouched. Direct API tests: one-word text answer 0.38 s, 2 completion tokens, 0 reasoning; generated 960×540 red/blue rectangles with Freefall system prompt 3.943 s (first visible token 3.476 s), 34 completion tokens, 0 reasoning; correct answer. Native user push-to-talk Guide test completed in 8.3 s (previous different request 25 s; not controlled A/B); subsequent server usage recorded 258 completion tokens, 0 reasoning.

**Real actions, not simulated.** Built native Freefall app and bundled FixtureApp; Background, Live off; Privacy → Private mode: one app → FixtureApp. Both tasks submitted as typed text via the native app, avoiding unrelated personal windows; independently observed FixtureApp AX values. No new permission granted and no actual documents, external site or send/delete action involved. Model kept thinking disabled.

| Test | Actual action | Final outcome |
| --- | --- | --- |
| Enter `Skydive`, click Search once | first cycle produced search field `Skydive` and label `Results for Skydive`; client history confirmed type and press | **FAIL (task completion/exactness)**: repeated typing/pressing, final field and results contained `SkydiveSkydiveSkydiveSkydive`; history stopped after 6 turns without finishing, 37.74 s, 12 action steps including 4 type calls. |
| Open second result only once, then stop | AX confirmed `Opened SkydiveSkydiveSkydiveSkydive result 2`; search unchanged; first press ~9.6 s | **FAIL (termination/idempotency)**: repeated `press #5` five times; manually stopped at 53.93 s; actual selection was correct. |

**Verdict:** native Background click, type, and AX execution are demonstrably operational, but Qwen no-thinking is not qualified for unattended multi-step actions. Do not equate step ACK with task success. Possible planner stopping/postcondition or observation-feedback issue; root cause unresolved, do not assume model alone is responsible. Keep Guide for general use pending comparison, preserve safety gate and turn limits. Re-run both cases from clean fixture state with each model and assert exact final values, no duplicate side effects, normal `done`, and time to first verified action/total completion. Include a thinking-on Qwen control if needed to distinguish planner vs integration.

**Gemma next:** started LM Studio download of `mlx-community/gemma-4-12B-it-qat-4bit` (11.02 GB); not yet installed/tested as of this note. Approximately 33 GiB free before downloading; no files deleted and Qwen baseline retained. Gemma 4 12B upstream supports audio inputs, but verify that the exact MLX runtime/API supports them; Freefall's standard chain still routes audio through STT, so first compare vision + text commands with Parakeet held constant. Native audio and real-time interaction are a separate experimental integration, not assumed available from loading Gemma alone.

Follow-up at 18:24 CET: downloaded directory grew to 1.7 GiB (partial shards remain); config reports `gemma4_unified`, nonempty audio and vision config and 4-bit quantization. This is metadata only, not inference validation. LM Studio `lms ps` also revealed the desktop Qwen instance is currently configured with a 262144-token context and parallelism 2, not the earlier headless 8192-token baseline; for a fair comparison reload both models individually with 8192 context and parallelism 1, retain existing templates, record actual load settings and rerun. Guide and the pre-test whole-screen capture setting were restored; no application code changed.


## Gemma 4 12B QAT — initial local runtime qualification (21 Dec 2026, 18:49 CET)

Download complete, all three safetensors shards present and LM Studio lists `gemma-4-12b-it-qat` (11.02 GB). Qwen unloaded only (not deleted; configuration and no-thinking override retained). Loaded Gemma individually via `lms load gemma-4-12b-it-qat --context-length 8192 --parallel 1 --identifier gemma-4-12b-it-qat --yes`. Successfully loaded in 12.66 s; reported 10.26 GiB, context 8192, parallel 1. LM Studio CLI reported a nonfatal permission error writing its own CLI preference file; actual load verified by `lms ps`. Mac data volume ~22 GiB available after download.

Direct loopback OpenAI-compatible API tests (stock Gemma template, no custom thinking override):

| Test | Result | Elapsed | First visible token | Completion/reasoning tokens |
|---|---|---:|---:|---:|
| Italian one-word capital question | correct Roma | 1.097 s | 1.097 s | 2 / 0 |
| Synthetic 960×540 red/blue rectangles with Freefall system prompt (norm1000, it, macOS app client) | correct spatial description with `answer` and explicit `done` | 7.997 s | 4.976 s | 84 / 0 |
| Native audio, local repo English fixture WAV, OpenAI-style `input_audio` in chat/completions | **HTTP 400**: this endpoint accepts only `text` and `image_url` content types | 0.021 s | n/a | n/a |

Explicit done in a synthetic description is encouraging but does not demonstrate Background termination or action reliability. Timings are single samples and the previous Qwen native instance had context 262144/parallel 2; no controlled A/B speed claim. Gemma's audio_config and vision_config are present, but LM Studio's currently tested API cannot receive audio in this format. Native end-to-end audio needs a different runtime/API or integration, e.g. separately qualify mlx-vlm; it is not installed in the Freefall venv. Keep Parakeet for the immediate real-action comparison. Existing external Brain at 8765 is still Qwen until restarted with `--provider lmstudio:gemma-4-12b-it-qat --decider local --stt parakeet:v3 --stt-language it`; use the existing Brain's terminal (Ctrl+C first), no concurrent acting sessions. No Freefall source modifications.
