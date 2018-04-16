# Find Places Microservice

Find Places is a microservice, which returns venues near to a location specified by place name or latitude and longitude.

# Build Instructions
Build the search project in this repository, it is a Java 8 Spring Boot project built using Maven.

The project was created using the [Spring Initializer](https://start.spring.io). The “Web” and “Reactive Web” dependencies were selected.

The following dependencies were added to the pom (Project Object Model) created by the Spring Initializer:
* com.jayway.jsonpath, used for unmarshalling the JSON message received from Foursquare into the DTO (Data Transfer Object) returned to the service tier.
* net.sf.dozer, Dozer mapper used to map from the DTO returned by the Foursquare client to the internal format domain object used to return the venues response to the client of this microservice. 
* Wiremock (com.github.tomakehurst), used in the unit test class to simulate the external Foursquare venues service.


# Run Instructions

From a Terminal window (“command prompt” in Windows), execute the JAR:

```$java -jar <path>/search-0.0.1-SNAPSHOT.jar``` 

<*path*> is the path to the directory containing the JAR.

# Example Requests And Response Payloads

These examples and other requests can be tried when the micro service is running, see above, by navigating in your browser to: ```http://localhost:8080/swagger-ui.html```

This is a request for shops in Sevenoaks in Kent, south east England. The radius was not provided so the default of 250 metres was used by Foursquare:

![](https://github.com/peterdscott/find-places/blob/master/images/example-1-request.png)

Seven shops were returned:

![](https://github.com/peterdscott/find-places/blob/master/images/example-1-response.png)

This is the same request but with a radius of 2000 metres:

![](https://github.com/peterdscott/find-places/blob/master/images/example-2-request.png)

10 shops were returned:

![](https://github.com/peterdscott/find-places/blob/master/images/example-2-response.png)

In the existing implementation a hard coded limit of 10 is sent to Foursquare. This could be changed by either implementing a new findvenues GET request query parameter or a new application property.

This is a request for coffee within 2000 metres of Sevenoaks:

![](https://github.com/peterdscott/find-places/blob/master/images/example-3-request.png)

Six establishments were returned:

![](https://github.com/peterdscott/find-places/blob/master/images/example-3-response.png)



# Design Overview
An overview of the microservice implementation is shown below:
![](https://github.com/peterdscott/find-places/blob/master/images/overall-flow.png)

REST findvenues GET requests are received by the findServices method in FindVenuesController in the controller subpackage.

A findvenues GET request is processed as follows:

1. A FindVenuesSearchRequest command object is built from the request details received and is passed to the service tier by invoking the searchVenues method in FindVenuesService in the service subpackage.
2. The request is forwarded to the Foursquare client, FoursquareFindVenues in the repository subpackage. A Foursquare v2/venues/explore GET request is built and passed to a Spring reactive web WebClient and is sent to Foursquare. The call is synchronous and blocking in this implementation however a production implementation should use an asynchronous call with a callback to optimise throughput and prevent “bottlenecks” if in the future requests are sent to a number of different location services data providers.
3. The response received is unmarshalled from the Foursquare JSON response to a VenuesDto object 
by a call to the unmarshall method in FoursquareUnmarshaller in the unmarshall package.
4. The VenuesDto is returned to the FindVenuesService searchVenues method, which maps it to a FindVenuesResponse object used by the controller to build the JSON response to the microservice client. The purpose of this is to maintain a separation between external data service provider formats and the response format supported by this microservice.

The following support classes are implemented:
* VenuesSearchApplication, the Spring Boot main class.
* ApplicationConfig, set up the Beans and other configuration for this microservice.
* SwaggerConfig, set up for Swagger and the Swagger UI. 


# Testing
For this implementation a single, example, unit test class has been implemented:
![](https://github.com/peterdscott/find-places/blob/master/images/unit-test-overview.png)

The test class instantiates a Wiremock server executing within the same JVM (Java Virtual Machine) listening on a different port number to emulate the Foursquare location data service. The Wiremock server is configured to return the same message content on each call for a given test so the content of the VenuesDto can be checked.

This test class in effect includes three classes under test within its scope: FoursquareUnmarshaller  and as shown in the diagram FindVenuesService and FoursquareFindVenues. In a future implementation:
* The tests in FindVenuesServiceTest would be moved to Cucumber or JBehave automated integration test classes.
* Many more tests are required to cover errors and exceptions.
* Unit tests would test a single class under test with a unit test class implemented for every application class. 