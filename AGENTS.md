# Agent instructions for testonini

## Task cleanup

- Keep disposable build, test, and browser output in a directory specific to the run. Stop previews and remove the temporary installs, caches, and generated output you created when the run succeeds, fails, or is cancelled.
- Preserve the exact rerun command and the evidence required for review in the repository’s designated location. Leave other people’s files, unmerged work, and shared resources intact.
- Once the task’s changes are merged into the intended base branch and the evidence is saved, use Paseo to archive the finished workspace. Confirm no agent or preview still uses it, then verify that the managed worktree was removed or report what is blocking removal.
