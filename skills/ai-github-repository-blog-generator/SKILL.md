---
name: ai-github-repository-blog-generator
description: Turn any GitHub repo into grounded technical content - a blog post, an architecture write-up and diagram spec, run locally with Claude Code or an Anthropic API key, plus README, docs and release notes on your own AWS stack (Step Functions, Claude on Bedrock, n8n; not yet deployed). Use when user says "turn this repo into a blog", "generate content from my repo", "make SEO posts from GitHub", "generate release content".
---

# AI GitHub Repository Blog Generator

> **Free version.** Where this file mentions "the wrapper", that is the full version's `scripts/generate_blog.py`.
> Here you run the engine's commands yourself; the references and review steps apply unchanged.

Drives the ai-github-repository-blog-generator engine,
the public teddynted/ai-github-repository-blog-generator repo on GitHub (MIT). Give it a GitHub repo and a published release, and it writes grounded
**repository content** as Markdown: a technical blog post, an architecture
write-up and an architecture diagram spec. The Go code in that repo does the
work. This skill tells you when to run it, how to call it, and what correct
output looks like.

**Status:** The MVP is built and unit-tested (687 commits). It has **not yet
been deployed to a live AWS account**. Deploying it needs the user's own AWS
account plus Bedrock or Anthropic access. Never tell the user it is deployed or
that a hosted endpoint exists.

## When to use

- The user gives a GitHub repo URL and asks for a blog post, an architecture
  overview, docs or release notes about it.
- The user asks for content about a specific release, such as "v0.21.2" or
  "the latest release".
- The user already has a blog post and wants the architecture write-up built
  from it.

## When NOT to use

- **Never run it automatically on every commit or push.** The engine's core
  principle is that content is made only on an explicit signal: an
  authenticated `POST /process`, or a direct request from the user. Don't wire
  it into commit hooks or CI push triggers.
- Don't use it for repos the user can't access with a GitHub token.
- Don't use it for generic marketing copy that isn't grounded in a repo.
- Don't use it to write about features the repo doesn't have.

## How it works

**Local (works today):**

1. **Release Context.** `cmd/buildcontext` reads the repo at one published
   release through the GitHub API. It collects the README, docs, commits,
   changed files, CloudFormation and Mermaid diagrams into a structured JSON
   document, the canonical input for every generator. See
   `references/release-context.md`. This step makes no model call.
2. **Blog.** `cmd/content --artifact blog` asks Claude to plan the post, then
   write it. Each draft is validated by the engine's content gate; a failing
   draft is regenerated, for up to 4 drafts in total (3 rewrites), and the best
   one is kept.
3. **Architecture.** The wrapper runs `cmd/content --artifact architecture`,
   which builds the architecture write-up from the blog and Release Context with
   no model call, then `--artifact architecture-diagram-spec`, which asks Claude
   for a structural diagram spec.
4. **Review.** You check the output against `references/seo-template.md`
   before you hand it over.

**Deployed (written core, run on the user's own AWS stack):**

1. **Register:** the repo URL and a GitHub PAT go to the registration API. The
   PAT is stored in **AWS Secrets Manager** and the metadata in **DynamoDB**.
2. **`POST /process`:** an `x-api-key` request naming `owner` and `repository`,
   with no `releaseTag`, goes to the `manual-trigger` Lambda and returns
   **HTTP 202**.
3. **Step Functions:** the **`GenerateContent`** state machine runs a one-shot
   **ECS Fargate** `content-runner` task.
4. **AI Provider Router:** generation calls **Claude on Amazon Bedrock (Opus
   4.8)**, authenticated with IAM. On a quota or throttle error it falls back
   to the **Anthropic API**.
5. **S3 idempotency:** any artifact already in S3 is **reused, never
   regenerated**.
6. **n8n approval:** n8n opens a **GitHub approval issue**. When an authorized
   reviewer comments **`/approve`**, it publishes the content (a blog PR and
   the approved S3 prefix) and sends notifications.

*Rollback only:* the legacy EC2 path (Step Functions → start host → SSM
ready → SQS → worker) is kept until the Phase B teardown. Don't describe it as
the primary path.

## Inputs

| Input | Required | Effect |
| --- | --- | --- |
| `repo_url` | yes | `<your-github-repo-url>` |
| `release_tag` | locally | A **published GitHub Release**, not a plain git tag. With `--remote`, leave it out. |
| `keywords` | no | SEO keywords to use where they're true of the repo |
| `audience` | no | e.g. "AWS platform engineers" |
| `tone` | no | e.g. "practical, no hype" |

`keywords`, `audience` and `tone` are **not** flags of the Go binaries. The
wrapper saves them to `skill-brief.json`. Apply them when you review and adapt
the Markdown, and never let them pull in claims the repo doesn't support.

## Outputs

**Local:** files go to `<engine>/output/<repo>/releases/<tag>/`, or to the
folder set with `--out`:

| File | Contents | Model call |
| --- | --- | --- |
| `blog.md` | Story-driven technical blog post with specific headings (prompt `blog@18`); the engine rejects generic headings such as "The Solution" or "Conclusion" | yes |
| `architecture.md` | Architecture write-up built from the blog and Release Context | no |
| `architecture-diagram-spec.md` | Structural diagram spec: components, connections and boundaries, citing repo evidence | yes |
| `release-context.json` | The Release Context the content was built from | no |
| `skill-brief.json` | The user's keywords, audience and tone | no |

`--repo-level` writes a version-independent `<out>/architecture.md` with
Mermaid diagrams and makes no model call. It still builds a Release Context, so
it needs `GITHUB_TOKEN` and network access unless you pass `--context`.

`--dry-run` prints the prompts and writes no content. Without `--context` it
still saves the `release-context.json` it fetched from GitHub.

**Deployed (`--remote`):** the written core of blog, README, docs, architecture
summary, release notes and architecture diagram, published only after
`/approve`.

**Every Markdown article (blog, docs, release notes) must have:**

- One **H1**
- A **meta description of 150–160 characters**
- An intro, the problem and the solution
- At least one **real code example copied from a repo file**, with its path cited
- A **CTA** that links back to the repo

The full checklist is in `references/seo-template.md`. The artifacts are
described in more detail in `references/content-suite.md`.

**Grounding rules:** Don't invent features. Every claim must trace back to the
Release Context or to a file in the repo, with the real path cited (for
example, `internal/airouter/`). If you can't cite it, cut it.

## Running it

Clone the engine **outside this skill's folder** (for example `~/code/`), check
out the commit this skill was tested with, and point `BLOG_GENERATOR_ROOT` at it:

```bash
gh repo clone teddynted/ai-github-repository-blog-generator ~/code/blog-engine   # or clone that repo from GitHub
git -C ~/code/blog-engine checkout de9b637   # tested 2026-12-08; newer commits may change prompts
export BLOG_GENERATOR_ROOT=~/code/blog-engine   # or set it in .env

# The free version has no wrapper script. Run the engine's own commands
# (cmd/buildcontext, then cmd/content) as its README describes:
#   https://github.com/teddynted/ai-github-repository-blog-generator
```

**Free version.** The `scripts/generate_blog.py` wrapper (automatic provider choice between Claude Code, the
Anthropic API and Bedrock, `--dry-run`, `--from-blog`, `--repo-level` and `--remote`) and a worked example are in the
full version, available to sponsors of teddykekana-products on GitHub. Everything else in this skill, including
the references, applies to running the engine directly.

## Local development

- **Fixtures:** `fixtures/*.json` are prebuilt Release Contexts that need no
  GitHub access. Pass one with `--context`. The wrapper takes the release tag
  from the file itself (for example, `fixtures/v0.3.0.json` is a fictional
  `acme/widget` release tagged `v1.0.0`, so its output goes to `releases/v1.0.0/`).
- **Snapshot tests:** `make snapshot` compares output byte-for-byte against
  `testdata/expected/*`.
- **Validation:** `make validate-content` checks generated files for required
  sections, placeholders and SEO lengths.

## Cost

| Run | Model | Estimated cost per run |
| --- | --- | --- |
| Local, Claude Code installed (`auto` picks `claude-code`) | The user's Claude Code subscription | **no API charge**, but it uses subscription quota |
| Local, `--provider anthropic` | Claude Sonnet 5, the engine default ($2 / $10 per million input / output tokens) | **about $0.15–$0.55** |
| Local with `--from-blog` | Architecture only | **about $0.05–$0.15** |
| `--dry-run`, `--repo-level` | none | **$0** |
| Deployed AWS, fixed | EBS, Secrets Manager, KMS, alarms and the default daily host start | **about $7/month**, even with zero runs |
| Deployed AWS, per run | Fargate, the n8n host and Step Functions, plus Bedrock Opus 4.8 tokens ($5.50 / $27.50 per million) | **under $0.15 of AWS compute**, plus tokens (see below) |

**Where these figures come from:** they're estimates, not billed runs. Dry-runs
on release `v0.21.2` measured the input. The blog sends 5 prompts totalling
about 27k input tokens if every retry runs, and the diagram spec sends 7
prompts totalling about 6k. Output is capped at 8,192 tokens per call. AWS
prices are for us-east-1, from AWS's public price list (2026-11-25), and the
breakdown is in `references/aws-costs.md`.

**Bedrock tokens for the deployed run haven't been measured.** For reference,
the local blog and architecture set would cost about $0.35–$1.90 at Opus 4.8's
Bedrock price. Before you quote a customer, do one real run and check current
prices.

## Examples

All three were tested against the engine repo using release `v0.21.2`. The
Release Context was built live from GitHub. The two prompts that generate
content were tested with `--dry-run`, which prints the real prompts without
calling Claude. The third made no model call and wrote a real file. No model calls
were made, to avoid spending tokens.

1. *"Generate blog posts from the teddynted/ai-github-repository-blog-generator repo"*
   No tag was given. Find the latest published release on the repo's Releases
   page, or with the optional GitHub CLI: `gh release list -R <owner>/<name> -L 1`
   (currently `v0.21.2`). Then run
   `--release-tag v0.21.2`. On a deployed stack, use `--remote` without a tag.
2. *"Turn this repo into a release blog for v0.21.2, keywords: AWS Step Functions, Bedrock, n8n"*
   Run `--release-tag v0.21.2 --keywords "AWS Step Functions,Bedrock,n8n"`.
   You get `blog.md`, `architecture.md` and `architecture-diagram-spec.md`, with
   the keywords saved to `skill-brief.json`. Check each keyword against the
   cited repo files.
3. *"Write an architecture overview of this repo"*
   Run `--repo-level`, which writes `architecture.md` with Mermaid diagrams
   and makes no model call (it needs `GITHUB_TOKEN` unless you pass `--context`). For a release-specific write-up, run the full command, or
   pass `--from-blog` if a blog already exists.

## Limitations

- **Requirements:** Go 1.25+, Python 3.9+ and `GITHUB_TOKEN`, plus a Claude Code
  subscription, `ANTHROPIC_API_KEY` or AWS Bedrock access. Cursor and Codex
  users without Claude Code need `ANTHROPIC_API_KEY`. The deployed path
  needs the user's own AWS account.
- **Not yet deployed to live AWS.** The MVP is built and unit-tested, but
  end-to-end validation is pending.
- **Local runs need a published GitHub Release.** A plain git tag returns
  `not_found`.
- **Publishing requires approval.** Nothing is published until an authorized
  reviewer comments `/approve` on the GitHub issue that n8n opens.
- **The SVG diagram isn't produced locally.** `cmd/content` writes the diagram
  spec, but not the rendered SVG.
- **Known engine issue:** `cmd/buildcontext` fails on some releases with
  `decode github response: unexpected end of JSON input` (seen on the engine's
  `v0.21.1`; `v0.21.2` works). When it happens, pass a prebuilt `--context`.
- Repos are registered with a PAT for now. GitHub App authentication is on the
  roadmap.

## Known engine issues (engine commit `de9b637`)

The wrapper works around the first three. Tell the user about the others when
they apply.

1. A targeted `--artifact` run writes only that artifact to disk; its
   dependencies are saved only as `.artifacts/<kind>.json`. The wrapper asks
   for `architecture` separately so `architecture.md` is written.
2. The engine's response cache defaults to `.cache/` inside the engine clone.
   The wrapper passes `--cache-dir <out>/.cache`.
3. `fixtures/v0.3.0.json` holds a release tagged `v1.0.0`. The wrapper reads the
   tag from the context file.
4. `cmd/content --dry-run` with `--from-blog` can write placeholder
   `.artifacts/*.json` files, although its help says it writes nothing. Delete
   them before a real run, or use a separate `--out`.
5. The engine's content check flags the plain word "Claude" as an altered form
   of the protected term "OpenClaw". If a draft about a Claude-based repo fails
   only on that, the content is fine; say so when you hand it over.
