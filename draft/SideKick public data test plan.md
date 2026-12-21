# SideKick public data test plan

Dec 21, 2026 · @Russell

SideKick’s ranker gets tested on four public datasets through one small adapter each, so the same code and the same NDCG@10 metric fill one comparison table. This page is planning only: no code until there is weekly usage to spare.

> **Update, Dec 21, 2026 (later the same day).** The plan of record is now [`docs/benchmark-plan.md`](https://github.com/xqzr2000/YouTube-SideKick/blob/main/docs/benchmark-plan.md) in the SideKick repo. Scope: **MIND-small first, then KuaiRec**, after the SQL report. KuaiRand-Pure and MicroLens-100K are parked. This page stays as a reference for the adapter design and the file details of all four datasets.

## Goal and scope

SideKick’s own evaluation is 19 fully labeled pools (560 labels) from one person, which is too few to show the ranker holds up beyond that person. Public data adds thousands of users without changing the pipeline.

- **Stays the same:** the pool → rows → gain shape in `rank/dataset.py`, the rankers (v0 score, logistic regression, LightGBM lambdarank) and the metrics in `rank/metrics.py` (NDCG@10, precision@10, bad share, bootstrap interval).
- **New:** one adapter per dataset that writes its files into SideKick’s table shape, plus one runner that scores every ranker on every dataset.
- **Out of scope:** the Chrome extension, scraping and the Stage A to C filters, since public data has no YouTube pages.

## Folder layout

`public_data_test/` sits at the top of the YouTube-SideKick repo and imports the `sidekick` package, so the rankers and metrics are reused, never copied.

```
public_data_test/
  README.md          download steps, license per dataset, what each adapter drops
  data/              raw downloads (git-ignored)
    kuairec/  kuairand_pure/  microlens_100k/  mind_small/
  adapters/
    common.py        shared schema, gain helpers, pool sampler, time split
    kuairec.py  kuairand.py  microlens.py  mind.py
  out/               adapter output in the common schema (git-ignored, Parquet)
    <dataset>/items.parquet  profiles.parquet  pools.parquet
  eval/
    features.py      e5 similarities and the other features SideKick can compute
    run.py           runs every ranker on out/<dataset>, writes results
  results/
    results.csv      the comparison table, one row per dataset and ranker
    <dataset>.md     short write-up per dataset
  tests/             a 10-user fixture per adapter so CI stays fast
```

Raw data never goes in git: KuaiRec and KuaiRand are CC BY-SA 4.0, MIND is under Microsoft Research’s research-only terms, and MicroLens asks users not to offer secondary downloads.

## Common table schema

Every adapter writes three tables that match SideKick’s `Pool` and `Row`: a pool is one ranking moment for one user, a row is one candidate in it, and its label becomes gain 2 (good), 1 (meh) or 0 (bad).

| Table | Column | Meaning |
| --- | --- | --- |
| items | item\_id, title | text that e5 embeds: title, caption or abstract (multilingual-e5-small reads Chinese and English) |
| items | channel, category | author or channel for same\_channel and diversity groups; category for topic match |
| items | duration\_s, published\_at, popularity | for duration\_log, age\_days\_log and views; nan where missing |
| profiles | user\_id, cutoff\_ts | history is everything before cutoff\_ts; pools come after it |
| profiles | interest\_lines | titles of the user’s strongest history items, standing in for SideKick’s Interests lines |
| pools | pool\_id, user\_id, ts | one ranking moment |
| pools | anchor\_item\_id | the “current video”: the user’s last positive item before the pool |
| pools | item\_id, label, gain | one candidate and its truth |
| pools | position | shown order if the dataset logged one (feeds upnext\_pos), else null |

`eval/features.py` then computes what public data allows: seed\_sim (e5 to the anchor), interest\_sim (e5 to the best interest line), same\_channel, views, duration\_log, age\_days\_log and upnext\_pos. Features that only exist on YouTube (Don’t-show similarity, sponsor share, which list surfaced it) stay nan, which LightGBM already handles.

## Adapter specs

Each adapter maps one dataset’s files onto the schema above; the hard part of each is turning its feedback signal into good, meh and bad.

### KuaiRec (Kuaishou short videos)

- **Size:** small matrix 1,411 users × 3,327 videos, 4,676,570 rows, 99.6% filled; big matrix 7,176 users × 10,728 videos, 12,530,806 rows. CC BY-SA 4.0.
- **Files used:** `small_matrix.csv` for pools, `big_matrix.csv` for history, `kuairec_caption_category.csv` for text (caption, manual\_cover\_text, topic\_tag), `item_daily_features.csv` for author\_id, video\_duration, upload\_dt and play counts.
- **Gain:** from watch\_ratio. First guess to check against its distribution: good at 2.0 or more, meh from 0.8 to 2.0, bad under 0.8.
- **Pools:** for each small-matrix user, sample pools of 30 videos from their small-matrix rows, so every candidate is labeled (SideKick’s pools average about 30).
- **Anchor and interests:** from the same user’s big-matrix rows before the cutoff. To check: that small-matrix users appear in the big matrix.
- **Missing:** shown order, so upnext\_pos stays nan.

### KuaiRand-Pure (Kuaishou feed logs)

- **Size:** 27,285 users, 7,551 videos, 1,436,609 rows, 194 MB. CC BY-SA 4.0.
- **Files used:** the standard and random log files (is\_click, is\_like, is\_follow, long\_view, is\_hate, play\_time\_ms, duration\_ms, is\_rand, tab, time\_ms), `video_features_basic.csv` (author\_id, video\_duration, upload\_dt, tag), `kuairand_video_captions.csv` (caption, show\_cover\_text).
- **Gain:** liked, followed or long view = good; clicked without those = meh; shown and not clicked, or hated = bad.
- **Pools:** one user’s exposures in one tab, split where a gap passes 30 minutes; keep pools of 5 or more with at least one good.
- **Position:** order of time\_ms inside the pool feeds upnext\_pos.
- **Missing:** little. To check: the captions file joins on final\_video\_id, not video\_id.

### MicroLens-100K (short videos with content)

- **Size:** 100,000 users, 19,738 videos, 719,405 interactions. No license named; cite the paper, no secondary downloads.
- **Files used:** interaction pairs with timestamps, titles (Chinese and English), cover images if wanted later. Raw videos are only links, so skip them.
- **Gain:** an interaction is a comment, so there are positives only: the held-out next video = good, 29 sampled videos the user never commented on = bad, no meh.
- **Pools:** the paper’s leave-one-out: last video is the test target, the one before it is the anchor, earlier ones build interests.
- **Missing:** negatives, watch time and shown order. Sampled negatives make NDCG look better than real ranking, so its scores are not comparable to the other three.

### MIND-small (Microsoft news impressions)

- **Size:** the small dev split is about 30 MB. Microsoft Research License Terms, research use only.
- **Files used:** `behaviors.tsv` (impression\_id, user\_id, time, history, impressions such as `N4-1 N156-0`), `news.tsv` (title, abstract, category, subcategory, entities).
- **Gain:** clicked = good, shown and not clicked = bad, no meh.
- **Pools:** each impression already is one, a real shown list with labels, the closest match to SideKick.
- **Anchor and interests:** last item in the click history; titles of the history are the interest lines.
- **Missing:** duration, popularity and channel (subcategory stands in for the diversity group). Impression order may not be display order, so position stays null.

## Evaluation protocol

All four datasets run the same rankers and metrics, split by user so no user’s rows land in both train and test, the way SideKick never splits one current video.

- **Rankers:** random, popularity, seed\_sim alone, interest\_sim alone, a v0-style score with SideKick’s weights, logistic regression, LightGBM lambdarank (gains 2/1/0, same small-data settings).
- **Splits:** 5 folds grouped by user; a time split as a second check where timestamps allow.
- **Metrics:** NDCG@10, precision@10, bad share@10, each with a 95% bootstrap interval over pools.
- **First-run cap:** at most 2,000 pools per dataset and e5 embeddings cached per item, to keep compute and usage small.

| Dataset | Pool | Labels per pool | Extra check |
| --- | --- | --- | --- |
| KuaiRec | 30 sampled videos, all labeled | 30 | vary the watch\_ratio cutoffs |
| KuaiRand-Pure | one session in one tab | varies, 5 or more | random-exposure pools alone (is\_rand = 1), free of the feed’s own bias |
| MicroLens-100K | next video + 29 sampled | 1 good, 29 bad | popularity-matched negatives |
| MIND-small | one impression | varies | none needed |

## Comparison results table

`results/results.csv` holds one row per dataset and ranker; SideKick’s own result is the reference row, and the rest fill in as each adapter lands.

| Dataset | Pools | Avg candidates | Ranker | NDCG@10 (95% CI) | Precision@10 | Bad share@10 |
| --- | --- | --- | --- | --- | --- | --- |
| SideKick (own labels) | 19 | 29.5 | v0 score | 0.916 | to fill from E4 | to fill from E4 |
| MIND-small | to run | to run | each of the 7 rankers | to run | to run | to run |
| KuaiRec | to run | 30 | each of the 7 rankers | to run | to run | to run |
| KuaiRand-Pure | to run | to run | each of the 7 rankers | to run | to run | to run |
| MicroLens-100K | to run | 30 | each of the 7 rankers | to run (sampled, not comparable) | to run | to run |

The question the table answers: SideKick’s learned rankers showed no clear improvement over the v0 score (on 20 pools, LightGBM +0.001 NDCG@10, 95% interval −0.015 to +0.018). Do they pull ahead with data from thousands of users?

## Suggested order

Start with MIND-small, the lightest, to prove the shared code end to end; each step below is about one coding session when usage allows.

1. **MIND-small:** about 30 MB, English text, pools already exist, labels need no cutoffs. Builds `common.py`, `eval/features.py` and `eval/run.py` along the way.
2. **KuaiRec:** the headline dataset. Fully observed, so every candidate is labeled, like SideKick’s fully labeled pools. Adds the watch\_ratio cutoff work.
3. **KuaiRand-Pure:** 194 MB. Adds real feed order and the random-exposure check.
4. **MicroLens-100K:** last, because it has positives only and needs sampled negatives. Titles only; covers and video stay out.

## How this maps to EA job postings

The closest EA posting found, Lead Data Scientist, Recommendations in Vancouver (posted November 27, 2026, now closed), asks to generalize recommendation algorithms across titles, which is exactly what one ranker across four datasets shows. It is a lead role with 6+ years required, so it serves as a skills reference.

| Posting asks for | This project shows |
| --- | --- |
| Generalize recommendation algorithms across titles | one ranker, four datasets, one adapter each |
| Build and test recommendation algorithms | v0 score vs LightGBM lambdarank, NDCG@10 with bootstrap intervals |
| Own experimental design | user-grouped folds, random-exposure check, sampled-negative caveat |
| Analyze complex, multi-dimensional datasets | four schemas and four feedback signals mapped to one |
| Python and SQL | Python adapters; one DuckDB SQL query that builds the results table |

Not covered here: PyTorch or TensorFlow, Hive or Hadoop, and AWS or GCP. A later step could run the KuaiRand logs from a cloud bucket.

## Sources

- [KuaiRec](https://github.com/chongminggao/KuaiRec)
- [KuaiRand](https://kuairand.com) and its [paper](https://ar5iv.labs.arxiv.org/html/2208.08696)
- [MicroLens paper](https://arxiv.org/pdf/2309.15379) and [repo](https://github.com/westlake-repl/microlens)
- [MIND on Azure Open Datasets](https://learn.microsoft.com/en-us/azure/open-datasets/dataset-microsoft-news)
- [EA Lead Data Scientist, Recommendations](https://jobs.anitab.org/companies/electronic-arts-2-5e26a5f6-7f3f-41bf-b253-483f4ad99ab3/jobs/100876249-lead-data-scientist-recommendations-enterprise-intelligence)
- YouTube-SideKick repo: `rank/dataset.py`, `rank/metrics.py`, `rank/learn.py`, README
