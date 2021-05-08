### Get aks credential 
```shell
az aks get-credentials --resource-group "<resource-group-name>" --name "<cluster-name>"
```

### Log docker-compose
```shell
docker-compose up --build 2>&1 | tee debug.log
```

### Watch log of pod with kubectl
```shell
kubectl logs "<pod-name>"
```

### Open shell of pod
```shell
kubectl exec --stdin --tty "<pods>" -- sh
```

### Meta-repository
```
https://github.com/mateodelnorte/meta
```