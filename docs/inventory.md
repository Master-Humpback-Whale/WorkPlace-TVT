# Repository Root Inventory

A list of the entries in the repository's root directory, for a quick overview of the
project layout. Paths are relative to the repository root.

| Entry | Type | Description |
| ----- | ---- | ----------- |
| `README.md` | file | Project overview and the roles of the executor and dispatch accounts |
| `docs/` | directory | Documentation directory, which contains this inventory (`docs/inventory.md`) |

## Keeping this list up to date

The list reflects the branch that introduced this file, which is based on `main` at
commit `90efd36`. Update the list whenever an entry is added to or removed from the
root.

`git ls-tree --name-only HEAD` prints the tracked entries at the root. Entries that
exist but are not committed yet do not appear there; `git status --short` lists them,
along with changes elsewhere in the repository.
