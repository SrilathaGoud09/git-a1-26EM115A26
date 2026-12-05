# Assignment 1 – Campus Canteen Menu

**Q1: Why are untracked files not included in a commit? What should you do?**

Untracked files are not yet monitored by Git. We must use `git add filename` to stage them before committing.

**Q2: What is the difference between `git diff` and `git diff --staged`?**

`git diff` displays unstaged changes. `git diff --staged` displays changes that have been staged and are ready to commit.

**Q3: Does `.gitignore` stop Git from tracking files that are already committed? How can you stop tracking a file but keep it on your computer?**

No. `.gitignore` does not stop tracking files already committed. Use `git rm --cached filename` to stop tracking a file while keeping it on your computer.

**Q4: What is the difference between `git restore` and `git restore --staged`?**

`git restore filename` discards unstaged changes. `git restore --staged filename` unstages a file but keeps its modifications.

**Q5: Why are meaningful commit messages important?**

Meaningful commit messages explain the changes made, make project history easier to understand, and help with debugging and teamwork.