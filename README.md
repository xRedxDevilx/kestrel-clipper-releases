# Kestrel Clipper

**Hours of streams. Moments worth sharing.** Find candidates from live streams and supported videos, then turn selected moments into vertical shorts with captions, layouts and your branding. Built for Windows, across gaming, chatting and other stream content.

### [Download for Windows](https://github.com/xRedxDevilx/kestrel-clipper-releases/releases/latest)

**Everything to get started:** [Setup](docs/SETUP.md) · [Manual](docs/MANUAL.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Release files and checksums](https://github.com/xRedxDevilx/kestrel-clipper-releases/releases/latest). The release also includes a downloadable guides ZIP and third-party notices.

The app download needs no card. It includes **30 days of evaluation from your first processed clip**, including skipped candidates; unused access ends 30 days after its first check. Continuing after expiry requires a paid licence, available for **£15/year** through [Whop](https://whop.com/kestrel-clipper/kestrel-clipper-43/). No automatic charge is created by downloading the app. Saved clips stay on disk. Whop purchases renew annually unless cancelled; checkout shows taxes and renewal terms.

## Installing on Windows

Windows may show **“Windows protected your PC”** and **Unknown publisher** for this installer. Read the [illustrated installation guide](docs/WINDOWS-INSTALL.md) before continuing: check the official source and release checksum first. Stop if malware is reported, details differ or you are unsure. Keep Windows protection enabled.

**Which download?** Choose the **Windows Setup .exe** under release assets. GitHub's **Source code** ZIP/tar.gz archives contain this public documentation repository, not the private Kestrel application source.

## What it does

| Feature | Workflow |
| --- | --- |
| Streamers | Add Twitch, YouTube or Kick channels. See live status and detected activity, watch a stream, and choose which channels to record. |
| Live clips | Detect candidate moments using stream signals and optional AI analysis. Capture a moment yourself with **Clip now** while recording. |
| VODs and Hot clips | Scan supported video links, or discover recent Twitch clips and send selected candidates through the short-making workflow. |
| Review and editing | Preview clips, approve or reject them, adjust individual edits, and get a **Post kit** with the file and copy. |
| Edit style | Choose layouts, captions, hooks, branding and a custom end card. Preview before using a style on future clips. |
| Reel ideas and B-roll | Collect ideas and silent supporting footage. Review narration, shot choices and order in a saved draft before rendering a reel. Manual B-roll capture is available from **Watch stream**. |
| Campaigns | Import available details from a campaign link or pasted brief, complete missing fields, and track posts and submission deadlines. |
| Publishing and Trends | Export manually, or configure connected delivery with approval or automatic modes. Track the data recorded in your app. |

### New in 1.5.6

The Afterglow workspace adds a personal greeting, clearer next actions, Activity for jobs and failures, simpler Review actions, and batch review/scheduling. Campaign imports distinguish public details from joined rules. Clip selection respects your thresholds, suppresses overlapping moments in a VOD scan and flags cuts needing review. AI availability is shown separately from saved credentials, and narrated reels can use validated word timings from the voice service. See the [setup guide](docs/SETUP.md) and [manual](docs/MANUAL.md).

Webhook receiver acceptance is shown separately from public posting; native Postiz and ClipsAI integrations are not included.

### Workspace examples

Actual 1.5.0 UI with owned demonstration footage and simulated streamer states. Review defaults to score cards; Focus view remains optional.

![Review score cards](docs/assets/workspace/review.jpg)

![Streamer controls](docs/assets/workspace/streamers.jpg)

![Publishing calendar](docs/assets/workspace/calendar.jpg)

## Start with one stream

1. Install the latest Windows installer from the release link above.
2. Keep **Publishing off** for your first test. Add a channel in **Streamers**.
3. Choose a channel that is live and start clipping it. Wait for recording to become active.
4. Use **Watch stream → Clip now**, then check processing and **Review**. A new recording needs enough footage before a clip can be made.
5. Watch the whole result, check captions and framing, then download or use its Post kit.

Follow the **[setup guide](docs/SETUP.md)** for the first run, or the **[full manual](docs/MANUAL.md)** for every page and the reel draft workflow.

## Requirements and costs

- Windows 10 or 11, 64-bit, with space for recordings and generated media. Allow at least 10 GB for an initial test; ongoing use can need substantially more.
- Your PC must stay awake and online during live recording. Pausing capture or sleeping the PC leaves a gap that cannot be recovered from the live buffer.
- An NVIDIA GPU can accelerate supported speech processing when the optional components are installed. Speed depends on the task and hardware.
- Cloud AI is optional and billed separately by your chosen provider. Without a cloud key, detection and available local analysis have different capabilities; local results may be less accurate.
- Optional publishing services may have their own fees and account requirements.

Recording and editing run on your PC. Cloud AI sends selected frames and transcripts to the chosen provider; online voice services receive narration text. Publishing uploads media to connected services and platforms. Review results and campaign rules before posting, and use footage you have permission to share. Reach, earnings and platform acceptance are not guaranteed.

## Help and updates

- [Setup guide](docs/SETUP.md)
- [Full manual](docs/MANUAL.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Report a problem](https://github.com/xRedxDevilx/kestrel-clipper-releases/issues). Include the app version, what you expected, and what happened. **Settings → Download diagnostics** creates a support archive with credentials filtered out; review its contents before sharing.

Use **Settings → Check for updates** to check immediately. Updates keep your saved clips, channels and settings. Check the displayed version after installation; see the manual if an old dashboard window remains open.

This repository contains public downloads and guides. The application source is not public.

