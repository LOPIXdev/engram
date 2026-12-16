# ENGRAM v1.1 — Final Planning Specification

**System name:** ENGRAM  
**Expanded description:** Personalized English Conversation & Learning System  
**Version:** v1.1  
**Document status:** Final planning specification / implementation-ready architecture  
**Planning freeze:** Yes  
**Implementation validation:** Required during pilot; platform behavior must be verified in the live account before production lock  
**Primary user:** Single-user personal English learning system  
**Primary environment:** ChatGPT Project + GPT-Live voice sessions + text processing + Notion  
**Primary language policy:** English-first, not English-only  
**Core principle:** **Conversation first. Learning second. Analysis in the background.**

---

# 0. Executive Summary

ENGRAM is a personalized English-learning system built around the user's existing habit of having long, natural, intellectually interesting conversations with ChatGPT Voice/Live.

The system is not designed as a conventional English course. It does not attempt to turn every conversation into a lesson, interrupt every mistake, or create large amounts of documentation.

Instead, ENGRAM converts natural conversation into a controlled learning loop:

> **Live conversation → useful observations → compact session evidence → post-session analysis → Notion learning memory → future personalization → new conversation**

The user should mainly experience:

- natural conversation,
- interesting topics,
- English immersion,
- occasional lightweight commands,
- short explanations when needed.

The system should silently or minimally track useful learning evidence and only perform serious analysis after the Live session.

ENGRAM has four main jobs:

1. **Create a large amount of natural English exposure and speaking practice.**
2. **Capture only useful vocabulary and expressions selected by the user.**
3. **Analyze recurring language and speech patterns without inventing evidence.**
4. **Build a controlled long-term English profile in Notion without creating documentation bloat.**

The architecture deliberately separates:

- **Live speech observation**
- **Transcript-based language analysis**
- **Long-term profile logic**
- **Notion persistence**

This separation is one of the most important safeguards in the system.

---

# 1. Primary Goals

ENGRAM serves three major learning goals.

## 1.1 Natural spoken English

The system should help the user gradually improve:

- spontaneous speaking,
- speaking speed,
- fluency,
- hesitation management,
- natural sentence formation,
- natural American-English phrasing,
- pronunciation,
- word stress,
- sentence stress,
- rhythm,
- intonation,
- listening comprehension,
- ability to discuss abstract subjects,
- ability to think in English instead of mentally translating from Turkish.

The long-term target is not merely “knowing English.”  
It is being able to **use English as a thinking and discussion language**.

## 1.2 General English development

The system should observe and help improve:

- grammar,
- sentence structure,
- question formation,
- tense use,
- articles,
- prepositions,
- connectors,
- complex sentence control,
- vocabulary range,
- word choice,
- collocations,
- expressions,
- naturalness,
- self-correction,
- discourse organization.

The analysis should prioritize **repeated and actionable patterns**, not every small error.

## 1.3 Academic and exam readiness

The user has two important exam-related goals:

1. A university-organized Erasmus English examination.
2. IELTS for future master's applications.

ENGRAM supports these goals without turning all normal Live sessions into exam practice.

The system therefore includes:

- a small **Academic English & Exam Readiness** section in normal session analyses,
- a future separate **Exam Profile** for real exam-specific work,
- strict separation between casual conversation evidence and formal test scoring.

Normal Live conversations may reveal IELTS-relevant or academic-English patterns, but they must **not** generate fake IELTS bands or formal exam scores.

---

# 2. Design Philosophy

## 2.1 Conversation first

The primary experience must feel like:

> “I am discussing something interesting in English.”

It must not feel like:

> “I am continuously taking an English test.”

The assistant should:

- follow the topic naturally,
- ask meaningful follow-up questions,
- respond like a good conversation partner,
- allow humor and informal speech,
- tolerate pauses,
- tolerate fillers,
- avoid unnecessary corrections,
- preserve the intellectual depth of the discussion.

## 2.2 Learning second

Learning features should support the conversation rather than dominate it.

During the Live session:

- corrections are minimal,
- analysis is not dumped on the user,
- vocabulary capture is explicit and user-controlled,
- pronunciation feedback is only immediate when necessary or requested.

After the session:

- evidence is analyzed,
- patterns are selected,
- Notion notes are generated,
- the long-term profile may be updated.

## 2.3 Analysis in the background

The user should not need to manually take notes during normal conversation.

The system should turn useful parts of the conversation into structured learning information after the session.

However, ENGRAM must not assume that Live has a magical permanent hidden notebook.

Anything that must survive the Voice session should be explicitly preserved as visible session output before relying on it later.

---

# 3. English-First, Not English-Only

English is the default language of an ENGRAM session.

Turkish remains allowed as a bridge.

The user may temporarily switch to Turkish when:

- a complex thought cannot be expressed comfortably,
- a word meaning is unclear,
- the user wants a Turkish translation,
- a technical or abstract concept needs clarification,
- the conversation briefly becomes easier in Turkish.

Temporary Turkish must not be treated as:

- failure,
- laziness,
- a negative score,
- a grammar mistake,
- evidence of poor English by itself.

The assistant should naturally return to English afterward.

### Example

User:

> “I don't know how to say this in English… İnsan kendi bilincinin kopyalandığını bilse bile…”

Assistant:

> “You could say: ‘Even if someone knew their consciousness had been copied…’”

Then the discussion continues in English.

---

# 4. Translation Policy

The default vocabulary-learning path is:

> **English word → simple English meaning → concept**

rather than:

> English word → Turkish equivalent → concept

This supports direct English thinking.

Turkish translations are allowed when explicitly requested, but:

- they are temporary conversation aids,
- they are not automatically stored in Notion,
- they do not become the default vocabulary format.

---

# 5. System Architecture

ENGRAM uses four logical layers.

## 5.1 ENGRAM ChatGPT Project

A dedicated ChatGPT Project named:

> **ENGRAM**

should contain the system.

Recommended configuration:

- Voice/Live available inside the Project,
- Project instructions enabled,
- Project sources contain the specification and current primer,
- **Project-only memory selected from the beginning** if available.

Reason:

- ENGRAM should have its own isolated conversational context,
- global personal ChatGPT context should not silently become the authoritative English profile,
- ENGRAM conversations should remain grouped,
- Project instructions should apply only to ENGRAM.

### Memory hierarchy

The authority order is:

1. **Notion ENGRAM Profile — authoritative**
2. **Current Primer — curated working state**
3. **Project-only memory — convenience context**
4. **Current chat history — local working context**

If Project memory conflicts with the Notion profile:

> **Notion wins.**

Project memory is a convenience mechanism, not the source of truth.

### Implementation caution

The Project should preferably be created as Project-only from the beginning.

Even if account UI allows changing the memory mode later, ENGRAM should avoid depending on post-hoc migration behavior.

## 5.2 Live layer

Purpose:

- natural conversation,
- real-time speech interaction,
- listening,
- pronunciation observation,
- rhythm observation,
- stress/intonation observation,
- fluency observation,
- lightweight marking.

Live is **not** responsible for the full deep analysis.

Core principle:

> **Live's job is to preserve speech-only evidence before it disappears from practical context.**

## 5.3 Text processing layer

After Live, the text-capable conversation layer performs the serious analysis.

Its tasks include:

- transcript inspection,
- user/assistant speaker attribution,
- grammar analysis,
- vocabulary usage analysis,
- sentence structure analysis,
- naturalness analysis,
- comprehension-repair analysis,
- evidence filtering,
- ASR/transcription-error checks,
- contradiction checks,
- pattern selection,
- compression,
- long-term profile eligibility checks,
- final Notion rendering.

Core principle:

> **Text model's job is to analyze language carefully and structure the learning output.**

## 5.4 Notion persistence layer

Notion is the long-term controlled memory of ENGRAM.

It stores:

- Vocabulary,
- Analyses,
- English Profile,
- possibly Exam Profile later,
- session metadata,
- persistent session numbering.

Notion is not a full conversation archive.

It stores learning value, not everything that was said.

---

# 6. Chat Organization

A separate chat should not be created for every session.

However, one giant monthly chat may become too large if the user talks frequently.

ENGRAM therefore uses a **hybrid batch rotation**.

Example:

- `ENGRAM Live — Sep 2026 A`
- `ENGRAM Live — Sep 2026 B`
- `ENGRAM Live — Oct 2026 A`

Recommended chat rotation:

- approximately every **8–10 sessions**,
- or earlier if the chat becomes unusually long,
- or when conversation context becomes noisy,
- whichever occurs first.

Notion session numbering is independent from chat rotation.

Example:

- Chat A may contain Sessions 01–08
- Chat B may contain Sessions 09–17
- Chat C may contain Sessions 18–25

Session numbers never reset because a chat changes.

---

# 7. Session Definition

A session is one meaningful English conversation period.

Typical useful duration:

- approximately 30–60 minutes.

Shorter sessions are valid.

Longer sessions are also valid, but if:

- the topic changes significantly,
- the session exceeds roughly 70–90 minutes,
- the conversation becomes cognitively fragmented,
- analysis quality would decrease,

the assistant may make a **soft conversational suggestion**.

Example:

> “We’ve covered quite a lot. We can keep going, or close this session here and start a fresh one.”

This should feel like a natural organizational suggestion, not a teacher interrupting a lesson.

---

# 8. Command Protocol

Commands are intentionally short and distinctive.

Natural conversation should not accidentally trigger them.

## 8.1 `Start English session`

Purpose:

- create a new ENGRAM session boundary,
- switch to English-first behavior,
- activate observation logic.

Assistant acknowledgement:

> **Session started.**

It should then continue naturally.

## 8.2 `Vocab mark`

Purpose:

Mark the currently relevant word, phrase, collocation, or expression.

Assistant acknowledgement:

> **Marked.**

No additional explanation unless requested.

## 8.3 `Idea mark`

Purpose:

Mark a moment where the user knows what they mean but cannot express it naturally in English.

Assistant acknowledgement:

> **Idea marked.**

This usually becomes a natural-expression item in the Analysis rather than a normal Vocabulary record.

## 8.4 `Undo mark`

Purpose:

Remove the most recently created vocabulary or idea mark.

Assistant acknowledgement:

> **Removed.**

## 8.5 `Close English session`

This must preferably be said **while Live is still active**.

It:

- closes the active session boundary,
- captures Live-only speech evidence,
- creates the Voice Observation Capsule,
- marks the session as ready for text processing/export.

It does **not** perform the full deep analysis.

## 8.6 `Recover last English session`

Used when:

- the user forgot to close,
- the app closed,
- connection failed,
- Voice ended unexpectedly,
- Live context could not be properly preserved.

Recovery uses whatever transcript evidence remains.

Speech-only analysis must be omitted or marked incomplete unless it was already preserved.

## 8.7 `Write Notion`

This starts the complete post-session pipeline.

Conceptually it performs:

1. Build Session Packet
2. Validate Session Packet
3. Render final learning notes
4. Write/update Notion
5. Verify persistence
6. Mark session exported

If the connected Notion method requires confirmation or approval, the required approval should be completed.

ENGRAM must not assume that Notion writes are always silent or always approval-free.

---

# 9. Command Collision Protection

Commands should use distinctive phrases such as:

- `Vocab mark`
- `Idea mark`
- `Undo mark`

rather than common conversational phrases such as:

- “mark that”

This reduces false triggers.

Every command should receive a minimal acknowledgement.

The acknowledgement is important because it tells the user the command was understood without disrupting flow.

---

# 10. Visible Session Boundaries

Session state must not depend purely on model memory.

ENGRAM uses visible boundaries.

At session start:

```text
[ENGRAM SESSION START]
```

At close:

```text
[ENGRAM SESSION END | CAPSULE_READY | EXPORT_PENDING]
```

These markers create explicit evidence scope.

The full Session Packet should use only:

> the user utterances between the relevant START and END markers  
> plus the corresponding Voice Observation Capsule  
> plus the existing long-term Profile for comparison only.

Old session utterances are not allowed to become current-session evidence.

---

# 11. Visible State Anchors

ENGRAM uses a small number of visible state markers.

Recommended states:

- `LIVE_ACTIVE`
- `CAPSULE_READY`
- `PACKET_READY`
- `EXPORT_PENDING`
- `EXPORTED`
- `RECOVERED`
- `EXPORT_FAILED`

These are not assumed to be backend-enforced states.

They are **visible protocol anchors** in the chat.

Examples:

```text
[ENGRAM | CAPSULE_READY | EXPORT_PENDING]
```

```text
[ENGRAM | RECOVERED | SPEECH_DATA_INCOMPLETE | EXPORT_PENDING]
```

```text
[ENGRAM | EXPORTED | Session 18]
```

State markers should be used only at important persistence points.

They should not clutter normal conversation.

---

# 12. Pending Session Policy

Default preferred flow:

> Close session → Write Notion → Start next session

However, ENGRAM must not create unnecessary administrative friction.

Therefore multiple pending sessions are allowed.

If a previous session is still pending when a new one starts, the assistant may give a short warning:

> “The previous session hasn’t been exported yet. We can still start a new one.”

It should not hard-block the user.

When `Write Notion` is used without specifying a session:

- default to the **most recently closed pending session**,
- if ambiguity remains, ask one short clarification.

Session boundaries and unique IDs must make multiple pending sessions distinguishable.

---

# 13. Voice Observation Capsule

The Voice Observation Capsule is created at session close while Live evidence is still available.

It should remain short.

Target size:

> approximately 100–200 words maximum in normal cases.

It may contain:

- pronunciation observations,
- word stress observations,
- rhythm observations,
- intonation observations,
- pacing observations,
- hesitation observations,
- fluency observations,
- clearly audible accent patterns,
- marked vocabulary list,
- marked idea count/list,
- uncertainty notes.

It should **not** contain:

- full grammar analysis,
- academic-English analysis,
- complete transcript review,
- long-term profile conclusions,
- IELTS estimates,
- long explanations.

Example:

```markdown
### Voice Observation Capsule

- Pronunciation: TH was inconsistent in a few words; American R was generally clear.
- Rhythm: pauses became longer during complex explanations.
- Intonation: no reliable recurring issue observed.
- Fluency: speech remained continuous despite occasional filler-heavy segments.
- Marked vocabulary: plausible, counterintuitive.
- Marked ideas: 1.
- Uncertain: one possible vowel issue was heard only once and should not be treated as a pattern.

[ENGRAM SESSION END | CAPSULE_READY | EXPORT_PENDING]
```

---

# 14. Speech Evidence vs Transcript Evidence

This distinction is mandatory.

## 14.1 Speech evidence can support

- pronunciation,
- phoneme production,
- stress,
- rhythm,
- intonation,
- pacing,
- hesitation,
- some fluency observations,
- noticeable accent characteristics.

## 14.2 Transcript evidence can support

- grammar,
- syntax,
- sentence structure,
- question formation,
- word choice,
- vocabulary usage,
- repeated phrases,
- fillers that appear in transcript,
- organization,
- discourse,
- academic-language observations.

## 14.3 Forbidden inference

The system must never infer the following from text transcript alone:

- TH pronunciation,
- American R quality,
- vowel quality,
- accent strength,
- stress quality,
- rhythm,
- intonation.

If reliable speech evidence does not exist:

> omit the claim.

---

# 15. ASR / Transcript Guard

Voice transcription can be imperfect.

A single strange transcript line must not automatically become an English correction.

Possible causes include:

- recognition error,
- dropped word,
- punctuation error,
- overlapping speech,
- connection issue,
- actual user error.

Therefore:

> **Never create an important correction from one transcript fragment if it could plausibly be a transcription error.**

Strong correction candidates should preferably have:

- repeated examples,
- clear context,
- independent evidence,
- or supporting Live observation.

---

# 16. Evidence-First Rule

Every analysis claim must be supported by evidence.

Evidence may come from:

1. current-session user utterances,
2. current-session Voice Capsule,
3. already validated long-term patterns.

The system must not invent plausible-sounding weaknesses merely to fill a section.

If a section lacks evidence:

- omit it,
- or internally mark it `NOT_MEASURED`.

---

# 17. Observation vs Inference

ENGRAM should describe what happened before claiming why it happened.

Allowed:

> “You omitted ‘do’ in several questions.”

Not automatically allowed:

> “You do not understand auxiliary verbs.”

The second claim is a stronger interpretation and requires more evidence.

---

# 18. User vs Assistant Attribution

Analysis must distinguish clearly between:

- user language,
- assistant language.

The assistant using an advanced word does not prove that the user knows or actively uses it.

Vocabulary level and active-language profile must be based primarily on user production and explicit comprehension evidence.

---

# 19. Self-Correction Rule

Self-correction is useful evidence.

Example:

> “He go—sorry, he goes…”

This can indicate:

- an initial production error,
- but also active grammatical monitoring.

The system should not record it as a simple failure without considering the correction.

---

# 20. Confidence System

Internal analysis may classify findings as:

- **High confidence**
- **Medium confidence**
- **Low confidence**

High confidence may come from:

- repeated evidence,
- clear pattern,
- strong speech observation.

Medium confidence may come from:

- limited but credible evidence.

Low confidence may come from:

- one occurrence,
- ambiguous transcript,
- noisy audio,
- unclear context.

Final Notion analysis should normally include only useful High or Medium confidence findings.

Low-confidence observations should usually remain internal until future confirmation.

---

# 21. Correction Budget

ENGRAM must not report every error.

Each session should usually contain:

- maximum **3 main improvement patterns**,
- maximum **3 speech/pronunciation observations**,
- maximum **1–3 academic-English observations**,
- exactly **2–3 next-session focus items**.

More detected errors do not justify a longer report.

The goal is selection quality.

---

# 22. Vocabulary Capture Philosophy

Vocabulary is user-controlled.

The assistant must not automatically save every difficult word.

Only explicit `Vocab mark` items are saved.

The user chooses what is worth keeping.

This protects the Vocabulary database from becoming a large unusable dictionary.

---

# 23. Vocabulary Entry Style

A normal Vocabulary entry should be extremely compact.

Target:

> approximately **20–45 words**.

Typical structure:

1. word/expression,
2. part of speech if useful,
3. one simple-English definition,
4. one short contextual example if helpful.

Example:

> **counterintuitive · adjective**  
> Something that seems wrong or surprising at first, even though it may actually be true.  
> *The result seems counterintuitive until you understand the reason.*

Default exclusions:

- Turkish translation,
- long synonym lists,
- antonym lists,
- etymology,
- CEFR labels,
- five examples,
- IELTS score relevance,
- dictionary-like essays.

---

# 24. Vocabulary Canonicalization

To avoid duplicate entries, ENGRAM should distinguish:

- **Display form**
- **Canonical form**
- **Observed form**
- **Type**
- **Sense**

Examples:

Observed:

> `taking it for granted`

Canonical:

> `take something for granted`

Observed:

> `ran`

Canonical:

> `run`

But canonicalization must preserve phrase meaning.

A naive word-level lemmatizer is not enough for expressions.

---

# 25. Vocabulary Sense Separation

Duplicate identity should be based on:

> **canonical form + conversational sense**

Example:

`issue`

Sense A:

> problem/topic

Sense B:

> officially give/publish

These must not be silently merged into one learning entry if the meanings are different.

---

# 26. Vocabulary Types

Recommended internal `Type` values:

- Word
- Phrase
- Expression
- Collocation

Examples:

- `plausible`
- `come to terms with`
- `raise a bigger question`
- `take something for granted`

---

# 27. Idea Mark

`Idea mark` captures a different learning problem.

It means:

> “I know the idea, but I cannot express it naturally.”

Possible stored structure:

- user's intended idea,
- rough user attempt if useful,
- natural English formulation,
- short explanation of why it sounds more natural.

This usually belongs in:

- Natural English,
- Expression Improvement,
- Session Analysis,

not in Vocabulary.

---

# 28. Listening / Comprehension Evidence

ENGRAM must analyze not only production but comprehension.

A separate category should exist:

> **Comprehension Repairs**

Examples of observable evidence:

- “Can you repeat that?”
- “I didn’t understand the last part.”
- “What do you mean by X?”
- asking for simpler English,
- clearly misunderstanding a phrase and correcting it,
- asking for slower speech.

However:

- silence alone is not evidence,
- asking a conceptual question is not automatically a listening problem,
- one repair event is not automatically a recurring weakness.

Long-term comprehension patterns follow the same stability rules as grammar patterns.

---

# 29. Session Packet

The Session Packet is the complete structured analysis object created in text mode.

It is not primarily user-facing.

Suggested fields:

```yaml
session_local_id:
session_date:
start_boundary:
end_boundary:
state:
recovery_status:

dominant_topics:
marked_vocabulary:
marked_ideas:

user_language_evidence:
grammar_observations:
sentence_structure_observations:
naturalness_observations:
vocabulary_usage_observations:
comprehension_repairs:

voice_capsule:
pronunciation_observations:
stress_observations:
rhythm_observations:
intonation_observations:
fluency_observations:

academic_observations:

strength_candidates:
improvement_candidates:
profile_update_candidates:

asr_risk_notes:
ambiguities:
confidence:
evidence_counts:
duplicate_checks:
contradiction_checks:

notion_render_status:
export_status:
```

Exact implementation fields may be simplified, but the conceptual separation should remain.

---

# 30. `Write Notion` Processing Pipeline

`Write Notion` logically performs three major phases.

## Phase A — Build Packet

Inputs:

- current session boundary,
- user utterances,
- Voice Observation Capsule,
- current ENGRAM Profile,
- Current Primer,
- marked items.

Output:

- full Session Packet.

## Phase B — Validate

Validation includes:

1. speaker attribution,
2. session boundary check,
3. ASR suspicion check,
4. speech/transcript evidence separation,
5. evidence count,
6. confidence classification,
7. duplicate finding removal,
8. contradiction check,
9. relevance check,
10. correction-priority selection,
11. profile-update eligibility,
12. privacy minimization,
13. content budget enforcement.

## Phase C — Render and Persist

Produce:

- session title,
- concise Vocabulary entries,
- concise Session Analysis,
- English Profile update only if justified.

Then:

- write/update Notion,
- perform any required approval,
- verify success,
- mark exported.

Final marker:

```text
[ENGRAM | EXPORTED | Session 18]
```

---

# 31. Notion Structure

The primary ENGRAM workspace should contain:

## 31.1 Vocabulary

Purpose:

- compact personal dictionary,
- marked words/expressions only.

Recommended properties:

- Name
- Canonical form
- Observed form
- Type
- Sense
- Simple English meaning
- Context example
- Source Session
- First seen date
- Optional learning status
- Optional last reused date

The page/card content itself should remain minimal.

## 31.2 Analyses

Purpose:

- one compact learning analysis per session.

Each session should appear as a toggle/page/entry.

## 31.3 English Profile

Purpose:

- living long-term model of current English patterns.

It is not a session diary.

## 31.4 Future Exam Profile

Optional later module.

Purpose:

- Erasmus test performance,
- IELTS mock performance,
- reading,
- grammar question types,
- writing tasks,
- timed practice.

This must remain separate from general speaking profile.

---

# 32. Session Title Format

Final format:

> **Session {number} - {short topic summary} - {DD.MM.YYYY}**

Example:

> **Session 12 - Future AI Dangers and Religions - 20.09.2026**

Rules:

- sequential session number,
- number never resets monthly,
- summary in English,
- usually 3–7 words,
- use dominant one or two themes,
- avoid generic wording such as “Discussion About,”
- date uses `DD.MM.YYYY`.

Examples:

- `Session 03 - Simulation Theory and Consciousness - 24.09.2026`
- `Session 11 - Religion, Morality and Society - 08.10.2026`
- `Session 18 - Moving Abroad and Identity - 27.10.2026`
- `Session 26 - AI, Work and the Future - 14.11.2026`

---

# 33. Session Number Authority

Session numbering must not rely on model memory.

The persistent layer is authoritative.

Recommended logic:

- query last exported session number,
- if none exists, first session = `Session 01`,
- otherwise next = previous + 1.

Machine-safe ID and human-visible session number are separate concepts.

Example machine ID:

> `ENG-2026-09-20-A1F7`

Example visible title:

> `Session 12 - Future AI Dangers and Religions - 20.09.2026`

The machine ID should remain stable even if the visible title changes.

---

# 34. Duplicate-Safe / Idempotent Writing

Every Notion write must be safe to retry.

If the same export command runs twice:

- do not create duplicate session entries,
- do not create duplicate Vocabulary entries,
- update or skip existing objects.

If a write partially fails:

- retry must be safe,
- already-created objects should be detected,
- session data should not be lost.

Vocabulary duplicate identity should use:

> canonical form + sense

Session duplicate identity should use:

> unique machine session ID

---

# 35. Notion Session Analysis Format

Recommended user-facing structure:

## Overall English

2–4 sentences.

## What Worked Well

Maximum 2 important points.

## Main Patterns to Improve

Maximum 3 points.

Each pattern should ideally include:

- what happened,
- better version,
- brief explanation.

## Speech & Pronunciation

Only if supported by real Live evidence.

Maximum 1–3 points.

## Comprehension

Only when meaningful evidence exists.

## Academic English & Exam Readiness

Maximum 1–3 useful observations.

## Next Session Focus

Exactly 2–3 practical targets.

Unsupported sections should be omitted rather than filled artificially.

---

# 36. Analysis Length Budget

Normal session:

> approximately **250–400 words**

Very dense or unusually important session:

> maximum around **500 words**

Rule:

> **Longer conversation does not mean longer documentation.**

More evidence should improve:

- confidence,
- prioritization,
- precision.

It should not automatically increase report size.

---

# 37. Analysis Language Style

Notion analysis should use:

> **plain, natural, understandable English**

It should be close to or slightly easier than the user's demonstrated comprehension.

Rules:

- short/medium sentences,
- familiar vocabulary when possible,
- no unnecessary linguistic jargon,
- no childish simplification,
- difficult ideas remain intellectually accurate,
- necessary advanced terms are explained simply.

Core rule:

> **Simplify the language, not the insight.**

Bad:

> “The syntactic instability of subordinate constructions indicates insufficient automatisation.”

Better:

> “When your sentences became longer, you sometimes lost the structure of the sentence. This happened mostly when you were explaining abstract ideas.”

---

# 38. Example Economy

Most corrections need only:

- one real example,
- one corrected version,
- one short explanation.

Example:

> **Question structure**  
> You sometimes said: *“What you think about it?”*  
> More natural: *“What do you think about it?”*  
> This appeared several times, so it is worth focusing on.

No unnecessary exercise dump.

---

# 39. English Profile

The English Profile is the long-term stable representation of learning.

Possible sections:

- Current strengths
- Developing skills
- Recurring grammar patterns
- Naturalness focus
- Pronunciation focus
- Fluency focus
- Comprehension focus
- Academic-English focus
- Recently improved patterns
- Recently activated vocabulary
- Useful passive vocabulary
- Current speaking target
- Current listening target

---

# 40. English Profile Stability Model

A single session must not redefine the profile.

Pattern stages:

## Observation

Seen once.

## Candidate pattern

Seen independently again.

## Recurring pattern

Seen repeatedly across sessions.

## Improving

Previously recurring, now significantly reduced.

## Resolved / retired

No longer observed over sufficient time.

This protects the profile from:

- fatigue,
- one bad session,
- unusual topic difficulty,
- random mistakes,
- transcription errors.

---

# 41. Baseline Period

The first approximately **3–5 real sessions** are baseline-building sessions.

During baseline:

- Session Analyses are produced,
- Vocabulary works normally,
- profile conclusions remain conservative,
- recurring weaknesses should not be declared too early.

The first sessions establish what is normal for the user.

---

# 42. Active vs Passive Vocabulary

Vocabulary knowledge may conceptually progress through:

- New
- Recognized
- Used with help
- Used spontaneously
- Active

This does not need to appear as large visible documentation.

It may remain:

- a small database property,
- or an internal signal.

The objective is not “number of saved words.”

The objective is **conversion from recognition to spontaneous use**.

---

# 43. Invisible Vocabulary Recycling

Future conversations may naturally reuse recently learned vocabulary.

Example:

If the user marked:

> `plausible`

a future discussion may naturally include:

> “Do you think that scenario is actually plausible?”

This should feel like ordinary conversation, not a flashcard session.

---

# 44. Invisible Grammar Recycling

Recurring grammar issues may influence future prompts subtly.

Example recurring issue:

> missing `do/does` in questions.

Future conversation may naturally create opportunities for:

- “What do you think…?”
- “Why do you think…?”
- “How does…?”

The assistant should not announce:

> “Now we will practice auxiliary verbs.”

unless explicitly requested.

---

# 45. Topic Difficulty Map

ENGRAM may gradually track how language performance changes by topic.

Possible topic classes:

- Daily life
- University
- Technology
- Philosophy
- Religion
- Future
- Science fiction
- Abstract argumentation
- Personal stories
- Academic discussion

Possible future insight:

> everyday fluency is strong, but abstract hypothetical explanations produce more hesitation.

This is more useful than one generic English-level label.

---

# 46. Academic English & Exam Readiness

Normal session analysis contains a small academic section when relevant.

Possible topics:

- argument clarity,
- claim/reason/example structure,
- transitions,
- cause/effect language,
- contrast language,
- long sentence control,
- repeated “I think,”
- formal phrasing,
- clarity of explanation.

Example:

> “Your argument was clear, but you relied heavily on ‘I think.’ In academic English, you can also use ‘This suggests that…’ or ‘One possible explanation is…’”

This section must remain secondary.

---

# 47. Erasmus vs IELTS Separation

These are different systems.

## Erasmus

May involve:

- grammar,
- vocabulary,
- reading,
- multiple-choice strategy,
- university-specific format.

A real Exam Profile should be created after obtaining actual exam examples or syllabus information.

## IELTS

Requires:

- formal speaking criteria,
- writing tasks,
- reading,
- listening,
- timed practice,
- mock-test conditions.

Normal ENGRAM conversations may generate:

> IELTS-relevant observations

but not:

> IELTS band scores.

Formal scores require formal test-like evidence.

---

# 48. No Fake Precision

ENGRAM must not casually generate:

- `B2.3`,
- `82% fluency`,
- `IELTS 6.5`,
- pseudo-scientific percentages.

Use descriptive observations unless a proper assessment has been performed.

---

# 49. Monthly / Batch Consolidation

When a chat batch ends, create a compact consolidation.

Do not produce another long report.

Recommended output:

- 2–3 clear improvements,
- 2–3 still-recurring patterns,
- important vocabulary activated,
- important vocabulary still passive,
- 2–3 goals for next batch.

Then update the Current Primer.

---

# 50. Current Primer

The Current Primer is a compact working summary for new ENGRAM chats.

Possible fields:

- top current grammar targets,
- top speech targets,
- current comprehension target,
- recent useful vocabulary,
- academic focus,
- correction preferences,
- current profile version/date.

It should remain short.

Its purpose is operational continuity, not full history.

---

# 51. Privacy and Documentation Minimization

ENGRAM is a language-learning system, not a personal diary.

The user may discuss:

- religion,
- beliefs,
- relationships,
- identity,
- personal life,
- future plans,
- private opinions.

Notion should only store enough content context to support language learning.

Avoid:

- detailed summaries of personal beliefs,
- unnecessary sensitive details,
- long content archives,
- personal psychological interpretation.

A title such as:

> `Religion, Morality and Society`

is enough.

The learning analysis should focus on English performance.

---

# 52. Recovery Scenarios

## Scenario A — User forgets `Close English session`

Use:

> `Recover last English session`

Analyze available transcript.

Speech-only sections may be omitted.

State:

```text
[ENGRAM | RECOVERED | SPEECH_DATA_INCOMPLETE | EXPORT_PENDING]
```

## Scenario B — App closes

Same recovery path.

Do not invent missing audio evidence.

## Scenario C — Internet interruption

Preserve whatever is available.

If session boundary is incomplete, mark recovery state.

## Scenario D — Wrong vocabulary marked

Use:

> `Undo mark`

or correct before export.

## Scenario E — Same word marked again

Check:

- canonical form,
- sense.

Reuse the existing entry where appropriate.

## Scenario F — Notion export fails

Keep the Session Packet.

State:

```text
[ENGRAM | EXPORT_FAILED | EXPORT_PENDING]
```

Retry safely.

## Scenario G — Very short session

Generate only what is supported.

Do not force all headings.

## Scenario H — Very long session

Apply strict compression.

More evidence should increase confidence, not documentation size.

## Scenario I — Session contains mostly Turkish

Analyze only the meaningful English evidence.

Do not fabricate a complete English-performance report.

## Scenario J — No reliable speech evidence

Omit Speech & Pronunciation.

## Scenario K — Multiple pending sessions

Allow them.

`Write Notion` defaults to the newest closed pending session.

Ask only if ambiguous.

## Scenario L — First-ever session

If Notion contains no prior session number:

> assign `Session 01`.

## Scenario M — Duplicate Close command

Before creating a new capsule, check whether the current boundary already contains a completed capsule.

If yes:

- do not generate another capsule,
- return a short acknowledgement.

## Scenario N — Duplicate Write command

Check session machine ID.

If already exported:

- do not create duplicates,
- return/export status.

---

# 53. Quality-Control Pipeline

Before Notion output, run conceptually:

1. Identify current session boundary.
2. Verify speaker attribution.
3. Verify Voice Capsule association.
4. Remove out-of-boundary evidence.
5. Check ASR-risk fragments.
6. Separate speech evidence from transcript evidence.
7. Extract observations.
8. Count/review evidence.
9. Assign confidence.
10. Remove unsupported conclusions.
11. Merge duplicate findings.
12. Resolve contradictions.
13. Select highest-learning-value findings.
14. Apply correction budget.
15. Apply privacy minimization.
16. Apply vocabulary canonicalization.
17. Apply sense disambiguation.
18. Evaluate Profile update eligibility.
19. Apply content-length budget.
20. Rewrite in plain English.
21. Render Notion structure.
22. Execute duplicate-safe persistence.
23. Verify write.
24. Emit final state anchor.

---

# 54. Compression Rule

Before finalizing each Notion analysis:

> **If removing a sentence would not reduce understanding or change what the user should do, remove it.**

This is ENGRAM's primary defense against AI-generated documentation bloat.

---

# 55. Hard Prohibitions

ENGRAM must never:

- invent pronunciation evidence,
- infer accent from transcript alone,
- infer comprehension problems from silence alone,
- create arbitrary IELTS bands,
- create fake CEFR precision,
- treat every one-off error as a recurring weakness,
- save unmarked vocabulary automatically,
- fill every analysis section when evidence is absent,
- archive personal conversation content unnecessarily,
- create long dictionary entries,
- create very long session reports,
- repeat the same correction under several headings,
- punish temporary Turkish use,
- treat assistant vocabulary as user vocabulary,
- let one bad day redefine the English Profile,
- duplicate Notion entries on retry,
- rely on AI memory for session numbering,
- merge different vocabulary senses blindly,
- treat suspicious ASR output as certain evidence.

---

# 56. Recommended Live Interaction Style

During normal Live:

- natural American English,
- casual but intelligent,
- conversational,
- not overly formal,
- not childish,
- not teacher-like,
- responsive to deep subjects,
- tolerant of fillers,
- tolerant of pauses,
- willing to simplify,
- willing to explain words in simple English,
- willing to briefly use Turkish when requested,
- willing to demonstrate pronunciation/accent when asked.

---

# 57. Platform Assumptions

ENGRAM v1.1 is designed around current ChatGPT behavior available in September 2026.

Current assumptions include:

- paid ChatGPT Voice uses GPT-Live-1,
- Voice works inside Projects,
- Project instructions and project sources can influence project conversations,
- Project-only memory can isolate project context,
- Voice sessions produce transcripts in chat history,
- Live/Advanced Voice audio clips are retained for a limited period with the transcript,
- connected Notion capabilities may vary by account, permissions, application/plugin path, and approval settings,
- full technical specification should not be placed entirely inside global Custom Instructions,
- ENGRAM should use Project Instructions plus Project Sources instead.

These are platform dependencies, not immutable truths.

Implementation must verify them in the actual account before production lock.

---

# 58. Project Instruction Strategy

Do not place this full specification into Project Instructions.

Project Instructions should contain only the compact runtime behavior needed during conversation.

Recommended categories:

- ENGRAM identity,
- English-first rule,
- Turkish bridge rule,
- conversation-first rule,
- command definitions,
- acknowledgements,
- do-not-interrupt rule,
- speech-evidence rule,
- Close behavior,
- boundary/state behavior,
- minimal correction behavior.

The complete specification should remain a Project Source file.

---

# 59. Project Source Strategy

Recommended sources:

## `ENGRAM_v1.1_FINAL_PLAN.md`

This document.

## `ENGRAM_CURRENT_PRIMER.md`

Short current working profile.

Potential later sources:

- Exam rules,
- Erasmus sample analysis,
- IELTS rubric notes,
- implementation schema.

---

# 60. State Model

Logical state model:

```text
IDLE
  ↓ Start English session
LIVE_ACTIVE
  ↓ Close English session
CAPSULE_READY / EXPORT_PENDING
  ↓ text packet build
PACKET_READY / EXPORT_PENDING
  ↓ Write Notion
EXPORTED
```

Recovery path:

```text
LIVE_ACTIVE
  ↓ unexpected end
RECOVERY_REQUIRED
  ↓ Recover last English session
RECOVERED / EXPORT_PENDING
```

Failure path:

```text
PACKET_READY
  ↓ failed persistence
EXPORT_FAILED / EXPORT_PENDING
```

This is a protocol state machine, not a guaranteed backend state machine.

Visible markers make it auditable.

---

# 61. Example Full Session Lifecycle

## Start

User:

> “Start English session.”

Assistant:

> “Session started.”

Visible boundary:

```text
[ENGRAM SESSION START]
```

## Conversation

User and assistant discuss:

- simulation theory,
- identity,
- AI,
- religion.

User hears `counterintuitive`.

User:

> “What does counterintuitive mean?”

Assistant explains in simple English.

User:

> “Vocab mark.”

Assistant:

> “Marked.”

Later the user struggles to express an idea.

User:

> “Idea mark.”

Assistant:

> “Idea marked.”

Conversation continues normally.

## Close

User:

> “Close English session.”

Live creates short Voice Capsule.

Then:

```text
[ENGRAM SESSION END | CAPSULE_READY | EXPORT_PENDING]
```

## Export

Later:

> “Write Notion.”

Text phase:

- reads current session only,
- builds Session Packet,
- validates evidence,
- creates concise output,
- queries persistent session number,
- writes Vocabulary,
- writes Analysis,
- updates Profile if justified,
- verifies persistence.

Notion title:

> **Session 12 - Simulation, Identity and AI - 20.09.2026**

Final marker:

```text
[ENGRAM | EXPORTED | Session 12]
```

---

# 62. Example Minimal Vocabulary Output

> **counterintuitive · adjective**  
> Something that seems wrong or surprising at first, even though it may actually be true.  
> *The result seems counterintuitive until you understand the reason.*

No unnecessary extra material.

---

# 63. Example Session Analysis

## Overall English

You explained abstract ideas clearly and stayed in English for most of the conversation. Your fluency remained stable even when the topic became more complex, although your sentences became less organized when you tried to explain several ideas at once.

## What Worked Well

- You gave reasons for your opinions instead of using only short answers.
- You corrected yourself naturally several times without stopping the conversation.

## Main Patterns to Improve

**Question structure**  
You occasionally omitted the auxiliary verb in questions.  
More natural: *“What do you think about that?”*

**Long sentence control**  
Some sentences became difficult to follow because you added several ideas before finishing the first one. Try separating the main claim from the explanation.

## Speech & Pronunciation

Your American /r/ was generally clear. TH was less consistent in a few words, but there was not enough evidence to treat this as a stable pattern yet.

## Academic English & Exam Readiness

Your ideas were strong, but clearer transitions would make abstract arguments easier to follow. Practice connecting a claim to its reason and then to one example.

## Next Session Focus

1. Keep complex explanations in shorter units.
2. Use correct auxiliary structure in questions.
3. Reuse one recently marked expression naturally.

---

# 64. Long-Term Success Criteria

ENGRAM succeeds if, over time:

- English becomes a natural discussion language,
- mental translation decreases,
- spontaneous sentence construction becomes faster,
- complex ideas become easier to express,
- recurring grammar errors decrease,
- pronunciation becomes more controlled,
- rhythm and stress become more natural,
- listening comprehension improves,
- vocabulary moves from recognition to active use,
- marked expressions appear spontaneously later,
- academic explanations become clearer,
- Notion remains readable,
- the user continues enjoying the conversations.

---

# 65. Implementation Validation Gates

Planning is frozen, but implementation must pass a pilot.

Recommended pilot:

- 3–5 real Live sessions,
- at least one normal export,
- one duplicate `Write Notion` attempt,
- one repeated Vocabulary item,
- one `Undo mark`,
- one temporary Turkish switch,
- one `Idea mark`,
- one recovery test,
- one multiple-pending-session case,
- one Notion update test,
- one session-number initialization test,
- one session-number continuation test,
- one Project chat rotation.

Only after these tests should runtime prompts and schemas be considered production-stable.

This is an implementation validation requirement, not an unresolved planning issue.

---

# 66. Frozen v1.1 Decisions

The following are considered final planning decisions for v1.1:

- System name = **ENGRAM**
- Dedicated ChatGPT Project
- Prefer Project-only memory from project creation
- Notion = authoritative long-term state
- Project memory = convenience context only
- Hybrid 8–10 session chat rotation
- English-first, not English-only
- Turkish allowed as a bridge
- Conversation-first behavior
- Distinct command namespace
- Minimal command acknowledgements
- Visible session boundaries
- Visible critical state anchors
- Live produces Voice Observation Capsule only
- Text phase produces full Session Packet
- Speech evidence and transcript evidence strictly separated
- ASR guard enabled
- Comprehension Repairs tracked
- Vocabulary is user-controlled
- Vocabulary stays short
- Canonical form + sense used for duplicate control
- Idea Mark handled separately from Vocabulary
- Notion writes must be idempotent
- Multiple pending sessions allowed with soft warning
- Latest closed pending session is default export target
- Session numbers are persistent and authoritative
- First session number = 01
- Analysis length budget enforced
- Correction budget enforced
- English Profile requires repeated evidence
- First 3–5 sessions = baseline period
- Academic English included only as a small section
- Erasmus and IELTS remain separate exam systems
- No casual IELTS band estimates
- Privacy minimization enforced
- Monthly/batch Primer used for continuity
- Platform assumptions verified during implementation
- Planning is frozen; future changes should come from observed pilot problems, not speculative feature growth.

---

# 67. Final Operating Principles

ENGRAM is governed by the following rules:

> **Conversation first.**  
> **Learning second.**  
> **Analysis in the background.**  
> **English-first, not English-only.**  
> **Never invent evidence.**  
> **Never document everything.**  
> **Never infer speech from text.**  
> **Never confuse assistant language with user ability.**  
> **Prioritize repeated, actionable patterns.**  
> **Simplify language, not insight.**  
> **More evidence should improve accuracy, not report length.**  
> **Notion stores learning value, not conversation history.**  
> **Persistent state beats model memory.**  
> **Notion is authoritative.**  
> **The system should remain useful even when individual platform features fail.**

---

# 68. Final Planning Status

**ENGRAM v1.1 planning is complete.**

The architecture is considered implementation-ready.

No additional planning feature is required before technical setup.

The next phase is implementation:

1. Create/configure the ENGRAM Project.
2. Verify Project-only memory behavior in the actual account.
3. Create compact Project Instructions.
4. Add this specification as a Project Source.
5. Define exact Session Packet schema.
6. Define Current Primer schema.
7. Build the Notion databases/pages.
8. Verify Notion read/write/update capabilities.
9. Implement duplicate-safe session and vocabulary logic.
10. Test command/state behavior.
11. Run the 3–5 session pilot.
12. Adjust only observed implementation problems.
13. Freeze runtime configuration.

**Planning status: READY.**
