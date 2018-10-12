(work-in-progress)

### 1. Fork the sawtooth-next-directory repository

Navigate to https://github.com/hyperledger/sawtooth-next-directory and click "Fork" button in the upper-right. 

Fork it to your username: https://github.com/{username}/sawtooth-next-directory

### 2. Clone the forked repository on your machine

`git clone git@github.com:{username}/sawtooth-next-directory.git my-sawtooth-next-directory`

`cd my-sawtooth-next-directory`

### 3. Add the main repo as an upstream so you can keep your fork up-to-date

`git remote add upstream https://github.com/hyperledger/sawtooth-next-directory`

`git remote -v`

### 4. Keep your fork master clean and up-to-date

`git fetch upstream`

`git checkout master`

`git rebase upstream/master`

`git push`

### 5. Create a feature branch

`git checkout -b feature\describe-feature`

... Make changes and test ...

### 6. Add Unit Tests and Integration Tests

### 7. Verify Changes (Build, Tests, Lint)

### 8. Commit the changes

`git commit -s -m 'Imperative wording description`

More information

[How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

### 10. Rebase the commit

`git fetch upstream`

`git rebase upstream/master`

### 11. Squash unnecessary commits (if any)

`git rebase -i master`
This will put you into vim with all of your commits listed at the top like so:
```
pick <git hash> 'This is commit message 1'
pick <git hash> 'This is commit message 2'
pick <git hash> 'This is commit message 3'
pick <git hash> 'This is commit message 4'
```
Go into insert mode and fixup or squash extraneous commits:
```
pick <git hash> 'This is commit message 1'
fixup <git hash> 'This is commit message 2'
squash <git hash> 'This is commit message 3'
pick <git hash> 'This is commit message 4'
```
write quit from editor

### 12. Push the feature branch to your fork of Github

`git push origin <your-branch-name>`

### 13. Make a Pull Request

### 14. Two reviewer must approve the pull request

### 15. Last approver does a Rebase Merge into master

Click on the dropdown button next to merge button and select rebase and merge. Then click rebase and merge

### Tips:
If you need to add more commits to a squashed commit. (you are correcting something from review or forgot to add something) run `git commit -s --amend`

If you forgot to sign your commits run:
`git commit --amend --signoff`
`git push --force origin <your-branch-name>`

