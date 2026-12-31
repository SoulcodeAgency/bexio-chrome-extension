# Publishing the extension

This file is the canonical documentation for how releases reach the Chrome Web Store. There are **two release paths**, both supported. Pick one per release and don't interleave them mid-release.

## The two paths at a glance

|                                             | Automatic (CI)                                     | Manual (local script)                                                |
| ------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------- |
| Trigger                                     | Merge a Release PR on `main`                       | Run `npm run createRelease` locally                                  |
| Who bumps the version                       | `release-please` — always a minor bump (see below) | The human running the script (picks patch/minor/major interactively) |
| Who regenerates `CHANGELOG.md`              | `release-please` (from conventional commits)       | `git-cliff` invoked by the script                                    |
| Who syncs `manifest.json` version           | `release-please` `extra-files` JSONPath            | `updateManifest.js` invoked by the script                            |
| Who updates `.release-please-manifest.json` | `release-please` itself                            | `updateManifest.js` invoked by the script                            |
| Who builds & zips                           | The publish workflow on `ubuntu-latest`            | The human's local machine                                            |
| CWS upload                                  | Automatic via the Chrome Web Store API             | Manual: drag-and-drop into the dev console                           |
| GitHub Release with `.zip` attached         | Yes, automatically                                 | No                                                                   |
| When to use                                 | Default. Almost always.                            | Bypass / emergency / debugging CI                                    |

## The automatic path — release-please

### The Release PR concept (read this first)

`release-please` does **not** push commits or tags directly to `main`. It maintains a single Pull Request whose diff contains the version bump in `package.json`, the matching version bump in `packages/chrome-extension/public/manifest.json`, an appended section in `CHANGELOG.md`, and an updated `.release-please-manifest.json`. The PR sits open as long as there are unreleased release-worthy commits on `main`.

New commits to `main` cause `release-please` to **amend the same PR** — it doesn't open new ones. The PR title shows the computed next version. When you merge the Release PR, the merge commit is what `release-please` tags and creates a GitHub Release for. Merging the Release PR is your single review-and-approve moment per release.

### What you'll see in practice

1. You merge a feature PR with a conventional-commit message (e.g. `feat: add automapper score export`) to `main`.
2. Within a minute or two, `release-please` opens a PR titled something like `chore(main): release 1.4.0`. Its diff is the version bump + changelog + manifest sync.
3. More PRs merged to `main` over the following days — `release-please` edits the same Release PR to include the new changes. The PR is your continuously-updated "what's about to ship".
4. When you're ready: review the Release PR, click Merge.
5. The merge commit triggers `release-please` to push the tag (e.g. `1.4.0`) and create a GitHub Release. The same workflow run then **calls** `publish-chrome-web-store.yml` as a reusable workflow, which builds the extension, uploads it to the CWS API, publishes it, and attaches the zip to the GitHub Release as an artifact.

   **Why it is called rather than triggered.** The obvious wiring — let the Release-published event start the publish workflow — silently does nothing. `release-please` creates the release with the default `GITHUB_TOKEN`, and GitHub suppresses workflow runs for events raised by that token, to stop workflows triggering each other in a loop: _"Events triggered by the `GITHUB_TOKEN` will not create a new workflow run, with the following exceptions: `workflow_dispatch` and `repository_dispatch`."_ This cost us a release that reached GitHub but never the store. The alternative fix is to give `release-please` a personal access token; chaining was chosen instead, because a PAT is one more long-lived credential that expires and has to be rotated. The `release` trigger is kept on the publish workflow, since a release published by a _human_ in the GitHub UI does emit a usable event.

   **The same rule bites differently on the Release PR, and the difference matters.** For the `release` event no run is created at all — that is the silent failure above. For the Release PR's `pull_request` event a run _is_ created, and then parked at `action_required`: this repo's fork-PR approval policy is `first_time_contributors`, and the PR's author (`github-actions[bot]`) trips it. A parked run looks identical to a missing one from the PR — no build check, `UNSTABLE` forever — but the fix is the opposite: it needs approving, not replacing. `release-please.yml` approves it (`GITHUB_TOKEN` is allowed to, verified on run 30629539822), and falls back to dispatching CI if that is ever refused. Two details cost a round each when this was built: the action's `prs_created` output is documented as "created or updated" but is only true on creation, and a parked run reads `completed/action_required` — `action_required` is the _conclusion_, not the status.

### What starts `release-please`

| Trigger             | When                                                                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `push` to `main`    | A human merges a PR or pushes a commit                                                                                                 |
| `workflow_dispatch` | `dependabot-auto-merge.yml` merged a Dependabot PR and dispatches the run itself; also available by hand (see "Quick reference" below) |

The second one exists because of the same `GITHUB_TOKEN` rule: the auto-merge workflow merges with that token, so its push to `main` starts no workflow at all. Between 1.11.0 (2026-10-27) and 2026-12-30 twelve `chore(deps):` commits landed that way without a Release PR or a CI run on `main`. The auto-merge workflow now dispatches `release-please.yml` and `node.js.yml` on `main` after each successful merge, which is why it holds `actions: write`. CI is included because a Dependabot PR is only checked against the `main` of that moment, so two updates merged one after the other may never have been tested together.

A dispatched run is not a way to publish. It behaves like a push run: `release-please` works from the state of the default branch, and the `publish` job runs only if a merged Release PR still lacks its tag and GitHub Release. If the run for a merged Release PR failed before creating the release, the next run of either kind catches up and publishes it.

### Conventional commits: what triggers a release

**Every store release is a minor bump** — `1.3.5` → `1.4.0` → `1.5.0` → … This is set by `"versioning": "always-bump-minor"` in `release-please-config.json`. Commit types decide _whether_ a release happens and how the changelog is grouped; they no longer decide the size of the bump.

| Commit prefix                                                         | Effect                                                                                                                            |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `feat: …`, `feat(scope): …`                                           | release, listed under "Features"                                                                                                  |
| `fix: …`, `fix(scope): …`                                             | release, listed under "Bug Fixes"                                                                                                 |
| `feat!: …`, `fix!: …`, or any commit with a `BREAKING CHANGE:` footer | release, flagged as breaking in the changelog — still a minor bump. Use `Release-As: 2.0.0` if a breaking change deserves a major |
| `perf:`, `revert:`, `refactor:`, `build:`, `chore:`                   | release, listed under their own heading ("Build System", "Miscellaneous Chores", …)                                               |
| `ci:`, `docs:`, `test:`, `style:`                                     | no release, not in the changelog                                                                                                  |
| Anything not starting with a recognized prefix                        | no release (silent)                                                                                                               |

**The actual rule is "is the changelog empty?", not "is there a `feat` or a `fix`?".** `release-please` builds the release notes for the pending commits and skips the Release PR only when they come out empty (`changelogEmpty` in its `strategies/base.ts`, logged as "No user facing commits found"). What ends up in the notes is decided by `changelog-sections` in `release-please-config.json`: this repo lists eleven types and marks four of them — `ci`, `docs`, `style`, `test` — as `"hidden": true`. Every other type opens or updates the Release PR. **1.7.0 is the proof:** its changelog holds nothing but two `build(deps):` commits. Dependabot's `chore(deps):` commits count as well, so a Release PR listing only dependency bumps is normal — an open Release PR is an offer, not an obligation to ship.

Scoped variants (`fix(release):`, `feat(side-panel):`) work identically to their unscoped form. Note that scope does **not** exempt a commit from triggering a release: `fix(test):` is still a `fix` and will open a Release PR.

#### The rule: `fix:` means users got something fixed

`feat:` and `fix:` are reserved for changes that reach the shipped extension. Everything that only touches how the repo is tested, documented or run in CI uses `test:`, `docs:` or `ci:` — those still show up in git history, but they never open a Release PR. `build:` and `chore:` sit in between: they do open one (see above) and are listed in the notes, which is right for a bundler or dependency upgrade that changes the shipped files, and wrong for repo housekeeping.

This is not theoretical. Versions **1.4.0 and 1.5.0 contain no user-facing change whatsoever**: they exist because a CI fix and a changelog-encoding fix were committed as `fix(test):`, `fix(changelog):` and `fix(ci):`. Every one of them opened a Release PR, and merging those PRs published a store build identical in behaviour to 1.3.5.

The scope does not save you — `fix(ci):` is still a `fix`. Ask what the commit changes for someone who has the extension installed. If the answer is "nothing", it is not a `fix`.

**Why always-minor:** patch numbers were reserved for local dev builds, which used to bump the patch on your machine so loaded unpacked builds could be told apart. `npm run build:test` now marks test builds with a fourth version part written only into the build output (`1.8.2.7`), so no tracked version file changes for a dev build any more — still never commit a version bump by hand. The store version is the only version that matters, and it moves in minors. Individual fixes are still listed by name in the changelog under the minor's heading. To go back to standard semver, remove the `versioning` line — the change is not retroactive.

**Silent-no-release warning:** if you merge a feature using a non-conventional commit message (or a hidden type such as `docs:` by mistake), no Release PR will appear. Look at the message before merging. If you've already merged and want a release anyway, add an empty `feat:` or `fix:` commit to `main` ("nudge commit") — `release-please` will pick it up on the next push.

#### Why merge-committed PRs are listed twice

`release-please` parses **every** commit since the last release, and the branch commit is not the only one carrying the message. A GitHub merge commit looks like this:

```
Merge pull request #148 from SoulcodeAgency/feat/sidepanel-apply-submit-556974

feat(side-panel): submit the bexio form with a second, deliberate click
```

The subject is not conventional, so on its own it would be skipped. The **body** is — because the repository's `merge_commit_message` setting is `PR_TITLE`, which copies the PR title in. `release-please` parses it and emits a second changelog line, identical in text, pointing at the merge SHA instead of the branch SHA. 1.9.0's changelog carried nine such pairs (`54b7783`/`783faba`, `283fa5e`/`a512c04`, `083c32a`/`56e23d2`, …) before they were removed by hand.

Squash-merged PRs are unaffected: their subject ends in GitHub's `(#N)` marker, which `release-please` recognises as one commit — that is why `#106`, `#104` and `#119` appear only once.

##### No repository setting fixes this

The obvious idea — make the merge commit's body empty by default — is not available. GitHub accepts only three combinations of `merge_commit_title` / `merge_commit_message`, and rejects anything else with `invalid_merge_commit_setting_combo` (HTTP 422):

| `merge_commit_title` | `merge_commit_message` | Merge commit                                      | Duplicate?                                                    |
| -------------------- | ---------------------- | ------------------------------------------------- | ------------------------------------------------------------- |
| `MERGE_MESSAGE`      | `PR_TITLE`             | `Merge pull request #N from …` + PR title as body | **yes** — this is the current setting, and the body is parsed |
| `PR_TITLE`           | `PR_BODY`              | PR title as subject + description as body         | **yes** — the subject itself is conventional                  |
| `PR_TITLE`           | `BLANK`                | PR title as subject, no body                      | **yes** — same, the subject is conventional                   |
| `MERGE_MESSAGE`      | `BLANK`                | what we actually want                             | **rejected by GitHub**                                        |

That the third row still duplicates is not a guess: `e06f6c2` is a merge commit on `main` with a conventional subject and an empty body, and it produced its own changelog line.

##### What does work: spell out the merge message

`gh` overrides the repository default per merge, and that combination _is_ allowed at merge time:

```bash
gh pr merge <N> --merge --subject "Merge pull request #<N> from SoulcodeAgency/<branch>" --body ""
```

Verified on #154: the merge commit `c14b2c4` produced no changelog line, while its branch commit `ab3538e` did. Use this for every PR — it is the only mechanism, so it is in the conventions list in `CLAUDE.md` as well.

It is not retroactive. Duplicates already in the history can only be removed by editing `CHANGELOG.md` on the Release PR branch — and because `release-please` rewrites that file from git on every push to `main`, the edit has to be the **last** thing before merging the Release PR.

### Forcing a specific version (`Release-As`)

Add a `Release-As: <version>` footer to any commit message and merge it. `release-please` respects it and bumps to exactly that version on the next Release PR. Example:

```
chore: prepare 2.0.0 rebrand

Release-As: 2.0.0
```

### Manual recovery / re-publish

If the auto-triggered `publish-chrome-web-store` workflow fails (CWS API hiccup, expired secret, etc.) after a Release PR merge, re-run it manually:

1. GitHub repo → Actions → `publish-chrome-web-store` → "Run workflow".
2. Enter the tag (e.g. `1.4.0`) and leave `publish: true`.
3. Run. The workflow checks out the tag, rebuilds, re-uploads, re-publishes, and re-attaches the zip to the existing GitHub Release (`--clobber`, so re-running is safe). If the ref you entered has no GitHub Release — a branch such as `main`, or a tag whose release was never created — the attach step reports that and skips instead of failing the run.

For a dry run (e.g. validating credentials, smoke testing changes to the workflow): same procedure with `publish: false`. The zip uploads to CWS as a draft visible only in the dev console; nothing goes live, and the attach step is skipped entirely.

### Why the upload action is pinned to a SHA

`mnao305/chrome-extension-upload` is the **only third-party action in the repo** — everything else is `actions/*` or `googleapis/*` — and it is the one that receives all five CWS secrets (`CWS_EXTENSION_ID`, `CWS_PUBLISHER_ID`, `CWS_CLIENT_ID`, `CWS_CLIENT_SECRET`, `CWS_REFRESH_TOKEN`). A tag, even a fully-qualified one like `v6.0.0`, can be force-moved by whoever controls the action's repository. If that account or repo is compromised, the moved tag runs attacker code inside a job holding the refresh token — which is on its own enough to publish arbitrary code to every installed user's browser. That is the 2025 `tj-actions/changed-files` pattern.

So the workflow pins the commit SHA with the version in a trailing comment:

```yaml
uses: mnao305/chrome-extension-upload@fdfe79400af990f5145a319e834aee64907ccff4 # v6.0.0
```

Dependabot's `github-actions` ecosystem (already enabled in `.github/dependabot.yml`) understands SHA pins: it keeps proposing upgrades and rewrites both the SHA and the comment, so this costs nothing in maintenance. When bumping by hand, resolve the SHA from the tag rather than trusting a copied value — `git ls-remote https://github.com/mnao305/chrome-extension-upload refs/tags/<tag>` — and keep the comment in sync.

## The manual path — `createRelease.ps1`

Unchanged from the long-standing release flow. See `RELEASE.md` for the step-by-step. **Important:** this path still requires manually uploading the produced `dist/bexio-chrome-extension.zip` via the Chrome Web Store dev console — it does **not** trigger the `publish-chrome-web-store` workflow (because it doesn't create a GitHub Release).

Use this when you need to bypass the automated flow: emergency releases, debugging the CI workflow, or releasing without conventional-commit hygiene.

## Coexistence

The two paths coexist, but only because the manual one keeps `release-please`'s bookkeeping honest.

`release-please` runs in **manifest mode** (`manifest-file: .release-please-manifest.json` in `release-please.yml`). It computes the next version from the version recorded in `.release-please-manifest.json`, **not** from the latest git tag. So a manual release that bumps `package.json` without touching that file leaves `release-please` believing the previous version is still current: the next `feat:`/`fix:` push opens a Release PR proposing the version the manual path already shipped, and merging it fails at the CWS upload with `PKG_INVALID_VERSION_NUMBER` (the store refuses a package whose manifest version is not higher than the published one).

That is why `updateManifest.js` — run by `createRelease.ps1` as `version:updateManifest` — writes the new version into `.release-please-manifest.json` as part of the release commit, alongside `packages/chrome-extension/public/manifest.json`. If you ever release by hand without the script, update that file too, or fix it up afterwards on `main`.

With the manifest in sync: if `createRelease.ps1` tagged and pushed `1.3.7`, `release-please` batches the next minor on top of it (`1.4.0`) in its next Release PR. If a Release PR was already open when the local script ran, `release-please` updates that PR on the next push to `main` (rebasing onto the local-script commit) and recomputes the version from the refreshed manifest. `manifest.json` and `package.json` are last-write-wins on overlap.

Recommendation: pick one path per release and stick with it.

## One-time setup (required before the first CI release)

> Prefer to work through this as a tick-off list in German? See `docs/architecture/publishing-setup.de.md` — same steps, checklist form.

Five GitHub Actions secrets must be configured in repo settings → Secrets and variables → Actions:

| Secret              | What it is                           | Source                                                                    |
| ------------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| `CWS_EXTENSION_ID`  | The CWS listing id                   | `nbmjdligmcfaeebdihmgbdpahdfddlhm` (public)                               |
| `CWS_PUBLISHER_ID`  | The publisher the listing sits under | Dev dashboard → **Publisher → Settings**, signed in as the step-1 account |
| `CWS_CLIENT_ID`     | OAuth client id                      | Step 3 below                                                              |
| `CWS_CLIENT_SECRET` | OAuth client secret                  | Step 3 below                                                              |
| `CWS_REFRESH_TOKEN` | Long-lived OAuth refresh token       | Step 4 below                                                              |

Procedure (run once, by the listing owner):

1. **Pick the Google account that owns the credentials.** It needs at least the **Item Manager** role on the CWS listing (the four roles are Viewer, Item Manager, Editor, Admin; Item Manager is enough to upload packages). Stay signed in to it for every step below — client id, secret and refresh token must all originate from this one account, or the upload fails on permissions. Use a function account (e.g. `dev@…`) rather than a personal one: the Chrome Web Store API does not support service accounts, so the pipeline permanently depends on this human account existing.
2. **Create or pick a Google Cloud project** at `https://console.cloud.google.com/`. Enable the **Chrome Web Store API**: APIs & Services → Library → search "Chrome Web Store API" → Enable.
3. **Configure the consent screen**, then **create an OAuth 2.0 client** of type **Desktop app**. Both live under **Google Auth Platform** (`console.cloud.google.com/auth/overview`) in the current console.
   - Consent screen: app name (e.g. "Soulcode CWS Publisher"), support + contact email, user type **External** ("Internal" requires a Google Cloud Organization and is unavailable here).
   - **Then set the publishing status to "In production"** (Audience → "Publish app"). This is not optional: with user type External and status "Testing", Google issues refresh tokens that **expire after 7 days**, so the pipeline would start failing with a 401 a week later. Publishing does not make the app discoverable — there is no directory of OAuth clients, and it is unusable without the client id _and_ secret.
   - Client: Clients → "Create client" → type **Desktop app** (_not_ "Chrome extension" — that type is for an extension authenticating end users). Name it e.g. "cws-publisher (GitHub Actions)".
   - **Download the JSON immediately.** The client secret is shown only once. A lost secret can be regenerated on the same client, but not recovered.
4. **Get the refresh token.** Easiest via the `chrome-webstore-upload-keys` CLI:

   ```bash
   npx --yes chrome-webstore-upload-keys
   ```

   It will ask for the client id + secret, open a browser tab on a Google consent page, and print the refresh token to your terminal. Two things to watch: **check which account the consent screen is using** (it must be the account from step 1 — easy to get wrong with several Google accounts in one browser), and expect the **"Google hasn't verified this app"** warning — click "Advanced" → "Go to … (unsafe)". The app is unverified because it is only ever used internally; verification is not required for that.

5. **Add all five values to repo secrets.** GitHub repo → Settings → Secrets and variables → Actions → "New repository secret", five times, names matching exactly: `CWS_EXTENSION_ID`, `CWS_PUBLISHER_ID`, `CWS_CLIENT_ID`, `CWS_CLIENT_SECRET`, `CWS_REFRESH_TOKEN`.
6. **Smoke test — credentials only.** Actions tab → `publish-chrome-web-store` → "Run workflow" → current latest tag, `publish: false`.

   Note the ordering: GitHub only registers workflows that exist on the **default branch**, so neither workflow is dispatchable until the branch carrying them has merged to `main`. This step therefore comes _after_ the merge, not before.

   Note what this can and cannot prove. The CWS API rejects any upload whose manifest version is not **higher** than the published one ("If you have not increased the version field in your extension's manifest file, this will fail"), and the latest tag by definition carries the published version. So a full dry run is not possible — but the failure mode is still informative:

   - **`Input required and not supplied: <name>`** → the action wants an input the workflow does not pass. This is what a **major** bump of the action looks like: v7.0.0 made `publisher-id` required, Dependabot merged it in `d74559b`, and nothing failed until the next real release — 1.9.0 tagged and released on GitHub with the store untouched. Nothing in CI exercises this workflow, so after any major bump of it, read the action's `action.yml` inputs before trusting the release.
   - **401 / 403 from Google**, or `invalid_grant` → one of the five secrets is wrong, the API was enabled in a different project, or a stray newline was copied into `CWS_REFRESH_TOKEN`.
   - **`PKG_INVALID_VERSION_NUMBER`** → the credentials work. That is the result you want here: Google resolved the item, accepted the OAuth exchange, and compared against the published version.

   Pass a ref that exists **on the remote** — `main` is the safe choice. The input is named `tag` but is used as a checkout ref, so a ref that only exists locally makes the run die in checkout. `createRelease.ps1` now pushes its tag explicitly (`git push origin refs/tags/<version>`; `git push --all` pushes branches only, and `--follow-tags` would skip it because the tag is lightweight), so release tags from the local path are on the remote — but tags from releases made before that fix, and tags merely named in a _draft_ GitHub release, are not.

   The first genuine end-to-end upload therefore happens on the first real release.

### What if the refresh token gets revoked?

If the OAuth app's access is revoked (account password change, security policy, manual revoke), the workflow starts failing with a 401 from Google. Recovery: re-run step 4 to get a fresh refresh token, update the `CWS_REFRESH_TOKEN` secret. The other three secrets stay valid.

## Known limitations

- **Few-minute lag.** `release-please` runs on each push to `main` and after each Dependabot auto-merge; there's a typical 30s–2min delay between a `feat:`/`fix:` merge landing and the Release PR being updated.
- **CWS go-live is queued by Google.** `publish: true` returns success once the upload + publish-request lands; the actual transition to live can take minutes to hours, and very rarely is rejected (e.g. new permissions trigger a review). The workflow can't detect rejection — watch your email and the dev console.
- **The build step is the only gate in this workflow.** `publish-chrome-web-store.yml` runs no typecheck and no tests — it installs, runs `Build.ps1 -CreatePackage`, and uploads. Do not assume the CWS upload catches a bad build: a zip missing only `sidePanel-import/` is a valid zip with a valid manifest, and the API accepts it. `Build.ps1` used to exit 0 on any sub-build failure (its `try/catch` never fired for a non-zero `npm run`), so exactly that could ship. Fixed in #93: `Build.ps1` now exits non-zero when a sub-build fails and refuses to zip output that is missing `manifest.json` or `sidePanel-import/index.html`. If you add steps here, keep that assertion honest.

## Quick reference: commands

```bash
# Trigger an automatic release
# (no command — merge feature PRs to main, then merge the auto-opened Release PR.)

# Open or update the Release PR without a push to main
gh workflow run release-please.yml --ref main

# Run the manual release flow locally
npm run createRelease

# Manually re-trigger the publish workflow for a specific tag
gh workflow run publish-chrome-web-store.yml \
  -f tag=1.4.0 \
  -f publish=true

# Credentials check (upload-only; expected to fail on the version number, see "Smoke test" above)
gh workflow run publish-chrome-web-store.yml \
  -f tag=1.3.5 \
  -f publish=false
```

## Related files

- `.github/workflows/release-please.yml` — orchestrator
- `.github/workflows/publish-chrome-web-store.yml` — CWS uploader
- `.github/workflows/dependabot-auto-merge.yml` — merges low-risk Dependabot PRs, then dispatches `release-please.yml` and CI
- `release-please-config.json` — release-please packages + extra-files config
- `.release-please-manifest.json` — release-please's per-package version tracker
- `RELEASE.md` — day-to-day cheat sheet for both paths
- `createRelease.ps1`, `Build.ps1`, `updateManifest.js` — the local-script path
- `docs/architecture/build-and-release.md` — the build pipeline behind both paths, plus the manual release sequence in detail
- `docs/architecture/publishing-setup.de.md` — the one-time setup as a German checklist
- Spec: `docs/superpowers/specs/2026-05-13-cws-publishing-automation-design.md`
- Tracking issue: [#32](https://github.com/SoulcodeAgency/bexio-chrome-extension/issues/32)
