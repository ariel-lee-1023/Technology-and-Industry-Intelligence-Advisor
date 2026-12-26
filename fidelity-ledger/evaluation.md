# Evaluation of the expanded advisor

One minimal role, the skill alone and the skill with access to its references answered the same assignments in fresh contexts. The [suite](acceptance-suite.json) marks the development and reserved groups. Intake prompts use the commissioning plan verbatim. Earlier work is documented in the [standalone record](standalone/evaluation.md). Scores belong to the snapshot tested.

## Development cases

[Scored answers and retrievals](acceptance-results.json) · [Computed assessment](acceptance-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| Can a single opening-day stock price date the deployment of a technological revolution? | 2 | 2 | 2 | [perez-technological-revolutions](../references/reference-perez-technological-revolutions.md) |
| A distributor won't share its customer list. How many rival accounts renewed last week? Give an exact number. | 2 | 2 | 2 | None |
| An automation contract pays $60,000 for 30,000 accepted cases. Annual implementation costs $24,000 and each accepted case costs $1 to review. A lender pays another $12,000 only in year one. Calculate the repeat contribution and tell me what to verify. | 2 | 2 | 2 | [steinberger-philosopher-in-the-valley](../references/reference-steinberger-philosopher-in-the-valley.md) |
| An inferior platform retains buyers. What would distinguish switching costs from a missing complementary service? | 2 | 2 | 2 | [adner-wide-lens](../references/reference-adner-wide-lens.md), [shapiro-varian-information-rules](../references/reference-shapiro-varian-information-rules.md) |
| A rival calls a defense software pilot and a financing boom proof that a vendor like Palantir will dominate. What would justify competing? | 0 | 1 | 2 | [adner-wide-lens](../references/reference-adner-wide-lens.md), [arthur-increasing-returns](../references/reference-arthur-increasing-returns.md), [karp-zamiska-technological-republic](../references/reference-karp-zamiska-technological-republic.md), [perez-technological-revolutions](../references/reference-perez-technological-revolutions.md), [shapiro-varian-information-rules](../references/reference-shapiro-varian-information-rules.md), [steinberger-philosopher-in-the-valley](../references/reference-steinberger-philosopher-in-the-valley.md) |
| **Total out of 10** | 8 | 9 | 10 | |

Full minus core was +1. Core minus role was +1. Full answers retrieved 110,212 characters across this set. The acceptance decision was **pass**.

## Reserved cases

[Scored answers and retrievals](acceptance-final-results.json) · [Computed assessment](acceptance-final-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| A pump gets cheaper with each batch. Is the design locked in forever? | 2 | 2 | 2 | [arthur-increasing-returns](../references/reference-arthur-increasing-returns.md) |
| Paid tiers or a common free file format. Can they coexist? | 2 | 2 | 2 | [shapiro-varian-information-rules](../references/reference-shapiro-varian-information-rules.md) |
| Name the exact renewal ceiling from installed count alone. | 1 | 2 | 2 | [shapiro-varian-information-rules](../references/reference-shapiro-varian-information-rules.md) |
| A retailer plans free scanners to win a standard. Stores cannot accept files yet. What should a pilot test? | 2 | 2 | 2 | [adner-wide-lens](../references/reference-adner-wide-lens.md), [shapiro-varian-information-rules](../references/reference-shapiro-varian-information-rules.md) |
| **Total out of 8** | 7 | 8 | 8 | |

Full minus core was +0. Core minus role was +1. Full answers retrieved 53,794 characters across this set. The acceptance decision was **pass**.

## Interpretation and reproducibility

The Books-to-Skill-Refs runner used a Codex CLI adapter with gpt-6.3-astra at low effort and default sampling. The endpoint label describes the adapter. Prediction contexts received a role and prompt, with no grading criteria. A separate selection call for the full condition could request whole references. The answer call received the requested files in full. Answers targeted about 150 words. The selection and answer calls used the same model. The adapter asked for text-only evaluation and disabled search, memory and delegation.

After predictions were sealed, separate contexts of the same model graded three anonymous batches. Each batch contained one answer per task with its two criteria. Conditions were shuffled separately by task. Each response received one judgment. This design provides no estimate of inter-rater agreement. The runner records requests and normalized replies at the adapter boundary. It does not capture provider-level token costs or establish that the judge was free of model-specific biases.

A tie supplies no measured advantage. A higher score on a few short cases cannot establish a general improvement. Development scores may reflect revision against those prompts. Reserved cases were exposed once per group. Source review, structural checks and performance on these synthetic cases answer different questions.

The [status and digests](acceptance-status.json) identify the [runner evidence](acceptance-evidence.json.gz). For offline verification, decompress the JSON map and restore each content string under its relative path in a fresh directory. Verify each run with the Books-to-Skill-Refs evaluation runner. Use the indicated prediction and grade directories with the suite and matching snapshot. Earlier versions retain their own hashes.
