## Committing personal modifications to a class Dockerfile
`bmsnook@schiphol:~% git config --global user.email "1421890+bmsnook@users.noreply.github.com"`  
`bmsnook@schiphol:~% git config --global user.email`  
`1421890+bmsnook@users.noreply.github.com`  
`bmsnook@schiphol:~% `  
`bmsnook@schiphol:~/docker% git init`  
`Initialized empty Git repository in /home/bmsnook/.git/`  
`bmsnook@schiphol:~/docker/alpine-ssh% git add .`  
`bmsnook@schiphol:~/docker/alpine-ssh% git commit -m'second initial commit' .`  
`[master (root-commit) 05983f0] second initial commit`  
 `4 files changed, 127 insertions(+)`  
 `create mode 100644 alpine-ssh/.bashrc`  
 `create mode 100644 alpine-ssh/.zshrc`  
 `create mode 100644 alpine-ssh/Dockerfile`  
 `create mode 100644 alpine-ssh/authorized_keys`  
`bmsnook@schiphol:~/docker/alpine-ssh% git remote add origin git@github.com:bmsnook/docker.git`  
`bmsnook@schiphol:~/docker/alpine-ssh% git push -u origin master`  
`bmsnook@schiphol:~%`  

## Including backticks in code blocks
Use double backticks to delimit the beginning and end of code blocks, with a space between coded backticks:  
``` ``RETURN_DIR = `pwd` `` ```  

## Branching Code
```
bmsnook@schiphol:~/git/gtri% git branch output-file
bmsnook@schiphol:~/git/gtri% git checkout output-file
Switched to branch 'output-file'
bmsnook@schiphol:~/git/gtri%
bmsnook@schiphol:~/git/gtri% cat tika-extract.sh.with-output-options > tika-extract.sh
bmsnook@schiphol:~/git/gtri% git add tika-extract.sh
bmsnook@schiphol:~/git/gtri% git commit -m "checking in output-file options WIP"
[output-file 2279338] checking in output-file options WIP
 1 file changed, 36 insertions(+), 8 deletions(-)
bmsnook@schiphol:~/git/gtri% git branch
  master
* output-file
bmsnook@schiphol:~/git/gtri% git push -u origin output-file
Counting objects: 5, done.
Delta compression using up to 2 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 728 bytes | 0 bytes/s, done.
Total 3 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To git@github.com:bmsnook/tika-server.git
 * [new branch]      output-file -> output-file
Branch output-file set up to track remote branch output-file from origin.
bmsnook@schiphol:~/git/gtri%
```

A zsh function to diff the last two versions of a file:

```
gdiff () {
	git log $1 | ${AWK} -v FN="$1" '/commit/{cmd=sprintf("%s %s",$2,cmd);\
		count++;if(count>=2){exit}}
		END{cmd=sprintf("git diff %s %s",cmd,FN);
		print cmd; system(cmd);close(cmd)}'
}
```

# References:

## Comparisons / Diffs

https://www.cloudbees.com/blog/git-diff-a-complete-comparison-tutorial-for-git

