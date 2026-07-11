## Setup & Config:

- git --version: show installed git version
- git config --global user.name "geet sutar": configure username
- git config --global user.email "geetsutar18@gmail.com": configure email

## Basic Workflow:
- git init: initialise the git repo
- git add git-commands.md: add the file in stage
- git commit -m "add a git commands for referance": saved the stage file

## Viewing Changes:
- git status: show repo status
- git log: display commit history
- git log --oneline: show log in oneline
 
##add more commands in git-commands.md
- git diff: show the changes before staging
- git show: display commit details
- git restore git-commands.md: discards changes

## second update:
- git add git-commands.md
- git commit -m "add diff and restore commands"

## Third update
- git rm file.txt: delete the file
- git mv old.txt new.txt: move the file 
- git add .
- git commit -m "add file management commands"

## Fourth Update:
- git branch: show the branch name
- git checkout dev: switch the branch
- git add .
- git commit -m "add branch commands"

## View the full history in a compact format
- git log --oneline
