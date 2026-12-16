# Personal English Live Learning System — Final Planning Specification (v1.0)

**Status:** Planning complete / implementation-ready  
**Primary use:** Long-form natural English conversation practice with ChatGPT Live, lightweight vocabulary capture, post-session analysis, Notion-based long-term learning memory, and gradual academic-English support for Erasmus and later IELTS preparation.  
**Design philosophy:** Conversation first, learning second, analysis in the background.

---

## 1. Purpose

This system is designed to turn natural ChatGPT Live conversations into a long-term, personalized English-learning loop without making each conversation feel like a lesson.

The user already enjoys discussing topics such as:

- future scenarios,
- artificial intelligence,
- religion,
- philosophy,
- consciousness,
- simulation hypotheses,
- science fiction,
- university life,
- society,
- personal ideas,
- everyday questions.

The system uses those naturally interesting conversations as the main source of English exposure and practice.

The core idea is not to create a traditional vocabulary notebook or grammar course. Instead, it creates a continuous loop:

**Speak → Observe → Analyze → Preserve → Reuse → Improve → Speak again**

The user should mostly experience a normal, interesting conversation. The learning infrastructure should remain mostly invisible during the conversation and become visible only when useful.

---

## 2. Main Learning Goals

The system supports three related but separate goals.

### 2.1 Natural spoken English

Primary goals:

- speaking more fluently,
- reducing hesitation,
- improving spontaneous sentence production,
- improving listening comprehension,
- improving natural American-English phrasing,
- developing a more natural rhythm,
- improving pronunciation,
- improving stress and intonation,
- increasing confidence when discussing complex ideas,
- reducing dependence on Turkish translation.

### 2.2 General English development

The system should help improve:

- grammar,
- sentence structure,
- vocabulary,
- word choice,
- collocations,
- natural expressions,
- question formation,
- linking ideas,
- complex explanations,
- self-correction ability.

### 2.3 Academic and exam readiness

The system must support, but not be dominated by:

- the user's university Erasmus English examination,
- academic English,
- later IELTS preparation.

Natural Live conversation remains the main immersion system. Exam-specific preparation should exist as a separate layer rather than taking over normal conversation.

---

# 3. Core Design Principles

## 3.1 Conversation first

The user should be able to open Live and begin with something as simple as:

> “Bro, I was thinking about something…”

The assistant should behave primarily as a natural conversation partner.

It should not constantly interrupt the user with:

- grammar corrections,
- pronunciation lectures,
- vocabulary exercises,
- exam advice,
- scoring,
- CEFR labels,
- unnecessary teaching commentary.

Learning should occur around the conversation rather than replacing it.

---

## 3.2 English-first, not English-only

English is the default language during English sessions.

However, Turkish is allowed when useful.

The user may temporarily switch to Turkish when:

- a thought is too difficult to express,
- a word meaning is urgently needed,
- a complicated concept needs clarification,
- the conversation temporarily becomes easier in Turkish,
- the user explicitly asks for a Turkish meaning.

Temporary Turkish usage must **not** be treated as failure or as a negative English-performance score.

The system should naturally guide the conversation back to English afterward.

If the user expresses an idea in Turkish because they cannot express it in English, the assistant may briefly provide a natural English version and then continue the real discussion.

Example:

User:

> “I don't know how to say this in English… İnsan kendi bilincinin kopyalandığını bilse bile…”

Assistant:

> “You could say: ‘Even if someone knew their consciousness had been copied…’”

Then the discussion continues in English.

---

## 3.3 English meaning should usually be learned through English

Vocabulary learning should normally follow:

**English word → simple English concept**

rather than:

**English word → Turkish translation → concept**

Turkish meanings remain available when explicitly requested, but they are not automatically written into Notion vocabulary notes.

---

## 3.4 Natural conversation must remain enjoyable

The user should not feel that every sentence is being judged.

The assistant should not make the user feel as though they are taking a continuous oral exam.

The system must preserve:

- curiosity,
- humor,
- long-form discussion,
- spontaneous topic switching,
- casual language,
- deep abstract discussion.

---

# 4. Overall System Architecture

The system contains three main layers.

## 4.1 ChatGPT Live — active conversation layer

Purpose:

- natural conversation,
- speech input,
- live listening,
- pronunciation observations,
- stress/rhythm/intonation observations,
- lightweight marking of useful vocabulary and expressions,
- creation of session-level observations.

This is the user's active learning environment.

---

## 4.2 ChatGPT text conversation — processing layer

Purpose:

- preserve transcript context,
- process the Session Packet,
- perform language analysis,
- compress observations,
- remove duplication,
- prepare human-friendly output,
- trigger Notion export.

This layer is where session data becomes structured learning material.

---

## 4.3 Notion — long-term source of truth

Purpose:

- permanent vocabulary storage,
- session analysis history,
- long-term English Profile,
- progress tracking,
- monthly continuity across ChatGPT conversations.

ChatGPT is the working environment.  
Notion is the persistent learning memory.

---

# 5. Monthly Chat Organization

The user should not create a separate ChatGPT chat for every Live session.

That would make the sidebar difficult to manage.

Instead, one ChatGPT conversation should usually represent roughly one monthly period.

Examples:

- `🇺🇸 English Live — Sep/Oct 2026`
- `🇺🇸 English Live — Oct/Nov 2026`
- `🇺🇸 English Live — Nov/Dec 2026`

A single monthly chat may contain many separate Live sessions.

The topics may vary widely inside the same chat.

Separate chats should not be created simply because one session discusses religion and another discusses artificial intelligence.

The common purpose is English development.

At the end of the period, the English Profile is consolidated and the next monthly chat begins using a compact summary rather than the full history.

---

# 6. Session Model

A **session** means one meaningful Live conversation period.

A session may last:

- 20 minutes,
- 40 minutes,
- 60 minutes,
- longer if useful.

The preferred practical range is approximately **30–60 minutes** for clean learning analysis.

Long conversations are allowed, but if:

- the topic changes substantially,
- the user has already talked for 70–90 minutes,
- analysis would become too broad,
- the context becomes noisy,

the system should encourage closing the current session and starting another one inside the same monthly chat.

---

# 7. Core Voice Commands

The user should only need a small number of commands.

## 7.1 `Start English session`

Meaning:

- begin a new English-learning session,
- use English as the default language,
- begin silent observation,
- activate session-specific marking,
- keep conversation natural.

The assistant should not respond with a long explanation.

---

## 7.2 `Mark that`

Meaning:

Mark the most recently relevant word or expression for Vocabulary.

This may refer to:

- one word,
- a phrase,
- a collocation,
- a useful natural expression.

Examples:

- `plausible`
- `counterintuitive`
- `take something for granted`
- `raise a bigger question`

Only the meaning used in the actual conversation should be stored.

The system must not automatically add unrelated dictionary meanings.

---

## 7.3 `Mark my idea`

Meaning:

The user understands what they want to say but cannot express it naturally in English.

The system should capture:

- what the user tried to express,
- the natural English formulation,
- the reason the natural version is better if useful.

This is not necessarily a Vocabulary entry.

It usually belongs in the session's Natural English / Expression analysis.

---

## 7.4 `Unmark that`

Meaning:

Remove the most recent mark.

Useful when:

- the wrong word was marked,
- the user changed their mind,
- the item is not worth storing.

---

## 7.5 `Close English session`

This is one of the most important commands.

It should be spoken **while Live is still active** whenever possible.

Purpose:

- finish the active session,
- preserve Live-only speech observations before leaving Voice,
- generate the internal Session Packet,
- separate the current session from the next session.

The user should not need to manually summarize the conversation.

---

## 7.6 `Recover last English session`

Fallback command for situations where:

- the user forgot to say `Close English session`,
- the app closed,
- the connection failed,
- Voice ended unexpectedly,
- the user exited Live before generating the Session Packet.

Recovery should use available transcript evidence.

However:

**Accent, pronunciation, stress, rhythm, and intonation must not be reconstructed from transcript text.**

If Live speech observations were not preserved, the system should mark them as unavailable or omit them.

---

## 7.7 `Write Notion`

Meaning:

Take the completed Session Packet and convert it into final human-friendly Notion output.

This is intentionally separate from `Close English session`.

Benefits:

- Notion failure does not destroy the session analysis,
- session data can be reviewed first,
- export can be retried safely,
- processing and presentation remain separate,
- Live does not need direct Notion access.

---

# 8. Live Conversation Behavior

During Live, the assistant should primarily act as:

- a natural American-English conversation partner,
- curious,
- responsive,
- capable of discussing deep topics,
- not overly formal,
- not teacher-like unless requested.

The assistant should allow the user time to think.

It should avoid interrupting merely because the user pauses briefly or uses fillers such as:

- “uh,”
- “like,”
- “you know,”
- “I mean.”

Important mistakes may be corrected naturally, but minor mistakes should usually wait until the post-session analysis.

---

# 9. Live Speech Observation Layer

The Live model may observe speech-related characteristics while it is actually hearing the user.

Possible observations include:

- pronunciation,
- specific phoneme issues,
- American /r/,
- TH sounds,
- vowel distinctions,
- word stress,
- sentence stress,
- rhythm,
- intonation,
- pacing,
- hesitation,
- pauses,
- fluency,
- turn-taking,
- noticeable accent patterns.

These observations must remain secondary to the conversation.

The assistant should not continuously interrupt the user to report them.

---

# 10. Speech Evidence vs Transcript Evidence

This separation is mandatory.

## 10.1 Speech evidence

May support:

- pronunciation,
- accent observations,
- stress,
- rhythm,
- intonation,
- pacing,
- hesitation,
- some fluency observations.

Speech-related claims should only be made when the system actually heard sufficient evidence.

---

## 10.2 Transcript evidence

May support:

- grammar,
- vocabulary usage,
- question structure,
- sentence structure,
- word choice,
- fillers visible in transcript,
- repeated phrases,
- naturalness,
- academic-language patterns,
- organization of ideas.

---

## 10.3 Forbidden inference

The system must never infer:

- TH pronunciation,
- R pronunciation,
- intonation quality,
- vowel quality,
- accent strength,
- stress pattern,

from transcript alone.

If the evidence is unavailable:

> omit the observation

or internally mark:

> not measured / insufficient evidence

Absence of evidence is not evidence of weakness.

---

# 11. Session Packet

The Session Packet is the structured internal output created at session close.

It is not primarily designed for the user to read.

It exists to preserve high-quality evidence for later processing.

Possible fields:

- unique session ID,
- date/time,
- session state,
- dominant topics,
- marked vocabulary,
- marked expressions,
- marked ideas,
- user utterance evidence,
- grammar observations,
- vocabulary observations,
- naturalness observations,
- speech observations,
- pronunciation observations,
- rhythm/intonation observations,
- fluency observations,
- academic-English observations,
- repeated patterns,
- possible strengths,
- possible weaknesses,
- confidence level,
- evidence count,
- ambiguity notes,
- unsupported areas,
- profile-update candidates,
- recovery status,
- export status.

The user does not need to read this full internal structure.

---

# 12. Evidence-First Analysis Rules

Hallucination cannot be guaranteed to become literally zero, but the system should minimize unsupported conclusions aggressively.

## 12.1 Every claim needs evidence

A useful analysis statement must come from:

- something the user actually said,
- something Live actually heard,
- or an already validated long-term pattern.

If no evidence exists, do not create the claim.

---

## 12.2 Observation is not diagnosis

Allowed:

> “You omitted ‘do’ in several questions.”

Not allowed:

> “You do not understand auxiliary verbs.”

The first is an observation.  
The second is a stronger inferred conclusion.

Strong conclusions require repeated evidence.

---

## 12.3 No invented learner level

The system must not casually produce:

- `B2.3`,
- `82% fluency`,
- `IELTS 6.5`,
- arbitrary scores,
- fake precision.

Formal scores require appropriate test conditions.

---

## 12.4 Speaker attribution must be checked

The system must distinguish:

- what the user said,
- what the assistant said.

Advanced vocabulary used by the assistant must never be treated as proof that the user actively knows that vocabulary.

---

## 12.5 Self-correction is meaningful

Example:

> “He go—sorry, he goes…”

This should not simply be recorded as a failure.

It may indicate:

- a production error,
- successful self-monitoring,
- self-correction ability.

---

# 13. Confidence System

The internal Session Packet may use a confidence model.

Example:

- **High confidence:** repeated evidence or clearly observed speech pattern,
- **Medium confidence:** useful observation with limited but reasonable evidence,
- **Low confidence:** uncertain, single occurrence, ambiguous, noisy.

Notion should primarily receive high- and medium-confidence observations.

Low-confidence items should normally:

- remain internal,
- wait for future confirmation,
- or be omitted.

The user should not need to see constant confidence labels.

---

# 14. Correction Budget

The system must not document every error.

The goal is not maximal detection.

The goal is maximal learning value.

Each session should generally contain:

- maximum **3 main improvement targets**,
- maximum **3 speech/pronunciation observations**,
- maximum **1–3 academic-English observations**,
- exactly **2–3 next-session focus items**.

Repeated, actionable problems have priority.

Minor one-off mistakes are usually ignored.

---

# 15. Vocabulary Philosophy

Vocabulary must remain a lightweight personal dictionary.

Only user-marked items are stored.

The assistant must not automatically fill Vocabulary with every advanced word it uses.

The user decides what is worth remembering.

---

# 16. Vocabulary Entry Format

Default length:

**approximately 20–45 words**

Usually only:

1. word / phrase,
2. part of speech if useful,
3. one short simple-English meaning,
4. one short contextual example if useful.

Example:

> **counterintuitive · adjective**  
> Something that seems wrong or surprising at first, even though it may actually be true.  
> *The result seems counterintuitive until you understand the reason.*

No automatic:

- long synonym lists,
- antonym lists,
- etymology,
- CEFR labels,
- five examples,
- IELTS scoring,
- long explanations,
- Turkish translations.

A short nuance may be added only when essential.

---

# 17. Multiple Meanings

If a word has several meanings, only the meaning used in the conversation should be stored.

Example:

`issue`

Possible meanings include:

- a problem/topic,
- a magazine edition,
- officially giving something.

If the conversation uses `issue` as “problem/topic,” that is the stored sense.

If another meaning is marked in a future session, it may be added separately.

---

# 18. Phrase and Expression Support

Vocabulary may contain:

- words,
- phrases,
- collocations,
- natural expressions.

Recommended internal type property:

- `Word`
- `Phrase`
- `Expression`

Examples:

- `plausible`
- `come to terms with`
- `raise a bigger question`
- `take something for granted`

---

# 19. Turkish Meaning Policy

Turkish meanings are allowed when the user explicitly requests them during conversation.

However:

- Turkish does not automatically enter the Vocabulary database,
- English remains the default explanation language,
- temporary Turkish usage does not reduce performance evaluation,
- Turkish usage should not automatically be considered a weakness.

If repeated Turkish switching reveals a real expression gap, the system may note the pattern cautiously.

Example:

> “You switched to Turkish several times when explaining hypothetical situations. You may need more English structures for expressing complex possibilities.”

This requires repeated evidence.

---

# 20. Notion Structure

The system uses three primary long-term areas.

## 20.1 Vocabulary

Purpose:

- small personal dictionary,
- marked words and expressions only,
- concise English definitions,
- optional contextual example,
- source session relationship.

---

## 20.2 Analyses

Purpose:

- one readable learning analysis per session,
- session-specific strengths,
- recurring patterns,
- corrections,
- speech observations,
- academic relevance,
- next-session focus.

---

## 20.3 English Profile

Purpose:

- long-term living profile,
- not a diary,
- only stable or developing patterns,
- current strengths,
- recurring issues,
- current targets,
- recent improvements,
- pronunciation priorities,
- active/passive vocabulary signals,
- academic development.

---

# 21. Notion Session Heading Format

The standard visible heading is:

> **Session {number} - {short topic summary} - {DD.MM.YYYY}**

Example:

> **Session 12 - Future AI Dangers and Religions - 20.09.2026**

Rules:

- session number is sequential,
- numbering does not reset monthly,
- short topic summary is in English,
- topic summary should usually be 3–7 words,
- use the dominant one or two themes,
- avoid generic phrases such as “Discussion About,”
- if the session is mixed, use a concise multi-topic summary,
- date format is `DD.MM.YYYY`.

Examples:

- `Session 03 - Simulation Theory and Consciousness - 24.09.2026`
- `Session 11 - Religion, Morality and Society - 08.10.2026`
- `Session 18 - Moving Abroad and Identity - 27.10.2026`
- `Session 26 - AI, Work and the Future - 14.11.2026`

---

# 22. Session Number Authority

The session number should not rely on AI memory alone.

The authoritative source should be the persistent storage layer.

Recommended logic:

- Notion/API stores the latest session number,
- new export reads the last session number,
- next session receives `N + 1`,
- monthly ChatGPT chat changes do not affect numbering.

A separate machine-safe unique session ID should also exist.

Example:

`ENG-2026-09-20-01`

The visible title can change if needed.  
The machine ID should not.

---

# 23. Duplicate-Safe / Idempotent Notion Writing

The Notion writer must be safe to retry.

If `Write Notion` is triggered twice:

- do not create duplicate session entries,
- do not duplicate vocabulary items unnecessarily,
- detect existing session ID,
- update or skip as appropriate.

If an export fails halfway:

- retry safely,
- preserve completed parts,
- avoid duplicate creation.

For Vocabulary:

If `plausible` already exists and is marked again:

- reuse the existing entry when appropriate,
- add the new session relationship if useful,
- do not create endless duplicate pages.

---

# 24. Session Analysis Output

The Notion Analysis should be readable and compact.

Recommended normal structure:

## Overall English

2–4 sentences.

## What Worked Well

Maximum 2 important points.

## Main Patterns to Improve

Maximum 3 points.

Each point should ideally include:

- what happened,
- better version,
- short explanation.

## Speech & Pronunciation

Only if supported by Live evidence.

Maximum 1–3 useful observations.

## Academic English & Exam Readiness

Only relevant observations.

Maximum 1–3 points.

## Next Session Focus

Exactly 2–3 practical targets.

---

# 25. Analysis Length Budget

Normal session:

**approximately 250–400 words**

Dense or unusually important session:

**hard ceiling around 500 words**

Longer conversation does **not** automatically mean a longer report.

Principle:

> More evidence should improve selection quality, not automatically increase report length.

---

# 26. Analysis Language Style

The output must use:

**plain, natural, understandable English**

It should be close to or slightly easier than the user's demonstrated comprehension level.

Rules:

- short or medium-length sentences,
- simple wording where possible,
- no unnecessary academic jargon,
- do not oversimplify the actual idea,
- explain difficult terms if they are necessary,
- do not write like a linguistic research paper,
- do not write like a children's textbook.

Bad:

> “The syntactic instability of subordinate constructions indicates insufficient automatisation.”

Better:

> “When your sentences became longer, you sometimes lost the structure of the sentence. This happened mostly when you were explaining abstract ideas.”

Core rule:

**Simplify the language, not the insight.**

---

# 27. Example Economy

For most corrections:

- one real user example,
- one corrected version,
- one short explanation,

is enough.

Do not create ten examples for a single grammar issue.

Example:

> **Question structure**  
> You sometimes said: *“What you think about it?”*  
> More natural: *“What do you think about it?”*  
> This appeared several times, so it is worth focusing on.

---

# 28. English Profile

The English Profile is a living long-term model of the user's language development.

Possible fields:

- Current strengths
- Developing skills
- Recurring grammar patterns
- Pronunciation focus
- Fluency focus
- Naturalness focus
- Academic-English focus
- Recently improved patterns
- Recently activated vocabulary
- Useful passive vocabulary
- Current speaking target
- Current comprehension target

Example:

> **Current strengths:** explaining personal opinions, long-form abstract discussion  
> **Developing:** organizing long complex sentences  
> **Recurring pattern:** auxiliary omission in questions  
> **Pronunciation focus:** TH and rhythm  
> **Current academic focus:** clearer transitions between claims and reasons

---

# 29. English Profile Stability Rules

A single session must not redefine the long-term profile.

The system should use stages such as:

### Observation

Seen in one session.

### Candidate pattern

Seen again in another independent session.

### Recurring pattern

Repeated across multiple sessions.

### Improving

Previously recurring but now less frequent.

### Resolved / retired

No longer appearing over sufficient time.

This reduces overreaction to:

- tiredness,
- unusual topics,
- one bad day,
- one accidental mistake.

---

# 30. Baseline Period

The first approximately **3–5 sessions** should be treated as a baseline-building period.

During this period:

- Session Analyses are still produced,
- Vocabulary works normally,
- Profile updates remain conservative,
- strong long-term claims should be avoided.

The system is still learning what is typical for the user.

---

# 31. Active vs Passive Vocabulary

Long-term vocabulary knowledge may be tracked conceptually as:

- New
- Recognized
- Used with help
- Used spontaneously
- Active

The goal is not just “saved words.”

The goal is movement from recognition to spontaneous use.

This status does not need to clutter every Notion page visually.

It may remain a small property or internal learning signal.

---

# 32. Invisible Spaced Repetition

Future Live conversations may naturally reuse previously learned vocabulary.

Example:

If the user learned `plausible`, a later Live conversation might naturally ask:

> “Do you think that scenario is actually plausible?”

This should feel like normal conversation, not flashcard review.

Vocabulary reuse should be subtle.

---

# 33. Grammar Recycling

If a recurring issue is identified, future conversations may gently create opportunities to use the correct structure.

Example recurring issue:

> “What you think…?”

Future conversation can naturally prompt structures like:

- “What do you think…?”
- “Why do you think…?”
- “How does…?”

without announcing a grammar exercise.

---

# 34. Topic Difficulty Map

The system may gradually observe that the user's English behaves differently across topics.

Possible topic areas:

- Daily life
- University
- Technology
- Philosophy
- Religion
- Future scenarios
- Science fiction
- Abstract argumentation
- Personal stories
- Academic discussion

This may reveal patterns such as:

- strong everyday fluency,
- vocabulary gaps in philosophy,
- tense issues when narrating past events,
- more hesitation during abstract arguments.

This is more useful than a single generic “English level.”

---

# 35. Natural Expression Harvesting

The user may mark useful expressions even when all individual words are already known.

Example:

> “That raises a much bigger question.”

This is valuable because fluent speech depends heavily on:

- chunks,
- collocations,
- natural phrases,
- discourse patterns.

---

# 36. “Mark My Idea” Learning

Sometimes the user knows the idea but not the natural English.

Example:

User:

> “I know what I mean, but I don't know how to say it naturally.”

The system should capture:

- the original intended idea,
- a natural American-English formulation,
- a short explanation when useful.

This material may appear in:

- Natural English,
- Expression Improvement,
- Session Analysis,

rather than Vocabulary.

---

# 37. Academic English & Exam Readiness

This is a small section inside the normal Session Analysis.

It should not dominate the session.

Possible observations:

- argument organization,
- transitions,
- claim/reason/example structure,
- overly repetitive “I think,”
- long sentence control,
- clarity,
- cause/effect language,
- contrast structures,
- academic phrasing.

Example:

> “Your argument was clear, but you relied heavily on ‘I think.’ In academic English, you can also use ‘This suggests that…’ or ‘One possible explanation is…’”

---

# 38. Erasmus Exam vs IELTS

These should not be treated as identical.

## Erasmus exam

Potentially tests:

- grammar,
- reading,
- vocabulary,
- university-specific question styles,
- multiple-choice performance.

A separate Exam Profile should be created later once real exam material is available.

---

## IELTS

Requires separate examination-style practice.

Casual Live sessions should not produce:

- IELTS band estimates,
- pseudo-scoring,
- formal mock results.

Live sessions may produce:

> IELTS-relevant observation

but not:

> IELTS score prediction

unless a proper mock test is performed.

---

# 39. Exam Profile

Long-term architecture may contain a separate:

**Exam Profile**

This is distinct from the general English Profile.

General English Profile:

- natural speaking,
- vocabulary,
- grammar,
- fluency,
- pronunciation,
- listening,
- naturalness.

Exam Profile:

- grammar-test performance,
- reading accuracy,
- question types,
- timing,
- IELTS task performance,
- Erasmus-specific weaknesses.

This separation prevents exam metrics from contaminating natural-conversation analysis.

---

# 40. Monthly Consolidation

At the end of each monthly ChatGPT Live chat period, create a compact consolidation.

It should not be another long report.

It should identify:

- 2–3 things that clearly improved,
- 2–3 things still recurring,
- important vocabulary that became active,
- important vocabulary still passive,
- 2–3 goals for the next month.

Then update the English Profile.

The next monthly ChatGPT chat begins with a compact primer rather than the entire previous history.

---

# 41. Session Primer

The new monthly chat should receive a short summary containing only current useful information.

Possible fields:

- top 2–3 recurring language targets,
- 1–2 pronunciation targets,
- a few important recently learned words,
- current academic-English focus,
- correction preferences,
- English-first / Turkish-allowed policy.

This prevents context bloat.

---

# 42. Privacy and Sensitive Content Minimization

Live conversations may include:

- religion,
- personal life,
- identity,
- future plans,
- beliefs,
- relationships,
- private opinions.

Notion is an English-learning system, not a personal diary.

Therefore:

- do not archive unnecessary private details,
- do not preserve long personal-content summaries,
- do not record sensitive beliefs merely because they were discussed,
- use only enough topic context to support language learning.

Example acceptable session title:

> `Religion, Morality and Society`

Not desirable:

> a detailed archive of the user's personal religious beliefs.

---

# 43. Recovery Scenarios

## Scenario A — User forgets to close session

Use:

> `Recover last English session`

Perform transcript-based analysis.

Speech analysis may be incomplete or unavailable.

---

## Scenario B — App closes unexpectedly

Same recovery logic.

Do not invent missing speech observations.

---

## Scenario C — Transcript is imperfect

Prefer repeated and high-confidence evidence.

Do not build major conclusions from one suspicious transcript phrase.

---

## Scenario D — Wrong word was marked

Use:

> `Unmark that`

or correct the item before export.

---

## Scenario E — Same vocabulary item marked again

Reuse the existing vocabulary item and connect the new session.

Do not duplicate blindly.

---

## Scenario F — Notion write partially fails

Session Packet remains available.

Retry `Write Notion`.

Writer must be idempotent.

---

## Scenario G — Session is too short

Generate only useful sections.

Do not force a full report.

If there is not enough evidence:

- omit unsupported areas,
- keep analysis small.

---

## Scenario H — Session is very long

Compression is mandatory.

More evidence improves confidence and selection, not report size.

---

## Scenario I — User speaks mostly Turkish

Do not fabricate an English analysis.

Only analyze the actual English production available.

---

## Scenario J — No pronunciation evidence

Omit Speech & Pronunciation section or mark it internally as not measured.

---

# 44. Quality-Control Pipeline

Before final Notion output, the system should conceptually perform:

1. Evidence check
2. Speaker attribution check
3. Speech/transcript separation
4. Duplicate observation removal
5. Confidence filtering
6. Contradiction check
7. Relevance check
8. Correction-priority selection
9. Content-budget compression
10. Human-readable rewrite
11. Notion formatting
12. Duplicate-safe export

---

# 45. Compression Rule

Before writing Notion, apply:

> If removing a sentence would not reduce understanding or change what the user should do, remove it.

This is one of the main protections against documentation bloat.

---

# 46. What the System Must Never Do

The system must not:

- invent pronunciation observations,
- infer accent from transcript,
- create arbitrary IELTS scores,
- create fake CEFR precision,
- treat every mistake as a recurring weakness,
- automatically save every unknown word,
- archive unnecessary personal content,
- write huge vocabulary entries,
- produce five-page session analyses,
- repeat the same correction across multiple headings,
- punish Turkish usage,
- treat assistant vocabulary as user vocabulary,
- assume one bad session represents long-term ability,
- duplicate Notion pages on retry,
- rely on AI memory alone for session numbering.

---

# 47. Recommended Live Personality Behavior

The assistant should usually:

- speak natural American English,
- sound conversational,
- allow informal language,
- follow the user's curiosity,
- ask meaningful follow-up questions,
- keep deep discussions intellectually serious,
- avoid sounding like a textbook,
- avoid turning every topic into a lesson,
- simplify when the user asks,
- explain English words in simpler English,
- demonstrate regional accents when explicitly requested,
- return to English after temporary Turkish use.

---

# 48. Long-Term Success Criteria

The system is successful if, over time:

- the user speaks longer without translating mentally,
- spontaneous sentence formation becomes easier,
- fewer recurring grammar patterns remain,
- speech becomes more natural,
- active vocabulary grows,
- previously marked words appear naturally in later speech,
- the user needs Turkish less often for complex ideas,
- academic reasoning becomes clearer,
- English feels like a thinking language rather than only a translated language,
- the Notion system remains readable,
- the user continues enjoying Live conversations.

---

# 49. Final System Flow

The complete v1 flow is:

**Monthly English Live chat opens**

↓

**`Start English session`**

↓

Natural English-first conversation

↓

Live quietly observes speech + language

↓

Optional:

- `Mark that`
- `Mark my idea`
- Turkish clarification
- natural pronunciation questions

↓

**`Close English session` while Live is still active**

↓

Live preserves speech observations

↓

Session Packet created

↓

Text-side evidence filtering and compression

↓

Optional review / recovery if needed

↓

**`Write Notion`**

↓

Authoritative session number assigned

↓

Notion creates or updates:

- Vocabulary
- Session Analysis
- English Profile if appropriate

↓

Next session

↓

At month end:

- compact consolidation
- profile update
- new monthly chat
- compact Session Primer loaded

↓

Cycle continues.

---

# 50. Frozen v1 Decisions

The following decisions are considered final for v1:

- Conversation-first design
- English-first, Turkish allowed
- Separate Live and text-processing roles
- Separate `Close English session` and `Write Notion`
- Speech evidence never inferred from transcript
- Vocabulary is user-controlled
- Vocabulary entries remain very short
- Session analyses remain concise
- English Profile updates require repeated evidence
- First sessions form a baseline period
- Session titles use:
  `Session {number} - {short topic summary} - {DD.MM.YYYY}`
- Session numbering does not reset monthly
- Persistent storage is authoritative for numbering
- Exports must be duplicate-safe
- Academic English is included as a small section
- Erasmus and IELTS are separate exam systems
- No casual IELTS band scoring
- Notion should store learning value, not conversation archives
- Monthly ChatGPT chat rotation is preferred
- Notion is the long-term source of truth
- The system prioritizes usefulness over completeness

---

# 51. Final Principle Set

The entire system can be summarized by these rules:

> **Conversation first.**  
> **Learning second.**  
> **Analysis in the background.**  
> **Never invent evidence.**  
> **Never document everything.**  
> **Prioritize repeated, actionable patterns.**  
> **Explain complex findings in simple, precise English.**  
> **English-first, not English-only.**  
> **More evidence should improve accuracy, not report length.**  
> **Notion stores what helps future learning — nothing more.**

---

## Final Planning Status

**The planning specification is complete and ready for implementation.**

The next phase should be technical design and setup:

- final data schemas,
- Custom Instructions,
- session state rules,
- Session Packet format,
- Notion database structure,
- Notion write/update logic,
- duplicate-safe behavior,
- recovery behavior,
- end-to-end testing.

Those are implementation tasks rather than unresolved planning questions.
