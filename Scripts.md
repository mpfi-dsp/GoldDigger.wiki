## Notes on each .sh file within the scripts folder

**build.sh**

This script builds the Docker container with all its requirements. Should not be modified unless the Dockerfile or requirements need to be changed. Only needs to be run once on a profile on a computer when the initial setup is performed. Only needs to be rerun if requirements are changed. 

**download_models.sh**

Downloads the Gold Digger trained models (checkpoints) from SharePoint links where they are shared online. Places trained model checkpoints into their respective folders in media/PIX2PIX/checkpoints/. Add to this folder when there are additional trained models that are available online to be included in the web tool. 

**run_celery.sh**

**run_django.sh**

**run_docker_detached.sh**

**run_redis.sh**