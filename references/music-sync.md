# Music Sync

Aligning scene cuts to musical bars makes a video feel like it was *cut to* the music, not laid over it.

## Frame math (30fps)

```
Frames per bar = (60 / BPM) × 4 beats × 30fps
Frames per phrase = Frames per bar × 4 bars
```

| BPM | First bar boundary (frames) | First phrase boundary (frames) | Vibe |
|---|---|---|---|
| 90 | 80 | 320 | Calm, deliberate |
| 110 | 65 | 261 | Comfortable, mid-energy |
| 120 | 60 | 240 | Energetic standard |
| 128 | 56 | 225 | Dance/upbeat |
| 140 | 51 | 206 | Driving, aggressive |

The starter exports `FRAMES_PER_BAR` and `FRAMES_PER_PHRASE` from `tokens.ts` as spacing estimates. Use absolute boundaries for cuts when a bar spans a fractional number of frames.

## Trimming silent intro

Most tracks have 1-3 seconds of dead air or a count-in before the first downbeat. Use `Audio startFrom` to trim so the first downbeat = video frame 0.

```tsx
<Audio
  src={staticFile("track.mp3")}
  startFrom={52}  // trim 52 frames = 1.73s
/>
```

How to find the right `startFrom`:
1. Drop track in `public/`
2. Add `<Audio>` at root with `startFrom={0}`
3. Scrub Remotion timeline, find frame where first downbeat hits
4. Set `startFrom` to that frame

## Snap scene cuts to bars

Number the first downbeat 0 after trimming. For a constant-tempo track in 4/4, convert each absolute bar boundary into a frame, then round once. Read the FPS from the composition. If the first downbeat is intentionally delayed, add its timeline frame.

```ts
const barBoundary = (bar: number, bpm: number, fps: number, firstDownbeat = 0) =>
  firstDownbeat + Math.round((bar * 4 * 60 * fps) / bpm);
```

At 128 BPM and 30 fps, one bar is 56.25 frames. The first phrase lands at frame 225, and bar 24 lands at frame 1350. Repeating a fixed 56-frame bar puts those cuts at 224 and 1344, six frames early by bar 24. Use the difference between consecutive boundaries for each shot's frame duration. If the recording changes tempo or has uneven downbeats, mark their actual timestamps in the timeline.

Place scene Sequences so their `from + durationInFrames` lands on (or within 4-6 frames of) a bar boundary. The 4-6 frame tolerance is masked by the 8-frame scene crossfade.

## Phrase-level cuts (bigger transitions)

For major narrative shifts (problem→solution, demo→payoff), cut on **phrase** boundaries with `barBoundary(4 * phrase, bpm, fps)`. The audience feels these as natural breath points.

## What "music-aware" doesn't mean

- ❌ Animating to every kick drum — over-cutting, distracting
- ❌ Synchronizing word reveals to lyrics — too fiddly, breaks if music changes
- ✅ Major scene cuts on bars
- ✅ Word stagger feels rhythmic at the chosen BPM (~2-3 words per bar)
