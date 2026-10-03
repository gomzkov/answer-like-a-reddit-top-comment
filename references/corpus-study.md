# What the initial corpus supports

## Source and audit

Collected October 3, 2026 from Reddit's accessible yearly Top listing, reached through `/r/all/top/?t=year` and redirected to `https://www.reddit.com/top/?t=year`. The 100 selected posts were in the preceding-year window and had listing scores from 123,051 to 409,571. Threads were retrieved through the public Redlib instance safereddit.com with `sort=top`.

The analysis uses the three highest-scoring available top-level text comments in each retrieved thread. It excludes pinned announcements, AutoModerator, removed/deleted text, media-only reactions and hidden scores. A close-reading audit found that the first parser had mistaken some removed-comment notices and GIF reactions for usable text. It replaced 31 entries across 27 posts with the next eligible text comments from the same cached threads. The post selection did not change. The corrected corpus contains 300 text comments, all read before this skill was written.

These are top available text comments, not necessarily the original highest three comments of every kind. A higher-scoring unavailable or media-only comment is not evidence about textual style. Scores are retrieval snapshots, not fixed measures of likes.

The research workbook, per-comment annotations, computed counts and cached source records are retained outside this repository. They are not required to use the skill. This repository contains the instructions, original demonstrations and study summaries, not the collected Reddit corpus.

## Descriptive results

Whitespace-separated word counts include quotations, links and visible edits. They measure the captured version, not necessarily the version that originally attracted votes.

| Measure | Result |
| --- | ---: |
| Posts | 100 |
| Comments | 300 |
| Median comment length | 14 words |
| Comments of 25 words or fewer | 224 (74.7%) |
| Comments over 100 words | 13 (4.3%) |

One dominant move was assigned manually to each comment. Real comments can use several moves, so these are interpretive classifications, not objective boundaries or estimated effects.

| Dominant move | Count |
| --- | ---: |
| Comic reinterpretation | 50 |
| Emotion | 45 |
| Context or explanation | 33 |
| Analogy or cultural reference | 33 |
| Evaluation | 23 |
| Specific detail | 22 |
| Reframing | 21 |
| Question | 21 |
| Personal account | 19 |
| Correction or scrutiny | 13 |
| Wordplay | 12 |
| Practical suggestion | 8 |

The sample is dominated by r/pics (40 posts) and r/MadeMeSmile (30). Others: r/BeAmazed 8, r/Damnthatsinteresting 7, r/funny 6, r/mildlyinteresting 5, r/Weird 2, r/NatureIsFuckingLit 1, r/rareinsults 1. Several posts cover the same news event or near-duplicate scene. This is not 100 independent topic experiments or a representative sample of all Reddit conversations.

## Evidence to instruction

The examples below support a repertoire of moves. They do not prove the listed mechanism caused the score.

| Source | Observed contrast or move | Transferable instruction |
| --- | --- | --- |
| [Pinecone, post 16](https://www.reddit.com/comments/1qsttw1/) | The selected highest text comment offers a practical use; the other two share concrete experiences. | A useful extension and a relevant story can both fit; brevity alone cannot explain their rankings. |
| [Cat visiting cashier, post 13](https://www.reddit.com/comments/1tfu960/) | The comments recast a visitor as an owner or family member. | Choose a social frame already suggested by the action. |
| [Crocheted arm, post 9](https://www.reddit.com/comments/1wmc84j/) | Wordplay, first-person clarification and attention to craft coexist. | A single post permits different kinds of value; do not force one house style. |
| [Air-purifier demonstration, post 76](https://www.reddit.com/comments/1rivrej/) | A control-condition question, a literalized joke and a real-use account form the three responses. | Check whether readers need scrutiny, humor or practical context. |
| [Funeral shoes, post 55](https://www.reddit.com/comments/1qfc7kn/) | A deterioration explanation ranks beside two shoe-related puns. | Useful context and a lexical joke both depend on the actual subject; grief elsewhere may require a different response. |
| [Toilet-paper tower, post 93](https://www.reddit.com/comments/1qvevem/) | One reply shifts the complaint to engineering; another predicts a practical mishap. | Find a particular alternative angle instead of a generic joke. |
| [Receipt coincidence, post 69](https://www.reddit.com/comments/1uwxgrt/) | Personal clarification, a question about attempts and preservation advice. | Detect the question or consequence created by the post. |
| [Snake with penny, post 99](https://www.reddit.com/comments/1p0qewl/) | Wealth framing, miniature-dragon analogy and copper wordplay. | Several mechanisms can emerge from one concrete detail. |
| [Bumblebee door, post 53](https://www.reddit.com/comments/1rts6jc/) | Imagined complaint, reflection on watching the video and a next-lesson escalation. | Build humor from behavior and sequence. |
| [Marriage funeral, post 42](https://www.reddit.com/comments/1urt2b6/) | Cultural reference, friendship reframe and mixed sympathy/relief. | Match the poster's own framing; a painful topic does not imply one universal tone. |
| [Cleanup, post 84](https://www.reddit.com/comments/1pbewwm/) | Clarification of circumstances, attention to missing running water, and personally grounded gratitude. | Specificity can carry information, admiration or vulnerability. |
| [Private email, post 97](https://www.reddit.com/comments/1robxc7/) | A linked correction explains the author's regret about sharing. | A wholesome surface is not a reason to ignore relevant context or privacy. |

## Language and spelling observations

The comments include fragments, contractions, imperfect grammar, emphatic capitals, profanity, emojis, direct speech, long quotations and plain factual sentences. There is no single successful dialect in this sample.

Some imperfections are visible: missing apostrophes, misspellings, tense disagreement and typing errors. None was experimentally compared with a corrected version. They support allowing natural language; they do not support deliberately degrading spelling. Puns are a different phenomenon: their altered wording creates meaning.

Compressed reactions often depend on context already supplied by the post. Explanations and stories need more explicit connections. Long comments in the sample frequently provide context, sources, quotations or a sequence of events. Their presence rules out a universal one-sentence instruction.

Pronunciation was not recorded. Claims about accent, spoken delivery or intonation are unsupported. Written pacing can be discussed through sentence length, punctuation and line breaks.

## What popularity cannot tell us here

- There are no lower-ranked controls, exposure measurements, voter interviews or randomized wording comparisons.
- Earlier posting, author/OP status, placement, moderation, cross-posting and edits may change scores. The analysis does not estimate their effects.
- Selecting successful posts and comments creates survivorship bias. A common device among winners may also be common among unsuccessful comments.
- Political outrage and recurring news dominate part of the sample. Agreement with a community may explain appeal without making a statement true, fair or useful elsewhere.
- Media was deliberately excluded. Some comments depend on signs, expressions or action not recoverable from the title and body. Their textual mechanism is observable; the visual premise is not independently verified here.
- Facts and anecdotes inside comments were not independently fact-checked as part of the writing study.
- Manual categories are interpretive and not independently replicated. Exact-looking counts should not imply more certainty than the coding supports.

The justified outcome is a context-sensitive writing guide with traceable examples. It is not a causal ranking model. Stronger evidence would require comparisons with less successful comments and testing on new contexts.
