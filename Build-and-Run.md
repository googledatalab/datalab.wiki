This page outlines the steps to build the sources and run DataLab locally.

As a starting point, make sure you have a fully [initialized environment](Development-Environment).

# Building

## Building the Sources
The first step is to build the individual components in the `sources` directory.

     cd sources
     ./build.sh

This should produce build outputs into the `build` directory at the root of the repository.

## Building the Containers
The next step is to package those build outputs into a docker container. There are multiple docker containers making up DataLab.

* datalab (in containers/datalab) - this builds the derived datalab-main container and includes generated build outputs.

    cd containers/datalab
    ./build.sh

This will pull the base container from Google Container Registry (specifically the last known good build), and add additional layers.

* base (in containers/base) - this builds the datalab-base container and includes the base OS, python, python packages, node.js and google cloud sdk. This doesn't change often, and you'll rarely need to build it. You'll need to build it only when updating python or other dependencies.

    # Build and deploy using your user name as a tag
    cd containers/base
    ./build.sh
    ./deploy.sh

    # update datalab
    cd ../containers/datalab
    # edit Dockerfile.in to use your previously deployed base image
    ./build.sh

If you do build, you'll need to make changes to the datalab-main container to temporarily use a different base - the one you deploy with a tag other than latest, verify, then switch back to latest!


