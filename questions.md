1. What is the difference between Git and GitHub?
- Git: Distributed version control system used to track code changes.
- GitHub: Cloud-based platform used to host Git repositories and collaborate.

2. What is a remote repository, and why do we need one?
A remote repository is a repository hosted on a server like GitHub. It helps store code online, share changes and collaborate with other developers.

3. Difference between git clone and git init?
- git clone → Copies an existing remote repository to the local system.
- git init → Creates a new local Git repository.

4. Difference between git commit and git push?
- git commit → Saves staged changes in the local repository.
- git push → Uploads committed changes to the remote repository.

5. Difference between git diff, git diff --staged and git diff HEAD?
- git diff → Shows unstaged changes.
- git diff --staged → Shows staged changes.
- git diff HEAD → Shows all tracked changes compared with the last commit, both staged and unstaged.

6. Difference between git restore <file> and git restore --staged <file>?
- git restore <file> → Discards unstaged changes in a file.
- git restore --staged <file> → Removes the file from staging but keeps its changes in the working directory.

7. Difference between git reset --soft, --mixed and --hard? Which is dangerous and why?
- Soft: Removes the last commit but keeps changes staged.
- Mixed: Removes the last commit but keeps changes unstaged.
- Hard: Removes the last commit and discards associated changes.
Dangerous: Hard reset, because it can permanently delete uncommitted changes and discard committed work from the current branch history.

8. Why should you commit often and write clear commit messages?
- Helps track changes easily.
- Makes debugging easier.
- Helps identify which changes caused an issue.
- Makes collaboration easier.
- Clearly explains the purpose of each commit.
