A CVE scanner only reports a package once someone has published an advisory for it. Celmis also runs seven checks that need no advisory: they read your manifests, lock files and pull request diffs and decide from the files alone. They catch install scripts, git and tarball dependencies, lookalike names and lock files that no longer match their manifest. A lookalike name is flagged as a suspect with the reason attached. It is never called malicious.

## What a CVE scanner cannot tell you

A scanner answers one question: does this package version match a published advisory? A package that was uploaded yesterday to imitate a popular one has no advisory. A lock file edited by hand has none either. Neither does a dependency that runs a shell command the moment you install it.

Celmis keeps these provenance questions apart from vulnerability counts. They are findings about where code comes from and what runs when it arrives, so they sit in their own block and never raise the vulnerability total.

## The seven checks

No language model takes part in deciding that something is wrong. Each check reads files.

| Check | Reads | Catches |
|---|---|---|
| `install_script` | `package.json` lifecycle hooks | code that runs at install time |
| `python_build_hooks` | `pyproject.toml`, `setup.py` | build-time code execution in a Python package |
| `cargo_build_script` | `Cargo.toml` | a crate with a `build.rs` |
| `non_registry` | manifests and lock files | a dependency from a git URL or tarball, not a registry |
| `suspect_name` | the dependency list | a name one edit away from a popular package |
| `lock_drift` | manifest against lock file | a lock file that no longer matches the manifest |
| `cross_repo_drift` | the pull request diff, then sibling repositories | a constant changed in one repository and left behind in others |

For npm, the install hooks checked are `preinstall`, `install`, `postinstall`, `prepare` and `prepublish`. The check also reports direct dependencies that the lock file marks as having an install script. An install hook in your own manifest is reported with its line and the script text.

## Before you start

- A running Celmis install with the repositories indexed. The [guide](/docs/guide/) covers install and connecting a forge.
- Manifests and lock files committed to the repository. Lock parsers exist for `package-lock.json`, pnpm, yarn, Poetry and `Cargo.lock`. Without a lock file the drift check has nothing to compare.

## Steps

1. Run the dependency audit on a repository. The first six checks run with it, over subprojects that have a `package.json`, `pyproject.toml` or `Cargo.toml`, up to eight per file type, shallowest first. `cross_repo_drift` runs during pull request review, not in the audit. The folders `node_modules`, `.git`, `vendor`, `dist`, `build`, `.venv`, `venv`, `target` and similar are skipped.
2. Open the audit result and read the hygiene block, not the vulnerability list. Each finding names the kind, the package, the manifest and, where it can be found, the line.
3. For a `suspect_name` finding, read the reason. It names the popular package your dependency sits one edit away from. Check the name against what you meant to install. If it is correct, no action is needed.
4. For `install_script` and `non_registry`, decide whether you trust that source. Many legitimate packages build native code. The check says that code runs at install time. It does not say the code is harmful.
5. For `lock_drift`, regenerate the lock file from the manifest in a branch and review the difference. The check reports a declared package missing from the lock, a direct dependency present in the lock but absent from the manifest, and an exact pin that disagrees with the locked version.
6. The same audit also covers known vulnerabilities. Celmis runs OSV-Scanner plus `pip-audit`, `npm audit`, `govulncheck` and `cargo audit` where installed, and treats their output as an input. The result can be exported as a CycloneDX SBOM.

## Limits

- `suspect_name` compares names with a fixed list of popular packages for npm, PyPI and crates.io, and counts only a difference of one edit: one character inserted, removed or changed, or two neighbouring characters swapped. It does not rank popularity and does not look at a package's contents or publisher. A typosquat of a package not on the list passes. For scoped npm names (`@scope/name`) the scope is ignored and only the part after it is compared. Names shorter than four characters are skipped.
- The check is conservative and works offline. A name that is not flagged is not thereby safe.
- `install_script` and `non_registry` show where code could come from. They do not read what the script does.
- Findings are capped at 60 per kind per repository. An audit stores at most 150 of them, and the page lists the first 60, so a repository with a badly stale lock shows some rows, not all of them.
- A `yarn.lock` is a flat table with no notion of direct dependencies, so the check reports declared packages that are missing from it but not extra ones.
- Hygiene findings are not a CVE count. Do not read a clean hygiene block as a clean audit, or the reverse.
- The CVE half of the audit contacts OSV and the package registries. The file checks above do not need the network.

## Troubleshooting

**No hygiene findings at all.** Check that the repository has a manifest the walker recognises, outside the skipped folders. A repository with no lock file produces no drift findings.

**A flagged name is correct.** Leave it. The finding says only that the name resembles another.

**Too many drift rows.** Regenerate the lock file in one commit. The rows were identical in shape and come from one stale lock.

## Related

- [SBOM and dependency audit](/self-hosted-sbom-dependency-audit/) for CycloneDX and CVE results.
- [Evidence pack](/evidence-pack-dependency-audit/) for the exported audit results with a hash manifest. Celmis does not claim that a filing built from it is adequate.
- [Breaking change detection across repositories](/breaking-change-detection-across-repositories/) for how the cross-repository check reads contracts.
