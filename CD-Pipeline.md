On push to the `master` branch, Google Cloud Build is invoked. It pulls the git repository data from GitHub and runs 

`docker build -t eu.gcr.io/label-it-2020/github.com/peppasd/lit/$BRANCH_NAME:$SHORT_SHA .`

This prepares the container according to the Dockerfile and saves it to the Google Container Repository. The Google Cloud Run instance can then be manually updated to use the new container.

I am working on automating this process, by providing a `cloudbuild.yaml` that will contain multiple commands to run during before and after building. I will also incorporate the static file handling in this process. The static files will be uploaded to a Google Cloud Storage bucket where they will be publicly accessible. 