# Git rebase,squash and merge strats

This is a Readme file

### 1. Using branches

First, checkout to a new *local* branch
```
git checkout -b "feature_branch"

```

Make a first commit in that branch
```
git add .
git commit -m "Adding section 1 -using branches"
```
Optionally you can push.
If you do omit something, you can amend your commit.
<br>
To do so:
```
git add .
git commit --amend --noedit
```