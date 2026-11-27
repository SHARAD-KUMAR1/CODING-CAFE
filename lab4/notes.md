# Lab 4: Git & GitHub

1. `--global` stores the setting in my user-wide Git configuration, so it applies across my repositories on this computer. Without it, Git stores the setting only for the current repository (or reports an error if I am not inside a repository).

2. `ls -a` shows hidden entries that ordinary `ls` omits, including `.git`. `.git` holds the repository's configuration, references, and object database, including its commit and file history.

3. Before adding `.gitignore`, Git offered one file: `README.md`. The folder was empty apart from the README I created, so there were no `.venv` files or unfamiliar project files to identify.

4. After creating `.gitignore`, no files disappeared from `git status` because this folder had no `.venv/`, cache, bytecode, or `.DS_Store` files. The new `.gitignore` itself appeared as an untracked file.

5. `.gitignore` should be committed because it documents which generated or local files Git should leave out. Committing it shares those rules with everyone who clones the repository.

6. `README.md` moved from “Untracked files” to “Changes to be committed.” `git add` copied its current contents from the working directory into the staging area, ready for the next commit.

7. Git created the commit and summarized the file changes. It reported **2 files changed**: `README.md` and `.gitignore`.

8. The first seven characters are the abbreviated commit hash, a short identifier for the commit. It lets me refer to or find that commit without typing its full hash.
