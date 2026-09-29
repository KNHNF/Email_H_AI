# Milestones

## README measurement clarification, 2026-09-13

### What was built

Added a README section that distinguishes reported model scores from a reproducible evaluation.

### Why this approach

The repository contains the implementation but not the labelled benchmark set, scoring procedure, prompt version or model snapshot required to reproduce the 96% claim.

### Problems hit

The README uses "GPT-4" while the current extraction code requests `gpt-4o-mini`. Neither the test set nor the exact scoring method is retained in the public repository.

### Outcome

The README now labels the figures as indicative and states what is required before the result is used as an external claim.
