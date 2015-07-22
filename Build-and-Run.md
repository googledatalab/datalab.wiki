This page outlines the steps to build the sources and run DataLab locally.

As a starting point, make sure you have a fully [initialized environment](Development-Environment).

# Building

## Building the Sources
The first step is to build the individual components in the `sources` directory.

     cd sources
     ./build.sh

This should produce build outputs into the `build` directory at the root of the repository.

## Building the Containers
The next step is to package those build outputs into a docker container. There are multiple docker containers making up DataLab. This section here pertains to the datalab-main container which includes generated build outputs, and derives from datalab-base which includes all dependencies.

    cd containers/datalab
    ./build.sh

This will pull the base container from Google Container Registry (specifically the last known good build), and add additional layers.

Additionally, it just built a locally runnable dev container. Building for release to the cloud requires additional command-line flag to ./build.sh covered in the [release page](Releasing-a-Build).

# Running
You can run the docker container locally.

    cd containers/datalab
    ./run.sh

Optionally you can simply start the container and be placed onto the command prompt inside, rather than have the container automatically start DataLab.

    ./run.sh shell

From within the shell, you can inspect the docker container content, manually start/stop DataLab without killing the running the container instance. This allows making tactical changes within the built container and re-running.

# Testing
We only have very little testing of python code, and is a big hole (that needs addressing).

    cd sources
    ./test.sh

Testing DataLab itself requires running and manually testing the product... specifically opening the sample notebooks and re-running them to ensure things work.
