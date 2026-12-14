# Performance Proof Notes

## Repositories

- **Proof repository (private):** `https://github.com/Priyanshu123-coder/Mirai-alpha-performance-proof-` (working branch `agent-work`)
- **Replica repository (public):** `https://github.com/Priyanshu123-coder/Mirai-Alpha-performance-replica` (working branch `agent-work`, final commit `b8c16d3`)

## Environment & Tool Versions (Stage 1, Step 5)

- **Operating System:** Windows
- **Google Chrome:** `142.0.7444.60`
- **Node.js:** `v24.14.0`
- **Lighthouse CLI:** `13.8.0`
- **Python:** `3.14.7`
- **Git:** `git version 2.54.0.windows.1`

## Live-Site Baseline Summary (`https://www.miraialpha.in/`, `evidence/baseline.csv`)

Measured on `2026-12-14` (`n = 5` mobile + `n = 5` desktop runs, Lighthouse `13.8.0`, 0 failed runs):

| Mode | Metric | Median | Min | Max |
| --- | --- | ---: | ---: | ---: |
| Mobile (`n=5`) | Performance Score | 0.5800 | 0.5300 | 0.6700 |
| Mobile (`n=5`) | LCP (ms) | 3526.3685 (3.53 s) | 2763.0985 | 3742.5956 |
| Mobile (`n=5`) | TBT (ms) | 1338.4416 | 578.0000 | 1926.0170 |
| Mobile (`n=5`) | CLS | 0.0000 | 0.0000 | 0.0123 |
| Mobile (`n=5`) | FCP (ms) | 3526.3685 | 2763.0985 | 3742.5956 |
| Mobile (`n=5`) | Speed Index (ms) | 4305.5430 | 3696.3211 | 5986.7516 |
| Desktop (`n=5`) | Performance Score | 0.9200 | 0.7500 | 0.9500 |
| Desktop (`n=5`) | LCP (ms) | 1191.1854 (1.19 s) | 949.5347 | 1250.3220 |
| Desktop (`n=5`) | TBT (ms) | 76.5000 | 18.0000 | 351.6026 |
| Desktop (`n=5`) | CLS | 0.0054 | 0.0054 | 0.0055 |
| Desktop (`n=5`) | FCP (ms) | 1191.1854 | 949.5347 | 1250.3220 |
| Desktop (`n=5`) | Speed Index (ms) | 1785.6107 | 1549.1065 | 2515.7263 |

## Log

### 2026-12-14 — Start performance proof pack
- Cloned `Mirai-alpha-performance-proof-` and created working branch `agent-work`.
- Initialized folder structure (`runs/`, `screenshots/`, `evidence/`, `report/`) and verified installed CLI tool versions.
- Read-only scope established: no edits to live `miraialpha.in`; no live-site assets copied into the public replica repository.

### 2026-12-14 — Stage 2 Live Baseline, DevTools Findings, and PageSpeed Check
- Ran 5 mobile and 5 desktop Lighthouse `13.8.0` audits against `https://www.miraialpha.in/`, saving 20 unedited `.report.json` and `.report.html` files in `runs/` and generating `evidence/baseline.csv` via `summarize.py`.
- Checked Chrome DevTools Network, CSS rule coverage (`CSS.stopRuleUsageTracking`), Lighthouse V8 JS treemap coverage, and 5 cache-disabled reload `PerformanceObserver` LCP measurements (`median = 1044 ms`), logged in `evidence/findings.csv`.
- Checked `https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fwww.miraialpha.in%2F` and the PageSpeed Insights v5 API: the PSI web UI reported `"Unable to resolve https://www.miraialpha.in/. Try checking the URL for validity."` (`screenshots/pagespeed-status.png`), and the unauthenticated PSI v5 endpoint returned `HTTP 429` (`Queries per day` quota exceeded).

### 2026-12-14 — Stage 4 Hashes, Report PDF, and Self-Audit
- Built `report/performance-report.pdf` documenting Summary, Method, Baseline, Findings, Fixes & Results (clearly labeled as replica results from `Mirai-Alpha-performance-replica`), Recommendations, Limits, and Reproduction Commands.
- Generated SHA-256 hash records in `evidence/hashes.txt` using Windows PowerShell `Get-FileHash`.
- Verified self-audit checklist (Appendix C) — noted manually required actions: interactive PageSpeed Insights capture with OS clock if PSI resolves from user's browser session, 60–90s unlisted screen recording added to `README.md`, and inviting reviewer as collaborator.
