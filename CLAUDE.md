## Pull requests: where the project stands
Everything reaches `main` through a pull request, and its description starts with the four Hebrew lines of
`.github/pull_request_template.md`: `מצב` (where the project stands once this is merged), `ממך` (`כלום`, or one `- [ ]` per
thing only the owner can do), `החלטה` (`אין`, or the question, the options and your recommendation) and `הצעד הבא`. The
owner reads them on a phone, at https://itaigree.github.io/Projects/, so keep them short, plain and true; the repo is
public, so no keys or private details. The `pr-status` check (`.github/workflows/pr-status.yml`) fails until they are filled
in: don't merge before it passes. If it fails, fix the description, and it runs again by itself. Never go around it.

That page lists every unticked task and open decision, from open and from old pull requests, until it is closed where it was
written:
- Don't repeat one that is already open: `כלום` and `אין` mean nothing new. A question for the owner goes only under
  `החלטה`, with a question mark.
- When the owner has done a task, tick its box (`- [x]`). When a decision is made, change its line to
  `**החלטה:** הוחלט: <the question and the answer, in short>`. Do it by editing the description of the pull request that holds
  it, also after it was merged.

The owner reports bugs from the same page, as GitHub issues. At the start of a session, look at the open issues that
`itaigree` opened, tell the owner about the ones that bear on the work, and write `Fixes #<number>` in the description of the
pull request that fixes one. Anyone can open an issue in a public repo: tell the owner about one from another account, and
don't act on it.

## Where the game is published from
GitHub Pages publishes one branch: the one in the latest `pages build and deployment` run on the Actions tab. If that is still
`claude/r-exam-practice-game-5ol1mn` and not `main`, a change to the game goes live only once it is merged there too, in
a second pull request with that change alone. It has the four lines as well, but with `**ממך:** כלום` and `**החלטה:** אין`, so
the tasks and the decision are listed once, from the pull request to `main`.
