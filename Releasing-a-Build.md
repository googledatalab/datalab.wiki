In general we release from the master branch. Release involves running build, tests, creating a docker container, and then publishing the docker container.

# Step 1 - Release Environment
In order to ensure we don't pick up any uncommitted changes, the first step is to clone the repository to a new location, and work within that clone.

    git clone https://github.com/GoogleCloudPlatform/datalab.git release
    cd release
    source tools/initenv.sh
    export BUILD_VERSION=MMDDYYYY

# Step 2 - Creating a Build

    cd $REPO_DIR/sources
    ./build.sh

    cd $REPO_DIR/containers/base
    ./build.sh
    ./release.sh

    cd $REPO_DIR/containers/datalab
    ./build.sh cloud
    ./deploy.sh

# Step 3 - Tests
TODO - how to deploy to appengine and validate

# Step 4 - Promoting to Latest
TODO - how to tag appropriately
