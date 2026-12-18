# Immutable cream review baselines

These six owned JavaScript source snapshots were previously read from ignored
working folders. Keep them immutable: changing a reference to match a regression
would invalidate the comparison.

| Folder | Reference role |
|---|---|
| `pre-contact` | Original separate-pass material before shared cursor contact |
| `pre-groups` | Interactive controller before smaller separating groups |
| `pre-spawn-shapes` | Smaller-group controller/material before irregular click shapes |
| `pre-population` | Controller/material before half-count peak-free cross-parent grouping |

`tests/cream.test.mjs` and the cream browser reviewers use these tracked files.
The fixture manifest binds normalized LF bytes so Git's CRLF checkout conversion
does not masquerade as a source change. No private photos, traces, credentials
or original session data are included.
