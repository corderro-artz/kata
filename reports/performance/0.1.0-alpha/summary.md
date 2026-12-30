# Kata Performance Report

- Version: 0.1.0-alpha
- Generated: 2026-12-30T14:09:44.102Z
- Commit: e5220b3b5b1f2b57c991b97753594aeb8a4bf535
- Branch: main
- Runs: 3 (3-run average)

## Environment

- Node: v24.24.0
- Platform: linux x64
- CPU: AMD EPYC 7763 64-Core Processor
- Chrome: unknown
- Build duration: 6184.89 ms

## Kata Spec Budgets

Source: internal

| Budget | Status | Actual | Target | Source |
| --- | --- | --- | --- | --- |
| First render | PASS | 56.83 ms | 100 ms | 6.1 Hard Constraints |
| View switch | PASS | 4.33 ms | 50 ms | 6.1 Hard Constraints |
| Expand/collapse | PASS | 0.8 ms | 16 ms | 6.1 Hard Constraints |
| Initial bundle gzip | PASS | 27.74 KB (28402 B) | 50.00 KB (51200 B) | 7. Bundle Strategy |
| Long tasks over 50ms | PASS | 0 count | 0 count | 6.1 Hard Constraints |

## Bundle

- Initial raw: 85.59 KB (87643 B)
- Initial gzip: 27.74 KB (28402 B)
- Total raw: 459.47 KB (470502 B)
- Total gzip: 193.08 KB (197710 B)

## Lighthouse

### Mobile

- Score: 99
- FCP: 1381.98 ms
- Speed Index: 1381.98 ms
- LCP: 1586.65 ms
- TBT: 7 ms
- CLS: 0
- Main-thread work: 539.34 ms
- Script bootup: 61.67 ms

### Desktop

- Score: 89.33
- FCP: 1381.68 ms
- Speed Index: 1381.68 ms
- LCP: 1588.24 ms
- TBT: 7.83 ms
- CLS: 0
- Main-thread work: 509.93 ms
- Script bootup: 64.69 ms

## App Interaction Metrics

- First render: 56.83 ms
- Parse worker time: 0.43 ms
- Parse node count: 82
- Max view switch: 4.33 ms
- Max tree toggle: 0.8 ms
- Long tasks: 0
- Max long task: 0 ms
- DOMContentLoaded: 32.03 ms
- Load event: 45.93 ms
- JS heap used: 3369.20 KB (3450062 B)

## Google Core Web Vitals

Source: https://web.dev/articles/vitals

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Largest Contentful Paint | PASS | 1586.65 ms | 2500 ms | web.dev defines good LCP as 2.5s or less at the 75th percentile. |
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
