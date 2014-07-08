        git add . 
        git add <files>

        git commit

This is the same procedure as for modifying existing files in a repository.

##### Undo
After doing an `add` (but not commit), if you change your mind, you can issue:

    git reset HEAD <file>
to undo the `add`.

To undo changes to a checked out file, prior to commit:

    git reset --hard

Or one file at a time:

    git checkout myfile.txt

***
##### References
* [[Git Use Cases]]