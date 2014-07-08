    git add . 
    git add <files>

    git commit

This is the same procedure as for modifying existing files in a repository.

`git commit` will prompt for a comment.  To include the comment on the command-line, use:

    git commit -m "A message about your changes"

##### Undo
###### After doing an `add` (but not commit), if you change your mind, you can issue:

    git reset HEAD <file>
to undo the `add`.

###### To undo changes to a checked out file, prior to commit:

    git reset --hard

Or one file at a time:

    git checkout myfile.txt

###### To fix the last commit message:

    git commit
    git add forgotten_file
    git commit --amend

Another way - forgot something in the last commit:

    git reset --soft HEAD^
    git add forgot.txt these.txt files.txt
    git commit

###### To undo a commit:

      git reset HEAD^

or to amend it:

      git commit --amend


***
##### References
* [[Git Use Cases]]