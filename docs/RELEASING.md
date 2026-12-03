# Releasing @dispatchedjs/cli

Merging a version bump to `main` releases the package. Once CI passes on the merge commit, [`tag-release.yml`](../.github/workflows/tag-release.yml) tags it `vX.Y.Z` and starts [`release.yml`](../.github/workflows/release.yml), which builds, tests and **stages** the package on npm and creates a GitHub release. The version goes live only when a maintainer approves it with 2FA.

There is no npm token to create or rotate. The workflow authenticates to npm through GitHub OIDC as a *trusted publisher*.

## One-time setup

1. On [npmjs.com](https://www.npmjs.com), open `@dispatchedjs/cli` → **Settings** → **Trusted Publisher** → **GitHub Actions**.
2. Fill in:

   | Field | Value |
   |---|---|
   | Organization or user | `dispatched-dev` |
   | Repository | `dispatchedjs-cli` |
   | Workflow filename | `release.yml` (exact, including the extension) |
   | Environment name | blank |
   | Allow `npm publish` | **unticked** (staging is allowed, direct publishing is not) |
   | Allow `npm dist-tag` | unticked |

3. Save. npm does not validate this on save; a mistake shows up as `ENEEDAUTH` when a release runs. A trusted publisher with no successful publish within 2 days expires and must be recreated.

## Releasing a version

```bash
git checkout main && git pull
git checkout -b release/X.Y.Z
npm version patch --no-git-tag-version   # or minor / major
```

Commit, push, open a PR, merge. Nothing else to do: `tag-release.yml` only releases when the `package.json` version is higher than the latest `v*` tag, so other merges do nothing.

To tag by hand (for example after a failed run): `git tag vX.Y.Z && git push origin vX.Y.Z` on the merged commit.

## Approve the staged version

- **Website:** package page → **Staged Packages** → **Approve**.
- **CLI:** `npm stage list @dispatchedjs/cli`, then `npm stage approve <stage-id>` (or `npm stage reject <stage-id>`).

Until approved, `npm view @dispatchedjs/cli version` still shows the previous version.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `ENEEDAUTH` / `401` / `403` on stage | Trusted publisher missing, expired, or mismatched: check owner, repo, workflow filename `release.yml`, empty environment, and `repository.url` in `package.json`. |
| "Tag … does not match package.json version" | Delete the tag (`git push origin :refs/tags/vX.Y.Z`), fix, and re-tag. Only safe if nothing reached npm. |
| `403 … cannot publish over the previously published versions` | That version already exists on npm. Bump and tag again. |
| Run succeeded but `npm view` shows the old version | It is staged and waiting for approval. |
