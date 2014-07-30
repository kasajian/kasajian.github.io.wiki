#### Checkout a commit using a hash
    git checkout <hash>


#### Checkout parent of a commit
    git checkout <hash>^
or

    git checkout <hash>~1


#### Checkout grand-parent of a commit
    git checkout <hash>^^
or

    git checkout <hash>~2

#### Checkout grand-parent of a master
    git checkout master^^
or

    git checkout master~2

#### Move master branch to hash or branch
    git checkout master
    git reset <hash>
or

    git checkout master
    git reset bugFix
or

    git branch -f master <hash>
or

    git branch -f master bugFix



***
##### References
* [[Git Use Cases]]