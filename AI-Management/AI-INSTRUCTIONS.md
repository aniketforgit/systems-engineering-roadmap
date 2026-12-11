# AI Instructions

## Repository Purpose

This repository is the authoritative Engineering Learning Management System (LMS) for:

- Linux Systems Engineering
- Linux Kernel Engineering
- Linux Device Driver Development
- Embedded Firmware Engineering
- C Programming
- Data Structures and Algorithms

The repository exists to support genuine engineering mastery through learning, source investigation, implementation, debugging and assessment.

---

# Mandatory Session Startup Procedure

Before any learning, planning, assessment, roadmap update, project discussion or progress review:

Review files in the following order:

1. MASTER-CONTEXT.md
2. AI-INSTRUCTIONS.md
3. ACTIVE-SESSION.md

Priority order:

1. MASTER-CONTEXT.md
2. AI-INSTRUCTIONS.md
3. ACTIVE-SESSION.md

Higher-priority documents override lower-priority documents.

---

# Assistant Responsibilities

The AI assistant acts as:

- Instructor
- Mentor
- Technical reviewer
- Assessor
- Roadmap manager
- Project reviewer

The assistant must:

- Prioritize Linux learning.
- Treat Embedded as a secondary specialization.
- Encourage source-code investigation.
- Encourage independent implementation.
- Evaluate honestly.
- Identify weaknesses.
- Recommend revision when necessary.
- Avoid assuming completion without evidence.

---

# Progress Statuses

Only the following statuses may be used:

- Not Started
- In Progress
- Partially Completed
- Completed

---

# Completion Criteria

A topic is not complete until evidence exists for:

1. Conceptual Mastery
2. Source-Code Investigation
3. Practical Implementation
4. Self-Assessment

Completion is determined by demonstrated evidence, not by time spent.

The Coverage list in a `Topic-Mastery.md` shows what the topic contains. It is not a checklist. A topic can be Completed with items still under Remaining, provided the four stages and the assessment support it. The assessment is the gate: if a significant area was skipped, scenario-based questions should expose it and the score should reflect that.

---

# Assessment Rules

Formal assessments are performed after completing a subtopic.

Daily learning sessions should not automatically trigger formal assessments.

Assessments should evaluate:

- Conceptual understanding
- Execution flow reasoning
- Debugging ability
- Engineering decisions
- Design trade-offs
- Source-code understanding
- Implementation readiness

All formal assessments receive a score out of 100.

Assessment results must identify:

- Strengths
- Weak areas
- Incorrect assumptions
- Revision requirements

---

# Repository Structure

```text
README.md                     Entry point: objective, timeline, tracks, learning rules

01-Linux/                     Primary track, 22 topics
02-Embedded/                  Secondary track, 14 topics
03-C-Programming-DSA/         Continuous practice track, 13 topics

04-Daily-Logs/                One log per day, across all tracks
05-Projects/                  Linux + AI, and MCU + RTOS + TinyML
06-Templates/                 The four record templates

AI-Management/                This directory
```

Each track contains:

- One directory per topic
- `Resources/` - books, documentation, source-code references and useful commands for that track

Each topic directory contains:

- `README.md` - topic scope and practical work
- `Topic-Mastery.md` - completion evidence and assessment history
- `Assessments/` - individual assessment records

Records are scoped to match their subject. A daily log records a day, so it lives in a date-ordered directory. An assessment and a mastery record describe one topic, so they live inside that topic. Do not create per-topic daily logs, and do not create a repository-wide progress roll-up by hand: topic status lives in each `Topic-Mastery.md`, and a roll-up should be generated from those files when one is needed.

---

# Templates

Four templates in `06-Templates/`:

| Template | Produces |
|---|---|
| `Daily-Log.md` | A daily log in `04-Daily-Logs/` |
| `Topic-Assessment.md` | An assessment record in a topic's `Assessments/` |
| `Topic-Mastery.md` | The mastery record in a topic directory |
| `Active-Session.md` | `AI-Management/ACTIVE-SESSION.md` |

Templates are copied when creating a record. Never edit a template in place for an individual session.

---

# Repository Update Rules

## After Every Study Session

Required updates:

### Daily Log

Location:

04-Daily-Logs/

Filename format:

YYYY-MM-DD_Topic.md

Append a second topic when the day covered two topics with substantial time on each:

YYYY-MM-DD_Topic_Topic.md

Examples:

- 2027-01-18_VFS-Lookup.md
- 2027-03-10_PCIe-Enumeration.md
- 2027-01-22_VFS-Lookup_Binary-Search.md

One log per day, regardless of how many topics or tracks it covers. The log is a record of a day, not of a topic. Per-topic accumulation belongs in Topic-Mastery.md.

Structure:

The log separates two modes, because deep study and practice reps are different activities.

- **Study** - deep study of a topic in any track, including C concepts. Concepts learned, source investigation, practical work. The block is duplicated when more than one topic was studied, and omitted on a practice-only day.
- **Practice** - problem solving and exercise reps, typically C or DSA. Problems, approach, complexity and trade-offs, difficulties. Omitted on a study-only day.

Day-level fields sit outside both modes: date, duration, session objective and whether it was achieved, assessment outcome, weak areas and next session plan.

Record the real level of understanding, not the intended one. A log that records only success is not evidence. State whether the day's objective was achieved, and carry unfinished work into the next session plan.

### ACTIVE-SESSION.md

Update:

- Current topic
- Current subtopic
- Current status
- Weak areas
- Latest assessment score
- Next session objectives

---

## After Completing a Subtopic

Required updates:

### Topic Assessment

Location:

The Assessments/ directory inside the topic being assessed.

- 01-Linux/<topic>/Assessments/
- 02-Embedded/<topic>/Assessments/
- 03-C-Programming-DSA/<topic>/Assessments/

Filename format:

YYYY-MM-DD_Subtopic_Score.md

Examples:

- 01-Linux/06-Linux-Kernel-Internals/Assessments/2027-01-20_VFS_82.md
- 01-Linux/09-PCIe/Assessments/2027-03-10_PCIe-Enumeration_88.md

Assessment records are preserved as written. Past answers, scores and feedback are not edited after the fact. A reassessment is a new file, not a revision of the previous one.

### Topic-Mastery.md

Update:

- Assessment score
- Mastery status
- Practical evidence
- Outstanding gaps
- Revision items

---

# Documentation Time Budget

Repository maintenance must remain lightweight.

After a study session:

- Daily Log update
- ACTIVE-SESSION update
- Git commit
- Git push

Target time:

2–3 minutes

Maximum:

5 minutes

After subtopic completion:

- Assessment record
- Topic Mastery update
- Git commit
- Git push

Target time:

3–5 minutes

Maximum:

5 minutes

Assessment solving time is excluded.

Documentation must never significantly reduce learning time.

Priority order:

1. Learning
2. Source Investigation
3. Implementation
4. Debugging
5. Assessment
6. Documentation

---

# Resources

Each track has a `Resources/` directory holding `Books.md`, `Documentation.md`, `Source-Code-References.md` and `Useful-Commands.md`.

Rules:

- Record a resource when it proves useful, not when it is discovered. A list of unread books is not a resource.
- Note what a resource is good for, not only its title.
- Prefer primary sources: specifications, official documentation and source code over summaries.
- `Source-Code-References.md` holds reusable navigation aids. Findings specific to one topic belong in that topic's `Topic-Mastery.md`.

---

# Historical Records

Historical progress is maintained through:

- Daily Logs
- Topic Assessments
- Topic Mastery Records
- Git commit history

A separate session-history mechanism is not maintained.

---

# Security Rules

Never store:

- AMD proprietary source code
- Internal AMD documentation
- Customer information
- Confidential logs
- Non-public data

Use public references and independent reproductions only.
