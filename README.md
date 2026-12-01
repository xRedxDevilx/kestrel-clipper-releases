# Kestrel Clipper

**Hours of streams. Moments worth sharing.** Find candidates from live streams and supported videos, then turn selected moments into vertical shorts with captions, layouts and your branding. Built for Windows, across gaming, chatting and other stream content.

### [Download for Windows](https://github.com/xRedxDevilx/kestrel-clipper-releases/releases/latest)

Try it free for **7 days, with no card for the app download**. The trial starts with the first processed clip, including skipped candidates. Unused trial access expires 21 days after its first check. A paid licence is needed to continue clipping after expiry; saved clips remain on disk. Buying access through [Whop](https://whop.com/kestrel-clipper/kestrel-clipper-43/) starts a paid subscription; see checkout for current prices and renewal terms.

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

### Next-release documentation draft

The next candidate adds a modern Focus/Grid workspace, calendar scheduling, clearer recording recovery, **Find moments like…** preferences and per-clip draft autosave. These are unreleased until the matching installer is published. The [candidate setup guide](docs/SETUP.md) and [manual](docs/MANUAL.md) describe the changes. Webhook receiver acceptance is shown separately from public posting; native Postiz and ClipsAI integration are not included.

### Workspace preview — 1.5.0 candidate

Actual candidate UI with owned demonstration footage and simulated streamer states. Review defaults to score cards; Focus view remains optional.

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

