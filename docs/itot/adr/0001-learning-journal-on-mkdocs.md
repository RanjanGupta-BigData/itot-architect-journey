# ADR-0001: Learning journal on MkDocs and GitHub

- **Status:** Accepted
- **Date:** 2026-12-23

## Context
Notes, labs and plans were spread across chats and documents and were easy to lose or forget. The journal must be safe, searchable and usable as a public portfolio.

## Options
1. Online documents only: easy, but no version history of code and not a portfolio.
2. MkDocs Material on GitHub Pages: Markdown, Git history, search, free hosting, auto-deploy.

## Decision
Use MkDocs Material in a public personal GitHub repo, deployed with GitHub Actions.

## Consequences
- Every change is versioned and nothing is lost.
- The site doubles as a portfolio.
- The repo is public, so no employer or client information may ever be stored here.
