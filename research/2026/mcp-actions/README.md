# GitHub Actions pinning in 83 MCP server repositories

Hackerbane · 29 December 2026 · Version 1.0

[Read the four-page brief (PDF)](hackerbane-mcp-actions-2026.pdf) · [Download the 30 aggregate results (CSV)](hackerbane-mcp-actions-2026-summary.csv)

Hackerbane recorded 1,470 GitHub Actions references in a sample of Model Context Protocol server projects. Larger workflows contribute more observations to the pooled rate. Ninety references in one project, for example, carry the same weight as a single reference in each of 90 projects when references are pooled.

| Question | Calculation | Result |
| --- | --- | ---: |
| What fraction of references used a full commit identifier? | 865 of 1,470 references | 58.8% |
| What did the average project pin? | Mean of 68 project fractions, each weighted equally | 30.8% |
| How often did a project pin everything? | 16 of 68 projects with at least one reference | 23.5% |

The 15 projects with no recorded Actions references are outside these denominators. The figures describe one date and a popularity-selected sample. They cannot establish whether a specific build is safe.

## Reproduce the measures

1. Start with the [source study](https://hackerbane.com/research/mcp-server-security-hygiene-2026) and its [dated source dataset](https://hackerbane.com/downloads/mcp-server-security-hygiene-2026.csv).
2. Keep one record per repository with a positive `github_actions_uses_total`. Let the pinned count be `github_actions_uses_sha_pinned`.
3. Divide the sum of pinned counts by the sum of totals for the first measure. Compute the fraction for each project before averaging for the second. Count equal pinned and total values and divide by the number of eligible projects for the third.
4. To check the separate baseline on page 3, count the positive values for `security_md`, `exact_lockfile` and `dependabot_or_renovate`, then add one when the project pins every reference.

The summary file identifies each population and unit. For the mean of project fractions, the numerator is the sum of those fractions. Percentages in the CSV are rounded to four decimals. The brief rounds to one.

## Citation and license

Hackerbane (2026). *GitHub Actions pinning in 83 MCP server repositories*. Version 1.0, 29 December. [Technical report](https://hackerbane.com/downloads/hackerbane-mcp-actions-2026.pdf).

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) applies to the brief and its aggregate CSV in this directory only. The source article, original dataset and security audit reports retain their existing terms.
