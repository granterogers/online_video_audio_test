<div align="center">

# Call Check

**See and hear yourself the way people on your Teams, Zoom or Webex call do.**

[**▶ Open Call Check**](https://granterogers.github.io/online_video_audio_test/)

Runs entirely in your browser · nothing you record is uploaded · no install · best in Edge or Chrome

<img src="docs/hero.jpg" alt="Call Check showing your own camera next to what the other side of a Teams Minimum call receives" width="100%">

</div>

## Why

You never hear your own mic, and you never see your camera after a call app has squeezed it down to fit your connection.
Background noise you've tuned out, a mic that distorts when you laugh, a Bluetooth headset dropping into hands-free mode:
everyone else on the call notices before you do. Call Check sends your camera and mic through the same kind of
real-time call engine the apps use, at the bandwidth the vendors publish, and lets you watch the result back.

## Use it in four steps

1. **Input settings:** start here. The red **Turn on camera & mic** button turns green once they're on. Pick the
   camera, microphone, speaker and resolution you'll use on calls. The resolution list only offers sizes your camera
   can actually give (up to 1080p, the most any of the apps sends) and marks the one it's sending now. A line
   underneath shows the camera's largest size and its frame rate. Once the camera is on, this folds down to one line
   naming your devices and resolution; click it to change them.
2. **Call:** pick the app from the Teams, Zoom, Webex or Phone tabs, then its bandwidth tier and the network quality.
   That app's audio processing sits right underneath, with a one-line note on what the app does to your voice by default.
3. **Record** a test from 15 seconds to 10 minutes. A REC light shows while it runs.
4. **Watch back** what they saw and heard, and flip to your original input at the same moment to compare.

<img src="docs/overview.jpg" alt="The Call Check screen: input settings, call and a large live view on the left, the Diagnostics panel on the right" width="100%">

On a laptop or desktop the whole page fits the window, with no scrolling. The steps run down the left, and the live
view takes whatever room is left, staying 16:9. Watch back takes the live view's place once you've recorded, with a
button to go back. On the right, the **Diagnostics** panel shows how you're coming across right now, one row per
reading, each with a green, amber or red dot: lighting, framing, mic level, background noise, upload, download, round
trip, jitter, round trip to callers in six regions, and speaker echo. Its heading counts anything that needs fixing.
On a short laptop screen, warnings are trimmed to two lines (hover for the full text) so the panel still fits without
scrolling. On a narrower screen Diagnostics moves under the live view, and on a phone everything stacks.

Each section has its own colour so you can find it at a glance: input settings are cyan, the call is violet, live view
and watch back are blue, and Diagnostics is yellow. The numbered steps in the header use the same colours.

Your own preview isn't mirrored, so you see what the other side sees. Turn on **Mirror my view** if you prefer the
mirror image; it only changes your preview, never what's sent.

## What it does

### Watch back exactly what they got

<img src="docs/playback.jpg" alt="Playback with an A/B switch between what the other side got and your original input" width="100%">

Just the clip, large. One click switches between the call version and your original camera and mic at the same point
in the clip, and either one can be downloaded. A note appears under the player only if something went wrong in the
recording itself, such as your mic clipping.

### Real vendor bandwidth tiers

Every preset uses only figures the vendor publishes for your upload. Where a vendor publishes no figure, no limit is applied.

| App | Tiers | Source |
|---|---|---|
| Microsoft Teams | Minimum 150 kbps (up to 240p) · Recommended 1:1 1,500 kbps · Recommended meeting 2,500 kbps · Best performance 4,000 kbps | [Microsoft](https://learn.microsoft.com/en-us/microsoftteams/prepare-network) |
| Zoom | 600 kbps to 3.8 Mbps, from "high quality" to 1080p, 1:1 and group · audio 60 kbps | [Zoom](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0060748) |
| Cisco Webex | 500 kbps · 1.5 Mbps · 3 Mbps | [Webex](https://help.webex.com/en-us/article/WBX22158) |
| Phone dial-in | Telephone band 300–3,400 Hz, audio only | [ITU-T G.711](https://www.itu.int/rec/T-REC-G.711) |

Google Meet, FaceTime and Slack publish no bandwidth figures, so they have no presets.

### Simulate a bad connection

Add packet loss and jitter on top of the bandwidth limit (Edge and Chrome):

- **Teams "good" limit:** 5% loss, 30 ms jitter, the edge of what Microsoft's real-time analytics counts as good ([source](https://learn.microsoft.com/en-us/microsoftteams/use-real-time-telemetry-to-troubleshoot-poor-meeting-quality)).
- **Teams "poor" line:** 10% loss, 30 ms jitter, where Microsoft's Call Quality Dashboard starts classing audio as poor ([source](https://learn.microsoft.com/en-us/microsoftteams/stream-classification-in-call-quality-dashboard)).

Audio packets are dropped at exactly the stated rate, at random positions (one in every 10 for 10%), and every packet
gets a random delay. Video gets the delay only.

### Live monitor

Hear and see yourself continuously through the chosen tier, with an adjustable 0–4 s delay so you can talk and then
listen. Wear headphones. If sound from your headphones or speakers starts leaking back into the mic (a feedback loop,
heard as blips or repeating echoes), a message flags it and offers to stop monitoring.

### Mic and room checks

- Live meters show your mic level for the left and right channels separately, graded green to amber to red as you
  get loud, with a marker for the room's background noise. A mono mic shows the same level on both and says so.
- The mic level dot is green while sound is coming in, amber if nothing has come in for 6 seconds, and red while clipping.
- The background noise is rated from quiet room (green) to noisy room (red).
- Warnings appear only when there's a problem: your mic **clipping** (distorting at its maximum level), a voice that's
  **hard to pick out** from the background, or a Bluetooth headset mic in **hands-free mode**.
- Noise suppression, echo cancellation and auto gain can each be turned off to hear what your room really sounds like.
- The switches sit with the app you picked, and a note beside them (click **More** for the full text) says what that app does to your voice by default, from its own help pages:
  Teams sets noise suppression to Auto ([Microsoft](https://support.microsoft.com/en-us/office/reduce-background-noise-in-teams-meetings-1a9c6819-137d-4b3b-a1c8-4ab20b234c0d)),
  Zoom sets background noise suppression to Auto ([Zoom](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0059985)),
  and Webex Smart Audio defaults to Noise removal ([Webex](https://help.webex.com/en-us/article/3jqfrs)).
  All three have it on by default, so the switches start on.

### Your real connection, checked automatically

As soon as the page opens, Call Check measures your actual upload, download, round trip and jitter in the background (idle, and while uploading, which is what a
call does) with Cloudflare's open-source speed test engine. The Diagnostics panel gives one verdict for the tier you picked
(good, unsteady, slow round trip, or too slow for this tier), and a dot on each reading:

- **Upload:** green if it carries the tier's published figure, red if not (the app would drop to lower quality than this test shows).
- **Download:** green if it's at least the same figure, amber if not.
- **Round trip and jitter:** green within Microsoft's limits for a good call (500 ms and 30 ms), amber over them.

Next to the tier picker, a small badge says whether your upload fits that tier.

Your connection is then rechecked every 60 seconds while the page is open, so the dots follow your network as it
changes. The first test moves about 40 MB; each recheck moves about 8 MB, enough to tell whether you can carry tiers of
0.15 to 4 Mbps. Rechecks wait while you're recording or the tab is in the background. Click **Test again** to run a
full test at any time.

Test data goes to speed.cloudflare.com; the results summary the engine would normally post back to Cloudflare is
switched off. Latency and jitter are measured over the web rather than the apps' own media servers, so treat them as a guide.

**Which server?** speed.cloudflare.com always answers from Cloudflare's site nearest you, and there's no way to pick
another from a browser. That's the right one to test against: Teams, Zoom and Webex also send your audio and video to
their nearest server first, and carry it the rest of the way on their own networks. The line next to **Test again**
names the site that was used (for example "Server: London, GB"). If it's in another country, you're probably on a VPN.

### Round trip to callers in other regions

Talking to someone far away adds delay rather than lowering your speed. After each connection test, Call Check times
a few tiny requests (a few hundred bytes each) to public health-check addresses AWS runs in six regions: US East
(Virginia), US West (Oregon), Europe (Frankfurt), India (Mumbai), Hong Kong and Australia (Sydney). It shows the
fastest round trip to each, in milliseconds. The first request to each region is ignored because it also sets up the
connection. Hong Kong is the nearest region reachable from outside mainland China; inside China, the apps run
separate networks and results depend on the national firewall, so no figure here can stand in for that.

The dots use [ITU-T G.114](https://www.itu.int/rec/T-REC-G.114), which says one-way delay up to 150 ms is fine for
conversation and up to 400 ms is usable. So a round trip up to 300 ms is green, up to 800 ms amber, and more than that
red: expect people to talk over each other. The figure covers the network only, from you to that region; the other
person's own connection and the app's processing add a little more.

### Speaker echo test

For calls without headphones. Call Check plays short beeps at three pitches through your chosen speaker and listens
with your mic, using the noise suppression, echo cancellation and auto gain you've chosen, just as a call app would.
It reports how far the beeps come back above your room's own background at those pitches: under 3 dB is no echo,
3–12 dB a faint echo, and more than that means people will hear themselves back. These are rules of thumb, not vendor
figures. The tips tell you what to change: headphones, speaker volume, mic position, or turning echo cancellation on.
The **Test** button on the Speaker echo row works at any time: it turns your mic on if it's off and stops the live
monitor first. You can stop the test at any point.

### Lighting and framing check

While your camera is on, Call Check finds your face and measures the light on it twice a second, and a blue box
follows your face on your own preview. It flags, in plain words, only what needs fixing:

- **Lighting:** too dark, backlit (a bright window behind you darkening your face), washed out, or the camera showing nothing at all (privacy shutter).
- **Framing:** head cut off, too close, too far away, off to one side, or sitting low with lots of space above your head.

The face finder is Google's MediaPipe face detector. It downloads once and then runs inside the page, so your picture
never leaves your browser. The thresholds are photography rules of thumb for webcam video, not vendor figures (no call
app publishes any).

### Works on your phone too

<img src="docs/mobile.jpg" alt="Call Check on a phone" width="300">

## Accuracy

- **Exact:** your mic, room noise, echo and camera are captured from the same devices any call app uses.
- **Close:** compression is a real live-call encoder (WebRTC) at the vendors' published bitrates, but not each app's own codec.
- **The network simulation is a worst case for its loss rate:** losses are spread evenly, and the dropped audio is not recovered by redundancy (FEC), which real apps use to hide some loss. Real networks lose packets in bursts. Video packet loss and freezes are not simulated.
- **Audio processing is the browser's, not the app's:** every preset uses the browser's built-in noise suppression, echo
  cancellation and auto gain. Being on matches each app's default, but Teams', Zoom's and Webex's own suppressors work differently
  and may remove noise the browser's leaves in.
- **Not reproduced:** video freezes on real networks, and the smaller video Teams sends to gallery tiles.
- Like a real call, the first ~30 s start at lower resolution and step up as the connection proves itself.
- For ground truth, use Teams > Settings > Devices > Make a test call (audio), or join your own meeting from a phone (video).

## How it works

Everything happens inside one page. Your camera and mic feed a WebRTC connection that loops back inside the browser:
one side encodes and sends exactly as a call app's sender would, capped with `RTCRtpSender.setParameters` (bitrate,
frame rate, resolution), and the other side receives, decodes and plays it. Packet loss and jitter are applied between
the network and the decoder with encoded insertable streams, so the browser's own jitter buffer and loss concealment
react as they would on a real call. The live monitor's delay uses `RTCRtpReceiver.jitterBufferTarget`, which keeps
sound and picture in sync. Recordings are WebM, made with `MediaRecorder`, and never leave your machine.

## Credits

Screenshots use a stand-in camera made from a photo by [Vitaly Gariev](https://unsplash.com/@silverkblack) on
[Unsplash](https://unsplash.com/photos/man-sitting-at-a-desk-with-a-laptop-1QoiJPuBuFg).
