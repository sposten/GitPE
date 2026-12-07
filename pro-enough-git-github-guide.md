# The "Pro Enough" Guide to Git & GitHub

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you write code, design levels, build websites, or direct an AI agent that does those things for you, you have already lost work. Maybe a file got overwritten, maybe a "small cleanup" broke everything and you couldn't remember what it looked like before, or maybe you had `final.js`, `final2.js` and `final-REAL.js` sitting next to each other. Git exists so that never has to happen again.

Git also has a reputation. People joke that nobody really understands it, that every problem ends in deleting the folder and cloning fresh, and that the commands were named by someone who hates you. Some of that is fair. But here's the secret: you don't need to know all 150-odd Git commands. You need about twenty, a clear picture of what Git is doing underneath, and the confidence that **almost nothing you do in Git is truly unrecoverable**. That's what being **Pro Enough** means here: comfortable enough to commit, branch, collaborate, undo mistakes and ship releases without that cold feeling in your stomach.

This guide is organized around three kinds of people, because Git is used very differently by each:

1. **The solo developer** (Part 2): one person, one or more machines, and a need for a safety net, a history, and a backup.
2. **The team member** (Part 3): pull requests, code review, CI checks, protected branches, and the etiquette of sharing a codebase.
3. **The AI creator** (Part 4): someone who builds games, apps, screensavers, websites and documents by directing AI coding agents like Claude Code, and who uses Git as the undo button, the parallel workspace and the publishing pipeline.

Part 1 lays the foundations everyone needs. Part 5 follows one small project from `git init` to a tagged release, with a teammate's pull request and an AI agent's branch along the way. Part 6 is the "something broke" playbook. The appendices are a cheat sheet, a glossary of every term in the guide, and a list of where to learn more. Read it front to back, or jump to your persona and come back for the foundations when something doesn't make sense.

*Last updated: December 2026. Git itself changes slowly, but GitHub's features, plan limits and web UI, and the AI tools that drive Git, change every few months, so double-check anything that looks dated.*

---

## Part 1: The Foundations

### 1. Why Version Control? (And the 90-Second History Lesson)

#### The Problem It Solves
Every project goes through thousands of small changes. Without version control, each change overwrites the one before it, and the only history you have is whatever you remembered to copy into a folder called `backup-old-DONT-DELETE`. **Version control** records every change you choose to save, who made it, when, and why, so you can:

- **Go back in time:** see the project exactly as it was last Tuesday, or bring back one file from three months ago.
- **Experiment without fear:** try a risky idea on a side branch, and throw it away if it doesn't work.
- **Collaborate without stomping on each other:** two people (or two AI agents) can change the same project at once, and Git combines their work.
- **Answer "what changed?":** when something breaks, you can list exactly which lines changed since it last worked.

Think of it as an infinite, labeled undo history for an entire folder, one that also works across machines and people.

#### The 90-Second Origin Story
1. **1970s–1980s: one file at a time.** Early tools like SCCS and RCS tracked changes to individual files on a single machine. Useful, but they knew nothing about a *project*.
2. **1990: CVS.** The Concurrent Versions System put a central server in charge of a whole project, and many people could work at once. It was a huge step, and a famously fragile one: renaming a file was painful, and commits weren't atomic, so a dropped connection could leave half a change saved.
3. **2000: Subversion (SVN).** "CVS done right." Atomic commits, real renames, still one central server. If you've heard old-timers say "check in" and "check out," this is the era. Every action needed the server, and branching was slow and heavy, so people avoided it.
4. **2002–2005: The kernel and BitKeeper.** The Linux kernel, one of the largest open projects on Earth, used a proprietary **distributed** tool called BitKeeper, offered free of charge to open-source developers. In 2005 that free license was withdrawn after a dispute over reverse-engineering its protocol.
5. **April 2005: Linus writes Git.** Linus Torvalds, who had started Linux in 1991, decided that no existing free tool was fast enough, so he wrote his own. Within days Git was storing its own source code, and within a few months he handed maintenance to Junio Hamano, who still leads it today. (The name is British slang for an unpleasant person. Linus has joked that he names all his projects after himself.)
6. **2008: GitHub.** A small startup put Git repositories on the web with profiles, a nice code viewer, and later **pull requests**. Open source moved there almost overnight. Microsoft bought GitHub in 2018, and today it is where most of the world's public code lives.

```mermaid
flowchart LR
    A["RCS (1982): one file"] --> B["CVS (1990): central server"]
    B --> C["Subversion (2000): atomic commits"]
    C --> D["BitKeeper (2002): distributed, proprietary"]
    D --> E["Git (2005): distributed, free"]
    E --> F["GitHub (2008): Git plus social coding"]
```

#### Why Git Won
Git is **distributed**: every clone is a complete copy of the project with its full history. You can commit on a plane, branch in a millisecond, and nothing depends on a server being up. It is also extremely fast, very good at keeping your data intact, and free. The trade-off was a user interface that grew organically and has some rough edges. This guide will point those out as we go.

> **Try It Yourself (1 min):** Check whether Git is already installed:
> ```bash
> git --version
> ```
> If you see something like `git version 2.5x.x`, you're set. If not, Section 5 covers installation.

---

### 2. Git vs. GitHub: The Engine and the Garage

New users mix these up constantly, so let's settle it.

- **Git** is a program that runs on your computer. It tracks the history of a folder. It works with no internet and no account. It is free, open-source software.
- **GitHub** is a website and company (owned by Microsoft) that **hosts** Git repositories online and adds collaboration features on top: pull requests, code review, issues, project boards, Actions (automation), Pages (website hosting), Releases (downloads), and access control.

The analogy: **Git is the engine; GitHub is a very nice garage** with a showroom, a mechanic's bay, and a parking attendant. You can drive the car without the garage. Plenty of people keep their car in a different garage, too:

| Host | What it's known for |
| :--- | :--- |
| **GitHub** | The default for open source and most companies; best ecosystem of integrations and AI tooling. |
| **GitLab** | Strong built-in CI/CD and a self-hostable edition; popular in enterprises. |
| **Bitbucket** | Atlassian's host; common in companies that live in Jira. |
| **Codeberg / Forgejo / Gitea** | Community-run and self-hostable, lightweight, open-source hosting. |
| **A plain SSH server** | Any machine you can SSH into can hold a "bare" Git repo. No website, but it works. |

The Git commands in this guide work against any of them. Where this guide says "GitHub," the ideas usually carry over to the others under slightly different names (GitLab calls pull requests **merge requests**, for example).

#### Repos, Clones and Remotes in One Paragraph
A **repository** (or **repo**) is a project folder plus its complete history. When you **clone** a repo from GitHub, you get your own full copy. The GitHub copy is then a **remote** of yours, nicknamed `origin` by default. You **push** your new commits to it and **pull** or **fetch** other people's commits from it. Neither copy is "the real one" as far as Git is concerned; it's a social agreement that the GitHub copy is the shared source of truth.

```mermaid
flowchart LR
    L["Your laptop (full repo)"] -- "git push" --> G["GitHub: origin"]
    G -- "git fetch / git pull" --> L
    G -- "git clone" --> T["Teammate's laptop (full repo)"]
    T -- "git push" --> G
```

> [!NOTE]
> **Why the distinction matters:** when something goes wrong, you need to know which side it went wrong on. "Git won't let me commit" is a local problem. "GitHub rejected my push" is about the remote, permissions, or branch rules. Different problems, different fixes.

---

### 3. The Mental Model, Part 1: Snapshots and the Three Places Your Files Live

If you understand this section, most of Git stops being mysterious.

#### Snapshots, Not Diffs
Older tools stored a starting file plus a list of changes. Git doesn't think that way. **Each commit is a complete snapshot of every tracked file in the project at that moment**, plus a note saying which commit came before it. Git is clever about storage (unchanged files are shared between snapshots, and everything is compressed), so this costs far less disk space than it sounds. When you ask "what changed?", Git computes the difference between two snapshots on the fly.

The analogy: a commit is a **photograph of your whole desk**, not a note saying "moved the stapler."

#### The Three Areas
Your files can live in three places, and nearly every Git command moves changes between them:

1. **Working tree (working directory):** the actual files you see and edit in your folder.
2. **Index (also called the staging area):** a draft of your *next* snapshot. You choose what goes in it with `git add`.
3. **Repository:** the hidden `.git` folder where commits are stored permanently.

```mermaid
flowchart LR
    W["Working tree (your files)"] -- "git add" --> I["Index / staging area (next snapshot)"]
    I -- "git commit" --> R["Repository (.git: saved snapshots)"]
    R -- "git restore / git switch" --> W
    R -- "git push" --> O["Remote (origin on GitHub)"]
```

Why have a staging area at all? Because real work is messy. You fix a bug, rename a variable, and add a debug print, all at once. The index lets you build a clean commit containing *only* the bug fix, then a second commit with the rename, and leave the debug print out entirely. It's the **loading dock**: you choose which boxes go on this truck.

#### The States of a File
- **Untracked:** Git sees the file but has never been told to track it.
- **Modified:** tracked, and changed since the last commit, but not staged.
- **Staged:** the change is in the index, ready for the next commit.
- **Committed:** safely stored in the repository.

`git status` tells you exactly which files are in which state, and it usually suggests the command you need next. When in doubt, run `git status`. Experienced engineers type it reflexively, dozens of times a day.

> **Try It Yourself (3 mins):** Watch a file move through the states.
> ```bash
> mkdir -p /tmp/git-sandbox && cd /tmp/git-sandbox && git init
> echo "hello" > note.txt
> git status            # untracked
> git add note.txt
> git status            # staged ("Changes to be committed")
> git commit -m "Add note"
> echo "world" >> note.txt
> git status            # modified ("Changes not staged for commit")
> ```
> (If `git commit` complains about your identity, do Section 5 first and come back.)

---

### 4. The Mental Model, Part 2: Objects, Hashes, the Graph, Refs and HEAD

Now let's open the hood. You don't need this to *use* Git, but you need it to *stop being scared* of Git. Every "lost" commit, detached HEAD and rebase makes sense once you see these pieces.

#### Four Kinds of Objects
Inside `.git/objects`, Git stores just four types of thing:

| Object | What it holds | Analogy |
| :--- | :--- | :--- |
| **Blob** | The contents of one file (no name, just bytes) | A page of text |
| **Tree** | A directory listing: names, permissions, and which blob or sub-tree each name points to | A table of contents |
| **Commit** | A pointer to one top-level tree, the parent commit(s), author, committer, date and message | A dated, signed photo of the desk |
| **Tag** (annotated) | A pointer to a commit plus a name, tagger, date, message and optional signature | A label stuck on a photo |

Every object is named by a **hash** of its contents: a 40-character hexadecimal ID like `3f2a9c1…`. (Git has used SHA-1 for this since 2005 and is moving to the stronger SHA-256; for now almost every repo you meet still uses SHA-1, and you rarely need to care.) Because the name *is* a fingerprint of the content, Git can spot corruption instantly, and identical files are stored only once. You'll usually see hashes shortened to 7 or so characters, and Git accepts the short form anywhere it's unambiguous.

```mermaid
flowchart TD
    C2["commit b7e4 (Fix jump)"] --> C1["commit 3f2a (Add player)"]
    C2 --> T2["tree (root folder)"]
    T2 --> B1["blob: README.md"]
    T2 --> T3["tree: src/"]
    T3 --> B2["blob: player.js (new version)"]
    C1 --> T1["tree (older root)"]
    T1 --> B1
```

Notice that the unchanged `README.md` blob is shared between both snapshots. That's how "a full snapshot every commit" stays cheap.

#### The Graph (the DAG)
Each commit points to its parent. A merge commit points to two parents. Follow the arrows and you get a **directed acyclic graph**, or **DAG**: "directed" because arrows only point backward in time, "acyclic" because you can never loop back to where you started. When people draw Git history as dots and lines, they're drawing the DAG.

Because a commit's hash includes its parent's hash, **you cannot change an old commit without changing every commit after it**. That's what makes history trustworthy, and it's also why "rewriting history" (Section 11) creates *new* commits rather than editing old ones.

#### Refs: Sticky Notes on the Graph
Hashes are unfriendly, so Git lets you put names on commits. These names are **refs** (references):

- A **branch** is a movable sticky note pointing at one commit. When you commit on a branch, the note moves forward to the new commit. That's all a branch is: a 41-byte file containing a hash. This is why branching in Git is instant.
- A **tag** is a sticky note that doesn't move. It's for marking releases like `v1.0.0`.
- A **remote-tracking branch** like `origin/main` is Git's memory of where a branch was on the remote the last time you talked to it.

#### HEAD: "You Are Here"
**`HEAD`** is a special ref meaning "what I currently have checked out." Usually HEAD points at a *branch* (for example `main`), and the branch points at a commit. When you commit, the branch moves and HEAD comes along for the ride.

If you check out a specific commit or tag instead of a branch, HEAD points straight at a commit. That's the famous **detached HEAD** state. It's not an error; it just means new commits won't belong to any branch unless you create one (Section 40 shows the one-line fix).

> **Try It Yourself (4 mins):** Peek at the plumbing in your sandbox from Section 3.
> ```bash
> cd /tmp/git-sandbox
> cat .git/HEAD                       # ref: refs/heads/main (or master)
> git rev-parse HEAD                  # the full hash of your commit
> git cat-file -p HEAD                # the raw commit object: tree, author, message
> git cat-file -p 'HEAD^{tree}'       # the tree: which blob is note.txt?
> ```
> Then run `git cat-file -p <blob-hash>` with the hash you see for `note.txt`. You're reading Git's database directly.

---

### 5. Installing and Configuring Git

#### Installing
| Platform | Command | Notes |
| :--- | :--- | :--- |
| **macOS** | `xcode-select --install` or `brew install git` | Apple's Git is fine; Homebrew's is newer. |
| **Windows** | `winget install --id Git.Git -e` | Git for Windows includes Git Bash and the credential manager. |
| **Ubuntu / Debian** | `sudo apt install git` | |
| **Fedora** | `sudo dnf install git` | |
| **Arch** | `sudo pacman -S git` | |

Also install the **GitHub CLI**, `gh` (`brew install gh`, `winget install --id GitHub.cli`, or your distro's package; GitHub's site has instructions for adding its apt and dnf repositories).

#### Tell Git Who You Are
Every commit records an author name and email. Set them once, globally:

```bash
git config --global user.name "Sam Example"
git config --global user.email "12345678+sam-example@users.noreply.github.com"
```

That odd email is GitHub's **noreply address**. Commits are public in public repos, and anyone can read the email inside them; scrapers do exactly that. In GitHub's **Settings → Emails**, turn on **Keep my email addresses private**, and GitHub shows you your personal noreply address (it's your numeric user ID, a plus sign, your username, then `@users.noreply.github.com`). Commits made with it still link to your profile. You can also tick **Block command line pushes that expose my email** so a mistake gets caught.

#### The Settings Worth Changing on Day One
```bash
git config --global init.defaultBranch main     # new repos start on "main"
git config --global core.editor "code --wait"   # or "nano", "vim", "zed --wait"
git config --global pull.rebase true            # "git pull" rebases instead of making merge bubbles (Section 18)
git config --global rebase.autoStash true       # stash/unstash dirty files around a rebase automatically
git config --global fetch.prune true            # forget remote branches that were deleted
git config --global push.autoSetupRemote true   # first "git push" on a new branch just works
git config --global merge.conflictStyle zdiff3  # conflict markers also show the original text
git config --global rerere.enabled true         # remember how you resolved a conflict, and reuse it
```

**Why `main`?** Git historically named the first branch `master`. GitHub, GitLab and most projects switched to `main` around 2020, and Git's own planned 3.0 release changes the built-in default to `main` too. Setting it yourself means every new repo matches GitHub from the start.

**Where does this live?** Global settings go in `~/.gitconfig`, a plain text file you can open and read. Per-repo settings go in `.git/config` and override the global ones (handy for using a work email in work repos). See everything and where each value came from with:

```bash
git config --list --show-origin
```

#### Line Endings (Set It Once, Forget It)
Windows ends lines with CRLF; macOS and Linux use LF. Mixed endings make every line of a file look "changed." On **Windows**, the Git installer's default (`core.autocrlf=true`, check out CRLF, commit LF) is right for most people. On **macOS/Linux**, use `git config --global core.autocrlf input`. Better still, put the rules in the repo itself with a `.gitattributes` file so everyone gets the same behavior (Sections 31 and 40).

> **Try It Yourself (2 mins):** Run `git config --global --list` and confirm your name, noreply email and `init.defaultBranch=main` are there. Then open `~/.gitconfig` in an editor and see that it's just text.

---

### 6. SSH Keys, Commit Signing and the `gh` CLI

#### Two Ways to Talk to GitHub
GitHub accepts two transports: **HTTPS** (with a token held by a credential manager) and **SSH** (with a key pair). Both are fine. The `gh` CLI can set up either for you, which is the easy path:

```bash
gh auth login        # pick GitHub.com, then HTTPS or SSH, then log in through the browser
gh auth status       # who am I logged in as, and with what scopes?
```

If you choose HTTPS, `gh` registers itself as Git's credential helper, so `git push` never asks for a password. (GitHub stopped accepting account passwords for Git operations years ago; you'd need a token anyway.)

#### SSH Keys by Hand
If you prefer SSH, or want to understand what `gh` did:

```bash
ssh-keygen -t ed25519 -C "sam laptop"     # accept the default path; set a passphrase
gh ssh-key add ~/.ssh/id_ed25519.pub --title "sam laptop"
ssh -T git@github.com                     # "Hi sam-example! You've successfully authenticated..."
```

The `.pub` file is the **public key**, safe to share; GitHub uses it to recognize you. The file without `.pub` is the **private key**: it never leaves your machine, never goes in a repo, and never gets pasted into a chat. *(The Pro Enough New User's Guide to Linux covers SSH keys and `~/.ssh/config` in depth.)* On macOS, add `UseKeychain yes` and `AddKeysToAgent yes` under a `Host github.com` block in `~/.ssh/config` so you type the passphrase once.

#### Signing Your Commits (With the Same SSH Key)
Anyone can type any name into `user.name`. A **signed commit** proves the commit came from someone holding your private key, and GitHub shows a green **Verified** badge next to it. Git used to require GPG for this, which was fiddly. Modern Git can sign with an SSH key instead:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --global tag.gpgSign true
gh auth refresh -s admin:ssh_signing_key     # grant permission to upload signing keys
gh ssh-key add ~/.ssh/id_ed25519.pub --type signing --title "sam laptop signing"
```

Yes, the setting is still called `gpgsign`; history is like that. Note that GitHub tracks **authentication** keys and **signing** keys separately, so you add the same public key twice, once of each type. Also load your passphrase-protected key into `ssh-agent` (`ssh-add --apple-use-keychain ~/.ssh/id_ed25519` on macOS, or `ssh-add ~/.ssh/id_ed25519` on Linux), because local commit signing invokes `ssh-keygen` directly and doesn't read your `Host github.com` SSH config—without `ssh-agent`, every commit will ask for your passphrase.

To make `git log --show-signature` verify signatures locally, tell Git which keys you trust (scoped to `namespaces="git"` so the entry applies only to Git signatures):

```bash
echo "12345678+sam-example@users.noreply.github.com namespaces=\"git\" $(cat ~/.ssh/id_ed25519.pub)" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

> [!TIP]
> **Is signing worth it for a student?** It costs five minutes once. It matters more in teams (a branch rule can require signed commits) and for anyone publishing software that others download. Do it now while it's easy.

#### The `gh` CLI: GitHub Without the Browser
`gh` does from the terminal what you'd otherwise click through on github.com. A taste:

```bash
gh repo create my-game --private --source . --push   # make a GitHub repo from the current folder
gh repo clone owner/project                          # clone with the right URL
gh pr create --fill                                  # open a pull request from this branch
gh pr status                                         # PRs that involve you
gh pr checkout 42                                    # check out someone's PR locally
gh issue list                                        # open issues
gh run watch                                         # watch the current CI run live
gh release create v1.0.0 dist/game.zip --generate-notes
gh browse                                            # open this repo on github.com
```

It also matters for the AI creator persona: agents are excellent at driving `gh`, so "open a PR for this branch and summarize the change" becomes a one-line request.

> **Try It Yourself (5 mins):** Run `gh auth login`, then `gh auth status`, then `ssh -T git@github.com` if you chose SSH. Finally, run `gh repo list --limit 5` to prove the CLI can see your account.

---

## Part 2: The Solo Developer

This part is for you on your own: one project, maybe two or three machines, and nobody else to coordinate with. Everything here also applies on a team; teams just add rules on top.

### 7. Your First Repo: The Daily Loop

Ninety percent of daily Git is one loop: **edit, check, stage, commit**, and every so often **push**.

```bash
mkdir comet-dodge && cd comet-dodge
git init                          # creates .git/ ; you're on branch "main"
echo "# Comet Dodge" > README.md
git status                        # What's going on?
git add README.md                 # Stage one file
git commit -m "Add README"        # Save the snapshot
```

#### Looking Around
| Want to know… | Command |
| :--- | :--- |
| What's changed and what's staged? | `git status` (or `git status -sb` for the short form) |
| What did I change but not stage? | `git diff` |
| What's staged and about to be committed? | `git diff --staged` |
| What happened recently? | `git log --oneline -10` |
| The whole graph, every branch | `git log --oneline --graph --all` |
| Who last changed each line of a file? | `git blame src/player.js` |
| What did one commit do? | `git show <hash>` |

#### Staging With Care
`git add .` stages everything in the current folder, which is quick and also the #1 way junk gets committed. Two better habits:

```bash
git add -p              # walk through each changed chunk: y = stage, n = skip, s = split, q = quit
git add src/player.js   # name the files you mean
```

`git add -p` ("patch mode") is the single best habit in this guide. You re-read every change before it's committed, you catch the stray `console.log`, and you can split a messy afternoon into clean commits. Graphical tools (VS Code's Source Control panel, GitHub Desktop, Fork, Tower, Sublime Merge, lazygit in the terminal) all offer the same "stage these lines" idea with a mouse.

#### Commits Are Cheap; Make Many Small Ones
A commit should be **one logical change** that you could describe in a sentence: "Add pause menu," "Fix double jump," "Rename score to points." Small commits are easier to review, easier to undo (Section 14), and easier to search when hunting a bug (Section 16). There is no prize for big commits.

> [!TIP]
> **Make `git log` pretty.** Add an alias: `git config --global alias.lg "log --oneline --graph --decorate --all"`. Now `git lg` draws your whole history as a graph. Other handy aliases: `st = status -sb`, `co = switch`, `last = log -1 --stat`.

> **Try It Yourself (5 mins):** In a throwaway folder, make a file with three lines, commit it, then change line 1 and line 3. Use `git add -p` to stage only the line 1 change (press `s` to split the chunk if needed), commit, and run `git diff` to confirm line 3 is still waiting.

---

### 8. Commit Messages Future-You Will Thank You For

#### Why It Matters
In six months, `git log` is the only explanation you'll have for why the code looks the way it does. "fix" and "stuff" and "asdf" are messages from someone who will never need to understand this project again. That's not you.

#### The Shape of a Good Message
```text
Fix player falling through moving platforms

Collision was checked before the platform moved each frame, so a fast
platform could carry its top edge past the player's feet. Move the
platform first, then resolve collisions.

Fixes #12
```

- **Subject line:** about 50 characters (72 at most), **imperative mood** ("Fix," "Add," "Remove," not "Fixed" or "Adds"). A handy test: it should complete the sentence *"If applied, this commit will…"*.
- **Blank line**, then a **body** wrapped near 72 columns explaining **why**, and anything surprising. The diff already shows *what* changed.
- **Trailers** at the end: `Fixes #12` (GitHub closes issue 12 when this lands on the default branch), `Co-authored-by: Name <email>` for pair work or AI-assisted work.

For a short commit, `git commit -m "Add pause menu"` is fine. For anything that needs a body, run plain `git commit` and Git opens your editor.

#### Conventional Commits (Optional, Popular)
Many projects use a prefix convention called **Conventional Commits**:

```text
feat: add pause menu
fix(audio): stop music when the window loses focus
docs: explain the level file format
chore: bump dependencies
```

Tools can then generate changelogs and pick the next version number automatically. It's a team decision; follow whatever the repo you're in already does.

#### Fixing the Message You Just Wrote
```bash
git commit --amend                 # edit the last commit's message (and add any staged changes)
git commit --amend --no-edit       # add staged changes to the last commit, keep the message
```

Amending creates a *new* commit that replaces the old one. That's harmless before you push. After you push, it rewrites shared history; see Section 11 for the rules.

> **Try It Yourself (3 mins):** Run `git log --oneline -20` in any open-source project you've cloned (or `gh repo clone git/git -- --depth 50` and look there). Find one great message and one lazy one. Which would help you more at 2 a.m.?

---

### 9. `.gitignore`: What Not to Commit

#### Why It Matters
Not everything in your project folder belongs in history. Build output, downloaded dependencies, editor settings, logs, and above all **secrets** should stay out. Committing them bloats the repo, causes pointless conflicts, and in the case of secrets, can get you hacked.

#### How It Works
A `.gitignore` file lists patterns Git should pretend not to see (for *untracked* files):

```gitignore
# Dependencies and build output
node_modules/
dist/
build/
*.o

# OS and editor clutter
.DS_Store
Thumbs.db
.vscode/
.idea/

# Secrets and local config: never commit these
.env
.env.*
!.env.example
*.pem

# Logs
*.log
```

Rules worth knowing: a trailing `/` matches only directories; `*` matches anything except `/`; `**/` matches any depth; a leading `!` re-includes something an earlier pattern excluded (above, `.env.example` is committed as a template while real `.env` files aren't); a leading `/` anchors the pattern to the folder the `.gitignore` is in.

#### Starting Points and Debugging
- GitHub maintains a collection of templates (`github.com/github/gitignore`) for Node, Python, Unity, Godot, Xcode and many more. `gh repo create` and the GitHub web UI can add one for you.
- Put **personal** clutter (your editor, your OS) in a global ignore file so you don't pester every project with it: `git config --global core.excludesFile ~/.gitignore_global`.
- Wondering why a file is ignored? `git check-ignore -v path/to/file` names the exact rule and file.

#### The Classic Trap
`.gitignore` only affects files Git isn't already tracking. If you committed `config.local.json` last week and add it to `.gitignore` today, Git keeps tracking it. Untrack it without deleting your local copy:

```bash
git rm --cached config.local.json
git commit -m "Stop tracking local config"
```

If that file contained a password or key, removing it now doesn't remove it from history. Go straight to Section 25.

> **Try It Yourself (3 mins):** In your sandbox, create `debug.log` and `.env`, add a `.gitignore` with `*.log` and `.env`, and run `git status`. Neither file should appear. Then run `git check-ignore -v .env`.

---

### 10. Branches and Merging

#### Why Branches
A **branch** is a separate line of work. You make one to try an idea, build a feature, or fix a bug without disturbing the working version on `main`. If the idea works, you **merge** it back. If it doesn't, you delete the branch and nothing on `main` ever knew.

Remember from Section 4: a branch is just a movable sticky note on a commit. Creating one is instant and free, so create them freely.

```bash
git switch -c feature/pause-menu   # create a branch and switch to it
# ...edit, add, commit a few times...
git switch main                    # go back; your files change to match main
git merge feature/pause-menu       # bring the feature's commits into main
git branch -d feature/pause-menu   # delete the label (the commits are now on main)
```

> [!NOTE]
> **`switch` and `restore` vs. `checkout`:** Old tutorials use `git checkout` for everything: switching branches, restoring files, and detaching HEAD. That one overloaded command confused a generation of developers, so Git added `git switch` (change branches) and `git restore` (change files). Use the new ones; recognize the old one when you see it.

#### Two Kinds of Merge
- **Fast-forward:** if `main` hasn't moved since you branched, Git just slides the `main` sticky note forward to your latest commit. No new commit is created; history stays a straight line.
- **Three-way merge:** if both branches have new commits, Git finds their **merge base** (the last commit they shared), combines both sets of changes, and records a **merge commit** with two parents.

```mermaid
%%{init: {'gitGraph': {'rotateCommitLabel': false}}}%%
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/pause-menu
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    merge feature/pause-menu id: "M"
```

Here `main` gained commit E while the feature was in progress, so merging creates M, which has both E and D as parents.

#### Branch Names
Use short, descriptive names, often with a prefix: `feature/pause-menu`, `fix/platform-collision`, `docs/install`, `agent/sound-settings` (Part 4). Avoid spaces; slashes are fine.

#### When Both Sides Changed the Same Lines
That's a **merge conflict**. Git stops and asks you to decide. It's normal and not dangerous; Section 21 walks through resolving one step by step. For now, know the escape hatch: `git merge --abort` puts everything back the way it was before you typed `git merge`.

> **Try It Yourself (5 mins):** In the sandbox, create branch `experiment`, commit a change to `note.txt`, switch back to `main`, commit a change to a *different* file, then `git merge experiment`. Run `git lg` (Section 7's alias) and find your merge commit with two parents.

---

### 11. Rebase vs. Merge (Without the Holy War)

#### The Idea
Merging combines two lines of history and records that they were combined. **Rebasing** takes your branch's commits and *replays* them on top of another commit, as if you had started your work from there. The result is a straight line, with no merge commit.

```bash
git switch feature/pause-menu
git rebase main          # replay my commits on top of the latest main
```

Back in the diagram from Section 10, rebasing the feature onto `main` would produce new commits C′ and D′ sitting after E. They have the same changes as C and D but **new hashes**, because their parent changed (Section 4: a commit's hash includes its parent).

```mermaid
%%{init: {'gitGraph': {'rotateCommitLabel': false}}}%%
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "E"
    branch feature/pause-menu
    commit id: "C-prime"
    commit id: "D-prime"
```

#### Which Should You Use?
Both are fine tools. The honest, practical rules most teams use:

1. **Rebase your own, unpushed (or unshared) work** to keep it current with `main` and keep history readable. That's why Section 5 set `pull.rebase true`.
2. **Never rebase commits other people have already built on.** Rebasing replaces commits with new ones; anyone who has the old ones now has a mess to untangle. This is the one golden rule.
3. **Merging is always safe** and records what really happened. On GitHub, the PR's merge button decides how feature branches land on `main` (Section 21).

If you rebase a branch you already pushed (just yours, nobody else on it), you must force-push. Always use the safe version:

```bash
git push --force-with-lease --force-if-includes
# Or turn --force-if-includes on globally so --force-with-lease always includes it:
git config --global push.useForceIfIncludes true
```

`--force-with-lease` refuses to overwrite the remote if it moved since your last fetch; adding `--force-if-includes` also protects you when an editor like VS Code auto-fetches in the background without you integrating the new commits yet. Plain `--force` overwrites whatever is there.

#### Interactive Rebase: Polish Before You Share
`git rebase -i` lets you rewrite your recent local commits: reorder, combine, reword or drop them.

```bash
git rebase -i HEAD~4
```
```text
pick 1a2b3c4 Add pause menu skeleton
squash 5d6e7f8 wip
squash 9a8b7c6 fix typo
pick 3c4d5e6 Add pause menu sound
```

Change `pick` to `squash` (fold into the commit above), `reword` (edit the message), `drop` (delete it), or move lines to reorder. Save, close, and Git rebuilds the branch.

A neat shortcut for "I'll fix that commit later": `git commit --fixup <hash>` makes a commit marked for folding into `<hash>`, and `git rebase -i --autosquash main` arranges it for you.

> [!CAUTION]
> **If a rebase goes sideways, you have two exits.** During the rebase, `git rebase --abort` puts everything back exactly as it was. After a finished rebase you regret, the old commits are still in the reflog (Section 15). You haven't lost anything.

> **Try It Yourself (5 mins):** On a sandbox branch, make three commits named "one," "two," "three." Run `git rebase -i HEAD~3`, squash "two" and "three" into "one," and reword the result. Then `git reflog` to see that the originals are still listed.

---

### 12. Stash: Put It in a Drawer

#### The Problem
You're halfway through a change when you need to switch branches to fix something urgent. Your work isn't ready to commit, and Git won't let you switch if your changes would be overwritten.

#### The Fix
`git stash` takes your uncommitted changes, saves them in a drawer, and cleans your working tree:

```bash
git stash push -m "half-done pause menu"   # stash tracked changes with a label
git stash push -u -m "with new files"      # -u also stashes untracked files
git stash list                             # stash@{0}: On main: half-done pause menu
git switch fix/crash                       # ...do the urgent thing...
git switch -                               # back to where you were ("-" = previous branch)
git stash pop                              # reapply the newest stash and remove it from the drawer
```

Other useful moves: `git stash apply stash@{1}` (apply without removing), `git stash show -p stash@{0}` (see what's inside), `git stash drop stash@{0}` (throw one away), and `git stash branch new-branch` (turn a stash into a branch, which is great when the stash no longer applies cleanly).

#### Stash Is a Drawer, Not a Filing Cabinet
Stashes are easy to forget, they aren't pushed anywhere, and a pile of them named "WIP on main" is useless a week later. For anything you'll keep more than a day, a **work-in-progress commit on a branch** is better:

```bash
git switch -c wip/pause-menu
git status                                       # check what's untracked (and make sure no secrets are listed)
git add -A                                       # stages new files too; "git commit -am" silently skips untracked files
git commit -m "WIP: pause menu (not working yet)"
```

You can squash it away later (Section 11), and you can push it, so it's backed up. And if you need two branches open at once rather than switching back and forth, that's exactly what **worktrees** are for (Section 28).

> **Try It Yourself (2 mins):** Change a file, `git stash`, confirm `git status` is clean, then `git stash pop` and confirm your change is back.

---

### 13. Tags and Releases

#### Why Tags
Branches move; **tags** don't. A tag pins a human-friendly name to one exact commit, almost always a release: "this is precisely the code we shipped as v1.2.0." When a player reports a bug in 1.2.0, you can check out that tag and see exactly what they're running.

```bash
git tag -a v1.0.0 -m "Comet Dodge 1.0: first public release"   # annotated tag (recommended)
git tag v1.0.0-rc1                                            # lightweight tag: just a name
git tag                                                       # list tags
git show v1.0.0                                               # the tag, its message, and the commit
git push origin v1.0.0                                        # tags are NOT pushed by default
git push --follow-tags                                        # push commits plus their annotated tags
```

**Annotated** tags are full objects (Section 4) with a tagger, date, message and optional signature; use them for releases. **Lightweight** tags are just a name, good for private bookmarks. With `tag.gpgSign` set (Section 6), your annotated tags are signed too.

#### Version Numbers: SemVer
Most software uses **Semantic Versioning**, `MAJOR.MINOR.PATCH`:

- **PATCH** (1.0.0 → 1.0.1): bug fixes only.
- **MINOR** (1.0.1 → 1.1.0): new features, nothing broken.
- **MAJOR** (1.1.0 → 2.0.0): breaking changes (old save files don't load, an API changed).

Pre-releases add a suffix: `1.1.0-beta.2`. Apps that also have a build number (App Store uploads, for instance) usually keep the marketing version in the tag and the build number in the build system. Section 32 shows how a tag can kick off an automated build.

#### Tags vs. GitHub Releases
A **GitHub Release** is a web page built *on top of* a tag: release notes plus downloadable files (installers, zips, APKs). The tag is Git; the Release is GitHub.

```bash
gh release create v1.0.0 dist/comet-dodge-mac.zip dist/comet-dodge-win.zip \
  --title "Comet Dodge 1.0" --generate-notes
```

`--generate-notes` writes release notes from the merged pull requests since the previous tag.

> **Try It Yourself (2 mins):** In the sandbox, `git tag -a v0.1.0 -m "First tag"`, make another commit, then `git switch --detach v0.1.0` and look at your file. Come back with `git switch main`.

---

### 14. Undoing Anything: `restore`, `reset` and `revert`

This is the section people bookmark. Find your situation in the table, run the command, breathe.

| Situation | Command | Safe after pushing? |
| :--- | :--- | :--- |
| Throw away my unstaged edits to a file | `git restore file` | n/a (local only) |
| Unstage a file but keep my edits | `git restore --staged file` | n/a |
| Bring back a file as it was in an older commit | `git restore --source=<hash> file` | n/a |
| Undo my last commit, keep its changes staged | `git reset --soft HEAD~1` | No |
| Undo my last commit, keep changes but unstaged | `git reset HEAD~1` (mixed is the default) | No |
| Throw away my last commit AND its changes | `git reset --hard HEAD~1` | No |
| Make my branch exactly match the remote | `git fetch origin && git reset --hard origin/main` | n/a (discards local work) |
| Undo a commit that's already pushed/shared | `git revert <hash>` | **Yes** |
| Delete untracked files (build junk) | `git clean -n` (preview), then `git clean -fd` | n/a |

#### `reset`: Move the Branch Sticky Note
`git reset <commit>` moves your current branch's sticky note to `<commit>`. The three modes decide what happens to the three areas from Section 3:

| Mode | Moves branch? | Resets index? | Resets working tree? | Feels like |
| :--- | :--- | :--- | :--- | :--- |
| `--soft` | Yes | No | No | "Un-commit; everything still staged" |
| `--mixed` (default) | Yes | Yes | No | "Un-commit and un-stage; edits still in my files" |
| `--hard` | Yes | Yes | Yes | "Make it as if I never did any of this" |

`HEAD~1` means "one commit before HEAD"; `HEAD~3` means three back. `--soft` is great for "I made five messy commits; squash them into one": `git reset --soft HEAD~5 && git commit`.

#### `revert`: Undo by Adding
`git revert <hash>` creates a **new commit** that does the exact opposite of `<hash>`. History isn't rewritten; it just gains an "undo" entry. This is the only correct way to undo something on a shared branch like `main`, because nobody else's copy is invalidated.

```bash
git revert 3f2a9c1                 # opens your editor with "Revert ..." as the message
git revert -m 1 <merge-hash>       # revert a merge commit, keeping parent 1 (usually main)
```

> [!NOTE]
> **Re-merging after reverting a merge:** `git revert -m 1` undoes the *changes* of a merged branch, but its commits remain in `main`'s history. If you fix the bug on that same branch and merge it again later, Git will silently skip all the earlier commits. To bring the whole feature back, either revert the revert commit first (`git revert <revert-hash>`) or reapply the branch as new commits (e.g., rebase onto `main` with `--no-ff` / cherry-pick onto a fresh branch).

#### What's Actually Dangerous
Only two things can destroy work Git can't give back: **uncommitted changes** thrown away (`git restore`, `git reset --hard`, `git clean`, `git stash drop`), and work that existed on one machine that died before you pushed. Anything that was ever committed is recoverable for weeks, as the next section shows. **So commit often**, even messily, even on a WIP branch.

> [!WARNING]
> **`git reset --hard` and `git clean -fd` have no undo for uncommitted work.** Before either, run `git status` and `git stash -u` if there's anything you might want. Ten seconds of caution beats an afternoon of rewriting.

> **Try It Yourself (5 mins):** In the sandbox, make two commits. Try `git reset --soft HEAD~1` (look at `git status`), recommit, then `git reset --hard HEAD~1` (the commit vanishes from `git log`). Don't panic: the next section brings it back.

---

### 15. The Reflog: Git's Time Machine

#### Why It Matters
You ran `git reset --hard` on the wrong branch. You deleted a branch that wasn't merged. A rebase ate your afternoon. Every one of these feels like data loss, and almost none of them is.

#### How It Works
Every time HEAD or a branch moves (commit, reset, rebase, switch, merge, amend), Git writes a line in the **reflog**: a private, local diary of where your refs have been. Commits that no branch points to anymore aren't deleted right away; they stay in the database, reachable from the reflog, for a grace period (by default reflog entries last 90 days, and entries for commits no longer on any branch last 30), until garbage collection cleans up.

```bash
git reflog
```
```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
9f8e7d6 HEAD@{1}: commit: Add high score table
4c5d6e7 HEAD@{2}: commit: Add pause menu
...
```

Read it top to bottom as "most recent first." The commit you "lost" is right there: `9f8e7d6`. Get it back any of these ways:

```bash
git reset --hard 9f8e7d6               # move this branch back to it (if nothing else to keep)
git switch -c rescue 9f8e7d6           # or put a new branch on it, safest
git cherry-pick 9f8e7d6                # or copy just that commit onto where you are
```

A few more tricks:

- `git reflog show feature/x` shows one branch's history of movements.
- `git log -g` is the reflog shown as full log entries.
- `HEAD@{2.hours.ago}` and `main@{yesterday}` work anywhere a commit is accepted: `git diff main@{yesterday} main`.
- Deleted a branch? `git branch -D` prints the hash it pointed to (copy it if you might change your mind). If you checked that branch out in this working tree, `HEAD`'s reflog has it too—but if the commits were made in a removed **worktree** (Section 28) or on a branch you never checked out here, `HEAD`'s reflog won't have them (deleting a branch also deletes its own reflog); use `git fsck --lost-found` (Section 40) to find the dangling commit.

#### The Limits
The reflog is **local** (it isn't pushed or cloned) and it only knows about **commits**. If you never committed a change, the reflog can't help. Once more with feeling: commit early, commit often.

> [!TIP]
> **The universal undo for "I just did something weird":** `git reflog`, find the line *before* the weird thing, and `git reset --hard HEAD@{n}` with that entry's number (after stashing anything uncommitted). It works for bad rebases, bad merges, bad resets and bad amends.

> **Try It Yourself (3 mins):** Recover the commit you destroyed at the end of Section 14. Run `git reflog`, find its hash, and `git switch -c rescued <hash>`. Then `git log --oneline` to see it alive.

---

### 16. Power Tools: `bisect` and Hooks

#### `git bisect`: Binary Search for the Commit That Broke It
The game worked at `v1.0.0`. Now, 140 commits later, the player falls through the floor. Instead of reading 140 diffs, let Git binary-search: it checks out the middle commit, you say "good" or "bad," and it halves the range each time. 140 commits takes about 8 steps.

```bash
git bisect start
git bisect bad                 # the current commit is broken
git bisect good v1.0.0         # this tag was fine
# Git checks out a commit halfway between. Test it, then say:
git bisect good                # or: git bisect bad   (or: git bisect skip if it won't build)
# ...repeat until Git prints "<hash> is the first bad commit"
git bisect reset               # return to where you started
```

Even better, if you have a script that exits 0 when things work and non-zero when they're broken, Git runs the whole search for you:

```bash
git bisect start HEAD v1.0.0
git bisect run npm test        # or ./test-collision.sh
git bisect reset               # leave bisect mode and return to your branch
```

This is one more reason for small commits: if the first bad commit is "Add physics engine, levels 2–5, and new UI," bisect has found the haystack, not the needle.

#### Hooks: Little Robots That Run at Git Moments
A **hook** is a script Git runs automatically at certain events. They live in `.git/hooks/` (which is *not* committed), named after the event:

| Hook | Runs | Typical use |
| :--- | :--- | :--- |
| `pre-commit` | Before a commit is created | Lint, format, block secrets or giant files |
| `commit-msg` | After you write the message | Enforce a message format |
| `pre-push` | Before a push | Run the fast test suite |
| `post-merge` / `post-checkout` | After a merge or switch | Reinstall dependencies if the lockfile changed |

A minimal `pre-commit` that refuses to commit files bigger than 5 MB:

```bash
#!/usr/bin/env bash
# .git/hooks/pre-commit  (make it executable: chmod +x .git/hooks/pre-commit)
limit=$((5 * 1024 * 1024))
while IFS= read -r -d '' f; do
  size=$(git cat-file -s ":$f" 2>/dev/null || echo 0)
  if [ "$size" -gt "$limit" ]; then
    echo "Refusing to commit $f (over 5 MB). Use Git LFS (Section 31)." >&2
    exit 1
  fi
done < <(git diff --cached --name-only -z --diff-filter=AM)
```

Any non-zero exit aborts the commit. Notice two subtle details: `git cat-file -s ":$f"` measures the **staged blob** rather than the file on disk (so files tracked by Git LFS—whose staged blob is a tiny pointer—pass as intended, and partially staged files are checked accurately), and `-z` with `read -d ''` safely handles filenames with spaces. *(The Pro Enough Guide to Bash Scripting goes deeper.)*

**Sharing hooks with a team:** because `.git/hooks` isn't committed, teams either commit a `hooks/` folder and run `git config core.hooksPath hooks`, or use a manager such as **pre-commit** (Python-based, language-agnostic), **Husky** or **Lefthook**. Remember that local hooks are a convenience, not a guarantee: anyone can skip them with `--no-verify`. Real enforcement belongs in CI (Section 24).

> **Try It Yourself (8 mins):** Make a sandbox repo with 20 commits where commit 13 introduces the word "BUG" into a file: `for i in $(seq 1 20); do [ $i = 13 ] && echo BUG >> f.txt || echo ok$i >> f.txt; git add f.txt; git commit -qm "c$i"; done`. Then `git bisect start HEAD HEAD~19` and `git bisect run sh -c '! grep -q BUG f.txt'`. Did it find "c13"? Finish with `git bisect reset` to return to `main`.

---

### 17. Backups That Actually Work: Remotes for One

#### Why It Matters
A Git repo on one laptop is version-controlled, but it is not backed up. Drop the laptop in a lake and your beautiful history goes with it. The fix for a solo developer is the same tool teams use: a **remote**.

```bash
gh repo create comet-dodge --private --source . --push
```

That one line creates a private GitHub repo, adds it as `origin`, and pushes your current branch. The manual equivalent, for any host:

```bash
git remote add origin git@github.com:sam-example/comet-dodge.git
git push -u origin main          # -u remembers origin/main as this branch's upstream
git remote -v                    # list remotes and their URLs
```

From then on, `git push` after you commit is your backup. Make it a habit at the end of every work session, and push branches too, not just `main`: `git push` on a WIP branch costs nothing and saves everything.

#### More Than One Remote
Nothing stops you from having two:

```bash
git remote add backup git@codeberg.org:sam-example/comet-dodge.git
git push backup --all && git push backup --tags
```

Or a plain bare repo on a home server or external drive:

```bash
git init --bare /Volumes/BackupDrive/comet-dodge.git
git remote add drive /Volumes/BackupDrive/comet-dodge.git
git push drive --all
```

#### What a Remote Does and Doesn't Back Up
**Backed up:** everything you committed *and pushed*: branches, tags, history.
**Not backed up:** uncommitted changes, stashes, local-only branches, the reflog, files in `.gitignore` (your `.env`, local build caches), and Git LFS files unless the remote supports LFS (Section 31). Your **secrets** in particular should live in a password manager, not your repo.

A full mirror of everything on a remote, for disaster recovery: `git clone --mirror git@github.com:sam-example/comet-dodge.git`. And `git bundle create comet.bundle --all` packs an entire repo into one file you can copy anywhere and later `git clone comet.bundle`.

> [!IMPORTANT]
> **"Private" is not "secret."** A private repo is visible to you, collaborators you add, GitHub staff under its policies, and any app or token you grant access. Treat it as "not public," and still never commit passwords or keys (Section 25).

> **Try It Yourself (4 mins):** Turn your sandbox into a private GitHub repo with `gh repo create git-sandbox --private --source . --push`, open it with `gh browse`, then delete it when you're done with `gh repo delete git-sandbox` (it asks you to confirm; you may need to run `gh auth refresh -s delete_repo` first).

---

## Part 3: The Team Member

Working alone, Git is a safety net. On a team, it's also the way people talk about code: proposals, reviews, approvals and automated checks. This part covers the mechanics and the manners.

### 18. Remotes in Depth: `fetch`, `pull` and `push`

#### The Three Verbs
- **`git fetch`** downloads new commits and updates your remote-tracking branches (`origin/main`), but **doesn't touch your branches or files**. It's always safe. Think of it as checking the mail without opening it.
- **`git pull`** is `fetch` followed by integrating the remote branch into yours, by merge or (with Section 5's setting) by rebase.
- **`git push`** uploads your commits and moves the remote branch to match yours, *if* that's a simple fast-forward.

```bash
git fetch                          # what's new on origin?
git log --oneline main..origin/main   # commits on origin that I don't have
git log --oneline origin/main..main   # commits I have that origin doesn't
git status -sb                     # "## main...origin/main [ahead 2, behind 3]"
git pull                           # integrate (rebase my 2 on top of their 3)
git push                           # share
```

The two-dot syntax `A..B` means "commits reachable from B but not from A," which is exactly "what's new over there."

#### Upstreams and Tracking
A local branch can have an **upstream**: the remote branch it normally syncs with. `git push -u origin feature/x` sets it (and with `push.autoSetupRemote`, a plain `git push` does too). Once set, `git status` can tell you "ahead 2, behind 3," and `git pull`/`git push` need no arguments. `git branch -vv` lists every branch's upstream.

#### Why `pull --rebase`?
If you and a teammate both commit to `main` and you `git pull` with the old default, Git creates a merge commit just to join your two commits with theirs: "Merge branch 'main' of github.com:..." These **merge bubbles** add noise and nothing useful. Rebasing your *unpushed* commits on top of theirs keeps history straight and follows the golden rule (you're only rewriting commits no one else has seen). That's why `pull.rebase true` is the recommended setting.

#### "Rejected: non-fast-forward"
If someone pushed while you were working, your push is refused:

```text
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:team/comet-dodge.git'
hint: Updates were rejected because the remote contains work that you do not have locally.
```

That's Git protecting their work. The fix is almost always `git pull` (rebase), fix any conflicts, run your tests, `git push`. **Not** `git push --force`. Section 40 has the full playbook.

> **Try It Yourself (4 mins):** Clone any repo twice into two folders (`git clone url a` and `git clone url b`, using a sandbox repo of your own). Commit and push from `a`, then commit in `b` and try to push. Read the rejection, then `git pull` and push again from `b`.

---

### 19. Forks, Shared Repos and Pull Requests

#### Two Ways to Collaborate
- **Shared repository:** everyone on the team has write access to one repo and pushes branches to it. Most companies and small teams work this way.
- **Fork and pull:** you don't have write access, so you **fork** (make your own copy on GitHub), push branches to your fork, and ask the original project to pull your changes. This is how open source works: anyone can propose, maintainers decide.

```bash
gh repo fork someorg/cool-lib --clone      # fork on GitHub and clone your fork
git remote -v                              # origin = your fork, upstream = the original
git fetch upstream && git rebase upstream/main   # keep your fork current
```

#### The Pull Request
A **pull request** (PR) is a proposal: "please merge branch X into branch Y." It's a page with the diff, a description, a conversation, review comments on specific lines, the results of automated checks, and a merge button.

```mermaid
sequenceDiagram
    participant Dev as Alex (laptop)
    participant GH as GitHub
    participant CI as GitHub Actions
    participant Rev as Sam (reviewer)
    Dev->>GH: git push origin fix/collision
    Dev->>GH: gh pr create
    GH->>CI: run checks on the PR
    CI-->>GH: all checks passed
    GH->>Rev: review requested
    Rev-->>GH: comment: rename this variable
    Dev->>GH: push a follow-up commit
    Rev-->>GH: approve
    Rev->>GH: squash and merge into main
```

From the terminal:

```bash
git switch -c fix/collision
# ...commit...
git push
gh pr create --title "Fix player falling through moving platforms" \
  --body "Moves platforms before collision resolution. Fixes #12." --reviewer sam-example
gh pr checks --watch        # wait for CI
```

#### Writing a Good PR
- **Small.** A 150-line PR gets a careful review in 15 minutes. A 3,000-line PR gets "LGTM" and a prayer. If it's big, split it.
- **A description that answers what, why and how to test.** Screenshots or a short clip for anything visual.
- **Link the issue** with `Fixes #12` so it closes automatically.
- **Draft PRs** (`gh pr create --draft`) say "early feedback welcome, not ready to merge." Great for showing direction before you've finished.
- **Review your own diff first** on the PR page. You'll catch half the comments before anyone else does.

> **Try It Yourself (10 mins):** Fork a "first contributions" style practice repository (search GitHub for `first-contributions`), add your name as it instructs, and open a PR with `gh pr create`. It's a safe, friendly place to do the whole loop for real.

---

### 20. Code Review Etiquette

#### Why It Matters
Code review catches bugs, but its bigger job is sharing knowledge: after a review, two people understand the change instead of one. Done badly, it's also where teams get bruised. A little etiquette goes a long way.

#### As the Author
- **Make it easy to review:** small PR, clear description, tidy commits, tests included, and run the code yourself first.
- **Don't take comments personally.** Reviewers critique code, not you. "Good catch, fixed in a1b2c3d" is the perfect reply.
- **Push follow-up commits** rather than force-pushing during review, so reviewers can see what changed since they last looked. (If the repo squash-merges, the extra commits disappear at the end anyway.)
- **Resolve or reply to every comment.** If you disagree, explain why, briefly. If it turns into a debate, talk it out live.

#### As the Reviewer
- **Review promptly.** A PR waiting three days blocks a person. Many teams aim for a first look within one working day.
- **Ask, don't command.** "What happens if `speed` is 0 here?" invites a fix; "This is wrong" invites defensiveness.
- **Label your comments' weight.** A common convention: **nit:** (tiny, optional), **suggestion:**, **question:**, and **blocking:** for real problems. Authors then know what has to change before merge.
- **Use GitHub's suggestion blocks** for small fixes; the author can apply them with one click:
  ````markdown
  ```suggestion
  const maxSpeed = 12;
  ```
  ````
- **Approve when it's good enough, not perfect.** Code is never perfect. If the remaining issues are nits, approve and say so.
- **Praise good work.** "Nice, this is much clearer" costs nothing.

#### What to Actually Look For
Correctness first (does it do what it says, including edge cases?), then tests, then security (input handling, secrets, permissions), then readability and naming, and style last. Formatting arguments should be settled by a formatter in CI, not by humans in comments. **AI-written code** deserves exactly the same review as human code, plus a few extra checks; Section 29 covers them.

> [!TIP]
> **The two-pass review:** first read the PR description and skim the whole diff to understand the shape; then go file by file for details. Commenting on line 3 before you know what the PR does leads to comments you'll want to delete.

---

### 21. Merge Strategies and Resolving Conflicts

#### Three Buttons on GitHub
A PR can land on `main` in three ways, and repo admins choose which are allowed (**Settings → General → Pull Requests**):

| Strategy | What lands on `main` | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Create a merge commit** | All the branch's commits plus a merge commit | Complete, honest history; easy to revert a whole PR (`git revert -m 1`) | Busy graph, includes "fix typo" commits |
| **Squash and merge** | One new commit containing the whole PR | Clean, one-commit-per-PR history; messy branch commits vanish | Loses the individual commits; the branch's commits never appear on `main` |
| **Rebase and merge** | Each branch commit replayed on `main`, no merge commit | Linear history that keeps individual commits | Commits get new hashes; every commit should be good on its own |

**Squash and merge** is the most common default for application repos, because it makes `main` read like a list of features and fixes, one per PR. Libraries with carefully crafted commits often prefer rebase or merge commits. Pick one per repo and stick to it.

After a squash merge, delete the branch (GitHub can do it automatically), and locally run `git switch main && git pull`. Git won't think your old branch was merged (the commits are different), so delete it with `git branch -D`.

#### Resolving a Conflict, Step by Step
A conflict happens when two branches change the same lines (or one edits a file the other deleted). Git does everything it can, then stops and marks the spots:

```text
<<<<<<< HEAD
const gravity = 0.5;
||||||| merged common ancestor
const gravity = 0.4;
=======
const gravity = 0.45;
>>>>>>> fix/collision
```

The top part is yours (HEAD), the bottom is theirs, and the middle section is what the line used to be (that's the `zdiff3` style from Section 5, and it's why we turned it on: knowing the original makes the right answer much clearer). Here, both sides increased gravity from 0.4; you have to decide which value is right, or a third one.

1. `git status` lists the files "both modified."
2. Open each one, **edit it to the correct final content**, and delete all the marker lines. Editors like VS Code show "Accept Current / Incoming / Both" buttons; they're shortcuts for the same edit.
3. **Run the code and tests.** A conflict-free merge can still be wrong, and a resolved conflict is code you just wrote.
4. `git add` each fixed file, then `git commit` (for a merge) or `git rebase --continue` (for a rebase).

Shortcuts: `git checkout --ours file` or `--theirs file` takes one side wholesale (useful for generated files and lockfiles, which you then regenerate). During a **rebase**, "ours" and "theirs" are swapped from what you'd expect, because you're replaying your commits onto theirs; read the markers, not the labels. And `git merge --abort` / `git rebase --abort` are always there.

With `rerere.enabled` on (Section 5), Git **re**uses **re**corded **re**solutions: resolve a conflict once and it resolves the same one automatically next time, which is a lifesaver when rebasing a long branch repeatedly.

> **Try It Yourself (6 mins):** Make a conflict on purpose: on `main` change line 1 of a file to "red," commit; on a branch from the previous commit change it to "blue," commit; then `git merge` the branch. Resolve it to "purple," `git add`, `git commit`, and look at `git lg`.

---

### 22. Branching Workflows, Issues and Projects

#### Pick a Workflow (Hint: Keep It Simple)
A **branching workflow** is the team's agreement about which branches exist and how work flows between them.

| Workflow | How it works | Good for |
| :--- | :--- | :--- |
| **GitHub Flow** | `main` is always deployable. Every change is a short-lived branch plus a PR. Merge, then deploy. | Most web apps, games, small teams, and nearly every solo or AI-assisted project |
| **Trunk-based development** | Everyone integrates into `main` (the "trunk") at least daily, through tiny PRs or direct commits; unfinished features hide behind **feature flags** | Fast-moving teams with strong CI |
| **Release branches** | `main` keeps moving; when you ship 2.3, you cut `release/2.3` and only bug fixes go there (often cherry-picked from `main`) | Apps on app stores, libraries and products that support several versions at once |

```mermaid
%%{init: {'gitGraph': {'rotateCommitLabel': false}}}%%
gitGraph
    commit id: "v1.0.0" tag: "v1.0.0"
    branch feature/levels
    commit id: "levels"
    checkout main
    branch fix/audio
    commit id: "audio fix"
    checkout main
    merge fix/audio
    merge feature/levels
    branch release/1.1
    commit id: "1.1 polish" tag: "v1.1.0"
    checkout main
    commit id: "next feature"
```

You may also meet **Git Flow**, an older model with permanent `develop` and `master` branches plus feature, release and hotfix branches. It suits software with scheduled releases, but most teams today find it heavier than they need. Start with GitHub Flow and add release branches only when you actually support two versions at once.

#### Issues: The To-Do List With Memory
**Issues** are GitHub's tracker for bugs, ideas and tasks. Each has a number, labels (`bug`, `good first issue`), assignees, milestones and a discussion thread. Two habits make them powerful:

- **Link work to issues:** a branch named `fix/12-platform-collision` and a PR body with `Fixes #12` connect code to the reason for it, and close the issue on merge.
- **Use issue templates** (`.github/ISSUE_TEMPLATE/bug.yml`) so bug reports arrive with steps to reproduce and a version number.

```bash
gh issue create --title "Player falls through moving platforms" --label bug
gh issue list --label bug
gh issue develop 12 --checkout      # create a linked branch for issue 12 and switch to it
```

#### Projects: The Board
**GitHub Projects** are boards and tables built from issues and PRs across repos, with custom fields (status, priority, iteration, size). They're the lightweight answer to "what's everyone working on?" A three-column board (To do, In progress, Done) is plenty to start.

> **Try It Yourself (4 mins):** In a sandbox repo, `gh issue create` a fake bug, then `gh issue develop <number> --checkout`, commit a change with `Fixes #<number>` in the message, push, and `gh pr create --fill`. Merge it on GitHub and watch the issue close itself.

---

### 23. Guardrails: Branch Protection, Rulesets, CODEOWNERS and Required Checks

#### Why It Matters
On a team, "please don't push straight to `main`" works until the day it doesn't. GitHub can enforce the rules instead.

#### Rulesets (and Classic Branch Protection)
**Rulesets** (**Settings → Rules → Rulesets**) are GitHub's current way to protect branches and tags; the older **branch protection rules** still work and do much the same job. A sensible ruleset for `main`:

- **Require a pull request before merging**, with at least **1 approval**, and **dismiss stale approvals** when new commits are pushed.
- **Require status checks to pass** (pick your CI jobs, Section 24), and require the branch to be up to date.
- **Require conversation resolution** so review comments can't be ignored.
- **Block force pushes** and **restrict deletions**.
- Optionally: **require signed commits** (Section 6) and **require linear history** (forces squash or rebase merges).

Rulesets can target many branches by pattern (`release/*`), protect tags (`v*`, so nobody can move a release tag), and list who may bypass them. They can be set for one repo or across a whole organization.

> [!NOTE]
> **Plan limits:** branch protection and rulesets are available on public repos for free accounts; on private repos they require a paid plan (Pro, Team or Enterprise). Check GitHub's current pricing page if a setting appears grayed out.

#### CODEOWNERS
A `CODEOWNERS` file (in `.github/`, the repo root, or `docs/`) says who owns which paths. GitHub automatically requests reviews from the owners, and a ruleset can **require code owner review**:

```text
# .github/CODEOWNERS  (last matching pattern wins)
*                 @sam-example
/src/audio/       @alex-example
/.github/         @sam-example @alex-example
*.md              @sam-example
```

#### Required Checks
A **required check** is a CI job (or app) whose result must be green before the merge button lights up. This is how "the tests must pass" stops being a promise and becomes a rule. The check names come from your workflow's job names, so keep them stable.

> **Try It Yourself (5 mins):** On a public sandbox repo, create a ruleset for `main` that requires a pull request and blocks force pushes. Then try `git push` directly to `main` and read GitHub's refusal.

---

### 24. GitHub Actions CI Basics (and Dependabot)

#### Why It Matters
**Continuous integration (CI)** means every push and PR is automatically built and tested on a clean machine. It catches "works on my machine" bugs, enforces formatting, and feeds the required checks from Section 23. **GitHub Actions** is GitHub's built-in automation: you write a **workflow** in YAML, and GitHub runs it on hosted Linux, Windows or macOS **runners**.

#### A First Workflow
```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
```

The vocabulary: a **workflow** is triggered by **events** (`on:` push, pull_request, a schedule, a tag, a manual button via `workflow_dispatch`). It contains **jobs**, which run in parallel on separate runners unless one `needs:` another. Each job has **steps**: either shell commands (`run:`) or reusable **actions** (`uses:`) from the marketplace. The `permissions:` block limits what the workflow's automatic `GITHUB_TOKEN` can do; start with read-only and grant more per job.

Watch it from the terminal with `gh run list` and `gh run watch`, and read a failure with `gh run view --log-failed`.

#### Matrix Builds
Test across versions or operating systems with one job definition:

```yaml
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
```

#### Costs and Safety
Actions minutes are free for public repos on GitHub-hosted standard runners; private repos get a monthly free allowance that depends on your plan, and macOS and Windows runners cost more per minute than Linux ones (check the current billing docs). Two security habits: **pin third-party actions** to a full commit hash (not just a tag) for anything sensitive, and be careful with the `pull_request_target` trigger, which runs with secrets on code from forks. *(The Pro Enough Guide to DevSecOps goes much deeper on pipelines and supply-chain security.)*

#### Dependabot: Automatic Dependency Updates
**Dependabot** opens PRs that bump your dependencies, and its **security updates** open PRs when a dependency has a known vulnerability. Turn alerts and security updates on under **Settings → Code security**, and schedule version updates with a file:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    groups:
      minor-and-patch:
        update-types: [minor, patch]
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

Grouping bundles small updates into one PR instead of twelve. CI runs on each Dependabot PR, so a green check plus a glance at the changelog is usually enough to merge.

> **Try It Yourself (8 mins):** Add the CI workflow above to a sandbox Node project (or replace the steps with `- run: echo "hello from CI"`), push, and run `gh run watch`. Then break a test on a branch, open a PR, and watch the red X appear.

---

### 25. Secrets in Repos (and What to Do When One Leaks)

#### Why It Matters
API keys, passwords, tokens and private keys in a repo are the most common, most expensive Git mistake. Bots scan public GitHub for fresh secrets constantly; a leaked cloud key can be abused within minutes. And remember Section 4: once something is committed, it lives in history even after you delete the file.

#### Keep Them Out in the First Place
- **Environment variables and `.env` files**, with `.env` in `.gitignore` and a committed `.env.example` that lists variable names with fake values.
- **A secrets manager** for anything serious: your password manager's CLI, a cloud secret store, or **GitHub Actions secrets** (`gh secret set API_KEY`) for CI, read as `${{ secrets.API_KEY }}`.
- **Secret scanning and push protection.** GitHub scans for known secret formats and, with **push protection**, blocks a push that contains one. Push protection is on by default for pushes to public repos; for private repos, check **Settings → Code security** (availability there depends on your plan).
- **A local scanner** such as **gitleaks** or **trufflehog** in a pre-commit hook or CI job, for formats GitHub doesn't know.

#### The Leak Playbook: Rotate First
If a secret was ever committed (even for one minute, even in a private repo, even if you deleted it in the next commit), assume it is compromised.

```mermaid
flowchart TD
    A["Secret committed"] --> B["1. Revoke and rotate it NOW"]
    B --> C["2. Check logs, store new secret safely"]
    C --> E{"Pushed or shared?"}
    E -- "No" --> F["Amend or reset the commit"]
    E -- "Yes" --> G["3. Rewrite history with git filter-repo"]
    G --> H["4. Force-push, everyone re-clones"]
```

**Rotation is step one because history rewriting can't recall copies** that are already in other people's clones, forks, CI logs or a scraper's database. Once the key is dead, the leak is mostly harmless and cleanup is just tidiness.

**Not pushed yet?** If the secret is only in your *latest* commit, run `git reset HEAD~1` (default `--mixed`, *not* `--soft`, so the secret doesn't stay staged in the index!), remove or ignore the secret, re-stage the clean files, and recommit—then check `git show HEAD` to confirm it's gone. If it was committed several unpushed commits ago, edit or drop it with `git rebase -i` (Section 11) or `git filter-repo` below.

**Pushed?** Rewrite history with **git filter-repo**, the tool the Git project itself recommends over the old `git filter-branch`:

```bash
brew install git-filter-repo          # or: pip install git-filter-repo / your distro's package
git clone git@github.com:sam-example/comet-dodge.git comet-clean   # a FRESH clone
cd comet-clean
# Remove a file from every commit:
git filter-repo --invert-paths --path config/secrets.json
# Or replace the secret text everywhere (one rule per line; this key is FAKE):
echo 'sk_test_FAKE0123456789abcdef==>REMOVED' > ../replacements.txt
git filter-repo --replace-text ../replacements.txt
# filter-repo deliberately removes "origin" so you can't push by accident. Add it back:
git remote add origin git@github.com:sam-example/comet-dodge.git
git push --force --all && git push --force --tags
```

filter-repo insists on a fresh clone so it can't wreck work you haven't pushed, and on a fresh clone it turns every remote branch into a local one, so `--all` pushes them all. You'll need to lift any ruleset that blocks force pushes for the moment. Then everyone deletes their old clones and clones fresh, or they'll push the secret right back. Forks and open PRs keep their own copies of old commits; for those and for cached commit views, contact GitHub Support.

> [!WARNING]
> **Rewriting history is a team event.** It changes every hash after the bad commit, breaks everyone's local branches, and invalidates open PRs. Rotate the secret first, then decide whether the rewrite is worth it. For a key that is already revoked in a private repo, many teams simply leave history alone.

---

### 26. Monorepos vs. Submodules (and Subtrees)

#### The Question
Your game has a client, a score server and a shared library. One repo or three?

#### Monorepo: Everything in One Repo
A **monorepo** holds several projects in one repository (`/client`, `/server`, `/shared`). Big tech companies famously do this at enormous scale.

- **Pros:** one PR can change the library and both users of it atomically; one place for issues, CI and history; no version juggling.
- **Cons:** the repo grows large; CI needs to be smart about building only what changed (GitHub Actions' `paths:` filter helps); permissions are coarser.
- **Tools for size:** `git sparse-checkout set client shared` checks out only the folders you need, and partial clone (`git clone --filter=blob:none`) skips downloading old file contents until you need them.

#### Submodules: A Repo Inside a Repo
A **submodule** pins another repository at a specific commit inside yours:

```bash
git submodule add https://github.com/someorg/physics-lib.git libs/physics
git commit -m "Add physics-lib as a submodule"
# Someone cloning your repo:
git clone --recurse-submodules git@github.com:sam-example/comet-dodge.git
# Or after a plain clone:
git submodule update --init --recursive
# Move the submodule to the library's newest commit:
git submodule update --remote libs/physics && git commit -am "Bump physics-lib"
```

Your repo stores only a pointer (the commit hash) plus a `.gitmodules` file. That precision is the point, and also the pain: people forget `--recurse-submodules`, end up with empty folders, or commit changes inside the submodule in detached HEAD and lose track of them.

#### Subtree: Copy It In, Keep the Link
`git subtree` merges another repo's contents into a folder of yours, history and all. Users of your repo don't need to know it's there. Pulling updates (`git subtree pull --prefix libs/physics <url> main --squash`) is a bit wordy, but nothing special is needed to clone.

#### Pro Enough Advice
For your own projects that change together, **use one repo**. For third-party code, prefer your language's **package manager** (npm, Cargo, pip, Swift Package Manager). Reach for submodules when you truly need to pin someone else's repo that has no package, or share one internal repo across several products, and write the clone command in your README.

---

## Part 4: The AI Creator

More and more people build things by *directing* AI coding agents: "add a pause menu," "port this shader to Metal," "make the website's gallery load faster," "turn these notes into a formatted guide." The agent edits dozens of files in a minute. That's thrilling, and it changes what you need from Git. You're no longer mostly the author of changes; you're the **editor, reviewer and publisher** of them. Git becomes your undo button, your parallel workspace, your review tool and your release pipeline.

This part is written for that person, whether you're a student shipping a game with Claude Code or an engineer running three agents at once. The tools are all from Parts 1–3; what's new is how you combine them.

### 27. Git as the Safety Net: Checkpoint Commits

#### Why It Matters
An agent can make a brilliant change and a terrible one in the same minute, and it can touch files you didn't expect. Without Git, "undo what the AI just did" means hoping its own memory of the change is accurate. With Git, undo is one command, every time.

#### The Rhythm: Commit Before, Commit After
1. **Start clean.** Before you hand a task to an agent, `git status` should say "nothing to commit." If it doesn't, commit or stash first. Now there's a known-good point to return to.
2. **Let the agent work.**
3. **Look at what changed** (`git status`, `git diff --stat`, then the real diff; Section 29).
4. **Keep it or throw it away.** Good: commit it with a clear message. Bad: one command puts everything back.

```bash
git status                              # clean? good.
# ...agent works...
git diff --stat                         # which files, how many lines
git add -p && git commit -m "Add pause menu (agent), tuned button sizes"
# Or, if it went badly:
git restore . && git clean -nd          # undo tracked edits; preview new files to delete
git clean -fd                           # delete the new files after checking the preview
```

#### Small Checkpoints Beat Big Ones
Ask agents for one change at a time, and commit after each one that works. Ten small commits ("add pause state," "draw pause overlay," "wire Esc key") mean that when step 7 breaks something, you can `git revert` just step 7, or `git bisect` (Section 16) to find which step did it. One giant "agent did everything" commit gives you only all or nothing.

Many agents can commit for you, and it's worth asking them to: "commit after each working step with a descriptive message" in your instructions file (Section 30) turns the agent into a disciplined checkpointer. Some tools also keep their own internal checkpoints you can rewind; those are handy for the last few minutes, but **Git is the durable record**, it works across tools, and it's the one you can push.

#### Mark AI-Assisted Commits
Many people add a trailer so history shows which changes an agent wrote:

```text
Add pause menu with resume and quit

Co-authored-by: Claude <noreply@anthropic.com>
```

Your team or project may have its own convention. The point is honesty: a reviewer six months from now benefits from knowing how a change was made.

> [!TIP]
> **"Undo the last thing the agent did" should never be a question for the agent.** It should be `git diff` and then `git restore` or `git revert`, which you control and which can't misremember.

> **Try It Yourself (5 mins):** In a sandbox project, commit everything, then ask your AI tool to make a sweeping change (rename a function everywhere, say). Run `git diff --stat`, read one file's diff, then throw the whole thing away with `git restore .` and confirm `git status` is clean.

---

### 28. One Branch (or Worktree) per Agent Task

#### Why It Matters
Once agents are fast, *you* become the bottleneck, and the natural next step is running two or three at once: one fixing a bug, one building a feature, one writing docs. If they all edit the same folder, they trample each other's files and your checkpoints become meaningless. The fix is isolation: **one branch per task**, and for parallel work, **one worktree per agent**.

#### Branches First
Even with a single agent, give each task its own branch: `agent/pause-menu`, `agent/fix-audio-focus`. Then `main` stays known-good, every task can be reviewed as a PR (Section 29), and abandoning a bad attempt is `git branch -D`.

#### Worktrees: Several Checkouts, One Repo
A normal repo has one working tree, so it can only have one branch checked out at a time. `git worktree` adds more working trees, each in its own folder with its own branch, all sharing one `.git` database (so no extra clone, and commits made in one are instantly visible from the others).

```bash
cd ~/code/comet-dodge                                    # main checkout, on main
git worktree add ../comet-pause -b agent/pause-menu      # new folder + new branch
git worktree add ../comet-audio -b agent/audio-focus
git worktree list
```
```text
/Users/sam/code/comet-dodge   a1b2c3d [main]
/Users/sam/code/comet-pause   a1b2c3d [agent/pause-menu]
/Users/sam/code/comet-audio   a1b2c3d [agent/audio-focus]
```

Now start one agent session in each folder. They can't touch each other's files, each commits to its own branch, and you review and merge each one when it's done.

```mermaid
flowchart TD
    R["One repo (.git database)"] --> M["comet-dodge/ on main (you review and merge here)"]
    R --> A["comet-pause/ on agent/pause-menu"]
    R --> B["comet-audio/ on agent/audio-focus"]
    R --> C["comet-docs/ on agent/docs"]
    A1["Agent 1"] --> A
    B1["Agent 2"] --> B
    C1["Agent 3"] --> C
    A --> P["PR into main"]
    B --> P
    C --> P
```

Cleaning up after a task lands:

```bash
git worktree remove ../comet-pause      # refuses if there are uncommitted changes
git branch -d agent/pause-menu
git worktree prune                      # tidy records of folders you deleted by hand
```

Things to know:

- **A branch can be checked out in only one worktree at a time.** That's a feature: two agents can't share a branch by accident.
- **Ignored files don't come along.** Each new worktree is a fresh checkout, so `.env`, `node_modules` and build caches aren't there. Re-run your install step, and copy only the local config the task really needs.
- **Ports and shared resources still collide.** Two dev servers on port 8080 is a problem worktrees can't solve; give each one its own port.
- **Tools are catching up.** Recent versions of Claude Code can create a worktree for a session for you (`claude --worktree <name>`), and several agent apps make one per session automatically. Under the hood it's the same `git worktree` you just used.

#### Merging Parallel Work
Merge finished branches one at a time through PRs. After each merge, the remaining branches may need `git rebase main` (or just ask the agent in that worktree to rebase and fix conflicts, then review the result). Tasks that touch different files merge cleanly; two agents both "refactoring the player code" will conflict, so split work along file boundaries when you plan it.

> **Try It Yourself (5 mins):** In any repo, `git worktree add ../wt-test -b wt-test`, `cd ../wt-test`, commit a change, `cd` back and run `git log --oneline wt-test -1`. The commit is already visible. Then `git worktree remove ../wt-test` and `git branch -D wt-test`.

---

### 29. Reviewing AI Diffs (and Getting a Second Opinion)

#### Why It Matters
Agents write plausible code very quickly. Plausible isn't the same as correct, and the volume can tempt you to skim. Your review is the quality gate: the agent proposes, you decide.

#### How to Read an Agent's Diff
Start wide, then zoom in:

```bash
git diff --stat main...agent/pause-menu        # which files changed, and how much
git diff main...agent/pause-menu -- src/       # the code itself
git diff --word-diff                           # word-level changes (great for docs and prose)
git log --oneline main..agent/pause-menu       # the agent's commit trail
```

(The three dots in `main...branch` mean "changes on the branch since it split from main," which ignores anything that landed on `main` meanwhile.) A PR page, `gh pr diff`, or a GUI diff tool works just as well; use whatever lets you actually read.

**The AI-specific checklist:**

- **Scope creep:** did it change files unrelated to the task? Reformat a whole file? "Clean up" code you didn't ask about? Ask for those to be reverted; they hide the real change and cause conflicts.
- **Deleted or weakened tests:** an agent told "make the tests pass" sometimes edits the tests. Check every change under `test/`.
- **Invented APIs and packages:** a function or library that doesn't exist, or a dependency added with a name that's close to a real one. Check new entries in `package.json`, `Cargo.toml` and friends.
- **Secrets and personal data:** keys pasted into code, real emails or paths in examples, `.env` contents in a log.
- **Big binaries and generated junk:** build output, caches, or a 200 MB asset committed by accident (Section 31).
- **Silent behavior changes:** changed defaults, swallowed errors (`catch {}`), removed checks.
- **Run it.** Build it, play it, open the page. Reading a diff can't tell you a button is off-screen.

#### A Second Model as Reviewer
A powerful habit: have a *different* AI review the change before you merge, ideally from a fresh session that didn't write it and so has no attachment to its choices. Options include:

- **On the PR:** GitHub's Copilot code review, the Claude Code GitHub integration, and other review bots can be requested as reviewers and leave line comments like a human would.
- **Locally:** open a fresh agent session and ask it to review the branch: *"Review `git diff main...agent/pause-menu` for bugs, missing edge cases and anything unrelated to adding a pause menu. Don't change files; list findings with file and line."*
- **Cross-model:** if one model wrote it, have another family of model review it. Different models make different mistakes.

Treat AI review like a sharp but junior colleague's comments: often right, occasionally confidently wrong, never the final word. **You** approve the merge.

> [!IMPORTANT]
> **Never merge a diff you haven't read, no matter who or what wrote it.** If a change is too big to read, it's too big. Ask for it in smaller pieces (Section 27).

> **Try It Yourself (10 mins):** Ask an agent to make a small feature on a branch. Before reading it yourself, ask a second session (or a different model) to review the diff. Then do your own review with the checklist above. Did the AI reviewer catch anything you missed, or flag something that wasn't actually a problem?

---

### 30. Instructions and Boundaries: `AGENTS.md`, `CLAUDE.md` and Keeping Secrets Out of Reach

#### Instruction Files: Onboarding for Agents
Agents start every session knowing nothing about your project's conventions. An **instruction file** committed to the repo fixes that. Two names are common:

- **`AGENTS.md`**: a plain-Markdown convention read by many coding agents and tools.
- **`CLAUDE.md`**: the file Claude Code reads at the start of a session (it can also import other files, so some projects keep the real content in `AGENTS.md` and point to it).

Think of it as the README *for the agent*: how to build and test, what the rules are, and what not to touch.

```markdown
# AGENTS.md — Comet Dodge

## Build and test
- Install: `npm ci`  ·  Dev server: `npm run dev` (port 5173)  ·  Tests: `npm test`
- Run `npm run lint && npm test` before every commit.

## Git rules
- Work on a branch named `agent/<task>`; never commit to `main`.
- Commit after each working step, with an imperative subject line under 60 characters.
- Never force-push, rewrite history, or delete branches.
- Never commit files over 5 MB; audio and models go through Git LFS (see .gitattributes).

## Project rules
- Game code in `src/`, assets in `assets/`, levels are JSON in `levels/`.
- Don't reformat files you aren't otherwise changing.
- Never read or print `.env`; ask the human for any credential.
```

Commit it, review changes to it like code, and keep it short; a focused one-page file gets followed better than a sprawling one. Instruction files can live in subfolders too, with rules that apply only there.

#### Keep Secrets Out of Reach
An agent with shell access can read any file your user can read, and anything it reads may end up in a log, a commit, a PR description or the model provider's servers. Plan accordingly:

- **Don't keep secrets in the repo folder at all** if you can avoid it. Use your OS keychain, a password manager CLI, or environment variables injected at run time. If you must have a `.env`, keep it ignored and tell the agent not to read it.
- **Use your agent's permission settings** to deny reading secret files and to require approval for commands like `git push`, `gh` and anything that deploys. Claude Code, for example, has allow/deny rules in its settings file; other agents have similar controls.
- **Scope the tokens agents can use.** A fine-grained GitHub token limited to one repo with only the permissions a task needs is far safer than your all-powerful login.
- **Keep push protection and a secret scanner on** (Section 25) as a backstop for the day an agent pastes a key into a test fixture.
- **Treat untrusted content as untrusted.** An issue, web page or file can contain text written to steer an agent. Don't let an agent act on instructions it found in data without you checking them.

> [!CAUTION]
> **Instruction files are public in public repos.** Never put credentials, internal hostnames or personal details in `AGENTS.md` or `CLAUDE.md`. Put "ask the human for the API key" there instead of the key.

---

### 31. Big Binary Assets: Git LFS, `.gitattributes`, and What Not to Commit

#### Why It Matters
Git was designed for text. It stores every version of every file forever, and it can't usefully diff or merge a WAV, a texture or a 3D model. Commit a 40 MB music track and change it ten times, and every clone now downloads 400 MB of history. GitHub also warns on files over 50 MB and rejects files over 100 MB outright. Games, apps, screensavers and media-heavy websites hit this fast.

#### Git LFS: Pointers in Git, Files Elsewhere
**Git Large File Storage (LFS)** replaces big files in your commits with tiny text pointers, and stores the real content on the LFS server (GitHub provides one). Clones download only the versions they check out.

```bash
git lfs install                         # once per machine
git lfs track "*.wav" "*.ogg" "*.mp3"   # audio
git lfs track "*.fbx" "*.glb" "*.blend" # 3D models and scenes
git lfs track "*.psd" "*.exr"           # big textures and source art
git add .gitattributes                  # the tracking rules live here; commit them
git add assets/ && git commit -m "Add music and models via LFS"
git lfs ls-files                        # what's in LFS?
```

Notes:

- **Track before you add.** Files committed before you ran `git lfs track` stay in regular Git history. `git lfs migrate import --include="*.wav" --everything` can convert them, but it rewrites history (team event, Section 25).
- **LFS has quotas.** GitHub includes some free LFS storage and bandwidth, and charges beyond that; check your billing page before committing gigabytes. Big game studios often use dedicated tools (Perforce is common for huge art repos) for exactly this reason.
- **Binary files can't be merged.** If two people edit the same `.blend` file, one of them loses. `git lfs lock assets/ship.blend` lets a team take turns (mark lockable types with `lockable` in `.gitattributes`).

#### `.gitattributes`: Per-File Rules
`.gitattributes` tells Git how to treat paths. Besides LFS, it's where line endings and diff behavior belong:

```gitattributes
# Normalize text line endings for everyone (see Section 40)
* text=auto
*.sh  text eol=lf
*.bat text eol=crlf

# Binary: never touch line endings, never try to diff as text
*.png binary
*.jpg binary

# Big assets in LFS (lockable so artists can take turns)
*.wav  filter=lfs diff=lfs merge=lfs -text
*.blend filter=lfs diff=lfs merge=lfs -text lockable

# Generated files: collapse them in GitHub diffs
package-lock.json linguist-generated=true
```

#### Release Artifacts vs. Committed Binaries
Here's the rule that saves the most pain: **commit sources, not outputs.** The `.app`, `.exe`, `.ipa`, `.zip`, `dist/` folder and minified bundle are things your build *produces*. Committing them bloats history forever, causes nonsense conflicts, and makes it unclear which source made which binary. Instead:

| Thing | Where it belongs |
| :--- | :--- |
| Source code, level files, shaders, small icons | Git |
| Source art, audio, models you edit | Git LFS (or a dedicated asset store) |
| Build outputs (installers, zips, app bundles) | **GitHub Releases**, attached to a tag (Section 32) |
| Temporary CI builds for testing | Actions **artifacts** (kept for a limited time) |
| Website build output | Deployed by Actions to **Pages** or your host, not committed |
| Dependencies (`node_modules`, `Pods`, `target/`) | Re-created by the package manager; ignored |

> **Try It Yourself (5 mins):** Install LFS (`brew install git-lfs`, `sudo apt install git-lfs`, or the Git for Windows installer already has it), run `git lfs install`, track `*.wav` in a sandbox repo, commit a small WAV file, and run `git show HEAD:<path-to-file.wav>`. You'll see the 3-line pointer, not the audio.

---

### 32. Shipping: Tags, Releases, Pages and Actions

#### Why It Matters
For an AI creator, "done" means someone else can play the game, install the app or read the site. GitHub can turn a tag into downloads and a push into a live website, automatically, so shipping becomes one command you trust.

#### Tags for App Versions
Pick a versioning scheme (SemVer, Section 13) and tag every release from `main`: `v1.4.0`. If your platform has a separate build number (App Store and TestFlight builds, Android `versionCode`), let CI or a script set it, and keep the marketing version in the tag. The tag is how you answer "which code is in the build people are running?"

#### A Release Workflow
This workflow runs when you push a tag that starts with `v`, builds the project, and creates a GitHub Release with the build attached:

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ["v*"]

permissions:
  contents: write          # needed to create the release

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
      - run: npm ci && npm run build
      - run: cd dist && zip -r ../comet-dodge-web.zip .
      - run: gh release create "$GITHUB_REF_NAME" comet-dodge-web.zip --generate-notes
        env:
          GH_TOKEN: ${{ github.token }}
```

Shipping is then:

```bash
git switch main && git pull
git tag -a v1.0.0 -m "Comet Dodge 1.0"
git push origin v1.0.0          # the workflow takes it from here
```

Native apps follow the same pattern with a macOS or Windows runner and signing secrets stored as Actions secrets; the details belong to each platform's toolchain.

#### GitHub Pages: A Website From Your Repo
**Pages** hosts static websites (HTML, CSS, JS, images) straight from a repo, at `https://<user>.github.io/<repo>/`, or on your own domain. It's perfect for a game's web build, a portfolio, or project docs. Turn it on in **Settings → Pages** and pick **GitHub Actions** as the source, then deploy with the official actions:

```yaml
# .github/workflows/pages.yml
name: Deploy site
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
      - run: npm ci && npm run build
      - uses: actions/upload-pages-artifact@v5
        with:
          path: dist
      - id: deployment
        uses: actions/deploy-pages@v5
```

Every merge to `main` now redeploys the site. Pages is free for public repos; for a private repo it needs a paid plan, and the published site is public either way unless you're on an enterprise plan with access control. Sites with server code or a database need a different host (Cloudflare Pages, Netlify, Vercel or your own server), but the Git workflow is the same: push, CI builds, CI deploys.

```mermaid
flowchart LR
    A["Agent branch"] --> B["PR + review"]
    B --> C["Merge to main"]
    C --> D["Actions: CI tests"]
    C --> E["Actions: deploy Pages site"]
    C --> F["git tag v1.0.0"]
    F --> G["Actions: build"]
    G --> H["GitHub Release with downloads"]
```

> **Try It Yourself (10 mins):** Make a public sandbox repo with a single `index.html` ("Hello from Pages"). In **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and wait a minute. Visit `https://<you>.github.io/<repo>/`. That's the simplest possible Pages site; switch to the Actions workflow above when you have a build step.

---

### 33. Public or Private? Picking a License

#### Visibility
- **Private** repos are visible only to you and the people or apps you grant access. Good for work in progress, client work, anything with business logic you don't want to share, and anything you aren't sure about yet. You can make a repo public later.
- **Public** repos are visible to the world, indexed by search engines, cloned by bots, and may be used by others in ways you can't control. Good for portfolios, open-source tools, learning projects and documentation you want people to find.

**Before flipping private to public**, review the *entire history*, not just the latest files: an old commit with a key or a client's name is now public too. Scan it (`gitleaks detect` runs over full history), and if there's anything sensitive, either rewrite history (Section 25) or publish a fresh repo with a single initial commit.

#### Licenses: What Others May Do With Your Work
A public repo with **no license** is "all rights reserved" by default: people can look, but they have no legal permission to copy, modify or redistribute. If you want others to use your work, pick a license and commit it as `LICENSE`:

| License | In one line | Common for |
| :--- | :--- | :--- |
| **MIT** | Do anything, keep the copyright notice, no warranty | Small tools, libraries, game code you're happy to share |
| **Apache 2.0** | Like MIT plus an explicit patent grant and notice rules | Larger projects and company open source |
| **GPL-3.0** | Share-alike for code: distributed changes must stay open under GPL | Projects that want derivatives to stay open |
| **CC BY-SA 4.0** | For *content* (docs, guides, art): reuse with credit, share adaptations alike | Documentation, tutorials, this guide |
| **CC BY 4.0 / CC0** | Credit only / no conditions at all | Assets and data you want widely reused |

Creative Commons licenses are designed for content, not software; use a software license for code. A repo can hold both, for example MIT for the game's code and CC BY-SA for its manual, as long as you say which applies to what in the README. `gh repo create my-tool --public --license mit` adds a license when creating a new repo, and **choosealicense.com** (run by GitHub) explains the options in plain English. *(This is a practical overview, not legal advice; for anything commercial, ask someone qualified.)*

> [!NOTE]
> **AI-generated code and assets:** the legal picture around ownership and licensing of AI output is still evolving and differs by country. Keep track of what was generated, check your AI tool's terms, and be careful with assets that might imitate someone else's work.

---

### 34. Many Machines, One Project: Staying in Sync

#### The Problem
A desktop, a laptop, maybe a cloud dev box where agents run overnight. Each has a clone. Without a routine, you'll eventually edit on the laptop, forget to push, edit the same file on the desktop, and spend your morning untangling it.

#### The Routine
```bash
# Starting a session on any machine:
git switch main
git pull --rebase                 # get everything from the other machines first
git status                        # clean? good.

# Ending a session:
git add -p && git commit          # (or a WIP commit on a branch)
git push                          # the next machine can now see it
```

**Pull first, push last.** That's the whole trick. With `pull.rebase true` and `rebase.autoStash true` from Section 5, `git pull` is already the rebase version. If you forgot to pull and your push is rejected, it's the non-fast-forward case from Section 18: `git pull --rebase`, fix any conflicts, push.

#### Tips for the Multi-Machine Life
- **Push WIP branches, not stashes.** Stashes don't travel; a `wip/` branch does (Section 12).
- **Keep machine-specific settings out of the repo** (`.gitignore`, or `.local` config files), and make the repo work from any path.
- **Same Git identity, separate keys.** Give each machine its own SSH key (named after the machine), so you can revoke one lost laptop without touching the others.
- **Agents on a remote box** should work on their own branches (Section 28) and push them; you pull and review from wherever you are.
- **Check before switching machines:** `git status -sb` shows `[ahead N]` if you haven't pushed; `git log --branches --not --remotes --oneline` lists every local commit not on any remote.
- **Big assets:** with LFS, `git lfs pull` fetches the files for the current checkout if a machine has only the pointers.

> **Try It Yourself (3 mins):** Add this alias and run it before you close the laptop each day: `git config --global alias.unpushed "log --branches --not --remotes --oneline"`. If `git unpushed` prints anything, push it.

---

## Part 5: One Project, Start to Finish

Time to put it all together. Over five short "days," we'll follow **Comet Dodge**, a tiny browser game (dodge falling comets, survive as long as you can), from an empty folder to a tagged, downloadable, playable release. Sam owns the repo. Alex, a classmate, contributes a feature through a pull request. An AI agent builds another feature on its own branch in a worktree. Each section starts with the **situation**, shows the commands and **what you'll see**, and points back to the sections where each tool was introduced.

*(Outputs are trimmed examples; your hashes, dates and names will differ.)*

### 35. Day 1: From `git init` to a Private Repo

**The situation:** Sam has a working prototype in a folder: `index.html`, `src/game.js`, a `package.json` for the build tool, and a `node_modules/` folder full of dependencies. Nothing is in Git yet.

```bash
cd ~/code/comet-dodge
git init                                   # Section 7
```

Before the first `git add`, set up what *not* to commit (Section 9) and how to treat files (Section 31):

```bash
cat > .gitignore <<'IGN'
node_modules/
dist/
.env
.DS_Store
*.log
IGN
cat > .gitattributes <<'ATTR'
* text=auto
*.png binary
*.ogg filter=lfs diff=lfs merge=lfs -text
ATTR
git lfs install
git status -s
```
```text
?? .gitattributes
?? .gitignore
?? index.html
?? package-lock.json
?? package.json
?? src/
```

`node_modules/` is missing from the list, exactly as intended. Now the first commits, small and separate (Section 7):

```bash
git add .gitignore .gitattributes && git commit -m "Add ignore and attribute rules"
git add package.json package-lock.json && git commit -m "Add build tooling"
git add index.html src/ && git commit -m "Add playable prototype"
git log --oneline
```
```text
c3d4e5f (HEAD -> main) Add playable prototype
b2c3d4e Add build tooling
a1b2c3d Add ignore and attribute rules
```

Back it up and add the agent instructions (Sections 17 and 30):

```bash
gh repo create comet-dodge --private --source . --push
# write AGENTS.md (build/test commands, branch rules, "never read .env")
git add AGENTS.md && git commit -m "Add agent instructions" && git push
```

Finally, Sam adds the CI workflow from Section 24 as `.github/workflows/ci.yml`, commits and pushes it, and watches the first run go green with `gh run watch`. **Day 1 result:** a private, backed-up repo with clean history, ignore rules, CI and agent instructions. Five commits, twenty minutes.

---

### 36. Day 2: A Feature Branch, a Rescue, and a Tidy-Up

**The situation:** Sam wants a high-score table. It's a few hours of work, so it gets a branch (Section 10).

```bash
git switch -c feature/high-scores
# ...work, then commit in small steps...
git commit -am "Store best score in localStorage"
git commit -am "wip"
git commit -am "Show high score on game-over screen"
git commit -am "fix typo"
```

Then a classic mistake. Sam means to undo only some unstaged experiments, but runs `git reset --hard HEAD~2` and two commits vanish from `git log`. Deep breath; Section 15:

```bash
git reflog -5
```
```text
e5f6a7b HEAD@{0}: reset: moving to HEAD~2
9a8b7c6 HEAD@{1}: commit: fix typo
...
```
```bash
git reset --hard 9a8b7c6      # back to just before the mistake
```

All four commits are back. Before sharing the branch, Sam cleans it up with an interactive rebase (Section 11), folding "wip" and "fix typo" into the commits they belong to:

```bash
git rebase -i main
```
```text
pick 1111111 Store best score in localStorage
fixup 2222222 wip
pick 3333333 Show high score on game-over screen
fixup 4444444 fix typo
```

Two clean commits remain. Sam pushes the branch, opens a PR for the record, sees CI pass, and merges it with **Squash and merge** (Section 21):

```bash
git push
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main && git pull
```

**Day 2 result:** a feature on `main`, a scary moment undone in ten seconds, and a history that reads like a changelog.

---

### 37. Day 3: Alex's Pull Request (and a Merge Conflict)

**The situation:** Sam invites Alex as a collaborator (**Settings → Collaborators**, or `gh api -X PUT repos/sam-example/comet-dodge/collaborators/alex-example`), and turns on a ruleset for `main`: require a PR with one approval, require the CI check, block force pushes (Section 23). Alex adds sound effects.

On Alex's machine:

```bash
git lfs install                                   # once per machine, BEFORE cloning (or run `git lfs pull` after)
gh repo clone sam-example/comet-dodge && cd comet-dodge
git switch -c feature/sound-effects
mkdir -p assets/sfx && cp ~/sfx/*.ogg assets/sfx/ # tracked by LFS via .gitattributes
# ...edit src/game.js to play sounds...
git add assets/sfx src/game.js
git commit -m "Add explosion and pickup sound effects"
git push
gh pr create --title "Add sound effects" --body "Plays sfx on collision and pickup. Mute with M." --reviewer sam-example
```

Meanwhile Sam merged a change that also edited the collision function in `src/game.js`. GitHub marks Alex's PR **"This branch has conflicts that must be resolved."** Alex updates the branch by rebasing on the latest `main` (Section 11; it's Alex's own branch, so rewriting it is fine):

```bash
git fetch
git rebase origin/main
```
```text
CONFLICT (content): Merge conflict in src/game.js
error: could not apply 7c8d9e0... Add explosion and pickup sound effects
```

Alex opens `src/game.js`, reads the three-part conflict (Section 21), and keeps *both* intentions: Sam's new hit-box check and Alex's sound call.

```javascript
if (hitTest(player, comet, HITBOX_MARGIN)) {   // Sam's change
  sfx.play("explosion");                       // Alex's change
  endGame();
}
```

```bash
npm test                                # resolved code is new code: test it
git add src/game.js
git rebase --continue
git push --force-with-lease             # safe force-push of Alex's own branch
```

Sam reviews on GitHub (Section 20): one **question:** comment ("Should sounds respect a mute setting saved between sessions?"), one **nit:** about a variable name, and an approval with a note that the mute setting can be a follow-up issue. Alex fixes the nit in a new commit; CI goes green; Sam squash-merges.

```mermaid
sequenceDiagram
    participant A as Alex
    participant GH as GitHub
    participant S as Sam
    A->>GH: push feature/sound-effects, open PR
    GH-->>A: conflicts with main
    A->>A: rebase on origin/main, resolve, test
    A->>GH: push --force-with-lease
    S->>GH: review: question + nit, approve
    A->>GH: push nit fix
    S->>GH: squash and merge
```

**Day 3 result:** a teammate's feature landed through a protected branch, with a real conflict resolved calmly and a follow-up issue (`gh issue create --title "Persist mute setting"`) so nothing was forgotten.

---

### 38. Day 4: An AI Agent Builds a Pause Menu

**The situation:** Sam wants a pause menu and, at the same time, wants to keep polishing graphics by hand. Perfect job for an agent in its own worktree (Section 28).

```bash
cd ~/code/comet-dodge && git switch main && git pull
git worktree add ../comet-pause -b agent/pause-menu
cd ../comet-pause && npm ci                          # fresh worktree: reinstall dependencies
```

Sam starts an agent session in `../comet-pause` with a clear, bounded task:

> *Add a pause menu: Esc or P pauses, the overlay shows Resume and Quit, game time stops while paused. Follow AGENTS.md. Commit after each working step. Don't touch files unrelated to pausing.*

Twenty minutes later, back in the main folder, Sam inspects the branch (Section 29):

```bash
git log --oneline main..agent/pause-menu
git diff --stat main...agent/pause-menu
```
```text
f1e2d3c Wire Esc and P keys to toggle pause
b4a5c6d Draw pause overlay with Resume and Quit
9e8f7a6 Add paused state to game loop
 src/game.js        | 41 ++++++++++++++++++++------
 src/pause.js       | 64 ++++++++++++++++++++++++++++++++++++++
 src/ui.css         | 22 +++++++++++++
 tests/game.test.js | 12 +++----
 4 files changed, 120 insertions(+), 19 deletions(-)
```

The checklist flags `tests/game.test.js`: 12 lines changed. Reading the diff, Sam finds the agent loosened a timing assertion so a test would pass, instead of stopping the game clock during pause. That's exactly the "weakened test" pattern. Sam asks the agent to restore the original assertion and fix the clock properly; the agent adds a fourth commit and the original test passes untouched.

Sam pushes `agent/pause-menu` and opens a PR (either from `../comet-pause`, or from the main folder with `git push -u origin agent/pause-menu && gh pr create --head agent/pause-menu --fill`), then asks for a second opinion (Section 29): a review bot on the PR and a fresh session of a different model reading `gh pr diff agent/pause-menu`. The second reviewer points out that the game doesn't pause when the browser tab loses focus. Good catch; one more small commit adds a `visibilitychange` handler.

Sam plays it, gets Alex's approval (GitHub doesn't let you approve your own PR, though as repo owner Sam could also use ruleset bypass), and squash-merges with a `Co-authored-by` trailer for the agent (Section 27):

```bash
git worktree remove ../comet-pause          # free the branch before deleting it
gh pr merge agent/pause-menu --squash --delete-branch \
  --body "Co-authored-by: Claude <noreply@anthropic.com>"
git switch main && git pull
```

**Day 4 result:** a feature built in parallel with Sam's own work, a sneaky test change caught by reading the diff, and a real bug caught by a second model.

---

### 39. Day 5: Version 1.0.0 Goes Live

**The situation:** Everything Sam wants for 1.0 is on `main`. Time to ship: a public web build on GitHub Pages and a downloadable zip on a Release (Section 32).

First, Sam adds the `pages.yml` and `release.yml` workflows from Section 32. Since Pages on a private repo needs a paid plan, Sam decides to make the repo public, so first checks the whole history for anything sensitive (Section 33), and adds a license:

```bash
gitleaks detect --source .              # scans every commit
gh repo edit --visibility public --accept-visibility-change-consequences
# add LICENSE (MIT for code) and mention CC BY for the art in README.md, then commit via a PR
```

Sam turns on Pages with **GitHub Actions** as the source. The next merge to `main` deploys the site, and `https://sam-example.github.io/comet-dodge/` is live.

Now the release. Tags come from an up-to-date `main` (Section 13):

```bash
git switch main && git pull
git tag -a v1.0.0 -m "Comet Dodge 1.0: high scores, sound, pause menu"
git push origin v1.0.0
gh run watch                             # the release workflow builds and publishes
gh release view v1.0.0
```
```text
Comet Dodge v1.0.0
Asset: comet-dodge-web.zip
## What's Changed
* Add high scores by @sam-example in #1
* Add sound effects by @alex-example in #2
* Add pause menu by @sam-example in #3
```

A week later a player reports that comets sometimes spawn inside the player. Sam fixes it on a branch, merges the PR, and tags `v1.0.1`; the same workflows publish the patch. When a different player says "it broke after the update," Sam can diff exactly what shipped: `git diff v1.0.0 v1.0.1`.

```mermaid
%%{init: {'gitGraph': {'rotateCommitLabel': false}}}%%
gitGraph
    commit id: "init"
    commit id: "CI + AGENTS.md"
    branch feature/high-scores
    commit id: "high scores"
    checkout main
    merge feature/high-scores id: "PR 1"
    branch feature/sound-effects
    commit id: "sfx (Alex)"
    checkout main
    merge feature/sound-effects id: "PR 2"
    branch agent/pause-menu
    commit id: "pause (agent)"
    checkout main
    merge agent/pause-menu id: "PR 3" tag: "v1.0.0"
    commit id: "spawn fix" tag: "v1.0.1"
```

*(The graph shows merges for clarity; with squash merging, each PR is a single commit on `main`.)*

**The whole week, in one breath:** init with ignore rules and LFS → private repo with CI and agent instructions → feature branch, reflog rescue, tidy rebase → teammate PR with a resolved conflict under branch rules → agent worktree with a caught test change and a second-model review → public repo, license, Pages deploy, tagged Release, patch release. Every tool from Parts 1–4, each doing one job.

---

## Part 6: Something Broke, Now What?

### 40. The "Something Broke" Playbook

First, the general loop. Then the six problems everyone hits, with the fix for each.

1. **Stop and read the message.** Git's errors and hints are usually specific and often include the fix.
2. **Run `git status`.** It tells you which branch you're on, whether a merge or rebase is in progress, and what to type to continue or abort.
3. **Don't make it worse.** Avoid `--force`, `reset --hard` and deleting the folder until you understand what happened. Make a safety copy if you're nervous: `git branch backup-$(date +%s)`.
4. **Remember the reflog** (Section 15). Committed work is almost never gone.
5. **Ask well.** Paste the exact command and the exact error into a search engine or an AI assistant, and *read* any suggested fix before running it (especially anything with `--force`, `reset --hard`, `clean` or `filter-repo`).

#### "You are in 'detached HEAD' state"
**What it means:** you checked out a commit or tag directly, so HEAD isn't on a branch (Section 4). Looking around is fine. Commits you make here belong to no branch.
**Fix:** to keep work made here, put a branch on it: `git switch -c my-fix`. To just leave, `git switch main`. Already left and lost the commits? `git reflog` shows them; `git branch rescue <hash>`.

#### "! [rejected] main -> main (non-fast-forward)" / "fetch first"
**What it means:** the remote has commits you don't (Section 18).
**Fix:** `git pull --rebase`, resolve conflicts if any, run tests, `git push`. If it's *your own* feature branch that you rebased, use `git push --force-with-lease`. On a shared branch, never force; if the ruleset blocks force pushes, that's working as intended.

#### "I committed to the wrong branch"
**On `main` instead of a feature branch, not yet pushed:**
```bash
git branch feature/oops          # put a new branch on the current commit(s)
git reset --hard origin/main     # move main back to match the remote
git switch feature/oops          # your commits are here
```
**On the wrong feature branch:** copy the commit where it belongs, then remove it from here:
```bash
git switch right-branch && git cherry-pick <hash>
git switch wrong-branch && git reset --hard HEAD~1    # only if it's not pushed
```
Already pushed to a shared branch? `git revert <hash>` there instead (Section 14).

#### "I lost commits" (bad reset, bad rebase, deleted branch)
```bash
git reflog                       # find the last good line
git switch -c rescue <hash>      # put a branch on it, then inspect
```
For commits that aren't even in the reflog (rare, say a dropped stash), `git fsck --lost-found` lists dangling commits that are still in the database.

#### "My repo is huge / clone takes forever"
**Diagnose:** `git count-objects -vH` shows the size; `git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | sort -k3 -n | tail -10` lists the ten biggest objects in history.
**Fix going forward:** move asset types to LFS (Section 31), stop committing build outputs, add them to `.gitignore`.
**Fix the past:** `git filter-repo --strip-blobs-bigger-than 50M` or `git lfs migrate import` (a history rewrite, so coordinate with everyone, Section 25).
**Just need to work now?** `git clone --filter=blob:none <url>` (partial clone) or `git clone --depth 1 <url>` (shallow, latest commit only).

#### "Every line shows as changed" (line endings)
**What it means:** something converted LF to CRLF or back (Section 5). `git diff` looks like every line changed, but the text is identical; `git diff --ignore-cr-at-eol` (or `git diff -w`) shows almost nothing.
**Fix:** add `* text=auto` (plus `eol=lf` for shell scripts) to `.gitattributes` (Section 31), commit it, then renormalize once:
```bash
git add --renormalize .
git commit -m "Normalize line endings"
```
Also check your editor's line-ending setting and `git config core.autocrlf`.

> [!CAUTION]
> **The golden rule for Git advice from anyone, human or AI: never run a destructive command you can't explain.** If a fix includes `--force`, `reset --hard`, `clean -fd`, `filter-repo` or deleting `.git`, first make a backup branch or copy the folder, and know what each part does.

---

## Appendix A: The "Pro Enough" Git & GitHub Cheat Sheet

Grouped by job. The section number tells you where the full story lives.

### Setup
| Task | Command | Notes |
| :--- | :--- | :--- |
| Set identity | `git config --global user.name "Name"` / `user.email` | Use your GitHub noreply email (5) |
| Default branch | `git config --global init.defaultBranch main` | (5) |
| Rebase on pull | `git config --global pull.rebase true` | (5, 18) |
| Log in to GitHub | `gh auth login` | HTTPS or SSH (6) |
| Sign with SSH key | `git config --global gpg.format ssh` + `commit.gpgsign true` | Add key as signing key (6) |
| Show all settings | `git config --list --show-origin` | (5) |

### Daily Loop
| Task | Command | Notes |
| :--- | :--- | :--- |
| Start a repo | `git init` / `gh repo clone owner/repo` | (7) |
| What's going on? | `git status -sb` | Run it constantly |
| See changes | `git diff` / `git diff --staged` | Unstaged / staged |
| Stage chunk by chunk | `git add -p` | Best habit in the guide (7) |
| Commit | `git commit -m "Imperative subject"` | (8) |
| Fix last commit | `git commit --amend` | Before pushing only |
| History graph | `git log --oneline --graph --all` | (7) |
| Who changed this line? | `git blame file` | |

### Branches & Merging
| Task | Command | Notes |
| :--- | :--- | :--- |
| New branch | `git switch -c name` | (10) |
| Switch / previous | `git switch name` / `git switch -` | |
| Merge into current | `git merge name` | `--abort` to back out |
| Rebase onto main | `git rebase main` | Own branches only (11) |
| Polish commits | `git rebase -i main` | squash, fixup, reword, drop |
| Copy one commit | `git cherry-pick <hash>` | |
| Delete branch | `git branch -d name` / `-D` | `-D` if squash-merged |
| Park work | `git stash push -u -m "msg"` / `git stash pop` | (12) |
| Extra checkout | `git worktree add ../dir -b branch` | One per agent (28) |

### Remotes & GitHub
| Task | Command | Notes |
| :--- | :--- | :--- |
| Create repo from folder | `gh repo create name --private --source . --push` | (17) |
| Fetch / pull / push | `git fetch` / `git pull` / `git push` | (18) |
| Safe force-push | `git push --force-with-lease` | Own branches only |
| Open a PR | `gh pr create --fill` | (19) |
| Check out a PR | `gh pr checkout 42` | |
| Watch CI | `gh pr checks --watch` / `gh run watch` | (24) |
| Merge a PR | `gh pr merge --squash --delete-branch` | (21) |
| Issue to branch | `gh issue develop 12 --checkout` | (22) |
| CI secret | `gh secret set NAME` | (25) |

### Undo & Rescue
| Task | Command | Notes |
| :--- | :--- | :--- |
| Discard file edits | `git restore file` | Uncommitted work is gone (14) |
| Unstage | `git restore --staged file` | |
| Un-commit, keep changes | `git reset --soft HEAD~1` | Unpushed only |
| Undo pushed commit | `git revert <hash>` | Safe on shared branches |
| Find lost commits | `git reflog` | Then `git switch -c rescue <hash>` (15) |
| Find the bad commit | `git bisect start` / `good` / `bad` / `run` | (16) |
| Remove secret from history | `git filter-repo --replace-text file` | Rotate the secret FIRST (25) |

### Releases & Assets
| Task | Command | Notes |
| :--- | :--- | :--- |
| Tag a release | `git tag -a v1.0.0 -m "msg"` | (13) |
| Push a tag | `git push origin v1.0.0` | Tags aren't pushed by default |
| GitHub Release | `gh release create v1.0.0 file.zip --generate-notes` | (13, 32) |
| Track big files | `git lfs track "*.wav"` | Commit `.gitattributes` (31) |
| Fix line endings | `git add --renormalize .` | After `* text=auto` (40) |
| Unpushed commits | `git log --branches --not --remotes --oneline` | (34) |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool mentioned in this guide, in plain English.

### A
- **Actions (GitHub Actions):** GitHub's built-in automation that runs workflows (tests, builds, deploys) on hosted machines when events happen.
- **AGENTS.md:** A Markdown file in a repo that tells AI coding agents how to build, test and behave in that project.
- **Amend:** Replacing the most recent commit with a corrected one (`git commit --amend`).
- **Annotated tag:** A tag stored as a full object with tagger, date, message and optional signature; the right kind for releases.
- **Apache 2.0:** A permissive open-source license like MIT, with an explicit patent grant.
- **Artifact:** A file produced by a build; in Actions, files saved from a workflow run for a limited time.
- **Autosquash:** A rebase option that automatically folds `fixup!` commits into their targets (`git rebase -i --autosquash`).

### B
- **Bare repository:** A repo with no working tree, just the Git database; used as a server-side or backup remote.
- **Binary file:** A non-text file (image, audio, model) that Git can't meaningfully diff or merge.
- **Bisect:** Binary-searching history to find the commit that introduced a bug (`git bisect`).
- **BitKeeper:** A proprietary distributed version control system the Linux kernel used from 2002 to 2005; its loss prompted Git.
- **Blame:** Showing which commit last changed each line of a file (`git blame`).
- **Blob:** The Git object that stores one file's contents.
- **Branch:** A movable name that points to a commit and advances as you commit.
- **Branch protection:** GitHub's older, per-branch way of enforcing rules such as required reviews; see also rulesets.
- **Bundle:** A single file containing a repo or part of one (`git bundle`), usable as a clone source.

### C
- **CC BY-SA 4.0 (Creative Commons Attribution-ShareAlike):** A content license allowing reuse with credit, with adaptations shared under the same license.
- **CC0 / CC BY:** Creative Commons "no rights reserved" and "attribution only" licenses.
- **Checkpoint commit:** A small commit made before or after an agent's change so it can be kept or undone cleanly.
- **Cherry-pick:** Copying one commit's changes onto the current branch as a new commit.
- **CI (Continuous Integration):** Automatically building and testing every push and pull request.
- **Claude Code:** Anthropic's AI coding agent that works in your terminal, editor or desktop app.
- **CLAUDE.md:** The instruction file Claude Code reads at the start of a session.
- **Clone:** A full copy of a repository, including its history.
- **Co-authored-by:** A commit-message trailer crediting an additional author, human or AI.
- **CODEOWNERS:** A file mapping paths to the people or teams who must review changes to them.
- **Commit:** A saved snapshot of the project, with author, message and parent pointer(s).
- **Conflict (merge conflict):** When two changes touch the same lines and Git needs a human to choose the result.
- **Conventional Commits:** A message convention with prefixes like `feat:` and `fix:`.
- **Copilot code review:** GitHub's AI reviewer that can be requested on pull requests.
- **Credential helper:** A program that stores your Git login (token) so you aren't asked every time; `gh` and Git for Windows provide one.
- **CRLF / LF:** Windows (carriage return + line feed) and Unix (line feed) line endings.
- **CVS (Concurrent Versions System):** A 1990 centralized version control system.

### D
- **DAG (Directed Acyclic Graph):** The shape of Git history: commits point to parents, never in a loop.
- **Dependabot:** GitHub's bot that opens pull requests to update dependencies and fix known vulnerabilities.
- **Detached HEAD:** HEAD pointing directly at a commit instead of a branch.
- **Diff:** The line-by-line difference between two versions.
- **Distributed version control:** A system where every clone has the full history (Git, Mercurial, BitKeeper).
- **Draft pull request:** A PR marked as not ready to merge, for early feedback.

### E
- **Environment variable / `.env` file:** Settings (often secrets) supplied to a program at run time instead of hard-coded; `.env` files hold them locally and must be ignored.

### F
- **Fast-forward:** Moving a branch forward to a descendant commit without creating a merge commit.
- **Feature flag:** A switch in code that hides unfinished features, used in trunk-based development.
- **Fetch:** Downloading new commits from a remote without changing your branches.
- **filter-repo (git filter-repo):** The recommended tool for rewriting history, such as removing files or secrets.
- **Fine-grained token:** A GitHub personal access token limited to chosen repositories and permissions.
- **Fixup commit:** A commit made with `git commit --fixup <hash>`, marked to be squashed into an earlier commit.
- **Force-with-lease:** A force push that refuses to overwrite commits you haven't seen.
- **Fork:** Your own copy of someone else's repo on GitHub, used to propose changes.

### G
- **Garbage collection (gc):** Git's housekeeping that eventually deletes objects nothing refers to anymore.
- **gh (GitHub CLI):** GitHub's official command-line tool for repos, PRs, issues, releases and Actions.
- **Git Bash:** The Bash terminal that ships with Git for Windows.
- **Git Flow:** An older branching model with long-lived `develop` and `master` branches.
- **Git:** The distributed version control system Linus Torvalds created in 2005.
- **.gitattributes:** A file setting per-path rules for line endings, diffs, merges and LFS.
- **GitHub Flow:** A workflow where `main` is always deployable and all work goes through short branches and PRs.
- **GitHub:** A Microsoft-owned host for Git repositories with collaboration features.
- **GITHUB_TOKEN:** The automatic, short-lived token a workflow run gets.
- **.gitignore:** A file listing untracked paths Git should ignore.
- **GitLab / Bitbucket / Codeberg / Forgejo / Gitea:** Other Git hosting platforms or self-hostable forges.
- **gitleaks / trufflehog:** Tools that scan files and history for secrets.
- **GPG (GNU Privacy Guard):** Encryption software traditionally used to sign commits; SSH keys are a simpler alternative.
- **GPL-3.0 (GNU General Public License):** A copyleft license: distributed modified versions must stay open under the GPL.
- **GUI clients (GitHub Desktop, Fork, Tower, Sublime Merge, lazygit):** Graphical or terminal-UI apps for staging, committing and browsing history.

### H
- **Hash (SHA-1 / SHA-256):** A fingerprint of an object's content that serves as its ID.
- **HEAD:** The ref for what you currently have checked out.
- **Homebrew / winget:** Package managers for macOS and Windows used to install Git and `gh`.
- **Hook:** A script Git runs automatically at events like pre-commit or pre-push.
- **HTTPS:** One of two transports for talking to GitHub, authenticated with a token.

### I
- **Index (staging area):** The draft of your next commit.
- **Interactive rebase:** Rewriting recent commits by reordering, squashing, rewording or dropping them (`git rebase -i`).
- **Issue:** A GitHub item tracking a bug, task or idea.

### L
- **LFS (Git Large File Storage):** An extension that stores large files outside Git history, leaving small pointers in commits.
- **LGTM ("looks good to me"):** Reviewer shorthand for approval.
- **License:** The legal terms under which others may use your work.
- **Lightweight tag:** A tag that is just a name for a commit, with no extra data.
- **Linear history:** A history with no merge commits, produced by squash or rebase merges.
- **Lockfile:** A generated file (like `package-lock.json`) pinning exact dependency versions.

### M
- **main / master:** Common names for a repo's default branch; `main` is the modern default.
- **Matrix build:** One CI job definition run across several versions or operating systems.
- **Merge base:** The most recent commit two branches share.
- **Merge bubble:** A pointless merge commit created when pulling without rebase.
- **Merge commit:** A commit with two (or more) parents.
- **Merge request:** GitLab's name for a pull request.
- **Merge:** Combining another branch's history into the current one.
- **MIT License:** A short, permissive open-source license.
- **Monorepo:** One repository holding several projects.

### N
- **Nit:** A minor, optional review comment.
- **Non-fast-forward:** A push rejected because the remote has commits you don't have.
- **Noreply email:** A GitHub-provided address that hides your real email in commits.

### O
- **Object:** One of Git's stored items: blob, tree, commit or tag.
- **origin:** The default name for the remote you cloned from.

### P
- **Pages (GitHub Pages):** GitHub's static website hosting from a repo.
- **Partial clone / shallow clone:** Clones that skip old file contents (`--filter=blob:none`) or old history (`--depth 1`).
- **Patch mode (`git add -p`):** Staging changes chunk by chunk after reviewing each one.
- **Perforce:** A centralized version control system popular for very large game assets.
- **Pointer file:** The small text file LFS commits in place of a large file.
- **pre-commit / Husky / Lefthook:** Tools that manage and share Git hooks.
- **Projects (GitHub Projects):** Boards and tables for planning work from issues and PRs.
- **Pull request (PR):** A proposal on GitHub to merge one branch into another, with review and checks.
- **Pull:** Fetch plus integrate (merge or rebase) a remote branch.
- **pull_request_target:** An Actions trigger that runs with repository secrets on PRs from forks; risky if misused.
- **Push protection:** GitHub's feature that blocks pushes containing known secret formats.
- **Push:** Uploading your commits to a remote.

### R
- **RCS / SCCS:** Early single-file version control tools from the 1970s and 1980s.
- **Rebase:** Replaying commits on top of another base, producing new commits.
- **Ref:** A name pointing at a commit: branch, tag, remote-tracking branch or HEAD.
- **Reflog:** A local log of where HEAD and branches have pointed; the time machine.
- **Release (GitHub Release):** A page built on a tag with release notes and downloadable files.
- **Release branch:** A branch for stabilizing and patching one version.
- **Remote-tracking branch:** Your record of a remote's branch, such as `origin/main`.
- **Remote:** Another copy of the repo you push to and fetch from.
- **Repository (repo):** A project plus its complete history.
- **rerere (reuse recorded resolution):** Git's option to remember and reapply conflict resolutions.
- **Reset:** Moving the current branch to another commit, optionally resetting the index and files.
- **Restore:** Restoring files in the working tree or index from a commit.
- **Revert:** A new commit that undoes an earlier one.
- **Ruleset:** GitHub's current mechanism for protecting branches and tags.
- **Runner:** The machine that executes a GitHub Actions job.

### S
- **Secret scanning:** GitHub's detection of known secret formats in repos.
- **Secret:** A password, key or token that grants access to something.
- **SemVer (Semantic Versioning):** `MAJOR.MINOR.PATCH` version numbers.
- **Signed commit:** A commit carrying a cryptographic signature; GitHub shows it as Verified.
- **Snapshot:** A complete picture of all tracked files at one commit.
- **Sparse checkout:** Checking out only some folders of a repo.
- **Squash:** Combining several commits into one.
- **SSH (Secure Shell) key:** A key pair used to authenticate to GitHub or sign commits.
- **Staging:** Adding changes to the index with `git add`.
- **Stash:** A temporary shelf for uncommitted changes.
- **Status check (required check):** A CI result that must pass before merging.
- **Submodule / subtree:** Ways to include one repository inside another.
- **Subversion (SVN):** A centralized version control system from 2000.
- **Switch:** The command for changing branches (`git switch`).

### T
- **Tag:** A fixed name for a commit, usually a release.
- **Token:** A string that acts like a password for an API or service; scope it narrowly and never commit it.
- **Tracked / untracked file:** Whether Git is recording a file's history.
- **Tree:** The Git object representing a directory.
- **Trunk-based development:** Everyone integrating small changes into `main` frequently.

### U
- **Upstream:** The remote branch a local branch syncs with; also the original repo of a fork.

### V
- **Verified badge:** GitHub's mark on a commit or tag whose signature it could check.
- **Version control:** Recording changes to files over time so you can review, compare and restore them.
- **Visibility (public / private):** Who can see a GitHub repository.

### W
- **WIP (work in progress):** A commit or branch holding unfinished work.
- **Workflow (Actions):** A YAML file in `.github/workflows/` defining automated jobs.
- **workflow_dispatch:** An Actions trigger that adds a manual "Run workflow" button.
- **Working tree:** The files you see and edit.
- **Worktree (`git worktree`):** An additional working tree attached to the same repo, with its own branch.

### Z
- **zdiff3:** A conflict-marker style that also shows the original text from the merge base.

---

## Appendix C: Where to Learn More

### Books
- ***Pro Git* (Scott Chacon and Ben Straub, Apress):** The definitive book, free to read at `git-scm.com/book`. Chapters 2–3 and 10 (Git internals) pair perfectly with this guide.
- ***Head First Git* (Raju Gandhi, O'Reilly):** A visual, exercise-heavy introduction if you like learning by doing.
- ***Version Control with Git* (Prem Kumar Ponuthorai and Jon Loeliger, O'Reilly):** A thorough, deeper reference for the internals and advanced commands.
- ***Git for Programmers* (Jesse Liberty, Packt)** and ***Learn Git in a Month of Lunches* (Rick Umali, Manning):** Gentle, structured paths if you want one bite a day.

### Official Docs
- **git-scm.com/docs:** The reference manual for every command; `git help <command>` opens the same pages locally.
- **docs.github.com:** Everything GitHub: PRs, rulesets, Actions, Pages, LFS, security features.
- **cli.github.com/manual:** Every `gh` command with examples.
- **git-lfs.com** and **github.com/newren/git-filter-repo:** The docs for LFS and history rewriting.

### Interactive Practice
- **Learn Git Branching (`learngitbranching.js.org`):** A free, visual puzzle game for branches, rebase and cherry-pick. The best way to make Section 4 click.
- **Oh My Git! (`ohmygit.org`):** An open-source game that teaches Git with playing cards and a live graph.
- **GitHub Skills (`skills.github.com`):** Free hands-on courses that run inside real repos, including Actions and Pages.
- **The Missing Semester of Your CS Education (`missing.csail.mit.edu`):** MIT's free lectures; the version control lecture teaches Git from the data model up.
- **Oh Shit, Git!?! (`ohshitgit.com`):** A short, funny page of fixes for common mistakes (a polite alias exists too).

### Videos and Communities
- **Fireship:** Fast, fun "in 100 seconds" primers on Git and GitHub concepts.
- **The Git project's own channels:** the mailing list and the "Git Merge" conference talks show where Git is heading.
- **GitHub's YouTube channel and blog (`github.blog`):** Feature announcements and changelog posts, the best place to check what's new.
- **GitHub Community discussions (`github.com/orgs/community/discussions`):** Ask questions about GitHub features and get answers from staff and users.

---

### One Final Rule of Being "Pro Enough"
You will make a mess in Git. Everyone does: a commit on the wrong branch, a rebase gone sideways, a push that got rejected. **Commit often, push often, and remember the reflog**, and almost every mess becomes a five-minute fix instead of a lost day. Whether the changes come from your hands, your teammates or your agents, Git is how you keep them safe, reviewed and shippable.

---

*© 2026 Sam Posten, ProEnough LLC. This guide is free to read, print, share and adapt under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): credit "Sam Posten, ProEnough LLC (proenough.com)" and share any adapted versions under the same license. Latest edition: [proenough.com/guides](https://proenough.com/guides/).*
