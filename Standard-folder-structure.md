## Why folder structure?

Following a standard folder structure is necessary to work with a team. Because everyone's folder structure look differently we defined everything based on relative paths: the relative position with respect to the root directory (the directory that contains the code in a repository)

## Relevance

This sections **doesn't** apply to this particular ado repository, but instead to other ongoing projects that require access to data.

## Conventions

In most of our project we adopt the following conventions regarding folder structure:

1. We synchronize data using Google Drive (now Backup and Sync) and code using GitHub.
2. We divide our code repository into 'source', 'temp' and 'publishables'. 'source' contains code (itself divided into subfolders according to the function of code), 'temp' is meant to store temporary files that are deleted after compilation (and never uploaded to GitHub), 'publishables' stores LaTeX documents (including the paper itself), tables and graphs into their own respective subfolders (usually called, 'docs', 'tables' and 'graphs')
3. The data repository is divided into: 'raw', 'constructed' and 'misc'. 'raw' contains data from primary sources. You are never supposed to modify files contained in 'raw'.  'constructed' contains all datasets that are constructed or modified using the code in the repository. 'misc' includes data documentation, discussion papers and literature that we want to share.

We always order folder in the following manner: the code repository is always **one** folder down in hierarchy compared to the data folder. In other words, the root directory is always **two** folders down in hierarchy. This is a practical example for someone who was using Windows and was working on 'my-shinny-project':

Location of data: C:\Users\johndoe\Google Drive\my-shinny-project-data\
Location of code: C:\Users\johndoe\Google Drive\Codes\my-shinny-project-codes\

Note that even if both folders are located in the Google Drive folder only ../../my-shinny-project-data/ is synced across collaborators through Google Drive. my-shinny-project-codes is synced shared through GitHub.