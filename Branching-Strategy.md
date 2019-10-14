`MicroEngine` follows a simplified [Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/). 

There are two kinds of branches in use:
1. `Persitent`: 
    1. Exist throughout the project's lifetime
    1. Amending/rebasing commits is forbidden: must **never** rewrite history
    1. Usually update via Pull Requests from other branches
1. `Transient`:
    1. Exist for short durations of time, eventually to be merged into a persistent branch
    1. Amending/rebasing is permitted on user branches 

>*Note:Rewriting history means amending / rebasing / resetting commits (such that `origin/{branch}` and `{branch}` end up with diverged histories).*

New changes are organised into user branches and kept up to date with `origin/dev` throughout their lifetime. Once completed, they are merged (fast-forwarded) into `origin/dev` via a [Pull Request](https://help.github.com/en/articles/creating-a-pull-request) (and eventually into `origin/master`). 

Branch constraints and best practices:
1. `origin/master` (`Persistent`): The default public state of the repository
    * **Must** be stable (code builds and runs on all supported environments)
    * **Never** pushed to
    * **Only** updates via approved PRs
    * Used by: everyone
1. `origin/dev` (`Persistent`): The default development state of the repository (collaborators' "master")
    * **Must** be up-to-date with `master`
    * **Never** pushed to
    * Should be stable
    * Updates via merges with `master` and user/feature branches
    * Used by: Collaborators, contributors
1. User branches (`Transient`): Individual branches for development / testing / prototyping / etc
    * Should always be up to update with `dev`
    * Should minimise commit count before merging back into `dev`
    * Rewriting history is encouraged when aiding in the above
    * Updates: `dev` => `{branch}`  can be rebased, but `{branch}` => `dev` must be fast-forwarded via a PR
    * Create them via `git branch {username}/{branch-name}`; that will group them into "directories" in GUI clients
    * Used by: Individual collaborators
1. Feature branches (`Transient`): Individual long-running features, potentially collaborated upon
    * Must have a corresponding Issue being tracked
    * Should always be up to update with `dev`
    * Should avoid rewriting history
    * Used by: Individual / multiple collaborators
1. Hotfix branches (`Transient`): Urgent fixes that are inteded to be merged into `master` instead of `dev`
    * Must have a corresponding Issue being tracked
    * Must have as few commits as possible
    * Must merge back into `master` as soon as possible (via a Pull Request)
    * Used by: Collaborators
