# Branches and history

## Branches

Local branches are in the sidebar, and each remote's branches under the remote.

- **Check out**: double-click a branch.
- **New branch**: **Ctrl+Shift+N**, or right-click a commit in History → **Branch here**.
- **Rename** (**F2**) or **delete** (**Delete**), locally and on the remote. DiffStation warns when a branch has commits no other branch has.
- Right-click (or **⋯**) a branch for the rest: **Merge into \<current\>**, **Rebase \<current\> onto it…**, **Compare with \<current\>**, **Track remote branch…**

### Drag and drop

Drag a branch onto another (in the sidebar, or a label in History) to merge, rebase, fast-forward it without checking it out, or compare the two.

## History

**History** (**Ctrl+2**) shows the commit graph of every branch. It loads in pages as you scroll, so even very large repositories open quickly.

- Each row shows the commit's date both ways, for example *3 days ago · 2026-12-19 14:05*.
- Rest the pointer on a commit to read its whole message, the author's email and the full commit ID.
- Commits that mention issues (`#12`) show them.
- **Ctrl+F** searches every branch by message, author, commit ID or file path.

Right-click a commit to check it out, start a branch or tag there, **merge**, **rebase onto** it, **cherry-pick**, **revert** or **reset** (soft, mixed or hard, with a preview of what changes). Conflicts from any of these open the [merge editor](Resolving-Conflicts).

## Interactive rebase

To rewrite a branch's recent commits, right-click the oldest commit you want to change in History → **Edit history from here…**. You can:

- **reorder** commits by dragging, or with **Alt+↑ / Alt+↓**;
- **reword**, **squash** (with a combined message), **fixup** or **drop** them, also with the keys **P R S F D**.

DiffStation warns before you rewrite commits that were already pushed.

## Compare

**Compare** (**Ctrl+5**) shows what's different between any two branches or commits: the commits on each side and the changed files.

## Files: blame and file history

**Files** (**Ctrl+3**) shows the repository's files. For any file you can see its history (following renames) and **blame**: who last changed each line and in which commit. "Blame before this commit" goes back one step. Blame also opens from Changes, History and diff headers.

## Undo and redo

**Ctrl+Z** undoes and **Ctrl+Shift+Z** (or **Ctrl+Y**) redoes, also with the ↶ ↷ buttons in the toolbar. It covers:

- commits, amends, merges, pulls, cherry-picks, reverts, resets, rebases and history edits;
- branch switches, branch create, rename and delete, and tags.

If the repository changed since (for example you committed from a terminal), undo refuses and changes nothing.
