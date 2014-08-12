##### List commits made in the repository

     git log

#### Mode condensed:
     git log --pretty=oneline

#### With abbreviated status:
     git log --stat

#### Use -p to show diff introduced in each commit, and -2 to limit output to last 2 entries:
     git log -p -2

#### Custom format:
     git log --pretty=format:"%h - %an, %ar : %s"

#### Last 5 commits:
     git log --oneline HEAD~5..HEAD

### Common commands:

    git log --graph --oneline --decorate --date-order

    git log --graph --oneline --decorate --date-order --no-merges 

***
##### References
* [[Git Use Cases]]