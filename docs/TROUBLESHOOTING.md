# Troubleshooting

Most problems fall into one of these. If yours is not here, [open an issue](https://github.com/xRedxDevilx/kestrel-clipper-releases/issues)
and include the app version, expected result and exact visible error. **Settings → Download diagnostics** creates an archive with credential filtering. Review it before sharing: channel names, paths and operational details may remain. Never post credentials.

---

## "Windows protected your PC"

Read the [illustrated Windows installation guide](WINDOWS-INSTALL.md). It shows the supplied warning screens, explains **More info** and **Run anyway**, and walks through checking the official download and SHA-256 checksum first.

The current installer may show **Unknown publisher**. This is a reputation warning, not proof that the file is safe. Stop if malware is reported, the checksum/source differs or you are unsure. Keep Defender, SmartScreen and Smart App Control enabled.


## Setup says it cannot close the app

Quit Kestrel from its system-tray menu, then retry the official installer. Closing the dashboard can leave the engine running. Quitting stops recording and local scheduled delivery; do it when you are ready to stop those jobs.

---

## It installed, but nothing happens when I open it

The app has no window of its own until it is ready — it starts the engine first, which takes a few seconds on
first run. Look for the kestrel icon in the system tray. Click it to open the dashboard.

If the dashboard never appears, open `http://127.0.0.1:8765` in any browser. If that page loads, the app is
running fine and only the window failed to open; if it does not, see the next section.

---

## Antivirus or the firewall is blocking it

Check the exact warning and the [Windows installation guide](WINDOWS-INSTALL.md). Verify the official installer and checksum. Do not disable protection or add broad antivirus exclusions. If security software identifies malware, stop and contact support; on a managed PC ask your administrator.

A network or status-check error is not proof that every streamer is offline. Check internet access, the visible error and the permissions allowed by your administrator before retrying.

Recording and editing are local. Streaming sites supply the source; enabled cloud AI receives selected frames and transcripts, and online narration services receive text. Connected publishing uploads media.

---

## No clips are appearing

Work through these in order.

1. Confirm the selected channel is live and its status check succeeded. Live status and active recording are separate.
2. Confirm capture is active on that channel. A newly started recording cannot recover earlier footage.
3. Wait for enough usable recorded segments, then try **Watch stream → Clip now**. Check the processing result.
4. Check AI availability, the visible job error, score thresholds and hourly limits. Quiet, repetitive or ineligible footage can be skipped.
5. Inspect **Review → AI skipped** and **Today**. Lowering a threshold admits weaker candidates; it does not improve quality. Preserve your choices unless you deliberately want to change them.

The baseline clip, live-watch candidate and reel-idea scores are 60; B-roll is 55. Automatic publication has a separate threshold of 85. Saved user settings take precedence.

---

## Clips take a long time to make

Processing time depends on source duration, rendering options, model, hardware and concurrent jobs. Check Activity and the actual job status before repeating a request.

- Optional NVIDIA components can accelerate supported speech processing. They do not guarantee faster processing for every stage.
- Reduce concurrent recordings or renders when the PC is overloaded, and inspect free disk space and provider errors.

---

## It is using a lot of disk space

Recording keeps a rolling buffer per stream, and source footage is kept for 48 hours so clips can be re-edited.

- **Settings → Storage and cleanup** sets how long rejected clips and source footage are kept.
- Approved output is protected from the normal rejected-clip cleanup, but source-retention and B-roll cleanup are separate. Back up media you cannot afford to lose.

---

## Closing the window did not close the app

That is deliberate: closing the window leaves it clipping in the background, and the tray icon brings it back.
To quit properly, right-click the tray icon and choose **Quit**.

To make the window's close button quit instead, turn on **Settings → Quit when I close the window**.

---

## The update will not install

- Make sure the app is not open twice. Right-click the tray icon, **Quit**, then run the installer from the releases page by hand.
- If the download fails its checksum, the app deletes it and says so. That usually means the download was
  interrupted — try again.
- You can always install the newest version straight over the top from the
  [releases page](https://github.com/xRedxDevilx/kestrel-clipper-releases/releases/latest). Your clips, streamers and settings are kept.

---

## Reinstalling or starting over

A normal reinstall should preserve your clips and settings in `%LOCALAPPDATA%\Kestrel Clipper\data`. Back up important media first. Do not delete this folder as routine troubleshooting: it contains your library, settings and identity-related data. Reinstallation does not reset the evaluation period. Contact support before attempting a destructive reset.

For the current workflow, see [Setup](SETUP.md) and the [manual](MANUAL.md).

