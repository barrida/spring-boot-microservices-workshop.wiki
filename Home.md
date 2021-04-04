
# Service Discovery

## Why hardcoded URLs are bad?

* Changes require code updates
* Dynamic URLs in the cloud
* Load balancing
* Multiple environments

## What is the minimum requirement for service discovery?

Discovery server

## Client-side vs Server-side Discovery

**Client-side Discovery**

1. The client asks for a service to the discovery server
2. The discovery server returns the service
3. Client makes the call to the service

https://microservices.io/patterns/client-side-discovery.html

**Server-side Discovery**

1. The client makes a request to a service via a discovery server
2. The discovery server queries the service registry and routes each request to an available service instance


https://microservices.io/patterns/server-side-discovery.html

