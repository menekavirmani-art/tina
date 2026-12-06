# Remotion

React framework for making videos with code. Each frame is a React component, props drive the content, and the CLI renders MP4s locally (or on AWS with Remotion Lambda). Use it for **templated, data-driven video**: ad variations, personalized videos, captioned Reels from a script.

Docs: [remotion.dev](https://www.remotion.dev/docs). Source: [remotion-dev/remotion](https://github.com/remotion-dev/remotion).

## Capabilities

| Integration | Available | Notes |
|-------------|-----------|-------|
| API | Yes | Node APIs (`@remotion/renderer`) and Remotion Lambda for cloud rendering |
| MCP | - | - |
| CLI | Yes | `npx remotion render`, `npx remotion still`, `npx remotion studio` |
| SDK | Yes | React + TypeScript (`remotion`, `@remotion/cli`) |

## License (read before commercial use)

Remotion is **source-available, not open source**. From its `LICENSE.md` (v4):

- **Free** for individuals, for-profit companies with **up to 3 employees**, non-profits, and evaluation, including commercial video.
- **Company License (paid)** is required for larger for-profit organizations. See [pricing](https://www.remotion.dev/docs/license/pricing).
- Not allowed: reselling or relicensing a modified Remotion.
- The license changes slightly in Remotion 5.0.

## Install

```bash
npx create-video@latest          # scaffolds a project with templates
# or, in an existing project:
npm i remotion @remotion/cli react react-dom
```

Rendering needs a Chromium build. Remotion downloads one by default; on locked-down machines pass an existing browser with `--browser-executable=/path/to/chromium`.

## Common Operations

```bash
npx remotion studio                                   # live preview in the browser
npx remotion render src/index.ts Reel916 out/reel.mp4 # render a composition to MP4
npx remotion still  src/index.ts Reel916 out/f.png --frame=50   # one frame, for QA
```

## Worked Example: Captioned 9:16 Reel From Static Ads

Turns finished static ads (from `ad-creative`) into a voiced, captioned Reel. Each voiceover line sets its slide's length, so pacing follows the script.

`src/beats.json` lists one beat per slide: the image, a voiceover file, the caption text and the voiceover length in seconds.

```json
[{"img": "ad-1.png", "audio": "vo1.wav", "text": "One studio for Veo, Kling, Sora, and more.", "seconds": 3.34}]
```

`src/Reel.tsx`:

```tsx
import {AbsoluteFill, Audio, Img, Sequence, interpolate, spring, staticFile, useCurrentFrame, useVideoConfig} from 'remotion';
import beats from './beats.json';

export const framesFor = (sec: number, fps: number) => Math.ceil((sec + 0.35) * fps);

const Beat: React.FC<{img: string; audio: string; text: string; len: number}> = ({img, audio, text, len}) => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const fade = interpolate(frame, [0, 6, len - 6, len], [0, 1, 1, 0], {extrapolateRight: 'clamp'});
  const push = interpolate(frame, [0, len], [1, 1.05]);          // slow push-in
  const cap = spring({frame: frame - 4, fps, config: {damping: 14}});
  return (
    <AbsoluteFill style={{opacity: fade, backgroundColor: '#050505'}}>
      {/* square ad centred on a blurred copy of itself */}
      <Img src={staticFile(img)} style={{position: 'absolute', width: '100%', height: '100%', objectFit: 'cover', filter: 'blur(40px) brightness(0.35)'}} />
      <Img src={staticFile(img)} style={{position: 'absolute', top: 300, width: 1080, height: 1080, transform: `scale(${push})`}} />
      <div style={{position: 'absolute', left: 60, right: 60, bottom: 230, textAlign: 'center', opacity: cap,
        transform: `translateY(${(1 - cap) * 40}px)`, fontFamily: 'Helvetica, Arial, sans-serif', fontWeight: 800,
        fontSize: 64, color: 'white', textShadow: '0 4px 24px rgba(0,0,0,0.9)'}}>{text}</div>
      <Audio src={staticFile(audio)} />
    </AbsoluteFill>
  );
};

export const Reel: React.FC = () => {
  const {fps} = useVideoConfig();
  let from = 0;
  return (
    <AbsoluteFill>
      {beats.map((b) => {
        const len = framesFor(b.seconds, fps);
        const seq = <Sequence key={b.img} from={from} durationInFrames={len}><Beat {...b} len={len} /></Sequence>;
        from += len;
        return seq;
      })}
    </AbsoluteFill>
  );
};
```

Register it in `src/Root.tsx` with `width={1080} height={1920} fps={30}` and `durationInFrames` set to the sum of `framesFor(...)`. The project's `tsconfig.json` needs `resolveJsonModule` so `beats.json` can be imported.

**Fixing baked-in copy without regenerating:** when an AI-generated ad has a wrong word in the image (an overclaim, "free" on a paid product), cover it with a box in the background colour and draw the corrected text in React. That's cheaper and more exact than another generation.

## Tested Results

Built and rendered on a 4-core Linux container (Remotion 4.0.548, React 19, system Chromium):

| Render | Output | Time |
|--------|--------|------|
| 9 s square ad: 3 slides with fades and push-ins, spring end card | 1080×1080 MP4, 1.9 MB | 42 s |
| 16.5 s 9:16 Reel: 4 slides, local voiceover per slide, captions | 1080×1920 MP4 + AAC, 3.8 MB | ~1.5 min |

QA with Claude Eyes (`claude-eyes.md`) caught a quiet voiceover: **-25.6 LUFS**, against about -14 LUFS expected on social. Normalizing each voice file before rendering fixed it to -15 LUFS:

```bash
ffmpeg -i vo1.wav -af loudnorm=I=-14:TP=-1.5:LRA=11 -ar 44100 vo1-norm.wav
```

## Pairs Well With

- **Voiceover:** ElevenLabs, or Local VoiceMode LLM (`local-voicemode-llm.md`) for free draft voices.
- **QA:** Claude Eyes (`eyes dna`) for cut pacing, caption position and loudness before publishing.
- **Source visuals:** Open Higgsfield AI (`open-higgsfield-ai.md`) or any image model.
- **HTML instead of React:** Hyperframes (`hyperframes.md`).
