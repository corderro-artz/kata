# Kata Performance Report

- Version: 0.1.0-alpha
- Generated: 2026-12-28T12:53:52.728Z
- Commit: c6aaead70957f7bc434c86cf498d4d59c8771ba6
- Branch: main
- Runs: 3 (3-run average)

## Environment

- Node: v24.24.0
- Platform: linux x64
- CPU: INTEL(R) XEON(R) PLATINUM 8573C
- Chrome: unknown
- Build duration: 5426.03 ms

## Kata Spec Budgets

Source: internal

| Budget | Status | Actual | Target | Source |
| --- | --- | --- | --- | --- |
| First render | PASS | 50.5 ms | 100 ms | 6.1 Hard Constraints |
| View switch | PASS | 3.57 ms | 50 ms | 6.1 Hard Constraints |
| Expand/collapse | PASS | 0.87 ms | 16 ms | 6.1 Hard Constraints |
| Initial bundle gzip | PASS | 27.74 KB (28402 B) | 50.00 KB (51200 B) | 7. Bundle Strategy |
| Long tasks over 50ms | PASS | 0 count | 0 count | 6.1 Hard Constraints |

## Bundle

- Initial raw: 85.59 KB (87643 B)
- Initial gzip: 27.74 KB (28402 B)
- Total raw: 459.47 KB (470494 B)
- Total gzip: 193.07 KB (197705 B)

## Lighthouse

### Mobile

- Score: 99.67
- FCP: 1362.73 ms
- Speed Index: 1362.73 ms
- LCP: 1590.8 ms
- TBT: 5.33 ms
- CLS: 0
- Main-thread work: 570.97 ms
- Script bootup: 57.39 ms

### Desktop

- Score: 90
- FCP: 1373.01 ms
- Speed Index: 1373.01 ms
- LCP: 1574.27 ms
- TBT: 2.17 ms
- CLS: 0
- Main-thread work: 472.02 ms
- Script bootup: 61.66 ms

## App Interaction Metrics

- First render: 50.5 ms
- Parse worker time: 0.4 ms
- Parse node count: 82
- Max view switch: 3.57 ms
- Max tree toggle: 0.87 ms
- Long tasks: 0
- Max long task: 0 ms
- DOMContentLoaded: 31.1 ms
- Load event: 43.53 ms
- JS heap used: 1857.73 KB (1902312 B)

## Google Core Web Vitals

Source: https://web.dev/articles/vitals

| Metric | Status | Actual | Target | Note |
| --- | --- | --- | --- | --- |
| Largest Contentful Paint | PASS | 1590.8 ms | 2500 ms | web.dev defines good LCP as 2.5s or less at the 75th percentile. |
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
