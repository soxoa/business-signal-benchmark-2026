# 2026 Business Signal Benchmark

Open aggregate data behind Soxoa's **2026 Business Signal Benchmark**, published July 20, 2026 and revised August 24, 2026.

[Browse the citation-ready data portal](https://soxoa.github.io/business-signal-benchmark-2026/) or read the [full Soxoa benchmark report](https://soxoa.com/research/2026-business-signal-benchmark).

The release summarizes two separate first-party snapshots operated by Soxoa LLC:

- [MentionedOn](https://mentioned-on.com/) — AI visibility for local businesses
- [Intakra](https://intakra.com/) — cited B2B buying signals

## Headline findings

| Source | Snapshot size | Selected finding |
| --- | ---: | --- |
| MentionedOn | 25,220 AI answers | The average leaderboard leader appeared in 24% of sampled answers. |
| Intakra | 1,253 public market signals | Hiring, funding, and product-launch activity represented 77.4% of observed signals. |

## Files

- [`data/mentioned-on-summary.csv`](data/mentioned-on-summary.csv)
- [`data/intakra-summary.csv`](data/intakra-summary.csv)
- [`datapackage.json`](datapackage.json) — machine-readable metadata
- [`METHODOLOGY.md`](METHODOLOGY.md) — scope, definitions, and limitations
- [`CITATION.cff`](CITATION.cff) — citation metadata

## Important scope note

These are **two independent aggregate datasets**. They were not joined at the business or company level. The release contains no raw customer records, personal data, or row-level results.

Intakra signals are observed public-market events and do not prove purchase intent or conversion. MentionedOn results describe the sampled prompts, markets, models, and collection window rather than all AI answers.

## Source reports

- [MentionedOn: State of AI Search](https://mentioned-on.com/state-of-ai-search)
- [MentionedOn: AI search opportunity rankings](https://mentioned-on.com/ai-search-opportunity-by-trade)
- [Intakra: State of Buying Signals](https://intakra.com/state-of-buying-signals)
- [Intakra: Buying-signal rankings](https://intakra.com/buying-signals-ranked)

## License

The aggregate data and documentation are available under [CC BY 4.0](LICENSE). Attribution should name **Soxoa LLC** and link to the benchmark report.
