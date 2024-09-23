## Save the Docker Image to a File:
Use the `docker save` command to export the Docker image to a .tar file. This file can then be transferred or copied to another system.
```
docker save -o <path-to-output-file> <image-name>:<tag>

example:
docker save -o ~/myimage.tar myimage:latest
```

## Load the Docker Image on the Target System:
On the target system (or the same system, if you're just making a backup), use the docker load command to import the Docker image from the .tar file.
```
docker load -i <path-to-image-file>

example:
docker load -i ~/myimage.tar
```