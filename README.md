# Call Check

Record a short clip of your camera and microphone and play back how you actually look and sound to people on a Teams, Zoom or Meet call.

**Open it:** https://granterogers.github.io/online_video_audio_test/

## What it does

- Pick your camera, microphone, playback speaker and resolution.
- Pick an app and bandwidth tier. Every preset uses only figures the vendor publishes (your upload): **Microsoft Teams** (Minimum 150 kbps up to 240p, Recommended 1:1 1,500 kbps, Recommended meeting 2,500 kbps, Best performance 4,000 kbps; [source](https://learn.microsoft.com/en-us/microsoftteams/prepare-network)), **Zoom** (600 kbps to 3.8 Mbps, audio 60 kbps; [source](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0060748)), **Cisco Webex** (500 kbps / 1.5 Mbps / 3 Mbps; [source](https://help.webex.com/en-us/article/WBX22158)), and **Phone dial-in** (telephone band 300-3,400 Hz, ITU-T G.711, audio only). Where a vendor publishes no figure (Webex audio, Zoom and Webex frame rate), no limit is applied. Google Meet, FaceTime and Slack publish no bandwidth figures, so they have no presets. The clip goes through the browser's real-time call engine (WebRTC) at that bitrate.
- **Network quality** (Edge/Chrome): add packet loss and jitter on top of the bandwidth limit. "Teams good limit" (5% loss, 30 ms jitter) is the edge of what Microsoft's real-time analytics calls good ([source](https://learn.microsoft.com/en-us/microsoftteams/use-real-time-telemetry-to-troubleshoot-poor-meeting-quality)); "Teams poor line" (10% loss, 30 ms jitter) is where Microsoft's Call Quality Dashboard starts classing audio as poor ([source](https://learn.microsoft.com/en-us/microsoftteams/stream-classification-in-call-quality-dashboard)). Audio packets are dropped at exactly the stated rate, at random positions (one in every 10 for 10%), and each gets a random delay; video gets the delay only. The playback summary shows the loss and jitter actually measured during your clip.
- Turn noise suppression, echo cancellation and auto gain on or off.
- Set the test length (5 s to 10 min).
- **Live monitor:** hear and see yourself continuously through the chosen Teams tier, with an adjustable 0-4 s delay (Edge/Chrome). Wear headphones. If the monitor's playback starts leaking back into the mic (a feedback loop, heard as blips or repeating echoes), a message flags it and offers to stop monitoring (checked at delays of 0.5 s and up).
- Recording starts the moment you press Record, with a red REC light on screen. Like a real call, the first ~30 s start at lower resolution and step up.
- Live meter shows your mic level and room background noise.
- **Mic warnings**, shown only when there's a problem: clipping (your voice hitting the mic's maximum and distorting), a voice that's hard to pick out from the background, and a Bluetooth headset mic in hands-free mode.
- Play back "what they see & hear" against your original input at the same moment, or download either clip.

Everything runs in your browser; nothing is uploaded. Works best in Edge or Chrome.

## Accuracy

- **Exact:** your mic, room noise, echo and camera are captured from the same devices any call app uses.
- **Close:** compression is a real live-call encoder at Microsoft's published bitrates, but not Teams' own codec.
- **Network simulation is a worst case for its loss rate:** losses are spread evenly, and the dropped audio is not recovered by redundancy (FEC), which real apps use to hide some loss. Real networks lose packets in bursts. Video packet loss and freezes are not simulated.
- **Not reproduced:** Teams' AI noise suppression, video freezes on real networks, and the smaller video Teams sends to gallery tiles.
- For ground truth, use Teams > Settings > Devices > Make a test call (audio), or join your own meeting from a phone (video).