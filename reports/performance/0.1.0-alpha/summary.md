# Kata Performance Report

- Version: 0.1.0-alpha
- Generated: 2026-11-16T12:32:35.265Z
- Commit: 78ff2c38c365ed342ef33cab295582635c1087f4
- Branch: main
- Runs: 3 (3-run average)

## Environment

- Node: v24.22.2
- Platform: linux x64
- CPU: AMD EPYC 7763 64-Core Processor
- Chrome: unknown
- Build duration: 5893.1 ms

## Kata Spec Budgets

Source: internal

| Budget | Status | Actual | Target | Source |
| --- | --- | --- | --- | --- |
| First render | PASS | 53.13 ms | 100 ms | 6.1 Hard Constraints |
| View switch | PASS | 5.07 ms | 50 ms | 6.1 Hard Constraints |
| Expand/collapse | PASS | 0.83 ms | 16 ms | 6.1 Hard Constraints |
| Initial bundle gzip | PASS | 27.74 KB (28402 B) | 50.00 KB (51200 B) | 7. Bundle Strategy |
| Long tasks over 50ms | PASS | 0 count | 0 count | 6.1 Hard Constraints |

## Bundle

- Initial raw: 85.59 KB (87643 B)
- Initial gzip: 27.74 KB (28402 B)
- Total raw: 459.47 KB (470502 B)
- Total gzip: 193.08 KB (197711 B)

## Lighthouse

### Mobile

- Score: 100
- FCP: 1353.2 ms
- Speed Index: 1353.2 ms
- LCP: 1607.03 ms
- TBT: 5 ms
- CLS: 0
- Main-thread work: 545.53 ms
- Script bootup: 62.91 ms

### Desktop

- Score: 89.67
- FCP: 1374.5 ms
- Speed Index: 1374.5 ms
- LCP: 1578.32 ms
- TBT: 5.17 ms
- CLS: 0
- Main-thread work: 504.86 ms
- Script bootup: 63.86 ms

## App Interaction Metrics

- First render: 53.13 ms
- Parse worker time: 0.43 ms
- Parse node count: 82
- Max view switch: 5.07 ms
- Max tree toggle: 0.83 ms
- Long tasks: 0
- Max long task: 0 ms
- DOMContentLoaded: 33.8 ms
- Load event: 46.27 ms
- JS heap used: 1838.20 KB (1882319 B)

## Google Core Web Vitals

Source: https://web.dev/articles/vitals

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Largest Contentful Paint | PASS | 1607.03 ms | 2500 ms | web.dev defines good LCP as 2.5s or less at the 75th percentile. |
| Cumulative Layout Shift | PASS | 0 | 0.1 | web.dev defines good CLS as 0.1 or less at the 75th percentile. |

- web.dev defines good INP as 200ms or less at the 75th percentile.
- This release report is lab-based; INP needs RUM. TBT is reported as the lab proxy per web.dev guidance.

## Chrome Lighthouse Performance Score

Source: https://developer.chrome.com/docs/lighthouse/performance/performance-scoring

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Mobile Lighthouse score | PASS | 100 | 90 | Chrome Docs classifies 90-100 as Good. |
| Desktop Lighthouse score | FAIL | 89.67 | 90 | Chrome Docs classifies 90-100 as Good. |

- Lighthouse 10 weights: FCP 10%, Speed Index 10%, LCP 25%, TBT 30%, CLS 25%.
- Scores fluctuate with device conditions and test variability; use repeated runs for trend analysis.
