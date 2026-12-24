# Resolving conflicts

When a merge, rebase, cherry-pick or revert stops with conflicts, the conflicted files are listed in **Changes**. Open one to get the **3-way merge editor**.

## The merge editor

- The **current** version (yours) and the **incoming** one are side by side at the top, and the editable **result** is below.
- Each conflict has buttons: **current**, **incoming** or **both**. You can also edit the result directly.
- **F7 / Shift+F7** jump to the next / previous conflict.
- **Ctrl+S** saves the result and marks the file resolved.
- Work in progress is kept when you switch to another file.

DiffStation splits conflicts finer than Git does. Lines only one side changed are taken from that side and marked, so you only decide the lines both sides changed.

## Files that can't be merged line by line

Binary files, and files one side deleted, are resolved by picking a side. You see both versions first:

- images, PDFs, drawings, diagrams, and KiCad, EasyEDA and Altium files as pictures;
- for a deleted file, what the other side changed;
- for other files, each version's size.

## Finishing

When every file is resolved, **Continue** finishes the merge, rebase, cherry-pick or revert. **Abort** goes back to where you started.
