Step 1:
docker network create webnet
Create custom docker network named webnet.

A docker network is basically an isolated network of containers which can
communicate amongst themselves.

Step 2:

We then proceed to create the nginx container to render the index.html site

This is done by first creating the index.html file, Dockerfile and then building the image using the docker build command

Then we create and run the container

Step 3:

We then use a pre-built image to create a simple api container