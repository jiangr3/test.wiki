### Clone to local

`# git clone https://github.emcrubicon.com/ASD-ECS/ecstest.git`

### Create branch with a name related to your testcase

`# git branch <your-branch>`

### Switch to your case branch

`# git checkout <your-branch>`

### Write code

`# vim xxx.py`

### Commit to local

`# git commit xxx.py`

### Push the branch to remote

`# git push –u origin <your-branch>`

### Create Pull Request

On webpage, switch to your branch, click on “Compare & Pull Request”

### Review (by others)

### Change code again
```
# vim xxx.py
```

### Rebase (optional)

```
git stash
git checkout master
git pull origin master
git checkout <your-branch>
git rebase -i master
```

If there is any conflict:
```
vi xxx.py
git add xxx.py
git rebase --continue
```

Lastly:
```
git stash apply
```

### Commit and Push
```
# git commit xxx.py
# git push
```

### Merge PR (by other)

### Delete remote and local branch
