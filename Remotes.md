# Remotes

Every remote is listed in the sidebar, with its branches, whether it has been fetched or not.

## Fetch, pull and push

- **Fetch**, **Pull** and **Push** in the toolbar work with the current branch's remote. Progress shows in the toolbar.
- The **▾** next to each one:
  - **Fetch** one remote;
  - **Pull** any remote branch, once;
  - **Push** to one remote, several or all of them. A remote that refuses doesn't stop the others.
- **Force push** (▾ next to Push) is *with lease*. It lists the remote commits it would remove, and refuses if anyone pushed since your last fetch.

## Add, edit, remove

- **Add**: the **+** next to *Remotes* in the sidebar. Paste a URL, or pick one of your repositories on a host you're signed in to. DiffStation checks that the address answers before adding it.
- **Edit** (right-click the remote → **Edit…**): its name and URL, a separate push URL, which tags to fetch, and which branches.
- **Remove**: right-click → **Remove…**. Nothing changes on the server.
- **Manage remotes…** lists them all in one place (also in the repository menu → **Remotes…**).

## What a branch tracks

Right-click a branch → **Track remote branch…** to change which remote branch it pulls from and pushes to.

## Working with a fork

To pull from the original and push to your copy:

- **Fork** from DiffStation: it forks the repository on the host, makes your fork `origin` and the original `upstream`, and sends pushes to the fork.
- Or set it up yourself: right-click your fork's remote → **Push every branch here**. Push then goes there for every branch, while pulls still come from each branch's upstream.

## Publish

A repository with no remote shows **Publish** instead of Push. It lists every host you're signed in to that the repository isn't on yet, creates the repository there (private by default), and pushes the current branch.
