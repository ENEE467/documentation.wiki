All the lab exercises involving ROS use Docker containers for setting up the work environment. This greatly simplifies the setup process since the right Ubuntu distribution, installation of ROS and dependent packages all come bundled in a single Docker image. Running this image as a container decouples the working environment from the host operating system.

Although Docker can be installed and used on all the mainstream operating systems (Linux, Windows and macOS), we strongly recommend using Linux since the Lab computers use Linux (Specifically Ubuntu) and ROS provides [Tier 1 support](https://ros.org/reps/rep-2000.html#humble-hawksbill-may-2022-may-2027) for Ubuntu which guarantees maximum stability and functionality.

>**Note:** This is only required on your personal computer for the first time. All the lab computers have this set up and configured.

## Install Docker

Please note that Docker is distributed in two ways: Docker Desktop (Backend + GUI) and Docker Engine (Just the backend with CLI). Docker Engine is required for this course.

Follow the [instructions](https://docs.docker.com/engine/install/) from Docker to install Docker Engine.

>Note: Make sure to manage Docker as a non-root user by following [this](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) post-installation step too.

## Additional setup

### Git

All of the course material is available on GitHub and requires Git installed on the host machine to fetch the course material.

Using APT package manager:
```
apt-get install git
```

### Text Editor

If there is no prior preference for a text editor or looking for a starting point, we recommend using [Visual Studio Code](https://code.visualstudio.com/download). Lab exercises leverage VSCode workspace with extensions for the coding environment.

## Building the Lab Docker image

This repository has the required Docker image for the lab course that needs to be built. Clone it in your favorite directory.

```
git clone https://github.com/ENEE467/documentation.git lab-environment
```

Navigate to the cloned folder and build the Docker image

```
cd lab-environment/docker
```

```
DOCKER_BUILDKIT=1 docker build --build-arg USER=$USER \
             --build-arg UID=$(id -u) \
             --build-arg GID=$(id -g) \
             --build-arg PW=docker \
             -t ur3e_image \
             -f noetic_dockerfile.Dockerfile\
             .
```

Instructions to run this built image can be found in any of the Lab exercise instructions.

| Argument, Shorthand | Description                                                                         |
| ------------------- | ----------------------------------------------------------------------------------- |
| `DOCKER_BUILDKIT=1` | Improvement in performance, storage management, feature functionality, and security |
|    `--tag`, `-t`    | Name and optionally a tag in the 'name:tag' format                                  |
|    `--file`, `-f`   | Name of the Dockerfile (Default is 'PATH/Dockerfile')                               |
|         `.`         | `PATH` is the current directory                                                     |