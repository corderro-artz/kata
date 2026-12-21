# Kata Performance Report

- Version: 0.1.0-alpha
- Generated: 2026-12-21T11:37:58.889Z
- Commit: 2839befb0ebc128776c94348b3cb5e55364de671
- Branch: main
- Runs: 3 (3-run average)

## Environment

- Node: v24.24.0
- Platform: linux x64
- CPU: Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz
- Chrome: unknown
- Build duration: 6000.85 ms

## Kata Spec Budgets

Source: internal

| Budget | Status | Actual | Target | Source |
| --- | --- | --- | --- | --- |
| First render | PASS | 52.1 ms | 100 ms | 6.1 Hard Constraints |
| View switch | PASS | 4.43 ms | 50 ms | 6.1 Hard Constraints |
| Expand/collapse | PASS | 0.97 ms | 16 ms | 6.1 Hard Constraints |
| Initial bundle gzip | PASS | 27.74 KB (28402 B) | 50.00 KB (51200 B) | 7. Bundle Strategy |
| Long tasks over 50ms | FAIL | 0.33 count | 0 count | 6.1 Hard Constraints |

## Bundle

- Initial raw: 85.59 KB (87643 B)
- Initial gzip: 27.74 KB (28402 B)
- Total raw: 459.48 KB (470509 B)
- Total gzip: 193.09 KB (197726 B)

## Lighthouse

### Mobile

- Score: 99.33
- FCP: 1368.81 ms
- Speed Index: 1368.81 ms
- LCP: 1599.79 ms
- TBT: 8.5 ms
- CLS: 0
- Main-thread work: 584.71 ms
- Script bootup: 60.89 ms

### Desktop

- Score: 90
- FCP: 1371.1 ms
- Speed Index: 1371.1 ms
- LCP: 1573.02 ms
- TBT: 2.67 ms
- CLS: 0
- Main-thread work: 530.68 ms
- Script bootup: 62.68 ms

## App Interaction Metrics

- First render: 52.1 ms
- Parse worker time: 0.43 ms
- Parse node count: 82
- Max view switch: 4.43 ms
- Max tree toggle: 0.97 ms
- Long tasks: 0.33
- Max long task: 158.67 ms
- DOMContentLoaded: 32.77 ms
- Load event: 47.6 ms
- JS heap used: 2067.26 KB (2116871 B)

## Google Core Web Vitals

Source: https://web.dev/articles/vitals

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Largest Contentful Paint | PASS | 1599.79 ms | 2500 ms | web.dev defines good LCP as 2.5s or less at the 75th percentile. |
| Cumulative Layout Shift | PASS | 0 | 0.1 | web.dev defines good CLS as 0.1 or less at the 75th percentile. |

- web.dev defines good INP as 200ms or less at the 75th percentile.
- This release report is lab-based; INP needs RUM. TBT is reported as the lab proxy per web.dev guidance.

## Chrome Lighthouse Performance Score

Source: https://developer.chrome.com/docs/lighthouse/performance/performance-scoring

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Mobile Lighthouse score | PASS | 99.33 | 90 | Chrome Docs classifies 90-100 as Good. |
| Desktop Lighthouse score | PASS | 90 | 90 | Chrome Docs classifies 90-100 as Good. |

- Lighthouse 10 weights: FCP 10%, Speed Index 10%, LCP 25%, TBT 30%, CLS 25%.
- Scores fluctuate with device conditions and test variability; use repeated runs for trend analysis.
