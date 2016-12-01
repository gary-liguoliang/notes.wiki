## Revert

### clean untracked file/folder
```
git clean -f
```

### Revert commits
```
git revert <commit 1> <commit 2>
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