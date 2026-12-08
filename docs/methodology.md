```markdown
# Methodology: Customer Risk Rating

## Purpose
Assign each retail customer a Low / Medium / High risk rating with a clear explanation of why.

## Risk factors and scoring (draft)

| Factor | Low (1) | Medium (2) | High (3) |
|---|---|---|---|
| Country of residence | Low-risk jurisdiction | Medium-risk | FATF high-risk / monitored |
| Occupation / industry | Salaried, regulated employer | Self-employed | Cash-intensive business |
| Product | Basic savings | Current account | International transfers | terrorist financing |
| Channel | Face to face | Phone / online | Non-face-to-face onboarding |
| Expected account activity | In line with profile | Occasional spikes | Large, irregular |
| Account age | Over 3 years | 1 to 3 years | Under 1 year |
Vulnerabilities, Domestic abuse | 3rd party access | account takeovers | Cash deposit limits, just below the legal threshold |
Money laundering, placement, layering, integration | spending patterns

## Override rules (these ignore the score)
- Confirmed sanctions match: automatically High
- Politically Exposed Person (PEP): automatically High
- Adverse media confirmed: minimum Medium


## Rating bands (draft)
- Total score 6 to 9: Low
- 10 to 13: Medium
- 14 to 18: High

## Open questions
- Should all factors carry equal weight?
- Which factors should matter more, and why?
```
