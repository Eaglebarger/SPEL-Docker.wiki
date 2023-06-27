2 Options:
   A) Pull/Create Standard or Existing Image
   B) Build/Create Custom Docker Image

A) How to create a standard docker image?

There are multiple ways to get a preexisting docker image. The first is directly through docker desktop where there is a search bar directly linked to docker hub (a database of docker images) that allows for images to be downloaded directly. 

![image](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/14e3127e-7544-450b-abfb-aca1bd5eef47)

The Second option is to find them from Docker Hub and use the command to pull that image down with any optional tags that may or may not be needed. 

![image](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/d25f70b3-3764-4968-8dec-7a3953851316)

B) How to create a docker image with a customized software environment? 

The actual docker image starts with a Directory for the docker and a Dockerfile (with that exact name and no file extension) inside of that directory. The dockerfile is then built in the following format:

![Screenshot 2023-06-06 at 13 44 34](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/2a1d6bf6-7b14-49d1-8692-48409c64b553)


The last step is to build and run with the corresponding docker commands in the host terminal.  
e.g. "docker buildx create --name multibuilder --use"

then "docker run -t -i --hostname=docker --user=modeluser -v VolELM_inputs:/inputdata/ -v VolELM_runs:/output/ yuanfornl/elm_docker2022:latest"