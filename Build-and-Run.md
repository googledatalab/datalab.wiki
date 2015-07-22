This page outlines the steps to build the sources and run DataLab locally. As a starting point, make sure you have a fully [initialized environment](Development-Environment).

# Building

## Building the Sources
The first step is to build the individual components in the `sources` directory.

     cd sources
     ./build.sh

This should produce build outputs into the `build` directory at the root of the repository.

## Building the Container
The next step is to package those build outputs into a docker container. As an attempt to optimize the build process, first pull the last known good build of the previously deployed container.

    cd $REPO_DIR/containers/datalab
    sudo docker pull gcr.io/cloud_datalab/datalab:latest
    ./build.sh

# Running
You can run the docker container locally.

    cd $REPO_DIR/containers/datalab
    ./run.sh [shell]

The optional `shell` flag causes the container to start, but stop at the command prompt inside the container, i.e. not start the DataLab server automatically. From within the shell, you can inspect the docker container content, manually start/stop DataLab without killing the running the container instance. This allows making tactical changes within the built container and re-running.

# Testing
We only have very little testing of python code, and is a big hole (that needs addressing).

    cd $REPO_DIR/sources
    ./test.sh

Testing DataLab itself requires running and manually testing the product... specifically opening the sample notebooks and re-running them to ensure things work.