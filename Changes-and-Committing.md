# Changes and committing

The **Changes** view (**Ctrl+1**) lists what changed since the last commit: **Staged** (going into the next commit) above **Unstaged**. Files show as a folder tree by default; switch to a flat list with the buttons above the lists.

## Staging

- **A file**: the **+** next to it (or **−** to unstage), or **Stage all** / unstage all.
- **Several files**: select them (Ctrl+click, Shift+click) and act on all of them at once.
- **Hunks and lines**: in the diff, each hunk has stage and discard buttons. To pick single lines, click them, or use **Shift+↑ / Shift+↓** (Ctrl+click adds more), then press **Enter**.

## The diff

- **Inline** or **side by side**, with syntax highlighting for about 80 languages. Changed words are marked within lines.
- **N / P** jump to the next / previous hunk. **Ctrl+F** finds text in the diff.
- Unchanged lines between hunks can be shown, or the whole file.
- Images, PDFs, drawings, diagrams and schematics show as pictures instead: see [Viewing non-text files](Viewing-Non-Text-Files).

## Committing

Type a **summary** (required) and an optional **description**, then **Commit to \<branch\>** or **Ctrl+Enter** in the description.

- Type `#` to link an issue: DiffStation suggests open issues.
- **Amend last commit** replaces the last commit with this one. It fills in the last commit's summary for you to edit.

## Discarding

**Discard** throws away changes to a file, a hunk or selected lines. **Discard all** does it for everything unstaged. New files go to the Recycle Bin or Trash, not straight to deletion.

Most actions can be undone: see [Branches and history → Undo](Branches-and-History#undo-and-redo).

## Stashes

To set work aside without committing it: **Stash** in the toolbar. You can include untracked files, or stash only what's staged. The **Stashes** view (**Ctrl+4**) shows each stash's changes, and can **apply** it (keep the stash), **pop** it (apply and remove) or **drop** it.
