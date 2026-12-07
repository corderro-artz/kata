# Kata Performance Report

- Version: 0.1.0-alpha
- Generated: 2026-12-07T14:54:18.864Z
- Commit: 4f5071817d43f716e3d6239520f843ab1975d19a
- Branch: main
- Runs: 3 (3-run average)

## Environment

- Node: v24.22.3
- Platform: linux x64
- CPU: INTEL(R) XEON(R) PLATINUM 8573C
- Chrome: unknown
- Build duration: 5677.12 ms

## Kata Spec Budgets

Source: internal

| Budget | Status | Actual | Target | Source |
| --- | --- | --- | --- | --- |
| First render | PASS | 50.2 ms | 100 ms | 6.1 Hard Constraints |
| View switch | PASS | 3.57 ms | 50 ms | 6.1 Hard Constraints |
| Expand/collapse | PASS | 0.83 ms | 16 ms | 6.1 Hard Constraints |
| Initial bundle gzip | PASS | 27.74 KB (28402 B) | 50.00 KB (51200 B) | 7. Bundle Strategy |
| Long tasks over 50ms | PASS | 0 count | 0 count | 6.1 Hard Constraints |

## Bundle

- Initial raw: 85.59 KB (87643 B)
- Initial gzip: 27.74 KB (28402 B)
- Total raw: 459.49 KB (470519 B)
- Total gzip: 193.10 KB (197731 B)

## Lighthouse

### Mobile

- Score: 99.33
- FCP: 1372.06 ms
- Speed Index: 1372.06 ms
- LCP: 1574.09 ms
- TBT: 3.67 ms
- CLS: 0
- Main-thread work: 496.1 ms
- Script bootup: 55.13 ms

### Desktop

- Score: 90
- FCP: 1382.38 ms
- Speed Index: 1382.38 ms
- LCP: 1558.38 ms
- TBT: 1.17 ms
- CLS: 0
- Main-thread work: 476.65 ms
- Script bootup: 58.48 ms

## App Interaction Metrics

- First render: 50.2 ms
- Parse worker time: 0.4 ms
- Parse node count: 82
- Max view switch: 3.57 ms
- Max tree toggle: 0.83 ms
- Long tasks: 0
- Max long task: 0 ms
- DOMContentLoaded: 31 ms
- Load event: 42.03 ms
- JS heap used: 3449.31 KB (3532097 B)

## Google Core Web Vitals

Source: https://web.dev/articles/vitals

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Largest Contentful Paint | PASS | 1574.09 ms | 2500 ms | web.dev defines good LCP as 2.5s or less at the 75th percentile. |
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
