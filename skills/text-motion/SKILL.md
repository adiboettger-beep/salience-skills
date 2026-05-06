---
name: text-motion
description: Generate a Salience-branded word-by-word text reveal motion graphic in Remotion. One word per line, crash zoom, top-to-bottom camera follow, organic connecting lines.
metadata:
  tags: remotion, motion graphics, text, animation, salience
---

## What this skill does

Takes a sentence or phrase and produces a ready-to-render Remotion composition using the finalized TextMotion template. Writes directly to the Motion Graphics project and opens Studio.

## How to invoke

User writes: `/text-motion "Your sentence here."`

Optional overrides the user can specify:
- `speed: fast | normal | slow` (default: normal)
- `zoom: <number>` (default: 2.0)
- `fontSize: <number>` (default: 148)

---

## Step-by-step instructions

### 1. Parse the input

Split the input sentence into individual words. Each word becomes one line. Punctuation stays attached to its word (e.g. `"text."` stays as `"text."`).

Example: `"This is a sample text."` → `["This", "is", "a", "sample", "text."]`

### 2. Calculate word positions

- Canvas is **1080 × 1920**
- All words are centred vertically on their line (`translate(-50%, -50%)`)
- **Vertical spacing**: 220px between each word
- **Start Y**: position the group so it's roughly centred in the canvas. Formula:
  ```
  totalHeight = (wordCount - 1) * 220
  startY = (1920 - totalHeight) / 2
  ```
- **Horizontal X**: alternate slightly left/right of centre for a natural weaving feel. Use this pattern offset from 540 (centre):
  - Word 0: +0
  - Word 1: −70
  - Word 2: +60
  - Word 3: −40
  - Word 4: +50
  - Word 5: −60
  - … repeat the pattern, capping at ±80 max

- **Frame timing (t)** — the frame each word pops in:
  - `normal` speed: word 0 at frame 5, then +19 frames per subsequent word
  - `fast` speed: halve all t values
  - `slow` speed: double all t values

### 3. Calculate bezier connecting lines

For each pair of adjacent words i → i+1, create a cubic bezier path:

```
M {wx_i} {wy_i} C {cx1} {cy1}, {cx2} {cy2}, {wx_next} {wy_next}
```

Control points formula:
- `cx1 = wx_i + (wx_next - wx_i) * 0.3 + 15`  (slight organic offset)
- `cy1 = wy_i + (wy_next - wy_i) * 0.4`
- `cx2 = wx_i + (wx_next - wx_i) * 0.7 - 15`
- `cy2 = wy_i + (wy_next - wy_i) * 0.6`

`fadeAt` for each line = `t` of the destination word.

### 4. Calculate total duration

```
lastWordFrame = t of final word
totalFrames = lastWordFrame + 40   (hold after last word)
```

### 5. Write the files

**Write `src/Composition.tsx`** — use exactly this template, substituting the computed WORDS array, LINES array, and any overrides:

```tsx
import React from 'react';
import {
  AbsoluteFill,
  Easing,
  interpolate,
  spring,
  useCurrentFrame,
  useVideoConfig,
} from 'remotion';
import { CameraMotionBlur } from '@remotion/motion-blur';

const BG_TOP    = '#ede0c8';
const BG_MID    = '#ccb898';
const BG_BOTTOM = '#b09878';

const WORDS = [
  /* GENERATED — one entry per word */
];

const LINES = [
  /* GENERATED — one entry per word pair */
];

const ZOOM    = 2.0;   /* override if user specified */
const CX      = 540;
const CY      = 960;
const CAM_CFG = { damping: 36, stiffness: 70 };

export const MyComposition = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const camScale = interpolate(frame, [0, 9], [0.7, ZOOM], {
    easing: Easing.out(Easing.cubic),
    extrapolateRight: 'clamp',
  });

  const targets = WORDS.map(w => ({
    x: (CX - w.wx) * (ZOOM - 1),
    y: (CY - w.wy) * (ZOOM - 1),
  }));

  let camX = 0;
  let camY = 0;
  for (let i = 0; i < WORDS.length; i++) {
    const prevX = i === 0 ? 0 : targets[i - 1].x;
    const prevY = i === 0 ? 0 : targets[i - 1].y;
    const s = spring({ frame: frame - WORDS[i].t, fps, config: CAM_CFG, durationInFrames: 35 });
    camX += s * (targets[i].x - prevX);
    camY += s * (targets[i].y - prevY);
  }

  const t = frame / fps;
  const rotX = Math.sin(t * 1.10) * 5.5 + Math.sin(t * 0.43) * 3.0
             + Math.sin(t * 1.87) * 2.0 + Math.cos(t * 2.31) * 1.5;
  const rotY = Math.cos(t * 0.85) * 8.0 + Math.cos(t * 0.37) * 3.5
             + Math.sin(t * 1.54) * 2.5 + Math.sin(t * 2.19) * 1.5;
  const rotZ = Math.sin(t * 0.61) * 1.8 + Math.cos(t * 1.43) * 1.0;

  return (
    <AbsoluteFill style={{ overflow: 'hidden' }}>
      <AbsoluteFill style={{
        background: `radial-gradient(ellipse at 50% 45%, ${BG_TOP} 0%, ${BG_MID} 50%, ${BG_BOTTOM} 100%)`,
      }} />
      <AbsoluteFill style={{ perspective: 900, perspectiveOrigin: '50% 50%' }}>
        <CameraMotionBlur shutterAngle={180} samples={16}>
          <AbsoluteFill style={{
            transformStyle: 'preserve-3d',
            transform: `translateX(${camX}px) translateY(${camY}px) scale(${camScale}) rotateX(${rotX}deg) rotateY(${rotY}deg) rotateZ(${rotZ}deg)`,
          }}>
            <svg style={{ position: 'absolute', left: 0, top: 0, width: 1080, height: 1920, overflow: 'visible' }}>
              {LINES.map((line, i) => {
                const op = interpolate(frame - line.fadeAt, [0, 50], [0, 0.4], {
                  easing: Easing.out(Easing.cubic),
                  extrapolateLeft: 'clamp', extrapolateRight: 'clamp',
                });
                return (
                  <path key={i} d={line.d} stroke="white" strokeWidth={2} fill="none"
                    opacity={op} strokeLinecap="round" />
                );
              })}
            </svg>
            {WORDS.map((w) => {
              const elapsed = frame - w.t;
              const opacity = interpolate(elapsed, [0, 50], [0, 1], {
                easing: Easing.out(Easing.cubic),
                extrapolateLeft: 'clamp', extrapolateRight: 'clamp',
              });
              const ps = spring({ frame: elapsed, fps, config: { damping: 40, stiffness: 60 }, durationInFrames: 40 });
              const scale = interpolate(ps, [0, 1], [0.94, 1]);
              return (
                <div key={w.text} style={{
                  position: 'absolute',
                  left: w.wx, top: w.wy,
                  transform: `translate(-50%, -50%) scale(${scale})`,
                  opacity,
                  fontSize: 148,   /* override if user specified */
                  fontWeight: 800,
                  color: '#ffffff',
                  fontFamily: "'Helvetica Neue', 'Arial Black', Arial, sans-serif",
                  letterSpacing: '-0.04em',
                  lineHeight: 1,
                  whiteSpace: 'nowrap',
                  textShadow: 'none',
                }}>
                  {w.text}
                </div>
              );
            })}
          </AbsoluteFill>
        </CameraMotionBlur>
      </AbsoluteFill>
    </AbsoluteFill>
  );
};
```

**Write `src/Root.tsx`** — substitute the computed `totalFrames`:

```tsx
import "./index.css";
import React from "react";
import { Composition } from "remotion";
import { MyComposition } from "./Composition";

export const RemotionRoot: React.FC = () => {
  return (
    <>
      <Composition
        id="MyComp"
        component={MyComposition}
        durationInFrames={/* GENERATED totalFrames */}
        fps={30}
        width={1080}
        height={1920}
      />
    </>
  );
};
```

### 6. Open Studio

After writing both files, run:

```
Set-Location "f:\#Salience\Content\Salience Content\Assets\Motion Graphics"
Start-Process "cmd.exe" -ArgumentList "/c npx remotion studio" -WindowStyle Normal
```

Then tell the user Studio is opening at http://localhost:3000 and show them the computed word list and timings so they can verify.

---

## Non-negotiable technical rules (never skip)

These were hard-won during development — violating them causes visible artefacts:

1. **Background outside the 3D world** — the gradient `AbsoluteFill` must sit before and outside the `perspective` container. Putting it inside causes moiré.
2. **CameraMotionBlur wraps the single moving child** — `shutterAngle={180} samples={16}`. Never lower.
3. **4-wave irrational-frequency rotation** — the exact frequency values (1.10, 0.43, 1.87, 2.31 etc.) prevent perceptible still moments. Do not simplify to fewer waves.
4. **Sum-of-spring-deltas for camera tracking** — loop over WORDS accumulating spring deltas. Do not use a single interpolate across all positions.
5. **No textShadow** — any shadow with blur on white text over beige creates a visible blob artefact. Keep it `'none'`.
6. **Resolution always 1080 × 1920** — vertical, portrait, for Instagram Reels / TikTok.
