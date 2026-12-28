# Repository maintenance

- The Git-tracked skill files under `skills/` are the canonical source for repository maintenance.
- Before editing, resolve the Git root, intended tracked paths, current branch, and working-tree status. Resolve edit targets inside the repository.
- Installed skill copies outside this repository, including `~/.agents/skills`, are runtime or reference artifacts. Never edit them for repository work unless explicitly authorized.
- Keep source maintenance separate from runtime installation or synchronization. Perform those as separate operations only when requested.
- Preserve unrelated changes. Review the working tree and diff, then stage only the intended repository paths.
- Validate affected skills and references for consistency, review the full diff, and run `git diff --check` before committing.
- Before committing and pushing, fetch and verify the target branch and its relation to the remote. Afterward, confirm the intended commit is pushed and the repository is synchronized.
