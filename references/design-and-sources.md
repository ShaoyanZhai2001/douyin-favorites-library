# Design notes and sources

Use these as design evidence and examples, not as a fixed product specification.

## Closest GitHub project

[`zhj12395/douyin-video-transcribe`](https://github.com/zhj12395/douyin-video-transcribe) is a TRAE Skill that batch-processes Douyin favorites, transcribes audio with local Whisper, then produces a categorized summary report or searchable HTML study handbook. Its README describes a multi-stage pipeline, deduplication-oriented processing, batch worker, retries, and a standalone handbook with search and reading progress. This is the closest located project to the user's intended outcome.

The repository's documented ingestion path uses browser automation and extracts audio from browser network logs; it is not an integration with the official `douyin-open-cli`. Its pipeline and output formats are useful references. If code is copied or adapted, retain the repository's MIT license and notices; design inspiration alone does not require copying code.

Related examples:

- [`lesenanimation/douyin-downloader`](https://github.com/lesenanimation/douyin-downloader): favorite collection sync and local archive/download management; it is more of a media collection tool than a concise knowledge index.
- [`danpetrv/video-summary`](https://github.com/danpetrv/video-summary): agent Skill for transcripts and structured video summaries, with optional local speech recognition and Readeck export; not a Douyin-favorites integration.
- [`Sghibiri/youtube-script`](https://github.com/Sghibiri/youtube-script): browser extension for transcript analysis and searchable saved notes on YouTube; useful as a reference for re-finding and library interactions.

## Personal information management evidence

- Bergman, Ofer; Whittaker, Steve; Schooler, Joel. “Out of sight and out of mind: Bookmarks are created but not used.” *Journal of Librarianship and Information Science* 53(2), 2021. [DOI: 10.1177/0961000620949652](https://doi.org/10.1177/0961000620949652). In their elicited retrieval task with 50 participants, bookmark facilities were used to retrieve 41 of 250 bookmarked targets (16%); only 9 of the 250 targets were retrieved through the bookmark menu hierarchy. This small study is a design prompt, not a forecast of Douyin users. It supports testing visibility and direct retrieval instead of assuming that filing alone brings people back.
- Jones, William; Dinneen, Jesse David; Capra, Robert; Diekema, Anne R.; Pérez-Quiñones, Manuel A. “Personal Information Management.” 2021. [arXiv:2107.03291](https://arxiv.org/abs/2107.03291). It frames personal information management around acquiring, storing, organizing, maintaining, retrieving, and using information to meet personal goals. For this Skill, that suggests preserving a connection between each saved video and the user's future topic or task.

## Product implications

1. **Make retrieval immediate.** An index should surface title, creator, topic, concise gist, and original link together. Search should inspect summaries and available source text, not just titles and manually chosen folders.
2. **Make summaries useful for a future question.** Keep them short, retain concrete steps or named tools when present, and separate creator claims from verified facts. Categories should reflect the user's purpose (for example, “meal ideas” or “Python debugging”), not force a universal taxonomy.
3. **Preserve provenance and allow correction.** Keep stable work ID, source URL, source text when available, summary, tags, and user status as separate fields. Do not replace user edits during incremental sync.
4. **Design for incomplete source text.** The official CLI may provide `high_quality_text`, but it does not expose a video download command in the current public command set. A missing text field should be visible and searchable as “summary unavailable”; do not silently substitute an unverified transcript source.
5. **Keep resurfacing optional and light.** A “not reviewed” filter and a short topic digest can help discovery. Do not schedule reminders or send data elsewhere unless the user asks.

For the platform's broad creator/content areas and sublabels, see [Douyin's video topic directory](https://www.douyin.com/shipin) and the [Juliang Xingtu content-label review specification](https://www-lq.xingtu.cn/help-center/author/117623). The latter is a creator/service classification standard, not a personal-library standard. Borrow its breadth and concrete subtopic examples, then optimize labels for the user's own future questions.
