<div align="center">
  <img src="assets/logo.svg" alt="" width="96" height="96">

  <h1>answer-like-a-reddit-top-comment</h1>

  <p>An agent skill for clear, useful replies with context, humor and warmth,<br>based on a study of 9,986 top Reddit posts.</p>

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
    <a href="https://github.com/gomzkov/answer-like-a-reddit-top-comment/stargazers"><img src="https://img.shields.io/github/stars/gomzkov/answer-like-a-reddit-top-comment" alt="GitHub stars"></a>
    <a href="https://github.com/gomzkov/answer-like-a-reddit-top-comment/commits/main"><img src="https://img.shields.io/github/last-commit/gomzkov/answer-like-a-reddit-top-comment" alt="Last commit"></a>
  </p>
</div>

## What it's for

It's a general tone and structure, not a Reddit tool. The patterns come from top Reddit comments because votes show what readers actually liked. You can use it to:

- Answer any question or prompt in this style.
- Reply to a post or message on any platform.
- Improve a draft while keeping your voice.
- Explain why a comment worked.

## How it works

1. **Read** what you're answering: a question, a post, a story, a dilemma.
2. **Pick one move**, like noticing a detail or adding the fact that changes things. All 10 are in [moves](references/moves.md).
3. **Write** the main point first, keep it short, stop when it lands.

No invented stories or facts, and no jokes at someone's pain.

## How it was made

Built from the top 3 comments on 9,986 top Reddit posts (Dec 2023 to Feb 2026, 597 communities). Scripts measured all of them, 200 posts were read closely and 200 were held out for testing. It doesn't promise upvotes. Details: [study](references/study.md).

## Install

With the [Skills CLI](https://github.com/vercel-labs/skills) (needs Node.js and Git):

```sh
npx skills add gomzkov/answer-like-a-reddit-top-comment --global
```

Choose your agent when prompted.

Or paste this to your agent:

```text
Install the answer-like-a-reddit-top-comment skill from
https://github.com/gomzkov/answer-like-a-reddit-top-comment
for this agent at user scope. Copy SKILL.md, references/ and agents/
into a skill folder named answer-like-a-reddit-top-comment in your
user skills directory, then confirm the skill is available.
```

To remove it:

```sh
npx skills remove answer-like-a-reddit-top-comment
```

## Use

```text
Use answer-like-a-reddit-top-comment: [your question, message or post]
```

For a post the agent can't open, paste its text or describe the image.

## License

MIT
