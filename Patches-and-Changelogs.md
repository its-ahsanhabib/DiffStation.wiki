# Patches and changelogs

## Patches

**Save** as a `.patch` file, or copy:

- a commit (right-click it in History),
- a branch's commits (Compare),
- your uncommitted changes,
- or the difference between any two files.

**Apply** a patch from the repository menu, or drop the file on the window. DiffStation first shows its commits and files and whether it applies. Then it either:

- **makes the commits** (`git am`), keeping their authors and messages, or
- **only changes the files**, optionally with a 3-way merge.

## Changelogs

Release notes from History: **Changelog…**, or right-click a commit → **Changelog since this commit**.

- By default it covers the commits since the newest tag. Any branch, tag or commit can be the start and end.
- Messages written as [Conventional Commits](https://www.conventionalcommits.org/) (`feat: …`, `fix(usb): …`) are grouped into Features, Bug fixes and so on, with breaking changes first.
- **Markdown** or plain text. Optionally include commit IDs (short or full, linked to the hosted repository), authors, their emails and dates.
- Copy it, save it to your Downloads folder, or save it anywhere. The file is named after the repository and the dates it covers.
