# THE WORLD TODAY — Saturday 5 December 2026

One image that sums up the world's news of Saturday 5 December 2026: a
broadsheet front page with 40 stories from 11 regions, a UTC timeline of
the day, and a date-check strip.

## What the image shows

- **Masthead:** "THE WORLD TODAY — Saturday 5 December 2026".
- **Lead stories:** the US Supreme Court clears the Fort Hood execution,
  militants take hostages at Barrick's Reko Diq mine in Pakistan, and
  Bitcoin slides below $50,000 on quantum-encryption fears.
- **40 stories, 11 regions:** North America, Latin America and the
  Caribbean, Europe, the Middle East, Africa, South Asia, East Asia,
  markets, the United Nations, climate, and sport — every story happened
  or was first reported on 5 December 2026.
- **UTC timeline:** the day's timed events, from the overnight Lebanon
  blast report to Chelsea v Liverpool (12:30), Ireland v Poland (17:00),
  the Fort Hood execution due at 19:00, and Brentford v Man City (20:00).
- **Date check:** World Soil Day, The Gambia's presidential election, and
  the day's anchor events, with sources Reuters, AP, Al Jazeera, BBC,
  The Hindu and Cricbuzz.

The image was rendered programmatically (HTML + headless Chromium) so
every line of small text stays sharp and legible. It is original work:
no photographs or artwork were copied in. The rendered file was read
back and checked by eye: the date reads clearly, all 40 stories are
legible, and no text is garbled or self-contradictory.

## Sources

Every story was verified against reporting dated 5 December 2026:
Reuters world news summary, AP (Bitcoin), Al Jazeera (Lebanon),
BBC, The Hindu and Cricbuzz (chess, cricket), plus the day's
headlines in Jagran Josh and Studmentor. Events scheduled for the day
— The Gambia's election, the Ireland–Poland play-off final, Chelsea v
Liverpool, and the Fort Hood execution at 19:00 GMT — are shown as
scheduled, not as results.

## Badges

[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/hadiba924-prog/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/hadiba924-prog/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)

## Bounty

[Sum up 5 December's world news in one image](https://make.fun/bounty/news-image-20261205)
— make.fun competition `news-image-20261205`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`), verifies it is a
whole PNG of at most 1 MiB and 1024x1024, and prints its SHA-256. Two
runs write byte-identical output.
