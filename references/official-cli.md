# Official CLI contract for this Skill

This note records behavior observed with `douyin-open-cli` 1.0.12 on 2026-12-08. It is a maintenance note, not a substitute for live command help. **At use time, inspect the installed executable's `--version` and relevant `--help`; if they differ from this note, follow the installed help and update this reference only after confirming the new behavior.**

## Relevant current commands

- `auth login`, `auth status`, `auth logout`: QR authorization, local authorization inspection, and logout.
- `user favorites`: query works saved by the authenticated user. It is not a likes list.
- `video list`: list the authenticated user's published works.
- `video text` and `video parse`: aliases for getting the API's `high_quality_text` for a work ID. They do not download or watch the video and are not offline parsers.
- `self update --check`: check the version service. Windows does not support self-installing updates; use the official Windows installer workflow if an update is needed.

At the check date, root help also listed `help`; it did not list publish/upload, comment/reply, search, history, avatar, or high-code-avatar command groups. Never rely on early-launch command lists as current support.

## Favorite query

The current skill reference exposes:

```powershell
& "$env:LOCALAPPDATA\douyin-open-cli\bin\douyin-open-cli.exe" user favorites --count 10
```

- `--count` defaults to 20 and accepts 1–30.
- `--min-time` / `--max-time` are Unix microseconds. The lower bound defaults to 0; the upper bound defaults to now and is exclusive in the command parameter reference.
- `--extra` is optional. `--data` accepts the complete request object and conflicts with shortcut field flags.
- The endpoint may return fewer records than requested. Do not infer that the account has no more favorites.
- For inventory coverage, take the union of IDs in `ItemIds`, IDs from detailed `Items`, and keys in `FilterReason`. These fields overlap but may not be identical. `Items` is the subset with readable detail; counting only it can omit saved works. Preserve every ID as a record even when title, caption, or statistics are unavailable.
- The response's business data may include `HasMore`, numeric `Cursor`, and `FilterReason` (observed in this environment). There is no `--cursor` shortcut flag. The CLI reference says to paginate serially using the same time unit and range; when `HasMore` is true, use the returned cursor as the next exclusive `--max-time`, keep the same `--min-time`, and verify the cursor strictly decreases. Deduplicate any overlap. Continue until `HasMore` is false. `FilterReason` is a map of item IDs to platform visibility/status reasons; preserve those IDs as unavailable records even if they are absent from `Items` and `ItemIds`. Do not infer title or content for them. An empty page with `HasMore=true` and a decreasing cursor is still a continuation, not completion. If a cursor is missing, malformed, repeats, or moves forward, stop and report the sync as incomplete rather than guessing another request shape.
- A response with fewer than `Count` records is not necessarily the last page. `HasMore=false` is the completion signal. Track page number, unique item IDs, and the last accepted cursor. On interruption, resume from the last fully processed page and deduplicate against the local stable IDs.
- Required authorization scope is documented as `user.video.engagement.records`; actual server access still depends on authorization and service availability.
- When a request needs a like-count ranking, inspect the live response for an explicit like field. `ItemInfo.StatisticsInfo.DiggCountI64` was observed on readable favorite items in one environment. It is a changing metric and may be absent; record its retrieval date and rank only items with an actual returned value. Do not substitute `CommentCountI64`, `ShareCountI64`, `CollectCount`, or a guessed popularity score.

## Work list and text

- `video list` defaults to 20 and accepts 1–30. Its time filters use Unix **milliseconds**, not the microseconds used by favorites. It lists the user's works; do not describe it as a full analytics report unless the actual response contains the requested metrics.
- Favorite records may include `ItemInfo.BaseInfo.Desc` (caption/description) and `ItemInfo.ShareInfo.Url`; use these as source metadata, not as a full transcript. `video text --video-id <positive-id>` accepts a work ID; the `--data` form uses a non-empty string `item_id`. It returns `high_quality_text` when available. Some items may be unavailable or return no useful text; retain the actual result and mark the item accordingly. If the text endpoint fails for one item, record its error/log ID as appropriate and continue with the next unique item; do not retry the same ID in a loop.
- Fetch text only when it is needed for the user's requested summary or classification. Respect service rate behavior and work in bounded sequential batches. Do not assume the endpoint provides full speech transcription, captions, or the video file.

## Windows path and authorization handling

The documented default binary path is `%LOCALAPPDATA%\douyin-open-cli\bin\douyin-open-cli.exe`. This machine may not have that directory on PATH. In PowerShell invoke a full executable path with `&`. Resolve the path once per task and do not mix installations.

`auth status` inspects local ticket and permission metadata; it does not initiate login or refresh. Reuse a valid local login and do not show a QR again. Business calls may attempt token renewal when needed. Do not print tokens or private keys. If the ticket is missing or a business call reports authorization required, use the installed CLI Skill's required flow: show the actual QR image in the same user-visible message, wait for the user's confirmation, then complete the pending login. Never treat a pending QR as a completed login.

## Official references

- [Official installation guide](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md)
- [Douyin CLI interface use terms](https://lf3-cdn-tos.draftstatic.com/obj/ies-hotsoon-draft/microapp/86028a46-aa98-44d8-96eb-7b6add11cbe9.html)
- [Official launch post](https://developer.open-douyin.com/forum/synthesize/post/6b11b48ad8bbe09fad62690b)
