# Checkout preservation status

**Status: source handoff committed locally; publication and retirement blocked.**
Audit date: 18 December 2026. Public destination: `Zanark/WhiskAndCrumbs`, `main`.
The owner permits public-safe publication but explicitly declines downloading
or creating a clone for validation. No deletion is performed.

The normal push of preservation commit `6f2d391` failed with GitHub403 because
the current account lacks write access. The new supplement is not in remote main.
No alternate authentication route was used. Publication requires repository
write access; this is separate from the unresolved private-original recovery.

## Preserved scope

- November baseline `71b605b` already contains source, prepared assets, tests,
  independent experiment, history/docs, exports and the original four context files.
- Six regression source snapshots are now selected as tracked fixtures, rather
  than depending on ignored historical working folders.
- `docs/agent-context/RECOVERY.md` is the requested compact single-file collection
  of current state, decisions and causal history; standard context entry points
  and `RESUME.md` make it discoverable.
- Existing local Node tests and a build into a separate output directory were
  exercised. This is **local source validation**, not a remote-only restore drill.
- Website files are not changed; this documentation/test-only publication should
  not trigger the path-filtered Pages workflow.

## Not safely covered by public Git

- Private original photographs, account-export material, screenshots and
  third-party references have no newly authorized protected remote backup.
- Ignored historical candidates, receipts and unique intermediate source may
  contain irreplaceable evidence. An inventory/checksum does not preserve payloads.
- A linked worktree uses the checkout's common Git directory. Its remote-reachable
  branch tip is not a backup of any external working changes or shared administration.
- Five unreachable Git blobs are outside public branch history and remain unreviewed.
- Native chat/session state, host configuration, credentials and permissions
  are not reproducible from the public context projection.
- No ADS/ACL/xattr preservation or atomic filesystem snapshot was performed.

The metadata-only audit enumerated 35,053 entries (32,089 files) and roughly
9.21 GB of logical bytes, with no enumeration errors or link boundaries.
This is not promised disk savings. Detailed filenames and dispositions stay in
the private out-of-checkout evidence, not this public report.

## Explicitly declined versus accepted loss

The owner declined clone/download validation. They did **not** accept losing
specific private originals, unreachable objects or linked-worktree state.
Therefore do not label this an exact backup or say the whole folder is safe
to remove, even after the reviewed supplement has been pushed.
