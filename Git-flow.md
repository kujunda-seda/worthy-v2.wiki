## Contribution Flow

1. Go to your local cloned repository folder. If it's the first time you clone a repo consult [GitHub documentation](https://help.github.com/en/articles/cloning-a-repository).

`cd ~/repo-path/Worthy-v2`

2. Check out to branch `develop`

`git checkout develop`

3. Pull current version

`git pull`

4. Create a new branch from develop with a name relevant to your task `task-name` and checkout at it

`git checkout -b task-name`

5. Perform your task modifying, adding or deleting files in a local repository

6. Add all changes including newly added non-tracked files to commit

`git add -A`

7. Commit your changes with a meaningful message

`git commit -m "meaningful message"`

8. Push your commit to remote repository
- first time you push to set up remote tracking `git push -u origin task-name`
- after initial push this is sufficient `git push`

9. Go to GitHub repository and add a pull request to merge your `task-name` branch into `develop`
- on main repository page `Your recently pushed branches:` > `Compare & pull request`
- or go to your `task-name` branch and right to branch name `New pull request`
- choose base branch `develop`
- leave a comment
- press `Create pull request` button.

10. Wait for the repository owner to review your pull request.

## Rule sets

1. One cannot directly push to `master` and `develop` branches.

2. Changes to `master`:
- should originate as a merge from `develop`,
- must be production-ready,
- only occur with a release.

3. Changes to `develop` branch:
- must be merged via PR,
- with a non-self review,
- should be merged with squashed commits option.

## Branch names
`master` - code version currently in production

`develop` - completed code under testing

`task-name` - feature branch, created for any logical piece of the project (issue/task)

***

_Note:_ `develop` branch is not used until the code is tested or issues are combined for production deploy. Currently `task-name` branches should be merged into `master` with rule set #3.