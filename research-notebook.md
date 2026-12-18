---
name: research-notebook
description: "Scientific workflow for experimental projects (machine learning, data analysis, simulations): state hypotheses, run controlled experiments, and record them in an English lab notebook (DIARY.md) whose entries cite the git commits that hold their code. Use when running or planning experiments, analysing results, starting a research project, or when a DIARY.md exists in the repository."
---

# Research notebook

This skill describes how to carry out an experimental investigation and how to record it,
so that a reader can understand, and reproduce, why each step was taken, what was tested
and what the results showed. The record has two parts that reference each other: a lab
notebook, `DIARY.md` at the repository root, and the git history. Prose in the notebook
follows the writing-style skill.

## Scientific process

Each step starts from a question and a hypothesis stated before the experiment, together
with the result that would confirm or refute it. Stating the expectation first keeps the
interpretation honest, because a result can then contradict the plan instead of being
absorbed by it.

Every result needs a reference for judging it: a baseline, the previous best, a published
figure or the same measure on trusted data. Comparisons change one factor at a time, and
differences are claimed only when they exceed the variation between repeated runs; when a
test set is small, that variation is measured before the comparison is trusted.

Test sets are kept out of every decision. Once a set has influenced a choice, such as
tuning weights by looking at its errors, it no longer measures generalisation, so tuning
stops and the notebook says so. Validation splits are separated by the unit that could
leak (piece, title, speaker, patient) rather than by sample.

New data is checked before it is trusted. A quality check is first applied to data known
to be good; when trusted data also fails the check, the check is the suspect. Breaking a
failure down by cause usually shows whether the problem lies in the data or in the rule.

Negative results, surprises and bugs are part of the findings. A bug whose correction
changed a number is recorded with the numbers before and after, because it explains why
the results moved. Conclusions are graded by the strength of the evidence, and the
decision that follows from each experiment is written down.

## The notebook

`DIARY.md` is written in English and records the scientific investigation only: goals and
constraints, prior work, hypotheses, data sources and their properties, methods,
experiments, results, interpretations and decisions. Maintenance work stays out of it:
environment setup beyond the versions needed to reproduce results, refactoring,
documentation, README changes, git operations and download mechanics. These appear only in
the commit history.

Entries are appended in chronological order, before a final section of open questions and
next steps that is updated whenever an entry resolves an item or raises a new one. Each
entry has a heading of the form `## YYYY-MM-DD — <phase or topic>` and, right below it, a
line citing the commits that contain its code (`Commit: <hash>.` or `Commits: ...`). The
text moves from the question or hypothesis to the method, the experiments and their
interpretation.

Experiments are numbered within their phase or topic (`Experiment 1.3`, `Experiment 2.1`)
and introduced in bold with a short title. Each one states what it tests and why, how it
was run, the results with their reference values, what they reveal and the decision that
follows. Results comparing several settings go in a table, followed by prose that
interprets it; a table is never left to speak for itself.

Each entry ends with a **Scripts and commands** block: links to the scripts and modules
involved, with a short note on what each produces, and the exact commands that reproduce
the results, run from the repository root. Data and run outputs usually live outside git,
so the commands state the paths they read and write.

The notebook defines its main measure once, near the top, and every figure comes with its
unit and reference. When entries are reconstructed after the fact, for instance when a
project adopts the notebook late, the notebook says that the cited commits hold the final
code and do not reproduce intermediate states.

## Commits

Git is part of the documentation, and commit messages are written in English. A commit
that belongs to the investigation, meaning the code, scripts or tests behind an entry,
describes the step and its results and ends with a line naming the entry's heading without
the leading `##`:

```text
Compare learning-rate schedules on the validation split

Tests whether cosine decay beats a constant rate at equal compute. Cosine
improves accuracy by 1.2 points, within the run-to-run variation of 1.5,
so the difference is not established.

Diary: 2025-03-14 — Phase 2: optimiser settings
```

Maintenance commits, including edits to the notebook itself, carry no such line. Because
an entry cites its commits, each step is committed in two stages: first the code, with the
`Diary:` line, then the notebook entry that cites that commit's hash. Each step is
committed when it is completed rather than in batches.

Files are staged by name. Data, run outputs and local settings (such as
`.claude/settings.local.json`) are never committed, and history is rewritten only while it
is unpublished, keeping a backup branch until the user confirms the result.

## Checklist for a step

1. State the question, the hypothesis and the expected outcome.
2. Choose the reference and the data the step may not touch.
3. Run the experiment and check the variation of the measure.
4. Commit the code with the `Diary:` line.
5. Write the entry: method, results with references, interpretation, decision, scripts
   and commands, citing the commit.
6. Update the open questions and commit the notebook.
