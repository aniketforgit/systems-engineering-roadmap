# Systems Engineering Roadmap

Private Engineering Learning Management System and the single source of truth for Linux systems, kernel, device-driver and embedded firmware learning.

It holds the roadmap, the topic structure, daily learning records, assessments, mastery evidence and project tracking.

---

## Objective

Build genuine engineering expertise in Linux systems, kernel internals and device drivers, with embedded firmware as a secondary specialisation, leading to a career transition in June 2028.

The goal is independent problem-solving, source-code understanding, practical implementation and meaningful open-source contribution. Not course completion, and not interview preparation alone.

Target roles: Linux Systems Engineer, Linux Kernel Engineer, Linux Device Driver Engineer, Embedded Firmware Engineer.

---

## Timeline

| Period | Focus |
|---|---|
| December 2026 - May 2027 | Linux deep specialisation |
| June - July 2027 | AI/ML integration learning, then the major Linux + AI project |
| August - October 2027 | Embedded firmware, RTOS and TinyML/Edge AI foundations |
| November 2027 - January 2028 | Major MCU + RTOS + TinyML/Edge AI project |
| February - March 2028 | Final revision, project validation, portfolio and interview preparation |
| April - June 2028 | Exclusively job hunting and career transition |

Study availability is approximately 1.5 hours per day, around 10.5 hours per week. The schedule is adjusted when actual progress requires it. Conceptual understanding is not sacrificed to meet a calendar date.

---

## Tracks

| Track | Role | Progression |
|---|---|---|
| [01-Linux](01-Linux/) | Primary specialisation, majority of learning effort | Fundamentals and toolchain, C and system programming, architecture and OS, kernel internals and concurrency, drivers and PCIe, debugging and tracing, networking and storage, boot and embedded Linux, virtualisation and security |
| [02-Embedded](02-Embedded/) | Secondary specialisation | Cortex-M internals, memory and startup, interrupts and peripherals, RTOS internals, debugging, power, security, Linux-MCU integration, TinyML |
| [03-C-Programming-DSA](03-C-Programming-DSA/) | Continuous everyday practice | C fundamentals through systems and embedded C, complexity, data structures, algorithms, systems data structures |

Topics follow technical dependencies rather than running as isolated sequential courses. Upstream kernel contribution familiarisation begins early and continues throughout the Linux phase.

C and DSA are continuous practice alongside the main track, never a separate monthly phase. Embedded does not become a second equally demanding specialisation during the Linux phase.

---

## Learning Rules

### Four mandatory stages

Every major topic must pass all four before it is considered complete:

1. **Conceptual Mastery** - what it is, why it exists, how it works internally, its trade-offs, limitations and failure cases.
2. **Source-Code Investigation** - read the actual implementation. Trace data structures, call paths and execution flow.
3. **Practical Implementation** - write it independently, build it, run it, debug the failures, test the edge cases, measure the cost.
4. **Self-Assessment** - explain it without notes, answer scenario questions, interpret unfamiliar source, justify engineering decisions.

Copying a tutorial without understanding and independently validating it does not count as completion.

### Progress statuses

Only these four are used, everywhere in the repository:

- Not Started
- In Progress
- Partially Completed
- Completed

### Completion

Completion is based on demonstrated understanding and evidence, never on hours spent, videos watched, pages read or commands copied.

Evidence means code, test results, debugging notes, source-code references, assessment scores and explanations written from memory.

Topic coverage is tracked separately from demonstrated mastery. Unfinished work is carried forward rather than quietly dropped.

### Assessment

Assessments are challenging, practical and scenario-based: execution tracing, root-cause analysis, debugging, design decisions and trade-offs, rather than definitions and recall.

Scores are out of 100 and honest. Weak reasoning and incorrect assumptions are identified explicitly, and results decide whether to progress, revisit or deepen a topic.

### Daily record

Every study day records: the concept studied and the real level of understanding, the source investigated and what was found, what was implemented and debugged, assessment outcomes, unclear or incomplete work, and whether the day's objective was achieved.

---

## Repository Structure

```text
systems-engineering-roadmap/
|
+-- README.md                 This file
|
+-- 01-Linux/                 22 topics + Resources/
+-- 02-Embedded/              14 topics + Resources/
+-- 03-C-Programming-DSA/     13 topics + Resources/
|
+-- 04-Daily-Logs/            YYYY-MM-DD_Topic.md, one per day across all tracks
+-- 05-Projects/              Linux + AI, and MCU + RTOS + TinyML
+-- 06-Templates/             The four record templates
|
+-- AI-Management/            Master context, assistant instructions, active session state
```

Each topic directory contains:

- `README.md` - topic scope and practical work
- `Topic-Mastery.md` - completion evidence and assessment history
- `Assessments/` - individual assessment records, named `YYYY-MM-DD_Subtopic_Score.md`

Each track also has a `Resources/` directory holding books, documentation, source-code references and useful commands for that track, kept next to the work they support.

---

## Working Records

| Record | Written when | Location |
|---|---|---|
| Daily Log | After every study session, one per day | `04-Daily-Logs/YYYY-MM-DD_Topic.md` |
| Topic Assessment | After completing a subtopic | `<track>/<topic>/Assessments/` |
| Topic Mastery | Updated as evidence accumulates | `<track>/<topic>/Topic-Mastery.md` |
| Active Session | After every study session | [AI-Management/ACTIVE-SESSION.md](AI-Management/ACTIVE-SESSION.md) |

Templates for all four are in [06-Templates/](06-Templates/) and are copied, never edited in place.

Assessment records are preserved as written. A reassessment is a new file, not a revision of the previous one.

Repository maintenance stays lightweight: 2-3 minutes after a study session, 3-5 minutes after completing a subtopic. Learning always takes priority over documentation.

---

## Starting a Session

Read [AI-Management/](AI-Management/) in this order:

1. [MASTER-CONTEXT.md](AI-Management/MASTER-CONTEXT.md) - the authoritative roadmap, timeline, topic coverage and learning methodology
2. [AI-INSTRUCTIONS.md](AI-Management/AI-INSTRUCTIONS.md) - operational rules for the assistant, assessment process and repository update rules
3. [ACTIVE-SESSION.md](AI-Management/ACTIVE-SESSION.md) - where the work currently stands

Higher-priority documents override lower-priority ones.

---

## Security

No proprietary source code, internal documentation, customer data or confidential logs from employment are ever committed here. Learning and portfolio work uses independent reproductions and public references only.
