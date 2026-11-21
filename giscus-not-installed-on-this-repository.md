# Runbook: giscus "is not installed on this repository" error

Symptom → diagnosis → rollback → remediation → verification for the CherokeeLessons comments failure below. Every command is executable as written against a checkout of this repository (`CherokeeLanguage/CherokeeLessons`, `gh` installed and authenticated).

## Symptom

On every content page (each page renders through `templates/page.html`, which embeds `https://giscus.app/client.js`), the comment widget's iframe shows the heading:

> An error occurred: giscus is not installed on this repository

and the browser console logs:

> [giscus] An error occurred. Error message: "giscus is not installed on this repository". Please consider reporting this error at https://github.com/giscus/giscus/issues/new. @ https://giscus.app/client.js:7

Both forms carry the same full string — "giscus is not installed on this repository" — in the widget heading (prefixed `An error occurred:`) and in the console line (prefixed `[giscus] An error occurred. Error message:`).

Serve contexts of record: the error is **observed** firing when the page is served from 127.0.0.1 (local serve; CherokeeLessons#59, dated 2026-11-21), and it is the **recorded** expectation on the deployed domain post-rename (CherokeeLessons#27, 2026-11-10). The two records disagree about the deployed domain, and are carried unresolved in Diagnosis (a) below.

## Prerequisites and blast radius

- Prerequisites: a checkout of this repository; `gh` authenticated; a browser for the rendered checks.
- Blast radius of the remediations: (a) one template attribute, effective site-wide once shipped (branch → PR → human merge; merge to master auto-deploys via Workers Builds); (b) a GitHub App installation on the repository; (c) the repository's visibility (an org-admin decision).
- This page is documentation-only — it performs no tracked change.

## Diagnosis

Start from the observed page URL and work down the branches; each branch names the check that decides it.

**(0) Serve context — `observed`** — an error seen on a localhost serve is a recorded artifact of this site's local serve (CherokeeLessons#59: the widget logs "not installed on this repository" on 127.0.0.1 and "does not fire this way on the deployed domain's build"). Confirm the serve surface before any repo-config diagnosis:

```bash
echo "<page-url>" | grep -cE '127\.0\.0\.1|localhost'
```

Expected: `0` (served surface). `1` — the observation is a local-serve artifact; re-render on the deployed domain (or a PR preview) before diagnosing below.

**(a) Stale data-repo — `record-backed`** — the tracked embed naming the pre-rename slug. Run:

```bash
grep -n "data-repo=" templates/page.html
```

Expected broken state (2026-11-20): `32:                                data-repo="CherokeeLanguage/CherokeeLessons.com"`.
Expected fixed state (2026-11-21, after CherokeeLessons#63): `32:                                data-repo="CherokeeLanguage/CherokeeLessons"`.

```bash
gh repo view CherokeeLanguage/CherokeeLessons.com --json nameWithOwner
```

Expected: `{"nameWithOwner":"CherokeeLanguage/CherokeeLessons"}`.

Compare the two values: a mismatch between the embedded value and the returned `nameWithOwner` fires this branch. **The trap:** the GitHub REST API follows rename redirects, so an exists-style check returns success and wrongly clears this branch; giscus's backend does not follow renames (giscus#1238, verified live 2026-11-10). The deciding evidence is the value-vs-`nameWithOwner` comparison, never "the repo exists".

**(b) giscus App not installed — `upstream-documented`** — the giscus App installation may be missing on the resolved repository (giscus discussion #1161). Check the resolved repository's Settings → GitHub Apps → giscus; install via github.com/apps/giscus if absent.

**(c) Repository not public — `upstream-documented`** — giscus serves public repositories only (giscus discussion #1653). Check:

```bash
gh repo view CherokeeLanguage/CherokeeLessons --json private
```

Expected: `{"private":false}`. `true` fires this branch.

**(d) CSP differential — `record-backed`** — a blank widget frame with a console violation naming `frame-src` is a different failure mode (this repo's iframe-CSP gate), not this error. Check:

```bash
grep -n 'frame-src' static/_headers
```

Expected: the CSP line carrying `frame-src https://giscus.app`. A missing giscus.app origin there is the CSP failure mode, never "giscus is not installed".

Records #27 and #59 disagree about the deployed domain's pre-fix state, and these two records do not resolve that disagreement; the post-fix observation of record (2026-11-21, the CherokeeLessons#63 preview render recorded in PR #64's body) shows the widget rendering healthy on the served preview build.

## Rollback

Undo each remediation before performing it. (a) Revert the one-attribute commit (`git revert <sha>` in the site repository) or restore the previous `data-repo` value and re-ship via PR — the pre-fix value of record is `CherokeeLanguage/CherokeeLessons.com` (2026-11-20 state). (b) Disconnect the App: repository Settings → GitHub Apps → Uninstall. (c) Restore the previous visibility. This wiki page itself is additive documentation; revert its commit to remove it.

## Remediation

**(a) Stale data-repo — `record-backed`** — update the `data-repo` value in `templates/page.html` to the resolved current name (`CherokeeLanguage/CherokeeLessons`). This is tracked site content and ships through the site's pipeline: branch → PR → human merge; merge to master auto-deploys via Workers Builds, and PR preview renders verify before merge. The one-line fix is tracked as CherokeeLessons#63 — consult that record (and its PR) for the change's merge state rather than re-fixing ad-hoc. Then execute Verification below.

**(b) giscus App not installed — `upstream-documented`** — configure the giscus GitHub App via github.com/apps/giscus → Install/Configure → select the resolved public repository. Then execute Verification below.

**(c) Repository not public — `upstream-documented`** — make the repository public (Settings → Danger Zone → Change visibility; an org-admin decision) or retarget the embed's `data-repo` to another giscus-configured public repository. Then execute Verification below.

## Verification

Browser-render the affected page **as served** — the deployed domain or a `workers.dev` PR preview, never a bare localhost serve (the CherokeeLessons#59 record: local serve fires the artifact) — and assert:

1. the widget iframe shows its normal UI (comments or sign-in prompt) and no error heading — the string `giscus is not installed on this repository` must be absent from the rendered page and its console;
2. the browser console logs no `[giscus] An error occurred` line.

Reference observation of record: on the CherokeeLessons#63 preview (2026-11-21, PR #64), the widget rendered `0 comments` / `Sign in with GitHub` with no error heading and no giscus console error (only an ambient, pre-existing style-src CSP refusal for `giscus.app/default.css` — see Diagnosis (d) for why that is not this failure).
