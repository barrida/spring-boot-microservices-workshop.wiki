# Introduction

Notes from Spring Boot Microservices workshop by [Java Brains](https://www.youtube.com/c/JavaBrainsChannel)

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

## Eureka Service Discovery

If your Java version is 11, you will get JAXB errors as JAXB removed from JDK from Java 10 onwards.

`java.lang.TypeNotPresentException: Type javax.xml.bind.JAXBContext not present  
	at java.base/sun.reflect.generics.factory.CoreReflectionFactory.makeNamedType(CoreReflectionFactory.java:117) ~[na:na]
	at java.base/sun.reflect.generics.visitor.Reifier.visitClassTypeSignature(Reifier.java:125) ~[na:na]
	at java.base/sun.reflect.generics.tree.ClassTypeSignature.accept(ClassTypeSignature.java:49) ~[na:na]`  

You need to add the following dependencies below

`<dependency>
		<groupId>com.sun.xml.bind</groupId>
			<artifactId>jaxb-impl</artifactId>
			<version>2.3.0</version>
		</dependency>  
		<dependency>
			<groupId>org.glassfish.jaxb</groupId>
			<artifactId>jaxb-runtime</artifactId>
			<version>2.3.0</version>
		</dependency>
		<dependency>
			<groupId>javax.activation</groupId>
			<artifactId>activation</artifactId>
			<version>1.1.1</version>
		</dependency>
`

# Solutions for slow microservice

## Timeout
If one of your microservices is slow, you can add a timeout to your rest template. however, it doesn't fully solve the issue.

	@LoadBalanced
	@Bean
	public RestTemplate getRestTemplate() {
		HttpComponentsClientHttpRequestFactory clientHttpRequestFactory = new HttpComponentsClientHttpRequestFactory();
		clientHttpRequestFactory.setConnectTimeout(3000);
		return  new RestTemplate(clientHttpRequestFactory);
	}
## Circuit breaker pattern
