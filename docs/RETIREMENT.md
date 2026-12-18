# Checkout preservation status

**Status: public handoff pushed; private payloads backed up locally; restore unqualified.**
Audit date: 18 December 2026. Public destination: `Zanark/WhiskAndCrumbs`, `main`.
The owner permits public-safe publication but explicitly declines downloading
or creating a clone for validation. No deletion is performed.

The first normal push failed with GitHub403. The owner then explicitly authorized
the development manual's credential runner. It verified the `Zanark` account and
repository write access, pushed `6f2d391` and `4ff759a`, and independently confirmed
remote main `4ff759a2954a6a70fd96b7c5727617d880b79f9d`.
No credential was exposed, included in files or persisted in shared authentication.
This public follow-up records the resolved publication blocker without erasing it.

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

## Private backup, outside public Git

Following the owner's additional backup instruction, all31,292regular working-tree
files and five unreachable Git object payloads were preserved in an access-restricted
local archive **outside the checkout**. Content deduplication reduces
8,783,252,874logicalbytes to3,938,102,736archivebytes.
All16,538unique payloads were read back and SHA-256 verified. The private receipt
records exact paths/hashes; those details are not uploaded to this public report.

This is a **local backup, not an off-machine backup or encryption**. Keep it when
removing the source folder. The snapshot is based on `4ff759a`; later handoff
updates are on GitHub. A local extraction helper was supplied, but extraction
was not executed. A future restore must not overwrite newer files blindly.

## Not fully covered by a public clone

- Private original photographs, account-export material, screenshots, references
  and ignored historical intermediates remain off public Git. Their payloads are
  preserved in the local archive, not a private remote destination.
- A linked worktree uses the checkout's common Git directory. Its remote-reachable
  branch tip is not a backup of any external working changes or shared administration.
- Five unreachable Git blobs are outside public branch history; their payloads
  are preserved only in the private local archive.
- Native chat/session state, host configuration, credentials and permissions
  are not reproducible from the public context projection.
- No ADS/ACL/xattr preservation or atomic filesystem snapshot was performed.

The metadata-only audit enumerated 35,053 entries (32,089 files) and roughly
9.21 GB of logical bytes, with no enumeration errors or link boundaries.
This is not promised disk savings. Detailed filenames and dispositions stay in
the private out-of-checkout evidence, not this public report.

## Explicitly declined versus accepted loss

The owner declined clone/download validation. They did **not** accept losing
private originals or linked-worktree state. The external linked worktree was
clean when inspected, but its Git association still points at the original common
directory. Neither successful push nor archive readback proves an extracted
working restore. No whole-folder deletion, cold recovery or native chat/session
resumption is certified.
