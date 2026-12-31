# Pipeline

The GitHub checks, test builds and releases our apps share, so a fix is made once. An app's own workflow files only say which of these it uses.

| Workflow | When an app calls it | What it does |
|---|---|---|
| `android-check.yml` | on a pull request | Runs the app's `scripts/check.sh`, and refuses a changed save format without a new version. A pull request by `crumpet-ai[bot]` into `next` is merged if it all passes, unless it changes the build, the checks, the permissions, the manifest or the save format, or removes tests. If something fails, it says what as a comment, which is how Crumpet hears. |
| `android-next.yml` | on a push to `next` | Checks again, then makes a test build that installs beside the real app. |
| `android-release.yml` | on a push to `main` | Chooses the version from the commits, builds, signs and publishes. |

An app needs: `scripts/check.sh`, a `next` build type, `APP_VERSION`, `APP_VERSION_CODE`, `KEYSTORE_*` and `KEY_*` read from the environment, and these secrets:
`NEXT_KEYSTORE`, `NEXT_KEYSTORE_PASSWORD`, `RELEASE_KEYSTORE`, `RELEASE_KEYSTORE_PASSWORD`. Its workflow must be called `next.yml` for the merge to start a test build.

**This repo decides what gets merged and holds the signing step, so Crumpet's GitHub App must not be given access to it.**
