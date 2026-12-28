# Turn GitHub Releases into Blog Posts: agent skill (free version)

An agent skill for Claude Code, Cursor and Codex. Given a GitHub repository and a published release, it guides the
agent to produce grounded content from what the release actually contains: a technical blog post, an architecture
write-up and an architecture diagram spec.

It drives the open-source engine
[teddynted/ai-github-repository-blog-generator](https://github.com/teddynted/ai-github-repository-blog-generator)
(MIT), which reads the release through the GitHub API and writes Markdown.

## What's here

| File | What |
|---|---|
| `skills/ai-github-repository-blog-generator/SKILL.md` | When to use the skill, how the engine works, and what correct output looks like |
| `skills/ai-github-repository-blog-generator/references/release-context.md` | The structured input every generator reads |
| `skills/ai-github-repository-blog-generator/references/content-suite.md` | The artifacts and what each contains |
| `skills/ai-github-repository-blog-generator/references/seo-template.md` | The checklist to review a post against |
| `skills/ai-github-repository-blog-generator/references/aws-costs.md` | AWS unit prices and cost per run for the deployed variant |

## Install

Claude Code, as a plugin:

```bash
claude plugin marketplace add teddykekana-products/github-releases-to-blog-posts-skill-free
claude plugin install github-releases-to-blog-posts@teddykekana-products
```

Or copy `skills/ai-github-repository-blog-generator/` into `~/.claude/skills/` (or your project's `.claude/skills/`).
Cursor and Codex: copy that folder into the agent's skills directory. Then clone the engine outside the skill's folder and follow `SKILL.md`.

## Data and services

The skill itself stores nothing and has no server. When you run the engine it follows:

| Service | What is sent | When |
|---|---|---|
| GitHub API (`api.github.com`) | Requests for the repository you name: README, docs, commits, changed files and the release | Every run, with your `GITHUB_TOKEN` |
| Claude, through the provider you choose: Claude Code (`claude -p`), the Anthropic API, or Amazon Bedrock in your AWS account | The Release Context (repository content, commit messages, commit author names and the release author's GitHub username) and the prompts | Every run that generates content; `--repo-level` and building the context make no model call |

Personal data: the Release Context includes commit author names and the release author's GitHub username, as
GitHub shows them. No email addresses are collected. Output files (the context JSON and the Markdown) are written
only to your own machine, in the folder you choose.

See [PRIVACY.md](PRIVACY.md) for the full privacy policy.

## Full version

The full version adds the `generate_blog.py` wrapper (provider choice, dry runs, reusing a blog, repository-level
mode and the deployed stack) and a worked example. It is available to sponsors of teddykekana-products on GitHub.

## Licence

MIT. See `LICENSE`.
