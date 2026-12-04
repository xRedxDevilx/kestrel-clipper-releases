# Kestrel Clipper — the complete guide

Guide for Kestrel Clipper 1.5.6. Start with the [setup guide](SETUP.md) if you have not made your first clip. Button availability depends on the clip state, selected provider and connected services.

## What changed in 1.5.6

- Afterglow keeps the vertical navigation and adds a personal greeting, clearer Today next steps and simpler Review actions. Grid cards align while Focus view remains available.
- Activity brings scans, renders and failures together. Batch review and scheduling help with larger libraries; Publishing makes paused queues, missed jobs and PC awake requirements explicit.
- Campaign import starts with discovery/public details, then asks you to join externally when required and add the rules link or missing brief. Review imported rules before saving or submitting; a public campaign card is not proof of complete requirements.
- A saved AI key does not prove that the provider has credits or is reachable. Check actual AI status/error details. **Not AI-checked** means no AI judgement is saved for that clip. Cut-boundary warnings appear without opening Details.
- VOD selection honours quality thresholds through final ranking and skips substantially overlapping moments within a scan. Duration/word-boundary checks can flag manual review and block automatic posting. Accurate VOD cuts can take longer to process.
- Narrated reels use validated voice-service word events where available; if timing is missing or invalid, the existing estimate remains the fallback. Review captions, speech and facts yourself.

## Contents

1. [What it actually does](#1-what-it-actually-does)
2. [Installing it](#2-installing-it)
3. [The dashboard, page by page](#3-the-dashboard-page-by-page)
4. [Setting up the AI](#4-setting-up-the-ai)
5. [Adding a streamer](#5-adding-a-streamer)
6. [Letting it run: the auto clipper](#6-letting-it-run-the-auto-clipper)
7. [Clip now: grabbing a moment yourself](#7-clip-now-grabbing-a-moment-yourself)
8. [The VOD analyser](#8-the-vod-analyser)
9. [Review: judging what it found](#9-review-judging-what-it-found)
10. [Edit style: how your clips look](#10-edit-style-how-your-clips-look)
11. [Editing a single clip](#11-editing-a-single-clip)
12. [Publishing](#12-publishing)
13. [Campaigns](#13-campaigns)
14. [Trends](#14-trends)
15. [Telegram approvals](#15-telegram-approvals)
16. [Reel ideas and B-roll](#16-reel-ideas-and-b-roll)
17. [Every setting, explained](#17-every-setting-explained)
18. [Licence, trial and updates](#18-licence-trial-and-updates)

## 1. What it actually does

Kestrel records channels you select, detects candidate moments, analyses available context, and edits selected footage into shorts. You can also request a moment yourself, scan supported videos, collect silent supporting shots, and build narrated reels from reviewed drafts. It is intended for different stream subjects, not just one game.

Detection and editing are not a guarantee of a good clip. Watch the result before sharing: captions, crop, context, game/topic labels and suggested copy can be wrong. Use footage you have permission to share and check campaign requirements.

Recording, transcription and editing run on your PC. Enabling cloud AI sends selected frames and transcripts to your provider. Online narration sends text to the selected voice service. Connected publishing uploads media. Local AI avoids cloud visual analysis but can produce less accurate results. Cloud AI and optional paid delivery services cost extra.

## 2. Installing it

Download the Windows Setup .exe from the [latest official release](https://github.com/xRedxDevilx/kestrel-clipper-releases/releases/latest). Do not use the source ZIP as an installer. You need Windows 10/11, 64-bit, free disk space and internet access for streams and online services.

Windows may show a reputation warning for a new installer. Check the official source and release details. Stop and contact support if Windows reports malware, the download source is unexpected, or the file looks wrong.

The installer offers shortcuts and startup options. Starting with Windows is optional. An NVIDIA GPU can accelerate supported speech processing after installing the optional components; performance varies by hardware and task. Read the current download size in the app rather than assuming a fixed component size.

Before a manual reinstall, quit the running app from its tray menu. Closing the window alone may leave it recording in the background. Keep your data folder unless you intend to remove your library and settings.

## 3. The dashboard, page by page

| Page | What to use it for |
| --- | --- |
| Today | See live channels, clips waiting, processing and idea/B-roll collection status, plus links to the next action. |
| Trends | Review the clips, scores, topics, posts and campaign data recorded in your app. |
| Streamers | Manage channels, see live/capture states and detected activity, watch streams and capture manually. |
| VOD analyser | Submit a supported video link or find recent Twitch Hot clips. |
| Review | Play outputs, inspect details, approve/reject, edit, download and get posting copy. |
| Campaigns | Import and review briefs, manage linked channels, and log posts and deadlines. |
| Create | Browse reel ideas and the B-roll library, and open a reel draft for review. |
| Edit style | Set layouts, captions, effects, branding and an editable end card for future clips. |
| Publishing | Choose manual, approval or automatic delivery and connect destinations. |
| Settings | Manage licence, AI, quality, voice, storage and connections. |

### Closing it doesn't close it

With **Quit when I close the window** off, closing the dashboard leaves the app running in the tray. Open it again from the tray. With that option on, closing the window quits and stops capture. Use the tray Quit action when you need to be sure the app has stopped.

### It can't record while the PC is asleep

Live capture needs an awake PC and internet connection. Sleep, shutdown and network interruptions create missing footage. Keep the machine powered and check its sleep settings for long sessions.

## 4. Setting up the AI

In **Settings → AI and quality**, choose a provider and save the matching credentials. Supported choices include Claude, OpenAI, Gemini, compatible custom services and available local analysis. **Automatic** chooses from saved providers, then local AI; check the displayed active provider rather than assuming which one is being used.

Choose an image-capable model for visual analysis. A text-only model cannot assess frames. Models and provider access change; use the provider’s own dashboard for current model availability, pricing and billing limits. A saved key does not prove requests are succeeding: check analysis results and errors.

### AI costs and choosing a model

Edit style shows a maximum number of watch analyses per recording hour for the selected interval. This is a call-frequency limit, not a price estimate. Clip judging, VOD scans and reel generation use additional calls. Use your provider's usage page to see actual charges.

The number of channels, watch frequency, candidate volume, model, footage window and retries affect usage. More frequent visual checks can increase costs. Start with one stream, inspect results and provider usage, then adjust. An app setting is not a substitute for a provider-side spending limit.

The live watch and candidate-judging stages have different jobs: watch periodically samples the stream for moments; judging examines candidate footage and can trim/select a final clip. Turning a stage off changes coverage, but does not imply a fixed percentage saving.

### What the models can't do

AI can miss jokes, confuse a game or topic, misunderstand context and hallucinate titles. Local models may have weaker visual understanding. Generated narration also needs a factual review. Scores rank candidates; they do not predict guaranteed views, earnings or platform acceptance.

### Transcription is local

Speech-to-text runs locally using the configured model/device. Supported GPU acceleration can help. If cloud judging is enabled, transcript excerpts may still be sent to that provider along with selected frames.

## 5. Adding a streamer

If watching Twitch requires an account, use **Prepare Twitch viewing → Open Twitch sign-in** in the browser opened by Kestrel, sign in there and return to the app. **I've signed in** records your confirmation; it does not prove that every restricted stream will play. Browser viewing and recording access are separate. Kestrel never asks for your Twitch password.

An interrupted recorder is shown separately from an activity-refresh problem. A healthy recorder continues if only activity metadata fails. Unexpected recording exits get a delayed retry; **Retry** or **Start clipping** tries immediately. Check the actual recording state before expecting new clips.

Open **Streamers**, choose the platform, and add the channel name or supported channel URL. You can edit the channel details later. Profile images are retrieved automatically where available, with a fallback if retrieval fails.

Read live status separately from capture state. **Live** means the platform check found an active stream. **Paused** means Kestrel is not capturing it. Recording/clipping status indicates active capture. A **connection problem** means the check failed; an accompanying offline label is not reliable proof of actual offline status until a successful check.

Detected category, game and activity appear when information is available. They may lag the stream or be inaccurate. **Retry** refreshes a failed status check. Check provider/network errors if every channel fails.

### Per-streamer options

Use **Start clipping** or **Pause** on an individual card. Choose **Start automatically when this streamer goes live** for channels you want to capture automatically. Added channels do not all have to be selected. **Watch stream** opens viewing and manual-capture controls; playback availability depends on the platform and stream.

### The master switch

The sidebar pause/resume control operates on selected streamers. Check its label and selection count before resuming. Live status can still be checked while clipping is paused. Pausing capture also removes the live recording input needed for new manual moments and collection.

## 6. Letting it run: the auto clipper

With a selected live stream recording, Kestrel monitors stream signals and enabled AI watch checks for candidate moments. Candidates are processed, scored and either kept or skipped according to quality settings and limits. Processing needs time and usable recorded segments.

Useful controls include minimum score, maximum clips per channel per hour, reaction requirements, AI watch frequency and permitted clip duration. Increasing output volume can increase processing and AI costs. Lowering a threshold can save weaker clips; it does not improve their quality.

### Why nothing is happening

Check that capture is active, enough footage has accumulated, analysis requests succeed, and there is no processing error. Quiet, repetitive or ineligible footage may be skipped. Hourly limits, score thresholds and duplicate filtering can reduce output. Inspect **AI skipped** and **Today** rather than repeatedly starting the same job.

## 7. Clip now: grabbing a moment yourself

**Clip now** requests a moment from an active recording. It cannot recover footage from before recording began. A new recording needs a usable buffer; processing may wait for the current segment and any configured post-moment footage.

Open **Watch stream** for the viewing and manual capture controls. Where a delay control is available, account for playback delay between what you see and what has been recorded. Check the job status, then watch the result in Review.

Manual capture can retain a requested moment without meeting the normal automatic score threshold, but it still needs valid footage, sufficient duration and successful rendering. It is not a promise that the clip is good or permanently exempt from deletion.

**Save B-roll** captures silent supporting footage from the recording. Check the vertical and widescreen results in the B-roll library. Manual capture is useful for collecting specific shots without waiting for the automatic collector.

## 8. The VOD analyser

Paste a supported Twitch/Kick VOD or YouTube video/replay link and start analysis. The app scans eligible footage for candidates. Duration limits and available source access apply; unavailable, very short or unsuitable footage may produce no clips. Read the returned explanation rather than assuming every link must produce an output.

Watch job progress and Review while processing continues. Your clip duration and quality settings still matter. Check the current settings if a video is below the minimum usable duration or exceeds a configured scan limit.

### Hot clips

**Hot clips right now** discovers recent Twitch clips for eligible followed Twitch channels and ranks available results using recent viewing activity. It depends on Twitch data and access; it is not a cross-platform search for every public clip.

Use **Open** to inspect the original. **Make short** sends the selected candidate through processing with the applicable edit style. AI analysis may be available, or the app may report a fallback when analysis cannot run. Check that status and inspect the final output. An imported popular clip does not automatically become yours to repost.

## 9. Review: judging what it found

Review opens with **Grid view** unless you previously selected Focus. Each card keeps its score ring, preview, title and review controls together for comparison. Use **Focus view** for a large clip and queue; the app remembers your choice. Up/Down moves through the focused queue. **Why this score** shows component scores and model-cited quotes where available; compare those quotes with the preview and transcript. The scores help rank moments and do not predict views or earnings. **Delivered** includes successful service hand-offs; inspect each receipt for its actual state.

Play the complete clip before deciding. Check whether the beginning provides context, the payoff is included, captions match speech, and framing and audio work. Read the topic/game description, score and analysis details as assistance, not verified facts.

### The buttons

- **Approve / Reject:** manage the review state. Approval can trigger delivery when Publishing is configured for it.
- **Edit:** open the individual clip editor.
- **Post kit:** get the media and suggested posting copy. Campaign-linked outputs may show **Post & submit**.
- **Rewrite copy:** request revised copy where available; review the new text.
- **Download:** save the rendered file.

Available controls vary by state. Published outputs may offer **Post again**. A local saved file, an approved state and a successful platform delivery are different things.

### Flags and AI skipped

Warnings can identify quality, content or campaign concerns. Review the footage and the destination’s current rules yourself. **AI skipped** records candidates that did not pass selection; a record may have no rendered file. Rejected/skipped records and files follow configured cleanup rules.

## 10. Edit style: how your clips look

The saved style applies to future clips. Existing outputs need an individual edit/rerender to change their appearance. Use the interactive preview and **Render real preview** to inspect the actual editing pipeline before adopting a style.

### Layout

Choose Auto, Stream stack, Full frame, Blur fit or a branded-header layout where available. Auto can choose based on detected facecam. Check real footage: detection and cropping are not perfect, and full-frame camera scenes or unusual layouts may need manual adjustment.

### Captions and effects

Choose the caption presentation, highlight colour and font. Optional hooks, zooms, sound effects, cuts and audio processing change the result. Preview for readability and comfortable pacing; enabling more effects is not automatically better.

### Branding and end card

Set your handle and upload a logo if wanted. The **End card** has a preset or custom headline, supporting text, duration and colours. Use a message appropriate to your subject, such as “Follow for more” or “Watch the full video”. It is not restricted to GTA or gaming. Campaign rules that prohibit branding can suppress the handle, logo and end card on affected clips.

### Commentary

Optional commentary can add context, but review its facts and wording. Adding narration does not by itself guarantee originality, rights clearance, monetisation or platform acceptance.

## 11. Editing a single clip

Open **Edit** from a clip. The six tabs cover Timing, Framing, Captions, Brand & audio, Content and History. Use the source player to select the cut and crop; the output player shows the last completed render. Use **Render preview**, then **Export clip** when satisfied.

Changed drafts autosave after a short typing pause. **Save draft** saves immediately. Wait for the saved message; if saving fails, correct any invalid fields and use Save draft to retry. Closing waits for an in-flight save and checks for unsaved edits. Saving never exports, approves, schedules or posts. Undo/Redo are available while editing, the last 12 saved project revisions are retained, and earlier exports remain downloadable.

Re-cutting needs the retained source footage. Sources are cleaned up according to the source-retention setting; after expiry, a rendered short may still be downloadable while the original edit source is unavailable. Read the editor’s source status before planning a re-cut.

## 12. Publishing

### Schedule in the calendar

Choose **Schedule post** on a new or approved clip in Review. Select a future time and destinations, then **Approve and schedule**. This queues the reviewed file/copy; it does not upload immediately. The calendar uses the PC's local timezone and also shows the saved timezone and exact UTC time. During a repeated daylight-saving hour the picker chooses its first occurrence; check UTC before saving. Choose **List view** for an agenda, or reschedule/cancel an active queue entry.

Keep Kestrel running and the PC awake/online. Closing only the dashboard can leave the engine running in the tray, depending on the quit-on-close setting. Quitting or shutting down stops the local queue; it is not cloud scheduling. Publishing Off pauses deliveries. Entries more than 15 minutes late are marked missed and need a new time. Interrupted deliveries need review so they are not blindly resent. Changed media, copy, campaign terms or destinations also require review/rescheduling. Successful per-destination receipts are retained when retrying a partial delivery.

### Modes

| Mode | Behaviour |
| --- | --- |
| Off | Export and post yourself. Use this for first-run testing. |
| When I approve | Approval can submit eligible clips to configured destinations. |
| Fully automatic | Eligible clips can be submitted automatically according to the configured threshold and rules. |

### Connecting accounts

Configure the supported delivery service/profile and selected platforms in Publishing. Instagram may also have a direct Meta connection option with its own account requirements. Use the account instructions shown in the app and service; keep credentials private.

Service plans, platform permissions and quotas can change. Check current service details rather than assuming a free plan includes every platform. Kestrel also applies configured daily caps. A connected key is not proof a destination can accept your content.

### Receipts, failures and retries

New webhook receipts say **Receiver accepted** in Review and the calendar. This confirms that the adapter received the clip, not that the clip is publicly live. Check the destination account. Older receipts may not record this distinction and are not retroactively verified. A webhook URL is an adapter connection; it is not a native Postiz API connection.

Check delivery status for each destination. A request being queued or accepted is different from a confirmed post. If one platform succeeds and another fails, inspect the individual results before retrying so you do not unnecessarily repost the successful destination. Follow the retry controls and error guidance. Do not repeatedly resubmit a job whose status is still pending.

YouTube has an additional app eligibility guard for commentary/voiceover reels. Passing that guard does not guarantee YouTube acceptance or monetisation. Review the final content and the platform’s current rules.

## 13. Campaigns

Imported fields are a preview, not a saved campaign. Public rules documents can fill gaps when their links are exposed. Missing or unverified fields remain highlighted; review the source rules and complete them before saving. The current public listings may have no match for a particular streamer.

Add a campaign link, choose **Fetch from link**, and review the returned details. Publicly accessible pages may provide a brief and rules. Pages behind sign-in, membership or anti-bot restrictions may not expose all information; the app cannot invent missing terms.

Use **Read pasted brief** as a fallback for text you can view. Complete missing fields, verify linked streamers, hashtags, mentions, branding restrictions, deadlines and payout terms, then save. A streamer name by itself is not a campaign brief.

**Find campaigns on Content Rewards** searches available public listings, with search/category and matching filters. Empty results can reflect filters, unavailable public data or no matches. Open Content Rewards to check the original listing and paste the visible brief/links when necessary.

Review imported rules before applying them. If rules change, recheck affected clips. Log a published URL and clip against the correct campaign to track submissions and deadlines. Logging a post in Kestrel is not confirmation that the campaign accepted it or paid you. Confirm submission requirements on the original service.

## 14. Trends

Trends summarises data recorded in your app: clip volume, scores, topics, time patterns, posting goals and logged campaign results. A zero can mean no data was recorded. Logged views and earnings are not an independently audited statement or a forecast.

Use the date range and report controls to compare your own activity. Suggested next actions are based on available history and can be misleading with a small sample. This page does not itself establish which posts will perform well.

## 15. Telegram approvals

Configure a bot and the intended chat in Settings if you want review notifications and supported approval/Post kit controls. Use **Send test message** only when ready to send to that chat. Bot credentials are private.

An approval from Telegram can trigger publishing under the same mode and eligibility rules as dashboard approval. Turn Publishing Off while testing notifications. If messages do not arrive, check the bot/chat setup and the displayed error; Telegram delivery and platform posting are separate connections.

## 16. Reel ideas and B-roll

### Collection

Use **Create → Reel ideas → Reel idea selectivity** to change the minimum idea score independently of clip or B-roll thresholds. Lower means more ideas, including weaker ones; higher means fewer. It applies to new ideas only. The Today collection card distinguishes reading, analysing, saving eligible media and a finished check; a finished check can legitimately save nothing.

In **Create**, enable **Collect ideas while watching** and/or **Save B-roll while watching**. Collection depends on recording, enabled analysis, eligible footage, quality thresholds and duplicate filtering. A new idea or shot is not expected on every watch cycle.

Check **Today → Idea & B-roll collection** for whether collection is off, waiting for recording, active or failing. Turning collection off keeps saved library items. Try **All** if filters hide your existing ideas.

### Reviewed reel drafts

Open an idea’s **Review & build reel**. The review shows editable title, post caption, description and hashtags, plus narration lines and selected shots.

1. Use an existing draft or **Generate AI script**. Generating a script replaces the saved draft when ready; review before doing this to work you want to keep.
2. Edit narration and on-screen labels. Choose a shot for each line, add/remove lines and move them up or down.
3. Preview each selected shot and use **Preview voice for line…** to listen with the service configured in Settings.
4. **Save draft** preserves the reviewed text and shot order without rendering or posting.
5. Choose **Render reviewed reel**. Watch progress and any error. Failed jobs keep the draft so it can be corrected and retried.
6. Open the result in **Review** and watch the complete reel before publishing.

If no usable vertical B-roll is available, collect or manually capture suitable footage, then reopen the draft. Replace missing shots. A duration estimate is approximate; narration speed affects final length.

### B-roll library

Search and filter saved shots, preview them, download the available aspect ratio and keep useful footage. B-roll is silent supporting material. Facecam removal and framing depend on the footage; inspect the result instead of assuming every shot is clean. Credit and permissions still matter.

The library has its own storage limit and cleanup behaviour. Keep/star controls protect selected shots within the supported cleanup workflow; make your own backup for media you cannot afford to lose.

### Voice

Choose the voice engine and voice name in Settings, then use **Test voice**. Edge voices are an online service; an available engine does not prove playback works. Empty responses and stalled requests report an error so you can retry or choose another service. A VoiceStudio address refers to the service/profile you configure. Voice quality varies by voice, text and punctuation; preview the actual narration before a full render.

## 17. Every setting, explained

In **Settings → Language**, choose English, Hindi or Spanish for supported interface labels, and set the default reel language separately. Generated reel narration, captions and labels use that chosen language; check the actual wording and voice. Changing the interface language does not translate a stream, an existing transcript, user-entered text or previously generated media. Some detailed diagnostics and technical messages remain in English.

Settings are grouped into AI/quality, voice, storage/cleanup and connections. Your installed version and saved choices take precedence over example defaults below.

| Control | What it changes |
| --- | --- |
| AI provider/model | Service used for supported analysis; visual work needs an image-capable model. Automatic selects from available saved credentials/local analysis. |
| Minimum clip score | Which automatic candidates are retained. Lower scores can increase weaker output. |
| Maximum clips per streamer/hour | Limits automatic volume for a channel; a better candidate can replace a weaker one under the selection rules. |
| Reaction requirement | Controls how much chat/audio reaction supports selection. |
| AI watch frequency/window | How often and how much recent stream context is examined. More frequent checks can increase usage. |
| Candidate context | Footage available before/after a moment for judging and trimming. The default context is 120 seconds before and 60 after. |
| Clip duration | Bounds for generated clips; default minimum is 30 seconds and maximum 180. A short source may be ineligible. |
| Idea/B-roll thresholds | Minimum quality for automatic collection; enabling collection does not override these. |
| Voice and reel length | Narration engine/profile and target length; listen to a test and check actual output. |
| Source retention | How long original footage is retained for re-cutting; default is 48 hours. |
| Rejected-clip cleanup | How long rejected output is kept before cleanup. |
| B-roll storage limit | Bounds the supporting-footage library; default is 15 GB. |
| Branding | Handle/logo and related defaults; campaign restrictions can override them. |
| Quit on close/startup | Whether closing the window stops the app and whether Windows starts it. |
| Connections | Streamer details, optional delivery, Telegram and other supported service setup. |

Cleanup settings affect files, not just dashboard clutter. Export or back up anything you want to retain. Monitor free space during long sessions. Keep passwords, keys and tokens out of screenshots and public issues.

## 18. Licence, trial and updates

### The trial

The download does not require a card. The 30-day evaluation begins with the first processed clip, including skipped candidates. If no clip is processed, unused access expires 30 days after its first trial check.

### After the trial

A £15/year paid licence is needed to continue clipping after expiry. The download itself creates no automatic charge. Whop purchases renew annually unless cancelled. Saved clips remain on disk. Enter the licence from your Whop purchase in Settings and check activation status. App access, cloud AI billing and optional delivery-service subscriptions are separate. Check [Whop](https://whop.com/kestrel-clipper/kestrel-clipper-43/) for current plans and manage paid renewals there.

### Updates

Use **Check for updates** in Settings for an immediate check. When an update is offered, download it, wait for verification and choose **Install and restart**. Confirm the new version in Settings after it opens. Your saved channels, settings and clips are retained through normal updates.

Version 1.5.0 fixes the older dashboard window remaining after an update. Installed upgrade tests confirmed one dashboard after restarting while preserving activation and saved data. If you still see an old window, check the displayed version and close stale controls. If capture or versions look inconsistent, quit Kestrel from the tray and reopen the installed app once. Quitting stops active recording. Report persistence with the versions and diagnostics.

### Diagnostics

**Settings → Download diagnostics** packages recent logs and settings with credential filtering. Review the archive before sharing, since channel names, local paths and operational details may still be present. Include the app version, exact action, expected result and visible error in a [support issue](https://github.com/xRedxDevilx/kestrel-clipper-releases/issues), or contact support through Whop. Do not post credentials.

For connection failures, missing output, slow processing and installer questions, see [Troubleshooting](TROUBLESHOOTING.md).

