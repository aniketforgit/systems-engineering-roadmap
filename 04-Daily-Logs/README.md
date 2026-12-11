# Daily Logs

One log per study day, across all tracks.

A daily log records a **day**, not a topic. Per-topic accumulation belongs in that topic's `Topic-Mastery.md`, and assessment records belong in that topic's `Assessments/` directory.

---

## Filename Format

```text
YYYY-MM-DD_Topic.md
```

Append a second topic when the day covered two topics with substantial time on each:

```text
YYYY-MM-DD_Topic_Topic.md
```

Examples:

- `2027-01-18_VFS-Lookup.md`
- `2027-03-10_PCIe-Enumeration.md`
- `2027-01-22_VFS-Lookup_Binary-Search.md`

ISO dates keep the directory in chronological order, so the listing itself shows streaks, gaps and consistency at a glance.

---

## Structure

Copy [../06-Templates/Daily-Log.md](../06-Templates/Daily-Log.md).

The log has two modes, because deep study and practice reps are different activities:

| Section | Use | Omit when |
|---|---|---|
| **Study** | Deep study of a topic in any track, including C concepts. Concepts learned, source investigation, practical work. Duplicated per topic. | Practice-only day |
| **Practice** | Problem solving and exercise reps, typically C or DSA. Problems, approach, complexity, difficulties. | Study-only day |

Day-level fields sit outside both: date, duration, session objective and whether it was achieved, assessment outcome, weak areas, next session plan.

---

## Rules

- Write the log at the end of every study session. Target 2-3 minutes, maximum 5.
- Record the real level of understanding, not the intended one. A log that only records success is not evidence.
- State whether the day's objective was achieved, and if not, why.
- Carry unfinished work into the next session plan rather than dropping it.
- When an assessment was completed, link to its record in the topic's `Assessments/` directory.
