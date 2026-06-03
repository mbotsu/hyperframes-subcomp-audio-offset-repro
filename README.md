# hyperframes — sub-composition `<audio>` ignores parent timeline offset in preview

Minimal reproduction.

`index.html` places two sub-compositions on the root timeline:

- `slide-1` at `data-start="0"`
- `slide-2` at `data-start="10"`

Each sub-composition contains an `<audio data-start="0">` (a plain sine tone:
440Hz for slide-1, 880Hz for slide-2, generated with ffmpeg — no other assets).

## Expected

During full-timeline `preview`, slide-1's tone (440Hz) plays at t=0, then
slide-2's tone (880Hz) plays at t=10. They do **not** overlap.

## Actual (>= 0.5.4, incl. latest 0.6.69)

Both tones start together near t=0 — slide-2's audio ignores its placement
offset on the root timeline. Audio overlaps / stutters.

## Bisection

```
npm run dev:good   # 0.5.3 -> correct (sequenced)
npm run dev:bad    # 0.5.4 -> broken (simultaneous)
npm run dev        # latest (0.6.69) -> broken
```

`render` (mp4 output) is correct on all versions — the bug is preview-only.

Regression boundary is exactly 0.5.3 -> 0.5.4, whose release notes include
`feat(runtime): single-clock transport` (#671), which added the WebAudio
scheduling path used by preview.
