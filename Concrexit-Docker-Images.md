## Concrexit Docker Images
Concrexit uses two Docker images: [`concrexit`](https://hub.docker.com/r/thalia/concrexit) ([`Dockerfile`](https://gitlab.science.ru.nl/thalia/concrexit/blob/master/Dockerfile)) and [`concrexit-dependencies`](https://hub.docker.com/r/thalia/concrexit-dependencies) ([`Dockerfile.dependencies`](https://gitlab.science.ru.nl/thalia/concrexit/blob/master/Dockerfile.dependencies)).


The `concrexit-dependencies` Docker image contains only the dependencies (including the development dependencies) for Concrexit. It is build every night using a scheduled CI job. This makes sure, we are always using the latest version of all dependencies.

`concrexit` is the Docker image that is used to run the Concrexit website and it is based on `concrexit-dependencies`. A new `concrexit` Docker image is build for every push to a branch (with the SHA hash of the last commit as the image tag). Installing the dependencies in everyone of those images, would take a long time. To significantly speed up the builds, we split the dependencies from the main image.

When the CI builds a new release image, it builds a new `concrexit-dependencies` image without the development dependencies.

