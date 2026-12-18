# Resume Whisk & Crumbs development

Start with **[the consolidated context backup](docs/agent-context/RECOVERY.md)**.
It supersedes obsolete "current" statements in the long historical context.
The existing README intentionally remains image-only.

## What is available

`web/`, `content/`, prepared `assets/`, `scripts/`, `tests/`, the independent
`experiments/cream-metaballs/`, historical `TODO/` and `docs/`, and artwork
`exports/` were already tracked by baseline `71b605b`.
The recovery supplement adds the previously ignored cream regression baselines
under `tests/review-baselines/` and redirects their consumers.

## Minimum local workflow

Use Node.js 22+ and Python 3.10+; the Node build/test suite has no npm dependencies.
From the repository root in PowerShell:

```powershell
npm test
node .\scripts\build-site.mjs --out .\.local\recovery-build
python .\scripts\serve_site.py --port 4173
```

The server serves the checked-in `site/` only, not the source root. The alternate
build command writes a separate candidate; compare it before any intentional
`npm run build` updates `site/`. The builder validates prepared-media hashes and
refuses unexpected files rather than deleting them.

Optional browser/image work needs Pillow, numpy, Playwright and an available
Microsoft Edge browser; original-image processing additionally uses the declared
sticker requirements and requires privately preserved originals. No optional
package installation or model download is needed merely to read/edit source or
run the Node suite. Do not infer sensor/device qualification from emulation.

```powershell
python .\scripts\review_site.py --url http://127.0.0.1:4173/ --output .\.local\new-site-review
python .\scripts\review_entrance.py --url http://127.0.0.1:4173/ --output .\.local\new-entry-review
```

Run browser suites sequentially and use new evidence directories.
Cream reviewers now obtain before-version source from tracked test fixtures.
Some media/import/artwork tests still require historical private inputs; their
absence is a real limitation, not permission to fabricate or skip results silently.
`docs/RETIREMENT.md` records that boundary.

## Navigation

| Area | Entry |
|---|---|
| Current decisions/history | `docs/agent-context/RECOVERY.md` |
| Workstreams | `TODO/00_INDEX.todo`, then the relevant numbered `.todo` |
| Builder/public allowlist | `scripts/build-site.mjs` |
| Business configuration | `content/site.json` |
| Catalogue and covers | `content/cakes.json`, `content/notebooks.json` |
| Prepared photo/sticker records | `assets/images/cakes/manifest.json`, `assets/images/cake-stickers/manifest.json` |
| Site interaction | `web/main.mjs`, `web/notebooks.mjs` |
| Entrance/tilt | `web/entrance.mjs`, `web/bakery-*.mjs` |
| Cream controller/material/base | `web/cream*.mjs` |
| Current campaign | `exports/website-launch-20261011-fewer-smooth-groups/` |
| Deployment | `.github/workflows/pages.yml` publishes only `site/` |

This handoff does not restore credentials, tool grants, native session identity
or private original files. The owner explicitly declined a fresh-clone/download
restore drill. No repository folder has been deleted or certified safe to delete.
Private originals and ignored historical working files were separately archived
outside the checkout with complete payload hash readback. Keep that local archive;
it is not in GitHub and must be restored separately when original media is needed.
Public source publication succeeded after the owner's explicit credential-runner
authorization. `docs/RETIREMENT.md` distinguishes that success from untested recovery.

The compact handoff is not a full technical-book or rendered development-journal
edition. Existing project guides and the consolidated causal journal are retained;
no new PDF/book generation was performed for this publication-only task.
