# Kestrel Clipper — first run

Setup guide for Kestrel Clipper 1.5.6. For all settings, see the [manual](MANUAL.md).

## 1. Download and install

Open the [official latest release](https://github.com/xRedxDevilx/kestrel-clipper-releases/releases/latest) and download its Windows **Setup .exe**. Use the installer attached to that release, rather than a source-code ZIP or a third-party mirror.

Before running the installer, read [Windows installation: verify first](WINDOWS-INSTALL.md), with the actual warning screenshots and arrows. The current installer may show **“Windows protected your PC”** and **Unknown publisher**. Verify the official release and SHA-256 checksum before choosing whether to proceed. Stop if malware is reported, details differ or you are unsure; keep Windows protection enabled.

Run the verified installer and choose whether to create shortcuts or start with Windows.

You need Windows 10/11, 64-bit, an internet connection and free disk space. Allow at least 10 GB for an initial test; long recordings and a growing library need more. The optional NVIDIA components accelerate supported speech processing; they are not required to try the app.

## 2. Open the app and keep the first test local

Open Kestrel Clipper. In **Settings**, check the version and licence/trial state. In **Publishing**, leave delivery **Off** while testing. You can download clips and post them yourself later.

The app download does not require a card. The 30-day evaluation starts with the first processed clip, including a skipped candidate. If unused, trial access expires 30 days after its first check. After expiry, a £15/year paid licence is needed to continue clipping, while saved clips remain on disk. Downloading does not create an automatic charge. Buying through Whop starts an annually renewing subscription unless cancelled. Enter your Whop licence in Settings if you have bought access.

## 3. Choose your analysis

In **Settings → AI and quality**, choose an available provider. A saved API key is not proof of credits or a successful request: check the actual AI status and its error details. A clip marked **Not AI-checked** has no saved AI judgement; a score alone does not establish that cloud analysis ran. If you use cloud AI, save your own key and select an image-capable model for visual analysis. Usage is billed separately by the provider and depends on your settings and stream hours.

You can try available detection/local analysis without a cloud key. Local AI quality varies and may miss context, misidentify activity or produce weaker copy. Check every result. Cloud analysis sends selected frames and transcripts to the chosen provider; online voice generation sends narration text to its voice service.

## 4. Add a live channel

Open **Streamers**, choose Twitch, YouTube or Kick, and add the channel name or supported channel link. The app retrieves the profile image when available; it can use a fallback if the image cannot be loaded.

Each card shows live status, capture state and available activity information. These are separate: a streamer can be live while your recording is paused. A connection error means the status check failed; it does not prove the streamer is offline. Retry and check the error before starting a clipping test.

Choose **Start clipping** on one live channel. Use the per-channel automatic-start option only for channels you want to capture when they go live. The global pause/resume control affects selected channels; you do not have to record every channel you have added.

## 5. Make the first clip

On Streamers, optionally fill **Find moments like…** and **Save preferences** to steer future live/VOD analysis. Use ordinary descriptions such as useful explanations, close finishes or funny reactions. Leave it blank for broad selection; it does not restrict the product to a particular game.

Keep the PC awake and online. Wait until the selected channel is recording and has accumulated footage. Open **Watch stream** and use **Clip now** after a moment you want to save. Allow time for recording segments to finish, analysis and rendering; the processing message explains progress or failure.

Open **Review** and play the entire clip. Check the moment, captions, crop, audio and any detected topic/game. Manual capture can preserve a moment without meeting the automatic score threshold, but still needs usable footage and successful processing.

For a quick supporting shot, **Watch stream → Save B-roll** captures silent footage from the recording. Check **Create → B-roll library** for the result.

## 6. Make it yours

In **Edit style**, choose the layout and captions, add your handle, and customise the **End card** headline and supporting text. It can say “Follow for more”, “Watch the full video”, or your own message; it is not tied to a particular game.

Use the preview controls and **Render real preview** to check the style. Save the style for future clips. Use **Edit** on an existing clip to change that clip; changing the default style does not automatically remake your existing library.

## 7. Export, then explore

**Edit** on a clip opens Clip Studio. Changes autosave after a typing pause; check the saved status, render a preview and export. Earlier exports remain available. Draft saving itself never posts.

To queue a reviewed clip, choose **Schedule post** in Review. Publishing shows a calendar or list, with reschedule/cancel controls. Check the displayed local timezone and UTC time. Keep Kestrel running and the PC awake/online; Publishing Off pauses the queue, and posts over 15 minutes late need a new time. Receiver accepted means a webhook adapter received the clip, not that it is publicly posted.

Use **Post kit** on a reviewed clip to get the file and suggested copy. Campaign-linked clips may show **Post & submit**. Check the copy and campaign rules before sharing. Approval can trigger delivery if Publishing is enabled, so keep it Off until your destinations and mode are configured deliberately.

Next, try a supported link in **VOD analyser**, explore Twitch **Hot clips**, or enable idea/B-roll collection in **Create**. Check **Today → Idea & B-roll collection** for activity, waits and errors. Collection needs eligible footage; turning it on does not guarantee a new idea or shot each cycle.

For reels, open an idea’s **Review & build reel**, edit the narration and shots, preview the voice, save the draft and choose **Render reviewed reel**. The result returns to Review for a final watch.

## If nothing appears

- Confirm the channel is genuinely live, the status check succeeded, and capture is active.
- Wait for enough recorded footage and check processing messages. A newly started recording cannot clip footage from before it began.
- For automatic output, check AI availability, score thresholds and hourly limits. Quiet or repetitive footage can be skipped.
- For ideas and B-roll, check collection switches and the Today collection status. An empty filtered view may hide saved items; try **All**.
- Keep the PC awake. Closing the window may leave the app in the tray, depending on **Quit when I close the window**. Use the tray’s Quit action when you want it to stop.

See [Troubleshooting](TROUBLESHOOTING.md) or the [manual](MANUAL.md) for more detail. If a problem persists, record the version and error, download diagnostics from Settings, review the archive, and contact support through Whop or the [issue tracker](https://github.com/xRedxDevilx/kestrel-clipper-releases/issues).

