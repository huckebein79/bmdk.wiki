### How to write docker-compose logging
```shell
docker-compose up --build 2>&1 | tee debug.log
```