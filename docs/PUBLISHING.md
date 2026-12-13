# Publishing

## Who posts your clips

Kestrel Clipper 1.5.6 supports connected delivery through Upload-Post, your own webhook receiver, or a configured direct Instagram connection. Keep **Publishing Off** until you have reviewed the clip and deliberately configured its destinations.

| Backend | What you need | Notes |
| --- | --- | --- |
| Upload-Post | A valid API key, profile and connected destination accounts | Service plans, platform access and fees can change; check your current plan. |
| My own tool (webhook) | An HTTPS receiver address and preferably a shared secret | A tool such as Postiz needs an adapter that accepts Kestrel's multipart request and calls that tool's API. This is not a native Postiz integration. |
| Direct Instagram | The professional account, linked Facebook Page and Meta credentials required by Kestrel's Advanced connection | See [direct Instagram setup](INSTAGRAM-DIRECT.md). Meta permissions, account status and quotas still apply. |

## Local scheduling

Choose **Schedule post** on a reviewed clip, select its destinations and a future time, then **Approve and schedule**. Check the displayed local timezone and UTC time. Keep Kestrel running and your PC awake and online; this queue runs on your PC. Publishing Off pauses delivery. Entries more than 15 minutes late need a new time. Check interrupted or uncertain deliveries before retrying.

## Writing a webhook receiver

Kestrel sends one multipart POST per clip:

| Field | What it is |
|---|---|
| `video` | the finished vertical MP4 |
| `title` | the short title |
| `platforms` | comma-separated, e.g. `tiktok,instagram` |
| `clip` | the file name |
| `<platform>_title` | the caption for each platform asked for |
| `youtube_description` | only when YouTube is one of the platforms |
| `X-Kestrel-Secret` (header) | the shared secret, if you set one |
| `Idempotency-Key` (header) | stable key for the same media filename, bytes and requested platform set |

**Answer 2xx** and Kestrel can record acceptance by the receiver. Without per-platform receipts, JSON with `success: false`, `ok: false` or an error is rejected even with HTTP 200.

**Receiver accepted is not proof that a social post is publicly live.** Check the receiver and destination account. Older receipts may not distinguish these states.

Store the `Idempotency-Key` with its outcome before acknowledging. If Kestrel retries the same delivery after a lost response, return the saved outcome instead of posting again. A different media filename, bytes or platform set produces a different key. The receiver must implement deduplication; the header alone cannot guarantee exactly-once publication.

**Answer per-platform receipts** and each platform is tracked separately, so a later retry only retries
what failed:

```json
{"results": {"tiktok":    {"success": true,  "id": "7123..."},
             "instagram": {"success": false, "error": "no account connected"}}}
```

Set a shared secret unless your receiver is on a private network. Without one, anyone who learns the
address can post to your tool.

## Platform marks

The marks on the Publishing tab are each platform's own trademarks, from its official brand pack, used
under that platform's guidelines and **scaled only** - never recoloured, cropped or restyled. They are
not Kestrel Clipper's marks and are not covered by this project's licence.

`autoclipper/static/brand/README.md` records exactly which file each came from and how it was scaled, so
the provenance is auditable and a future resize starts from the original pack rather than from a
re-edited copy.

YouTube's icon is a rounded rectangle rather than a square, so it is scaled by height and keeps its own
aspect ratio - cropping or padding it square would be altering the mark.

Each platform can change its guidelines, and they govern what may be done with these files:

- TikTok: https://www.tiktok.com/about/brand-guidelines
- Instagram / Meta: https://about.meta.com/brand/resources/instagram/instagram-brand/
- YouTube: https://www.youtube.com/howyoutubeworks/resources/brand-resources/

## Daily caps

Kestrel's application caps are TikTok 15, YouTube 10 and Instagram 50 deliveries per day. These are not promises of platform quota or acceptance. Service and account limits can be lower. Previously successful destinations are retained when a partial delivery is retried.

## YouTube eligibility

Kestrel applies an additional YouTube eligibility guard for commentary/voiceover reels. Passing that guard or adding AI narration does not establish ownership, originality, monetisation eligibility or platform acceptance. Use permitted footage, review the complete result and check the platform's current rules.

See the [manual](MANUAL.md#12-publishing) for modes, scheduling and receipts.

