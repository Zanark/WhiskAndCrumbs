# Whisk & Crumbs: consolidated public recovery backup

Public-safe edition, 18 December 2026. This is the single compact collection of
current state, durable decisions and causal history for continuing development.
It is **not** a byte-exact archive of private inputs or native chat history.
Use it before older context notes, whose "current" sections describe earlier releases.

## State

- Repository: **Zanark/WhiskAndCrumbs**, default branch `main`.
- Public site: <https://zanark.github.io/WhiskAndCrumbs/>.
- December baseline: `71b605b3d56e503d8ccfc869fc47d7cbbf9711b8`, already present
  on remote main before this preservation task. It added authoring material to
  the earlier generated-site repository.
- Latest functional release recorded by the project:
  `d5426bec9208834d8e9bd779ebca7d2b1d6095be`, Pages run `38134100596`,
  source asset version `79f160338f1a`. These are **October historical receipts**,
  not December browser or physical-phone qualification.
- Workstreams 01-88 are historical completed or superseded feature work.
  Do not repeat their deployment commands, import rejected assets, or interpret
  an old pending paragraph as a new task. Workstream 89 concerns preservation.
- Current functionality: skippable illustrated entrance with gesture-only bell,
  optional phone-orientation look-around, reactive fabric awning, six category
  notebooks, 148 reviewed product photographs, native enlarged-photo viewer,
  direct messaging handoff, animated cream with accessible pause and static fallbacks.
- No new website feature or visual redesign is requested by this preservation task.
- The owner explicitly **declined download/fresh-clone validation**. No cold
  restoration or deletion-readiness claim follows from a successful push.

### Publication versus source

`web/` and `content/` are authoring inputs. `site/` is generated and is the only
Pages artifact. The workflow triggers on `site/**` and its own workflow file,
not ordinary documentation/test changes. Publishing recovery documentation
does not require redeploying an unchanged website.

The November baseline already tracks source, tests, prepared assets, masks,
experiments, historical TODOs/docs, artwork exports and four context documents.
The December supplement preserves six owned regression snapshots that had
remained ignored, redirects their consumers, and adds this compact handoff.
Do not upload the entire ignored working directory.

## Memory: approved product and engineering decisions

### Identity, content and access

- Display name and wordmark: **Whisk & Crumbs**; descriptor:
  **Home-baked vegetarian cakes**. Canonical branding comes from `content/site.json`.
  Escape the ampersand in HTML. Account remains `homemadevegcakes`; the repository
  and public path use singular `WhiskAndCrumbs`. Do not repeat earlier misspellings.
- Brand-name selection is approved; legal availability/trademark clearance is not established.
- Section order: home, original "Our little story", cakes, ordering.
  Navigation: Home, View cakes, How to order. No invented biography, prices,
  dietary guarantees, phone numbers, delivery promises, reviews, FAQs or message forms.
- Contact links hand off to messaging. A click never confirms an order.
  Instagram may require login and cannot receive a site-prefilled DM.
- Readability is fundamental: DM Sans body/control text, Courgette display face,
  visible focus, rem-based scaling, roughly 18px body/16px minimum helpers and
  48px primary targets. Do not shrink text to solve layout overflow.
- Main palette remains cream `#f5ebdd`, deep green `#34483a`, restrained terracotta.
  Notebook covers are extra-pale pink `#fbedf2`, not a site-wide pink palette.

### Catalogue and media

- 148 photos: 35 Birthday, 4 Tea, 32 Cream, 73 Decorated, 3 Doll, 1 Chocolate.
  Categories describe reviewed appearance/owner classification, not inferred ingredients.
- `content/notebooks.json` owns membership and cover selection.
  `content/cakes.json` owns labels. Prepared media manifests live under `assets/images/`.
- The Tea cover contains two physical cakes but is one photograph.
  Owner-confirmed Black Forest retains `cherry-curl-cake` in Cream.
- Chocolate cover uses a fixed five-piece composition, not a random reroll.
  The full assortment remains inside. Rejected archive records `archive-p032-d2ad0a0a`
  and `archive-p139-d4318fae` must not be silently reinstated.
- Preserve real photographic pixels, original source limitations and reviewed masks.
  Background removal/edge rounding is derivative-only; no reconstructed decorations.
  Full prepared images remain reachable. Source hashes are provenance, not a substitute
  for the original source photograph.
- Six top-bound notebooks have actual complete wire coils through rectangular slots,
  cream inner sheets, transparent outer gutters and opaque pastel action tags.
  The title/Back toolbar is below the full 40px spiral with 4px clearance.
- Four photos per full page: 2x2 normally, four across on short landscape screens.
  No vertical/horizontal dialog scrolling as an overflow workaround. Extreme
  viewport/text combinations expose the complete static fallback.
- One noninteractive weight note lists 1/2 KG to 3 KG in half-kilo increments.
  No selected weights, weight pages or per-photo ordering controls.
- Click/Enter/Space on a photo opens the viewer; native modified-click/no-JS
  destinations and focus return are retained. Right-side previous/next tags,
  keyboard arrows and optional upward drag on Next are alternatives.
- Page turns are 1800ms top-hinge planar rotation with synchronized shading,
  not a geometric curl. Preserve interrupted-turn cleanup and focus behavior.

### Entrance and awning

- A padded, grounded original storefront surrounds a single coherent illustrated
  3D room. It is not a photograph or a claim about actual premises.
- The wooden sign/nav retain original grain, raised cream lettering, original
  whisk mark and steady backlighting. No flashing, faded center mask or cream nav strip.
- The entrance waits for a user gesture, opens paired doors and attempts the bell.
  Never resume/unlock/replay blocked audio. Skip/native `#home` fallback must work.
- Direct links, reduced motion, forced colors, print, background tabs and short
  screens bypass the enhanced entrance. Release graphics resources on dismissal.
- Default camera is level: eye `[0,1.65,8.4]`, target `[0,1.65,-2.5]`.
  Keep the room supported on the floor, shared projection, fixed window lighting,
  validated light bake and matching static posters.
- Phone tilt auto-starts once only on eligible secure coarse-pointer browsers
  where no permission gesture is required. Else keep explicit permission approval.
  First valid sample calibrates; rotation recalibrates; opt-out/no-data do not
  auto-retry. No sensor storage/upload. Real-device approval remains unverified.
- Page awning is full-width original 1200x300 artwork with forty aligned rose/cream
  stripes and forty 15px-deep semicircular ends. Fixed hardware remains separate.
- Cloth responds near pointer and scroll, retains pinned rails and a 20px gutter,
  and eventually returns to exact idle. Scroll gusts linger about 20 seconds.
  No perpetual offscreen work or loss of the original static fallback.

### Cream, glass and pointer

- Production is explicitly enabled via the boolean `creamEffects` gate.
  `web/cream-model.mjs` remains identical to the independent experiment's base model;
  production changes belong in `web/cream.mjs`, not the study.
- Full content-column glass is `min(1344px, 100vw - 32px)` with inherited
  cream/green themes. No individual text masks/backplates; actual notebook/recipe
  paper stays opaque content. Tint is 30% cream / 84% green; blur scales 2-8px.
- Original etched bakery SVG stays full-strength, not multiplied by an extra
  8% opacity. Green etching uses brightness `.4`. Preserve reading contrast.
- Automatic primitive population is `ceil(previous automatic pieces / 2)`;
  retain complete selected groups and stable source-piece identities. All automatic
  peak parameters are zero. Free blobs form and leave seeded cross-parent clusters.
- Size multipliers against the immutable base model: ordinary groups 4/3,
  original largest groups 2/3, individual background droplets 2, spawned blobs 1.
  The group reductions correspond to 2/3 and 1/3 of the earlier interactive release.
  Canonical/joined size is distinct from the varying separated-group span.
- Largest-group classification uses original membership/radius, not shrunken
  size. Complete motion envelopes stay near outer edges, allowing 16px narrow /
  32px wide overlap into glass; offscreen decorative portions are intentional.
- Groups have seeded independent attraction/repulsion cycles. Avoid teleporting,
  per-frame random jitter, unbounded forces and cursor-driven anchor pushing.
- Pale strawberry cursor is `#ffe0ea`, base head fraction `.024`, living organic
  morph/stretch, eight-link trail, production length scale `.99`. Keep follow lag.
- Primary clicks must not hide the follower. Valid taps/clicks add stable
  soft noncircular strawberry shapes at the click location; nominal radius `.075`
  of the short axis. Newest eight survive; ninth replaces oldest. No persistent storage.
- Shapes must agree across silhouette, dome, tint, shadow and contact. Cursor/trail
  merge softly through a shared field; foreground contains only cursor/contact
  contribution, never an opaque crop of an entire background blob above text.
- Background motion continues while visible, including window blur and open
  native viewers. Viewers retain native pointers. Explicit Pause, reduced motion,
  hidden tabs, print, forced colors, entrance and graphics failure remain safeguards.
- Footer Pause and Alt+Shift+P share state. Controls must not float over text.
  Native pointer is hidden only after the actual replacement paint succeeds.
- 30fps ceiling, approximately two-million-pixel budget, bounded primitive capacity.
  Preserve context-loss recovery and version propagation across dynamic imports.

### Artwork and validation

- Root README remains exactly six linked landscape images with descriptive alt text.
  Public prose lives in ABOUT. The current art kit is
  `exports/website-launch-20261011-fewer-smooth-groups/`.
- Preserve actual full viewport/component captures and honest provenance.
  Instagram portrait phones appear only on images 01/06; middle posts are feature-led.
- Current composition flags: `--frosted-cream`, `--portrait-colour-variance`,
  `--portrait-tint-strength 0.3333333333333333`, `--raised-phone-glass`,
  `--no-portrait-light-bands`. No text-shaped masking; retain one continuous glass panel.
- Keep original/previous outputs immutable. Generating a kit never posts it.
- Run existing tests, sequential browser reviews and explicit allowlisted publication.
  A "moving" dataset is not sustained-motion evidence. Numerical/browser results
  are not human aesthetic, accessibility-device or native sensor approval.
- Historical image-view budgets are not reset by compaction. No new images were
  visually inspected during this preservation audit; private source images were
  not reclassified or approved for publication.

## Journal: causal milestones and lessons

Newest first; this is a compact narrative, not a raw conversation transcript.

### December 18: preservation exposes a hidden test dependency

The owner plans to remove the checkout and requests minimal GitHub recovery,
including one public-safe context backup. They then explicitly rule out a
download/new-clone validation drill. The audit finds November commit `71b605b`
already contains the authoring tree and original four context files; dumping
those again would add duplication, not recovery.

The meaningful gap is in tests and numerical reviewers that read historical
cream modules from ignored local working folders. Six small owned source
snapshots are promoted to `tests/review-baselines/`; consumers are redirected
without changing runtime output. Private originals/reference media and the
linked-worktree administration remain separate deletion blockers.

The supplement was committed locally as `6f2d391`, but its first GitHub push
returned403 for lack of write access. It was not published at that point; no
alternate credentials or permission changes were attempted without new authority.

**Later December18 correction:** at21:27the owner explicitly selected the development
manual's credential runner. It authenticated asZanark with repository write access,
and the prepared6f2d391/4ff759a commits were pushed. Remote4ff759a was independently
confirmed. No secret was printed or copied, no global authentication changed,
and existing commit attribution was not rewritten.

The owner's further backup instruction also authorized preserving local-only
material outside the checkout. A protected local content-deduplicated archive
now preserves31,292workingfiles and5unreachableGitobject payloads. All16,538unique
payloads were readback andSHA-256verified. The3.94GB archive stays private and
local; it is not a GitHub artifact or an executed cold restore.

### October 11: preserve constraints rather than accumulating visual changes

The owner first requests larger cream and a longer trail, then corrects 3x to
2x for background/spawns only. Largest groups move to edges; cursor contact
returns as smooth merging, not physical pushing. Later feedback reduces
ordinary groups to 2/3 and largest groups to 1/3 of that release, adds independent
separation/rejoining, halves click spawns and varies their outline. A later
population request halves automatic pieces, removes peaks and adds cross-parent
group formation while preserving eight user spawns.

The glass pattern disappeared because an extra 8% layer opacity multiplied
the SVG's already-subtle stroke alpha. Removing that multiplier and using a
green-theme brightness treatment restores visibility without text panels.
Phone tilt becomes default-on only where browser permission rules allow it.

### October 10: actual rendered evidence catches misleading success

The first production glass was too narrow and retained opaque text backplates.
It was replaced by full theme-bound panes. Visible-window blur had stopped the
clock; ambient and cursor eligibility were separated. Open notebooks/photos
retain motion with native pointers. Footer controls replace floating text overlap.

Some early local checks passed while a tiny-screen live motion sample failed.
Scaled frost and stronger theme-colored text fixed the actual composited result;
test thresholds were not reduced. A fixed 100ms cursor-return probe was replaced
by a first-actual-painted-frame assertion after a repeat diagnostic showed the
unsynchronized timing assumption. Failed reports are historical evidence, not passes.

The archive import reached 148 reviewed photographs, leaving two rejected masks
out. No fabricated images filled the difference. Earlier pending archive/cutout
notes became history, not unfinished current tasks.

### October 7-9: physical presentation without sacrificing fallback behavior

The wooden sign, grounded room, light bake, facade, neon glass emblems and
cloth awning were developed incrementally. A floating/compressed counter and
an illustrated hero window were rejected. The hero returned to plain cream;
the original story and recipe note remained. Notebook binding/title occlusion
was fixed by moving the toolbar below the complete spiral, not hiding coils.
Per-photo action clutter was removed; picture links and right-side page tags
became the catalogue controls.

Fresh HTML once loaded stale local CSS/modules because only the document URL
was cache-busted. Shared source versions and dependency query propagation fixed
the warm-cache failure. This lesson applies to future releases.

## Historical verification, not new certification

Recorded October completion: 205 Node cases; 28 local and 28 public mobile-emulated
tilt cases; full site and entrance checks. The preceding background/etching release
records 224 population, 108 formation, 15 etching-section, 388 contrast and 360
maximum-spawn progress checks. Original evidence remained private local receipts.
This backup retains conclusions and limits, not every screenshot, trace or prior
candidate. Do not claim these suites were rerun in a cold December clone.

## Losses, exclusions and continuation boundary

**Whole-folder deletion is not cleared.** Public source and prepared media are not
equivalent to all original inputs.

- [REDACTED: private source-media and reference inventory] Original photographs,
  screenshots, account-export material, reference artwork and unreviewed candidates
  are not added to public Git. Prepared JPG/WebP/sticker variants cannot recreate
  discarded source pixels or earlier masks exactly.
- [REDACTED: raw machine/session evidence] Full historical browser captures,
  private logs/receipts, local paths and host-session state are not consolidated
  here. Credentials/permissions must be obtained anew, never restored from text.
- Ignored model/environment caches are not uploaded. No cold reconstruction
  recipe for every ignored intermediate has been exercised.
- A linked Git worktree depends on this checkout's common Git directory.
  Five unreachable Git blobs were found; their recovery/ownership is unresolved.
- Private originals now have an access-restricted local archive outside the deletion
  scope, with payload readback verification. There is no off-machine/private-remote
  backup or executed extraction test. No private data is encoded into public Git.
- A Git push proves neither recovery of missing originals nor native chat resume.
  The owner declined the cold-restore drill, not loss of the private archive.

Keep the supplied external archive and receipt. Clone-only continuation covers
public source and prepared assets; full historical/source-photo work additionally
needs that private archive. The clean linked worktree must be deliberately
reassociated or recreated if its original common Git directory is removed.

## Resume instructions

Read this file, `RESUME.md`, then current source and the relevant numbered TODO.
Start with `npm test` and a build into a **new output directory**, not a blind
overwrite of `site/`. Never execute historical publishing helpers automatically.
Keep the public website unchanged until a concrete new edit is requested.
If source-photo regeneration or historical evidence matters, retain/recover its
originals from an explicitly authorized protected destination before proceeding.
Do not register an active context base, restore permissions or replay inboxes
merely because this public document exists.
