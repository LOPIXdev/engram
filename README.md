<div align="center">
  <img src="https://github.com/user-attachments/assets/52bd174d-a461-45c1-896f-ef442e87d383" width="176" alt="RECORA logo" />

  <h1>ENGRAM-ChatGPT Project</h1>
  <p><strong>Don't change what you talk about. Change what you learn from it.</strong></p>


What if improving your English did not require setting aside time for another language lesson?

ENGRAM is designed to turn everyday conversations with AI into a continuous, personalized English-learning experience. Instead of following predefined exercises, the learner discusses things they genuinely care about — technology, philosophy, science, university life, or simply the questions they would have asked anyway. The conversation itself becomes the practice, while useful vocabulary, expression gaps, and recurring language patterns become the foundation for future learning.

The system combines ChatGPT Voice, structured post-conversation analysis, and a persistent Notion learning memory. Its purpose is not to build another language-learning application, but to make an existing habit more valuable through thoughtful AI orchestration, evidence-based personalization, and minimal interaction overhead.

**Conversation first. Learning second. Analysis after the conversation.**

`AI Orchestration` · `Voice AI` · `Adaptive Learning Design` · `Knowledge Management`

**Version:** v1.2 &nbsp;|&nbsp; **Status:** Configured prototype — Live pilot pending

---

## 01 · The Idea

Most structured learning experiences require the learner to switch from their normal activities into a dedicated study routine. ENGRAM explores a different approach: turning an activity that already happens naturally into an opportunity to learn.

The initial motivation came from an existing habit of having long, intellectually engaging conversations with AI. By moving those conversations into English, the same time can serve two purposes: exploring interesting ideas and developing the ability to think, reason, and communicate in another language.

The intended learning outcomes include spontaneous speaking, listening comprehension, natural American English, vocabulary, sentence formation, and the ability to express complex ideas. Academic English is a secondary layer, with separate exam preparation planned for future Erasmus and IELTS requirements.

## 02 · Designed Without a Custom Application

ENGRAM deliberately avoids building a dedicated frontend, backend, or database service. ChatGPT already provides the conversational interface and language-model capabilities, while Notion provides structured, persistent records.

Rather than recreating these capabilities, the project focuses on connecting them through a carefully designed interaction protocol, evidence rules, memory hierarchy, and controlled integration workflow.

| Design decision | Intended benefit |
| --- | --- |
| Use an existing conversational interface | Avoid introducing another application into the daily routine. |
| Separate conversation from analysis | Preserve the flow of natural discussion. |
| Keep persistent records in Notion | Reduce dependence on conversational memory alone. |
| Minimize commands and metadata | Reduce interaction, maintenance, and documentation overhead. |

The engineering challenge is not the amount of code written. It is designing a system that adds meaningful intelligence without adding unnecessary work for the learner.

## 03 · The Learning Experience

A normal ENGRAM session is intentionally simple: open the dedicated ChatGPT Project, start a voice conversation, and talk naturally in English.

One chat normally represents one daily learning session and can contain multiple voice conversations or different topics. Turkish can be used briefly when an idea is difficult to express; it is treated as a bridge, not a failure.

Four lightweight commands provide control over the learning workflow:

| Command | Purpose |
| --- | --- |
| `Vocab mark` | Capture a specific useful word, phrase, or expression. |
| `Idea mark` | Receive a natural English formulation of an idea that is difficult to express. |
| `Finish ENGRAM` | Optionally capture one or two concrete speech observations before leaving Voice. |
| `Write Notion` | In text mode, analyze and export the current session to Notion. |

For example, during a discussion about artificial intelligence, the learner encounters the word *counterintuitive*. Saying `Vocab mark` is enough to select it for later storage. The conversation can continue without turning into a vocabulary exercise.

The more detailed analysis takes place only when the learner requests the export.

## 04 · The Continuous Learning Loop

ENGRAM is designed as a feedback loop rather than an isolated conversation tool. Each completed session can contribute a small amount of useful evidence to a persistent learning record. That record can then inform future conversations.

```mermaid
flowchart LR
    A[Converse naturally] --> B[Capture useful signals]
    B --> C[Analyze evidence]
    C --> D[Preserve learning records]
    D --> E[Personalize future practice]
    E --> A
```

The goal is not to collect as much data as possible. It is to retain the information that can make the next conversation more useful — without making it feel like a test.

Previously marked vocabulary can reappear naturally in relevant discussions, and recurring expression difficulties can inform future learning priorities. Assistant-generated examples are treated as exposure, not proof of mastery.

## 05 · System Architecture

The v1.2 architecture separates live interaction, text-mode processing, persistent storage, and periodic personalization. Each layer has a distinct responsibility.

```mermaid
flowchart TD
    subgraph Project[ENGRAM - ChatGPT Project]
        I[Compact Project Instructions] --> V[Voice conversation]
        P[Current Primer] --> V
        H[Short NEXT handoff] -.-> V
        V --> T[Current chat evidence and optional speech notes]
        T --> W[Write Notion - text mode]
        X[Export Protocol] --> W
        W --> H
    end
    subgraph Notion[Notion - persistent learning memory]
        D1[Vocabulary]
        D2[Session Analyses]
        D3[English Profile]
    end
    W --> D1
    W --> D2
    D2 --> R[Periodic Profile Check]
    D1 --> R
    D3 --> R
    R -->|Update when justified| D3
    R -->|Refresh working context| P
```

The arrows represent the intended information flow, not an autonomous background service. Export and profile review are explicitly invoked operations.

**Runtime context** is kept compact: Project Instructions define conversation behavior, the Current Primer carries current learning priorities, and the Export Protocol defines post-session processing. A short `[NEXT]` handoff supports continuity between chats when available.

Notion is the long-term source of truth; temporary model context is not treated as authoritative memory.

## 06 · Evidence-First Learning Intelligence

Personalization is only valuable if the underlying observations are reliable. ENGRAM explicitly distinguishes what the learner actually produced from what the AI suggested, and what can be observed from speech versus transcript text.

| Evidence | Interpretation rule |
| --- | --- |
| Learner's own language | Supports grammar, vocabulary, and expression analysis. |
| AI-generated reformulation | Provides a learning example, not evidence of learner proficiency. |
| Voice transcript | Useful but potentially affected by recognition errors or silent normalization. |
| Concrete audio-based observations | May support speech feedback; pronunciation is never inferred from text alone. |
| Repeated independent observations | May justify a change to the long-term profile. |

A single mistake is not a permanent weakness. A separate `Profile Check`, intended roughly every five completed sessions, reviews accumulated evidence and decides whether a pattern should be retained, revised, or retired.

`Observation` → `Candidate` → `Recurring` → `Improving` → `Resolved`

These stages are evidence-guided rather than automatic thresholds. ENGRAM avoids unsupported pronunciation scores, invented proficiency levels, and IELTS band estimates based on casual conversation.

## 07 · Persistent Learning Memory

Notion is organized around three distinct learning records:

| Component | Responsibility |
| --- | --- |
| **Vocabulary** | Explicitly selected words and expressions, simple English definitions, one example, and session metadata. |
| **Analyses** | Compact session-level observations, improvement priorities, and evidence-based tags. |
| **English Profile** | A periodically reviewed representation of recurring strengths, difficulties, and current learning priorities. |

The target length for a normal session analysis is **150–250 words**, with no more than two or three main improvement patterns and two next-focus items. The first three to five sessions are intended to establish a baseline rather than prematurely define a learner profile.

The export protocol also defines scoped Notion access, duplicate-aware retries, and visible export confirmations. It is designed to store learning value rather than conversation archives or unnecessary personal information.

## 08 · Design Evolution & Technology

ENGRAM evolved through three architecture iterations in September 2026. Each revision moved toward a simpler daily experience while preserving the underlying learning objectives.

| Version | Main design evolution |
| --- | --- |
| v1.0 | Established the natural conversation, analysis, and persistent learning loop. |
| v1.1 | Expanded evidence validation, session state, recovery rules, and structured processing. |
| v1.2 | Reduced command overhead, simplified storage, and separated compact runtime instructions from the detailed export protocol. |

The final design uses **ChatGPT Projects** for contextual configuration, **ChatGPT Voice** for conversation, **text-mode AI reasoning** for analysis, **the Notion integration** for persistence, and **Markdown** for versioned system specifications and operational instructions.



---

**ENGRAM · A LOPIX project**

*Rich intelligence, minimal interaction, minimal storage complexity.*
