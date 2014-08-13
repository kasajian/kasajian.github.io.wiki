#### Locate the Commit in question:

    git reflog

or

    git fsck --lost-found

To immediately apply it back onto your current branch, do:

    git merge <commit id>


***
##### References
* [[Git Use Cases]]