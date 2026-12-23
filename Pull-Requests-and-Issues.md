# Pull requests and issues

These work on GitHub (and GitHub Enterprise Server), GitLab, Gitea / Forgejo and Bitbucket Cloud once you're [signed in](Accounts-and-Sign-in). DiffStation uses the repository's `upstream` or `origin` remote to find them. GitLab calls them *merge requests* (`!12`); the others call them *pull requests* (`#12`).

## Pull requests

**Pull requests** (**Ctrl+6**):

- the **open** and **closed** lists;
- **details**, with CI results: GitHub checks, GitLab pipelines, Gitea commit statuses or Bitbucket build statuses;
- **check out** a pull request. A branch from a repository you have a remote for is tracked. One from someone else's fork is fetched into `pr/<number>`;
- **create** one for the current branch. DiffStation pushes the branch first if needed, and can open it as a draft.

## Issues

**Issues** (**Ctrl+7**):

- the **open** and **closed** lists, filtered by title, number, label or person;
- **details**, with labels, assignees and comments;
- **start a branch** named after an issue;
- **Fix in a commit** adds `Fixes #n` to your commit message.

When you write a commit message, typing `#` suggests open issues. History shows the issues each commit refers to.
