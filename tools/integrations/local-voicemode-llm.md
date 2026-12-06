# Local VoiceMode LLM

Open-source speech layer ("ears and mouth") for coding agents and local LLMs. It handles voice activity detection (Silero), speech-to-text (Parakeet TDT 0.6B v3, ONNX) and text-to-speech (Supertonic 3, ONNX), all on the CPU. Your GPU stays free for a local model. It ships a `talk` skill for Claude Code, Codex, OpenCode, OpenClaw and Hermes, plus a browser dashboard.

Repo: [groxaxo/Local-VoiceMode-LLM](https://github.com/groxaxo/Local-VoiceMode-LLM). The README says MIT, but the repo has no LICENSE file; confirm with the author before copying code.

## Capabilities

| Integration | Available | Notes |
|-------------|-----------|-------|
| API | Yes (local) | OpenAI-compatible: TTS `POST :8766/v1/audio/speech`, STT `POST :5093/v1/audio/transcriptions` |
| MCP | - | - |
| CLI | Yes | `setup.sh` / `setup.ps1` installer, `service/talk.sh` voice loop |
| SDK | - | Use any OpenAI SDK pointed at the local ports |
| Agent skill | Yes | `talk`, installed into each agent's skills folder by `setup.sh` |

## Authentication

None for local engines.

**Watch the default:** the bundled `talk` skill defaults to **xAI cloud** for both speech-to-text and text-to-speech. That needs `XAI_API_KEY` and sends audio to xAI. For private, local-only use, set `STT_ENGINE=local` and pick a local TTS engine. Optional cloud voices: xAI, OpenAI-compatible, Inworld, Gemini.

## Install

```bash
git clone https://github.com/groxaxo/Local-VoiceMode-LLM.git
cd Local-VoiceMode-LLM
./setup.sh --cpu                    # add --check-install to verify without registering services
```

The installer downloads PyTorch CPU wheels (`download.pytorch.org`, `download-r2.pytorch.org`) and models from Hugging Face. On networks that block Hugging Face's Xet storage (`cas-server.xethub.hf.co`), set `HF_HUB_DISABLE_XET=1` so models download through `huggingface.co` instead.

## Common Operations

```bash
# Mouth: text -> WAV (OpenAI-compatible)
curl http://127.0.0.1:8766/v1/audio/speech -H "Content-Type: application/json" \
  -d '{"model":"supertonic-3","input":"Stop wasting hours on manual reporting.","response_format":"wav"}' -o vo.wav

# Ears: audio -> text (send 16 kHz mono; see Limits)
ffmpeg -i vo.wav -ar 16000 -ac 1 vo16.wav
curl http://127.0.0.1:5093/v1/audio/transcriptions -F file=@vo16.wav -F model=parakeet-tdt-0.6b-v3
```

## Common Marketing Workflows

- **Free, private draft voiceovers** (`video`, `ad-creative`): turn ad and demo scripts into voice tracks locally before paying for ElevenLabs takes. Good for pre-launch work.
- **Script read-throughs:** have the agent read cold-call scripts, video hooks or landing-page copy aloud to check rhythm and length.
- **Hands-free agent work:** talk to Claude Code while reviewing creative, using the `talk` skill.
- **Local transcription** of short clips and voice notes. For long recordings and captions, Whisper (`whisper.md`) or Claude Eyes (`claude-eyes.md`) are better fits.

## Tested Results

Installed CPU-only on a 4-core Linux container with `./setup.sh --cpu --check-install`. Both services passed the installer's end-to-end probes. Round trip on one marketing line:

| Step | Result |
|------|--------|
| TTS: 2 sentences to 7.6 s of 44.1 kHz WAV | 200 OK in 1.8 s. whisper.cpp read it back word-for-word, so the audio is clean |
| STT on the 44.1 kHz file | First sentence exact, then degenerated into repeated "higher higher…" (hallucination) |
| STT on the same audio resampled to 16 kHz | First sentence exact. Ending heard as "free student" instead of "free studio today". 0.5 s |

## Limits

- **Resample to 16 kHz before calling the STT endpoint directly.** It hallucinated on a 44.1 kHz file. The app's own microphone recorder records at 16 kHz, so live voice use isn't affected.
- Short brand phrases at the end of an utterance can be misheard. Check transcripts before using them as quotes.
- Live conversation needs a microphone and speakers on the machine; it won't work in headless cloud containers.
- Supertonic's model weights are under the Open RAIL-M license (the SDK is MIT). Review usage restrictions before commercial ad production.
