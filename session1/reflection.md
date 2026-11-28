Session 1 Reflection
Part 5 : Reflection and Evidence

## Q1
A commit history gives a clear timeline of how a project changes over time, making maintenance much easier when something breaks. Each commit message explains what change was made so you can pinpoint when a problem was introduced instead of guessing. For example, in `scm-lab-evidence`, keeping separate commits such as adding `README.md`, adding my student details, and adding `.gitignore` makes each step easy to inspect. If an accidental line or ignore rule later causes an issue, I can check the log and trace back to the exact commit that caused it.

## Q2
Git is the version control tool running locally on my computer in Git Bash inside `~/Documents/scm/scm-lab-evidence`. It stores local snapshots in `.git`, lets me create branches like `session1-notes`, merge changes, and discard local edits with `git restore`. GitHub is the cloud-based platform that hosts remote repositories online, such as my GitHub Skills exercise repository and `https://github.com/qsyifaa/scm-lab-evidence.git`. GitHub provides a web interface, remote branch backups, pull requests, and a shared place to sync work across devices or collaborators.

## Q3
Working on a separate branch and using a pull request keeps `main` from receiving unfinished, unreviewed, or broken changes directly. It protects the main line of work from accidental bugs or conflicting edits while letting you review changes carefully before merging. In team or coursework projects, this also lowers the risk of overwriting someone else's work or shipping a broken version by mistake.

## Q4
Commands such as `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, `git restore`, and `git remote add origin` only changed files, branches, history, or configuration on my computer. Commands like `git clone` and `git pull` bring data down from GitHub to my local machine rather than changing the remote repository. The command that actually updated GitHub was `git push`, which uploaded my local commits to the remote repository.

## Concept Table

| Term | Definition |
| :--- | :--- |
| Repository | A project folder along with its full commit history. |
| Working tree (working directory) | The project files on your computer that you view and edit directly. |
| Staging area (index) | The set of changes selected with `git add` to be included in the next commit. |
| Commit | A saved snapshot of project changes with a message, author, and timestamp. |
| Branch | A movable pointer to a line of commits used to work on changes separately. |
| Merge | Combining changes from one branch into another branch. |
| Remote | A version of the repository hosted elsewhere, such as `origin` on GitHub. |
| Push / Pull / Clone | Uploading commits to a remote (`push`), downloading and merging remote changes (`pull`), or copying a remote repository onto your computer (`clone`). |