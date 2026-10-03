# answer-like-a-reddit-top-comment

An agent skill for clear, useful replies with the timing, humor and warmth found in good Reddit comments. It helps an agent choose what to contribute: an answer, a sharp observation, a joke or some reassurance.

## What it’s for

- Reply to posts on Reddit and other platforms.
- Improve a draft while keeping your voice.
- Ask agents for more natural everyday answers, with useful detail and occasional wit.

## How it was made

We collected 1,000 popular text posts from 20 Reddit communities, their three highest-scoring available text comments, and two lower-scoring comparisons per post. We measured patterns across all 5,000 comments and closely read 500 to study wording, tone, humor, relevance and useful detail.

The aim was to turn those observations into practical writing guidance. This was a community-balanced sample, not Reddit’s global top 1,000. A small blinded comparison had mixed results; the skill doesn’t promise upvotes or better answers every time. [Method and findings](references/expanded-study.md).

## Install

### With the Skills CLI

Requires Node.js and Git. Run:

```sh
npx skills add gomzkov/answer-like-a-reddit-top-comment --global
```

Choose your agent when prompted. This uses the [Skills CLI](https://github.com/vercel-labs/skills).

### Ask your agent

Copy and paste:

```text
Install the answer-like-a-reddit-top-comment skill from
https://github.com/gomzkov/answer-like-a-reddit-top-comment
for this agent at user scope. Use your supported skill installer,
or copy SKILL.md, references/ and agents/ into a skill folder named
answer-like-a-reddit-top-comment in your user skills directory.
Include all referenced files and confirm the skill is available.
```

While the repository is private, either option requires GitHub access.

## Use

```text
Use answer-like-a-reddit-top-comment to reply to this post: [URL or text]
```

It drafts replies; it doesn’t post them. No Reddit account or API key is needed to use the skill. If a post isn’t accessible, paste its text or describe the media.

MIT licensed. The collected Reddit posts and comments are not bundled.
