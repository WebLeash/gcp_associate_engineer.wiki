#Example Questions

_What action is performed by the gcloud config configurations create command? Select the most appropriate response._
A Activate a new configuration
B Create and activate a new configuration
C Create a new configuration
D Activate an existing configuration

**Correct Answer: B**
Why is this correct?
This command creates a new configuration and automatically activates it.


6._Which type of scaling can NOT be used by flexible environments?_

A Automatic

B Flexible environments can use all three scaling types.

C Basic

D Manual


**Correct Answer: C**
Why is this correct?
Flexible environments can only use automatic or manual scaling.


_7.Which of the following is NOT a way that we can split traffic in App Engine?_

A By zone

B By IP address

C By cookie

D Random

**Correct Answer: A**
Why is this correct?
App Engine traffic can be split by cookie, by IP address, and at random. We cannot split traffic by zone.

_Which of the following statements are true concerning static IP addresses? Select the most appropriate response._

A With a static internal IP address, we can specify the IP address or let Google select an IP address from the range.

B With a static external IP address, we can specify the IP address or let Google select an IP address from the range.

C With a static external IP address, we cannot specify the IP address. Google selects an IP address from the range.

D With a static external IP address, we have to specify the IP address.

E With a static internal IP address, we cannot specify the IP address ourselves.

F With a static internal IP address, we have to specify the IP address.

**Correct Answer: A**
Why is this correct?
This statement is true. For a static internal IP address, we can select the IP address or let Google select the IP address from a range.



Correct Answer: C
Why is this correct?
This is true. For a static external IP address, Google selects the IP address from a range. We cannot specify our own IP address.


_What action is performed by the gcloud config list command? Select the most appropriate respon_se.

A  List the settings for the active configuration

B List all projects that are assigned to a configuration

C List all gcloud configurations

D List all active configurations

**Correct Answer: A**
Why is this correct?
This command lists the settings for the active configuration.


questions.

**What action is performed by the gcloud config configurations create command? Select the most appropriate response.**
A Activate a new configuration
B Create and activate a new configuration
C Create a new configuration
D Activate an existing configuration
Correct Answer: B
Why is this correct?
This command creates a new configuration and automatically activates it.

Video for reference: Cloud SDK Configurations

6.Which type of scaling can NOT be used by flexible environments?

A Automatic

B Flexible environments can use all three scaling types.

C Basic

D Manual

Your Answer: B
Why is this incorrect?
Flexible environments can only use automatic or manual scaling.

Video for reference: Managing App Engine Resources

Correct Answer: C
Why is this correct?
Flexible environments can only use automatic or manual scaling.

Video for reference: Managing App Engine Resources





**7.Which of the following is NOT a way that we can split traffic in App Engine?**

ABy zone

B By IP address

C By cookie

D Random

Your Answer: C
Why is this incorrect?
We can split App Engine traffic by cookie. App Engine sets the ID as a random number 0-999 and splits traffic based on the cookie's value.

Video for reference: Managing App Engine Resources

Correct Answer: A
Why is this correct?
App Engine traffic can be split by cookie, by IP address, and at random. We cannot split traffic by zone.

Video for reference: Managing App Engine Resources

INCORRECT
**9.What action is performed by the gcloud config configurations create command? Select the most appropriate response.**

A Activate a new configuration

B Create and activate a new configuration

C Create a new configuration

D Activate an existing configuration


INCORRECT
**17.Which of the following statements are true concerning static IP addresses? Select the most appropriate response.**

A With a static internal IP address, we can specify the IP address or let Google select an IP address from the range.

B With a static external IP address, we can specify the IP address or let Google select an IP address from the range.

C With a static external IP address, we cannot specify the IP address. Google selects an IP address from the range.

D With a static external IP address, we have to specify the IP address.

E With a static internal IP address, we cannot specify the IP address ourselves.

F With a static internal IP address, we have to specify the IP address.

Your Answer: E
Why is this incorrect?
We can specify our own static internal IP address.

Video for reference: Managing Networking Resources

Your Answer: F
Why is this incorrect?
We have the option to specify the IP address, but it is not required. Google can select one for us from a range.

Video for reference: Managing Networking Resources

Correct Answer: A
Why is this correct?
This statement is true. For a static internal IP address, we can select the IP address or let Google select the IP address from a range.

Video for reference: Managing Networking Resources

Correct Answer: C
Why is this correct?
This is true. For a static external IP address, Google selects the IP address from a range. We cannot specify our own IP address.

Video for reference: Managing Networking Resources


INCORRECT
**18. What action is performed by the gcloud config list command? Select the most appropriate response.**

A  List the settings for the active configuration

B List all projects that are assigned to a configuration

C List all gcloud configurations

D List all active configurations

Your Answer: C
Why is this incorrect?
A different command is used to list all gcloud configurations.

Video for reference: Cloud SDK Configurations

Correct Answer: A
Why is this correct?
This command lists the settings for the active configuration.

Video for reference: Cloud SDK Configurations

VPC Network Peering allows you to peer two VPC networks so that the VMs in the two networks can communicate via internal, private IP addresses. Which of the following is NOT true about Network Peering? Select One

A A given VPC network can peer with multiple VPC networks
B VPC Network Peering works with Compute Engine and App Engine Standard
C VPC Network Peering works with Compute Engine and App Engine Flexible
D Peering can be configured for one VPC network even before the other VPC network is created.
 

B is correct

You are currently in the GCP Platform Console. You would like to enable the Stackdriver Monitoring API  What is the process to get this accomplished? Select One

A. Project > APIS and Services > Library > Enable Stackdriver Monitoring API
B. To Enable Stackdriver Monitoring you must login to Stackdriver to do this
C. Project > Region >  APIS and Services > Library > Enable Stackdriver Monitoring API
D. Project > APIS and Services > Zone > Enable Stackdriver Monitoring API


Correct Answer A Project > APIS and Services > Library > Enable Stackdriver Monitoring API​  https://support.google.com/cloud/answer/6158841?hl=en

On the exam are some questions that test your knowledge of the console.

Google Cloud Deployment Manager allows you to create and manage cloud resources with simple templates. What are some other features of Google Cloud Deployment Manager?  (Select One)

NOTE  Expect a question on Cloud Deployment Manager on exam

A Repeatable Deployment Process, Non-Declarative Language, Parallel Deployment, Schema Files
B Repeatable Deployment Process, Declarative Language, Parallel Deployment, Schemaless Files
C  Repeatable Deployment Process, Declarative Language, Parallel Deployment, Schema Files
D  Repeatable Deployment Process, Declarative Language, Synchronous Deployment, Flat Files


Answer C
Repeatable Deployment Process, Declarative Language, Parallel Deployment​, Schema Files​

