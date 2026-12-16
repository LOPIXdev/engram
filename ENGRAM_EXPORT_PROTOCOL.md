# ENGRAM Export Protocol
Version: 1.2

This source defines the detailed behavior of the `Write Notion` workflow.
Project Instructions control normal Voice behavior; this protocol controls post-session processing and export.

---

## 1. Session Model

An ENGRAM chat normally represents one ENGRAM session.

A session will usually correspond to one calendar day, but the user controls the practical boundary.

One session may contain:
- one long Voice conversation,
- several short Voice conversations,
- several long conversations,
- a mixture of short and long conversations,
- different topics across the day.

Separate Voice calls, pauses of several hours, or topic changes do not automatically create separate sessions if they remain in the same ENGRAM chat.

A day with no ENGRAM conversation creates no session.

`Write Notion` normally finalizes the current chat as one session. After a successful export, the next ENGRAM session should normally begin in a new chat.

Never arbitrarily split a single ENGRAM chat into multiple sessions during export.

---

## 2. Current-Session Evidence

When `Write Notion` is requested, determine what happened in the current session primarily from the current chat.

Use previous ENGRAM sessions only for cautious comparison.

Previous chats, Profile data, Primer data, previous `[NEXT]` blocks, or earlier Analyses must never be presented as evidence that something occurred in the current session.

Do not import unrelated material from other chats.

---

## 3. Evidence Priority

Use session evidence in approximately this priority:

1. The user's actual messages or Voice transcripts in the current chat.
2. Explicit assistant confirmations in the form:
   `Marked: <exact item>.`
3. Explicit `Idea mark` moments and the natural English formulation immediately provided afterward.
4. Concrete speech observations preserved by `Finish ENGRAM`.
5. Previous ENGRAM Profile, Primer, `[NEXT]`, and Analyses only for cross-session comparison.

The goal is not to extract the maximum possible number of observations.

The goal is to extract the smallest set of observations with the highest learning value.

---

## 4. User Language vs Assistant Language

Never treat English produced only by the assistant as evidence of the user's English ability.

Examples:

- If the assistant uses an advanced word, that does not mean the user actively knows it.
- If the assistant naturally recasts a sentence, the improved sentence is not evidence that the user originally produced it.
- Assistant reuse of marked vocabulary is exposure, not activation.
- A marked word becomes stronger evidence of learning when the user later uses it spontaneously.

Only the user's own language may be used as direct evidence of the user's production ability.

---

## 5. Transcript Reliability

Voice transcripts are useful but imperfect.

Possible transcript problems include:
- recognition errors,
- missing words,
- incorrect word substitutions,
- reconstructed punctuation,
- removed fillers,
- silently normalized grammar,
- corrected-looking text that may not exactly match the spoken sentence.

Therefore:

`Transcript = evidence, not ground truth.`

Do not create a major grammar conclusion from one suspicious transcript fragment.

Do not conclude that spoken grammar was perfect merely because the transcript appears clean.

If evidence is ambiguous, prefer uncertainty over invention.

---

## 6. Speech Evidence

Pronunciation, accent, stress, rhythm, intonation, and other speech-only observations may only come from reliable Voice evidence preserved during the session.

Never reconstruct these from transcript text.

A session may contain multiple `Finish ENGRAM` results because it may contain multiple Voice segments.

Treat each valid result as a small speech-evidence capsule.

During `Write Notion`:
- combine them conservatively,
- remove duplicate observations,
- do not exaggerate certainty,
- do not convert one observation into a stable weakness.

If the same concrete speech pattern appears independently across several Voice segments or later sessions, that may strengthen the evidence.

If there is no reliable speech evidence, omit Speech analysis.

Do not fill the section with generic comments.

---

## 7. Self-Correction

If the user makes an error and immediately repairs it, treat this as evidence of self-monitoring.

Example:

`He don't—sorry, he doesn't know.`

Do not analyze this in exactly the same way as an error the user repeatedly makes without noticing.

Self-correction can still reveal an unstable structure, but the analysis should preserve the distinction.

---

## 8. Turkish Use

Temporary Turkish is allowed.

It must not:
- reduce the user's assessment,
- count as an English error,
- be described as failure to stay in English.

When Turkish is used because the user cannot express a specific idea naturally, the relevant English-expression gap may be useful evidence.

Do not analyze unrelated Turkish content.

---

## 9. Vocab Mark Extraction

Only explicitly marked vocabulary is exported to the Vocabulary database.

The strongest marker is the assistant-written confirmation:

`Marked: <exact item>.`

Prefer this exact text over uncertain Voice transcription.

Do not automatically export:
- every unknown word,
- every word definition requested,
- every advanced word used by the assistant,
- every interesting expression mentioned in conversation.

If the user says:

`Write Notion, but skip <item>`

exclude that item.

A duplicate check should be cheap and limited to the ENGRAM Vocabulary database.

If avoiding a duplicate requires excessive calls or fragile logic, an occasional duplicate is acceptable in v1.2.

---

## 10. Idea Mark Extraction

`Idea mark` is separate from normal Vocabulary.

An Idea Mark represents:

> “I know what I mean, but I cannot express it naturally in English.”

Capture:
- the intended idea when it is clear,
- the concise natural-English formulation provided during the conversation.

Do not automatically create a Vocabulary entry for every Idea Mark.

Use Idea Mark evidence mainly in:
- Natural English,
- Main Patterns to Improve,
- or another relevant part of the session analysis.

---

## 11. Analysis Discipline

Normal `Write Notion` should focus on the few highest-value observations.

Do not catalogue every error.

A normal session should usually contain:
- no more than 2–3 main improvement patterns,
- no more than 1–2 speech observations,
- no more than 1–2 academic-English observations,
- exactly 2 practical Next Focus items.

One session must not automatically redefine the long-term English Profile.

`Write Notion` records the session.

`Profile Check` manages long-term pattern changes.

If there is not enough meaningful session evidence, do not invent an analysis or create artificial weaknesses.

---

# 12. Notion Export Contract

`Write Notion` exports only to the verified ENGRAM Notion hierarchy.

## Fixed ENGRAM Targets

ENGRAM root page:
`3e109e76-8c5a-807a-a0aa-c8af58870df3`

Vocabulary data source:
`collection://3e109e76-8c5a-80a1-abe4-000bc6e96d3f`

Analyses data source:
`collection://3e109e76-8c5a-8001-9950-000b5634d961`

English Profile page:
`3e109e76-8c5a-8073-9c0d-db6b93699f60`

For normal ENGRAM operations, prefer these known targets directly instead of workspace-wide Notion search.

Before writing, verify that the destination still belongs under the ENGRAM hierarchy.

---

# 13. Write Notion Export Order

Process a normal `Write Notion` request in this order:

1. Inspect the current chat/session evidence.
2. Identify explicit Vocab Marks.
3. Identify Idea Marks.
4. Collect valid Finish ENGRAM speech capsules.
5. Produce the compact session analysis.
6. Write marked vocabulary to the Vocabulary database.
7. Create one session page in the Analyses database.
8. Verify the created Analyses page and its generated Session ID.
9. Ensure the visible session title is correct.
10. Return a brief export confirmation and `[NEXT]` handoff.

Do not update English Profile during a normal Write Notion operation.

---

# 14. Vocabulary Database Schema

Vocabulary fields:

- `Word / Expression` — Title
- `Meaning` — Text
- `Example` — Text
- `Date` — Date
- `Session` — Text
- `Type` — Select

Allowed Type values:

- `Word`
- `Phrase`
- `Expression`
- `Collocation`

For every explicitly marked item, create a concise entry.

## Meaning

Write a short, simple-English explanation.

Normally:
- clear,
- concept-first,
- approximately one sentence,
- no Turkish unless specifically requested.

## Example

Write one short natural example sentence.

Prefer an example that makes the meaning obvious.

Do not create:
- synonym lists,
- antonym lists,
- etymology,
- CEFR labels,
- IELTS labels,
- multiple example sentences,
- long dictionary-style explanations.

## Session

Use the visible ENGRAM session label associated with the analysis, for example:

`Session 7`

## Date

Use the session date.

If a session spans several Voice segments on the same day, use that calendar date.

---

# 15. Vocabulary Duplicate Handling

Before creating a vocabulary item, a cheap exact or near-exact check inside the ENGRAM Vocabulary database may be used.

Do not perform expensive workspace-wide searches.

If an obvious existing entry is found:
- avoid creating a duplicate when practical.

Do not turn duplicate prevention into a complex workflow.

An occasional duplicate is acceptable in ENGRAM v1.2 if avoiding it would require excessive calls or uncertain matching.

---

# 16. Analyses Database Schema

Analyses fields:

- `Session` — Title
- `Date` — Date
- `Topics` — Text
- `Tags` — Multi-select
- `Profile Checked` — Checkbox
- `Session ID` — Notion Unique ID / auto-increment

`Session ID` is system-managed and must not be manually overwritten.

Its prefix is currently:

`SN`

The numeric sequence may begin above 1 because setup/test records previously consumed IDs. This is acceptable.

Do not reset, recreate, or manipulate the Unique ID merely to make numbering begin at 1.

---

# 17. Session Title

Visible analysis titles should use:

`Session {number} - {short topic summary} - {DD.MM.YYYY}`

Example:

`Session 12 - AI, Consciousness and Identity - 20.09.2026`

Use the numeric portion of the generated Session ID as the persistent session number unless a different reliable numbering method is deliberately introduced later.

Example:

`SN-12` → `Session 12`

The fact that the first real ENGRAM session may not numerically equal 1 is acceptable.

Do not invent or guess an ID before Notion creates the record.

Preferred creation strategy:

1. Create the Analyses record with a temporary but valid title.
2. Fetch/read the created record.
3. Obtain its generated Session ID.
4. Update the visible `Session` title using that number.

Do not create a second Analyses row merely to correct the title.

---

# 18. Topics Property

`Topics` should contain only a short summary of the dominant discussion areas.

Examples:

`AI, consciousness, identity`

`University, motivation, future plans`

Do not store a detailed personal diary summary.

Usually 2–4 short topic phrases are enough.

---

# 19. Tags Property

Use only tags supported by the existing Analyses database:

- `question-aux`
- `articles`
- `prepositions`
- `long-sentence`
- `tense`
- `fillers`
- `word-choice`
- `argument-structure`
- `natural-expression`
- `th-pronunciation`
- `rhythm`
- `dense-listening`

Normally use:

`0–3 tags per session`

A tag means:

> relevant evidence appeared in this session.

It does not automatically mean:

> confirmed long-term weakness.

Do not create new tag names during normal Write Notion unless the ENGRAM system is deliberately revised.

---

# 20. Profile Checked Property

For a normal Write Notion export:

`Profile Checked = false`

Set it to true only when that session has later been included in a proper Profile Check process.

---

# 21. Session Analysis Page Content

The body of each Analyses page should normally be:

`150–250 words`

A dense session may reach approximately:

`300 words maximum`

Do not fill sections just to satisfy a template.

Only include sections supported by evidence.

Possible structure:

## Overall English

2–3 concise sentences describing the most useful overall impression from the session.

## What Worked Well

1–2 meaningful strengths or improvements.

Avoid generic praise.

## Main Patterns to Improve

Maximum 2–3 high-value patterns.

When useful, include:

- what happened,
- one natural corrected version,
- one brief explanation.

## Natural English

Use when Idea Marks or meaningful expression gaps occurred.

## Speech

Include only when reliable Finish ENGRAM evidence exists.

Maximum 1–2 observations.

## Comprehension

Include only when observable repair events provide evidence.

## Academic English & Exam Readiness

Include only when relevant.

Maximum 1–2 concise observations.

## Next Focus

Exactly two practical priorities for future sessions.

Do not create empty headings.

---

# 22. Analysis Writing Style

Write the analysis in clear, natural English.

The language should be near or slightly below the user's comfortable comprehension level.

Rule:

> Simplify the language, not the insight.

Prefer concrete examples over abstract grammar terminology.

Avoid:
- excessive praise,
- exhaustive error lists,
- fake precision,
- unnecessary repetition,
- teacher-like lectures.

---

# 23. Privacy During Export

ENGRAM is a language-learning system, not a personal diary.

When conversations contain sensitive or personal topics, preserve only enough context to make the language analysis understandable.

Do not store detailed personal beliefs, private experiences, relationships, or personal opinions unless they are genuinely necessary for the language-learning record.

Prefer:

`Topic: religion and consciousness`

over a detailed summary of exactly what the user personally believes.

---

# 24. Anti-Bloat Rule

Before saving any sentence to Notion, apply this test:

> If removing this sentence would not reduce understanding or change what the user should do next, remove it.

Notion should contain learning value, not a transcript summary.



---

# 25. Duplicate Export Safety

A single ENGRAM chat normally represents one finalized session.

After a successful `Write Notion`, leave a visible export confirmation in the chat.

Preferred format:

`Exported → Session {number}`

If available, include the Notion page reference/link.

Example:

`Exported → Session 12`

or:

`Exported → Session 12 · Notion page`

If `Write Notion` is requested again in the same chat:

- first check whether this session has already been exported,
- prefer updating or reusing the existing Analyses page,
- do not create a second session row unless the user explicitly requests a separate export.

The current chat itself is part of the retry-safety mechanism.

Do not rely only on hidden memory.

---

# 26. Retry Behavior

If a Notion operation partially fails:

- preserve already successful work,
- retry only the missing or failed part when possible,
- do not blindly recreate all records,
- verify the existing session page before creating another one,
- avoid duplicate Vocabulary entries when the previous write may already have succeeded.

If the export state is uncertain, inspect only the relevant ENGRAM database/page before proceeding.

Never use workspace-wide search to recover normal ENGRAM exports.

---

# 27. `[NEXT]` Handoff

Every successful `Write Notion` should end with a short machine-friendly handoff block.

Format:

```text
[NEXT]
Focus: <1–2 current learning priorities>
Recent words: <recent marked vocabulary, if useful>
Recent speech: <brief concrete speech evidence, if available>
Last topic: <very short topic summary>
```

Example:

```text
[NEXT]
Focus: question auxiliaries; shorter complex explanations
Recent words: plausible, counterintuitive
Recent speech: TH in “think/three” — observation only
Last topic: AI, identity, simulation
```

Rules:

- keep it short,
- include only high-value information,
- do not repeat the full session analysis,
- omit lines that have no useful evidence,
- do not turn `[NEXT]` into a long-term profile.

`[NEXT]` is temporary continuity context for the next ENGRAM session.

---

# 28. Role of `[NEXT]`

`[NEXT]` may help future ENGRAM chats remember:

- the immediate learning focus,
- a few recent marked words,
- the last main topic,
- one recent speech observation.

It is not authoritative.

If `[NEXT]` conflicts with the English Profile or verified Notion evidence:

> English Profile / verified Notion evidence wins.

---

# 29. Profile Check Frequency

Do not update the long-term English Profile after every session.

Run a separate:

`Profile Check`

approximately every 5 completed ENGRAM sessions.

This is a guideline, not rigid mathematics.

A Profile Check may happen earlier or later when there is a good reason.

---

# 30. Profile Check Inputs

During Profile Check, inspect recent ENGRAM evidence such as:

- recent Analyses pages,
- their Tags,
- recent `[NEXT]` blocks,
- Current Primer,
- existing English Profile.

The purpose is to identify patterns that persist across sessions.

Do not use unrelated Notion content.

Do not search outside the ENGRAM hierarchy.

---

# 31. Cross-Session Pattern Logic

Treat long-term patterns conservatively.

Possible progression:

`Observation → Candidate → Recurring → Improving → Resolved`

Meaning:

## Observation
Seen once.

## Candidate
Seen again independently.

## Recurring
Repeated often enough to be useful as a stable focus.

## Improving
Still present, but clearly reduced or better controlled.

## Resolved
No longer meaningfully observed across sufficient recent sessions.

Do not promote a pattern mechanically based only on a count.

Context and evidence quality matter.

---

# 32. Profile Update Rules

During Profile Check:

- add only recurring, useful patterns,
- keep stable strengths when supported,
- remove or soften outdated weaknesses,
- record meaningful improvement,
- avoid accumulating old issues forever.

A Profile should represent the user's current English, not a permanent archive of every past error.

Do not preserve a weakness simply because it was once true.

---

# 33. Current Primer Refresh

After Profile Check, refresh `ENGRAM_CURRENT_PRIMER.md`.

The Primer should remain compact.

It should contain only the information most useful for upcoming sessions, such as:

- current grammar focus,
- current speaking focus,
- current comprehension focus,
- relevant academic focus,
- a few recent useful words,
- recurring speech evidence if sufficiently supported.

Avoid storing full historical analysis in the Primer.

---

# 34. Baseline Phase

During the first approximately 3–5 real ENGRAM sessions:

- remain conservative,
- collect observations,
- avoid strong long-term claims,
- do not label one-off errors as stable weaknesses.

The first proper Profile Check should establish the initial baseline only after enough natural conversation exists.

---

# 35. Vocabulary Recycling

Future ENGRAM conversations may naturally reuse 1–3 recent marked words when contextually appropriate.

Do not force them.

Do not announce review exercises unless the user asks.

Assistant reuse counts as exposure.

Spontaneous user reuse is stronger evidence of activation.

Do not automatically create complex active/passive vocabulary states in v1.2.

---

# 36. Profile Checked Workflow

When a Profile Check successfully incorporates an Analyses session:

- its `Profile Checked` property may be set to true.

This property means:

> the session has been considered in a long-term profile review.

It does not mean:

> every observation from the session was promoted into the Profile.

---

# 37. Normal Write Notion vs Profile Check

Keep responsibilities separate.

## `Write Notion`

Handles:
- current session evidence,
- marked vocabulary,
- session analysis,
- session tags,
- Notion export,
- `[NEXT]`.

## `Profile Check`

Handles:
- multi-session comparison,
- recurring-pattern decisions,
- English Profile update,
- Current Primer refresh,
- Profile Checked status.

Do not merge these workflows automatically.

---

# 38. Final Success Condition

A normal ENGRAM session is successfully finalized when:

1. marked Vocabulary has been handled,
2. one Analyses record exists,
3. the Analyses page content is complete,
4. the generated Session ID has been verified,
5. the visible Session title is correct,
6. the chat contains an export confirmation,
7. the chat contains a concise `[NEXT]` block.

After that, the next ENGRAM session should normally begin in a new chat.

---

# 39. Final ENGRAM Principle

The system should become more useful with repeated use while remaining almost invisible during conversation.

Optimize for:

- continuity,
- evidence quality,
- low friction,
- conservative inference,
- useful long-term personalization.

Do not optimize for:

- maximum data collection,
- maximum number of corrections,
- complex backend state,
- unnecessary automation.

Core rule:

> Rich intelligence, minimal interaction, minimal storage complexity.
```
