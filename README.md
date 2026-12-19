# PRISM Framework

**Understand the Business. Understand Its Value.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25092846.svg)](https://doi.org/10.5281/zenodo.25092846)

**Official release:** 13 December 2026 · [Read the published whitepaper on Zenodo](https://doi.org/10.5281/zenodo.25092846).

PRISM is a systematic methodology for evidence-driven company research, founded by Adam Leong and maintained by Million Leaf Pte. Ltd. It examines a business and its estimated economic value through five independent dimensions.

## The five dimensions

| Dimension | Core research question |
| --- | --- |
| P — Product | How does the company create value for customers? |
| R — Risk Resilience | What material risks does the company face, and how well can it withstand them? |
| I — Industry & Innovation | How are the industry, customer demand and technology evolving? |
| S — Strategy & Competitive Advantage | How does the company build, defend and renew its competitive position? |
| M — Market Valuation | Is the market price reasonable relative to the company's estimated value? |

Each dimension is assessed independently on a scale of 1 to 5, with 5 representing the most favourable assessment. Each numerical score has a confidence level of High, Moderate or Low. Where reliable evidence is insufficient, the dimension is Not Rated (NR).

PRISM does not calculate an overall score, weighted average or ranking. It evaluates the business itself, not individual investment suitability, portfolio allocation or trading decisions.

## PRISM Score Profile

![Illustrative PRISM Score Profile](PRISM_Score_Profile_v1.0.svg)

The illustrative profile above shows P = 5 (High), R = 2 (High), I = 4 (Moderate), S = 4 (Moderate) and M = 3 (Moderate). It does not represent an actual company.

The whitepaper defines the official rendering rules, including dimension colours, shared-score markers, confidence and Not Rated representation.

## Repository resources

| Resource | Purpose |
| --- | --- |
| [Framework Whitepaper v1.0 — PDF (Zenodo)](https://doi.org/10.5281/zenodo.25092846) | Formatted methodology document |
| [Framework Whitepaper v1.0 — Markdown](PRISM_Framework_Whitepaper_v1.0.md) | Machine-readable methodology and authoritative reference for AI-assisted research |
| [Company Research Prompt v1.2](PRISM_Company_Research_Prompt_v1.2.md) | Independent, evidence-driven company analysis and scoring |
| [Research Reviewer Prompt v1.1](PRISM_Research_Reviewer_Prompt_v1.1.md) | Cross-report verification, reconciliation and final independent assessment |
| [Score Profile v1.0 — SVG](PRISM_Score_Profile_v1.0.svg) | Illustrative profile and visual reference |

The Zenodo record is the authoritative published PDF. The Markdown whitepaper represents the same official methodology version. The research and reviewer prompts support its application; their version numbers are independent of the methodology version. The whitepaper takes precedence over either prompt in case of inconsistency.

Research Prompt v1.2 and Reviewer Prompt v1.1 keep the research and review workflow of the previous versions. They change how the source documents are retrieved (the official website first, this repository as an identical mirror) and how the PRISM Score Profile is produced: the AI no longer draws the profile; it builds a link to the official renderer from the final score table, so every profile follows the whitepaper's rendering rules. Earlier versions remain in this repository, unchanged, for reproducibility of reports made with them: [Company Research Prompt v1.1](PRISM_Company_Research_Prompt_v1.1.md) and [Research Reviewer Prompt v1.0](PRISM_Research_Reviewer_Prompt_v1.0.md).

## AI-assisted research: Quick start

The easiest way is the official website: https://prism.millionleaf.com/prompt generates both prompts below, ready to copy. The steps below do the same using the files in this repository.

### 1. Research a company

Use an AI assistant with suitable web research and document-reading capabilities. Replace the ticker and exchange below as needed.

```text
Read the full PRISM Framework Whitepaper v1.0 and PRISM Company Research Prompt v1.2:

https://raw.githubusercontent.com/adamleongsg/PRISM/main/PRISM_Framework_Whitepaper_v1.0.md
https://raw.githubusercontent.com/adamleongsg/PRISM/main/PRISM_Company_Research_Prompt_v1.2.md

Confirm that both documents have been fully retrieved.
If either is unavailable, stop and request the document.
Follow the whitepaper and research prompt in full.

Company ticker: ADBE
Exchange (optional): NASDAQ
```

### 2. Review independent research reports

For multi-model research, obtain at least two independent reports using the same methodology version, issuer and preferably the same research as-of date. Do not provide one analyst's conclusions to another before the independent research is complete.

Submit the reports to a capable AI reviewer with access to the underlying sources.

```text
Read the full PRISM Framework Whitepaper v1.0 and PRISM Research Reviewer Prompt v1.1:

https://raw.githubusercontent.com/adamleongsg/PRISM/main/PRISM_Framework_Whitepaper_v1.0.md
https://raw.githubusercontent.com/adamleongsg/PRISM/main/PRISM_Research_Reviewer_Prompt_v1.1.md

Research execution standard:
https://raw.githubusercontent.com/adamleongsg/PRISM/main/PRISM_Company_Research_Prompt_v1.2.md

Confirm that all three documents have been fully retrieved.
If any required document is unavailable, stop and request it.
Follow the reviewer prompt in full.

Research reports: [Attach at least two independent reports]
Review as-of date: [Specify date or use the current date]
```

Each report ends with a link to the official PRISM Score Profile image, built from its final scores. The reviewer must independently verify material evidence and reconcile disagreements. The final scores are not determined by averaging, voting or model reputation. AI-assisted assessments can contain errors and remain subject to human review.

If an AI cannot access the linked documents, provide the corresponding files directly. Record the methodology and prompt versions used for reproducibility; for an exact historical snapshot, retain the Git commit SHA or use commit-specific file links.

## Publication and licensing

- **Methodology:** PRISM Framework v1.0 — officially published 13 December 2026
- **Founder and author:** Adam Leong ([ORCID](https://orcid.org/0009-0006-8517-8319))
- **Maintainer:** Million Leaf Pte. Ltd.
- **DOI:** [10.5281/zenodo.25092846](https://doi.org/10.5281/zenodo.25092846)
- **Copyright holder:** Million Leaf Pte. Ltd.
- **Official website:** https://prism.millionleaf.com/

Copyright © 2026 Million Leaf Pte. Ltd. The whitepaper's original materials are licensed under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/). Refer to the whitepaper for licensing scope and exclusions.

PRISM is a company research framework, not a personalised investment recommendation or a prediction of future share prices.

## Methodology attribution

Framework: PRISM Framework v1.0 — Founded by Adam Leong; maintained by Million Leaf Pte. Ltd.

Suggested citation: Leong, A. (2026). *The PRISM Framework: A Systematic Methodology for Company Research* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25092846
