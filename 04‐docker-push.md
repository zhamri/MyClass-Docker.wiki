## Usage
docker push [OPTIONS] NAME[:TAG]

## Example:
```
docker build -t zhamri/hello-world:1.0 .
docker login
docker push zhamri/hello-world:1.0
```

## References:
1. https://docs.docker.com/engine/reference/commandline/push/