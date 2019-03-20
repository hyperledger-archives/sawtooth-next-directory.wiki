(Work in Progress) - Please fill in empty sections upon going through or helping others through the exercises.

We use [git](https://git-scm.com/) to track revisions of the project codebase.

Pull requests (PRs) are initiated from a branch created on your fork of the sawtooth-next-directory repository. Each feature in a PR is expected to have its commits squashed into one. Merging a feature as a single commit makes it easier to undo in the event it breaks the application. When we review PRs, we check the commits to ensure they are squashed and mark PRs as "Changes Requested" when they don't meet this policy. 

Squashing within a branch has proven to be tricky for new contributors. Below are a few (but not all) guidelines to follow while squashing your commits:

### Fork the sawtooth-next-directory repository

Navigate to https://github.com/hyperledger/sawtooth-next-directory and click "Fork" button in the upper-right. 

Fork it to your username: https://github.com/{username}/sawtooth-next-directory

### Clone the forked repository on your machine

`git clone git@github.com:{username}/sawtooth-next-directory.git my-sawtooth-next-directory`

`cd my-sawtooth-next-directory`

### Add the main repo as an upstream so you can keep your fork up-to-date

`git remote add upstream https://github.com/hyperledger/sawtooth-next-directory`

`git remote -v`

### Keep your fork develop clean and up-to-date

`git fetch upstream`

`git checkout develop`

`git rebase upstream/develop`

`git push origin develop`

### Create a feature branch

`git checkout -b feature\describe-feature`

... Make changes and test ...

### Add Unit Tests and Integration Tests

### Verify Changes (Build, Tests, Lint)

### Commit the changes

`git commit -s -m 'Imperative wording description`

More information

[How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

### Run formatter, linter, and tests:

This is to be able to pass travis when making your PR

Formatter:  `./bin/build -f`

Linter:  `./bin/build -l`

Tests:  `./bin/build -t`

### Rebasing commits within your feature branch

#### update the remotes for your upstream branch

`git fetch upstream`

#### grab the latest changes for your upstream branch

`git pull upstream/develop`

#### Perform an interactive rebase

(From your feature branch)

`git checkout <feature_branch>`

Kick off the rebase

`git rebase -i upstream/develop`

This will put you into vim with all of your commits listed at the top like so:
```
pick <git hash> 'This is commit message 1'
pick <git hash> 'This is commit message 2'
pick <git hash> 'This is commit message 3'
pick <git hash> 'This is commit message 4'
```

The commits are listed such that they roll upwards, and can be rearranged in this view such that the message you want to display can be listed at the top. The topmost commit should be a 'pick' as squashes move upward.
Go into insert mode and fixup or squash extraneous commits:

```
pick <git hash> 'Commit messages for feature/task 1'
squash <git hash> 'Merging develop... changes related to task1'
squash <git hash> 'Fixed typo.... changes related to task1'
pick <git hash> 'Commit messages for feature/task 2'
```
write quit from editor

Resolve any conflicts that occur as a result of the rebasing.

If there are conflicts, and they have been resolved, your rebase is still underway. Continue it:

`git rebase --continue`

// push the feature branch to your fork of Github

`git push origin <your-branch-name>`

### Make a Pull Request

### Two reviewers must approve the pull request

### Last approver does a Rebase Merge into develop

Click on the dropdown button next to merge button and select rebase and merge. Then click rebase and merge

### Tips:
If you need to add more commits to a squashed commit. (you are correcting something from review or forgot to add something) run `git commit -s --amend`

If you forgot to sign your commits run:
`git commit --amend --signoff`
`git push --force origin <your-branch-name>`

