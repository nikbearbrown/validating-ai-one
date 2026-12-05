# Validating AI (AI Plus One)

## About the book

This compact rough draft teaches readers with basic ratios and probability to test an AI-generated claim before relying on it. You will recompute evidence, compare calibration and thresholds, test a change in context, look for uneven errors, and make a release, restrict or hold decision. Python and an AI account are optional.

## Start reading

Start with [Make the claim small enough to check](chapters/01-make-the-claim-testable.md). Use the [complete chapter guide](#chapter-guide) to find every chapter in reading order.

## Chapter guide

### Part 1 · Test a claim and a score

1. [Make the claim small enough to check](chapters/01-make-the-claim-testable.md): Trace a chart claim to the rows, denominators and decision it purports to support.
2. [Make a probability earn its precision](chapters/02-calibration-and-thresholds.md): Check whether scores support their claimed precision and compare threshold costs.

### Part 2 · Test behavior and the workflow

3. [Change the wrapper before changing the world](chapters/03-robustness-and-shift.md): Vary presentation or input conditions while preserving a known reference.
4. [Find whose errors the average hides](chapters/04-uneven-burdens.md): Disaggregate errors and identify the burden hidden by an overall average.
5. [Audit the work, not the completion message](chapters/05-audit-the-workflow.md): Audit intermediate steps and permissions instead of trusting a completion message.

## How to teach or study it

Start with the [figure-reading first attempt](practice/first-attempt.md). The sequence moves from one checkable claim to errors in a deployed workflow, so the [capstone](practice/capstone.md) asks for a decision with evidence rather than just a score. The [transfer check](practice/transfer.md) changes the evidence; the [field guide](practice/field-guide.md) condenses the checks for working use. The [shared-calculation exercise](practice/agreement-is-not-independent.md) asks whether a narrative, a table and a script really supply independent support. Fixtures are fictional and do not validate a deployed system.

## What’s in this repo

| Resource | Link | Coverage | Status |
| --- | --- | --- | --- |
| Manuscript | [README.md](chapters/README.md) | 5 written chapters | Compact rough draft |
| Teaching activities and assessment | [README.md](practice/README.md) | First attempt, transfer, capstone, field guide, and shared-calculation exercise | Draft |
| Figures | [library-visits.svg](figures/library-visits.svg) | 1 source SVG | Included |
| Datasets | [README.md](fixtures/README.md) | 3 synthetic files: 2 CSV, 1 JSON | Included |
| Code | [README.md](lab/README.md), [README.md](tests/README.md) | 2 checkers and 2 test modules | Python 3.9+ |
| Blueprint or syllabus | — | — | Not found |
| Slides | — | — | Not found |
| Standalone quizzes | — | — | Not found |
| Separate answer key | [Worked key](practice/agreement-worked-key.md) | Shared-calculation exercise | Open practice |
| Videos | — | — | Not found |
| Web or download edition | — | — | Not found |

## Credits, license, and corrections

No license file was found; public access does not establish reuse rights. Report errors in the [repository issues](https://github.com/nikbearbrown/validating-ai-one/issues), with the chapter and a precise location.
