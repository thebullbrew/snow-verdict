# The Snow Verdict

![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/snow-verdict/
**Repo:** https://github.com/thebullbrew/snow-verdict

## What it does
A snow-removal judge for homeowners and landlords. It prices four roads in present value over your hold — season plow contract, per-visit plow, buying a snowblower, and shoveling it yourself — with your time counted as money, plow prices rising yearly, and the blower credited for the life it has left at the end.

Verdicts: HIRE THE PLOW / PAY PER STORM / BUY THE BLOWER / SHOVEL IT / CLOSE CALL, plus a PROTECT YOUR BACK override — if shoveling is a health risk, the judge will not crown it however cheap it looks. Includes break-even storms (per-visit vs contract), break-even time-value (shovel vs contract), blower payback, a storms-per-year sensitivity table, 4 presets, saveable cases, and a copy summary.

## The method
Every road is discounted year by year. The blower road charges the machine up front, then upkeep, fuel, and your shorter time outside. Shoveling charges no cash for labour — it charges your hours, plus gear, salt, and missed-clear risk. A spreadsheet that prices your mornings at $0 will always tell you to shovel. This one won't.

## How to run
Open `docs/index.html` in any browser, or use the live link above. Works offline as a PWA. No backend, no accounts — saved cases live only in your browser.

Dark aesthetic variation 14 (Forest Tithe).
