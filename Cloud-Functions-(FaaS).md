
### Writing Cloud Functions
Google Cloud Functions can be written in Node.js, Python, and Go, and are executed in language-specific runtimes. The Cloud Functions execution environment varies by your chosen runtime. The runtime overview pages provide further details about each runtime environment:

* Node.js 6 Runtime (deprecated)
* Node.js 8 Runtime
* Node.js 10 Runtime
* Python Runtime
* Go Runtime

### Types of Cloud Functions
There are two distinct types of Cloud Functions: HTTP functions and background functions.

### HTTP functions
You invoke HTTP functions from standard HTTP requests. These HTTP requests wait for the response and support handling of common HTTP request methods like GET, PUT, POST, DELETE and OPTIONS. When you use Cloud Functions, a TLS certificate is automatically provisioned for you, so all HTTP functions can be invoked via a secure connection.

### Background functions
You can use background functions to handle events from your Cloud infrastructure, such as messages on a Pub/Sub topic, or changes in a Cloud Storage bucket.

### Google Cloud Storage Triggers
Cloud Functions can respond to change notifications emerging from Google Cloud Storage. These notifications can be configured to trigger in response to various events inside a bucket—object creation, deletion, archiving and metadata updates.

Note: Cloud Functions can only be triggered by Cloud Storage buckets in the same Google Cloud Platform project.
Event types
Cloud Storage events used by Cloud Functions are based on Cloud Pub/Sub Notifications for Google Cloud Storage and can be configured in a similar way.

* Supported trigger type values are:

* google.storage.object.finalize

* google.storage.object.delete

* google.storage.object.archive

* google.storage.object.metadataUpdate

### Object Finalize
Trigger type value: google.storage.object.finalize

This event is sent when a new object is created (or an existing object is overwritten, and a new generation of that object is created) in the bucket.




