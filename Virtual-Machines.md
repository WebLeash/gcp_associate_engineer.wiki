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
### **Below command line for creating a VM AMAZING!!**
_$ gcloud beta compute --project=labchal1 instances create instance-1 --zone=us-central1-a --machine-type=n1-standard-1 --subnet=default --network-tier=PREMIUM --maintenance-policy=MIGRATE --service-account=344213646607-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append --tags=http-server,https-server --image=debian-9-stretch-v20190813 --image-project=debian-cloud --boot-disk-size=10GB --boot-disk-type=pd-standard --boot-disk-device-name=instance-1 --create-disk=mode=rw,size=500,type=projects/labchal1/zones/us-central1-a/diskTypes/pd-standard,name=disk-1,device-name=disk-1 --reservation-affinity=any_

## gcloud command stop VM
### $ _gcloud compute instances stop instance-1_
## gcloud command delete VM
### _$ gcloud compute instances delete wordpress-1-vm_
## Get details of the instance
### $ gcloud compute instances describe instance-1_


# Build VM with docker image.
gcloud beta compute --project=mynetworkcloudguru instances create-with-container instance-1 --zone=us-central1-a --machine-type=n1-standard-1 --subnet=my-auto-vpc-ver1 --network-tier=PREMIUM --metadata=google-logging-enabled=true --maintenance-policy=MIGRATE --service-account=819380786883-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append --image=cos-stable-77-12371-76-0 --image-project=cos-cloud --boot-disk-size=10GB --boot-disk-type=pd-standard --boot-disk-device-name=instance-1 --container-image=eu.gcr.io/mynetworkcloudguru/gocd --container-restart-policy=always --labels=container-vm=cos-stable-77-12371-76-0 --reservation-affinity=any
