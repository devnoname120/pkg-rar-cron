# pkg-rar mirror scheduler

This repository keeps [devnoname120/pkg-rar](https://github.com/devnoname120/pkg-rar) synchronized with [mary.my.id/pkg-rar on Tangled](https://tangled.org/mary.my.id/pkg-rar).

The workflow runs every day at 06:00 UTC and can also be started manually from the Actions tab. It performs a full `git clone --mirror` and `git push --mirror`, so branches, tags, updates, and deletions are reproduced in the GitHub mirror.

Push access is provided by a write-enabled deploy key scoped only to `devnoname120/pkg-rar`. Its private half is stored in this repository as the `MIRROR_REPOSITORY_SSH_PRIVATE_KEY` Actions secret.
