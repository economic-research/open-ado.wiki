### Check code to commit
1. Write in the preamble `cd "../../"`. project functionality automatically switches the working directory to where the dofile is hosted. Thus, we need to switch two directories up to reach the root folder.
2. Make sure that you're only using paths relative to the root directory. The root directory is the directory where *review_drugs.do* is located.
3. Make sure that dofile uses `psave` or `puse` functionality whenever possible.
4. Make sure that the ado files in your ado folder are up to date with `./source/ado`. If they are not, manually copy-paste from ./source/ado to your personal ado folder and type in STATA command window `discard`.

### Further check your code
1. If your code creates new data make sure that it's only stored in review-drugs-misc/constructed. If you create new data use `psave` functionality.
2. Before trying to compile the entire project with `project review_drugs , build`, check that your code runs independently.

### Commiting
This section assumes that use Git through the command window.

1. *Stash* your changes by navigating through the source directory and typing `git add .`
2. *Pull* your collaborators' changes next by typing `git pull`. The first time that you do so you will have to configure your username, login credentials and the URL of the remote (https://github.com/andres-jurado/review-drugs/).
3. If there were any conflicts in 2 Git will help you solve them.
4. *Commit* your changes briefly describing what you did. If possible reference your commit to an existing issue, e.g., "this fixes #66". Commit by typing `git commit -a -m "some message"`.
5. If your commit includes new code to the master file (`review_drugs.do`) check that your changes don't break anything by building the project with `project review_drugs , build`. If your changes don't include new code to the master file you can ignore this step.
6. *Push* your commit(s) by typing `git push`.

A dofile that you can use as an example is `./source/clean/clean_jstor_matchmaker.do`.