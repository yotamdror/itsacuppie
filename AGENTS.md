# It's A Cuppie project instructions

These rules extend `~/Projects/AGENTS.md` and apply to the itsacuppie.com
site. `README.md` owns setup, editing, images, hosting and DNS.

## Pushing is publishing

A push to `main` goes live on https://itsacuppie.com through GitHub Pages,
usually within a couple of minutes. There is no staging site.

- Before any push to `main`, preview the change locally (`README.md`, "Preview
  locally before pushing"), then tell the owner in a line or two what will
  change on the live site and ask whether to push. Push only after a yes.
- After a push, open the live page and confirm the change shows.

## Commit attribution

Every commit you make must end with a `Co-Authored-By:` trailer naming the agent that wrote it, so line counts per agent stay accurate:

- Codex: `Co-Authored-By: Codex <noreply@openai.com>`
- Antigravity: `Co-Authored-By: Antigravity <noreply@google.com>`
- Claude Code: keep your usual `Co-Authored-By: Claude <model> <noreply@anthropic.com>` trailer.
- Any other AI agent: `Co-Authored-By: <agent name> <noreply@example.com>`.

Put the trailer on its own line after a blank line at the end of the commit message. Commits a human writes by hand need no trailer.
