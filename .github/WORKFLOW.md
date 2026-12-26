# Automatic updates

GitHub Actions, `flake.lock`, the Zola version and the coffee theme are updated automatically. An update reaches `main` only if the `check` job of the [`test` workflow](workflows/test.yaml) passes on it.

## When updates are merged

| Update                                        | Updated by                                                     | Runs                                                       | Waits for                |
| --------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------ |
| GitHub Actions, including major updates       | [Renovate](../renovate.json)                                   | Every day, 0:00 to 0:59 JST                                | 7 days after publication |
| Pinning a new action to its commit SHA        | [Renovate](../renovate.json)                                   | Every day, 0:00 to 0:59 JST                                | Nothing                  |
| `flake.lock` and `ZOLA_VERSION`               | [`flake-update` workflow](workflows/flake-update.yaml)         | Wednesday, 12:00 JST                                       | Nothing                  |
| Coffee theme (submodule `docs/themes/coffee`) | [`Update Submodule` workflow](workflows/update-submodule.yaml) | First day of the month, 9:00 JST, and every push to `main` | Nothing                  |

Both workflows can also be started by hand from the Actions page.

## What `test` checks

| Job              | Runs                                             | Required |
| ---------------- | ------------------------------------------------ | -------- |
| `check`          | `zola check --skip-external-links`, `zola build` | Yes      |
| `lefthook`       | The [Git hooks](#git-hooks)                      | No       |
| `external-links` | `zola check`, including links to other sites     | No       |

`lefthook` is not required by the ruleset, so it does not stop the automerge of Renovate. The updates of `flake.lock` and the theme do wait for it.

`external-links` is not required, because other sites can fail for reasons unrelated to the update.

`check` only shows that the site builds. It does not detect a broken layout.

## Updates of GitHub Actions

1. Renovate opens a pull request for an update.
2. The `test` workflow runs.
3. GitHub merges the pull request if `check` passes. If it fails, the pull request stays open.

Actions are pinned to a commit SHA with the version as a comment, so that a moved tag cannot change the code which runs here. If only the SHA changes for the same version, the tag may have been tampered with. Such a pull request is not merged automatically: check the change before merging it.

`check` runs every action which is used in `test.yaml`. An action which is only used elsewhere, for example for a deployment, is not tested by it. Exclude such an action from automerge in `renovate.json`.

## Updates of `flake.lock` and the theme

These do not use Renovate, and there is no pull request.

1. The workflow commits the update. `flake-update` also sets `ZOLA_VERSION` in [`netlify.toml`](../netlify.toml) to the Zola version of the new `flake.lock`, so that CI and Netlify build with the same version.
2. The [`land-update` action](actions/land-update/action.yaml) pushes the commit to a temporary branch, `flake-update` or `submodule-update`, and runs the `test` workflow there.
3. If `check` and `lefthook` pass, the action reports this as a commit status, pushes the commit to `main` and deletes the branch.

If something fails, `main` stays as it is and the next run tries again. The temporary branch may remain; the next update overwrites it.

The two workflows never run at the same time, because both push to `main`.

## Git hooks

[lefthook](https://github.com/evilmartians/lefthook) runs these commands before every commit. They are defined in [`lefthook.yml`](../lefthook.yml).

| Hook       | Runs                                           |
| ---------- | ---------------------------------------------- |
| `check`    | `zola --root docs check --skip-external-links` |
| `build`    | `zola --root docs build`                       |
| `gitleaks` | `gitleaks protect --staged`                    |

Entering the Nix dev shell (`nix develop` or direnv) in the root of the repository installs the hooks. Commit from there, because it also provides the tools.

Hooks can be skipped, and commits made on GitHub or by Renovate do not run them. So the [`lefthook` workflow](workflows/lefthook.yaml) runs them again on all files, fails if they change a file, and scans the whole history with gitleaks. It is called by the `test` workflow as the job `lefthook`.

## Setup

**Ruleset `protect-main`.** Requires `check`, and forbids force pushes and deletion. Repository admins can bypass it. Renaming the `check` job blocks all updates until the ruleset and the `land-update` action are changed too.

**Auto-merge.** Enabled in the repository settings, because Renovate uses it.

**Secrets.** None. The workflows use the token which GitHub provides to each run.

## If updates stop

- **Scheduled runs are missing:** GitHub can disable scheduled workflows after 60 days without activity in the repository. Enable them again from the Actions page.
- **A run failed:** Open it on the Actions page, fix the cause and start the workflow by hand.

To stop the automatic merges of Renovate, set `automerge` to `false` in `renovate.json`. To stop the other updates, disable the workflow on the Actions page.
