# Call Check

Record a short clip of your camera and microphone and play back how you actually look and sound to people on a Teams, Zoom or Meet call.

**Open it:** https://granterogers.github.io/online_video_audio_test/

## What it does

- Pick your camera, microphone, playback speaker and resolution.
- Pick a Teams bandwidth tier: Minimum (150 kbps, up to 240p), Recommended 1:1 (1,500 kbps), Recommended meeting (2,500 kbps) or Best performance (4,000 kbps). Figures are Microsoft's published upload requirements ([source](https://learn.microsoft.com/en-us/microsoftteams/prepare-network)). The clip goes through the browser's real-time call engine (WebRTC) at that bitrate.
- Turn noise suppression, echo cancellation and auto gain on or off.
- Set the test length (5 s to 10 min).
- **Live monitor:** hear and see yourself continuously through the chosen Teams tier, with an adjustable 0-4 s delay (Edge/Chrome). Wear headphones.
- Recording waits for the call to warm up first: a call starts at low resolution and steps up over the first 30-45 s, so the clip shows the steady state (you can skip it).
- Live meter shows your mic level and room background noise.
- Play back "what they see & hear" against your original input at the same moment, or download either clip.

Everything runs in your browser; nothing is uploaded. Works best in Edge or Chrome.

## Accuracy

- **Exact:** your mic, room noise, echo and camera are captured from the same devices any call app uses.
- **Close:** compression is a real live-call encoder at Microsoft's published bitrates, but not Teams' own codec.
- **Not reproduced:** Teams' AI noise suppression, packet loss and freezes on real networks, and the smaller video Teams sends to gallery tiles.
- For ground truth, use Teams > Settings > Devices > Make a test call (audio), or join your own meeting from a phone (video).