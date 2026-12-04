# The World — Friday 4 December 2026

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/alprasta/makefun-news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/alprasta/makefun-news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

A program that draws one image summing up the world's news of Friday
4 December 2026, as a dark "red day" front page. Entry for the make.fun
competition `news-image-20261204`.

Built for [make.fun's news-image bounty](https://make.fun/bounty/news-image-20261204) — $100 in USDC.

## The image

- **Lead: BITCOIN CRASHES BELOW $51,000.** Bitcoin falls to $50,819
  (-14% in 24 hours) and ether to $1,478, after the NSA urges an urgent
  move to quantum-proof cryptography and four wallets silent since 2010
  move 200 BTC. $1.8 billion in leveraged positions is liquidated,
  90% of them longs. The chart shows BTC/USD plunging from $60,000
  to $50,819 across the day.
- **1. THE TRIGGER — NSA WARNS OF QUANTUM THREAT.** The US spy agency
  urges a rush to quantum-proof crypto after AI firms privately flag
  flaws in today's encryption.
- **2. THE SPARK — SATOSHI-ERA WALLETS WAKE.** Four wallets untouched
  since 2010 move 200 BTC into addresses that hide their public keys.
- **3. THE FEAR — FED HIKE AND JOBS IN FOCUS.** Traders brace for a
  possible 50-point Fed hike; the US jobs report lands today.
- **Also today:** India passes women's reservation bills; the strongest
  El Nino on record is set to peak; a 5.5 quake hits Turkey; Gukesh
  draws game 7 in Geneva; the UAE quits the Sudan Quad; the UN seeks
  $2.8bn to fight hunger.

Sources: CoinDesk, Reuters, AP, BBC.

## How to run

```sh
node main.ts
```

Writes `/output/entry.png` — a 1024×1024 PNG, about 18 KB. Pure Node 22,
no dependencies, no network. The program is deterministic: every run
writes identical bytes.

## How it works

`main.ts` is a self-contained vector renderer written from scratch: a
5×7 bitmap font, a small rasterizer (rectangles, lines, discs, alpha
blending), and a hand-written PNG encoder (zlib + CRC32, both from Node's
standard library). It draws the front page — masthead, dateline, kicker,
headline, deck, plunging BTC chart, stats row, three cause columns and
the also-today strip — directly into a pixel buffer and encodes it as PNG.

## License

MIT. See `LICENSE`.
