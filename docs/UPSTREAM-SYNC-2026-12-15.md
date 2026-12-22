# Upstream sync — 2026-12-15

Fork `jphein/leihbase` against upstream `leihbase/leihbase` (default branch
`next`). Read on 2026-12-15 at 08:46 PST from a fresh clone. Read-only: nothing
was opened upstream from this triage.

**Who upstreams:** the luna-carcoop lane, with luna-deadlines copied, gets this
list before anyone opens an upstream PR, so nothing goes up twice.

## Where the fork stands

| Line                           | Head                                                                         | Against upstream                                                                                                |
| ------------------------------ | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `next`                         | 7e2338e (2026-12-04, "Merge pull request #93 from icraig-afk/feat/uk-dates") | Identical to `upstream/next` (7e2338e); **0 fork-only commits**                                                 |
| `ubox0/v2.7.0` (deployed line) | ac58d89 (2026-12-13)                                                         | 3 fork-only commits on tag `v2.7.0` (6015c02, 2026-11-12); upstream `next` is **41 commits ahead** of that base |

Upstream tags: `v2.7.0` is the newest release. `deploy-20261213` is the fork's
own deploy tag, not an upstream release.

## The fork's own commits on the deployed line

All three are image hygiene from the 2026-12-13 image scan. None is upstream
yet: `upstream/next` still has no `overrides:` in `pnpm-workspace.yaml`, still
downloads the PocketBase 0.38.2 release zip onto `alpine:latest`, and still runs
`node:22.23.2-alpine3.24` with npm in the runtime image.

| Fork commit                                                                  | What                                                                                                                      | Generic?  | Candidate                                                                                                                                                                    |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| f3d152e `build(deps): pin patched devalue, vue-i18n/@intlify, source-map-js` | `overrides:` in `pnpm-workspace.yaml` plus the lockfile                                                                   | yes       | **1, strongest:** small, security-only. Re-check the versions against upstream's lockfile at the time, since a dependency update upstream may already cover them             |
| 64f85ec `build(web): pin the node base, upgrade Alpine, drop npm at runtime` | `web/Dockerfile`: base pinned by digest, `apk upgrade`, npm/corepack/yarn removed from the prod stage                     | yes       | **2:** propose the `apk upgrade` and the runtime package-manager removal. Digest pinning is a project-policy choice; offer it separately                                     |
| ac58d89 `build(pocketbase): compile PocketBase 0.39.11 from source`          | `pocketbase/Dockerfile` builds PocketBase from a pinned commit with a newer `golang.org/x/net` instead of the release zip | debatable | **3, issue first:** a bigger maintenance burden for upstream. Raise the scanner findings in an issue and let them choose (bumping `PB_VERSION` alone may be enough for them) |

## Upstream since `v2.7.0` that the deployed line lacks (41 commits, unreleased)

- **Locales with a region** (89c5e98 and the 11-26 locale series):
  `CONFIG_LOCALE` such as `en-GB` or `en-US`, with dates from a pattern table
  (`pb_hooks/lib/locale.js`: "English without a region is en-US", `MM/DD/YYYY`)
  and USD in `currency.js` / `web/lib/currency.ts`. **US dates and money need no
  fork patch here.** Take them with the next upstream release.
- A currency setting for deposits (4f90783, plus 2-decimal formatting and sync
  tests).
- Admin: instance settings (a4467ac); 404 and no nav item for non-admins
  (4a5c2cd, 9d53658).
- Fixes: field-error translation, the reservation dialog title, the logo line
  break.

**Recommendation:** when upstream tags the release after `v2.7.0`, rebase the
deployed line onto it and keep the three image commits until upstream takes
them. The rebase belongs to the lane that deploys leihbase (ubox0 built
`ubox0/v2.7.0`) and goes through the deploy checklist; it is out of scope here.

## Candidate list sent to the upstreaming lane

1. The pnpm `overrides:` security pins (f3d152e).
2. The web image: `apk upgrade` and no npm/corepack/yarn at runtime (64f85ec);
   digest pins offered separately.
3. PocketBase built from source (ac58d89): as an issue, not a PR.
