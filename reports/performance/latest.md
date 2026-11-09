# Kata Performance Report

- Version: 0.1.0-alpha
- Generated: 2026-11-09T04:13:31.538Z
- Commit: f17a9ce4315cbf6d75e6e29c45e0aa3df4f42089
- Branch: main
- Runs: 3 (3-run average)

## Environment

- Node: v24.22.2
- Platform: linux x64
- CPU: AMD EPYC 7763 64-Core Processor
- Chrome: unknown
- Build duration: 5871.58 ms

## Kata Spec Budgets

Source: internal

| Budget | Status | Actual | Target | Source |
| --- | --- | --- | --- | --- |
| First render | PASS | 54.9 ms | 100 ms | 6.1 Hard Constraints |
| View switch | PASS | 4.8 ms | 50 ms | 6.1 Hard Constraints |
| Expand/collapse | PASS | 0.87 ms | 16 ms | 6.1 Hard Constraints |
| Initial bundle gzip | PASS | 27.74 KB (28402 B) | 50.00 KB (51200 B) | 7. Bundle Strategy |
| Long tasks over 50ms | PASS | 0 count | 0 count | 6.1 Hard Constraints |

## Bundle

- Initial raw: 85.59 KB (87643 B)
- Initial gzip: 27.74 KB (28402 B)
- Total raw: 459.47 KB (470500 B)
- Total gzip: 193.07 KB (197705 B)

## Lighthouse

### Mobile

- Score: 99.67
- FCP: 1357.05 ms
- Speed Index: 1357.05 ms
- LCP: 1615.53 ms
- TBT: 12 ms
- CLS: 0
- Main-thread work: 1983.95 ms
- Script bootup: 1352.01 ms

### Desktop

- Score: 89
- FCP: 1358.76 ms
- Speed Index: 1358.76 ms
- LCP: 1619.44 ms
- TBT: 19 ms
- CLS: 0
- Main-thread work: 1982.52 ms
- Script bootup: 1359.82 ms

## App Interaction Metrics

- First render: 54.9 ms
- Parse worker time: 0.53 ms
- Parse node count: 82
- Max view switch: 4.8 ms
- Max tree toggle: 0.87 ms
- Long tasks: 0
- Max long task: 0 ms
- DOMContentLoaded: 34.5 ms
- Load event: 49.9 ms
- JS heap used: 1884.17 KB (1929387 B)

## Google Core Web Vitals

Source: https://web.dev/articles/vitals

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Largest Contentful Paint | PASS | 1615.53 ms | 2500 ms | web.dev defines good LCP as 2.5s or less at the 75th percentile. |
| Cumulative Layout Shift | PASS | 0 | 0.1 | web.dev defines good CLS as 0.1 or less at the 75th percentile. |

- web.dev defines good INP as 200ms or less at the 75th percentile.
- This release report is lab-based; INP needs RUM. TBT is reported as the lab proxy per web.dev guidance.

## Chrome Lighthouse Performance Score

Source: https://developer.chrome.com/docs/lighthouse/performance/performance-scoring

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Mobile Lighthouse score | PASS | 99.67 | 90 | Chrome Docs classifies 90-100 as Good. |
| Desktop Lighthouse score | FAIL | 89 | 90 | Chrome Docs classifies 90-100 as Good. |

- Lighthouse 10 weights: FCP 10%, Speed Index 10%, LCP 25%, TBT 30%, CLS 25%.
- Scores fluctuate with device conditions and test variability; use repeated runs for trend analysis.
