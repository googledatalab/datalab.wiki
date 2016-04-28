First, build the container and push it to a container registry. Then create a containers.yaml file. In the example below, replace IMAGE with the path to the container on GCR, Docker Hub or wherever you publish your container.

    apiVersion: v1
    kind: Pod
    metadata:
      name: datalab
    spec:
      containers:
        - name: datalab
          image: IMAGE
          command: ['/datalab/run.sh']
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
              hostPort: 8080

Make sure to set the project to the one you want to use for Datalab:

    PROJECT_ID=my-datalab-project  # Set an appropriate ID here
    gcloud config set project $PROJECT_ID

You can then use the YAML file to create a running compute instance on GCE:

    LABEL=my-datalab  # pick a name here
    ZONE=us-central1-a  # pick a zone here
    MACHINE_TYPE=f1-micro  # pick a machine type here

    gcloud compute instances create $LABEL --image container-vm --metadata-from-file google-container-manifest=containers.yaml --zone $ZONE --machine-type $MACHINE_TPE --scopes cloud-platform

Expose the port through ssh tunneling:

    gcloud compute ssh --zone $ZONE --ssh-flag="-L" --ssh-flag="8082:localhost:8080" $LABEL

This will open a tunnel from localhost:8082 to the GCE instance. The tunnel will stay open until you close the SSH shell. If you have just created the instance then it has to do a docker pull to get the container which can take about four minutes on first run. You can check when Datalab is ready by running:

    sudo docker ps

in the SSH shell. You should see one or two containers running; once there are two Datalab is ready.
You can now connect to http://localhost:8082 on your local machine to start using Datalab.

Note on first execution you will (i) have to click through a EULA page and (ii) may have to enable the resource manager API for your project if it is not yet enabled; this is so we can get the project ID for the service account (and enable the new project listing APIs that are used for that).

**IMPORTANT: Currently notebooks are stored in the container and if you restart the GCE instance they will be lost! These instructions will be updated soon with instructions for using persistent disk images. For now you would have to manually back up your notebooks, by downloading them from the web interface or creating a git repo in the GCE image and pushing them to some remote.**


