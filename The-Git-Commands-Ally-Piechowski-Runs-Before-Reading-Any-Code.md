This is from: 
- https://piechowski.io/post/git-commands-before-reading-code/
- [archive.today link](https://archive.ph/dHUts)

Five git commands that tell them where a codebase hurts before one opens a single file. Churn hotspots, bus factor, bug clusters, and crisis patterns.

```bash
git log --format=format: --name-only --since="1 year ago" | sort | uniq -c | sort -nr | head -20
git shortlog -sn --no-merges
git log -i -E --grep="fix|bug|broken" --name-only --format='' | sort | uniq -c | sort -nr | head -20
git log --format='%ad' --date=format:'%Y-%m' | sort | uniq -c
git log --oneline --since="1 year ago" | grep -iE 'revert|hotfix|emergency|rollback'
```

See excellent article for full context.