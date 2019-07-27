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