Docker ps
docker images
Docker build -t my-app .
docker run -p 8000:8000 8022160687ffd(img ID)
docker run -p 8000:8000 -d
docker network create my-network -> to create a network(purpose:to communicate frontend and backend)

http://localhost:8000/docs-to get Swagger UI


# backend
 cd backend
 docker build -t my-ml-model .
 docker network create my-network
 docker images
 ***** copy the images ID
 docker run -d --network my-network --name model-api -p 8000:8000
 http://localhost:8000/docs
 cd ..


 # frontend
 code ..
 cd frontend

 docker build -t my-frontend-model .
 docker images
 **copy images id
 docker run --network my-network -d -p 8501:8501 <images-ID>
 docker network create my-ml-mode 
 docker network ls

 # Commands to push the images to Docker
 docker login
 docker tag my-ml-model:latest aishh123/docker-image:v1.0
 docker images
 docker push aishh123/docker-image:v1.o


 # cloud computing
 means:using computing resourcess such as servers,storage,databases,networking,and applications over the internet instead of maitaining everything on your own physical computers or servers.

 # types of cloud
  1) public cloud:
     aws
     azure
     google cloud

  2) private cloud
     

     # virtualization
     # containarization

     # cloud service models:
      
         




