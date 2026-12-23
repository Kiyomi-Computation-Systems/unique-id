# ADR-0011: The package is published on Akku, and checked by installing it as a consumer would

- **Status:** Accepted. On 2026-12-22 the owner asked to prepare the Akku release, making
  sure the test and site files stay out of the package, the way the sibling repositories
  do it. The rest was chosen with the work, and the owner accepted the whole record on
  2026-12-22, after the merge.
- **Date:** 2026-12-22
- **Scope:** what the package ships (`.akkuignore`, `.gitattributes`' `export-ignore`,
  `Akku.manifest`); `scripts/akku-tool.lock`, `scripts/akku`, `scripts/check-akku`,
  `scripts/akku-publish` and `scripts/check-akku-publish`; the Makefile's `akku-deps`,
  `check-akku` and `check-akku-publish`; CI's `linux` job; how a release is published
- **Related:** ADR-0002 and ADR-0008, the package's one dependency; ADR-0009, whose
  `Akku.lock` and `scripts/fetch-akku-lock` this reuses; jsonparse's ADR-0022, whose
  tooling this copies

## Context

0.1.0 was tagged on 2026-11-23 and not published: `akku publish` signs with the release
key, so it waited for the owner. Akku 1.1.0 installed it by hand into a clean project
that day, with the three libraries and the LICENSE alone. Nothing has held that since.

Akku's archive serves a package as `git archive` of its tag. What lands on a consumer's
library path is what Akku 1.2.0's scanner keeps of it:

- it skips any path through a `test` or `tests` directory, and some files named for
  tests;
- it installs a program only from a `bin/`, `demos/` or `programs/` directory;
- it drops each name `.akkuignore` lists, file or directory, at any depth;
- for a library with a one-part name, `(unique-id)`, it adds `unique-id/main.sls`, a
  link to `unique-id.sls`, which is where Racket looks.

The repository holds libraries outside `src/`: the site generator's under `site/`, the
audits' and their fixtures' under `tools/`, one fixture a program under a `bin/`, and
`(unique-id-testing)` under `tests/`.

Akku 1.2.0 came out on 2026-10-25 with a new archive signing key, and 1.1.0 knows only
the old one. jsonparse published 0.2.0 with Akku 1.2.0, a `make check-akku`, a
`scripts/akku-publish` and a test of it. byte-machine and chez-cmark-gfm hold their
packages with a `check-akku` too.

## Decision

1. **The package is `src/`'s libraries and the LICENSE.**
   - `.gitattributes` keeps `.plans` and `AGENTS.md` out of the archive, as it already
     did. The suites, the tools and the site ship in the archive, as the siblings' do.
   - `.akkuignore` is unchanged. Dropping each of its names in turn shows what it does
     today: without `site` or `tools`, their libraries land on every consumer's path.
     `tests` Akku skips itself, and the rest change nothing. They stay in case Akku's
     rules change.
2. **Akku is 1.2.0,** as jsonparse's: `scripts/akku-tool.lock` pins its tarball by
   sha256, `make akku-deps` fetches it with `scripts/fetch-akku-lock`, and
   `scripts/akku` runs it from source on `$CHEZ`, with its data and cache under
   `build/`.
3. **`make check-akku` installs the package as a consumer would.** It is jsonparse's
   check in one phase, since nothing here runs in a container.
   - The package is `git archive` of the working tree, through `git stash create`, or
     of `AKKU_REF`. chez-srfi is `git archive` of its submodule at the pin.
   - Both install, offline, into a consumer project of its own under
     `build/check-akku/`. In this checkout `akku install` would take the package as its
     root project, which Akku does not filter.
   - It fails unless the archive leaves out `.plans` and `AGENTS.md`; the package
     installs exactly the libraries git tracks under `src/`, `unique-id/main.sls` and
     the LICENSE; chez-srfi installs a library; and a program using all three
     libraries prints what it should on Chez and on Guile, with only the library path
     `.akku/bin/activate` sets. jsonparse's runs on Chez alone.
   - CI's `linux` job runs it on amd64 and arm64.
4. **`scripts/akku-publish` publishes:** jsonparse's script, for unique-id. It clones
   the repository fresh at the tag, and signs through a `gpg` that adds `--local-user`
   with the Kiyomi Computation Systems release key, after a probe signature proves that
   key signs. `Akku.manifest` gains `(location (git URL))`, the repository it clones.
   `make check-akku-publish` is jsonparse's test of it, 16 checks with scratch keys, a
   scratch repository and a `curl` that sends nothing. CI runs it.
5. **0.1.0 is published from its tag, as it is.** `make check-akku AKKU_REF=v0.1.0`
   passes, and its `src/`, `.akkuignore` and `.gitattributes` are `main`'s. Its
   manifest has no location, so Akku records the clone's remote, which is the same
   GitHub URL; jsonparse's 0.2.0 went out the same way.
6. **Publishing a release**, after the tag is pushed:
   1. `make check-akku AKKU_REF=vX.Y.Z` passes;
   2. the owner says to publish, and `scripts/akku-publish` runs on the host that holds
      the release key;
   3. once the index lists the version, `akku install unique-id` in an empty directory
      installs it;
   4. `README.org` and `docs/` then lead with `akku install unique-id`.

## Consequences

- **The docs keep leading with a clone** until the index lists 0.1.0.
- **`make clean` means `make akku-deps` again.**
- **CI fetches Akku's tarball from GitLab** on every run of the `linux` job, so an outage
  there fails it.
- **`make check-akku` installs chez-srfi at the pin**, not the newest one Akku would
  choose for a user, as the suites do.
- **A new library outside `src/` fails `make check-akku`** until `.akkuignore` names its
  directory.
- **Moving to a newer Akku** is a new tarball, sha256 and signature check in
  `scripts/akku-tool.lock`.
