# Release Context

Source docs: `docs/release-context.md` in the generator repo. The code is in
`internal/releasecontext`.

The **Release Context** is one structured, versioned JSON document that
describes a repository *at a single release*: what changed, how it was
implemented, why it matters, and how it fits the architecture. It is the
**canonical input for every content generator**. If a fact isn't in the Release
Context or the repo files, it doesn't belong in the content.

## How it's built

The **Release Context Builder** takes `(owner, repository, releaseTag)` and
pulls the raw material through a `Sources` port: repo metadata, the release,
commits since the previous tag, changed files and the file inventory. It then
runs separate, deterministic analyzers over that material. There are three
ways to build one:

- **In the pipeline:** the Fargate `content-runner` builds it in-process when
  `POST /process` is called.
- **Standalone API:** `POST /release-context` (with `x-api-key`) builds it and
  saves it to S3 without generating any content.
- **Locally:** `GITHUB_TOKEN=YOUR_GITHUB_TOKEN go run ./cmd/buildcontext -owner <o> -repo <r> -tag <t> -out ctx.json`
  Load the real key from an environment variable. Never write it out or ask for it in chat.
- **Fixtures:** `fixtures/*.json` are prebuilt contexts that need no GitHub
  access, for example `fixtures/v0.3.0.json`.

## Top-level fields (schema `2.0.0`, additive-only)

| Field | Contents |
| --- | --- |
| `schemaVersion`, `contextId`, `generatedAt` | Version, a UUID and an RFC 3339 timestamp |
| `repository` | owner, name, fullName, description, topics, license, defaultBranch, language, url, summary |
| `release` | tag, name, publishedAt, author, body, url, preRelease, previousTag, assets, summary |
| `documentation` | purpose, businessProblem, technicalGoals, designDecisions, architecturePatterns, deploymentStrategy, and references to the README, docs and ADRs |
| `repositoryStructure` | What each directory is for, the layout, and the file count |
| `architecture` | Components, AWS services, flows, topology and security |
| `commits` / `commitStats` | Commits from the previous tag to this one, sorted into categories (merges, bumps and formatting commits are left out), plus contributor counts |
| `changedFiles` / `fileStats` | The release's changed files by area, with additions and deletions |
| `technologies` | Detected languages, AWS services and tools, each with a confidence level |
| `cloudformation` | Resources, parameters, outputs and service counts |
| `mermaid` | Parsed diagrams (type, nodes, edges). The architecture artifacts are built on these. |
| `changelog` | The CHANGELOG section for this release: features, fixes and breaking changes |
| `implementation` | What changed, how it works, and why it matters |
| `contentIntelligence` | See the next section |
| `engineering` (optional) | Problem, engineering decisions, trade-offs, AWS service choices, cost optimizations and lessons learned |
| `warnings` | Notices that didn't stop the build, such as a missing CHANGELOG |

### `contentIntelligence`

`summary`, `technicalHighlights`, `infrastructureHighlights`,
`architectureHighlights`, `implementationComplexity`, `developerValue`,
`businessValue`, `targetAudience`, `seoKeywords`, `blogTitles`,
`articleOutline`, `documentationUpdates`, `futureEnhancements`, plus some
fields this skill doesn't use.

These fields are produced by **deterministic heuristics**. Claude, through the
AI Provider Router, then refines them into finished prose.

## How to use it in this skill

- Draw keywords from `contentIntelligence.seoKeywords` first, then fold in the
  user's `keywords` where the repo supports them.
- For the "problem" section, use `documentation.businessProblem` and
  `implementation`.
- For code examples, use the paths in `changedFiles` and
  `repositoryStructure`, open those files, and quote them.
- If a field is empty, say less. Don't fill the gap with made-up content.
