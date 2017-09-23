# Solving an issue

## Cloning the repo

`git clone https://github.com/csawtelle/ai-drone.git`

This will create a directory "ai-drone"
`cd ai-drone` will enter the directory

## Creating a branch 
`git checkout -b branchName` will create (the -b) and checkout the new branch "branchName"


## Making a commit 
New files must be added using `git add fileName`
modified files must be comit using `git commit fileName`

It is recommended to not use a wildcard * when using `git add` or `git commit`

A prompt will open where you can add your commit message
it is helpful to reference the issue in the commit message using #issueNumber

## Pushing to the origin (github.com)
push to the origin using `git push origin branchName`
the remote branch name should match the local branchName created using `git checkout -b branchName`

## Opening a pull request
On the github.com UI the branch will have an option to open a pull request for review

## Approval and merges
Someone will need to review and approve the code before it can be merged
