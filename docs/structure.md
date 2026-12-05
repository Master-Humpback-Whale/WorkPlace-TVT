# Repository Structure

A hand-maintained description of the repository layout. It covers the root
`package.json` manifest and the `docs/` directory. All paths are relative to the
repository root.

This snapshot is based on `main` at commit `1cdf1fd`, plus the change that adds this
file.

## Root layout

```text
WorkPlace-TVT/
├── README.md
└── docs/
    ├── inventory.md
    └── structure.md
```

## `package.json`

`package.json` is the Node.js package manifest. **The repository does not currently
contain a `package.json`** — not at the root and not in any tracked directory.
`git ls-tree -r HEAD --name-only` lists only `README.md` and the two files under
`docs/`, so there are no `name`, `scripts` or dependency entries to describe at this
snapshot.

When a manifest is added, this section should record:

- `name` and `version`
- `private` and `type`
- `scripts`
- `dependencies` and `devDependencies`

and the snapshot commit above should be updated.

## `docs/`

| File | Description |
| ---- | ----------- |
| `docs/inventory.md` | Entries in the repository root, with their type and purpose |
| `docs/structure.md` | This document: the root layout, the `package.json` status and the docs files |

`docs/` contains hand-maintained Markdown documentation. Nothing in the repository
generates it at build time.

## Refreshing this document

Run these commands from the repository root after the layout changes:

```bash
git ls-tree -r --name-only HEAD           # every tracked file
git ls-tree --name-only HEAD              # root entries
git ls-tree -r --name-only HEAD docs/     # files under docs/
```
