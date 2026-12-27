# umbrella-formulavize

A repository that pulls core formulavize packages as git submodules in
one checkout.

[Formulavize](https://github.com/formulavize/editor-formulavize) is a visual
workflow editor for **fiz**, a small language for describing directed acyclic
graphs: a recipe is parsed, compiled into a DAG and drawn as you type. Each
piece of that pipeline lives in its own repository and is published to npm on
its own. This repository adds no code of its own. It pins a set of those
repositories that belong together and puts them side by side, so you can work
across packages without cloning each one by hand.

## Getting started

```sh
git clone --recurse-submodules https://github.com/formulavize/umbrella-formulavize.git
```

Already cloned without `--recurse-submodules`? Run:

```sh
git submodule update --init
```

Then install and work inside whichever package you are changing. Each one is
its own pnpm project with its own lockfile; there is nothing to install at the
root.

```sh
cd editor-formulavize
pnpm install
pnpm dev
```

Requirements: **Node.js >= 26**, **pnpm >= 12**.

## What's inside

| Submodule                                                                                         | Package                                       | What it is                             |
| ------------------------------------------------------------------------------------------------- | --------------------------------------------- | -------------------------------------- |
| [`lezer-fiz`](https://github.com/formulavize/lezer-fiz)                                           | `@formulavize/lezer-fiz`                      | The Lezer grammar for fiz              |
| [`lang-fiz`](https://github.com/formulavize/lang-fiz)                                             | `@formulavize/lang-fiz`                       | CodeMirror 6 language integration      |
| [`compiler-frontend-fiz`](https://github.com/formulavize/compiler-frontend-fiz)                   | `@formulavize/compiler-frontend-fiz`          | source → AST → `Dag`, renderer-neutral |
| [`renderer-api-formulavize`](https://github.com/formulavize/renderer-api-formulavize)             | `@formulavize/renderer-api-formulavize`       | The renderer contract and registry     |
| [`renderer-cytoscape-formulavize`](https://github.com/formulavize/renderer-cytoscape-formulavize) | `@formulavize/renderer-cytoscape-formulavize` | The default Cytoscape.js renderer      |
| [`renderer-minimal-formulavize`](https://github.com/formulavize/renderer-minimal-formulavize)     | `@formulavize/renderer-minimal-formulavize`   | A text renderer; the reference plugin  |
| [`editor-formulavize`](https://github.com/formulavize/editor-formulavize)                         | `@formulavize/editor-formulavize`             | The browser editor app                 |
| [`cli-formulavize`](https://github.com/formulavize/cli-formulavize)                               | `@formulavize/cli-formulavize`                | `fviz`, the command line renderer      |

How they fit together:

```
lezer-fiz ─→ lang-fiz ─→ compiler-frontend-fiz ─→ renderer-api-formulavize
                                    │                        │
                                    └───────────┬────────────┘
                                                ▼
                     renderer-cytoscape-formulavize, renderer-minimal-formulavize
                                                │
                                                ▼
                                editor-formulavize, cli-formulavize
```

An arrow means "is depended on by". The editor and the CLI are the two hosts,
one in the browser and one on the command line. Both compile with the same
compiler frontend and resolve renderers through the same registry.

## Packages still come from npm

The packages depend on each other through **published versions from the npm
registry**, not through the folders next to them. If you edit `lang-fiz`, the
editor won't see the change until a new `lang-fiz` is published, or until you
install a packed tarball of it. [AGENTS.md](AGENTS.md) explains why, and how to
test a change across packages before publishing.

## Updating the pinned versions

The umbrella records one specific commit for each submodule. To move every
submodule to the latest `main` of its repository:

```sh
git submodule update --remote
git add -A && git commit -m "build: bump submodules"
```

## Contributing

Changes to a package belong in that package's repository: open the pull request
there. Pull requests here are for the umbrella itself, such as these docs or
bumping the pinned versions. Commits follow
[Conventional Commits](https://www.conventionalcommits.org).

Each package's README covers how to use it, and its `AGENTS.md` holds its
design notes.
