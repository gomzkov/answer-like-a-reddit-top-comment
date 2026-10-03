# Expanded Reddit reply study

Collected October 3, 2026. This is a descriptive writing study, not a causal study or a prediction of votes.

## Sample and source

1,000 posts, 3,000 top available text comments and 2,000 lower-score comparison comments. Fifty eligible posts from each of 20 communities, grouped into questions, practical advice, humor, stories and support. The source was yearly Top listings served by https://safereddit.com. These are popular within the selected communities, not Reddit’s global top 1,000 and not a random sample of subreddits. The observed post scores range from 277 to 57,685. Thirty-nine of the 3,000 selected top comments have scores below 10; no minimum comment score was imposed. Selected top-comment scores range from 3 to 47,955.

Post publication dates run from October 3, 2025 through October 3, 2026. Reposted stories can describe older events. Eligible posts are text posts with score at least 100, at least 10 reported comments, an available body no longer than 20,000 characters and five eligible top-level comments. Scores are net scores captured at retrieval, not likes. The post body is included; images, video and external pages are not. Complete context is not independently verified.

The three winners have the highest numeric scores among eligible top-level comments loaded from the Top-sorted thread. Deleted/removed text, recognizable redaction placeholders, pinned/moderator/AutoModerator comments, hidden scores and media-only reactions are excluded. We cannot certify that the loaded set includes every comment on Reddit. Two strictly lower-scoring comments were selected for their nearest posting time to a winner. These are nonrandom comparisons from the same loaded set, not representative failures. 1,976 of 2,000 are within one hour of a winner; their median loaded rank is 9. Timing proximity does not establish equal exposure. Six stored threads were reparsed after redaction placeholders were detected.

## Analysis scope

Mechanical text features were extracted for all 5,000 comments. Comparative statistics use 800 training posts only. Close reading covered 100 training posts and all 500 associated comments, selected as five score-spaced posts per community. This was one analyst’s qualitative reading, without independent coding or a claim that every comment received semantic annotation.

200 posts were held out, with exact/near-title duplicates grouped and all qualitatively reviewed posts excluded. Five multi-post duplicate clusters were detected. This simple method cannot catch every repost or shared event. Twenty held-out posts, one per community, are used for a small blinded generation comparison; the remaining 180 are reserved. No held-out comments are used as generation examples. The writing rules were frozen before generation.

## Descriptive findings

| Training group | Top median words | Comparison median words |
| --- | ---: | ---: |
| humor | 20.0 | 12.0 |
| practical | 27.5 | 20.0 |
| questions | 36.0 | 31.0 |
| stories | 29.0 | 21.0 |
| support | 28.0 | 17.0 |

Across training comments the medians are 28 versus 19 words. 1,130 of 2,400 winners (47.1%) have at most 25 words. Within-hour training pairs have a median winner-minus-comparison difference of 7 words. This argues against a universal one-liner rule, not for padding replies.

Profanity-token prevalence is 4.79% versus 4.88%; slang-token prevalence is 3.29% versus 3.12%. Emoji detection is 5.25% versus 6.88%. These crude token checks do not measure humor, naturalness or intent. They do not justify adding slang, profanity or emojis to improve ranking. No significance tests or causal estimates were made.

## Writing lessons and counterexamples

- Match the requested contribution. Questions need their actual uncertainty resolved; joke threads often reward continuation; celebrations may only need recognition. A pet-story invitation can support a long anecdote, while a color observation can support a short reaction.
- Read the full body and updates. Titles often omit decisive constraints. Update threads sometimes contain the famous line commenters echo; these are not independent demonstrations of originality. Advice may already have been acted on.
- Specificity provides a useful drafting direction, not a vote guarantee. Specific recognition can make someone feel seen, but generic congratulations also lead some threads.
- Explanations work through a mechanism, distinction or feasible next step. Advice that ignores a stated obstacle can rank highly yet remain unhelpful.
- Humor often makes one concrete connection: a literal reinterpretation, continuation, callback or fictional line. Its length and edge depend on the conversation.
- Personal stories and relevant speaker roles can dominate. Thirteen of the 3,000 top comments are from the original poster; other highly ranked comments are from the person being thanked or a purported expert. Do not imitate their authority, identity or access by inventing experience.
- High-scoring replies sometimes shame, speculate or make unsupported medical/legal claims. Transfer a useful writing move while rejecting the unsupported content or cruelty.
- Nearly identical requests for a missing joke can have sharply different scores. Lower-score replies sometimes add better nuance. Exposure, timing, moderation, community agreement and author relationships remain confounders.
- Spelling mistakes, capitals, profanity and emojis occur, but occurrence is not evidence that inserting them helps. Written rhythm can be studied; pronunciation and accent cannot be inferred from this text corpus.
- Warmth should attach to supplied effort, a burden or an act. Avoid promising future success, speaking for everyone or turning reassurance into a diagnosis.

## Evaluation

The frozen revised skill was compared with no skill on the same 20 held-out prompts, one per community. Separate fresh generation agents received post title/body and community, with no actual comments or scores. The skill arm read SKILL.md and the response playbook. A separate judge saw randomized A/B labels, without the arm mapping. There was one generation per arm per post and one AI judge.

The skill won 8, the baseline won 7, and 5 tied. This is mixed evidence and does not establish overall superiority. Mean scores on a 1–5 scale:

| Criterion | Without skill | With skill |
| --- | ---: | ---: |
| Fit | 4.95 | 4.90 |
| Contribution | 4.15 | 4.30 |
| Naturalness | 4.90 | 4.95 |
| Tone | 4.95 | 4.95 |
| Grounding | 4.45 | 4.80 |

The grounding advantage is descriptive within this judge’s ratings. Failures remain: one skill reply invented a week-long duration, another implied a prior study attempt, and one partly sidestepped a question. Some baseline replies also invented a routine or identity. Thus the explicit grounding rules help guide drafting but do not guarantee compliance. These results describe the revision frozen before evaluation. A subsequent update added explicit checks for unsupported durations, implied personal history and answering the actual question, and refreshed the playbook from the training findings. That follow-up has not received a new blinded comparison; the scores above must not be presented as its measured performance. This is a small AI judgment exercise with possible model-family and judge biases, not human validation, a statistical improvement claim or an engagement test. The remaining 180 held-out posts were not used for generation evaluation.

## Reproduction and limits

The underlying dataset, comment JSONL, statistics, cache-backed collector, comparison pairs, close-reading notes, split labels and evaluation artifacts are retained separately and are not included in this repository. This repository contains the distilled skill, original demonstrations and study summaries. The summaries describe the method but do not make the full study independently reproducible from this repository alone. The original 100-post pilot is documented separately and is not combined with the expanded descriptive statistics.

Selection favors accessible text posts with enough readable replies. Community balance deliberately differs from Reddit traffic balance. Deleted content, vote fuzzing, changed scores, edits, linked context and search/listing limits affect coverage. Do not describe this as all Reddit, a random sample, a causal ranking model or guaranteed social-media improvement.
