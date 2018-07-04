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