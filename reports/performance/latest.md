# Kata Performance Report

- Version: 0.1.0-alpha
- Generated: 2026-11-30T15:02:34.188Z
- Commit: 105ff1575333fe6d0d6d326a84dbd472476ee485
- Branch: main
- Runs: 3 (3-run average)

## Environment

- Node: v24.22.3
- Platform: linux x64
- CPU: Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz
- Chrome: unknown
- Build duration: 5961.27 ms

## Kata Spec Budgets

Source: internal

| Budget | Status | Actual | Target | Source |
| --- | --- | --- | --- | --- |
| First render | PASS | 53.3 ms | 100 ms | 6.1 Hard Constraints |
| View switch | PASS | 4.63 ms | 50 ms | 6.1 Hard Constraints |
| Expand/collapse | PASS | 0.87 ms | 16 ms | 6.1 Hard Constraints |
| Initial bundle gzip | PASS | 27.74 KB (28402 B) | 50.00 KB (51200 B) | 7. Bundle Strategy |
| Long tasks over 50ms | PASS | 0 count | 0 count | 6.1 Hard Constraints |

## Bundle

- Initial raw: 85.59 KB (87643 B)
- Initial gzip: 27.74 KB (28402 B)
- Total raw: 459.48 KB (470507 B)
- Total gzip: 193.08 KB (197717 B)

## Lighthouse

### Mobile

- Score: 99
- FCP: 1389.25 ms
- Speed Index: 1389.25 ms
- LCP: 1569.25 ms
- TBT: 5 ms
- CLS: 0
- Main-thread work: 551.03 ms
- Script bootup: 62.35 ms

### Desktop

- Score: 89.33
- FCP: 1365.74 ms
- Speed Index: 1365.74 ms
- LCP: 1630.49 ms
- TBT: 6.67 ms
- CLS: 0
- Main-thread work: 558.33 ms
- Script bootup: 66.68 ms

## App Interaction Metrics

- First render: 53.3 ms
- Parse worker time: 0.43 ms
- Parse node count: 82
- Max view switch: 4.63 ms
- Max tree toggle: 0.87 ms
- Long tasks: 0
- Max long task: 0 ms
- DOMContentLoaded: 31.9 ms
- Load event: 47.23 ms
- JS heap used: 1986.93 KB (2034619 B)

## Google Core Web Vitals

Source: https://web.dev/articles/vitals

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Largest Contentful Paint | PASS | 1569.25 ms | 2500 ms | web.dev defines good LCP as 2.5s or less at the 75th percentile. |
| Cumulative Layout Shift | PASS | 0 | 0.1 | web.dev defines good CLS as 0.1 or less at the 75th percentile. |

- web.dev defines good INP as 200ms or less at the 75th percentile.
- This release report is lab-based; INP needs RUM. TBT is reported as the lab proxy per web.dev guidance.

## Chrome Lighthouse Performance Score

Source: https://developer.chrome.com/docs/lighthouse/performance/performance-scoring

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Mobile Lighthouse score | PASS | 99 | 90 | Chrome Docs classifies 90-100 as Good. |
| Desktop Lighthouse score | FAIL | 89.33 | 90 | Chrome Docs classifies 90-100 as Good. |

- Lighthouse 10 weights: FCP 10%, Speed Index 10%, LCP 25%, TBT 30%, CLS 25%.
- Scores fluctuate with device conditions and test variability; use repeated runs for trend analysis.
