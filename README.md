# One Day, One Image — 27 November 2026

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/mmblll/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/mmblll/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

Entry for the make.fun bounty **news-image-20261127**: sum up the world news
of 27 November 2026 in one image. Bounty page:
https://make.fun/bounty/news-image-20261127

The image is a single graphic-novel panel: a tanker ablaze in the Strait of
Hormuz after striking a naval mine — the day's biggest story, reported by the
IRGC amid a US blockade — topped by the date and indexed underneath with the
day's other three stories:

- **AMERICAS** — Thanksgiving storm: 724,000 without power, 400 flights cancelled
- **EUROPE** — Russian strikes on Ukraine: 5 killed, blackouts spread
- **ASIA** — Kim Jong Un orders nuclear arsenal expansion

## Run it

```sh
python3 main.py   # writes /output/entry.png
```

Requires Python 3.13 with Pillow. Runs fully offline and deterministically
(two runs produce byte-identical output): the only inputs are the committed
files below.

## How it works

- `assets/artwork.png` — text-free comic artwork (tanker, modest bow fire,
  spiked naval mine in the foreground, cliffs on both sides of the strait).
- `main.py` cover-crops the artwork, grades it (contrast ×1.08, colour
  ×1.03), then typesets every word with PIL using the bundled fonts: a cream
  date caption box (FRIDAY + a massive 27 NOVEMBER 2026), a crimson hero
  strip, a cream index strip, and a heavy panel frame.
- The lossless render is larger than the 1 MiB entry limit, so when needed
  the final image is palette-quantized (256 colours, Floyd–Steinberg
  dithering). The flat comic colours and halftones survive this without
  visible change — verified at 300 px wide, where the date, hero strip,
  index lines, fire and mine all stay crisp. Final size: ~446 KB.

## Files

- `main.py` — the whole render pipeline
- `assets/artwork.png` — source artwork
- `fonts/` — Noto Sans Display Black, Noto Sans Condensed Bold, Noto Sans
  Bold (SIL Open Font License 1.1, © The Noto Project Authors)
- `entry.png` — the verified program output
- `.makefun/owner.json` — entrant wallet claim

## License

MIT (see `LICENSE`). Bundled fonts remain under the SIL Open Font License.
