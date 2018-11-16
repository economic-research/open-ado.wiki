1. Make sure that you're only using paths relative to the root directory. The root directory is the directory where *<name-of-project.do>* is located.
2. Make sure that dofile uses `psave`, `puse`, `init` functionality whenever possible, in order to easily leverage `project` functionality within STATA.

### Further check your code
1. If your code creates new data make sure that it's only stored in `./constructed`.
2. Before trying to compile the entire project with `project <name-of-project> , build`, check that your code runs independently.