## Rule sets

1. One cannot directly push to `master`

2. Changes to `master`:
- should originate from `develop`,
- must be production-ready,
- only occur with a release,
- and are merged via PR.

3. Changes to `develop` branch:
- must be merged via PR,
- with a non-self review.

## Branch names
`master` - code version currently in production

`develop` - completed code under testing

`task-name` - feature branch, created for any logical piece of the project (issue/task)

***

_Note:_ `develop` branch is not used until the code is tested or issues are combined for production deploy. Currently `task-name` branches should be merged into `master` with rule set #3.