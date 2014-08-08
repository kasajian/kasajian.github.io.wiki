## Reset and sync local repository with remote branch
    git fetch origin
    git reset --hard origin/master
    git clean -f -d

## Removing stuff
    git rm <files>
    commit

If the file as modified, use `-f` is used to force removal.

If you accidentally added a file to git, and wish to remove it only from git, but not the disk, use:

    git rm --cached (filename)

Using wild-cards with rm requires backslash.  eg.:

    git rm log/\*.log
    git rm \*~

## Reversing stuff

### Moving current local branch back one commit
    git reset HEAD~

git reset will move HEAD and the current branch back to wherever you specify, abandoning any commits that may be left behind. This is useful to undo a commit that you no longer need.
This command is normally used with one of three flags: "--soft", "--mixed", and "--hard".  The soft and mixed flags deal with what to do with the work that was inside the commit after you reset, and you can read about it [here](http://git-scm.com/2011/07/11/reset.html)

Never use git reset to abandon commits that have already been pushed and merged into the origin

The destination may be a relative reference, a commit Id, a tag or a branch name.
Unlike 'checkout', 'reset' will move both HEAD and the current branch to the destination
## Reverting stuff

### Moving remote branch back one commit
    git revert <commit-id>

To undo commits that have already been pushed and shared with the team, we cannot use the git reset command. Instead, we have to use git revert.
git revert will create a new commit that will undo all of the work that was done in the commit you want to revert.


***
##### References
* [[Git Use Cases]]