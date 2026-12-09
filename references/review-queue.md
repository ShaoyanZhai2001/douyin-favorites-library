# Review queue for large collections

The goal is to help the user decide what is worth attention, then help them return to it. A large library remains fully searchable; the default recommendation queue stays small.

## Ask about the goal only when it changes the ranking

Use goals the user has stated for the current task (for example, learning a tool, improving fitness, finding recipes, or planning a trip). Do not infer their personal goals from the topics they happened to save. If no goal is stated, rank neutrally by clear usefulness, actionable detail, and content quality; mention that a stated goal would personalize the order.

## Rank with a transparent rubric

Consider these signals, in order:

1. **Goal fit**: how directly the item answers a current question or supports a stated project.
2. **Practical value**: whether it contains steps, a method, a comparison, a recipe, a reference, or a concrete decision aid.
3. **Evidence available**: whether the CLI returned meaningful text, versus only a short title or tags. Low-evidence items should not rank above well-described items based on a sensational title alone.
4. **Freshness**: prioritize recency for fast-changing tools, product news, prices, and platform policies; favor durable explanations for evergreen topics.
5. **Redundancy**: cluster repeated clips, near-identical advice, series episodes, and multiple videos about the same tool. Suggest one representative item first and keep the others linked under the cluster.

Use a compact priority label such as `high`, `medium`, or `later`, with one sentence explaining the reason. Do not present the score as objective truth.

## Keep the queue small and varied

- Default to at most five items for the next viewing session. Respect an explicit time budget or requested count.
- When several items are similarly relevant, include topic variety instead of filling the whole queue with one category.
- For each recommendation include a short synopsis, why it is queued, its source-text confidence, and the original link. Include duration only when the source actually provides it.
- Keep skipped, already watched, and applied items out of the next-up queue unless the user asks to revisit them.
- Offer a simple feedback loop: `watched`, `useful`, `applied`, `duplicate`, or `skip`. Use that feedback in later rankings; do not mark these statuses without the user's input.

## Handle inaccessible items separately

Keep platform-filtered IDs and records with no title/caption in a separate unreadable list. They count toward inventory coverage but cannot be ranked by content. If the user wants to review them, provide the original link and explain that the CLI returned no readable details. Do not infer their topic from an opaque ID.

## Suggested deliverables

- `library.md`: complete searchable index with topic sections and summaries.
- `watch-next.md`: no more than five current recommendations, regenerated when requested.
- `sync-state.json`: last completed page/cursor and coverage status for resumable sync.

Keep all three local. Do not schedule reminders or send digests unless the user explicitly asks.
