 > \[!NOTE]
>
> `git clean -fdx`
>
> `git clean -fdx` is used to `permanently delete all untracked files and directories from your Git working directory`, **including files that are ignored by .gitignore**.
> Running this command will completely wipe your workspace of build artifacts, local configuration files, dependency folders (like node_modules), and any temporary files, effectively restoring your project to a pristine state.
> 
> **This Cannot Be Undone**  
> Because these files are untracked, Git does not have a history or backup of them. Running this command **bypasses the recycle bin** and permanently deletes the files
> 
> ---
> **Breakdown of the Flags**
>
> - `-f` **(force)**: Git's default configuration requires this flag to execute a deletion, preventing accidental wipes.
> - `-d` **(directories)**: Tells Git to remove untracked directories in addition to individual untracked files.
> - `-x` **(ignored files)**: Overrides standard .gitignore rules. This forces Git to delete ignored files like .env, build caches, and compiler outputs.
>
> - `git clean -ndx`  -  Preview exactly what Git plans to delete - Dry Run
> - `git clean -fdx`  -  Execute the Full Clean
> - `git clean -ffdx` - If you have untracked folders containing their own .git subdirectories (like submodules), `git clean -fdx` will skip them. To force-delete those as well, you must use a double force flag:
>
> ---
>
> **git reset / git reset --hard**
>
> `git reset` **moves your current branch pointer (HEAD) to a specified commit** to undo commits, unstage files, or discard local changes
>
> The behavior of the command depends on which of the three primary modes you use:
>
>| **Mode** | **CMD example** | **Commit History (HEAD)** |**Staging Area (Index)**|**Working Directory (Your files)**|**Best Use Case**|
>| :--- | :--- | :--- |:--- |:--- |:--- |
>|`--soft`|`git reset --soft HEAD~1`|Moves back|**Kept** (**Staged**)|**Kept**|Redoing or combining recent commit messages.|
>|`--mixed (default)`|`git reset HEAD~1`|Moves back|**Reset** (**Unstaged**)|**Kept**|Unstaging files or editing code before recommitting.|
>|`--hard`|`git reset --hard HEAD~1`|Moves back|**Reset** (**Deleted**)|**Reset** (**Deleted**)|Completely wiping out local commits and uncommitted edits.|
>
>
> **Common Everyday Commands**
>
> - **Unstage a single file** -  Run `git reset <file>` to remove a file from the staging area while keeping your code edits intact.
> - **Unstage everything**    -  Run `git reset` without arguments to unstage all files added via `git add`
> - **Undo the last commit (keep changes)** - Run `git reset HEAD~1` to undo your last commit and place the modified files back into your working directory
> - **Wipe all local changes** - Run `git reset --hard HEAD` to discard all uncommitted changes and match the last commit cleanly
> 
>
> `2. git reset `
>
>
> ```bash
> PS C:\santarvedi\ga> git status
> On branch main
> Your branch is up to date with 'origin/main'.
>
> Untracked files:
>  (use "git add <file>..." to include in what will be committed)
>        .github/workflows/checkout.yaml              **UN-TRACKED**
>
> nothing added to commit but untracked files present (use "git add" to track)
> 
> PS C:\santarvedi\ga> git add .                       **ADD**
> warning: in the working copy of '.github/workflows/checkout.yaml', LF will be replaced by CRLF the next time Git touches it
> PS C:\santarvedi\ga> git status
> On branch main
> Your branch is up to date with 'origin/main'.
>
> Changes to be committed:
>  (use "git restore --staged <file>..." to unstage)
>        new file:   .github/workflows/checkout.yaml    **STAGED**
>
>
> PS C:\santarvedi\ga> git reset                         **RESET**
> PS C:\santarvedi\ga> git status
> On branch main
> Your branch is up to date with 'origin/main'.
>
> Untracked files:
>  (use "git add <file>..." to include in what will be committed)
>        .github/workflows/checkout.yaml                **UN-STAGED**
>
> nothing added to commit but untracked files present (use "git add" to track)
> 
>```
> ---
>
> `3. git reset --hard`
>
> ```bash
>
>PS C:\santarvedi\ga> git status
>On branch main
>Your branch is up to date with 'origin/main'.
>
>Untracked files:
>  (use "git add <file>..." to include in what will be committed)
>        .github/workflows/checkout.yaml                             **UN-TRACKED**
>
>nothing added to commit but untracked files present (use "git add" to track)
>
>
>PS C:\santarvedi\ga> git add .                                      **ADD**
>warning: in the working copy of '.github/workflows/checkout.yaml', LF will be replaced by CRLF the next time Git touches it
>PS C:\santarvedi\ga> git status
>On branch main
>Your branch is up to date with 'origin/main'.
>
>Changes to be committed:                                            **STAGED**
>  (use "git restore --staged <file>..." to unstage)
>        new file:   .github/workflows/checkout.yaml
>
>
>
>PS C:\santarvedi\ga> git reset --hard                               **RESET-HARD**
>HEAD is now at 3043fba workflow-run
>
>
>PS C:\santarvedi\ga> git status
>On branch main
>Your branch is up to date with 'origin/main'. 
>
>nothing to commit, working tree clean                              **UN-STAGED, DELETED**
>PS C:\santarvedi\ga> git status
>On branch main
>Your branch is up to date with 'origin/main'.
>
>nothing to commit, working tree clean
>
>
>```
> ---
>
>
> `git reset --hard` vs `git clean -fdx`
>
> Running `git reset --hard` and `git clean -fdx` **together completely wipes all uncommitted work, untracked files, and ignored files**, returning your repository to the exact state of the last commit (a fresh clone state).
>
>
> #### What each command does ####
>
> - `git reset --hard`. Reverts all tracked files (files Git already knows about) in your working directory and staging area back to the most recent commit (HEAD), permanently discarding any uncommitted modifications.
> - `git clean -fdx`. Deletes all untracked files and directories that `git reset --hard` ignores.
>     - `-f` **(force)**. Required by Git to actually delete files.
>     - `-d` **(directories)**. Deletes untracked folders in addition to standalone files.
>     - `-x` **(ignored files)**. Deletes files listed in `.gitignore` as well—such as `.env` files, build outputs (`dist/`, `build/`), and dependency folders (`node_modules/`).
> 
> 
> #### Safety checks before running ####
> 
> Because **uncommitted changes and cleaned files cannot be recovered** via Git once deleted, take these precautions first:
>
> - **Run a dry run first**. Use `git clean -fdxn` (adding `-n`) to preview the exact list of untracked and ignored files that will be deleted before executing it
> - **Protect local secrets and dependencies**. If you only want to delete new untracked files without wiping `.env` configs or `node_modules/`, drop the `-x` flag and run `git clean -fd` instead.
> - **Save work temporarily**. If you might need your current edits later, run `git stash -u` instead to safely shelve both tracked changes and untracked files.
> 
> ---
>
> ### `git rebase`
> 
> 
> `git rebase` **is a command that integrates changes from one branch into another by moving—or "replaying"—your branch's commits onto the tip of a target branch**
> 
> Instead of tying two branches together with an extra merge commit, rebasing rewrites project history to create a clean, straight line of commits
> 
> #### `How It Works`
>
> Imagine you create a `feature` branch off `main`. While you work, a teammate adds new commits to `main`. When you run `git rebase main` from your feature branch
>
> - **Unplugs your work**. Git temporarily sets aside the commits you made on `feature`
> - **Updates the base**. Git fast-forwards your `feature` branch to match the latest commit on `main`
> - **Replays your commits**. Git applies your saved commits one by one on top of the updated `main` branch. Because they are applied to a new starting point, Git generates brand-new commit IDs (hashes) for each one
>
> ---
>
> ### `Rebase` vs. `Merge`
>
> Both commands combine work from different branches, but they handle history differently:
> 
> 
>| **Feature** | `git rebase` | `git merge` |
>| :--- | :--- | :--- |
>|**Commit History**|**Linear**. Looks like all work happened sequentially in one straight line.|**Branched**. Shows exact fork and join points with a dedicated merge commit.|
>|**History Modification**|**Rewrites history** by creating new commit hashes.|**Preserves history** exactly as it happened without altering existing commits.|
>|**Best Use Case**|Updating a local feature branch with the latest `main` changes before opening a Pull Request.|Combining completed feature branches into shared branches like `main`|
>
> 
> ---
>
> ### `git pull origin main` vs `git rebase main`
>
> The core difference is **how they integrate changes and where those changes come from**: `git pull` downloads remote updates and merges them, while `git rebase` moves your local commits onto another branch locally without talking to the remote server.
>
> #### Side-by-side comparison
>
>| **Feature** | `git pull origin main` | `git rebase main` |
>| :--- | :--- | :--- |
> |**Network access**|**Yes**. Fetches new commits from the remote server (`origin`) first|**No**. Works strictly with the local `main` branch already on your machine|
> |**Under the hood**|Runs `git fetch` + `git merge`.|Replays your current branch's commits on top of your local `main`.|
> |**Commit history**|Preserves true chronological history and creates a **merge commit** when branches diverge.|Rewrites commit hashes to create a **straight, linear history** with no merge commits.|
> |**Safety on shared branches**|**Safe**. Does not alter existing commit IDs|**Risky**. Rewriting history breaks things if others are working on the same branch.|
>
>
> #### What happens step by step
> 
> - `git pull origin main` **updates and merges**. Git connects to your remote repository (`origin`), downloads the latest commits from `main`, and merges them into whatever branch you are currently on. If both branches have new work, Git ties them together with an extra "merge commit"
> - `git rebase main` **replays your work locally**. Git looks only at your local `main` branch (if you haven't fetched recently, it won't know about new commits on GitHub/GitLab). It temporarily lifts your current branch's commits, fast-forwards your branch to match local `main`, and puts your commits back on top one by one.
> 
>
> #### Which one should you use?
>
> - Use `git pull origin main` when you want to quickly grab the latest remote updates from `main` into a shared branch without rewriting history
> - Use `git pull --rebase origin main` if you want the best of both worlds on a personal feature branch: it fetches the latest remote changes and keeps your commit history clean and linear. (Note: If you have already pushed your feature branch, you will need `git push --force-with-lease` afterward)
>
>
> ###  `git rebase main` works only on `local` copies of both `main` and `feature` branches?
>
> Yes, `git rebase main` works strictly on the local copies of both branches. Git never talks to your remote server (like GitHub or GitLab) during a rebase; it only uses data already stored on your computer.
> 
>
> #### How it affects each branch
>
> - **The `main` branch**. When you run `git rebase main`, Git looks at your local `main` branch. If someone pushed new code to the remote `main` branch and you haven't pulled or fetched it yet, your rebase will use your outdated local version
> - **The `feature` branch**. Git moves your **local** feature commits onto the tip of `main`. If you have already pushed this feature branch to the remote server earlier, the remote copy will not update automatically—you will need to force-push (`git push --force-with-lease`) afterward.
>
>
> #### How to rebase against the latest remote main
> 
> You don't actually have to switch to `main` and pull it first. You can update your remote-tracking branch and rebase directly onto that: 
>
> 1. **Fetch the latest remote changes**. Run `git fetch origin` to update your computer's read-only snapshot of the remote server (`origin/main`).
> 2. **Rebase onto the remote-tracking branch**. While on your feature branch, run `git rebase origin/main`
>
> (Note: Even `origin/main` is still a local snapshot stored on your hard drive, which is why `git fetch` is required to keep it current.)
>
> 
> ---
>
>

Git Config
- git config list --local
```
core.repositoryformatversion=0
core.filemode=false
core.bare=false
core.logallrefupdates=true
core.symlinks=false
core.ignorecase=true
remote.origin.url=https://github.com/santarvedi/ga.git
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.main.remote=origin
branch.main.merge=refs/heads/main
branch.main.vscode-merge-base=origin/main
user.name=Srinivas Antarvedi
user.email=srinivas.antarvedi@gmail.com
```
- git config list --global
```
user.name=Naga Antarvedi
user.email=nagaantarvedi@fortna.com
credential.https://scm.wcs.fortna.com.provider=github
```


###### Global Configuration To edit the global config (applies to all repositories)
- git config --global --edit
```
This opens the ~/.gitconfig file in your default editor (often vi if none is set).
Press `i` to enter insert mode in `vi` editor
Make changes, then press `Esc`, type `:wq,` and hit Enter to save and exit
```

###### Local Configuration For repository-specific settings
- git config --edit
```
This edits .git/config inside the current repo
```

- Check specific values (Get Values)
```
git config user.name            ( Srinivas Antarvedi )
git config user.email           ( srinivas.antarvedi@gmail.com )

git config --global user.name   ( Naga Antarvedi )
git config --global user.email  ( nagaantarvedi@fortna.com )

Tip: Use --global for all repos, omit it for local changes.

```

- Check specific values (Set Values)
```
git config user.name  "Srinivas Antarvedi"
git config user.email  "srinivas.antarvedi@gmail.com"

git config --global user.name "Naga Antarvedi"
git config --global user.email "nagaantarvedi@fortna.com"

Tip: Use --global for all repos, omit it for local changes.

```


>Git Remote
```
Git remote is a command used to manage the set of repositories (remotes) whose branches you track.
It allows you to add, remove, and manage connections to other repositories.
```
- Listing Remotes (To list all the remotes associated with your repository, use)
```
git remote
```

- To list remotes with their URLs, use:
```
git remote -v
```

- Adding a Remote (To add a new remote repository, use:)
```
git remote add <name> <URL>

ex:
git remote add origin https://github.com/user/repo.git
```

- Removing a Remote
```
git remote remove <name>

ex:
git remote remove origin
```

- Renaming a Remote
```
git remote rename <old> <new>

ex:
git remote rename origin upstream
```

- Fetching from a Remote (To fetch updates from a remote repository, use:)
```
git fetch <name>

ex:
git fetch origin
```

- Setting the URL for a Remote (To change the URL of a remote repository, use:)
```
git remote set-url <name> <newurl>

ex:
git remote set-url origin https://github.com/user/newrepo.git
```


> Cheat Sheet
##### Setup & Configuration
```
git config --global user.name "Your Name"        # Set global username
git config --global user.email "you@example.com" # Set global email
git config --list                                # View all configurations
git help                                         # Show help for commands
```

##### Repository Initialization & Cloning
```
git init                               # Initialize a new repository
git clone <repo_url>                   # Clone a remote repository
git clone --branch <branch> <repo_url> # Clone specific branch
```

##### Staging & Committing
```
git add <file>           # Stage a file
git add .                # Stage all changes
git status               # Show working tree status
git diff                 # Show unstaged changes
git commit -m "message"  # Commit staged changes
git commit -am "message" # Stage & commit tracked files
```

##### Branching & Merging
```
git branch                                  # List branches
git branch <name>                           # Create branch
git branch -D <name>                        # Delete branch
git branch -m <old-branch> <new-branch>     # Move/rename a branch
git branch -M <old-branch> <new-branch>     # --move --force, iff, <new-branch> already exists
git checkout <name>                         # Switch branch
git checkout -b <name>                      # Create & switch branch
git merge <branch>                          # Merge branch into current
git config --global init.defaultBranch main # To ensure Git automatically uses main instead of master whenever you
                                            initialize a completely new project locally, run the following global
                                            configuration command
```

##### Remote Operations
```
git remote                         # List remotes 
git remote -v                      # list remotes with their URLs
git remote add origin <url>        # Add remote
git remote set-url <name> <newurl> # To change URL of a repository
git fetch                          # Fetch changes
git pull                           # Fetch & merge
git push                           # Push changes
git push -u origin <branch>        # Push & set upstream
```

##### History & Inspection
```
git log                            # Commit History  
git log --oneline                  # Commit History in oneline  
git log --oneline -n 5             # Top 5 commits  
```




##### Undoing Changes
```
git restore <file>        # Discard changes in file
git reset --soft <commit> # Move HEAD, keep changes staged
git reset --hard <commit> # Reset & discard changes
git revert <commit>       # Create commit to undo changes
```

##### Stashing
```
git stash      # Save uncommitted changes
git stash list # List stashes
git stash pop  # Apply & remove latest stash
```

##### Tags
```
git tag                           # List tags
git tag <tagname>                 # Create lightweight tag
git tag -a <tagname> -m "message" # Annotated tag
git push origin <tagname>         # Push tag
```

##### Advanced Tools
```
git rebase <branch>      # Reapply commits on another base
git reflog               # Show HEAD history
git cherry-pick <commit> # Apply specific commit
```

##### Checkout - Git commit ID
```
Get the commit ID (SHA) that you want to checkout.
From your local repository, you can get the commit SHA from the log

$ git log
$ git checkout <commit-id-sha>

You need to be very careful with this checkout. It will be in the detached HEAD mode.
Meaning, you can play around with making the changes without impacting any branches.
So if you need to make any actual changes to a specific commit, use a branch checkout
as explained in the next step

$ git checkout -b <new-branch-name> <commit-id-sha>
```

##### Checkout/revert/reset commit ID
```
                              Modifies   Safe for            Result
                              History    Shared branches 

$ git checkout <commit>       No         Yes                  Switches your working tree to that commit in a
                                                              read-only "detached HEAD" state.
                          
$ git revert   <commit>       No         Yes                  Creates a brand-new commit that reverses the exact
                                                              changes of the specified ID. 

$ git reset    <commit>       Yes        No                   Moves the current branch pointer backward,
                                                              effectively erasing or restaging subsequent commits.
```

---

##### Stashing
```
git stash is a Git command that temporarily saves your uncommitted changes
 so you can work on something else without committing incomplete work.

Think of it as putting your current work into a "temporary drawer." Later,
 you can retrieve those changes and continue where you left off.

(I). Suppose you modified some files.

$ git status
modified: app.js
modified: styles.css

Now you need to switch branches, but you don't want to commit unfinished work.

1. Save your changes
$ git stash

Git saves your modified tracked files and restores your working directory to
 the last commit.

2. Switch branches
$ git checkout feature/login

work on other task.

3. Restore your changes

When you are ready to continue: 
$ git stash pop

This:
      - Restores your changes.
      - Removes the stash from the stash list

(II) Cheat

$ git stash push -m "WIP: login page"     # Save with a message

$ git stash list                          # View all stashes
  stash@{0}: On main: WIP: login page
  stash@{1}: On feature: Fix navbar

$ git stash apply                         # Apply stash without deleting it            
$ git stash apply stash@{1}               # Apply a specific stash without deleting

$ git stash drop stash@{0}                # Removes a stash
$ git stash clear                         # Removes all stashes


$ git stash -u                            # By default, git stash only stashes changes
$ git stash --include-untracked           #  to tracked files, to also stash new(untracked)
                                          #files use either of these

$ git stash -a                            # To include ignored files as well.


When should you use git stash ?

Use it when you:
  - Need to quickly switch branches
  - Want to save latest changes without committing unfinished work
  - Are experimenting and don't want to create a temporary commit
  - Need to pause one task to work on another

In short, git stash is a convenient way to temporarily set aside uncommitted changes
so you can work on something else, then restore those changes later. 

```