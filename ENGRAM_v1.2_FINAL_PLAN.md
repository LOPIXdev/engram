# ENGRAM v1.2 — Final Planning Specification

**System name:** ENGRAM  
**Version:** v1.2  
**Status:** Final planning specification / implementation-ready  
**Implementation status:** Ready for pilot validation  
**Primary environment:** ChatGPT Project + GPT-Live + text analysis + Notion  
**Primary use case:** Natural spoken-English development with lightweight capture, post-session analysis, long-term personalization, and academic-English support  
**Core principle:** **Rich intelligence, minimal interaction, minimal storage complexity.**

---

# 1. Purpose

ENGRAM is a personalized English-learning system designed around one core behavior:

> **Have natural, interesting English conversations that the user already wants to have, then convert only the useful learning signals into a compact long-term learning system.**

The system is not a traditional English course.

It is designed for someone who already enjoys discussing topics such as:

- artificial intelligence,
- future scenarios,
- religion,
- philosophy,
- consciousness,
- simulation theory,
- science fiction,
- society,
- university life,
- travel,
- personal ideas,
- everyday questions.

Instead of separating “English study” from real life, ENGRAM turns those conversations into the learning environment.

The goal is for English to gradually become:

> **a language used to think, discuss, reason, and understand — not only a language translated from Turkish.**

---

# 2. Main Learning Goals

ENGRAM serves four connected goals.

## 2.1 Natural spoken English

Improve:

- spontaneous speaking,
- fluency,
- speaking speed,
- hesitation management,
- natural sentence formation,
- natural American-English phrasing,
- pronunciation,
- rhythm,
- stress,
- intonation,
- listening comprehension,
- ability to stay in English during complex discussions,
- ability to express abstract ideas without mentally translating every sentence.

## 2.2 General English

Improve:

- grammar,
- sentence structure,
- question formation,
- tense use,
- articles,
- prepositions,
- connectors,
- complex sentence control,
- word choice,
- collocations,
- vocabulary,
- natural expressions,
- self-correction,
- discourse organization.

## 2.3 Academic English

Support:

- clearer argument structure,
- claim → reason → example organization,
- cause/effect language,
- contrast language,
- transitions,
- formal but natural phrasing,
- longer sentence control,
- comprehension of denser explanations.

Academic English should remain a **small secondary layer** inside normal ENGRAM analysis.

## 2.4 Exam readiness

ENGRAM supports, but does not replace, separate preparation for:

- the university Erasmus English exam,
- future IELTS preparation.

Normal ENGRAM sessions must never generate fake IELTS bands or formal exam scores.

Formal exam preparation remains a separate track.

---

# 3. Core Philosophy

## 3.1 Conversation first

The user should feel:

> “I am having a real conversation in English.”

Not:

> “I am continuously being examined.”

The assistant should:

- behave like a natural conversation partner,
- respond intelligently,
- follow the topic,
- allow humor,
- tolerate pauses,
- tolerate fillers,
- avoid unnecessary corrections,
- avoid turning every error into a lesson.

## 3.2 Learning second

The learning system should support the conversation rather than dominate it.

During Voice:

- corrections are minimal,
- marking is optional,
- pronunciation analysis is minimal,
- teaching behavior is intentionally restrained.

After Voice:

- the serious analysis happens,
- Notion is updated,
- patterns are evaluated,
- long-term memory is refined.

## 3.3 Analysis in the background

The user should not manually take notes.

The system should do the organizational work.

However, ENGRAM must never pretend that hidden state is perfectly reliable.

Anything critical must be:

- explicitly written,
- stored in Notion,
- or preserved in a short visible handoff.

---

# 4. English-First, Not English-Only

English is the default language.

Turkish is allowed as a bridge.

The user may switch briefly to Turkish when:

- a complex idea is difficult to express,
- a word meaning is unclear,
- Turkish meaning is explicitly requested,
- the conversation temporarily becomes easier in Turkish.

Temporary Turkish is **not**:

- a failure,
- a negative score,
- a grammar error,
- proof of low English ability.

The assistant should naturally return to English afterward.

Example:

User:

> “I don't know how to say this in English… İnsan kendi bilincinin kopyalandığını bilse bile…”

Assistant:

> “A natural way to say it is: ‘Even if someone knew their consciousness had been copied…’”

Then the real discussion continues.

---

# 5. Translation Policy

Default vocabulary learning path:

> **English → simple English meaning → concept**

Not:

> English → Turkish → concept

Turkish translation remains available when explicitly requested.

Turkish meanings are not automatically written to Notion.

---

# 6. ENGRAM Project Architecture

ENGRAM should live inside a dedicated ChatGPT Project named:

> **ENGRAM**

Recommended configuration:

- Voice enabled,
- Project Instructions enabled,
- Project-only memory selected from the beginning if available,
- only lightweight runtime material kept in active Project context.

---

# 7. Memory Hierarchy

ENGRAM uses multiple memory layers, but they have different authority.

## 7.1 Notion English Profile

**Authoritative long-term source of truth.**

Contains:

- recurring patterns,
- current strengths,
- current targets,
- stable pronunciation observations,
- comprehension trends,
- academic-English focus,
- long-term improvements.

## 7.2 Current Primer

Compact curated working state.

Contains only what the next sessions need.

Example:

- current grammar focus,
- current speaking focus,
- recent recurring speech issue,
- recent useful vocabulary,
- academic focus.

## 7.3 `[NEXT]` handoff

Short session-to-session continuity signal.

Contains:

- next focus,
- recent words,
- recent topic,
- useful speech observation.

## 7.4 Project-only memory

Convenience context only.

It can help new chats reference earlier ENGRAM chats.

It is **not** the authoritative profile.

If Project memory conflicts with Notion:

> **Notion wins.**

---

# 8. New Chat = New Session

This is a central v1.2 simplification.

Every ENGRAM session should normally begin in a **new chat inside the ENGRAM Project**.

Therefore:

> **1 chat = 1 session**

Benefits:

- no Start command,
- no chat-internal session boundary logic,
- no session contamination,
- no giant month-long transcript,
- easier export logic,
- easier retry logic,
- easier context management.

The chat itself becomes the session boundary.

---

# 9. Daily User Workflow

Normal usage should be extremely simple.

## Step 1 — Open ENGRAM Project

Create:

> **New Chat**

## Step 2 — Open Voice

No `Start English session` command is required.

The user can immediately begin:

> “Bro, I was thinking about something…”

## Step 3 — Talk naturally

The conversation may include:

- future,
- religion,
- science,
- university,
- AI,
- personal ideas,
- philosophy,
- casual topics,
- mixed topics.

The assistant should not constantly teach.

## Step 4 — Optional `Vocab mark`

Used only when the user wants to save a word or expression.

Command:

> **Vocab mark**

Assistant must reply:

> **Marked: <exact word or phrase>.**

Example:

> **Marked: counterintuitive.**

This explicit echo prevents ambiguity and reduces ASR-related vocabulary errors.

## Step 5 — Optional `Idea mark`

Used when:

> “I know what I mean, but I cannot say it naturally.”

Command:

> **Idea mark**

Assistant must:

1. acknowledge,
2. immediately provide the natural English formulation,
3. continue the conversation.

Example:

> **Idea marked. A natural way to say it is: “Even if someone knew their consciousness had been copied, would they still feel that the copy was really them?”**

This learning happens immediately inside the conversation.

## Step 6 — Optional `Finish ENGRAM`

Near the end of Voice, the user may say:

> **Finish ENGRAM**

This is recommended but not mandatory.

Purpose:

Capture speech-only observations that may not survive in transcript form.

The assistant should return **maximum 1–2 useful speech notes**.

Every note must:

- name a concrete word, phrase, or repeated moment,
- describe what was actually heard,
- avoid generic praise,
- avoid scores.

If nothing clear was heard:

> **No clear speech pattern.**

Then stop.

## Step 7 — Exit Voice

The user leaves Voice.

## Step 8 — Type `Write Notion`

In the same chat:

> **Write Notion**

This triggers:

- transcript analysis,
- marked vocabulary extraction,
- Idea mark extraction,
- optional speech-note use,
- compact session analysis,
- Notion write/update,
- `[NEXT]` handoff creation.

Then the session is finished.

---

# 10. Minimal Command Set

The final user-facing ENGRAM command set is:

## `Vocab mark`

Save the current word/expression.

Response:

> `Marked: <exact item>.`

## `Idea mark`

Save a natural-expression gap.

Response:

> `Idea marked.`

Then immediately give the natural expression.

## `Finish ENGRAM`

Optional Voice closing command.

Produces:

- maximum 1–2 evidence-grounded speech notes,
- or `No clear speech pattern.`

## `Write Notion`

Text-mode export and analysis command.

---

# 11. Removed Commands

The following are intentionally removed from v1.2:

- Start English session
- Close English session
- Recover last English session
- Undo mark
- explicit chat-level state machine commands
- monthly rotation commands

Reasons:

- one chat already defines one session,
- recovery should be automatic,
- incorrect marks can be excluded during `Write Notion`,
- fewer commands reduce friction,
- system management should never become the user's job.

---

# 12. If `Finish ENGRAM` Is Forgotten

Nothing breaks.

`Write Notion` still performs:

- grammar analysis,
- naturalness analysis,
- vocabulary analysis,
- Idea mark analysis,
- academic-English analysis,
- comprehension analysis.

The only limitation:

> speech/pronunciation analysis may be unavailable.

The system must not reconstruct pronunciation from transcript.

No separate recovery command is required.

---

# 13. Speech Notes

Speech analysis is deliberately conservative.

## Rules

Each note must:

- mention a concrete word/phrase/repeated event,
- be based on actual Live audio,
- avoid vague praise,
- avoid broad accent scoring.

Good:

> “In ‘think’ and ‘three,’ the TH sound shifted toward another consonant several times.”

Bad:

> “Your accent sounded natural overall.”

Bad:

> “Pronunciation: 8/10.”

## Maximum

Normal session:

> **0–2 speech notes**

If nothing reliable exists:

> **No clear speech pattern.**

---

# 14. Speech Evidence vs Transcript Evidence

This distinction remains strict.

## Audio may support:

- pronunciation,
- phoneme observations,
- stress,
- rhythm,
- intonation,
- pacing,
- hesitation,
- some fluency observations.

## Transcript may support:

- grammar,
- syntax,
- vocabulary usage,
- sentence structure,
- question formation,
- naturalness,
- fillers visible in transcript,
- academic organization,
- comprehension-repair events.

---

# 15. Forbidden Speech Inference

Never infer from transcript alone:

- TH pronunciation,
- American R quality,
- vowel quality,
- accent strength,
- rhythm,
- stress,
- intonation.

If no reliable audio observation exists:

> omit speech analysis.

---

# 16. ASR / Transcript Reliability Guard

Voice transcript is useful but imperfect.

Potential issues:

- recognition error,
- dropped words,
- punctuation reconstruction,
- silent normalization,
- correction of user mistakes,
- rare-word misrecognition,
- filler deletion,
- overlap errors.

Therefore:

> **Transcript is evidence, not ground truth.**

Important grammar conclusions should not be based on one suspicious line.

---

# 17. Silent Normalization Risk

A special v1.2 safeguard:

Speech recognition may sometimes convert imperfect spoken English into cleaner written text.

Therefore:

> lack of visible transcript error does not prove lack of spoken error.

ENGRAM must never say:

> “Your grammar was perfect because the transcript had no errors.”

---

# 18. Cross-Session Replication Rule

A long-term weakness should normally require evidence across multiple sessions.

Default principle:

> **Cross-session replication is required before a pattern becomes part of the English Profile.**

Typical pathway:

1. observed in one session,
2. seen again independently,
3. confirmed as recurring.

Exact counts are guidance, not rigid mathematics.

---

# 19. Vocabulary Philosophy

Vocabulary remains:

> **small, user-selected, useful**

The system must not save every unknown word.

Only explicit `Vocab mark` items are written.

---

# 20. Vocabulary Output Style

Each entry should normally contain:

- Word / Expression
- Simple English Meaning
- One Example
- Date
- Session

Optional:

- Type, if cheap to store.

Visible output should remain minimal.

Example:

> **counterintuitive**  
> Something that seems wrong or surprising at first, even though it may actually be true.  
> *The result seems counterintuitive until you understand the reason.*

---

# 21. Vocabulary Length

Typical entry:

> **20–45 words**

Avoid by default:

- long synonym lists,
- antonyms,
- etymology,
- CEFR labels,
- many examples,
- IELTS relevance,
- Turkish translation,
- dictionary essays.

---

# 22. Duplicate Philosophy

v1.2 intentionally avoids expensive per-word backend logic.

Preferred behavior:

- perform cheap duplicate checks when practical,
- reuse existing entries when clearly detected,
- avoid multi-step lookups for every word.

If uncertain:

> a small duplicate is acceptable.

Principle:

> **A duplicate word is better than a fragile or slow workflow.**

---

# 23. Minimal Backend Metadata

Start with only useful low-cost fields.

Recommended:

- Word / Expression
- Meaning
- Example
- Date
- Session
- Optional Type

Do not require in v1.2:

- complex sense database,
- active/passive status updates every session,
- last_seen updates,
- expensive per-item searches,
- elaborate lexical normalization pipelines.

These may be added later only if real usage proves them necessary.

---

# 24. Simple Surface, Slightly Richer Backend

ENGRAM can keep some invisible metadata if it is cheap.

Examples:

- source session,
- date,
- basic type,
- export reference.

However:

> backend complexity must never make normal `Write Notion` slow or approval-heavy.

---

# 25. Idea Mark Handling

`Idea mark` is not standard Vocabulary.

It captures:

- intended meaning,
- natural English expression,
- optionally the user's rough attempt,
- short explanation only if useful.

It belongs mainly in:

- Natural English,
- Session Analysis,
- future expression review.

---

# 26. Listening / Comprehension Evidence

ENGRAM should track comprehension only from observable repair events.

Possible evidence:

- “Can you repeat that?”
- “I didn’t understand the last part.”
- “What do you mean by X?”
- “Can you explain that more simply?”
- asking for slower speech,
- clearly correcting a misunderstanding.

Not evidence by itself:

- silence,
- slow response,
- conceptual disagreement,
- asking a deeper question.

---

# 27. Notion Architecture

ENGRAM uses three main long-term areas.

## 27.1 Vocabulary

Compact personal dictionary.

## 27.2 Analyses

One concise learning analysis per session.

## 27.3 English Profile

Long-term stable profile.

Updated periodically, not every session.

## 27.4 Future Exam Profile

Separate future module for:

- Erasmus,
- IELTS,
- reading,
- grammar-test performance,
- mock tasks,
- timed practice.

---

# 28. Session Title Format

The preferred visible format remains:

> **Session {number} - {short topic summary} - {DD.MM.YYYY}**

Example:

> **Session 12 - Future AI Dangers and Religions - 20.09.2026**

Rules:

- session number remains,
- title stays short,
- summary usually 3–7 words,
- date uses `DD.MM.YYYY`,
- dominant topic(s) only.

---

# 29. Session Numbering

Session number should be generated by the persistent storage layer if practical.

Preferred implementation:

- Notion native Unique ID or equivalent,
- prefix such as `S`,
- user-facing title may convert `S12` into `Session 12`.

The model should not manually guess the next number if Notion can provide it.

If the connector cannot support this cleanly:

- use the simplest reliable alternative.

---

# 30. Export Reference

After successful `Write Notion`, the chat should receive a short export confirmation.

Example:

> **Exported → Session 12**

If a Notion page reference/link is available:

> **Exported → Session 12 · [Notion page]**

If `Write Notion` is accidentally repeated in the same chat:

- prefer update/reuse,
- avoid new duplicate session creation.

Because:

> one chat = one session.

---

# 31. Notion Write Philosophy

The export must prioritize:

1. reliability,
2. speed,
3. low approval friction,
4. readability.

Avoid workflows that require many tool calls per vocabulary item.

The user experience should remain:

> **Write Notion → brief processing → done**

---

# 32. Session Analysis Length

Final v1.2 target:

> **150–250 words normally**

Dense session:

> up to roughly **300 words**

The report should be:

> compact but not shallow.

---

# 33. Session Analysis Structure

Use only sections that have evidence.

Recommended:

## Overall English

2–3 concise sentences.

## What Worked Well

Maximum 1–2 points.

## Main Patterns to Improve

Maximum 2–3 patterns.

Each may include:

- real example,
- natural correction,
- brief explanation.

## Speech

Only if `Finish ENGRAM` produced reliable notes.

Maximum 1–2.

## Comprehension

Only if meaningful repair events occurred.

## Academic English & Exam Readiness

Maximum 1–2 useful notes.

## Next Focus

Exactly 2 practical priorities.

---

# 34. Analysis Language

Use:

> **plain, natural, understandable English**

The explanation language should be:

- near the user's comprehension level,
- slightly easier when needed,
- direct,
- precise.

Rule:

> **Simplify the language, not the insight.**

---

# 35. Example Economy

Most corrections need only:

1. one real example,
2. one corrected version,
3. one short explanation.

Avoid exercise dumps.

---

# 36. Correction Budget

Per session:

- maximum 2–3 main patterns,
- maximum 1–2 speech notes,
- maximum 1–2 academic notes,
- exactly 2 next-focus items.

The goal is not maximal error detection.

The goal is:

> **highest learning value per sentence.**

---

# 37. `[NEXT]` Handoff

Every successful `Write Notion` should end with a short handoff block.

Example:

```text
[NEXT]
Focus: question auxiliaries; shorter units for complex ideas
Recent words: counterintuitive, plausible
Speech: TH in "think/three" — observation only
Last topic: simulation, identity, AI
```

Purpose:

- give the next Project chat a compact high-signal summary,
- reduce dependence on long transcripts,
- support continuity,
- reduce need for manual Primer updates.

---

# 38. `[NEXT]` Is Not the English Profile

`[NEXT]` is temporary operational context.

It may include:

- recent observations,
- recent words,
- current focus.

It is not automatically authoritative.

Only recurring evidence should enter the English Profile.

---

# 39. Profile Check

The English Profile is **not updated after every session**.

Instead:

> approximately every **5 sessions**

run:

> **Profile Check**

Purpose:

- compare recent Analyses,
- count recurring tags/patterns,
- confirm what is stable,
- identify improvement,
- update the English Profile,
- refresh the Current Primer.

---

# 40. Pattern Tags

Each session analysis may carry a few lightweight internal tags.

Example controlled vocabulary:

- `question-aux`
- `articles`
- `prepositions`
- `long-sentence`
- `tense`
- `fillers`
- `word-choice`
- `argument-structure`
- `th-pronunciation`
- `rhythm`
- `dense-listening`
- `natural-expression`

Tags are evidence signals.

They are not automatic diagnoses.

---

# 41. English Profile Stability

Profile progression:

## Observation

Seen once.

## Candidate

Seen independently again.

## Recurring

Repeated across sessions.

## Improving

Clearly less frequent.

## Resolved

No longer observed over sufficient time.

Frequency supports judgment but does not replace context.

---

# 42. Current Primer

Updated mainly during Profile Check.

Should contain only current high-value information.

Example:

```text
Current focus:
- question auxiliaries
- shorter complex explanations

Speech:
- TH inconsistency in think/three, observed across 2 sessions

Comprehension:
- dense abstract explanations occasionally need simplification

Academic:
- clearer claim → reason → example structure

Recent useful vocabulary:
- counterintuitive
- plausible
- take something for granted
```

---

# 43. Invisible Vocabulary Recycling

When contextually natural, Live may reuse:

> **1–3 recent marked words or expressions**

Rules:

- never force them,
- never announce “practice time,”
- use only if natural for the topic.

The most valuable signal is not that the assistant reused the word.

It is whether:

> **the user later begins using it spontaneously.**

---

# 44. Invisible Grammar Recycling

If a recurring pattern exists, Live may naturally create opportunities to use improved structures.

Example:

Recurring issue:

> auxiliary omission in questions.

Future conversation may naturally invite:

- “What do you think…?”
- “Why do you think…?”
- “How does…?”

No explicit grammar drill is required.

---

# 45. Academic English Section

Normal ENGRAM remains conversational.

Academic section may note:

- unclear argument organization,
- overuse of “I think,”
- weak transitions,
- long uncontrolled sentences,
- unclear cause/effect,
- strong abstract reasoning,
- useful formal phrasing.

Keep it short.

---

# 46. Erasmus vs IELTS

These remain separate.

## Erasmus

Later separate work may include:

- grammar,
- vocabulary,
- reading,
- multiple choice,
- exam-specific patterns.

## IELTS

Later separate work may include:

- speaking mocks,
- writing tasks,
- reading,
- listening,
- timed practice.

ENGRAM does not produce IELTS band scores from casual chat.

---

# 47. Privacy Rule

ENGRAM is not a diary.

Even if the conversation includes:

- religion,
- identity,
- relationships,
- beliefs,
- private opinions,
- personal experiences,

Notion should preserve only what is necessary for language learning.

Avoid detailed content summaries.

---

# 48. Full Spec Placement

The full ENGRAM planning document should **not** be an always-active Project Source for Live unless testing proves it is useful.

Reason:

- too large,
- unnecessary runtime context,
- risk of behavior leakage,
- unnecessary complexity.

Preferred runtime Project context:

- short Project Instructions,
- Current Primer,
- recent Project chats / `[NEXT]`.

The full spec remains the master design document.

---

# 49. Project Instructions Scope

Project Instructions should contain only the rules needed during actual use.

Recommended runtime rules:

- natural American English,
- conversation first,
- English-first, Turkish allowed,
- do not interrupt,
- do not overcorrect,
- explain words simply,
- Vocab mark behavior,
- Idea mark behavior,
- Finish ENGRAM behavior,
- recent-word natural reuse,
- no generic pronunciation praise,
- no fake scores.

---

# 50. Pilot Before Runtime Freeze

Planning is final.

Runtime behavior must still pass a small pilot.

Pilot size:

> **3 real sessions**

At least one session:

> **45+ minutes**

---

# 51. Pilot Question 1 — Does Live Follow Instructions?

Check:

- English-first behavior,
- low interruption,
- correct `Marked: <item>` format,
- correct `Idea mark`,
- Turkish bridge behavior,
- no teacher drift.

---

# 52. Pilot Question 2 — Does Speech Note Work?

In one pilot session, intentionally create a clear test.

Example:

deliberately say something like:

- `think` closer to `sink`,
- `three` closer to `tree`.

Then use:

> `Finish ENGRAM`

Pass condition:

- note names the actual word/phrase,
- note describes the specific observed issue.

Fail condition:

> generic “Your pronunciation was good but TH needs work.”

If the same vague speech note repeats across sessions:

> speech-note feature should be reduced or removed.

---

# 53. Pilot Question 3 — Does Instruction Drift Occur?

In the 45+ minute session compare:

- first 10 minutes,
- last 10 minutes.

Check:

- more interruptions?
- more corrections?
- teacher-like behavior?
- Vocab mark format degraded?
- Turkish policy forgotten?
- excessive verbosity?

---

# 54. Pilot Question 4 — Does Notion Export Work Smoothly?

Measure:

- export duration,
- number of approvals,
- duplicate errors,
- incorrect fields,
- missing vocabulary,
- session title quality.

Goal:

> low-friction export.

If `Write Notion` requires many repeated calls or approvals:

> simplify the backend before adding more automation.

---

# 55. Pilot Question 5 — Does Cross-Chat Continuity Work?

Open the next ENGRAM chat.

Observe whether Live can use:

- recent Project context,
- `[NEXT]`,
- current Primer.

If cross-chat continuity is weak:

- strengthen Primer usage,
- do not depend on raw Project memory alone.

---

# 56. Success Criteria

ENGRAM succeeds long-term if:

- the user keeps wanting to use it,
- management overhead remains near zero,
- English becomes easier to think in,
- speaking becomes more spontaneous,
- recurring grammar patterns decrease,
- listening improves,
- marked vocabulary appears naturally later,
- complex ideas become easier to explain,
- academic structure improves,
- pronunciation feedback remains concrete,
- Notion remains readable,
- analyses remain useful months later.

---

# 57. Anti-Bloat Rule

Before saving a sentence to Notion:

> **If removing it would not reduce understanding or change what the user should do, remove it.**

This rule applies to:

- vocabulary,
- analysis,
- academic notes,
- `[NEXT]`,
- Profile.

---

# 58. Hard Prohibitions

ENGRAM must never:

- invent speech evidence,
- infer accent from transcript,
- infer listening problems from silence,
- score accent numerically,
- invent IELTS bands,
- invent CEFR precision,
- save every unknown word,
- over-document sessions,
- repeat the same correction across multiple sections,
- punish Turkish use,
- treat assistant vocabulary as user ability,
- let one session redefine the profile,
- treat transcript as perfect ground truth,
- add backend complexity without proven benefit,
- turn the system into administrative work.

---

# 59. Final Runtime Flow

The complete v1.2 daily workflow is:

```text
ENGRAM Project
    ↓
New Chat
    ↓
Voice
    ↓
Natural conversation
    ↓
Optional: Vocab mark
    ↓
Optional: Idea mark
    ↓
Optional: Finish ENGRAM
    ↓
Exit Voice
    ↓
Write Notion
    ↓
Compact analysis
    ↓
Vocabulary
    ↓
Session Analysis
    ↓
Session number/title
    ↓
Export confirmation
    ↓
[NEXT]
    ↓
New Chat next time
```

Approximately every 5 sessions:

```text
Profile Check
    ↓
English Profile update
    ↓
Current Primer refresh
```

---

# 60. Final User Experience

The user should experience ENGRAM as:

> **Open Project → New Chat → Voice → talk → occasionally mark something → optionally finish → Write Notion → done.**

Everything else is system logic.

The user should not feel responsible for:

- state management,
- session boundaries,
- manual note taking,
- vocabulary organization,
- profile maintenance,
- transcript review,
- duplicate management,
- academic tagging.

---

# 61. Final Design Principles

ENGRAM v1.2 is governed by:

> **Conversation first.**  
> **Learning second.**  
> **Analysis after the conversation.**  
> **English-first, not English-only.**  
> **Rich intelligence, minimal interaction.**  
> **Minimal storage complexity.**  
> **Never invent evidence.**  
> **Never infer speech from text.**  
> **Prefer repeated evidence over one-off impressions.**  
> **Keep vocabulary short.**  
> **Keep analysis compact but useful.**  
> **Use Project memory as convenience, not truth.**  
> **Use Notion as long-term authority.**  
> **Use `[NEXT]` for short-term continuity.**  
> **Update Profile periodically, not constantly.**  
> **Do not solve future complexity before it exists.**  
> **The system must remain easier than the learning it supports.**

---

# 62. Final Status

**ENGRAM v1.2 planning is complete.**

The system is ready for technical implementation and a 3-session pilot.

No further speculative feature design is required before implementation.

Any v1.2 changes after this point should come from:

- real pilot behavior,
- actual Project behavior,
- actual Voice behavior,
- actual Notion connector/API behavior,
- real friction observed during use.

**Planning status: FINAL.**
