## Docker Image Creation Options

There are two options for creating a Docker image:

### Option A: Pull/Create Standard or Existing Image

1. Pull a preexisting Docker image directly from Docker Desktop:
   - Docker Desktop provides a search bar linked to Docker Hub, a database of Docker images.
   - Use the search bar to find the desired image and download it.

   ![image](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/14e3127e-7544-450b-abfb-aca1bd5eef47)

2. Alternatively, find the image on Docker Hub and use the following command to pull it with optional tags:
   ```
   docker pull <image-name>:<tag>
   ```

   ![image](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/d25f70b3-3764-4968-8dec-7a3953851316)

### Option B: Build/Create Custom Docker Image

To create a Docker image with a customized software environment, follow these steps:

1. Start with a directory for the Docker image creation.
2. Inside that directory, create a file named `Dockerfile` (without any file extension).
3. Build the Dockerfile using the following format:

   ![Screenshot 2023-06-06 at 13 44 34](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/2a1d6bf6-7b14-49d1-8692-48409c64b553)

4. Finally, build and run the Docker image using the corresponding Docker commands in the host terminal.
   For example:
   - Create a build instance:
     ```
     docker buildx create --name multibuilder --use
     ```

   - Run the Docker image:
     ```
     docker run -t -i --hostname=docker --user=modeluser -v VolELM_inputs:/inputdata/ -v VolELM_runs:/output/ yuanfornl/elm_docker2022:latest
     ```

Please ensure that you have the necessary dependencies and configurations in place before building and running the Docker image.

Feel free to replace `<image-name>` with the actual name of the image you want to pull, and `<tag>` with the desired tag, if applicable.