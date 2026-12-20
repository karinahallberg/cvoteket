# Dashboard metrics: definitions

This document defines every metric shown in the CVoteket dashboard so readers can understand what is counted, what is excluded, and what the number does—and does not—mean.

## Guiding principles

- Measure project activity and test health, not applicants or their documents.
- Use fictional test fixtures for automated tests.
- Do not present workflow test counts as counts of real CVs checked.
- State the source, time window, last-updated time, and known limitations for each metric.
- Do not treat public repository activity as a count of unique people unless the data source genuinely supports that conclusion.

## Metric register

| Metric | Definition / counting rule | Source | Period | Exclusions / limitations | Last reviewed |
|---|---|---|---|---|---|
| Automated test runs | **[Define which workflow runs count; e.g. completed runs on the default branch.]** | **[ADD]** | **[ADD]** | **[ADD]** | **[DATE]** |
| Passing test runs | **[Define a passing run and whether reruns are counted.]** | **[ADD]** | **[ADD]** | **[ADD]** | **[DATE]** |
| Failing test runs | **[Define a failed run; clarify treatment of cancelled, skipped, or timed-out runs.]** | **[ADD]** | **[ADD]** | **[ADD]** | **[DATE]** |
| Stars | **[Define whether this is a current total or period change.]** | **[ADD]** | **[ADD]** | **[ADD]** | **[DATE]** |
| Forks | **[Define whether this is a current total or period change.]** | **[ADD]** | **[ADD]** | **[ADD]** | **[DATE]** |
| Issues / pull requests | **[Define opened, closed, or merged items and the time window.]** | **[ADD]** | **[ADD]** | **[ADD]** | **[DATE]** |
| Other | **[Add metric and exact definition.]** | **[ADD]** | **[ADD]** | **[ADD]** | **[DATE]** |

## Required notes for each metric

For each published figure, document:

1. The exact calculation or counting rule.
2. The source and collection method.
3. The time window and time zone, if relevant.
4. Whether it is a total, a change over time, or a rate.
5. How reruns, duplicates, cancelled runs, bots, or unavailable data are handled.
6. The date it was last checked.
7. What readers should not infer from the figure.

## CV and application data

The dashboard does **not** count real CVs or applications checked by default. Test runs against fictional fixtures measure the project's software tests only. If the project ever proposes measuring real-world use, document the purpose, consent, data minimisation, retention, access, and deletion process before collecting anything.

## Change history

- **[DATE]** — **[Describe definition or methodology change and why.]**
- **[DATE]** — **[Add another entry as needed.]**
