# Podwise MCP Tool Reference

Podwise capabilities are exposed through the remote MCP server at `https://mcp.podwise.ai/mcp`. Use these tools to search episodes, process media, retrieve AI artifacts, manage subscriptions, custom lists and the listening queue (playlist), browse history, and ask questions across podcast transcripts.

Verify the connection before running any workflow:

- `get_me` — returns the account email, plan, and remaining AI processing credits.

> **Naming:** hosts often prefix tool names with the server name, e.g. `podwise_get_me`. The base names below are what the server exposes; use whatever the host shows.

## Identifier rules

Every tool identifies content by a **numeric seq**, never by URL.

| Content | Where it comes from | Canonical link format |
| --- | --- | --- |
| Episode | `episodeSeq`, or the numeric path segment after `/episodes/` in a Podwise URL | `https://web.podwise.ai/episodes/<seq>` |
| Podcast | `podcastSeq`, or the numeric path segment after `/podcasts/` in a Podwise URL | `https://web.podwise.ai/podcasts/<seq>` |
| Custom list | numeric `listId` from `list_my_lists`, or the numeric path segment after `/lists/` in a Podwise URL | `https://web.podwise.ai/lists/<id>` |
| Clip | numeric `clipId` from `list_clips` or `get_list_items`, or the numeric path segment after `/clips/` in a Podwise URL | `https://web.podwise.ai/clips/<clipId>` |

When the user pastes a Podwise URL — either canonical (`https://web.podwise.ai/...`) or legacy (`app.podwise.ai/dashboard/...`, `podwise.ai/dashboard/...`) — extract the numeric `<seq>` / `<id>` path segment immediately following `/episodes/`, `/podcasts/`, `/lists/`, or `/clips/`, ignoring query parameters (e.g. `?locate=120`) and trailing subpaths (e.g. `/chat`). Always link back using `https://web.podwise.ai/...`. Search results already return seqs.

---

## Tools

### get_me

Get the connected account: email, plan, remaining AI processing credits. Use to verify the connection and to check quota before processing.

---

### search_episodes

Find episodes by keyword.

- `query` (string, required)
- `page` (0-based, default 0)
- `pageSize` (1–30, default 10)

Returns each match's `seq`, title, podcast, publish time, and `transcribed` (whether summary and transcript are available).

### search_podcasts

Find shows by name.

- `query` (string, required)
- `page`, `pageSize` (1–30, default 10)

Returns each show's `seq`, name, owner, and last publish time.

Use `search_*` to locate content by keyword. Use `ask_podwise` — not search — when the user wants a synthesized answer from transcript content.

---

### get_popular_episodes

List what is trending on Podwise.

- `limit` (1–100, default 20)

---

### list_followed_episodes

New episodes from podcasts the user follows.

- `days` (1–30, default 7)
- `endDate` (`YYYY-MM-DD`, default today)

Returns episodes with read status.

### list_followed_podcasts

Podcasts the user follows that published within the range.

- `days` (1–30, default 7)
- `endDate` (`YYYY-MM-DD`, default today)

### list_podcast_episodes

Episodes of one podcast within a date range.

- `podcastSeq` (integer, required)
- `days` (1–365, default 7)
- `endDate` (`YYYY-MM-DD`, default today)

### list_my_episodes

The user's Podwise library episodes, newest first.

- `type` (`"played"` | `"read"` | `"uploaded"` | `"imported"` | `"starred"`, required) — `played` = play history, `read` = marked as read, `uploaded` = locally uploaded audio files in Uploads, `imported` = URL-imported episodes, `starred` = starred episodes
- `query` (optional keyword filter on episode title, and podcast name for `read`, `imported`, and `starred`; not supported when `type` is `"played"`)
- `page` (0-based, default 0)
- `pageSize` (1–50, default 20)

---

### set_podcast_follow

Follow or unfollow a show.

- `podcastSeq` (integer, required)
- `follow` (boolean, required)

### set_episode_read

Mark an episode read or unread.

- `seq` (integer, required)
- `read` (boolean, required)

---

### process_episode

Start AI processing (transcription, summary, outline) for an episode that is not yet transcribed.

- `seq` (integer, required)

**Consumes AI processing credits. Always confirm with the user before calling.** Processing runs asynchronously — poll `get_episode` until it is done.

> `process_episode` only accepts an episode that already exists in Podwise. To bring in a user-provided external link or local file, see **import_episode** and the upload tools below.

### import_episode

Import a single episode the user has explicitly provided, from a supported source (Xiaoyuzhou episode URL, Apple Podcasts episode URL, or YouTube video URL), and return its `seq`. Only use a link the user gave you in this conversation; never construct, guess or fetch arbitrary URLs. Importing does **not** start processing — call `process_episode` afterwards (with confirmation).

- `url` (a Xiaoyuzhou episode, Apple Podcasts episode, or YouTube video link the user provided, required)
- `private` (boolean, default false)

### start_audio_upload / complete_audio_upload

Process a local audio or video file the user explicitly wants to upload.

1. `start_audio_upload` with `fileName` and `contentType` (e.g. `audio/mpeg`). It returns an `uploadId` and a `browserUploadUrl`.
2. Give the `browserUploadUrl` to the user and let them upload the file through their browser. The agent must not upload files, run shell or network commands, or handle upload credentials on the user's behalf.
3. After the user confirms the upload, call `complete_audio_upload` with the `uploadId` and optional `title`, `description`, `speakers`, `keywords`, `durationSeconds`.

**Consumes AI processing credits on completion. Confirm with the user first.**

---

### get_episode

Get processing status and progress for an episode. Poll this after `process_episode` / `complete_audio_upload`.

- `seq` (integer, required)

### get_episode_summary

The single call for all AI-generated artifacts of an episode:

- overview, key takeaways, chapters, highlights, Q&A, keywords, and mind map.

- `seq` (integer, required)
- `language` (optional translation language)
- `sections` (optional array of `"overview"` | `"takeaways"` | `"chapters"` | `"highlights"` | `"qa"` | `"keywords"` | `"mindmap"`). Defaults to `["overview", "takeaways", "chapters", "highlights"]`; omitted sections are listed in `omittedSections` so you can request Q&A, keywords, or mind map when needed.

There are no separate `get_chapters` / `get_highlights` / `get_qa` / `get_mindmap` / `get_keywords` tools in the remote server. If the episode is not yet transcribed, offer to run `process_episode`.

### get_episode_transcript

The full transcript with timestamps and speakers, paginated by segment.

- `seq` (integer, required)
- `language` (optional translation language)
- `limit` (1–500, default 200)
- `offset` (0-based, default 0)

Prefer `get_episode_summary` unless exact wording or quotes are needed. Transcripts are token-intensive.

> For a subtitle file, use `export_episode_srt` (see Export below) instead of rebuilding one from segments.

---

### ask_podwise

Ask a question and get a transcript-grounded answer synthesized across Podwise's corpus. Returns the answer **with cited source clips** (episode seq, speaker, timestamps).

- `question` (string, ≤200 characters, required)

**Counts against the user's Ask quota.** Allow up to 60 seconds; do not cancel early. Do not use it to locate episodes by keyword — use `search_episodes`.

### get_ask_history

- Without `hash`: list questions asked within a date range (`days` 1–30 default 7, `endDate`).
- With `hash`: get the full answer and sources of one question.

---

### translate_episode

Request an AI translation of a transcribed episode (runs asynchronously).

- `seq` (integer, required)
- `language` (required): English, Chinese, Traditional Chinese, Japanese, Korean, Czech, French, German, Hindi, Polish, Portuguese, Russian, Spanish

### list_episode_translations

List the translations of an episode and the status of each. Poll this, then read with `get_episode_summary` / `get_episode_transcript` using the same `language`.

---

### Custom Lists

Organize the user's Episode Lists, Podcast Lists, and Clip Lists:

- `list_my_lists` — list custom lists, newest first. Optional `type` (`"all"` | `"episodes"` | `"podcasts"` | `"clips"`, default `"all"`), `query`, `page` (0-based, default 0), `pageSize` (1–50, default 20).
- `get_list_items` — get a list's metadata and items (episodes, podcasts, or clips matching the list type). `listId` (required); optional `query`, `page`, `pageSize` (1–50, default 20).
- `create_list` — create a new list. `name` (1–255 chars, required), `type` (`"episodes"` | `"podcasts"` | `"clips"`, required), optional `description` (≤1024 chars).
- `update_list` — update list metadata. `listId` (required); at least one of `name`, `description` (or `null` to clear), `sortMode` (Clip Lists only: `"AddedAt"` | `"ClipCreatedAt"` | `"EpisodeOrder"`), or `shared` (boolean, Episode and Podcast Lists only — enabling returns a public `shareUrl`; Clip Lists are always private).
- `update_list_items` — add or remove items in a list without deleting underlying content. `listId` (required), `action` (`"add"` | `"remove"`, required), `items` (1–100 integers: episode seqs for Episode Lists, podcast seqs for Podcast Lists, or clip ids for Clip Lists).
- `delete_list` — permanently delete a custom list (underlying episodes, podcasts, and clips are kept). `listId` (required). **Confirm with the user first.**

---

### Listening Queue (Playlist)

Manage the user's listening queue (playlist), up to 100 episodes in playback order (index `0` is currently playing / up next):

- `get_playlist` — get the current listening queue in playback order (`seq`, `title`, `podcastName`, `duration`, `playbackTime`, `completed`, `transcribed`, `count`, `maxSize`).
- `add_to_playlist` — add episodes or an entire Episode List to the queue. Provide exactly one of `episodeSeqs` (1–100 episode seqs) or `listId` (Episode List id); optional `position` (`"playNow"` | `"playNext"` | `"end"`, default `"end"`), `overflowStrategy` (`"reject"` | `"dropTail"`, default `"reject"`).
- `update_playlist` — non-destructive queue edits. `action` (`"remove"` | `"move"` | `"reorder"`, required):
  - `action="remove"`: pass `episodeSeqs` to remove.
  - `action="move"`: pass `seq` and 0-based `index` (`0` is top of queue).
  - `action="reorder"`: pass `episodeSeqs` containing the exact same set of seqs currently in the queue in the desired order.
- `clear_playlist` — clear the entire queue (omit `episodeSeqs` or pass `[]`), or replace it entirely with a new list of `episodeSeqs` (up to 100). **Confirm with the user first.**

---

### Clips

- `create_clip` — save a key moment. `episodeSeq`, `pointSeconds`.
- `get_clip` — one clip with content, takeaways, and a temporary media URL. `clipId`.
- `list_clips` — clips of an episode (`episodeSeq`), or the user's recent clips (`page`, `pageSize`).
- `delete_clip` — permanently delete one of the user's clips. `clipId`. **Confirm with the user first.**
- `export_clips_markdown` — all ready clips of an episode as one Markdown document. `episodeSeq`.
- `send_clips` — send one clip (`clipId`) or all ready clips (`episodeSeq`) to `notion` or `readwise`. Only when the user explicitly asks; the integration must be connected in Podwise settings.

### Export

- `export_episode_markdown` — summary, outline, and transcript of a transcribed episode as Markdown. `seq`; optional `language`, `dialect` (`common` | `obsidian` | `logseq`), `mixOutlines`, `mixWithOriginLanguage`. Returns the note text — the agent writes the file to disk.
- `export_episode_srt` — transcript of a transcribed episode as SRT subtitles. `seq`; optional `language` (translation), `mixWithOriginLanguage` (bilingual: keep the original alongside the translation), `translationFirst` (bilingual only: put the translation above the original). Short exports return inline; long ones return a download link valid for 10 minutes — share it with the user.
- `send_episode` — send summary and notes to `notion` or `reader` (`target`). Only when the user explicitly asks. Optional `language`, `mixOutlines`, `mixWithOriginLanguage`; Reader-only: `location` (`new` | `later` | `archive`), `shownotes`, `mindmap`; Notion-only: `transcripts` (default true).

Integration must already be connected in Podwise settings.

---

### Enterprise tools

`enterprise_process_audio`, `enterprise_get_status`, `enterprise_get_result`, `enterprise_query_results`, `enterprise_translate`, `enterprise_get_translation`, `enterprise_export`, `enterprise_get_usage` are for Enterprise-plan API usage. If a tool reports that a Pro or Enterprise plan is required, explain that the feature is unavailable on the user's current plan instead of retrying.

---

## Artifact → Tool

| Artifact | Tool |
| --- | --- |
| Transcript | `get_episode_transcript` |
| Summary & takeaways | `get_episode_summary` |
| Chapters | `get_episode_summary` |
| Highlights | `get_episode_summary` |
| Q&A | `get_episode_summary` |
| Mind map | `get_episode_summary` |
| Keywords | `get_episode_summary` |

---

## Intent → Tool

| User wants to… | Tool |
| --- | --- |
| Verify connection / check credits | `get_me` |
| Find episodes about a topic | `search_episodes` |
| Find a podcast by name | `search_podcasts` |
| See what's trending | `get_popular_episodes` |
| See new episodes from followed shows | `list_followed_episodes` |
| Explore a specific show's episodes | `list_podcast_episodes` |
| See listening history | `list_my_episodes type=played` |
| See reading history | `list_my_episodes type=read` |
| See uploaded, imported, or starred episodes | `list_my_episodes type=uploaded` / `imported` / `starred` |
| Browse or inspect custom lists | `list_my_lists` → `get_list_items` |
| Create, rename, share, or sort a custom list | `create_list` / `update_list` |
| Add or remove items in a custom list | `update_list_items` |
| Delete a custom list | confirm → `delete_list` |
| Check the listening queue (playlist) | `get_playlist` |
| Add episodes or an Episode List to the queue | `add_to_playlist` |
| Remove, move, or reorder queued episodes | `update_playlist` |
| Clear or replace the listening queue | confirm → `clear_playlist` |
| Get a synthesized answer from transcripts | `ask_podwise` |
| Summarize an episode | `get_episode_summary` |
| Get the full transcript | `get_episode_transcript` |
| Follow / unfollow a show | `set_podcast_follow` |
| Mark an episode read | `set_episode_read` |
| Process a Podwise episode | confirm → `process_episode` |
| Import a user-provided YouTube / Xiaoyuzhou link | `import_episode` → confirm → `process_episode` |
| Transcribe a user-uploaded file | confirm → `start_audio_upload` → user uploads in browser → `complete_audio_upload` |
| Translate an episode | `translate_episode` → `list_episode_translations` |
| Export episode notes to Notion / Readwise | `send_episode` |
| Export episode notes as Markdown / Obsidian / Logseq | `export_episode_markdown` |
| Export subtitles as SRT | `export_episode_srt` |
| List my clips for an episode | `list_clips` |
| Export clips to Markdown | `export_clips_markdown` |
| Send clips to Readwise / Notion | `send_clips` |

---

## Common Failure Cases

- **Tools unavailable / auth error**: the MCP server is not connected or not authorized. Load [installation.md](installation.md).
- **`get_episode_summary` says "not processed"**: run `process_episode` first (confirm — credits are consumed).
- **"Pro or Enterprise plan required"**: report it and explain the feature is unavailable on the current plan. Do not retry or fabricate output.
- **`ask_podwise` returns a quota error**: report it directly. Do not fabricate an answer.
- **SRT export returns a download link**: long transcripts are not sent inline — share the link with the user (valid for 10 minutes).
- **`process_episode` / `complete_audio_upload` run without confirmation**: always wrong — both consume quota.
- **URL passed where a seq is expected**: extract the numeric `<seq>` / `<id>` path segment immediately following `/episodes/`, `/podcasts/`, `/lists/`, or `/clips/` first (ignoring query parameters and trailing subpaths).
- **`send_episode` / `send_clips` fail**: the Notion / Readwise integration is not connected in Podwise settings.
- **`delete_list` / `clear_playlist` run without confirmation**: always confirm with the user first because both are destructive.
- **`update_list` with `shared: true` on a Clip List**: Clip Lists are always private and cannot be shared.
- **`update_playlist` with `action="reorder"` rejects the order**: `episodeSeqs` must contain the exact same episodes currently in the queue with no additions or omissions. Use `add_to_playlist` / `update_playlist(action="remove")` or confirmed `clear_playlist` to change membership.
