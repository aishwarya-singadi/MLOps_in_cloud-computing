DOCKER:
Docker is a containerization platform used for developing,packaging,shipping and running applications.

It allows applications to run in an isolated environment called a container, making development and deployment faster, consistent, and efficient.
Needs for docker:
#Solves "works on my machine" problem
#Same app runs on any ststem
#Faster deployment
#Lightweight compared to virtual machines
#Easy scaling and rollback
#Simplifies CI/CD pipelines

docker commands:docker pull (affu9164/my-actors:v2.0)
 docker images
docker run -p 5173:5173 (3d9896f94045(image id))

Dockerfile:
A text file containing instructions to build a docker image.