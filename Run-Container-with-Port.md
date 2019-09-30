```
docker run --rm -it -p <port>:<container_port> <docker-registry>/<container_name>

// Example:
docker run --rm -it -p 8080:80 my-registry:55000/gen:ci-6
```