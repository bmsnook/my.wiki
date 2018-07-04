## Setting up a Docker testbed on Ubuntu in Azure
`sudo apt-get remove docker`  
`sudo apt-get install docker.io`  
`sudo usermod -aG docker devops`  
`newgrp docker`  

`docker configure`  
`docker pull bmsnook/alpine-ssh`  
`docker run -d --name alpine-ssh -p 2522:22 bmsnook/alpine-ssh`  
`ssh -p 2522 -l student localhost`  

## Adding tools to resolve hosts on CLI
`apt-cache search nslookup`  
`sudo apt-get install dnsutils`  

`dpkg -L dnsutils | grep bin/`  
`/usr/bin/dig`  
`/usr/bin/nslookup`  
`/usr/bin/nsupdate`  
` dpkg -S ```which host``` `  
`bind9-host: /usr/bin/host`  

