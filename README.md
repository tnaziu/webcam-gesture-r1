# gesture_booth
 
Hand-controlled camera filters and sounds that run entirely in the browser. Your hand is tracked with sparkles the whole time.
 
| Fingers up | What happens |
|---|---|
| 1 | Cat filter |
| 2 | Monkey filter |
| 3 | Meow |
| 4 | Sparkle sound |
| 5 (open hand, thumb out) | Drums |
 
- The cat or monkey filter stays on until you switch it. Make a fist or lower your hand to stop a sound.
- Sounds repeat while you hold the gesture.
- The thumb only counts for 5, so spread your thumb out for drums.
- The bottom row is clickable: 0 clears the filter, 1 and 2 pick a filter, 3 to 5 preview the sounds. Keys `0`-`5` do the same.
- `save.png` downloads the current frame.
Face and hand tracking uses [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker). Video never leaves the device.
