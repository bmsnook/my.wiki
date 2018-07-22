## Managing Controllers
### Remove and recreate a controller if it was accidentally created before a Service (Google Tutorial)
`kubectl delete -f redis-master-controller.yaml  `
`kubectl create -f redis-master-controller.yaml  `

