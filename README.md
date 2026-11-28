# Gesture Booth

Animal face filters you control with your hands, running entirely in the browser.

| Gesture | What happens |
|---|---|
| 1 finger up | Turtle filter |
| 2 fingers up | Monkey filter |
| 3 fingers up | Cat filter |
| 4 fingers up | Bunny filter |
| Draw circles with a fingertip | Drum hits + orange sparkles. Faster circles = faster, louder, higher drums |
| Pinch thumb + index finger | Meow |

Keys `0`–`4` (or the buttons at the bottom) also switch filters. "Save photo" downloads a PNG.

Face and hand tracking uses [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker). Video never leaves the device.


## Troubleshooting

- **Nothing happens after Start:** allow camera permission in the browser's address-bar prompt.
- **Filter flickers or won't change:** use brighter light and keep your hand about an arm's length away with fingers clearly separated.
- **No sound:** check the device isn't muted. Sound starts after you press Start camera.
- **Slow on older phones:** close other tabs; the app falls back to CPU tracking if GPU isn't available.
