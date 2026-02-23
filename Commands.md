## Setup and initialization
1. ```git config --global user.name "Your Name"```
   > To set the username for all commits.

2. ```git config --global user.email "Email"```
   > To set the email associated with commits.

3. ```git config --global color.ui auto```
   > To set the colored output in the terminal.

4. ```git init```
   > To initialize/start the existing project directory.

5. ```git clone [repo url]```
   > To download the existing GitHub repo codebase.


## Staging and snapshot commands
1. ```git status```
   > This command shows the modified files, staged files and untracked files.

2. ```git add [file]```
   > ```git add .``` to add all the files in the github repo
   > ```git add [file name]``` to add a particular file in the github repo

3. ```git reset [file]```
   > Unstage the file but keep the changes; useful in the case of adding wrong files

 4. ```git diff```
    > To show the changes that not yet staged; useful before adding the files

5. ```git diff --staged```
   > To show what is staged and ready to commit.

6. ```git commit -m "commit message"```
   > To create a permanent history point, by releasing the message while pushing the changes.


## Branching & merging
1. ```git branch```
   > To list the branches. The current branch will show with *.
   eg: main *
       dev
       UAT

2. ```git checkout <branch-name>```
   > To switch to another branch, eg. from main to dev

4. ```git branch <branch-name>```
   > To create a branch; this command will create a branch but continue working on the current branch only.

   ```git checkout -b <branch-name>```
   > To create a branch and switch to it immediately.

   ```git switch -c <branch-name>```
   > Alternate command for ```checkout```.

5. ```git merge [branch]```
   > To merge the branch into current branch.

6. ```git log```
   > To show the commit history.


## Remote operations
1. ```git remote add origin [url]```
   > To connect the local project directory to the GitHub repo.

2. ```git fetch origin```
   > To just download the changes from remote but doesn't changes.

3. ```git merge origin/main```
   > To merge the remote changes manually.

4. ```git push origin [branch-name]```
   > Upload local commits to GitHub.

5. ```git pull```
   > To fetch and merge the changes


## Tracking path changes
1. ```git rm file.txt```
   > To delete the files and remove the changes.

2. ```git mv [old name] [new name]```
   > To rename the file

3. ```git log --stat -M ```
   > To show the rename detection in logs.


## Temporary commits
1. ```git stash```
   > To save the uncommited work temporarily.

2. ```git stash list```
   > To see the saved stashes.

3. ```git stash pop```
   > To restore the latest stash .

4. ```git stash drop```
   > To delete the latest stash entry


## Rewrite histroy
1. ```git rebase main```
   > To reapply the commits on top of main. It is used to maintain the clean history.

2. ```git reset --hard abc123```
   > To move the branch to a specific commit.


## Inspect and compare
