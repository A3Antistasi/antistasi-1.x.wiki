# Git CommandLine-Interface
_This document will try to explain basic git command line that every contributor should use._

## Log (understand where you are in git tree)
Press q to quit the log viewer.
Basic logging of previous commits :
`git log`

Enhanced tree viewer :

For current branch =
`git log --graph --pretty=tformat:'%Cred%h%Creset -%C(cyan)%d %Creset%s %Cgreen(%an %cr)%Creset' --abbrev-commit --date=relative`

For all branches =
`git log --graph --pretty=tformat:'%Cred%h%Creset -%C(cyan)%d %Creset%s %Cgreen(%an %cr)%Creset' --abbrev-commit --date=relative --all`

### Checkout (mooving)
Create branch (create branch from where you are, so be sure to be on a fresh develop to be update to date)

`git checkout -b branchname`

Change branch

`git checkout branchname`


You can also checkout a specific folder or file from a specific branch.
To restore from last commit (aka you worked but don't commited and want to reset the file)
`git checkout -- Folder/file`


restore from last commit every file

`git checkout .`

restore folder/ini.sqf from master version (it copy/paste/replace basically)

`git checkout master -- Folder/init.sqf`

### Add (stage changes)
Stage the current modification of files. (select files for next commit)
Add everything

`git add .`

Add one folder or file

`git add fodler/init.sqf`

### Status
`git status`

### Commit
`git commit -m "your commit message"`

### Rebase (rewriting history)
`git pull --rebase`

This avoid these unwanted `merge branchname into branchname` so when you are working on the same branch as another dev most of the time you will use this `--rebase` option on pull

To rebase from develop branch (basically getting your branch up to date)

`git fetch --all`
`git rebase origin/develop`

Fix conflicts if needed, once rebase is done you HAVE to re-do your testings as your modification are now based on a newer version of develop.
Also as you have rewritten history you will have to force push your branche, so make sure that it works or you might loose some work !
I recommend you to often rebase in order to stay update and avoid conflicts as much as possible.

Rebase can also be used interactivly in order to squash your commits together

`git rebase HEAD~10 -i`

This will popup ... to be continued