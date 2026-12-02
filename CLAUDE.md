# CLAUDE.md

This is SC4MP Invites of the SimCity 4 Multiplayer Project: a small Flask app (Python 3.8) that serves invite links to servers, using the SC4MP API (sc4mp-api).

## This repository

- The code is in `sc4mpinvite.py`, with its pages in `templates/`.
- Invite links that are already shared must keep working.

## Rules for every SC4MP repository

These come from the project's owner (kegsmr). Follow them in every change, comment and pull request.

- **Gather context before starting any work.** Read as much as the task needs before changing anything: the code involved and the code
  that calls it, this file, README.md, CONTRIBUTING.md and other documentation, the issue or PR and its discussion, related issues and PRs,
  the git history of the lines you're changing (git log, git blame), and the tests. Changes that span repositories (eg. the launcher,
  the server and the DLL) need the other repositories read too. If something still isn't clear, ask instead of guessing.
- **Never merge or close pull requests**, and don't close issues either. The owner does that.
- **Never change version numbers**, and don't suggest any: not in code, PR titles, branch names, release notes or anywhere else. The owner decides them.
- **Keep changes small and focused.** Change only what the task needs, and follow the code and file structure that's already there.
- **Keep it simple.** Pick the simplest solution that works. Don't add options, layers or features nobody asked for.
- **Keep bug fixes minimal.** Fix the bug and nothing else: no refactors or cleanups alongside it.
- **Check how the old code handled it first.** Before changing behavior, look at the git history (git log, git blame) to see how it worked
  before and why. Don't drop something the old code did on purpose.
- **Share code instead of copying it.** If the code you need already exists, reuse it. If two places need the same code, put it in one
  place and call it from both.
- **Follow the existing conventions.** Match the naming, structure and patterns of the code around your change, even if you'd do it differently.
- **Keep logs and comments short.** One short line is better than a paragraph.
- **Test visible changes on Windows** and include screenshots in the PR. If you can't run on Windows, say so in the PR.
- **Style:** tabs for indentation. No inline ifs or ternaries (`a if b else c`, `x ? y : z`): write a plain if/else.
- **Comments and docstrings** are in plain, simple language with no jargon. They say *why* the code is there, not *what* it does, so anyone can review it. Split long comments into short lines.
- **Python is 3.8**, the last version that runs on Windows 7. Don't use newer syntax or modules. Don't add an external module without the owner's approval; one that's optional must fail gracefully when it isn't installed (see CONTRIBUTING.md in sc4mp-client).
- **Issues and pull requests:** work starts from an issue. Name the branch and the PR title `<issue number>-<short-slug>` (eg. `451-refresh-in-game`), put "Closes #<issue>" in the PR description, and assign the PR to kegsmr.
- **Bug fixes go to main.** A long-running feature branch gets main merged into it; don't open separate bug-fix PRs against a feature branch.
- **Show that it works:** say how the change was tested, with test output, and screenshots for anything visible.
- **Never put passwords, tokens or other secrets** in code, logs, comments or PRs.
