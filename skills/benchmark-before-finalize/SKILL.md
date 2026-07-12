---
name: benchmark-before-finalize
description: Before declaring a new skill, prompt, or reusable artifact "lean enough," "well-scoped," or "in line with common practice," fetch 2-3 real comparable published examples and cite actual measurements instead of asserting from priors. Use whenever creating or trimming a skill, slash command, prompt template, or similar reusable artifact — especially when judging length, complexity, or scope.
---

# Benchmark Before Finalize

## When to use this skill

- Creating or trimming a skill, slash command, prompt template, or other reusable artifact
- About to claim something is "lean," "minimal," "well-scoped," or "standard practice" without having actually checked

## How to use this skill

1. Find 2-3 real comparable examples — official reference implementations, well-known community examples, or prior art in the same domain. Fetch the actual file rather than recalling it from memory; if it can't be fetched, don't cite specifics that can't be verified.
2. Measure them the same way the artifact in progress is about to be judged (line count, word count, presence of things like inline examples or narrative explanation).
3. State the comparison plainly — real numbers next to the artifact's own — instead of a qualitative claim like "this seems reasonable."
4. Let the comparison drive the revision, rather than trimming based on a guess at what "lean" should look like.

## Example

Asked to confirm a new skill wasn't "overly complicated," the instinct was to eyeball it and assert it was fine. Instead: fetched a well-known reference skill's actual file (6 lines, delegating to a 12-line companion), then several official skills of varying complexity (32, 73, 232, 291 lines) — and used those real numbers to decide how much to cut, rather than guessing.

## Keywords

benchmark, comparable examples, lean, scope check, prior art, skill length, before finalizing
