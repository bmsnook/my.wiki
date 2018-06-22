# Installation  
## Ubuntu  
### Installing docker on Ubuntu on AWS  

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`  
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`  
`sudo apt-get update`  
Verify that docker will be installed from the docker repo instead of Ubuntu:  
`apt-cache policy docker-ce`  
Install!  
`sudo apt-get install -y docker-ce`  



Work I've done with Docker (Dockerfile, yaml) is on [https://github.com/bmsnook/docker/wiki](https://github.com/bmsnook/docker/wiki).

