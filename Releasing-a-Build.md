The release process is defined by two scripts under the "tools/release" subdirectory:

1. "build.sh" creates new Docker images from scratch, uploads them to gcr.io, and tags them with a label based on the current date.
2. "publish.sh" takes the most recent daily build images, retags them as the latest images, and then updates the "config_local.js" script so that users are notified of the new release.