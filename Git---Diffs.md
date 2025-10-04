#### To see what's changed by not yet staged:
    git diff
compares working directory with staging area.

#### To see what's changed between staged and last commit:
    git diff --cached

#### Using a tool and view all files
    git difftool -d

#### Using a tool and view all files using tool bc
    git difftool -d -t bc

#### View changes in private branch that are not in master
    git difftool -d -t bc master...MyFeature

***
##### References
* [[Git Use Cases]]