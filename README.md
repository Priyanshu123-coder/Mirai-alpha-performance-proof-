# Mirai Alpha Performance Proof Pack (Private)

Private evidence, baseline telemetry, DevTools findings, integrity hashes, and audit report for `https://www.miraialpha.in/` (measured read-only).

- **Public Synthetic Replica Repo:** https://github.com/Priyanshu123-coder/Mirai-Alpha-performance-replica
- **Final Report:** [report/performance-report.pdf](report/performance-report.pdf)
- **Screen Recording (60–90 s unlisted video — Step 17):** `[TODO: record 60-90s walkthrough of command, baseline.csv, HTML report, and git log, upload unlisted, and paste URL here]`

![Live vs Replica Comparison](screenshots/live-vs-replica-comparison.png)

## Repository Structure

```text
Mirai-alpha-performance-proof-/
├── NOTES.md                        # Tool versions, repo links, dated execution logs & PSI limit note
├── summarize.py                    # Extracts Lighthouse JSON metrics to CSV
├── runs/                           # 20 unedited live-baseline-mobile-1..5 & desktop-1..5 (.json + .html)
├── screenshots/                    # 8 PNGs: live renders, Lighthouse reports, diagnostics, charts, PSI status
├── evidence/
│   ├── baseline.csv                # Per-run live Lighthouse 13.8.0 summary rows
│   ├── baseline-stats.csv          # Median, minimum, and maximum statistics per mode
│   ├── findings.csv                # 21 Network, Performance, JS/CSS Coverage & 5-reload LCP findings
│   └── hashes.txt                  # SHA-256 verification digests across runs/, screenshots/, evidence/, report/
├── report/
│   └── performance-report.pdf      # Complete audit report with embedded screenshots & telemetry charts
└── README.md                       # Visual overview, baseline summary, reproduction steps & Appendix C audit
```

## Visual Evidence Gallery

| Live Target Capture (`miraialpha.in`) | Lighthouse Telemetry (`13.8.0`) |
| :---: | :---: |
| ![Live Desktop Render](screenshots/live-miraialpha-desktop.png)<br><sub>Desktop viewport capture (`https://www.miraialpha.in/`)</sub> | ![Live Mobile Lighthouse](screenshots/lighthouse-live-mobile-5.png)<br><sub>Median live mobile (`live-baseline-mobile-5`: Score `0.58`, LCP `3.5 s`, TBT `1340 ms`)</sub> |
| ![Live Mobile Render](screenshots/live-miraialpha-mobile.png)<br><sub>Mobile viewport capture (`p.sub.rise` LCP node)</sub> | ![Live Desktop Lighthouse](screenshots/lighthouse-live-desktop-2.png)<br><sub>Median live desktop (`live-baseline-desktop-2`: Score `0.92`, LCP `1.2 s`, TBT `20 ms`)</sub> |
| ![Live Payload & Coverage Chart](screenshots/live-payload-coverage-chart.png)<br><sub>Network transfer breakdown & V8/CDP unused JS/CSS coverage</sub> | ![Live Diagnostics](screenshots/lighthouse-live-diagnostics.png)<br><sub>Insights & diagnostics from `live-baseline-mobile-5` (`8.4 s` main-thread work)</sub> |

![PageSpeed Insights Error State](screenshots/pagespeed-status.png)
<sub>`pagespeed.web.dev` returned `"Unable to resolve https://www.miraialpha.in/. Try checking the URL for validity."` during Stage 2 testing.</sub>

## Live Baseline Summary (`evidence/baseline.csv`, `evidence/baseline-stats.csv`)

Measured on `2026-12-14` (`n = 5` mobile + `n = 5` desktop runs, Lighthouse `13.8.0`, Chrome `142.0.7444.60`):

| Mode | Valid Runs | Score Median (min–max) | LCP Median (min–max) | TBT Median (min–max) | CLS Median (min–max) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mobile | 5 / 5 | `0.5800` (`0.53`–`0.67`) | `3526.37 ms` / `3.53 s` (`2763.10`–`3742.60 ms`) | `1338.44 ms` (`578.00`–`1926.02 ms`) | `0.0000` (`0.0000`–`0.0123`) |
| Desktop | 5 / 5 | `0.9200` (`0.75`–`0.95`) | `1191.19 ms` / `1.19 s` (`949.53`–`1250.32 ms`) | `76.50 ms` (`18.00`–`351.60 ms`) | `0.0054` (`0.0054`–`0.0055`) |

## Reproduce & Verify Integrity

```powershell
# Recompute summary CSV from raw Lighthouse JSON runs
python summarize.py

# Verify SHA-256 hashes (Windows PowerShell)
Get-ChildItem runs, screenshots, evidence, report -File | Where-Object { $_.Name -ne 'hashes.txt' } | Get-FileHash
```

## Appendix C Self-Audit

- [x] Every number in [report/performance-report.pdf](report/performance-report.pdf) comes from `runs/`, `evidence/`, Chrome CDP instrumentation, or `Mirai-Alpha-performance-replica` summaries.
- [x] Every replica result in the report is explicitly labeled as a synthetic replica result.
- [x] All live-site runs (10 / 10) are preserved unedited; replica Fix 1 failed run (`Tracing.start` timeout) is disclosed in Sections 5 & 7.
- [x] Live-site runs, screenshots, and reports remain strictly isolated in this private repository (`Mirai-alpha-performance-proof-`).
- [x] No company images, copy, or code exist in the public replica repository (`Mirai-Alpha-performance-replica`).
- [x] Commit history in the replica repository records each `Fix N` commit before its corresponding `Measure fix N` commit.
- [x] Limits (read-only live target, PageSpeed Insights resolution/quota failure, host CPU warning, and unrecorded manual screen capture) are disclosed honestly.
- [ ] Manual follow-ups for repository owner: record & upload the 60–90 s unlisted screen recording and paste its URL above, add an OS-clock desktop screenshot if `pagespeed.web.dev` resolves from your local browser, and invite the reviewer as collaborator in repo Settings.
