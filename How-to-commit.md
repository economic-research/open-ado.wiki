This section assumes that you use Git through the command window/terminal.

Step 0: If you haven't done it already, `clone` the repository: `git clone https://github.com/economic-research/open-ado.git`. From time to time you may want to get the newest code from our repository using `git pull`

1. *Stash* your changes by navigating through the source directory and typing `git add .`
2. *Checkout* to a new branch with `git checkout -b <name-of-new-branch>`. *name-of-branch* should be indicative of what you intend to accomplish with your code. E.g., *bug-fixes-main*
3. *Commit* your changes briefly describing what you did (if you haven't done so yet, stash your changes with `git add .`). Commit by typing `git commit -a -m "some message"`. If possible reference your commit to an existing issue, e.g., "this fixes #66". Treat this message as the title of your commit (hence, keep it short). If you want to elaborate further, add a sub-message as follows: `git commit -a -m "Title of commit" -m "Further explanation"`
4. *Push* your commit(s) with `git push --set-upstream origin <name-of-new-branch>`. After the first time pushing to a new branch you don't need to specify an upstream branch. You can simply type `git push`
5.  If you still need to add or modify code repeat 3-4 as many times as necessary. 
6. Once you're satisfied with your code go to GitHub's web interface and submit a `pull request` to `master`
7. Once your `pull request` has been accepted it becomes part of `master`. You can switch to your local `master` branch with `git checkout master` and get the newest code with `git pull`

Tips:
1. You can always get a report of the status of the repository by typing `git status`
2. git offer auto-complete, typically with using `TAB` 