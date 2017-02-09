This page is for summarizing how this repository is to be used by developers and presenting its branching model.

### First a heads up.
You should **Never, Ever push directly to the master or dev branch. NEVER.** Umm, never.
All active development work should be done on your personal branch (ex. `bob-fixingController`) or an issue branch (ex. `issue-buggyParameter`).

Designated team lead will be responsible for merging all individual contributions into the `dev` branch. Then finally onto `master` branch which is the pristine production/release branch.

## Branches

`master`: This is the release branch. At all times, the HEAD of this branch is the last stable release.

`dev`: This is the main development branch. All individual contributions get merged here. When development reaches a stage where the developers wish to make a release, it gets branched off to a rel-* branch. Only stable changes should be in here, and every commit should build fine.

`devname-*`: These are "private" transitory branches, which should start with the name of the developer who "owns" it in lowercase, eg. `melaniekwon-loginView`. Developers can do whatever they want with their branches, and nobody should commit to another developer's personal branches

`issue-*`: These are semi-temporary branches to fix cherry-picked issues. Multiple devs may be able to work together on particular issue branches.

## Merging Personal and Issue Branches into `dev` branch

When you are ready to submit your code for team members to review/test, [submit a pull request](https://help.github.com/articles/about-pull-requests/) to the `dev` branch. After code review and testing, your code will be merged to `dev`.