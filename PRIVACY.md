# Privacy policy

**Plugin:** GitHub Releases to Blog Posts (free version), `github-releases-to-blog-posts`
**Publisher:** Teddy Kekana
**Effective:** 28 December 2026

## Summary

This plugin is a set of instructions and reference files for your coding agent. It has no server, collects nothing
for the publisher, and the publisher never receives any data from your use of it.

## What the plugin reads

When you use the skill, your agent runs the open-source engine
[teddynted/ai-github-repository-blog-generator](https://github.com/teddynted/ai-github-repository-blog-generator) on
your own machine. For the repository and release you name, the engine reads:

- the README, docs, changed files and diagrams;
- commit messages, with each **commit author's name** as GitHub shows it;
- the release notes, with the **release author's GitHub username**.

It does not collect email addresses or any other contact details.

## Where data is sent

| Recipient | What | Why |
|---|---|---|
| GitHub (`api.github.com`) | Requests for the repository and release you name, using your `GITHUB_TOKEN` | To read the release |
| The Claude provider you choose: Claude Code, the Anthropic API, or Amazon Bedrock in your own AWS account | The Release Context described above, and the prompts | To write the content |

Nothing is sent to the publisher or to any other service. Each recipient handles data under its own terms and
privacy policy, with your account. Building the context and `--repo-level` make no model call.

## What is stored

Output files (the context JSON and the generated Markdown) are written only to your machine, in the folder you
choose. The plugin keeps nothing else. You can delete those files at any time.

## Credentials

Your `GITHUB_TOKEN`, and any `ANTHROPIC_API_KEY` or AWS credentials, are read from your environment by the engine and
sent only to the service they belong to. The plugin does not store, log or forward them.

## Children

The plugin is a developer tool and is not intended for anyone under 18.

## Changes

Changes to this policy are made in this file, so its history is public in this repository. The effective date above
changes with each revision.

## Contact

Questions about this policy: open an issue at
https://github.com/teddykekana-products/github-releases-to-blog-posts-skill-free/issues
