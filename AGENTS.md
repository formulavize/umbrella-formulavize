# AGENTS.md

Notes for working in `umbrella-formulavize`. Read this before changing anything
at the root, and before any change that crosses from one package into another.

## What this repository is

An umbrella of git submodules, one per formulavize package. **It contains no
code of its own**, and it is deliberately not a monorepo. Every submodule is a
separate repository with its own CI, its own npm package and its own
`AGENTS.md`. Each submodule's `AGENTS.md` is the
authority on that package. This file only covers what no single package can
see: how the packages relate, and how the umbrella holds them.

| Submodule                        | Depends on (`@formulavize/*`)                               |
| -------------------------------- | ----------------------------------------------------------- |
| `lezer-fiz`                      | none                                                        |
| `lang-fiz`                       | `lezer-fiz`                                                 |
| `compiler-frontend-fiz`          | `lang-fiz` (peer)                                           |
| `renderer-api-formulavize`       | `compiler-frontend-fiz` (peer)                              |
| `renderer-cytoscape-formulavize` | `compiler-frontend-fiz`, `renderer-api-formulavize` (peers) |
| `renderer-minimal-formulavize`   | `compiler-frontend-fiz`, `renderer-api-formulavize` (peers) |
| `editor-formulavize`             | `lang-fiz`, the compiler, the contract, both renderers      |
| `cli-formulavize`                | `lang-fiz`, the compiler, the contract, both renderers      |

The editor and the CLI are the **hosts**: they supply the one copy of the
compiler frontend and its peers, and register renderers. Everything below them
is a library.

## Where a change belongs

- **A change to a package goes in that package's repository.** Commit and push
  it in the submodule, open the pull request against the submodule's own repo,
  and only then bump the pointer here.
- **The umbrella's own commits are small:** these docs, `.gitmodules`, and
  submodule pointer bumps. Don't add source, shared config, or scripts that a
  package needs in order to build. CI checks out each package on its own,
  without the umbrella, so a package that only works inside it is broken.
- **Package boundaries are load-bearing.** The compiler and the renderer
  contract hold no renderer vocabulary. All Cytoscape vocabulary lives in
  `renderer-cytoscape-formulavize`. `node:fs` stays out of the compiler. Each
  package's `AGENTS.md` lists its own rules; read the one you are changing.

## No workspace at the root, on purpose

There is no `package.json` or `pnpm-workspace.yaml` at the root, and don't add
one. **Install and run commands inside the submodule you are working on**:

```sh
cd editor-formulavize && pnpm install && pnpm test
```

That matches how each repo's CI installs: `actions/checkout` of one repo, then
`pnpm install --frozen-lockfile`. Every submodule except `lezer-fiz` has its own
`pnpm-workspace.yaml` (holding `allowBuilds` and `minimumReleaseAgeExclude`) and
its own `pnpm-lock.yaml`. A root workspace would take over all of them: pnpm
would write one lockfile at the root and leave each package's lockfile stale.
CI would then fail on whatever the root lockfile hid.

**If this checkout sits inside a directory that has its own
`pnpm-workspace.yaml`**, pnpm walks up from a submodule, finds that outer root,
and writes the _outer_ lockfile. The `--ignore-workspace` rules in
`editor-formulavize/AGENTS.md` and `cli-formulavize/AGENTS.md` apply then.
Keep in mind that the flag also discards the submodule's own
`pnpm-workspace.yaml` settings. A standalone clone of the umbrella doesn't have
this problem.

## Sibling packages resolve from npm, not from here

The submodules sit side by side, but every `@formulavize/*` dependency still
resolves **from the npm registry**. Editing `compiler-frontend-fiz/src` changes
nothing in `editor-formulavize` until that package is published.

Don't fix this with `workspace:*` or `link:`. Each submodule is its own
workspace root, so `workspace:*` reports the sibling "not present in the
workspace". A linked directory brings its own `node_modules` with its own copy
of the compiler frontend. Two copies make `Dag` two unrelated types (`TS2345 …
separate declarations of a private property 'id'`), and two copies of
`@lezer/common` or `@codemirror/state` break `instanceof` on `Tree` and
`TreeCursor`.

To test an unpublished change across packages, **pack it and install the
tarball**, which reproduces what the registry will serve:

```sh
cd renderer-api-formulavize && pnpm pack --pack-destination /tmp/tb
# point the consumer's dependency at file:/tmp/tb/<name>-<version>.tgz
cd ../editor-formulavize && pnpm install
ls -d node_modules/.pnpm/@formulavize+compiler-frontend-fiz*   # more than one = duplicate peer
```

Restore the `^x.y.z` range before committing.

## Release order

A change that crosses packages ships from the bottom up. Each consumer can only
take a version that is already on npm:

1. `lezer-fiz`
2. `lang-fiz`
3. `compiler-frontend-fiz`
4. `renderer-api-formulavize`
5. `renderer-cytoscape-formulavize`, `renderer-minimal-formulavize`
6. `editor-formulavize`, `cli-formulavize`

The compiler, the contract, both renderers, the editor and the CLI release
through their own release-please pull requests; `lezer-fiz` and `lang-fiz` are
published by hand. After a
dependency is published, regenerate the consumer's lockfile. pnpm's
`minimumReleaseAge` refuses a fresh version unless it is listed in that
consumer's `minimumReleaseAgeExclude`. Each package's `AGENTS.md` covers the
details.

A renderer that both hosts ship is registered in **both**: the editor's
`src/renderers/defaultRenderers.ts` and the CLI's `src/headlessRenderers.ts`.

## Working with the submodules

- **Clone:** `git clone --recurse-submodules <url>`, or
  `git submodule update --init` after a plain clone.
- **Submodules check out a detached `HEAD`.** Before committing inside one,
  run `git switch main` (or switch to a feature branch), or the commit is left
  on no branch.
- **Push the submodule before the umbrella.** A pointer to a commit that only
  exists locally makes `git submodule update` fail for everyone else.
- **Bump a pointer** by checking out the commit you want inside the submodule,
  then `git add <submodule>` and commit here. To take every submodule's latest
  `main`, run `git submodule update --remote`.
- **`.gitmodules` uses HTTPS URLs** so anyone can clone without SSH keys. To
  push over SSH, change the submodule's own remote with
  `git -C <submodule> remote set-url origin git@github.com:formulavize/<repo>.git`,
  and leave `.gitmodules` unchanged.
- **`git status` here shows `m <submodule>`** when that submodule has
  uncommitted changes. That is the submodule's state, not the umbrella's;
  commit them in the submodule.

## Commits

Conventional Commits, in the umbrella and in every submodule. The editor
enforces it with commitlint and a PR-title lint, and release-please reads it to
version the packages that use it. Pointer bumps here are `build:`, for
example `build: bump renderer-api-formulavize to 1.0.0`.
