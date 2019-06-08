1. `git status`: provides an overview of modified and stashed files, as well as the current branch
2. `git branch -l`: list local branches and indicates what the current branch is
3. `git add .`: adds all modified files to be commited
4. `git commit -a -m "Title" -m "Details and further explanations"`: commits changes
5. `git push --set-upstream origin name-of-branch`: pushes a new branch to a _new_ remote branch (i.e., the new remote branch doesn't exist yet)
6. `git push`: push changes to an _existing_ remote branch
7. `git pull`: pull commits from remote
8. `git checkout name-of-branch`: switches to a given branch
9. `git checkout name-of-commit`: switches to a given commit _within_ the same branch
10. `git checkout -b name-of-new-branch`: creates a new branch and switches to it. If you have changes that have not been staged, you can add them with `git add .` first. 
11. `git log`: provides a history of commits
12. `git diff --no-index file1.txt file2.txt`: compare two files using git