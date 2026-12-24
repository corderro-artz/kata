# Kata Performance Report

- Version: 0.1.0-alpha
- Generated: 2026-12-24T11:58:04.249Z
- Commit: 28aecbbe3506f5ebdae57084f2f8f36937311201
- Branch: main
- Runs: 3 (3-run average)

## Environment

- Node: v24.24.0
- Platform: linux x64
- CPU: Intel(R) Xeon(R) 6975P-C
- Chrome: unknown
- Build duration: 3961.82 ms

## Kata Spec Budgets

Source: internal

| Budget | Status | Actual | Target | Source |
| --- | --- | --- | --- | --- |
| First render | PASS | 53.2 ms | 100 ms | 6.1 Hard Constraints |
| View switch | PASS | 2.67 ms | 50 ms | 6.1 Hard Constraints |
| Expand/collapse | PASS | 0.53 ms | 16 ms | 6.1 Hard Constraints |
| Initial bundle gzip | PASS | 27.74 KB (28402 B) | 50.00 KB (51200 B) | 7. Bundle Strategy |
| Long tasks over 50ms | FAIL | 0.33 count | 0 count | 6.1 Hard Constraints |

## Bundle

- Initial raw: 85.59 KB (87643 B)
- Initial gzip: 27.74 KB (28402 B)
- Total raw: 459.49 KB (470520 B)
- Total gzip: 193.10 KB (197731 B)

## Lighthouse

### Mobile

- Score: 99.67
- FCP: 1374.86 ms
- Speed Index: 1374.86 ms
- LCP: 1544.52 ms
- TBT: 0 ms
- CLS: 0
- Main-thread work: 578.5 ms
- Script bootup: 42.73 ms

### Desktop

- Score: 90
- FCP: 1372.66 ms
- Speed Index: 1372.66 ms
- LCP: 1541.16 ms
- TBT: 0 ms
- CLS: 0
- Main-thread work: 346.49 ms
- Script bootup: 45.55 ms

## App Interaction Metrics

- First render: 53.2 ms
- Parse worker time: 0.27 ms
- Parse node count: 82
- Max view switch: 2.67 ms
- Max tree toggle: 0.53 ms
- Long tasks: 0.33
- Max long task: 20.33 ms
- DOMContentLoaded: 22.07 ms
- Load event: 31.7 ms
- JS heap used: 1798.03 KB (1841178 B)

## Google Core Web Vitals

Source: https://web.dev/articles/vitals

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Largest Contentful Paint | PASS | 1544.52 ms | 2500 ms | web.dev defines good LCP as 2.5s or less at the 75th percentile. |
| Cumulative Layout Shift | PASS | 0 | 0.1 | web.dev defines good CLS as 0.1 or less at the 75th percentile. |

- web.dev defines good INP as 200ms or less at the 75th percentile.
- This release report is lab-based; INP needs RUM. TBT is reported as the lab proxy per web.dev guidance.

## Chrome Lighthouse Performance Score

Source: https://developer.chrome.com/docs/lighthouse/performance/performance-scoring

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Mobile Lighthouse score | PASS | 99.67 | 90 | Chrome Docs classifies 90-100 as Good. |
| Desktop Lighthouse score | PASS | 90 | 90 | Chrome Docs classifies 90-100 as Good. |

- Lighthouse 10 weights: FCP 10%, Speed Index 10%, LCP 25%, TBT 30%, CLS 25%.
- Scores fluctuate with device conditions and test variability; use repeated runs for trend analysis.
