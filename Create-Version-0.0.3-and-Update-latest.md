### Build the new version:
```
docker build -t hello-world:0.0.3 .
```

### Tag the new version as latest:
```
docker tag hello-world:0.0.3 zhamri/hello-world:latest
```

### Push the new version and latest tag to Docker Hub:
```
docker push zhamri/hello-world:0.0.3
docker push zhamri/hello-world:latest
```