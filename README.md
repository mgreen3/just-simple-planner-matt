# Just Simple Planner (Matt)

Personal fork of [Just Simple Planner](https://github.com/davidhurtadoai/just-simple-planner) by David Hurtado (MIT License), installed through BRAT.

## Changes from the original

- **Threads work with TaskNotes projects:** a `thread` list (TaskNotes' format) uses its first item, threads are saved as a one-item list, and links are written as short links.
- **Context dropdown** in the New/Edit entry dialog, saved to TaskNotes' `contexts` property.
- **New entries** get `taskSourceType: taskNotes` and `status: open`.
- **Completed entries** (any TaskNotes status marked as completed, such as `done`) show a ✓ before the title and are faded, like in TaskNotes.
- **Card colors:** background tinted by context (colors come from the TaskNotes Context Colors plugin), stripe in the thread color; grey when there is no context.

The context list and new-entry defaults are in the `JSP_MY` block at the top of `main.js`.

## Releasing an update

1. Change `version` in `manifest.json` (for example `1.0.1`).
2. Create a GitHub release whose tag is exactly that version (no `v`), and attach `main.js`, `manifest.json` and `styles.css`.
3. In Obsidian, run **BRAT: Check for updates to all beta plugins**.

Only one of this plugin and the original Just Simple Planner should be enabled at a time.
