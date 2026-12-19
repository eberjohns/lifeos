---
name: request-review
description: Use at the end of a week or when stuck. Produces progress/reviews/week-NN.md, a compact, factual summary the developer can send to Claude together with the repo link.
---

# request-review

Create `progress/reviews/week-NN.md` from `templates/REVIEW_REQUEST_TEMPLATE.md`. Be factual and short; Claude will read the code too.

Include:
- **Done / not done:** each acceptance criterion with its evidence.
- **Deviations:** anything built differently from the feature file or an ADR, and why.
- **New decisions:** choices you made that deserve an ADR.
- **Risks and doubts:** where you are least sure the code is right.
- **Measurements:** speed, size, battery, or test counts asked for in the feature file.
- **Questions:** numbered, specific, answerable.
- **Where to look:** the 5 to 10 files most worth reviewing, with one line each on why.
- **Commit range:** first and last commit hash of the week.

Do not paste large code blocks; link files and line ranges.
