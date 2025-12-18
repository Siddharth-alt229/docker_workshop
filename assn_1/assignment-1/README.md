Step-1:
Create the files index.html and Dockerfile

Dockerfile consists of the following:

FROM python:3.11-slim: Creates base image
i.e. requesting an image with python 3.11 installed ans set up

WORKDIR /app: Creates the /app directory so as to prevent python serving the entire filesystem from
the root directory

COPY index.html: Copies index.html to /app folder

EXPOSE 7070: Starts serving the files on port 7070

CMD ["python", "-m", "http.server", "7070"]: Creates a python web server and makes it listen on
port 7070.

Step 2:
Building the image
docker build -t simple-site .

Asks docker to build an image named simple-site using the current directory

Step 3:
Running the container
docker run -d --name site1 -p 9090:7070 simple-site

Runs the image simple-site in the container named site1. This container listens on port 9090
and exposes the service running on port 7070, which is the python web server, which in turn serves
the index.html file.