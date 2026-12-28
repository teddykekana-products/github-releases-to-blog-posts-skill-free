# Repository Content

Source docs in the engine repo: `docs/content-suite.md`,
`docs/blog-generation.md` and `docs/architecture-diagrams.md`.

This skill produces **repository content only**: what can be written straight
from the repo and one of its published releases. Locally it uses the engine's
`cmd/content` CLI and runs only the stages that depend on nothing but the blog:

```mermaid
flowchart LR
    CTX[(Release Context)] --> BLOG[Blog]
    BLOG --> ARCH[Architecture write-up]
    ARCH --> SPEC[Architecture diagram spec]
```

## Local artifacts

Files go to `<out>/releases/<tag>/`:

| File | Engine | Contents | Model call |
| --- | --- | --- | --- |
| `blog.md` | Blog Generation (`internal/releasegen`, prompt `blog@18`, engine commit `de9b637`) | A story-driven technical post with specific headings that name the engineering idea. It's grounded in the release's own architecture graph and rotates between narrative archetypes. Generic template headings ("Why This Matters", "The Solution", "Conclusion" and others) are rejected. Claude first plans the post and then writes it. Each draft passes a deterministic content gate (no invented counts, generic ledes, forbidden headings or missing front matter); a failing draft is regenerated, for up to 4 drafts in total (3 rewrites), and the best one is kept. | yes, 2–5 prompts |
| `architecture.md` | Architecture (`internal/architecture`) | A release architecture write-up built from the blog and the Release Context | no |
| `architecture-diagram-spec.md` | Architecture Diagram Spec (`internal/archspec`) | A structural spec for the release's architecture: the components on its execution path, every connection between them, security boundaries and rendering notes. Each item cites repository evidence, and planned work is never shown as built. Its output is a Markdown spec, not SVG or Mermaid. | yes, 7 prompts |

The engine can also save stage data under `<out>/releases/<tag>/.artifacts/`,
which lets it reuse work between runs.

If a release has nothing grounded to diagram, such as a documentation-only
release, the architecture stages **skip rather than invent**. That's a healthy
result, so report it to the user honestly.

## Repository-level architecture

`cmd/content --repo-level` writes `<out>/architecture.md`. It's a
version-independent architecture document with Mermaid diagrams, built from a
Release Context or the local working tree. It's **deterministic and offline**,
with no model call and no cost.

## Written core (deployed stack)

A repository run on the deployed stack, started with `POST /process` and no
`releaseTag`, clones the repo, reads the README, docs and commits, and
generates the **blog, README, docs, architecture summary, release notes and
architecture diagram**. Everything passes n8n `/approve` before it's published.

## Reusing an existing blog

The blog is the expensive artifact. Once you have it, pass `--from-blog <path>`
and only the architecture stages run.
