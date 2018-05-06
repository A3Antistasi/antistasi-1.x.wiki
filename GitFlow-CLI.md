# Git CommandLine-Interface
This document will try to explain basic git command line that every contributor should use.

## Checkout (mooving)
Create branch (create branch from where you are, so be sure to be on a fresh develop to be update to date)
`git checkout -b branchname`

Change branch
`git checkout branchname`

You can also checkout a specific folder or file from a specific branch.
To restore from last commit (aka you worked but don't commited and want to reset the file)
`git checkout -- Folder/file`
or
restore from last commit every file
`git checkout .`
or
restore folder/ini.sqf from master version (it copy/paste/replace basically)
`git checkout master -- Folder/init.sqf`

## Add (stage changes)
Stage the current modification of files. (select files for next commit)
Add everything
`git add .`
or 
Add one folder or file
`git add fodler/init.sqf`

## Status
`git status`

## Commit
`git commit -m "your commit message"

## Rebase (rewriting history)
To rebase from develop branch
`git fetch --all`
`git rebase origin/develop`

Fix conflicts if needed, once rebase is done you HAVE to re-do your testings as your modification are now based on a newer version of develop.
Also as you have rewritten history you will have to force push your branche, so make sure that it works or you might loose some work !
I recommend you to often rebase in order to stay update and avoid conflicts as much as possible.