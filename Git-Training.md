## Recorded Session on YouTube
1. [Part 1](https://www.youtube.com/watch?v=fBo7YdUt_aU)
2. [Part 2](https://www.youtube.com/watch?v=DWRqynDg3GU)

## Slides
Slide Deck on [slideshare.net](http://www.slideshare.net/PraneshVittal/git-in-a-nutshell-45843120)

## Interesting Reads
Very [Interesting Read](http://cleanercode.com/introduction-to-git-talk/introduction-to-git.pdf) about Git and its basics.
About the [differences](https://git.wiki.kernel.org/index.php/GitSvnCrashCourse) between SVN & Git and the need to unlearn few of the stuffs from the SVN world.

## Workflow
[Git Workflow](http://nvie.com/files/Git-branching-model.pdf)

## Some Practice sessions

* Please create an account on GitHub.com before we could start the session (UserId is synonymous to org-name)
* Create a repository from the Github UI with name as ‘git-training’.
* Generate ssh keys using “ssh-keygen -t rsa” from a Macbook / Linux and add the contents of “~/.ssh/id_rsa.pub” to https://github.com/<org_name>/<repository_name>/settings/keys. Upon doing this, it will be possible to commit files from the Command Line. (Very Important step without which one will encounter “Insufficient Permissions”). 

Steps to checking in README.md file to the repository.
```
echo "# git-training" >> README.md
git init #(First Step in initializing a git repository)
git add README.md 
git commit -m "first commit"
git remote add origin git@github.com:praneshvittal/git-training.git 
git push -u origin master # (At this point, if error message is “Please make sure you have the correct access 
rights”, please make sure that your public keys are added to the github as mentioned above. The keys would take some time to work, give it about 2 minutes and retry the push operation).
```

Modify the file and checking in to master branch.
```
<Do some changes to README.md file>
git add README.md
git commit -m "second commit for README.me file."
git push -u origin master
```

Commit following files to demonstrate **git log**.
````
touch file1.txt
touch file2.txt
touch file3.txt
git add . (To add all the files that are not added to the git repository).
git commit -m "All the files 1,2,3"
git push -u origin master
```

In order to demonstrate the git log
```
vim file1.txt # Make some changes to this file.
git commit file1.txt -m "During the second commit for file1.txt."
git push -u origin master
```

Exploring some of the options available in **git log**
```
git help log
git log --pretty=oneline
git log --pretty=oneline -n 3
git log --pretty=oneline -n 3 --format=oneline, short, medium, full, fuller, email, raw
git log --pretty=oneline -n 3 --format=”The author of %h was %an, %ar%nThe title was >>%s<<%n"q
git log --pretty=oneline -n 3 --name-only
git log --pretty=oneline -n 3 --name-status # (Useful in knowing which of the files got modified and the corresponding commit messages).
```

Demonstrate **git diff**
git diff <old_tag> <new_tag>
git diff --cached # (Useful in knowing which of the files are committed to the staging area).

To validate the rollback from the stage area
```
vim file2.txt # Make some changes
git add file2.txt
git diff --cached 
git log file2.txt
git checkout <Sha1Value> file2.txt (To unstage the file)
```

To demonstrate how add and commit work together
```
vim file2.txt # Make some changes
git commit -a 
git push origin master
```

To validate the rollback from the remote repository
```
vim file3.txt # Make some changes 
git commit -a
git push origin master
git log file3.txt
git checkout <Sha1Value> file3.txt # (To checkout older version of the file for rollback operation).
git commit -a
git push origin master
```

To demonstrate the creation & navigating between the branches:
```
git branch
git checkout -b hotfix
git branch
git checkout master
git branch
git checkout hotfix
git branch
```

Demonstrate modifying a file in a non-master branch and commit the same to the repository.
```
git checkout hotfix
touch file4.txt (Make some entries in this file).
git add file4.txt
git commit file4.txt -m "File4.txt checked into hotfix branch."
git push origin hotfix
```

Merging the hotfix with master branch
```
git checkout master 
ls  # (file4.txt file not present in master branch)
git merge hotfix
git status
```

Demonstrate how the changes can be merged across different branches. 
```
vim file4.txt # Make some changes to this file.
git status
git commit -a
git push origin master
```

Demonstration of how code gets merged by all the collaborators.
```
git status
git checkout hotfix
git merge master
git commit -a
git push origin hotfix
```

## Following will be covered during the session 2.

Demonstration of tri-merge
Modify a file and checkin to hotfix branch
```
git branch
git checkout hotfix
vim file4.txt # Modify this file on hotfix branch
git status
git commit -a
git push origin hotfix
```
Modify a file and checkin to master branch
```
git branch
git checkout master
git status
vim file4.txt # Modify on master branch
git commit -a
git push origin master
```
At this point both hotfix & master branch will have a single with different contents. Now lets merge the file that’s on hotfix to the master branch.
```
git branch
git checkout master
git merge hotfix
<Merge Conflict Notification message when tried to merge>
vim file4.txt # Open the file4.txt and resolve the conflict manually
git commit -a
git push origin master
```

Use of Tags
```
git checkout master
git tag v0.0.1
git tag
git push origin v0.0.1 # This is how the tags are pushed and its mandatory to push the tags too.
touch file5.txt
git commit -a
git push origin master
git tag v0.0.2
git push origin v0.0.2
```

List of tags created
```
git tag -l
git tag -l ‘v0.0.1’
```

Push multiple tags at the same time.
```git push origin --tags ```

To Demonstrate checking out code from a particular tag.
```
git checkout -b version1 v0.0.1
git checkout version1
git branch
ls (Notice the difference between the master branch and the v0.0.1)
```

To Demonstrate checking out a particular branch from the repository. (Create a new branch by name ‘from-the-ui’ from the GitHub’s Web UI.)
```
git branch
git pull # (Special emphasis here about what is pull operation).
git fetch
git branch # (The new branch will not be pulled)
git checkout --track origin/from-the-ui # (At this point, it pulls the new branch and sets to the new branch).
```

List of branches on remote repository and also details about commits performed on all the branches.
```
git branch -r (All the branches found on the remote repository)
git branch -v (Recent commits performed on all the branches)
```

To get details about the current repository. **Used very frequently**
```git remote show origin```

To demonstrate the stash functionality
```
git checkout master
vim  file7.txt # Create a new file
git add file7.txt
git status
git stash
git checkout hotfix
ls
git checkout master
ls
git stash list
git stash apply stash@{0}
git commit -a
git push origin master
```

To demonstrate the rebase functionality
```
git branch
git checkout version1
vim file8.txt # create a new file8.txt
git add .
git commit -a
git push origin version1
git checkout master
git rebase version1 # (Notice how it goes the HEAD moves backwards and the changes are applied in a serial manner).
```