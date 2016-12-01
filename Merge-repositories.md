### Situation

* Repo A should be merged in to repo B
* Repo A's files should be relocated into a subfolder of repo B
* We want to preserve history of repo A as good as possible

### Procedure:

* Clone both repositories
* In repo A, checkout a new branch `to-be-merged`
* Rewrite commits of repo A such that all changes are applied in the desired subfolder by `git filter-branch -f --tree-filter 'mkdir -p <FOLDER_NAME>; mv -t <FOLDER_NAME> * .* || true'`
* In repo B, add local repo A as a remote via `git remote add <REMOTE_NAME> <LOCAL_PATH>`
* In repo B, fetch the remote via `git fetch <REMOTE_NAME>`
* Merge branch from repo B via `git pull <REMOTE_NAME> to-be-merged`; give the merge commit a meaningful message
* And that's it. The merge commit now merges the two (otherwise unrelated) strands of commits of the two repositories. `git log --oneline --graph` shows this nicely

### Limitations

* This procedure does not update references to github issues in the commit messages