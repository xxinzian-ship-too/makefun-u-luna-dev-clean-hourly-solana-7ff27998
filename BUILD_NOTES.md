# Build notes

- Clean Hourly Solana Paper Trading (`u-luna-dev-clean-hourly-solana-7ff27998`), $2, deadline 2026-12-24 08:00 Beijing.
- Variant: fast basket, tighter risk — equal-weight basket at 92% exposure, EMA3/10 trend exits, 6% stop, 5% trailing stop, +20% take-profit, 2h re-entry checks with a 3% hourly-volatility cap and short 2h cooldown.
- vendor/makefun_bars.py copied unchanged from kits22 kit sdk/.
- Local check: py_compile passed; synthetic 72-bar protocol smoke x2: 72 replies, 163 orders, deterministic=True, rc=0. grade-local not run (needs docker, unavailable here).
- Status: NOT submitted; awaiting owner confirmation. BUILD_NOTES.md is not part of the submission.
