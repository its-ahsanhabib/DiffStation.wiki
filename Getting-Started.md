# Getting started

## Open a repository

The welcome screen offers three ways in:

- **Add a local repository**: a folder that's already a Git repository.
- **Clone a repository**: paste a URL, or pick one of your repositories once you've signed in to a host (see [Accounts and sign-in](Accounts-and-Sign-in)). The clone shows its progress and can be cancelled.
- **Create a new repository**: turns a folder into a new Git repository.

Each repository opens in its own tab. Switch with **Ctrl+Tab** / **Ctrl+Shift+Tab**, or from the repository dropdown in the toolbar.

On Windows you can also right-click a folder in File Explorer → **Open in DiffStation**, use the recent repositories in the taskbar jump list, or run `DiffStation.exe <folder>` from a terminal.

## Set your name and email

Git puts a name and email on every commit. If they aren't set, DiffStation asks the first time you commit. Change them in **Settings → Git**, for all repositories or just this one.

Signed in to GitHub? DiffStation suggests your GitHub email, or its no-reply address if you'd rather keep your email private.

## The views

The sidebar lists the views (**Ctrl+1** to **Ctrl+7**; **Cmd** on a Mac):

| View | What it shows |
|---|---|
| Changes | What you changed since the last commit, staged and unstaged |
| History | The commit graph of every branch |
| Files | The repository's files, with each file's history and blame |
| Stashes | Work you set aside |
| Compare | What's different between two branches or commits |
| Pull requests | Open and closed pull (or merge) requests |
| Issues | The repository's issues |

Below them are your local branches, and every remote with its branches.

## A first commit and push

1. Change a file. It appears in **Changes**.
2. Stage it: the **+** next to the file, or **Stage all**.
3. Type a summary (and a description if you like), then **Commit to main** (or **Ctrl+Enter** in the description).
4. **Push** in the toolbar. The first push of a branch sets where it pushes to.

No remote yet? **Publish** creates the repository on a host you're signed in to and pushes it there.

## Find anything

The **command palette** (**Ctrl+Shift+P**, **Ctrl+K** or **F1**) searches every view, Git action, branch, repository and open issue. **Ctrl+/** lists the keyboard shortcuts: see [Keyboard shortcuts](Keyboard-Shortcuts).

## Make it yours

**Settings** (**Ctrl+,**):

- **Appearance**: dark, light, or high-contrast dark and light. "System" follows your system's setting.
- **Cloning**: the default folder for new clones.
- **Terminal**: which shell the built-in terminal (**Ctrl+`**) starts.
- **Accounts**: hosts, servers and SSH keys.
- **Updates**: automatic update checks.
