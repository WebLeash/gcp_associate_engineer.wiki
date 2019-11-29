
https://cloud.google.com/kubernetes-engine/kubernetes-comic/

# Kubernetes Architecture
![](https://images.app.goo.gl/xDfWkf4k6Arbo6HM7)
![K8s architecture](http://newrelic-wpengine.netdna-ssl.com/wp-content/uploads/kubernetes_architecture.jpg)

[K8s architecture](https://blog.newrelic.com/engineering/what-is-kubernetes/)
https://documentcloud.adobe.com/link/track?uri=urn:aaid:scds:US:5f7379e6-8331-4b90-ac64-691190c06ad3


### Deploy a Wide Variety of Applications
Kubernetes Engine enables rapid application development and iteration by making it easy to deploy, update, and manage your applications and services. Kubernetes Engine isn't just for stateless applications either; you can attach persistent storage, and even run a database in your cluster. Simply describe the compute, memory, and storage resources your application containers require, and Kubernetes Engine provisions and manages the underlying cloud resources automatically. Support for hardware accelerators makes it easy to run Machine Learning, General Purpose GPU, High-Performance Computing, and other workloads that benefit from specialized hardware accelerators.

### Operate Seamlessly with High Availability
Control your environment from the built-in Kubernetes Engine dashboard in Google Cloud console. Use routine health checks to detect and replace hung, or crashed, applications inside your deployments. Container replication strategies, monitoring, and automated repairs help ensure that your services are highly available and offer a seamless experience to your users. Google Site Reliability Engineers (SREs) constantly monitor your cluster and its compute, networking, and storage resources so you don't have to, giving you back time to focus on your applications.

### Scale Effortlessly to Meet Demand
Go from a single machine to thousands: Kubernetes Engine autoscaling allows you to handle increased user demand for your services, keeping them available when it matters most. Then, scale back in the quiet periods to save money, or schedule low-priority batch jobs to use up spare cycles. Kubernetes Engine helps you get the most out of your resource pool.

### Run Securely on Google's Network
Connect to and isolate clusters no matter where you are with fine-grained network policies using Global Virtual Private Cloud (VPC) in Google Cloud. Use public services behind a single global anycast IP address for seamless load balancing. Protect against DOS and other types of edge attacks on your containers.

### Move Freely between On-premises and Clouds
Kubernetes Engine runs Certified Kubernetes ensuring portability across clouds and on-premises. There's no vendor lock-in: you're free to take your applications out of Kubernetes Engine and run them anywhere Kubernetes is supported, including on your own on-premises servers. You can tailor integrations such as monitoring, logging, and CI/CD using Google Cloud Platform (GCP) and third party solutions in the ecosystem.

### Migrate existing VMs directly into containers
Use Migrate for Anthos to move and convert workloads directly into containers in Google Kubernetes Engine (GKE). Target workloads can include physical servers and VMs running on-premises, in Compute Engine, or in other clouds, giving you the flexibility to transform your existing infrastructure with ease. Best of all, Migrate for Anthos is available at no additional cost and it does not require an Anthos subscription.

# KUBERNETES ENGINE FEATURES
Run containerized applications on production-ready Kubernetes, managed by Google Cloud.

### Identity & Access Management
Control access in the cluster with your Google accounts and role permissions.
### Hybrid Networking
Reserve an IP address range for your cluster, allowing your cluster IPs to coexist with private network IPs via Google Cloud VPN.
### Security and Compliance
Kubernetes Engine is backed by Google security team of over 750 experts and is both HIPAA and PCI DSS 3.1 compliant.
### Integrated Logging & Monitoring
Enable Stackdriver Logging and Stackdriver Monitoring with simple checkbox configurations, making it easy to gain insight into how your application is running.
### Auto Scale
Automatically scale your application deployment up and down based on resource utilization (CPU, memory).
### Auto Upgrade
Automatically keep your cluster up to date with the latest release version of Kubernetes. Kubernetes release updates are quickly made available within Kubernetes Engine.
### Auto Repair
When auto repair is enabled, if a node fails a health check Kubernetes Engine initiates a repair process for that node.
### Resource Limits
Kubernetes allows you to specify how much CPU and memory (RAM) each Container needs, which is used to better organize workloads within your cluster.
### Container Isolation
Use GKE Sandbox for a second layer of defense between containerized workloads on Google Kubernetes Engine (GKE) for enhanced workload security.
### Stateful Application Support
Kubernetes Engine isn't just for 12-factor apps. You can attach persistent storage to containers, and even host complete databases.
### Docker Image Support
Kubernetes Engine supports the common Docker container format.
### Fully Managed
Kubernetes Engine clusters are fully managed by Google Site Reliability Engineers (SREs), ensuring your cluster is available and up-to-date.
### OS Built for Containers
Kubernetes Engine runs on Container-Optimized OS, a hardened OS built and managed by Google.
Private Container Registry
Integrating with Google Container Registry makes it easy to store and access your private Docker images.
### Fast Consistent Builds
Use Google Cloud Build to reliably deploy your containers on Kubernetes Engine without needing to setup authentication.
### Workload Portability, on-premises and cloud
Kubernetes Engine runs Certified Kubernetes, enabling workload portability to other Kubernetes platforms across clouds and on-premises.
### GPU support
Kubernetes Engine supports GPU and makes it easy to run ML, GPGPU, HPC, and other workloads that benefit from specialized hardware accelerators.
### Built-in dashboard
Cloud Console offers useful dashboards for your project's clusters and their resources. You can use these dashboards to view, inspect, manage, and delete resources in your clusters.





### Create a cluster
$ gcloud container clusters create myCluster

### SPIN UP A DEPLOYMENT FROM GOOGLE CONTAINER REGISTRY.
$ kubectl run app --image gcr.io/google-samples/hello-app:1.0

### SCALE DEPLOYMENT.
We should scale up the deployment across three pods for redundancy@
$ kubectl scale deployment app --replicas 3

###  OPEN PORTS.
Now that the website is deployed, we are ready to open it up to the world:
$ kubectl expose deployment app --port 80 --type=LoadBalancer

$ kubectl get pods
NAME READY STATUS RESTARTS AGE
app-970732273-1j2lw 1/1 Running 0 4m
app-970732273-wrwbq 1/1 Running 0 3m


* **Pending**: Pod has been created and accepted by the cluster, but one or more of its containers are not yet running. This phase includes time spent being scheduled on a node and downloading images.
* **Running**: Pod has been bound to a node, and all of the containers have been created. At least one container is running, is in the process of starting, or is restarting.
* **Succeeded**: All containers in the Pod have terminated successfully. Terminated Pods do not restart.
* Failed: All containers in the Pod have terminated, and at least one container has terminated in failure. A container "fails" if it exits with a non-zero status.
* **Unknown**: The state of the Pod cannot be determined.


### Creating Deployments
You can create a Deployment using the **kubectl run, kubectl apply, or kubectl create** commands.

Once created, the Deployment ensures that the desired number of Pods are running and available at all times. The Deployment automatically replaces Pods that fail or are evicted from their nodes.

* ■ 25 percent of the first 4GB of memory 
* ■ 20 percent of the next 4GB of memory, up to 8GB 
* ■ 10 percent of the next 8GB of memory, up to 16GB 
* ■ 6 percent of the next 112GB of memory, up to 128GB 
* ■ 2 percent of any memory above 128GB CPU resources are reserved as follows: 
* ■ 6 percent of the first core ■ 1 percent of the next core (up to two cores) 
* ■ 0.5 percent of the next two cores (up to four cores) 
* ■ 0.25 percent of any cores above four cores

