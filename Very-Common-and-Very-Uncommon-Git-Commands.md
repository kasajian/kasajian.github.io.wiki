# Very Common Workflows
##### I'm in a folder tree that I want to use with git.  From the root I initialize:
    git init

##### I want to see what changes I've made.
    git status -uall

##### I want to see a diff of the changes I've made, before staging.
    git difftool -d

##### After making some changes, I want to stage and commit the changes locally.
    git add -A
    git commit -m "Stuff I just did comment"

##### I want to see a diff of the changes I've made, after staging.
    git difftool -d --cached

##### After making some changes, amend the last local-only commit to include the changes:
    git commit --amend

##### Undo the last local-only commit
###### this moves all the files in the commit to the workspace and moves the head to the parent commit.
     git reset --soft HEAD^



##### Connect a local-only repository to a remote repository:
    git remote add origin <url-to-remote>
    git push -u origin master

Reference `<url-to-remote>` can look something like this:
    https://github.com/<username>/<repository name>.git

##### Delete all files not tracked with git.  Result should be like a fresh clone.
    git clean -xfd



# Very Uncommon Workflows
###### Init a repository where the git files are stored somewhere other than the .git folder
    git init --separate-git-dir ./git

###### Push all local branches, including ones that aren't tracked
    git push --all origin -u

##### I'm on a private branch.  master is behind origin.  I want to switch to master and pull latest but for performance reasons, I don't want the working directory to switch to a stale master only to be immediately replaced with what's on origin.
###### While in the other branch:
    git fetch
    git checkout -B master origin/master

###### I'm on master, and I want to squash all of my local commits into a single commit before doing a push, before doing a fetch or pull:
    git rebase -i origin/master

###### Locate the Commit in question:
    git reflog
or

    git fsck --lost-found


# Other 
######`git pull` is the same as:
    git fetch
    git merge origin/master


######Git The stages of a file

>Untracked
>>'add' --> Unmodified
>>>'edit' --> Modified
>>>>'stage' --> Staged
>>>>>'commit' --> Unmodified
>>>>>>'remove' --> Untracked



# unsorted


To immediately apply it back onto your current branch, do:

    git merge <commit id>

Show commits that contain the provided string in the commit content itself.

    git log -p --grep "nasty bug"

Show commits that contain the provided string in the commit content itself.

    git log -p -S 'Date.new'

Through all branches:
    git log -S 'populate_database' --all

Show by author:

    git log --author=<partial_name_of_user>


Specify date-range:

    git log --since=2014-09-03 --until=2014-12-31


http://www.held.org.il/blog/2013/03/navigating-through-the-git-history-like-a-boss/


Custom format:

    git log --pretty=format:"%h - %an, %ar : %s"


    git log --oneline --date-order --graph --d -10


To rename a branch on remote:

    git push origin origin/<old_name>:refs/heads/<new_name> :<old_name>

Publish / Unpublish branch

publish:

    git push -u origin <branch_to_publish>

unpublish:

    git push origin :<branch_to_publish>

or

    git push origin --delete <branch_to_publish>



#### Determine which branch contains a commit
    git branch --contains <commit>
or

    git reflow show --all | grep <commit>




Move master branch to commit Id or branch

    git branch -f master <commit Id>
