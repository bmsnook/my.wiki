## Dashboard / Portal
https://portal.azure.com/?feature.quickstart=false  

## Setting up a Docker testbed on Ubuntu in Azure
`sudo apt-get remove docker`  
`sudo apt-get install docker.io`  
`sudo usermod -aG docker devops`  
`newgrp docker`  

`docker configure`  
`docker pull bmsnook/alpine-ssh`  
`docker run -d --name alpine-ssh -p 2522:22 bmsnook/alpine-ssh`  
`ssh -p 2522 -l student localhost`  

