# GitPE — The "Pro Enough" Guide to Git & GitHub

A friendly, practical, zero-gatekeeping guide to Git and GitHub for students, new engineers, and AI creators who build with coding agents.

## Files in This Repository

- **[`pro-enough-git-github-guide.md`](pro-enough-git-github-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-git-github-guide.html`](pro-enough-git-github-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-git-github-guide.pdf`](pro-enough-git-github-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: The Foundations** — Why version control (90-second history from RCS/CVS/SVN through BitKeeper to Git and GitHub), Git vs. GitHub, the mental model (snapshots, working tree/index/repo, blobs/trees/commits/tags, the DAG, refs and HEAD), install and config (noreply email, `main`, pull-rebase), SSH keys, SSH commit signing, and the `gh` CLI.
2. **Part 2: The Solo Developer** — The daily loop and `git add -p`, commit messages, `.gitignore`, branches and merging, rebase vs. merge and interactive rebase, stash, tags and SemVer, undoing anything (`restore`/`reset`/`revert`), the reflog time machine, `bisect` and hooks, and backups via remotes.
3. **Part 3: The Team Member** — `fetch`/`pull`/`push`, forks vs. shared repos, pull requests, code review etiquette, merge strategies and conflict resolution, GitHub Flow/trunk-based/release branches, issues and Projects, rulesets/CODEOWNERS/required checks, GitHub Actions CI and Dependabot, secrets and leak recovery with `git filter-repo`, monorepos vs. submodules.
4. **Part 4: The AI Creator** — Checkpoint commits, one branch or `git worktree` per agent, reviewing AI diffs and second-model review, `AGENTS.md`/`CLAUDE.md` and keeping secrets out of agents' reach, Git LFS and `.gitattributes`, release artifacts vs. committed binaries, Releases/Pages/Actions publishing, public vs. private and licenses, keeping several machines in sync.
5. **Part 5: One Project, Start to Finish** — "Comet Dodge" from `git init` to a tagged v1.0.0 release, with a reflog rescue, a teammate's PR and conflict, and an AI agent's worktree branch along the way.
6. **Part 6: Something Broke, Now What?** — Detached HEAD, rejected pushes, wrong-branch commits, lost commits, huge repos, line endings.
7. **Appendix A:** The "Pro Enough" Git & GitHub Cheat Sheet, grouped by job.
8. **Appendix B:** A–Z Glossary.
9. **Appendix C:** Where to Learn More (books, official docs, interactive practice, videos and communities).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-git-github-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/GitPE/pro-enough-git-github-guide.md
```

Writes the `.html` and `.pdf` next to the `.md` (needs headless Chromium via Playwright; Mermaid diagrams render at build time).

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
