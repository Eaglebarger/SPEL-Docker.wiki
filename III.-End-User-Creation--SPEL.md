## How to Run the Application

### Option 1: Docker Desktop

1. Pull the Docker image to your local machine:
   - Open Docker Desktop and go to the Images section.
   - Search for "_fje1223/spel_docker_nvhpc:latest_" and pull the image.

![Screenshot 2023-06-28 at 12 20 56](https://github.com/Eaglebarger/SPEL-Docker/assets/116767891/7ee59c8d-795a-45a1-b460-176beb8717b2)

2. Run the Docker image:
   - Go to the Images tab in Docker Desktop.
   - Launch the image and provide a custom name for it.
   - The container with the running application will appear in the Containers section.

![Screenshot 2023-06-28 at 12 22 32](https://github.com/Eaglebarger/SPEL-Docker/assets/116767891/eac66c63-37af-4481-856c-5c0525b7dcbe)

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

![Screenshot 2023-06-28 at 12 23 43](https://github.com/Eaglebarger/SPEL-Docker/assets/116767891/7af1299d-7ec5-43b2-af54-69e455de3d84)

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