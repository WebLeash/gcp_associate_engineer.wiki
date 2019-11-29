### Fully managed serverless application platform
Build and deploy applications on a fully managed platform. Scale your applications seamlessly from zero to planet scale without having to worry about managing the underlying infrastructure. With zero server management and zero configuration deployments, developers can focus only on building great applications without the management overhead. App Engine enables developers to stay more productive and agile by supporting popular development languages and a wide range of developer tools.

### Open and familiar languages and tools
Quickly build and deploy applications using many of the popular languages like Java, PHP, Node.js, Python, C#, .Net, Ruby, and Go or bring your own language runtimes and frameworks if you choose. Get started quickly with zero configuration deployments in App Engine. Manage resources from the command line, debug source code in production, and run API backends easily, using industry-leading tools such as Cloud SDK, Cloud Source Repositories, IntelliJ IDEA, Visual Studio, and PowerShell.

### Just add code
Focus just on writing code, without the worry of managing the underlying infrastructure. With capabilities such as automatic scaling-up and scaling-down of your application between zero and planet scale, fully managed patching and management of your servers, you can offload all your infrastructure concerns to Google. Protect your applications from security threats using App Engine firewall capabilities, identity and access management (IAM) rules, and managed SSL/ TLS certificates.

### Pay only for what you use
Choose to run your applications in a serverless environment without the worry of over or under provisioning. App Engine automatically scales depending on your application traffic and consumes resources only when your code is running. You will only need to pay for the resources you consume.

## When to choose the standard environment
Application instances run in a sandbox, using the runtime environment of a supported language listed below.

Applications that need to deal with rapid scaling.

The standard environment is optimal for applications with the following characteristics:

* Source code is written in specific versions of the supported programming languages:
* Python 2.7, Python 3.7
* Java 8, Java 11
* Node.js 8, Node.js 10
* PHP 5.5, PHP 7.2, and PHP 7.3
* Ruby 2.5 (beta)
* Go 1.9, Go 1.11, and Go 1.12
* Intended to run for free or at very low cost, where you pay only for what you need and when you need it. For example, your application can scale to 0 instances when there is no traffic.
* Experiences sudden and extreme spikes of traffic which require immediate scaling.

## When to choose the flexible environment
Application instances run within Docker containers on Compute Engine virtual machines (VM).

Applications that receive consistent traffic, experience regular traffic fluctuations, or meet the parameters for scaling up and down gradually.

The flexible environment is optimal for applications with the following characteristics:

* Source code that is written in a version of any of the supported programming languages: 
* Python, Java, Node.js, Go, Ruby, PHP, or .NET
* Runs in a Docker container that includes a custom runtime or source code written in other programming languages.
* Uses or depends on frameworks that include native code.
* Accesses the resources or services of your Google Cloud Platform project that reside in the Compute Engine network.



## gcloud app services set-traffic


_gcloud app services set-traffic [SERVICES …] --splits=SPLITS,[SPLITS,…] [--migrate] [--split-by=SPLIT_BY; default="ip"] [GCLOUD_WIDE_FLAG …]_

### To send all traffic to 'v2' of service 's1', run:
  _$ gcloud app services set-traffic s1 --splits v2=1_
### To split traffic evenly between 'v1' and 'v2' of service 's1', run:
  _$ gcloud app services set-traffic s1 --splits v2=.5,v1=.5_
### To split traffic across all services:
  _$ gcloud app services set-traffic --splits v2=.5,v1=.5_


