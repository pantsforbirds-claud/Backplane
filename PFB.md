# Pants for Birds fork of Backplane

CoolNamesAllTaken/backplane is our fork of [BackplaneWorks/Backplane](https://github.com/BackplaneWorks/Backplane).
It is staged on pantsforbirds-claud/Backplane until the owner moves it there
(claud t-1631 `migrate.sh`); the KiCad runtime and KiStack forks stay on pantsforbirds-claud.
We fix bugs and add features here; we don't file issues or PRs upstream. We don't build the hub, app or
installers. What the claud fleet takes from a release of ours is the signed manifest and, at its commit,
the KiCad runtime pin, the KiStack pin and the bundled skills (claud: `agents/backplane/backplane.py`).

| Branch / tag | What |
|---|---|
| `pfb/main` (default) | Our line: upstream **releases** (not upstream `main`), plus our commits. |
| `main`, … | Upstream's branches as forked; never pushed to. |
| `sync/upstream-<date>-<sha>` | Weekly merge of upstream's newest release tag (`pfb-upstream-sync.yml`), one PR each; a conflict gives a draft PR from `…-conflict`. Never merged automatically. |
| `v<upstream>-pfb.<n>` | Our release: a signed `manifest.json` only (`pfb-release.yml`). Protected tags. |

## Our pieces

- KiCad runtime: [pantsforbirds-claud/Backplane_KiCad](https://github.com/pantsforbirds-claud/Backplane_KiCad)
  (`native/host/src/kicad/install.rs`: `FROM` and the `LINUX` pin; only Linux x86_64 is built).
- KiStack: [pantsforbirds-claud/kistack](https://github.com/pantsforbirds-claud/kistack) (`scripts/kistack.py`
  `REPO`; `python3 scripts/kistack.py bump <commit>` vendors it into `deploy/kistack`).
- Release key: ed25519, public half in `deploy/pfb-release.pub`, private half only in the repo secret
  `PFB_RELEASE_KEY` (+ `PFB_RELEASE_KEY_ID`) and the owner's offline backup. Upstream's hub trusts only
  upstream's key (`native/host/src/update/rel.rs`); we don't ship a hub, so that is unchanged.

## Workflows

Ours are `pfb-*`. Upstream's (`ci.yml`, `release.yml`, `nightly.yml`, …) are **disabled** in this repo:
`release.yml` would run on our `v*` tags, and `nightly.yml`/`e2e-sizes.yml` on a schedule.

- `pfb-upstream-sync.yml`: Mondays 06:00 UTC and on demand.
- `pfb-release.yml`: tag `v<x.y.z>-pfb.<n>` on `pfb/main`. It checks the KiCad pin against that
  release's `SHA256SUMS` and size, checks `deploy/kistack`, and checks that the key matches
  `deploy/pfb-release.pub`, then publishes `manifest.json` + `.sig` + `.keyid`. With no key it fails and
  publishes nothing. `workflow_dispatch` (`tag`) releases a tag that was pushed earlier.

## Cutting a release

1. Pin a new KiCad runtime, if there is one: the `LINUX` line of `install.rs` (version, release, asset,
   sha256 from its `SHA256SUMS`, size).
2. New KiStack, if there is one: `python3 scripts/kistack.py bump <commit of pantsforbirds-claud/kistack pfb/main>`.
3. Commit and push to `pfb/main`, then `git tag v0.16.5-pfb.2 && git push origin v0.16.5-pfb.2`.
4. In claud: `python3 agents/backplane/backplane.py bump --pr`.

## KiCad runtime pin

`native/host/src/kicad/install.rs` `LINUX` names our Backplane_KiCad fork's Linux build (`FROM`), e.g.
`10.99.0-bp.13.5-pfb.2`: upstream bp.13.5 plus #36 (glycin-free gdk-pixbuf, so the GTK GUI runs on a
server) and #37 (pfb.1), plus our co-edit fixes (pfb.2, Backplane_KiCad PR #1: UndoAgentChange takes back only
the caller's own changes, a launcher-claimed session owner may take back agents' changes, undo records name
the caller and the change, `undone` notices; capability `coedit-undo-actor`). Only Linux is built by us; `MAC` and `WINDOWS` still name upstream's builds and are
not used by claud. `pfb-release.yml` refuses to sign a commit whose LINUX pin is not in its release's
`SHA256SUMS` at that size.
