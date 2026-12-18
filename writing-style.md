---
name: writing-style
description: "Style guide for writing or revising expository and analytical prose: reports, results analyses, papers, teaching texts, documentation and technical explanations, in any language."
---

# Writing style

This guide covers how to build sentences and paragraphs in expository and analytical prose, both in new texts and in revisions. Other skills that produce prose rely on it for style and add only what is specific to their task. The text is written in the language the user asks for, following that language's conventions.

The goal is a text the reader can follow from start to finish without rebuilding the links between ideas on their own: each sentence builds on the previous one, each figure comes with what it means, and each conclusion can be traced back to its evidence.

## The main defect: fragmented text

The most common problem is a text made of short, independent sentences with no connectives between them. Each may be correct, yet the reader has to work out alone what is cause, consequence, exception or side detail, and the paragraph reads as a list without bullets.

> Fragmented: The service retries failed requests. Each retry adds load. During an outage, many clients fail at the same time. They all retry. The service cannot recover.

> Rewritten: Retrying failed requests makes a service more tolerant of transient errors, but it can also prevent recovery from an outage. When the service goes down, many clients fail at the same moment and retry together, so the load when it comes back is higher than normal and it fails again.

When two pieces of information are linked by cause, condition, contrast, concession or purpose, show that link in the syntax, through subordination or a connective (because, so, however, although, in turn, overall). Short sentences remain useful for emphasis and conclusions. Split a sentence only when it joins unrelated ideas or forces the reader to go back. To refer back, use a demonstrative with a noun ("these results", "this delay") whose referent is close and unambiguous, instead of a bare "this".

## Paragraphs

A paragraph deals with one subject and usually moves from an opening sentence that places it in the argument, to the evidence, its interpretation, any caveats, and the link to what comes next. Evidence without interpretation and interpretation without evidence are always defects.

## Explaining

- **Context before the solution.** State the problem, then the mechanism that solves it, then its consequences and limitations.
- **Terms defined before use.** Define each technical term and expand each abbreviation on first mention. If a sentence relies on something ("the three cases"), it must already have been introduced.
- **One spelling per term** throughout the text.
- **Say what a thing is**, instead of "it is not X, it is Y".
- **No repetition across sections**, though a brief reminder is welcome when the reader needs it.

## Data and evidence

- Give the full measure: name, value, unit and a reference for judging it ("a response time of 240 ms, above the 200 ms target").
- In comparisons, give before, after and the proportion ("fell from 284 to 255, about 10%"), and relate absolute values to relative ones.
- After the numbers, say what they reveal. Explain what did not change and what defies expectation, and point out when independent sources agree.
- Describe how the data was obtained before the results, and format numbers consistently, keeping the precision of the source.
- State observations plainly and qualify inferences by the strength of the evidence (*indicates*, *suggests*, *shows*). Record limitations, but do not hedge every sentence.

## Register and form

- Use a formal, impersonal register and complete sentences. Avoid rhetorical questions, exclamations, colloquialisms and phrases such as "the basic idea is simple".
- Prefer prose. Use lists only for parallel, independent items; steps that depend on one another read better in prose, which says why each leads to the next.
- Open with context: the object, the problem or the purpose of the section. Close analytical sections with a synthesis that weighs positive and negative points without repeating the figures.
- Avoid the excesses of the connected style: deep subordination, stacked or repeated connectives, empty formulas such as "it is important to note that", and correct but irrelevant information.

## Final review

- Does any paragraph read as a sequence of loose sentences, or leave a relation of cause or contrast implicit?
- Does every mechanism follow its problem, and every figure come with its interpretation?
- Are terms defined on first mention, spelled consistently, and referred back to unambiguously?
- Does the degree of certainty match the evidence?
