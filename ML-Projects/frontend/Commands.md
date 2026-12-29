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
      
  
  > deploying  static website on EC2   
   # updated the server
   sudo apt update
   # instaling the nginx(web server)
   sudo apt install nginx
   # start nginx 
   sudo Systemctl start nginx
   sudo Systemctl enable nginx
   # create index.html file
   nano index.html
   cltr+x
   y,enter
   #
   sudo  MV index.html/var/www/html 

   # FLOW
github->EC2->IAM->ECR->ECS
  
  EC2->click on-LAUNCH instance->name of the machine->select OS->Ubantu->instance(free tier eligible)->t3        ->click on the server and connect->coonect(in black color)->
  sudo apt update
  git clone url

  # steps to install docker on EC2
   sudo apt install docker.io
   sudo usermode -aG docker $USER

 # Create ECR repo
    view push commands
    In order to push the image to ECR we need aws clI
    in google type::install aws cli
    curl "https://awscli.amazonaws.com/aws
    ->sudo apt install unzip

    remaining two commands
    go to IAM
    create user in iam
    give the policiyes
    create access key


    -> aws configure
    awsaccesskey
    awssceatekey

    # task defination
    how to run the container
    http://http://13.234.110.18:8000/docs 


# Amazon EC2( Elastic compute cloud)
> def:
   Amazon EC2 is a web service that provides reziable compute capacity(virtual servers)in the cloud

# AWSIAM (Identity and Access Management)
  . defination:
    AWS IAM helps you security control access to AWS servicess and resourcess

# Virtual Machine                       # Container
 uses virtualization                     uses Containerization
 
 # Amazon ECR (Elastic Container Registry)
 what is ECR ?
 - it is a fully managed Docker container image registry provided by AWS
  - It allows us t0 store,manage and retrive Docker imahes securly
 - think of ECR as Docker HUB ,but intigrated with AWS

 # Amazon ECS (Elastic Container Service)
 What is ECS ?
 - it is a fully managed container orchestration service provided by AWS.
  
# why we need  ECS
 . Run your Docker containers
 . keep your application running
 . Restart failed containers
 . scale the number of containers
 . Manage application deployment
 . Management application deployment

 # imp terms 
 cluster - logical grouping of ECS servicess and tasks
 Service - Maintains the desired number of running tasks 
 Task - A running instance of a task defination
 Task Defination - Blueprint for running containers
 containers - yourn docker application
 launch type - how the task gets computers capacity,such as Farget

 








        

