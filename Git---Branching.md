#### Create a new branch:

    git branch experimental
Creating branches just creates a new tag pointing to the currently checked out commit.

#### List branches (the asterisk marks the branch you are currently on):

    git branch

#### Switch to the experimental branch:

    git checkout experimental

#### Create branch and check it out with a single command:
    git checkout -b branchname

#### Make changes, and edit.  Then switch back to master and merge:

    git checkout master
    git merge experimental

If there's conflicts, markers will be left in the files.  type `git diff` to see.

`git merge` will create a new commit with two parents. The resulting commit snapshot will have the all of the work that has been done in both branches.
If there was no divergence between the two commits, git will do a "fast-forward" method merge.

#### To delete the experimental branch:

    git branch -d experimental

will only delete it if the changes are in the current branch.

#### To delete a branch just to throw it away without merging it, use:

    git branch -D crazy-idea-branch

`-D` delete a branch irrespective of its merged status.

#### Rebase and Squash commits
    See [[Git - Push]]
    See:
    [[Git - Push]]
[[Git---Push]]
[[Git---Push|xxx]]
[[xxx|Git---Push]]



    http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html

## Example Workflows:
#### Branch to fix a bug then merge:
    git branch bug111
    git checkout bug111
    git commit
    git checkout master
    git merge bug111

#### Branch to fix a bug then rebase:
    git branch bug111
    git checkout bug111
    git commit
    git rebase master

To move master to the end (i.e. bug111), use one of the following:

    git checkout master
    git reset bug111
or

    git branch -f master bug111

#### Branch to fix a bug then rebase:
Hand-pick each line of the files to be merged, bypass Git from getting involved in the merge process:

    git checkout master
    git difftool local-branch HEAD


***
##### References
* [[Git Use Cases]]