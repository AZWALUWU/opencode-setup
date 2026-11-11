# Publishing to social platforms: final film → TikTok / Instagram / YouTube / LinkedIn / X …

Post the delivered MP4 to TikTok, Instagram (Reels or Stories), YouTube (including Shorts), LinkedIn,
Facebook, X, Threads, Pinterest, and Bluesky in one go, either immediately or scheduled. The script is
`publish/upload_post.py`, powered by the [Upload-Post](https://upload-post.com) API, using only the
Python standard library (no venv / pip required).

**When to trigger**: run only when the user **proactively asks** to post the final film to social
platforms (e.g. "post it to TikTok and YouTube for me"). It is not a fourth recommendation beyond the
delivery wrap-up 1-2-3; don't upsell it. Publishing is public and hard to undo — **always get the user
to confirm the copy and the platform list** before actually publishing.

> **Note**: Upload-Post is a third-party hosted service. The free tier allows 10 uploads per month and
> covers all the platforms above except TikTok (TikTok requires a paid plan). This flow only goes online
> when the user has configured their own API key.

## 1. One-time setup (user actions)

1. Register at https://upload-post.com, create a profile, and connect the social accounts you want to
   post to this profile.
2. Create an API key in the dashboard.
3. Set environment variables (or write them into the user's own shell config):

```bash
export UPLOAD_POST_API_KEY=...
export UPLOAD_POST_USER=<profile name>
```

If these two variables are missing, tell the user the three steps above, stop and wait; don't try to
publish.

## 2. Choosing the file and preparing the copy

- **File**: use the delivered final film. Films with BGM have two versions (with BGM / without BGM); by
  default post the **with-BGM version**; follow the user if they say otherwise.
- **Aspect ratio**: TikTok, Reels, and Shorts need vertical 9:16. If the final film is horizontal 16:9,
  tell the user honestly (these platforms will add letterboxing or crop), and suggest posting to
  YouTube / LinkedIn / X / Facebook instead, or rendering a separate vertical version.
- **Copy `--title`**: on TikTok / Instagram / X / Threads this is the body text, so write it as social
  copy (one hook line + 2–4 hashtags), not as a YouTube title. When YouTube is included, ≤100
  characters. If the user agreed to @ the author in item 1 of the delivery wrap-up, put that line in the
  copy.
- **Long description `--description`**: used by YouTube / LinkedIn / Facebook / Pinterest.
- **AI disclosure `--ai-generated`**: ask the user whether to label the content as AI-generated. The
  final film is rendered by an Agent in code, so it generally doesn't count as "realistic synthetic
  imagery"; default to no label; recommend labeling when AI-generated visuals or AI voice-over were
  used.

Put "copy + description + platform list + schedule (if any) + per-platform privacy settings" together
for the user and **only proceed after explicit confirmation**.

## 3. Dry run first (no publishing)

```bash
python3 publish/upload_post.py --video out/promo.mp4 --title "<copy>" \
  --description "<long description>" --platforms tiktok,instagram,youtube --dry-run --json-out
```

Check the output: `authOk` is `true`; a non-empty `missingPlatforms` means those platforms aren't
connected to the profile and will be skipped — tell the user to connect them in the dashboard, or remove
them from the list.

## 4. Publishing

Remove `--dry-run` and rerun. The script waits for each platform's result (10 minutes max by default)
and prints a link or error per platform.

- **Run each publish command only once.** Whether it times out, loses the network, errors, or returns
  `status: "unknown"`, **do not rerun the publish command**; a rerun generates a new request_id and the
  same video gets posted twice. Query only:
  `python3 publish/upload_post.py --status <requestId> --json-out`
- How the script distinguishes: only **400 / 401 / 403 / 422** (an explicit rejection before the server
  accepts the request) count as failure; nothing was posted, so fix the parameters and post again. 5xx,
  gateway errors, timeouts, network loss, and 2xx without valid JSON all count as "uncertain" — the
  video may already have been accepted. The script automatically queries with the same request_id: if
  found, it continues as normal; if still unconfirmed it outputs `status: "unknown"` (exit code 2),
  `requestId`, and `statusCommand`, with `doNotRerun: true`.
- The script prints the `request_id` and the corresponding `--status` command to stderr **before
  sending**. If the process is interrupted midway, query with that command; don't rerun the publish.
- Scheduled publishing (`--schedule 2026-10-01T09:00:00 --timezone Asia/Shanghai`) returns `jobId` +
  `requestId` and `statusCommand` immediately. Query scheduled jobs by **`jobId`**:
  `python3 publish/upload_post.py --status <jobId> --json-out` (the `statusCommand` in the output is
  exactly this command).

## 5. Reporting to the user

Each platform one line: link, or reason.

| Platform result | Meaning |
|---|---|
| `completed` + `url` | Published. Private posts have no public link: YouTube still returns a link only the owner can view, other platforms return `postId` + `note` |
| `skipped` | The profile isn't connected to this platform; nothing was posted |
| `failed` / `retryable` | `error` is the reason given by the platform (e.g. account authorization expired, reconnect in the dashboard); `retryable` is retried automatically by the server |
| TikTok `inbox: true` | TikTok placed the video in drafts; the user must tap publish in the TikTok app |
| Overall `status: "unknown"` | Can't confirm whether the request was accepted. Tell the user the `requestId` verbatim and query later with `statusCommand`; **do not rerun the publish command** |

## 6. Parameter reference

| Parameter | Description |
|---|---|
| `--video` / `--title` | Final film path / copy shared by all platforms |
| `--description` / `--description-file` | Long description |
| `--platforms` | `tiktok,instagram,youtube,linkedin,facebook,x,threads,pinterest,bluesky` (aliases `twitter` `reels` `shorts`) |
| `--user` | profile name, defaults to `$UPLOAD_POST_USER` |
| `--schedule` + `--timezone` | Scheduled publishing (≤365 days), IANA time zone, defaults to UTC |
| `--first-comment` | Automatically post the first comment after publishing |
| `--ai-generated` | AI-generated content disclosure (TikTok / Instagram / YouTube / X) |
| `--thumbnail` | Custom thumbnail (YouTube, LinkedIn) |
| `--youtube-privacy` | `private` (default) / `unlisted` / `public` |
| `--tags` | YouTube tags, comma-separated |
| `--tiktok-privacy` / `--tiktok-draft` | TikTok privacy (defaults to the account setting) / save as draft only |
| `--instagram-story` | Post to Stories instead of Reels |
| `--facebook-page-id` / `--linkedin-page-id` | Specify the Facebook page / publish as a LinkedIn company page |
| `--pinterest-board` | Required for Pinterest |
| `--status ID` | Query a previous publish: use request_id for immediate publishing, job_id for scheduled publishing |
| `--dry-run` / `--json-out` | Validate only, don't publish / output one line of JSON |

Error types (`errorType`): `auth` (key missing or wrong), `validation` (wrong parameters, or none of the
selected platforms are connected), `forbidden` (plan doesn't support it, e.g. posting to TikTok on the
free tier), `quota` (rate or plan limit), `http` (network / server).

Offline unit tests: `python3 -m unittest publish/test_upload_post.py -v`
