# custom/ - your own changes

Upstream Perlin files in this repository are never edited. Everything that is yours lives in
this folder, so an upstream update can never overwrite it.

How that is enforced:

- `.github/workflows/sync-upstream.yml` merges `theperlinproject/perlin` `main` into this repo's
  `main` every 6 hours, and on demand from the Actions tab.
- `.gitattributes` marks `custom/**` as `merge=ours`, and the workflow configures that driver too,
  so any conflict here keeps your version.
- After every merge the workflow compares the `custom/` tree before and after, and refuses to push
  if it changed at all.

## What goes here

Suggested layout, use what you need:

- `custom/patches/` - `.patch` files for changes that have to touch upstream files
- `custom/src/` - your own new source files, modules and assets
- `custom/notes/` - design notes, feature list, decisions

Keep new work in new files here rather than editing upstream files. If something genuinely has to
change inside an upstream file, write it as a patch in `custom/patches/` and apply it in the build
step, so the next upstream sync still merges cleanly.

## If upstream rewrites its history

A force-push or history rewrite upstream cannot be merged. The scheduled run then fails with a red
X and a log saying so, and pushes nothing. Fix it by running the workflow by hand
(Actions > Sync with upstream > Run workflow) with `reset_to_upstream` ticked: `main` is hard-reset
to upstream and this folder is copied back on top, so your work survives.

## One thing to know

GitHub pauses scheduled workflows after 60 days without repository activity. Normal upstream
commits keep it alive; if it ever goes quiet, open the Actions tab and run it once by hand.
