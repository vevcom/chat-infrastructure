# Releasing

**Nothing on `main` reaches production until a release names it.** Nothing is built either: Synapse, MAS and Element Web run
from their own images, pinned in `deploy/base`.

1. Publish a GitHub release of this repository.
2. `.github/workflows/release.yml` opens a pull request on vivat that moves two lines to the release:
   - the `ref` in `clusters/prod/chat/kustomization.yaml`, which is what runs
   - `chat=` in `clusters/prod/docs/kustomization.yaml`, which is the version of these docs that the docs server shows
3. Merging that pull request is the deploy.

The docs server is run by vivat: it holds the `docs/` of each repository at a ref, and the website shows them at `/docs`.
**The docs move with the release**, so a change to them on `main` is shown from the next release on. If vivat has no
`clusters/prod/docs/kustomization.yaml`, the workflow says so in its log and moves only the overlay.

The tag may hold only letters, digits, `.`, `_` and `-`. With any other character the workflow fails and opens no pull
request.

A release marked as a pre-release opens no pull request. It is for trying by hand.

**A release that changes a `site.yaml` or Element's `config.json` in `deploy/base` needs the same change in vivat's overlay**,
which [replaces those files](installation.md). The workflow moves only the `ref` there. The same goes for a new key in `chat-env`,
which has to be there before the pull request is merged.

What happens after the merge, and how to roll back, is in vivat's
[Releasing a service](https://github.com/vevcom/vivat/blob/main/docs/developers/releasing.md). **A rollback does not take back
what a newer MAS did to its database**, which it migrates when it starts.

## What the workflow needs

The pull request is opened with the same GitHub App as omegaweb-next's, since a workflow's own token cannot write to
another repository. The app has to be installed on vivat, and this repository needs the variable `DEPLOY_APP_ID` and the
secret `DEPLOY_APP_PRIVATE_KEY` too.

## In development

omegaweb-next has this repository as a git submodule, and the submodule's commit is the version of the chat in development.
It is bumped there like any dependency, and a release does not move it.

## Checks

`.github/workflows/validate.yml` runs on every pull request to `main` and on every push to it:

- It checks the built manifests against their schemas. The database is not checked, since there is no schema for
  CloudNativePG's kinds.
- It starts the development stack and runs [`dev/check.sh`](development.md#checking-it) against it. Since that stack runs on the
  config of `deploy/base`, this is production's config that is tried.

`.github/workflows/docs.yml` checks these pages.
