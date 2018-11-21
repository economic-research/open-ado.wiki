We use overleaf in our workflow to edit LaTeX/Beamer files collaboratively. Don't get us wrong, **overleaf sucks**, but we haven't found anything better.

The way we incorporate overleaf is by syncing overleaf to GitHub and then importing the repository as a project into overleaf. From there, overleaf will be able to read anything in the `master` branch, including tables and graphs from 'publishables'. There are two drawbacks from using overleaf:

1. It is slow
2. It generates a bunch of commits when importing data from GitHub