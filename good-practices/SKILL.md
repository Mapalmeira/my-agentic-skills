---
name: "good-practices"
description: Practices for writing documentation, tests and code, and for refactoring. Use when writing or reviewing READMEs, docstrings, tests, scripts or CLIs and when refactoring or trimming a codebase.
---

# Good practices

This guide covers what a codebase should contain and how it should be organized: its documentation, tests and code. For how to write the prose itself (sentences, paragraphs, explanations), follow the writing-style skill.

## Documentation

### Audience
Write for people without prior context, not for AI agents. People read sequentially and hold little context at once, so
each document should lead the reader from the purpose of the project to the details, explaining why things are the way
they are before how they work. For example, instead of "Results are cached in `.cache/` keyed by input hash", write
"Simulations take hours, and the same inputs are often rerun. Results are therefore cached in `.cache/`, keyed by input
hash. Delete that directory to force a rerun."

### Structure and content
- Avoid redundancy between files and within one. A file that can be drastically simplified, or that does not need to
  exist, should be cut.
- Keep cross-references between documents to the essential ones.
- Keep sections cohesive, well defined and in a clear hierarchy.
- Cut information that is correct but irrelevant, and add what is missing and should be documented.
- Document each way of using a tool once, instead of listing minor variations of the same command.
- Say what a tool takes and produces: what each argument is, where a command must run from and where it looks for
  its inputs.

### Keeping it accurate
- Fix information that is wrong, outdated or inconsistent, between files or within one.
- After any change to the code, check that the documentation still holds: removed options, renamed things, claims
  about what the code does.
- Remove every mention of features that no longer exist.

### Scripts and code
- Every script has a `--help` explaining what it does and how to use it.
- A module docstring or script header opens with what the file does and its role, in words a newcomer understands.
  It stays within the file's own scope, starts from the purpose before any mechanism, and leaves implementation
  justifications to the code they concern.
- Code is documentation too: clear names, magic numbers as named constants.

## Tests
- One behaviour per test. Avoid tests that chain several scenarios in one function or assert on large dumps of output,
  because a failure then does not say what broke.
- Use a minimal fixture per test and check only what matters. Table-driven cases are fine for input/output pairs of one
  function.

## Code
- Prefer pure functions and keep I/O at the edges. This is what makes the logic testable and easy to refactor.
- Give each module one responsibility. A module that mixes unrelated concerns should be split.
- Keep a command-line interface consistent: one style of argument, required arguments marked as required, no hidden
  defaults for environment-specific paths.
- Fail clearly: check preconditions and exit with a message that says what was expected and what was found.
- Use shell only for simple commands with no logic worth testing; anything with logic goes to a language that can be
  unit-tested.

## Refactoring
- Merge scripts and modules that do similar or closely related work.
- Check that a refactor preserves behaviour: run the old and new versions on the same inputs and compare the outputs.

## Language
- Write everything in the repository in English: code, comments, docs and commit messages. Talk to the user in their
  own language.
