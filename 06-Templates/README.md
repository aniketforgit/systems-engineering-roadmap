# Templates

This directory contains the reusable templates used throughout the Engineering Learning Management System (LMS).

Templates ensure consistency across:

- Linux learning
- Embedded learning
- C programming
- DSA practice
- Projects
- Assessments
- Reviews

Templates should be copied when creating new records.

Do not modify a template directly for an individual learning session.

---

# Available Templates

## Daily-Log.md

Record of a single day, however many topics or tracks it covered.

Copied to:

`04-Daily-Logs/YYYY-MM-DD_Topic.md`

A second topic is appended when the day covered two topics with substantial time on each, for example `2027-01-22_VFS-Lookup_Binary-Search.md`.

Captures:

- Date and duration
- Session objective, and whether it was achieved
- **Study** - deep study of a topic, in any track. Track, topic and subtopic, concepts learned, source investigation with files and key findings, and practical work with testing and results. The block is duplicated when more than one topic was studied, and omitted on a practice-only day.
- **Practice** - problem solving and exercise reps, typically C or DSA. Problems attempted, approach, complexity and trade-offs, difficulties. Omitted on a study-only day.
- Whether an assessment was completed, with score, key feedback and a link to the assessment record
- Weak areas
- Next session plan

The two modes exist because deep study and practice reps are different activities. Forcing problem solving through a source-investigation structure produces empty headings.

One log per day. The log records a day; per-topic accumulation belongs in `Topic-Mastery.md`.

---

## Topic-Assessment.md

Full record of a single assessment, preserving the original questions, answers, scores and feedback.

Copied to the `Assessments/` directory inside the topic being assessed:

`01-Linux/<topic>/Assessments/YYYY-MM-DD_Subtopic_Score.md`
`02-Embedded/<topic>/Assessments/YYYY-MM-DD_Subtopic_Score.md`
`03-C-Programming-DSA/<topic>/Assessments/YYYY-MM-DD_Subtopic_Score.md`

Captures:

- Date, track, topic and subtopic
- Assessment type: Initial, Reassessment or Final
- Each question, the answer given, its score and per-question feedback on strengths and weaknesses
- Final score out of 100
- Strong areas, weak areas and incorrect assumptions
- Whether revision is required
- Progression recommendation: Ready to Progress, Progress with Caution, Revision Required or Reassessment Required
- Next actions

Assessment records are preserved as written. Do not edit past answers, scores or feedback after the fact.

---

## Topic-Mastery.md

Primary evidence record for topic completion. One per topic directory, maintained for the lifetime of that topic.

Copied to:

`01-Linux/<topic>/Topic-Mastery.md`
`02-Embedded/<topic>/Topic-Mastery.md`
`03-C-Programming-DSA/<topic>/Topic-Mastery.md`

Captures:

- Track, topic, last updated date and overall status
- Topic objective: the engineering capability the topic should provide
- Coverage: subtopics covered and remaining, tracked separately from mastery
- Evidence for each of the four learning stages:
  1. Conceptual Mastery
  2. Source-Code Investigation
  3. Practical Implementation
  4. Self-Assessment
- Assessment history table and latest score
- Current weak areas and revision items
- Completion decision with justification

Status values, used consistently across the repository:

- Not Started
- In Progress
- Partially Completed
- Completed

No topic is marked Completed without evidence in all four stages.

---

## Active-Session.md

Current working state of the roadmap. A single live file rather than a historical record.

Copied to:

`AI-Management/ACTIVE-SESSION.md`

Captures:

- Current track, topic and subtopic
- Current status
- Latest assessment subtopic, score and date
- Current weak areas
- Next session objectives

Updated after every study session so the next session can resume without reconstruction.

---

# Relationship Between Records

- Daily-Log.md records what happened on a given day.
- Topic-Assessment.md records how well it was understood.
- Topic-Mastery.md accumulates the evidence that decides topic completion.
- Active-Session.md holds only the present state.

Daily logs link to their assessments. Topic directories link to their mastery record.

---

# Repository Principle

Templates support learning.

The goal is engineering mastery, not documentation volume.

Records should be concise, accurate and evidence-driven.
