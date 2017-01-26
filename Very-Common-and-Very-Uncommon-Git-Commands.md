# Very Common Commands

# Very Uncommon Commands
###### Init a repository where the git files are stored somewhere other than the .git folder
    git init --separate-git-dir ./git

###### Push all local branches, including ones that aren't tracked
    git push --all origin -u

# Other 
######`git pull` is the same as:
    git fetch
    git merge origin/master

##### To rebase instead of merge during a pull:
     git pull --rebase


git add -A

git commit -m 


### Push an existing repository from the command line

    git remote add origin <url-to-remote>
    git push -u origin master


Reference `<url-to-remote>` can look something like this:

    https://github.com/<username>/<repository name>.git


If you want squash all of your local commits into a single commit before a push, do this before doing a fetch or pull.

    git rebase -i origin/master


http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html


Git The stages of a file

>Untracked
>>'add' --> Unmodified
>>>'edit' --> Modified
>>>>'stage' --> Staged
>>>>>'commit' --> Unmodified
>>>>>>'remove' --> Untracked

Viewing the status of a repository using:
        git status -uall

git diff --cached


git fetch origin
git reset --hard origin/master
git clean -f -d


git commit
git add forgotten_file
git commit --amend


git reset --soft HEAD^
git add forgot.txt these.txt files.txt
git commit


  git reset HEAD^


Git Lost and Found

#### Locate the Commit in question:

    git reflog

or

    git fsck --lost-found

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
