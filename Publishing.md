### Publish the package to pypi

To publish the package to pypi:

```
make publish
```

The maintainer's account credentials are required.

### Publish the container image to Docker Hub

Build the new image version of the project:

```
docker build --no-cache -t mylkoh/rabbitmq-alert:1.9.0 -t mylkoh/rabbitmq-alert:latest .
```

Login to Docker Hub:

```
docker login --username mylkoh
```

The maintainer's account credentials are required.

Publish the image:

```
docker push mylkoh/rabbitmq-alert
```
