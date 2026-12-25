---
description: Works through the UI notes a person left on their running site in the UI Feedback board. Use when asked to fix UI notes, UI feedback or design review comments from the board.
---

The notes live in the person's open UI Feedback board tab and reach you through the `ui-feedback` MCP server.

0. Once per session, before the first `list_notes`, call `set_site_identity` with the repository's name and its git remote (`git remote get-url origin`), when this repository serves the site the board has open. Ports are reused, and this keeps another project's notes on the same port apart from yours. If a tool answers that the board is waiting for the person, ask them to answer on the board.
1. Call `list_notes` for the open notes. Filter with `url` (a page path such as `/pricing`) only when asked to.
2. Fix each note in the source code. A note gives the page, the screen sizes, the element (selector, HTML excerpt, styles), the quoted words or the area drawn on one device (its rectangle, the element that holds it and the elements inside) and often the source file and line. A note the person reopened after you marked it fixed comes back with your last report and, when you committed it, the commit of that attempt (`git show` it if you need the details). Your fix was not enough, so try something else.
3. After each note, call `resolve_note` with its number, `status` (`fixed`, `skipped` with the reason, or `question` with what you need to know), a one-sentence `summary`, the `files` you changed as `path:line` and the `commit` when you committed the change. Notes with the same outcome can share one call. `fixed` marks the note done on the board right away, and the person reopens it if it is still wrong. `skipped` and `question` leave it open. Your summary, files and commit show on the note's card either way.
4. When every note is resolved, call `wait_for_notes`. It answers once the person leaves a new note or reopens one, with those notes, and you go on from step 2 with them. If it answers that there are no new notes yet, call it again. Stop waiting when the person asks you to or gives you other work. When the person says they reopened notes, `list_notes` gives you every open note.

If a tool answers that no board is open, ask the person to open the board in their browser. If it answers that the board has no such tool, ask them to reload the board tab. If the server asks for authentication, ask them to run `/mcp`, pick ui-feedback and choose Authenticate.
