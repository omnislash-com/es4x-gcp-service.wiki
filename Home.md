# Introduction
Welcome to this framework with no name that will help you easily build **RESTful APIs** based on a **microservices architecture** hosted on [Google Cloud Platform](https://cloud.google.com/) and using the fast and powerful [ES4X runtime](https://reactiverse.io/es4x/).

## Architecture Overview
Insert drawing here

### Services
A service is the piece of code that will manage your data, its processing and its storage. You can have only one service to manage your whole system (which would make it a monolithic architecture), or explode your project in a multitude of services.

You usually want to follow these best practices when designing a service:
* a service should have a specific and dedicated purpose (and simple). If a service does several things across several subjects, you can probably explode it in smaller service.
* because it's specific and dedicated, its code base should be small. It should only be a few different data types. If you have more than 10 tables in your service you can probably explode it in smaller services.
* a service should be as independent as it can. Some "aggregation" services can definitely exist, but most of the time you want your services to not even know other services exist. At least if the client is expecting an immediate response, the service should not require a call to another service. The aggregation should be done at the API level. If the service needs data from another one, you will have to make sure the processing is designed asynchronously.
* a service should have its own storage attached to it.

The advantages of having a multiple of services?
* smaller code: because each service is dedicated and focused on one thing, it should be easier to implement.
* scalable: each service can scale differently based on what they are doing.
* dedicated team: you can assign different developers to each service. It can simplify your project management or hiring process.
* different languages and storage: each service could potentially be written using different languages if needed. You can also use different storage engine for each service.

Downsides:
* it requires a little bit more design to properly build the list of services.
* maintenance could also take a bit longer because you have to switch between services.
* inter-services communication can also be challenging, or at least requires more thoughts to it.

And again, your application could only have one service to manage it all.

### API Services
An API service is a specific type of service that will receive the calls coming from the clients and process them.

It will handle:
* **Authentication verification**: it needs to make sure the request has enough rights to access the data.
* **Pre-processing**: it can perform any pre-processing actions on the data, or fetch information from other services.
* **Request forwarding**: once the authentication is verified, it will forward the request to the proper service and wait for the response.
* **Post-processing**: if the request response is successful, it can perform additional post-processing actions, like populating data coming from other services.
* **Caching**: it can save some of the data into a cache to be more efficient and save time in future requests.

There can be several API services in your project: they can all access the same services but with different authentication or different endpoints allowed. This way you can build an API to use for your consumer facing applications, and another API to use for your internal management tools.

### Inter-services communication
There are 3 main ways to communicate between services:
* **Direct communication**: a service calls an endpoint on another service and is waiting for an immediate response. This type of communication should only be used on a API service.
* **Asynchronous task**: a service needs some data from another one but cannot request it directly. It will have to send a message to the service with its request, then the service will process at some point in time and will return the data to the caller. You can use a dedicated service to manage these calls and retries.
* **Publish / Listen to events**: a service can emit an event when something is done, then other services can be notified when that event is emitted. 

### API Clients
API clients will be used by your frontend application to call the endpoints. You can have different clients depending on the languages you need for your client application.

## What the framework provides
* A set of libraries for ES4X
* Core classes to build a service
* Several common services templates
* Tool to automatically generate the API client code

### Libraries for ES4X
We have opened a few libraries to help you code with ES4X:
* [Utilities](https://github.com/omnislash-com/es4x-utils): this will give you many different utility classes to manage objects, strings, dates, web connection, and more.
* [Google Cloud Platform](https://github.com/omnislash-com/es4x-sdk-gcp): this is a SDK to access Google Cloud Platform services.
* [PostgreSQL](https://github.com/omnislash-com/es4x-sdk-pgsql): you can query PGSQL via this project.
* [Cache / Redis](https://github.com/omnislash-com/es4x-cache): this project offers a caching system and Redis SDK.

### Core classes to build a service
This [project](https://github.com/omnislash-com/es4x-gcp-service) offers the core classes to build a service. The framework can handle:
* Queries to PGSql or Firestore
* Redis cache
* Direct, Asynchronous or Pub/Sub inter-services communication
* Authentication verification
* Request forwarding to other services
* Pre / Post processing of data at the API level
* Deployment to GCP Cloud Run

### Common services templates
Services to open:
* Task processor
* Notification sender?
* Notification listener?
* OAuth?

### Code generation
The framework also offers this [project](https://github.com/omnislash-com/omni-code-generator) to automatically generate the source code of the API clients in the following languages:
* Javascript
* Typescript
* Kotlin
* Swift
