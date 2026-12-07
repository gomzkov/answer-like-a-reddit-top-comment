# Study (December 2026)

## Data

- **Posts:** the top-scoring Reddit posts of each month from December 2023 to February 2026, from the Arctic Shift archive (Hugging Face Parquet). NSFW posts were excluded.
- **Selection:** 5,000 top text posts plus 5,000 top posts of any type, spread evenly over the 27 months. Final set: 9,986 posts from 597 communities. Minimum score was 7,634 for text posts and 42,630 for the any-type set.
- **Comments:** the 3 highest-scoring top-level comments of each post, taken from the Arctic Shift monthly comment dumps. Scores are final (collected about 36 hours after posting). AutoModerator, moderator, deleted and removed comments were skipped. 9,985 posts have all 3.
- **Split:** 200 posts held out for testing; 9,785 used for the numbers below.
- **Reading:** 200 training posts read closely, stratified by type (70 photo or video, 60 other text, 45 personal dilemma, 25 question).

The dataset lives outside this repo at `~/Projects/outputs/reddit-top10k-20261205/data/` (`dataset.jsonl`, `dataset.csv`, `stats.json`, `test_ids.txt`). Scripts are in `scripts/` there. The 2026 dataset replaces the October 2025 one (1,000 posts from 20 hand-picked communities).

## Numbers

Percent of comments, or medians for words and minutes.

| Measure | #1 | #2 | #3 |
| --- | --- | --- | --- |
| Words (median) | 17 | 19 | 20 |
| Contains "?" | 14.5% | 16.0% | 16.9% |
| Swearing | 8.8% | 10.2% | 10.4% |
| Emoji | 3.6% | 3.4% | 4.1% |
| ALL CAPS word | 4.3% | 4.8% | 5.0% |
| Reuses a title word | 38.6% | 39.8% | 39.5% |
| Minutes after the post (median) | 14.8 | 18.8 | 20.8 |

The #1 comment's median score is 3.5 times the #3's. #1 word-count percentiles: 10th 6, 25th 10, 50th 17, 75th 35, 90th 66.

#1 comments by post type:

| Type | Posts | Words | "you" | Reuses title word | Ends with "." |
| --- | --- | --- | --- | --- | --- |
| Photo or video | 4,910 | 13 | 18% | 28% | 45% |
| Other text | 2,820 | 22 | 38% | 46% | 57% |
| Personal dilemma | 1,838 | 30 | 70% | 53% | 65% |
| Question | 217 | 28 | 32% | 65% | 71% |

Personal dilemma = communities where people describe a conflict and ask others to weigh in.

## Blind test

10 held-out posts (4 photo or video, 3 text, 3 personal dilemma). Replies were written from the skill before looking at the real comments, then compared.

- **Close to a real top-3 comment: 3.** Taking a side plus the deciding fact matched the #1 on the house-with-his-mom post; the college-fund reply nearly matched the #2.
- **Reasonable but a different angle: 4.**
- **Missed: 3.** Two lessons were added to the skill: a practical way out or a line to say often beats a plain opinion (move 10), and photo or video replies need to see the media, since winners point at something visible.

## Limits

- **Winners only.** The set has top comments, not the comments that flopped, so it shows what winners look like, not proof of why they won. #1 vs #3 is the closest comparison.
- **Timing and visibility matter.** Early comments get seen first; that is part of why they win.
- **US politics is heavy** in this period (elections, tariffs, ICE, Epstein files). Topics date quickly; the moves don't.
- **Questions are thin** (217 posts). Title-only questions such as AskReddit were under-picked because the text set needed a body.
- **Top comments are not facts.** Many contain confident claims that were never checked.
