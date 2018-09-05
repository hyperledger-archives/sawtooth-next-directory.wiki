(work-in-progress)

### 1. Fork the sawtooth-next-directory repository

Navigate to https://github.com/hyperledger/sawtooth-next-directory and click "Fork" button in the upper-right. 

Fork it to your username: https://github.com/{username}/sawtooth-next-directory

### 2. Clone the forked repository on your machine

git clone git@github.com:{username}/sawtooth-next-directory.git my-sawtooth-next-directory

cd my-sawtooth-next-directory

### 3. Add the main repo as an upstream so you can keep your fork up-to-date

git remote -v

git remote add upstream https://github.com/hyperledger/sawtooth-next-directory

git remote -v

### 4. Keep your fork up-to-date

git fetch upstream

git checkout master

git merge upstream/master

git push

### 5. Create a feature branch

...

### N. Commit the changes

[How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)