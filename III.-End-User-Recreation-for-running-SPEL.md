The Corresponding how to gives two options, running from Docker Desktop GUI (a) or from command terminal (b)

# 1- Pull image to local machine 
	## a. docker desktop: 
under images, search _fje1223/spel_docker_nvhpc:latest_ and pull
 
![Picture-1](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/301ac315-f0dd-429a-aa0a-f61e7d7c8ba5)

	## b. terminal: 

`docker pull fje1223/spel_docker_nvhpc:latest`

# 2- Run image: 
	## a. docker desktop: 
in images tab, play the image and give it your own name, which will then show up in the containers as running the application.
 
![Picture0](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/2a54c8eb-e89a-474a-aca3-35a3abc9f9f0)

 

	## b. terminal: 

### i)`docker images` (Shows that you’ve successfully pulled the image too)
### ii) If on the DGX Machine with GPU utilization:
 `nvidia-docker run –gpus 0 -t -i fje1223/spel_docker_nvhpc:latest`
### iii) If on local machine with CPU:
 `docker run -t -i fje1223/spel_docker_nvhpc:latest` 

  
<img width="447" alt="Picture1" src="https://github.com/Eaglebarger/ELM-Docker/assets/116767891/cad8d8cf-99f7-45e2-ba79-04df8e26240e">

# note that the screenshots are just for command/window reference and are not exact to image/program
 
