# Mirai Alpha Performance Proof Pack (Private)

Private evidence, baseline telemetry, DevTools findings, integrity hashes, and audit report for `https://www.miraialpha.in/` (measured read-only on branch `agent-work`).

- **Public Synthetic Replica Repo:** https://github.com/Priyanshu123-coder/Mirai-Alpha-performance-replica (`agent-work`)
- **Final Report:** [report/performance-report.pdf](report/performance-report.pdf)
- **Raw Lighthouse Runs (20 files):** `runs/live-baseline-mobile-1..5.*` and `runs/live-baseline-desktop-1..5.*`
- **Screen Recording (60–90 s unlisted video — Step 17):** `[TODO: record 60-90s walkthrough of command, baseline.csv, HTML report, and git log, upload unlisted, and paste URL here]`

## Live Baseline Summary (`evidence/baseline.csv`, `evidence/baseline-stats.csv`)

Measured on `2026-12-14` (`n = 5` mobile + `n = 5` desktop runs, Lighthouse `13.8.0`, Chrome `142.0.7444.60`):

| Mode | Valid Runs | Score Median (min–max) | LCP Median (min–max) | TBT Median (min–max) | CLS Median (min–max) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mobile | 5 / 5 | `0.5800` (`0.53`–`0.67`) | `3526.37 ms` / `3.53 s` (`2763.10`–`3742.60 ms`) | `1338.44 ms` (`578.00`–`1926.02 ms`) | `0.0000` (`0.0000`–`0.0123`) |
| Desktop | 5 / 5 | `0.9200` (`0.75`–`0.95`) | `1191.19 ms` / `1.19 s` (`949.53`–`1250.32 ms`) | `76.50 ms` (`18.00`–`351.60 ms`) | `0.0054` (`0.0054`–`0.0055`) |

## Key Files

- [NOTES.md](NOTES.md) — Environment versions, repo links, dated execution logs, and PageSpeed limit notes
- [summarize.py](summarize.py) — Generates CSV summary rows from `runs/*.report.json`
- [evidence/baseline.csv](evidence/baseline.csv) — Extracted Lighthouse 13.8.0 metrics across all 10 live baseline runs
- [evidence/baseline-stats.csv](evidence/baseline-stats.csv) — Python `statistics.median`, `min`, and `max` summary statistics
- [evidence/findings.csv](evidence/findings.csv) — Network, main-thread performance, JS/CSS coverage, and 5-reload live LCP findings
- [evidence/hashes.txt](evidence/hashes.txt) — SHA-256 verification hashes across `runs/`, `screenshots/`, `evidence/`, and `report/`
- [report/performance-report.pdf](report/performance-report.pdf) — Full audit report (Summary, Method, Baseline, Findings, Replica Fixes & Results, Recommendations, Limits, Reproduce)

## Reproduce & Verify Integrity

```powershell
# Recompute summary CSV from raw Lighthouse JSON runs
python summarize.py

# Verify SHA-256 hashes (Windows PowerShell)
Get-ChildItem runs, screenshots, evidence, report -File | Where-Object { $_.Name -ne 'hashes.txt' } | Get-FileHash
```

## Appendix C Self-Audit

- [x] Every number in `report/performance-report.pdf` comes from `runs/`, `evidence/`, Chrome CDP instrumentation, or `Mirai-Alpha-performance-replica` summaries.
- [x] Every replica result in the report is explicitly labeled as a synthetic replica result.
- [x] All live-site runs (10 / 10) are preserved unedited; replica Fix 1 failed run (`Tracing.start` timeout) is disclosed in Section 5 & 7.
- [x] Live-site runs, screenshots, and reports remain strictly isolated in this private repository (`Mirai-alpha-performance-proof-`).
- [x] No company images, copy, or code exist in the public replica repository (`Mirai-Alpha-performance-replica`).
- [x] Commit history in the replica repository records each `Fix N` commit before its corresponding `Measure fix N` commit.
- [x] Limits (read-only live target, PageSpeed Insights resolution/quota failure, host CPU warning, and unrecorded manual screen capture) are disclosed honestly.
- [ ] Manual follow-ups for repository owner: record & upload the 60–90 s unlisted screen recording and paste its URL above, optionally add an OS-clock desktop screenshot if `pagespeed.web.dev` resolves from your local browser, and invite the reviewer as collaborator in repo Settings.
