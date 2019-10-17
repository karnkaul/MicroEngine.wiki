`MicroEngine` follows a simplified [Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/) at its core, and the [Shared Repository Model](https://help.github.com/en/articles/about-collaborative-development-models) on GitHub, using [Pull Requests](https://help.github.com/en/articles/about-pull-requests).

There are two kinds of branches in use:
1. `Persitent`: 
	1. Exist throughout the project's lifetime
	1. Amending/rebasing commits is forbidden: must **never** rewrite history
	1. Usually update via Pull Requests from other branches
1. `Transient`:
	1. Exist for short durations of time, eventually to be merged into a persistent branch
	1. Amending/rebasing is permitted on user branches 

>*Note: Rewriting history means amending / rebasing / resetting commits (such that `origin/{branch}` and `{branch}` end up with diverged histories).*

New changes are organised into user branches and kept up to date with `origin/dev` throughout their lifetime. Once completed, they are merged (fast-forwarded) into `origin/dev` via a [Pull Request](https://help.github.com/en/articles/creating-a-pull-request) (and eventually into `origin/master`). 

### Branch Constraints
1. `origin/master` (`Persistent`): The default public state of the repository
	* **Must** be stable (code builds and runs on all supported environments)
	* **Never** pushed to (except by administrators)
	* Used by: everyone
1. `origin/dev` (`Persistent`): The default development state of the repository (collaborators' "master")
	* **Must** be up-to-date with `master`
	* Never pushed to (except merges with `master`)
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

### Pull Requests
For more information visit [this page](https://help.github.com/en/articles/about-pull-requests).

**Creating Pull Requests:**
1. `git checkout dev` and ensure working directory is clean
1. Create a new user branch: `{username}/awesome-feature`
1. Commit, amend (not the root commit), rebase (on `dev`), push (to `origin/{username}/awesome-feature`), etc
1. When ready:
	1. Ensure branch is up-to-date with `origin/dev`; merge/rebase if not and resolve all conflicts
	1. Ensure user code is warning-free
	1. Run `Tools/clang-format.sh -r`
	1. Go to GitHub.com and select "New pull request" 
	1. Pick `base:dev` and `compare:{username}/awesome-feature`
	1. Add a meaningful description to the PR (include "close #{Issue}" if applicable)
	1. Select a reviewer and wait for them to review your changes
		1. If they request changes, make them and push another commit (on the same branch, and don't rewrite history any more!)
		1. Otherwise click "Merge" on the Pull Request
	1. Pull the latest in to your local `dev`, and fast-forward your branch to the merged commit (and delete the branch if required)

**Reviewing Pull Requests (to `origin/dev`):**
1. Ensure the target branch is `dev` (not `master`), and the compare branch is up-to-date with it
1. Ensure linked issue (if present) is correct (and add/edit if necessary)
1. Ensure all configured status checks pass (`build`, `build_release`, etc), if any
1. Checkout the compare branch (`{username}/awesome-feature`)
1. Ensure changes conform to [standards](Coding-Standards) and respect `.editorconfig`
1. Ensure the build passes on all environments you have locally configured
1. Ensure the executable does not crash under any obvious conditions
1. Run `Tools/clang-format.sh -r` and ensure there are no changes
1. Take a decision:
	1. If all is good, select "Approve"
	1. Otherwise add comments for the PR author and select "Request changes"
1. Click "Submit Review"
