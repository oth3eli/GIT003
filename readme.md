## git init - To initaialize a repository or to start tracking all files in a folder
## basic git commands

## 2, git status - Gives you the status of your repository 

## git add - will tell git what files to track
## git add .
## git rm - this will remove a file from being tracked and also delete the file 
## git rm  --cached[file_name] - this will remove a file from being tracked the file will still be on your system 

## git commit -m - 'first commit' - this creates a commit and a snapshot of a particular version of your code
<!-- Once you have staged your files, you can commit into Git.Imagine a commit command as a snapshot at a certain point and time where you can return back to access your repository at that stage. You can assign a commit message to every commit which you can pass with the -m prefix  -->

## A - Added/Tracked: A file which has been previously staged or committed
## U - Untracked: A file which has not been staged or commited.
## Ignored - A file which Git has been explicitly told to ignore 
## -M - Modified

<!-- github workflow-->
## fork - makes a copy of someone else's remote repository and makes sure it is under your username so that you can push code to it. This ensures that our experimenting with the repository doesn't affect the original version

## clone - downloads the repository into your own system

## pull request - Now let's say you are collaborating with an organization on GitHub (where you forked the repository from) and you would like to merge your changes with the original repo that you forked (remember you can't just push to it because you do not have permission to do so). You can issue a pull request and the person who can grant permission can either merge or reject it.
