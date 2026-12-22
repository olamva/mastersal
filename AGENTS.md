# Parallel work

A task is done only when its pull request is merged into `main`. If a step is blocked, report the status and the blocker.

Use one T3 thread, one worktree, and one branch for each task. Rename the T3 branch with `git branch -m` if necessary.
Keep edits in the task worktree.

Coordinate changes to shared state with concurrent agents:

- the main checkout and its `.git` directory, including the stash
- the Vite dev server port `5173`
- the production API at `https://mastersal.vercel.app` and the Vinstraff and Online APIs behind it
- the Neon production database, the Vercel project, and GitHub settings

## Pull requests

Run `pnpm format`, `pnpm test`, `pnpm typecheck`, and `pnpm build` before you push.
Merge `origin/main` into the task branch before you push.
Explain the change and the validation in the PR description.
Load `pull_request_create`, `pull_request_merge`, `pull_request_respond` and `watch_pull_request` with one ToolSearch call.
After you push, open the PR with `pull_request_create`. It links the PR to the thread.
Then call `pull_request_merge` with `auto` true, method `merge`, and `expectedHeadSha` set to the pushed head. Do not wait for user review when there are no visual changes.
Call `watch_pull_request` with `until` merged, and end the turn. T3 wakes the thread when a check fails, a comment arrives, or the PR merges.
Fix failed checks and push again. If `gh pr view --json state,mergeStateStatus` shows `BEHIND`, merge `origin/main` and push.
Resolve each review thread with `pull_request_respond`.
Do not force-push, bypass branch protection, or use `gh pr merge --admin`.

## Visual review

Build a Nina theme variant together with the kebab variant for each new user-facing page. Follow the stored theme with `useTheme`, as `src/FirstPage.tsx` does. Include both variants in the first screenshots.
Get explicit user approval for each visual change that is not a minor correction. When you are not sure, get approval.
Capture before and after screenshots of the running app with `mcp__t3_code__preview_snapshot` and `save: true`. Embed each `screenshotPath`.
Copy other images to `~/.t3/userdata/attachments` before you embed them.
Create the "before" checkout with `git worktree add --detach` under `/tmp`. Remove it with `git worktree remove`.
Call `pull_request_merge` only after approval. Record the approval in the PR description.

## Cleanup

Do not watch the Vercel deployment.
When T3 reports that the PR merged, run `pnpm worktree:cleanup . <pr-number> --branch-only --apply` in the task worktree. The watch ends with the merge.
Stop each dev server and preview process that you started.
Never force worktree removal. Report the cleanup status in the final response.
