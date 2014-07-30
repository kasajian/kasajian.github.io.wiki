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

#### Move master branch to hash
    git branch -f master <hash>

***
##### References
* [[Git Use Cases]]