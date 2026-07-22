<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Glassdocs/.github/main/profile/assets/logo-dark.svg">
    <img alt="Glassdocs" src="https://raw.githubusercontent.com/Glassdocs/.github/main/profile/assets/logo.svg" height="76">
  </picture>
</p>

<p align="center">
  <b>The transparency layer for AI-authored code.</b><br>
  Code your team can actually see.
</p>

<p align="center">
  <a href="https://glassdocs.site">Website</a> ·
  <a href="https://docs.glassdocs.site">Documentation</a> ·
  <a href="https://glassdocs.site/download.html">Install the extension</a> ·
  <a href="https://glassdocs.site/hosting.html">Hosting</a>
</p>

---

Glassdocs is a documentation-first stance for software transparency. Whoever wrote the code (a teammate, an inherited service, an AI agent) the docs live in your repo. Your team reads, curates, and approves. Future work must stay aligned with what was accepted.

## The Loop

Three roles, three verbs. The loop runs the same whether the writer is a teammate, a contractor, or an AI agent.

1. **Whoever writes, documents.** Every change lands with its documentation, written alongside the code in one commit.
2. **Your team reads and approves.** The docs are the diff you actually review: visual, navigable, no build required. Edit what is wrong, approve what is right.
3. **Future work obeys the docs.** The next contributor, human or agent, reads the approved docs before touching code. Work that contradicts them is flagged.

The docs become the contract for what is in your codebase: enforced, not aspirational.

## What's in this org

- [`kb-template`](https://github.com/Glassdocs/kb-template) — start a knowledge base: pure Markdown + `mkdocs.yml`, built with Zensical, private by default.
- [`publisher`](https://github.com/Glassdocs/publisher) — the reusable, secure-by-default workflow that publishes a KB to Cloudflare Pages (fail-closed access, verify-or-rollback; explicit `public: true` opt-in for world-readable docs).
- [`docs`](https://github.com/Glassdocs/docs) — the product documentation, itself a public Glassdocs KB at [docs.glassdocs.site](https://docs.glassdocs.site).

The GlassDocs browser extension adds the chat-and-edit layer on top: open a published docs page, ask about it, and propose edits straight back to its repo.

## Brand

The mark is a pane of glass with a document cut into it: transparency (glass) plus a page (docs), software you can actually see.

<p align="center"><sub>Built by <a href="https://www.rocketlab.com.au">Rocket Lab</a>.</sub></p>
