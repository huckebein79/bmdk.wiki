### Get aks credential 
```shell
az aks get-credentials --resource-group "<resource-group-name>" --name "<cluster-name>"
```

### Log docker-compose
```shell
docker-compose up --build 2>&1 | tee debug.log
```