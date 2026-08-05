# Boxing Match Analytics — A Matchmaker's View

A Power BI report analyzing 300,000+ professional boxing matches, built from a matchmaker/scout's perspective: what does the data actually tell you about how fights end, and who wins?

## The Data

Source: [Kaggle — Boxing Matches](https://www.kaggle.com/datasets/mexwell/boxing-matches) (387,427 raw match rows).

**Key limitation:** this is match-level snapshot data — no fighter names, no dates. That rules out career trajectories or time trends, but it's well suited to the two structural questions this report asks.

**Data quality fix — A/B de-bias:** the raw data encoded each match with a `win_A`/`win_B` column pair. In the raw export, `win_A` was true in 83% of rows vs. only ~11% for `win_B` — not a real skew, a labeling artifact from how the source was scraped. Fixed by reshaping each match into two fighter-instance rows (one per side), each carrying its own `won` flag tied to that fighter rather than a fixed slot. Without this fix, every downstream win-rate number in this report would be wrong.

## Page 1 — Weight Class

![Weight Class page](screenshots/weight-class.jpg)

**Insight:** Heavyweight bouts end in KO/TKO ~59% of the time — roughly 1.4x the rate of Flyweight and below (~42%). Win rate, meanwhile, sits flat at ~46–49% across every weight class.

**So what:** Weight class predicts *how* a fight ends, not *who* wins. There's no structural advantage baked into any weight class — the finish-rate gradient is about power and durability at higher weights, not competitive imbalance.

**Recommendation:** For matchmakers building a card, weight class is a strong lever for entertainment value (finish likelihood) but shouldn't be treated as a signal for a lopsided matchup — that call needs fighter-specific data this dataset doesn't have.

## Page 2 — Stance

![Stance page](screenshots/stance.jpg)

**Insight:** Win rate is nearly identical across stances (southpaw 47.9% vs. orthodox 47.6%). KO/TKO rate shows a modest gap (orthodox 46.4% vs. southpaw 45.2%) — real, but not dramatic.

**Data quality note:** cross-stance matchups (orthodox vs. southpaw) don't appear anywhere in the dataset — zero rows. Given how common these matchups are in real boxing, this reads as a scraping/labeling gap in the source data, not a genuine absence of such fights.

**So what:** Stance is close to a non-factor for outcome in this dataset. Any "southpaw advantage" folklore isn't supported here — though the missing cross-stance rows mean the matchup-specific question (how does orthodox actually fare *against* southpaw) can't be answered from this data at all.

**Recommendation:** Don't weight stance heavily in matchmaking decisions based on this data alone. If cross-stance dynamics matter for a real decision, that needs a data source that actually captures those matchups.

## Methodology Notes

- Cleaned and reshaped in Python/pandas prior to import (age outlier removal, weight-class bucketing, A/B de-bias reshape). Power BI's Text/CSV connector was used for the load.
- Data model is a single flat fact table — no star schema. With only one real entity (fighter-instance-per-match) and no separate dimension-style attributes, a snowflake/star model would have added complexity without benefit.
- Two additional pages (Age, Reach Differential) were scoped but dropped after a locale-parsing bug (comma-decimal vs. period-decimal) made those fields unrecoverable within a reasonable time budget — documented here rather than silently omitted.
- All findings are correlational, from observational match data, not a controlled study — read accordingly.

## Tools

Power BI Desktop (data modeling, DAX, visuals) · Python/pandas (data cleaning, upstream of this repo)
