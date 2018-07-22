## Managing Controllers
### Set up tutorial files  
`TUTORIALDIR=src/devops-206718/gke_guestbook-2018-07-21-22-06`  
`git clone https://github.com/GoogleCloudPlatform/kubernetes-engine-samples.git $TUTORIALDIR`  
`cd $TUTORIALDIR/guestbook`  

### Remove and recreate a controller if it was accidentally created before a Service (Google Tutorial)
`kubectl get services`  
`kubectl create -f redis-master-service.yaml`  
`kubectl delete -f redis-master-controller.yaml`  
`kubectl create -f redis-master-controller.yaml`  

**Viewing Info**  
`kubectl get pods`  
`kubectl get rc`  
`kubectl get services`  

**Monitoring for External IP to be set up**  
`brian_snook@cloudshell:~/src/devops-206718/gke_guestbook-2018-07-21-22-06/guestbook (devops-206718)$ kubectl get services --watch`  
`NAME           TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE`  
`frontend       LoadBalancer   10.11.240.188   <pending>     80:32751/TCP   30s`  
`kubernetes     ClusterIP      10.11.240.1     <none>        443/TCP        44m`  
`redis-master   ClusterIP      10.11.251.172   <none>        6379/TCP       18m`  
`redis-slave    ClusterIP      10.11.247.68    <none>        6379/TCP       9m`  
`frontend   LoadBalancer   10.11.240.188   35.227.45.76   80:32751/TCP   46s`  
`brian_snook@cloudshell:~/src/devops-206718/gke_guestbook-2018-07-21-22-06/guestbook (devops-206718)$`  
