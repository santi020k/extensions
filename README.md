# Mac-format backup for santi020k/extensions

This is a recovery branch, not a deployment or an app branch.

The files and history for your primary checkout are intact at commit **1b78391572e62169dfc80022a374d483d7d88d14**.

To restore it after cloning:

```sh
git fetch origin backup/mac-2026-12-07
git switch -c recovered-mac 1b78391572e62169dfc80022a374d483d7d88d14
```

See recovery.json for every local branch, stash, and linked-worktree snapshot. To recreate another branch, use the recorded commit with git branch or git switch -c. Ignored files, caches, or dangling Git objects are not included. The backup branch itself holds this index only and should never be merged or deployed.
