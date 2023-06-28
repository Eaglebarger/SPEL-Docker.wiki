## How to Run the Application

### Option 1: Docker Desktop

1. Pull the Docker image to your local machine:
   - Open Docker Desktop and go to the Images section.
   - Search for "_fje1223/spel_docker_nvhpc:latest_" and pull the image.

   ![Picture-1](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/301ac315-f0dd-429a-aa0a-f61e7d7c8ba5)

2. Run the Docker image:
   - Go to the Images tab in Docker Desktop.
   - Launch the image and provide a custom name for it.
   - The container with the running application will appear in the Containers section.

   ![Picture0](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/2a54c8eb-e89a-474a-aca3-35a3abc9f9f0)

### Option 2: Command Terminal

1. Pull the Docker image to your local machine using the terminal:
   ```
   docker pull fje1223/spel_docker_nvhpc:latest
   ```

2. Run the Docker image:
   - If you are using a DGX machine with GPU utilization:
     ```
     nvidia-docker run –gpus 0 -t -i fje1223/spel_docker_nvhpc:latest
     ```

   - If you are using a local machine with a CPU:
     ```
     docker run -t -i fje1223/spel_docker_nvhpc:latest
     ```

   ![Picture1](https://github.com/Eaglebarger/ELM-Docker/assets/116767891/cad8d8cf-99f7-45e2-ba79-04df8e26240e)
   (Note: The screenshots are for reference only and may not exactly match your setup.)

## Executing SPEL

SPEL Origination/Documentation: [SPEL GitHub Repository](https://github.com/peterdschwartz/SPEL_OpenACC)

Follow the steps below to execute SPEL with GPU utilization from within the running container (-i flag after running):

1. Create the module test from the app/SPEL_OpenACC/scripts Directory:
   ```
   python3 UnitTestforELM.py
   ```

2. Change the directory to the module you're attempting to create:
   ```
   cd SPEL_OpenACC/unit-tests/<module-directory>
   ```

3. Change the compiler flag in the makefile:
   - From:
     ```
     FC_FLAGS = $(FC_FLAGS_DEBUG) $(MODEL_FLAGS) \
     ```

   - To:
     ```
     FC_FLAGS = $(FC_FLAGS_ACC) $(MODEL_FLAGS) \
     ```
     Then, run the following commands:
     ```
     make clean
     make
     ```

4. Change the directory to the working directory:
   ```
   cd SPEL_OpenACC/unit-tests/<module-directory>
   ```

5. Copy the reference/input data (E3SM_constants.txt):
   ```
   cp ../../*.txt .
   ```

6. Run your created module using 'x' sets of 42:
   ```
   ./elmtest.exe <x>
   ```

Make sure to replace `<module-directory>` with the actual directory name of the module you are working on, and `<x>` with the desired value for sets of 42.

Please note that the instructions provided here assume you have the necessary dependencies and configurations in place.