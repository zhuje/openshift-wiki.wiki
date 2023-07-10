### Add Upstream 
1. View what remote repositories you're currently linked to <br/>
`$ git remote -v` 
```
#returns 
origin <fork-repo-url> (fetch)
origin <fork-repo-url> (push)
```

2. Add a the upstream repository <br/>
`$ git remote add upstream <original-repo-url>`
```
#returns 
origin <fork-repo-url> (fetch)
origin <fork-repo-url> (push)
upstream <original-repo-url> (fetch)
upstream <original-repo-url> (push)
```

3. Fetch latest commits from upstream repo <br/>
`$ git fetch upstream` 

_Source:_ <br/>
[https://adiati.com/git-how-to-fetch-a-branch-from-the-upstream-to-the-local-repo-in-5-steps](https://adiati.com/git-how-to-fetch-a-branch-from-the-upstream-to-the-local-repo-in-5-steps)


### Sync Fork from Upstream 
`git fetch upstream`
`git checkout main`
`git merge upstream/main`
`git log` >> check latest commits in branch 


_Source_: <br/>
[https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork#syncing-a-fork-branch-from-the-command-line](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork#syncing-a-fork-branch-from-the-command-line)