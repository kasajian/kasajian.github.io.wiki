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


## Reverting stuff

### Moving remote branch back one commit
    git revert HEAD


***
##### References
* [[Git Use Cases]]