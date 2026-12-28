# SEO Template

Use this structure for every long-form Markdown article the skill produces:
the blog post, docs, release notes and architecture summary. The artifacts
themselves are described in `content-suite.md`.

## Structure

The engine (prompt `blog@18`, engine commit `de9b637`) validates blog posts with
`go run ./cmd/content validate`. It requires `title:`, `description:` and `tags:`
front matter and **rejects generic template headings**: "Why This Matters",
"Existing Architecture", "Current Architecture", "The Problem", "The Engineering
Constraint", "The Solution", "Key Implementation Details", "Benefits",
"Tradeoffs", "Conclusion" and "Final Thoughts" (any letter case). Use specific
headings that name the engineering idea of *this* repo instead.

```markdown
---
title: "<Primary keyword> - <specific outcome>"
description: "<150-160 character meta description>"
tags: [<primary>, <secondary>, ...]
---

# <H1: one per page, containing the primary keyword>

<Intro, 2-3 sentences: who this is for and what they'll be able to do.>

## <Specific heading for the pain, e.g. "Every Push Was Paying for the Same Draft Twice">

<The concrete pain the repo solves. Take it from the Release Context fields
`documentation.businessProblem` and `implementation`, not from general knowledge.>

## <Specific heading for the approach, e.g. "Three Gates Between a Commit and a Post">

<How the repo solves it. Name real components, such as `internal/airouter` or
the Step Functions `GenerateContent` machine.>

## <Specific heading for the mechanism>

<A walkthrough. If the repo has Mermaid diagrams (Release Context `mermaid[]`),
reuse them instead of drawing new ones.>

```<lang>
// path/to/real/file.go  <- cite the real path
<code copied from the repo, trimmed but never rewritten>
```

## <Specific heading for trade-offs or what's next>

<Only items from `engineering.tradeoffs`, `futureEnhancements` or the roadmap.>

## Get started

<CTA: link to the repo, plus one concrete next step (clone it, run a command,
read a specific doc).>
```

## Checklist

| Item | Rule |
| --- | --- |
| H1 | Exactly one, and it contains the primary keyword |
| Meta description | **150-160 characters**. Count them, and don't put a keyword list in it. |
| Intro | Gives the reader's payoff in the first 2 sentences |
| Pain section | Grounded in the Release Context or the README, under a specific heading |
| Approach section | Names real files, packages or resources |
| Headings | None of the engine's forbidden generic headings (list above) |
| Front matter | `title:`, `description:` and `tags:` |
| Code block | **Copied from a real repo file, with its path cited**. Never pseudo-code presented as the repo's code. |
| CTA | Links to the repo |
| Keywords | Primary keyword in the H1, the meta description, the intro and one H2. Secondary keywords only where they're true. |
| Grounding | No feature, metric or benchmark that the repo doesn't contain |
| Diagrams | At most 2 Mermaid diagrams. The repo's `make validate-content` enforces this limit. |

## Keywords

Start from `contentIntelligence.seoKeywords` in the Release Context. Add the
user's `keywords` input only where the repo backs them up. For example, put
"AWS Step Functions" into a post only if the repo actually uses Step Functions.
If a requested keyword doesn't fit the repo, leave it out and tell the user.
