# rbx-download

This repository only holds the releases of **rbx-download**, so that Rokit and mise can install it by name. The source code, the issues and the documentation live in [rbx-forge/kaji](https://github.com/rbx-forge/kaji/tree/main/tools/rbx-download).

Documentation: <https://rbx-forge.github.io/kaji/rbx-download/>

## Install

With [Rokit](https://github.com/rojo-rbx/rokit):

```sh
rokit add rbx-forge/rbx-download
```

With [mise](https://mise.jdx.dev):

```sh
mise use --pin github:rbx-forge/rbx-download
```

## Where the releases come from

Each release here is a copy of the release `rbx-download-vX.Y.Z` of rbx-forge/kaji, with the same archives, made by kaji's release workflow. Check an archive with:

```sh
gh attestation verify rbx-download-v0.0.0-x86_64-pc-windows-msvc.zip --repo rbx-forge/kaji
```

Releases before 0.4.4 were built in this repository: verify those with `--repo rbx-forge/rbx-download`.

Report bugs and ask questions in [kaji's issues](https://github.com/rbx-forge/kaji/issues), with `rbx-download:` at the start of the title.
