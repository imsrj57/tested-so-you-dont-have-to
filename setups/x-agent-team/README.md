# 5-agent X content team in Claude Code

The setup that runs [@_i_m_srj](https://x.com/_i_m_srj). Five Claude Code subagents plus one skill. Each agent is a single markdown file. Nothing posts without a human approving the exact text.

Full walkthrough with what went wrong on day 1: [blog guide](https://aiwithaakansha.blogspot.com/2026/11/build-5-agent-x-content-team-in-claude.html)

![cover](cover.png)

## The team

| Agent | Job | Model |
|---|---|---|
| `x-scout` | finds AI news, tools worth testing, prices and fresh posts to reply to. Every fact needs a source URL | sonnet |
| `x-judge` | scores test answers **blind**: app names hidden, answers labelled A–D | default |
| `x-writer` | writes the post, the first reply (link), the blog post and the repo row | default |
| `x-critic` | last check: would a stranger follow? does it sound like AI? are the facts right? | default |
| `x-replies` | drafts replies under big accounts. You post them yourself, one at a time | sonnet |

The main session runs the parts that need the browser (testing apps, posting) and the `x-post` skill ties it together.

```
scout ──► you pick ──► main session runs the test / makes the video
                              │
                 judge (blind) ◄┘
                    │
        writer ─────┼───── replies
                    │
                 critic ──► you approve ──► main session posts
```

## Setup (5 minutes)

1. Copy `.claude/agents/` and `.claude/skills/x-post/` into your project's `.claude/` folder.
2. Install the humanizer skill (the critic uses it) or delete that line from `x-critic.md`.
3. Edit the promise and voice in `SKILL.md` to match your account.
4. In Claude Code, run `/x-post` or say "draft today's posts".
5. Posting uses Claude in Chrome. Without it, copy the approved text and post it yourself.

## Videos without screenshots

`video-template/` is the 15-second animated explainer from the pinned post, made with [HyperFrames](https://hyperframes.heygen.com) (HTML + GSAP rendered to MP4). Edit the text in `index.html`, then:

```bash
npx --yes hyperframes@0.9.33 render -o out.mp4
```

The token numbers in it are a demo, not a real reading.

## Rules that matter

- **Approval:** only text the owner approved in chat gets posted. A draft file is not approval.
- **No automation of likes, follows, bulk replies or DMs.** X bans it.
- **Typing gotcha:** X has single-key shortcuts. Click into the text box before typing or you'll fire likes and reposts.
- **No fake results.** Animated explainers are fine; made-up stats are not.

MIT licence. Use it, change it, tell me what broke.
