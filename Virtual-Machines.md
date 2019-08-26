 # Creating Virtual Machine with Cloud SDK
## Installing SDK (Ubuntu)
### update package list
### _echo "deb http://packages.cloud.google.com/apt $CLOUD_SDK_REPO main" | sudo tee-a /etc/apt/sources.list.d/google.cloud-sdk.list_
### Import the GCP Public key
### _curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -_
### Update the apt-get package list.
### _sudo apt-get update && sudo apt-get install google-cloud-sdk_
### _gloud init_

# gcloud command
## List the VM's
### gcloud compute instances list
