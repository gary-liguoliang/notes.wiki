## Revert

### clean untracked file/folder
```
git clean -f
```

### Revert commits -- will create anther commit
```
git revert <commit 1> <commit 2>
```

### Revert unpushed commits
```
git reset --soft HEAD~1
git reset --soft origin 
git reset --hard origin  # will remove your changes
```

### Remove file from stage
```
git reset HEAD test/file
```

## Branch
```
git branch -r # list remote branches
git fetch  # update remote-tracking branches, safe to run anytime

git push origin --delete bugfix/login-issue # delete remote branch
git branch -D bugfix/login-issue # delete local branch
```



### [Ignore certificate](http://stackoverflow.com/questions/11621768/how-can-i-make-git-accept-a-self-signed-certificate)
```
λ git clone https://user1@bitbucket.service/scm/demo.git
Cloning into 'demo'...
fatal: unable to access 'https://user1@bitbucket.service/scm/demo.git/': SSL certificate problem: self signed certificate in certificate chain
```
Ignore certificate for one time:
```
λ git -c http.sslVerify=false clone https://user1@bitbucket.service/scm/demo.git
```
disable check:
```
git config http.sslVerify false
```